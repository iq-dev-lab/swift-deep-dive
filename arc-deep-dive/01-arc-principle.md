# ARC 원리 — 컴파일러가 retain/release를 끼워 넣어 GC 없이 메모리를 푼다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- ARC는 가비지 컬렉터인가, 아닌가? 본질적 차이는 무엇인가?
- 컴파일러는 정확히 무엇을 코드에 끼워 넣는가? 그리고 그것은 언제 실행되는가?
- "결정적 해제(deterministic destruction)"라는 표현이 의미하는 바는?
- 참조 카운트는 어디에 저장되며 누가 증가/감소시키는가?
- Java GC, Rust 소유권, ObjC autorelease 와 비교했을 때 ARC의 자리는 어디인가?

---

## 🔍 왜 이게 존재하는가

### 문제: GC도 수동 free()도 둘 다 비싸다

Swift가 등장하기 전 메모리 관리에는 크게 세 가지 진영이 있었다. C/C++는 개발자가 직접 `malloc`/`free`로 해제하지만, 누가 어떤 메모리의 주인인지 추적하기 어려워서 dangling pointer와 double free가 끊이지 않았다. Java/C#은 가비지 컬렉터를 도입해 안전을 얻었지만 "정확히 언제 메모리가 풀리는가"를 알 수 없어 GUI 앱과 실시간 응답성에 치명적이었다. Objective-C는 NeXTSTEP 시절부터 수동 retain/release 규약을 썼지만 개발자가 카운트를 손으로 맞춰야 했다.

```swift
// 문제 상황 1: 수동 retain/release (Objective-C MRR 시대)
// id obj = [[NSObject alloc] init];   // 카운트 1
// [obj retain];                        // 카운트 2 — 잊기 쉽다
// ...
// [obj release];                       // 카운트 1
// [obj release];                       // 카운트 0 → dealloc
// // [obj release];  ← 한 번 더 부르면 over-release → 크래시
```

```java
// 문제 상황 2: GC (Java)
Person p = new Person();
p = null;
// 이 시점에 p가 가리키던 객체는 "언젠가" 해제된다
// 그게 1초 후일 수도, 1분 후일 수도, 영영 GC가 돌지 않을 수도 있다
// → "deinit이 언제 호출될지 모른다"
// → 파일 핸들, 소켓, 락 같은 자원의 즉시 해제 보장이 깨진다
```

```
세 접근의 트레이드오프:

  수동 (C/C++, ObjC MRR):
    ✅ 결정적 해제 (free() 호출 시점 = 해제 시점)
    ✅ 런타임 오버헤드 0
    ❌ 휴먼 에러 (누수, double free, dangling)

  GC (Java, Go, C#):
    ✅ 안전 (누수·dangling 거의 없음)
    ❌ 비결정적 (언제 free될지 모름)
    ❌ stop-the-world, write barrier 비용
    ❌ 최소 수 MB의 런타임 오버헤드

  Rust 소유권:
    ✅ 결정적 + 컴파일타임 검증
    ❌ borrow checker와의 싸움
    ❌ 학습 곡선

  Swift ARC ← 우리가 다룰 자리
    ✅ 결정적 해제 (deinit이 정확히 카운트 0 시점)
    ✅ 컴파일러가 retain/release 자동 삽입 (휴먼 에러 X)
    ✅ 런타임 GC 스레드 없음
    ❌ 순환 참조는 자동으로 못 끊음 (weak/unowned 수동 표기)
    ❌ retain/release 자체의 원자 연산 비용
```

ARC는 "MRR의 결정성"과 "GC의 자동성"을 합친 절충안이다. 핵심 아이디어는 단순하다 — 어차피 컴파일러가 객체의 수명을 정적으로 분석할 수 있다면, retain/release 호출도 컴파일러가 코드에 넣어주면 된다.

---

## 😱 잘못된 이해

### Before: ARC는 가벼운 GC다

```swift
// ❌ 잘못된 이해
// "ARC는 백그라운드에서 도는 가벼운 GC다"
// "Swift도 결국 GC 언어다, 단지 빠를 뿐"

// ✅ 실제:
// ARC는 런타임 컬렉터를 가지지 않는다.
// "수집(collect)"이라는 단계 자체가 없다.
// 컴파일 시점에 컴파일러가 객체의 수명을 분석해
// retain / release 함수 호출을 일반 코드처럼 삽입한다.
// 이것이 실행되면 카운트가 변하고, 0이 되는 그 순간 deinit이 동기적으로 호출된다.
// 별도의 GC 스레드도, mark-sweep 패스도, write barrier도 없다.
```

