# ARC 성능 — 원자 연산 비용과 컴파일러의 redundant ARC 제거

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- retain/release는 정확히 어떤 원자 연산을 발동시키는가? 그 비용은 정수 +1과 비교해 몇 배인가?
- 멀티 스레드에서 같은 객체를 retain/release할 때 캐시 라인은 어떻게 오염되는가?
- 컴파일러의 ARC optimization 패스는 어떤 패턴을 찾아 retain-release 쌍을 제거하는가?
- -Onone과 -O의 ARC 트래픽 차이를 측정 가능한 방법으로 비교하려면?
- 핫패스에서 ARC 비용을 줄이는 코드 패턴은 무엇인가? `withExtendedLifetime`, `@_effects`, 값 타입 전환 등.

---

## 🔍 왜 이게 존재하는가

### 문제: retain/release는 "공짜"가 아니다

ARC가 정확히 무엇인지 알게 되면 그 다음 자연스러운 질문은 "그래서 얼마나 비싼가?"이다. retain/release는 단순한 카운터 증감이 아니다. 멀티스레드 환경에서 객체 카운트가 일관성을 유지하려면 원자 연산(atomic operation)이어야 하고, 이는 CPU 캐시·메모리 버스에 실제 비용을 부과한다.

```swift
class C { var x = 0 }

func work() {
    let a = C()
    for _ in 0..<1_000_000 {
        let b = a    // retain
        _ = b.x
                     // b 스코프 끝 → release
    }
}
```

```
이 단순한 루프의 -Onone 동작:
  매 이터레이션마다 strong_retain + strong_release
  retain = atomic_fetch_add(&refCounts, 1, memory_order_acq_rel)
  release = atomic_fetch_sub(...) + 0 체크 + (deinit/dealloc 분기)

비용:
  atomic add/sub : ~2~5 ns (M1, single thread, cache hit)
  멀티 스레드에서 같은 객체를 동시 retain : 캐시 라인 ping-pong 발생
                                          : 50~500 ns로 폭증 가능

100만 회 retain-release:
  -Onone: 2~5 ms
  -O:     ARC 옵티마이저가 retain-release 쌍을 모두 제거 → 거의 0 ms
```

ARC를 사용 가능한 추상화로 만든 것은 컴파일러의 ARC optimization 패스다. 보수적 SIL은 모든 스코프 경계에 retain/release를 박아 안전을 보장하고, 옵티마이저가 "이 retain/release 쌍은 효과가 없다"고 증명하면 제거한다.

---

## 😱 잘못된 이해

### Before: ARC는 빠르니까 신경 안 써도 된다

```swift
// ❌ 잘못된 이해
// "ARC는 컴파일러가 잘 최적화해주니까 어디든 class 쓰면 된다"

// ✅ 실제:
// -O가 많이 제거하지만 모든 경우를 제거할 순 없다
// 특히 escaping 클로저 캡처, 동적 디스패치(witness method)를 통한 호출,
// 옵저버 패턴, 멀티스레드 공유 객체는 ARC 트래픽이 살아남는다.
// 핫패스 측정해보면 retain/release가 의외로 큰 비중을 차지하기도.
```

### Before: 작은 객체는 ARC가 거의 무료다

```swift
// ❌ 잘못된 이해
// "16바이트짜리 작은 class는 ARC 비용도 작겠지"

// ✅ 실제:
// ARC 비용은 객체 크기와 무관 — 원자 연산은 크기 의존성 없음
// 오히려 작은 데이터를 class로 만들면 (a) 힙 할당 비용 (b) ARC 트래픽 비용이
// 데이터 자체보다 비싸진다.
// → "작은 데이터는 struct로" (Chapter 3의 핵심 가르침)
```

### Before: -O는 모든 redundant ARC를 제거한다

```swift
// ❌ 잘못된 이해
// "release 모드(-O)에서는 ARC 비용이 0이라고 봐도 된다"

// ✅ 실제:
// 옵티마이저가 보수적으로 행동하는 경우:
//   - 함수 경계 (특히 inlinable이 아닌 SDK 호출)
//   - 동적 디스패치(any/witness)
//   - 동기화/atomic 호출
//   - escaping 클로저
//   - Objective-C 브리징
// 이런 경우 컴파일러가 "여기 retain을 빼면 안전한가?"를 증명 못 해서 남긴다.
// 측정 없이 "0이겠지"라고 가정하면 실측에서 놀란다.
```