### Before: 참조 카운트는 객체와 별도의 해시테이블에 있다

```swift
// ❌ 잘못된 이해
// "Swift 런타임이 어딘가에 [객체 주소 → 카운트] 맵을 들고 있다"

// ✅ 실제:
// 카운트는 객체 헤더에 직접 박혀 있다.
// 모든 Swift class 인스턴스는 힙에 할당될 때
// HeapObject 구조의 첫 16바이트가 헤더로 잡힌다:
//   [ isa (타입 메타데이터 포인터, 8B) ][ refCounts (참조 카운트 비트필드, 8B) ]
// retain은 이 refCounts 필드에 대한 원자적 증가,
// release는 원자적 감소다.
```

### Before: deinit은 GC가 늦게 부른다

```swift
// ❌ 잘못된 이해
class Logger {
    deinit { print("closed") }
}
do {
    let _ = Logger()
} // ← "여기서는 풀리지 않고, 나중에 GC가 돌 때 풀린다"

// ✅ 실제:
// `}` 직전, 정확히 그 줄에 컴파일러가 strong_release를 삽입한다.
// release가 호출되어 카운트가 0이 되는 즉시 deinit이 동기적으로 실행된다.
// "closed"는 do 블록을 벗어나기 전에 출력된다 — 결정적.
```

---

## ✨ 올바른 이해와 패턴

### After: ARC = "컴파일 시점에 삽입되는 retain/release 호출의 모음"

```swift
// 우리가 쓰는 코드
class Person {
    let name: String
    init(_ name: String) { self.name = name }
    deinit { print("\(name) released") }
}

func demo() {
    let a = Person("Kim")     // 카운트 1
    let b = a                  // 카운트 2
    print(b.name)
    // 함수 종료
}                              // 카운트 2 → 1 → 0 → deinit
```

```
컴파일러가 실제로 본 코드 (개념적 의사 SIL):

  func demo() {
      %a = alloc_ref Person           // 힙에 할당, 카운트 1로 초기화
      strong_retain %a                // (대입을 위한 ARC — 최적화로 사라질 수 있음)
      let %b = %a
      strong_retain %b                // b ← a 대입 시 retain
      print(b.name)
      strong_release %b               // b의 스코프 끝
      strong_release %a               // a의 스코프 끝 → 카운트 0 → deinit 호출
  }

이 흐름은 함수의 모든 경로에서 정적으로 결정된다.
런타임에 "지금 풀까 말까"를 결정하는 주체는 없다.
```

### After: 결정적 해제의 구체적 의미

```
GC 언어:
  객체.수명 끝 → ... 알 수 없는 지연 ... → GC 사이클 → 해제

ARC:
  객체.수명 끝 → 그 자리에 컴파일러가 박은 release 호출 → 카운트 0 → 즉시 deinit

"즉시"의 의미:
  release 함수의 본문 안에서 (재귀적으로) deinit이 호출된다
  즉 release 호출자의 스택 프레임 위에서 deinit이 실행된다
  → 호출 스택에 deinit이 보인다 (디버깅 가능)
  → 파일 닫기, 락 해제, 네트워크 연결 종료가 그 줄에서 일어남이 보장된다
```

```
                    ARC 흐름                           GC 흐름

   func() 시작 ─────────────────         func() 시작 ────────────────
        │                                      │
   obj 할당 (count=1)                     obj 할당
        │                                      │
   다른 변수에 대입                          다른 변수에 대입
   → retain (count=2)                          (그냥 포인터 복사)
        │                                      │
   변수 스코프 끝                            변수 스코프 끝
   → release (count=1)                         (아무 일 없음)
        │                                      │
   원본 변수 스코프 끝                       원본 변수 스코프 끝
   → release (count=0) → deinit            (아무 일 없음)
        │                                      │
   func() 종료 ─────────────────         func() 종료 ────────────────
                                                │
                                          ... 시간 흐름 ...
                                                │
                                          GC 트리거 (확률적)
                                          mark → sweep
                                          → finalize / deinit
```

---

## 🔬 내부 동작 원리

### 1. HeapObject 헤더와 refCounts

모든 Swift class 인스턴스는 힙에 `HeapObject`로 할당된다. 그 첫 두 워드(64비트 기준 16바이트)가 헤더다.

```
힙 객체 메모리 레이아웃 (Swift class):

   offset 0 ┌────────────────────────────┐
            │   isa (메타타입 포인터, 8B)   │ ← 타입 정보
   offset 8 ├────────────────────────────┤
            │   refCounts (8B, 비트필드)   │ ← strong / unowned / weak 카운트 + flag
  offset 16 ├────────────────────────────┤
            │   첫 번째 stored property    │
            │   ...                       │
            └────────────────────────────┘

refCounts 64비트 분할 (단순화):
   [ flags (4b) | unownedCount (31b) | strongCount (29b) ]

strong_retain  → strongCount += 1 (원자 increment)
strong_release → strongCount -= 1 (원자 decrement)
                  if (strongCount == 0) → deinit + 메모리 해제 검토
```

`Swift/stdlib/public/SwiftShims/RefCount.h` 헤더가 실제 비트 배치를 정의한다. 카운트는 별도 자료구조가 아니라 객체 자신 안에 들어있어서 캐시 지역성이 좋다.

### 2. SIL 명령어 — strong_retain / strong_release

`swiftc -emit-sil -Onone demo.swift | swift demangle` 로 비최적화 SIL을 보면 ARC 명령이 노출된다.

```swift
// demo.swift
class C { let x = 1 }

func f() {
    let a = C()
    let b = a
    _ = b.x
}
```

```
// 비최적화 SIL (-Onone, 발췌)

sil hidden @demo.f() -> () : $@convention(thin) () -> () {
bb0:
  %0 = alloc_ref $C                          // 힙에 할당 (카운트 1)
  // init 호출 (생략)
  %1 = %0 : $C                               // let a = C()
  strong_retain %1 : $C                      // let b = a — retain (카운트 2)
  %2 = ref_element_addr %1, #C.x             // b.x 주소 얻기
  %3 = load %2 : $*Int
  strong_release %1 : $C                     // b의 수명 끝 (카운트 1)
  strong_release %0 : $C                     // a의 수명 끝 (카운트 0 → deinit)
  %4 = tuple ()
  return %4
}
```

핵심 명령어:
- `alloc_ref T` — 힙에 T 타입 객체 할당, refCount 1로 초기화
- `strong_retain %v` — `%v`의 strong count를 원자적으로 증가
- `strong_release %v` — 원자적으로 감소, 0이면 deinit + dealloc
- `dealloc_ref %v` — 메모리 자체 해제 (release 안에서 자동 호출됨)
- `init_existential_ref` — 프로토콜 박싱 시 사용 (Chapter 4에서 다룸)

### 3. 카운트 0 도달의 호출 흐름

```
strong_release(obj):
  oldValue = refCounts.fetch_sub(1, acq_rel)   // 원자 감소
  if (oldValue == 1) {                          // 0이 되었다
      __swift_destroy(obj)                      // deinit 호출
      if (unownedCount == 0) {
          swift_slowDealloc(obj)                // 메모리 해제
      }
      // unowned가 남았으면 좀비 상태로 메모리만 유지
      // (Chapter 03에서 다시 다룸)
  }

→ release 호출이 deinit을 호출자 스택 위에서 동기적으로 실행
→ 결정적 해제의 정체
```

---

## 💻 실험으로 확인하기

### 실험 1: deinit이 정확히 언제 호출되는지 보기

```swift
class Resource {
    let id: Int
    init(_ id: Int) {
        self.id = id
        print("alloc \(id)")
    }
    deinit { print("dealloc \(id)") }
}

func experiment() {
    print("before")
    do {
        let r = Resource(1)
        print("middle, r exists")
        _ = r
    }
    print("after do-block")
}

experiment()

// 출력:
// before
// alloc 1
// middle, r exists
// dealloc 1     ← do 블록의 } 직전에 release 삽입 → 카운트 0 → deinit
// after do-block
```

GC 언어에서라면 `after do-block` 다음에 `dealloc 1`이 (그것도 운이 좋아야) 나왔을 것이다. Swift는 do 블록을 빠져나가기 전에 무조건 풀린다.

### 실험 2: 카운트를 실제로 들여다보기 — CFGetRetainCount

```swift
import Foundation

class Box { let v = 42 }

let a = Box()
print(CFGetRetainCount(a))   // 보통 2 (자기 자신 + CFGetRetainCount 인자로 retain된 것)

let b = a
print(CFGetRetainCount(a))   // +1

let c = a
print(CFGetRetainCount(a))   // +1

_ = b; _ = c
```