---

## ✨ 올바른 이해와 패턴

### After: ARC 비용의 정확한 분해

```
strong_retain 의 마이크로 비용 (M1, single thread, L1 hit):

  ┌──────────────────────────────────────────┐
  │ 1. 객체 헤더의 refCounts 필드 로드 (load)  │ ~1 ns
  │ 2. atomic fetch_add (lock prefix on x86,  │ ~2~3 ns
  │    또는 LL/SC on ARM)                     │
  │ 3. 결과 저장 (store)                       │ ~1 ns
  └──────────────────────────────────────────┘
  합계: ~4~5 ns (단일 스레드, cache hit)

strong_release 동일 + 분기:
  추가로 "0인가?" 비교 1회 → 보통 not-taken
  ~5~6 ns

→ 단순 산술 연산보다 약 10배 비쌈

멀티 스레드 같은 객체:
  retain on core A → 캐시 라인이 A의 L1으로 끌려옴 (Modified)
  retain on core B → A의 L1에서 invalidate, B의 L1으로 이전 (Shared 후 Modified)
  → 캐시 라인 ping-pong, 한 번에 50~200 cycles (15~60 ns)
  → 같은 객체에 대한 동시 retain 폭주 시 10~100x 느림
```

### After: ARC 옵티마이저가 제거하는 패턴

```
패턴 1 — 무용한 retain-release 쌍

  strong_retain %a
  ... (a를 변경하거나 release할 수 있는 호출 없음) ...
  strong_release %a
  
  → 두 명령 다 제거 (대상이 그 사이에 살아있음을 다른 경로로 보장)

패턴 2 — 인자 전달의 retain 흡수

  strong_retain %a           // 호출자가 retain
  apply @f(%a) [@owned]      // 피호출자가 release
  
  → @guaranteed로 변환 가능하면 retain/release 둘 다 제거

패턴 3 — 함수 인라인 후 결합

  func wrap() -> C { return makeC() }
  let c = wrap()
  
  → wrap이 인라인되면 makeC의 반환 retain과 wrap의 반환 retain이 결합
  → 중간 retain-release 제거

패턴 4 — 명백한 수명 (스택 승격)

  let local = C()          // 함수 안에서만 살고 escape 안 함
  ...
  
  → 옵티마이저가 "이 객체 절대 escape 안 함"을 증명하면
  → 힙 할당 → 스택 할당으로 변환 ("stack promotion")
  → ARC 자체가 사라짐
```

### After: 핫패스 최적화 패턴

```swift
// 패턴 1: guard let self 패턴 — weak 변환 1회만
escapingClosure { [weak self] in
    guard let self = self else { return }
    // 이후 본문에서는 self가 strong, weak read 1번뿐
    self.method1()
    self.method2()
    self.method3()
}

// 패턴 2: 핫 루프 안에서 객체 변경 최소화
let buffer = Buffer()
for item in items {
    buffer.append(item)   // self 멤버 buffer 접근 = retain/release
}
// → 지역 변수로 끌어와 self 접근 줄임
let localBuffer = self.buffer   // self.buffer retain 1번
for item in items {
    localBuffer.append(item)     // 추가 ARC 없음
}

// 패턴 3: 값 타입으로 전환 — ARC 자체 제거
class Point { var x: Double; var y: Double }
// vs
struct Point { var x: Double; var y: Double }
// struct는 카운트가 없음, 복사는 단순 memcpy

// 패턴 4: withExtendedLifetime — 옵티마이저의 조기 release 방지
let dataPtr = data.withUnsafeBytes { $0.baseAddress! }
withExtendedLifetime(data) {
    heavyWork(dataPtr)   // 이 블록 안에서는 data가 살아있음 보장
}
```

---

## 🔬 내부 동작 원리

### 1. swift_retain의 실제 어셈블리