`CFGetRetainCount`는 절대값을 신뢰하면 안 된다(컴파일러 최적화·내부 retain 때문에 항상 살짝 튐). 그러나 *변화량*은 의미가 있다 — 대입 한 번이 카운트를 +1 하는지 검증하는 용도로 쓸 만하다. 더 엄밀한 측정은 SIL 덤프와 Instruments(Allocations 트랙)다.

### 실험 3: SIL 덤프로 retain/release 보기

```bash
# Linux Swift 6 또는 macOS 어디서나
swiftc -emit-sil -Onone demo.swift | swift demangle | less

# strong_retain / strong_release / alloc_ref / dealloc_ref 키워드 검색
swiftc -emit-sil -Onone demo.swift | swift demangle | grep -E "strong_(retain|release)|alloc_ref"
```

이 한 줄이 다음 문서 전체의 토대가 된다. ARC를 글이 아니라 명령어로 보는 것이 핵심이다.

---

## 📊 측정

```
ARC 비용의 정체 (M1 Pro, Swift 6.0, -Onone):

  단순 class 한 번 할당 + 해제:
    alloc_ref + release      ≈ 25~40 ns
    그중 retain/release 원자 연산: 5~10 ns 정도

  retain/release 1억 번 (같은 객체):
    -Onone:  ~3.5 sec   (한 번에 ~35 ns, 원자적 fetch_add)
    -O:      ~0.05 sec  (옵티마이저가 거의 다 제거 — Ch2-06 참조)

  비교:
    Java GC 객체 할당 (작은 객체): ~10 ns (TLAB 기반)
                  + 후속 GC 비용
    C++ malloc/free 한 쌍: ~30~50 ns

ARC가 비싸 보이는 진짜 이유:
  단일 retain/release 자체보다,
  컴파일러가 "쓸지 안 쓸지 모르는" 객체를 안전하게 다루느라
  중복 retain/release를 많이 삽입한다는 점.
  -O 모드의 ARC 최적화가 이 중복을 대거 제거한다 (Ch2-06).
```

---

## 🤔 트레이드오프

```
ARC의 장점:
  ✅ 결정적 해제 — deinit 호출 시점이 코드 흐름에 박혀 있음
  ✅ 별도 런타임 컬렉터 불필요 (메모리·CPU 절약)
  ✅ "수명을 컴파일러가 추적한다"는 일관성 (Rust보다 부드럽게)
  ✅ Objective-C 객체와 같은 카운트 메커니즘 → 무비용 상호운용

ARC의 약점:
  ❌ 순환 참조 = 누수. 자동 해결 불가 (weak/unowned 수동 표기 필요)
  ❌ retain/release 자체가 원자 연산 → 멀티 스레드에서 캐시 라인 오염
  ❌ 클로저 캡처 시 의도치 않은 retain의 함정 (Ch2-05)
  ❌ 디버깅 시 "release가 어디서 호출됐는가"가 SIL을 봐야 명확

언제 GC가 더 나은가:
  순환 참조가 많은 그래프 자료구조 (그래프 DB, 게임 씬 그래프)
  → GC는 mark-sweep으로 순환을 자연스럽게 처리
  → ARC는 weak로 끊지 못하면 영원히 누수

언제 Rust 소유권이 더 나은가:
  메모리 안전을 컴파일타임에 100% 보장하고 싶을 때
  → ARC는 dangling unowned 같은 런타임 위험이 남음
  → Rust는 borrow checker가 컴파일 단계에서 잡음
```

---

## 📌 핵심 정리

```
ARC는 "런타임 컬렉터"가 아니다
  컴파일러가 retain / release 호출을 코드에 박는 정적 기법
  실행 시점에는 단순한 원자 카운터 조작 + 0 도달 시 deinit 호출

결정적 해제
  객체의 마지막 strong 참조가 release되는 순간 동기적으로 deinit
  파일·소켓·락 같은 자원이 코드 흐름 위에서 정확히 풀림

카운트는 객체 안에 있다
  HeapObject 헤더의 refCounts 필드 (객체 첫 16바이트의 두 번째 워드)
  별도 해시테이블 없음 → 캐시 지역성 좋음

GC / 소유권과의 자리
  GC      : 안전 ↑, 비결정성 ↑, 런타임 비용 ↑
  Rust    : 안전 ↑, 결정성 ↑, 학습 비용 ↑, 컴파일타임 검증
  ARC     : 결정성 ↑, 자동성 ↑, 순환 참조는 수동 처리

다음 문서 예고
  02 → retain/release를 컴파일러가 정확히 어디에 삽입하는가
       함수 진입/탈출·대입·인자 전달의 ARC 규칙
       SIL을 한 줄씩 읽으며 추적
```