```
swift_retain(HeapObject *obj) 의 ARM64 어셈블리 (개념적):
                                         
  ldr  x16, [x0, #8]          ; refCounts 로드 (offset 8)
  ldaxr x17, [x0, #8]         ; load-exclusive (acquire)
  add  x17, x17, #1<<X        ; strongCount 비트필드 +1
  stlxr w16, x17, [x0, #8]    ; store-exclusive (release)
  cbnz w16, retry             ; 실패하면 재시도
  ret
                                         
즉 ARM64에서 retain은 LL/SC (load-linked/store-conditional) 한 쌍.
경쟁이 없으면 한 번에 성공, 경쟁이 있으면 spin-retry.

x86_64에서는 lock-prefixed cmpxchg 또는 lock add.
어느 쪽이든 메모리 버스에 락이 잡혀 다른 코어의 동일 캐시 라인 접근을 일시 정지.
```

### 2. 캐시 라인 분석

```
힙 객체 HeapObject (헤더 16바이트):
  offset 0: isa  (8B)
  offset 8: refCounts (8B)
  
캐시 라인 (64바이트 가정):
  한 라인에 한 객체의 헤더 + 일부 멤버가 들어감
  
시나리오: 객체 X를 두 스레드가 동시에 retain
  Thread A (core 0): retain X → 캐시 라인 (라인L) MESI:Modified on core 0
  Thread B (core 1): retain X → 라인L invalidate on core 0
                                라인L 전송 (cache-to-cache)
                                MESI:Modified on core 1
  Thread A: retain X 다시 → 라인L 다시 core 0으로...
  → ping-pong, 매 retain마다 ~50~200 cycles

같은 X를 read-only로 *읽기*만 한다면 라인은 MESI:Shared로 머무름 — 핑퐁 없음.
ARC 트래픽이 비싼 이유는 "쓰기"라는 본질에 있음.
```

### 3. ARC optimization 패스가 제거하는 SIL 비교

```swift
// demo.swift
class C { var x = 0 }
func use(_ c: C) { c.x += 1 }

func loop() {
    let a = C()
    for _ in 0..<10 {
        use(a)
    }
}
```

```
-Onone SIL (단순화):

sil hidden @loop() -> () {
bb0:
  %0 = alloc_ref $C
  %1 = integer_literal $Int, 0
  br loop_header
loop_header(%i):
  %cond = builtin "icmp_lt" %i, 10
  cond_br %cond, loop_body, loop_exit
loop_body:
  // use(a) — @guaranteed라 retain/release 없음
  apply @use(%0)
  %inc = builtin "add" %i, 1
  br loop_header(%inc)
loop_exit:
  strong_release %0
  return

→ 이미 ARC 트래픽 거의 없음 (@guaranteed 덕)
```

```
실제 누수 시나리오는 -O가 진가를 발휘:

원본 SIL (-Onone, escaping 클로저 캡처):

sil hidden @setup() -> () {
bb0(%0 : @guaranteed $Self):
  strong_retain %0           ; 클로저용 retain 1
  %1 = partial_apply ... (%0)
  strong_retain %0           ; 또 다른 쓰임으로 retain 2
  apply @store(%1, %0)
  strong_release %0          ; release 2
  strong_release %1
  return

-O SIL:
  옵티마이저가 두 retain 중 하나가 redundant임을 증명
  → 하나 제거 → 매 호출마다 atomic 1회 절약
```

### 4. 컴파일러 효과 어노테이션

```swift
// stdlib의 코드에서 자주 보임
@_effects(readonly)
func computeChecksum(_ data: Data) -> UInt32 { ... }

// readonly: 이 함수가 외부 메모리를 안 만짐
// → 옵티마이저가 호출 전후로 retain/release를 옮기거나 제거할 수 있음

@_effects(releasenone)
func transparent(_ x: C) -> C { return x }

// releasenone: 이 함수가 어떤 객체도 release하지 않음
// → 호출자가 자기 객체 수명에 대해 더 강한 가정 가능
```

이런 어노테이션은 옵티마이저의 ARC 제거를 도와준다. 일반 사용자는 잘 안 쓰지만 stdlib와 SDK 코드에 광범위.

---

## 💻 실험으로 확인하기

### 실험 1: -Onone vs -O ARC 트래픽 측정

```swift
// bench.swift
import Foundation

class C { var x = 0 }

func tight() -> Int {
    let a = C()
    var sum = 0
    for _ in 0..<10_000_000 {
        let b = a
        sum += b.x
    }
    return sum
}

let start = Date()
_ = tight()
print("\(Date().timeIntervalSince(start) * 1000) ms")
```

```bash
swiftc -Onone bench.swift -o bench_debug
swiftc -O bench.swift -o bench_opt

./bench_debug   # ~80 ms (모든 retain/release 발동)
./bench_opt     # ~3 ms (옵티마이저가 거의 제거, 스택 승격 시 alloc까지 제거)
```

### 실험 2: 멀티 스레드 캐시 라인 핑퐁

```swift
import Foundation

class Shared { var v = 0 }

func contended() {
    let obj = Shared()
    DispatchQueue.concurrentPerform(iterations: 8) { _ in
        for _ in 0..<1_000_000 {
            let _ = obj   // retain + release on shared obj
        }
    }
}

let t1 = Date()
contended()
print("\(Date().timeIntervalSince(t1) * 1000) ms")

// 동일 작업, 객체를 스레드마다 개별 생성:
func uncontended() {
    DispatchQueue.concurrentPerform(iterations: 8) { _ in
        let obj = Shared()    // 스레드별 객체
        for _ in 0..<1_000_000 {
            let _ = obj
        }
    }
}

let t2 = Date()
uncontended()
print("\(Date().timeIntervalSince(t2) * 1000) ms")

// 결과 (M1 Pro):
//   contended:   ~800 ms (캐시 핑퐁)
//   uncontended: ~120 ms
//   → 같은 작업량인데 7~10x 느림
```

### 실험 3: 스택 승격 확인

```swift
class Tiny { var v = 0 }

@inline(never)
func noEscape() -> Int {
    let t = Tiny()
    t.v = 42
    return t.v
}

for _ in 0..<10_000_000 { _ = noEscape() }
```

```bash
swiftc -O bench.swift -emit-sil | swift demangle | grep -E "alloc_ref|alloc_stack"

# -O에서 옵티마이저가 t가 escape 안 한다고 판단:
#   alloc_ref → alloc_stack (스택 할당)
#   strong_retain/release → 사라짐 (스택 객체는 ARC 없음)

# 측정:
#   힙 alloc 버전: ~200 ms
#   스택 승격 후:  ~30 ms
```

### 실험 4: Instruments Time Profiler로 ARC 비중

```
macOS + Xcode Instruments:
  1. Time Profiler 템플릿 선택
  2. 코드 실행 후 stop
  3. Call Tree 뷰 → "Heaviest Stack Trace"
  4. swift_retain / swift_release / swift_weakLoadStrong 검색
  
관찰 포인트:
  - swift_retain / swift_release의 누적 시간 비중
  - 핫 함수 안의 inlined retain/release vs 외부 호출
  - swift_weakLoadStrong이 비중 크면 weak self 패턴이 핫
  
실무 경험:
  최적화 안 된 코드: ARC가 전체 CPU의 10~30%
  잘 최적화된 코드 (값 타입 활용, weak self 줄임): 1~5%
```

---

## 📊 측정

```
종합 측정표 (M1 Pro, Swift 6, -O, 1억 회 반복):

작업                                  | 시간       | 비고
-------------------------------------|-----------|--------------------
단순 정수 +1                          | ~50 ms    | baseline
strong_retain on local class         | ~200 ms   | 옵티마이저 제거 안 됐을 때
strong_retain on inlinable함수내      | ~50 ms    | 옵티마이저가 제거함
strong_retain on @guaranteed 인자     | ~50 ms    | 추가 트래픽 0
weak read (swift_weakLoadStrong)     | ~600 ms   | strong 대비 ~10x
multi-thread retain on shared obj    | ~3000 ms  | 캐시 핑퐁
스택 승격된 객체                       | ~50 ms    | ARC 자체 없음

객체 1억 개 할당-해제 비용:
  class (힙):       ~1.2 sec (alloc + dealloc + 카운트 초기화)
  struct (스택):    ~50 ms (그냥 스택 포인터 이동)
  → 25x 빠름

핫패스 ARC 비용을 줄이는 방법별 효과:
  weak → guard let self     : 호출당 -5~-10x
  class → struct            : -10~-25x (할당 자체 제거)
  @escaping → non-escaping  : -2~-3x (스택 컨텍스트)
  @guaranteed 활용           : ~ -1x (이미 기본)
  withExtendedLifetime      : 0~+1x (안전성 확보, 비용 추가 없음)
```