---

## 🤔 생각해볼 문제

**Q1.** "ARC는 GC보다 빠르다"는 흔한 주장은 어떤 조건 하에서 맞고, 어떤 조건 하에서 틀리는가? 동일한 워크로드에서 ARC가 GC보다 느려질 수 있는 시나리오를 구체적으로 들어 보라.

**Q2.** Swift `class`의 deinit이 호출되는 "정확한 시점"은 언어 명세상 어떻게 보장되는가? 만약 컴파일러가 마음대로 release 호출을 옮길 수 있다면 우리는 어떤 보장을 잃게 되는가?

**Q3.** ObjC의 `autoreleasepool`과 Swift ARC는 무엇이 같고 무엇이 다른가? `@autoreleasepool { ... }` 블록이 Swift 코드에서도 의미를 가지는 시나리오가 있는가?

> 💡 **해설**
>
> **Q1.** "단일 객체 할당-해제"의 평균 비용으로 보면 ARC가 빠를 가능성이 높다 — TLAB 기반의 GC 할당이 매우 빠른 대신 GC 사이클 비용이 따라붙고, ARC는 할당과 해제 비용을 매번 분산해서 치른다. 그러나 강한 참조가 많은 그래프(예: 거대한 트리/DAG)에서는 ARC가 *연쇄적 deinit*을 만든다 — 루트 release 한 번이 수천 개의 release를 깊이 우선으로 재귀 호출하며 스택이 부풀고 latency 스파이크가 발생한다. GC는 이 상황에서 mark 페이즈로 한꺼번에 처리해 평균 비용이 평탄해진다. 또 ARC의 retain/release는 원자 연산이라 동일 객체를 여러 스레드가 참조할 때 캐시 라인 핑퐁이 일어난다. GC는 카운터 갱신이 없어서 이 문제가 없다. 즉 "지연 시간(latency)"은 GC가 더 균질하고, "결정성과 풋프린트"는 ARC가 압도적이다.
>
> **Q2.** Swift 언어 명세는 "deinit이 마지막 strong 참조가 사라지는 시점에 호출된다"는 보장을 명시하지만, 그 "시점"의 정확한 정의는 ARC 최적화의 여지를 남긴다 — 옵티마이저는 변수의 마지막 사용 직후로 release를 *앞당길* 수도 있고, 함수 끝까지 *늦출* 수도 있다(이른바 ARC optimization with "shortening" vs "lengthening"). 보장되는 것은 (a) "함수가 반환되기 전 strong 참조가 모두 정리된다"와 (b) "deinit은 호출자 스택 위에서 동기적으로 실행된다"뿐. 만약 컴파일러가 임의로 release를 옮길 수 있다면, 예를 들어 `withExtendedLifetime`나 `defer` 안에서 자원이 살아있다고 가정한 코드가 무너진다. 그래서 Swift는 `withExtendedLifetime(x) { ... }`로 명시적 수명 연장 API를 제공한다.
>
> **Q3.** `autoreleasepool`은 ObjC의 *지연 release* 메커니즘이다 — 풀에 등록된 객체들은 풀 블록이 끝날 때 한꺼번에 release된다. Swift ARC는 기본적으로 즉시 release이므로 풀과 무관하지만, *Objective-C API를 호출하는 코드*는 다르다. 예를 들어 `UIImage(contentsOfFile:)`이나 NSString 변환은 내부적으로 autorelease된 객체를 반환할 수 있고, 이들은 다음 runloop 또는 명시적 풀이 빠질 때까지 메모리에 남는다. 따라서 큰 루프 안에서 ObjC 브리징을 많이 쓰는 Swift 코드(예: 디렉토리 전체를 순회하며 이미지 처리)는 `autoreleasepool { ... }`로 감싸 매 이터레이션마다 풀을 비워주는 것이 메모리 피크를 줄인다. Pure Swift 코드만 도는 루프는 풀이 거의 필요 없다.

---

<div align="center">

**[다음: retain/release 삽입 시점 ➡️](./02-insertion-points.md)**

</div>