---

## 🤔 트레이드오프

```
ARC를 받아들이면서 얻는 것:
  ✅ 결정적 해제
  ✅ 자동 메모리 관리
  ✅ 별도 컬렉터 없음

ARC가 부과하는 비용:
  ❌ 원자 연산 비용 (단일 스레드도 비싼 편)
  ❌ 멀티스레드 캐시 라인 오염
  ❌ 옵티마이저가 못 제거하는 경우 누적

언제 ARC 비용이 진짜 문제인가:
  - 핫 루프 안의 class 객체 retain/release
  - 멀티스레드 작업자가 공유 객체 빈번 retain
  - escaping closure의 weak self 매 호출
  - 동적 디스패치 (any/witness) 핫패스

언제 무시해도 되는가:
  - 한 번 alloc, 길게 사용
  - I/O 대기 시간이 본체인 코드
  - UI 이벤트 핸들러 (사용자 한 번 클릭 = 다른 비용에 묻힘)

ARC를 줄이는 전략 우선순위:
  1. 값 타입으로 전환 (class → struct) — 가장 큰 효과
  2. 스코프 줄이기 + 명확한 escape 표시 — 옵티마이저 도와줌
  3. 캐시 친화적 자료구조 (struct 배열 > class 배열)
  4. 핫 루프에서 weak 호출 줄이기 (guard let self)
  5. 측정 후 명시적 어노테이션 (@inline, @_effects)

언제 GC 언어로 갈아탈 만한가:
  사이클이 많고 측정 어려운 그래프 DB
  단발성 짧은 작업 (CLI 도구) — 컬렉터가 안 돌아도 됨
  → 그러나 모바일·실시간 시스템에서는 여전히 ARC가 우월
```

---

## 📌 핵심 정리

```
retain/release 비용
  단일 스레드: ~5ns (원자 add/sub + LL/SC)
  멀티 스레드 같은 객체: ~50~200ns (캐시 핑퐁)
  단순 산술 대비 약 10배 / 경합 시 100배

ARC 옵티마이저(-O)
  중복 retain-release 쌍 제거
  @guaranteed로 컨벤션 승격
  inline 후 결합
  스택 승격 (escape 안 하는 객체)
  → 보수적 -Onone과 비교해 10~25x 빠를 수 있음

옵티마이저가 못 제거하는 경우
  함수 경계 (특히 SDK/non-inlinable)
  동적 디스패치 (any, witness)
  escaping 클로저
  ObjC 브리징

핫패스 ARC 줄이기
  1. struct 전환 (가장 큰 효과)
  2. guard let self (weak 1회 변환)
  3. 지역 변수로 self 멤버 끌어오기
  4. 스코프 최소화 + 명확한 lifetime
  5. 측정 (Instruments Time Profiler에서 swift_retain 비중)

GC / Rust와의 비교
  ARC : 결정적 + 평균 비용 작음 + 동시 경합 비싸짐
  GC  : 평균 비용 작지만 비결정 + GC 스파이크
  Rust: 컴파일타임 + 런타임 비용 0 (단 학습 비용)

레포 다음 챕터 예고 (Chapter 3로)
  → 값 타입과 COW
     ARC 비용을 근본적으로 줄이는 길은 "참조 자체를 없애는 것"
     struct + COW가 어떻게 안전과 성능을 동시에 잡는가
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 알고리즘을 class 기반 자료구조와 struct 기반 자료구조로 구현했을 때, struct 쪽이 더 빠른 본질적 이유는 단순히 "ARC가 없어서"가 아니다. CPU 캐시·메모리 접근 패턴 관점에서 추가로 어떤 이유가 있는가?

**Q2.** `withExtendedLifetime`은 무엇을 막아주는가? 만약 이 API가 없다면 어떤 패턴의 코드가 옵티마이저에 의해 깨질 수 있는가? 구체적 예시를 들어 보라.

**Q3.** "ARC가 비싸다"는 주장은 어떤 측정 단위(throughput / latency / memory)에서 가장 두드러지는가? 각각의 시나리오에서 ARC가 GC보다 우월 / 열위인 경우를 들어 보라.

> 💡 **해설**
>
> **Q1.** struct가 빠른 이유는 ARC 제거 외에 (a) *메모리 지역성*과 (b) *간접 참조 제거* 때문이다. class 배열은 `[class C]` 형태로 객체 *포인터*의 배열이고, 실제 데이터는 힙 여기저기 흩어진 객체 안에 있다. 배열을 순회하며 데이터를 읽으면 매번 포인터를 dereference해야 하고 데이터는 캐시 라인이 다 다르다 — cache miss 폭증. struct 배열 `[struct S]`는 데이터 자체가 배열 안에 *인라인*되어 연속적으로 배치된다. 순회는 순차 메모리 접근 → 하드웨어 prefetcher가 다음 라인 미리 읽기 → near-L1 속도. 또 struct는 객체 헤더(isa+refCounts 16바이트)가 없어 같은 메모리에 더 많은 데이터가 들어간다. 100만 개 Point(x:Double, y:Double)를 처리할 때 class면 100만 × (16 헤더 + 16 데이터) = 32MB + 포인터 배열 8MB = 40MB가 흩어져있고, struct면 100만 × 16 = 16MB 연속. 캐시 효율 차이가 5~10배의 실측 성능 차이를 만든다.
>
> **Q2.** `withExtendedLifetime(x) { ... }`은 옵티마이저가 `x`의 release를 그 블록 끝 이전으로 *앞당기지 못하도록* 막는다. 옵티마이저는 변수의 "마지막 명시적 사용" 직후로 release를 옮기는 자유가 있다 — Swift는 이를 "lifetime shortening" 최적화로 활용해 객체를 더 빨리 해제한다. 깨질 수 있는 패턴: `let data = Data(...); let ptr = data.withUnsafeBytes { $0.baseAddress! }; backgroundQueue.async { useRaw(ptr) }`. data의 마지막 명시적 사용이 `withUnsafeBytes`의 클로저 종료 시점이라 옵티마이저가 그 직후 data를 release할 수 있다. 그러면 background에서 ptr를 만질 때 data는 이미 풀려있다 — use-after-free. `withExtendedLifetime(data) { ... background.async { ... } ... }`로 감싸면 data가 블록 안 끝까지 살아있도록 강제된다. 단 비동기로 빠져나간 ptr까지 보호하진 않는다 — 그 경우엔 클로저 자체가 data를 캡처해 수명을 연장해야 한다. 즉 withExtendedLifetime은 "동기적으로 끝나는 작업 동안 객체 살아있음 보장"의 표준 도구다.
>
> **Q3.** **Latency**: ARC가 압도적으로 우월하다. GC는 mark-sweep 사이클마다 stop-the-world (또는 적어도 일부 멈춤)이 발생해 P99 latency에 스파이크. ARC는 각 release 비용이 분산되어 평균이 약간 높지만 스파이크가 없다 — 모바일 60/120 fps 보장에 결정적. **Throughput**: 동수다. 평균 작업 처리량은 비슷, 워크로드에 따라 GC가 살짝 우월할 수도 있다(특히 short-lived 객체가 많은 경우 generational GC가 매우 빠름). **Memory**: ARC 우월. GC는 보통 힙 헤드룸이 1.5~3배 필요(컬렉터가 효율적으로 돌려면 여유 공간). ARC는 즉시 풀려 사용량이 워크 데이터에 가깝게 유지. ARC가 GC 대비 열위인 경우: 멀티스레드에서 같은 객체를 빈번히 retain하는 워크로드 — GC는 카운터 갱신이 없으니 캐시 핑퐁 문제 없음. 또 순환 그래프가 흔한 경우 — GC는 자연스럽게 처리, ARC는 weak로 끊어야 함. ARC가 우월한 경우: GUI/실시간/모바일 응답성, 메모리 풋프린트 민감 환경(임베디드, 저사양 기기), 자원 해제 시점이 코드 흐름에 박혀야 하는 경우(파일·소켓·락).

---

<div align="center">

**[⬅️ 이전: 클로저 캡처](./05-closure-capture.md)** | **[홈으로 🏠](../README.md)**

</div>
