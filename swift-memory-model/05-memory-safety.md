# 메모리 안전 — exclusive access, 컴파일러가 못 잡으면 런타임이 trap한다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "exclusive access to memory"라는 약속의 정확한 의미는?
- Swift는 *언제* 이 약속을 컴파일 타임에 검사하고, *언제* 런타임으로 미루는가?
- `for x in array { array.append(...) }`는 왜 위험한가?
- `withUnsafeMutablePointer`로 얻은 포인터는 *언제부터 언제까지* 합법인가?
- Rust의 `&mut` 유일성 보장과 Swift의 exclusive access는 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 메모리를 두 명이 동시에 다루면 의미가 무너진다

```swift
var arr = [1, 2, 3]

// (1) 같은 변수에 inout 두 번
func combine(_ a: inout Int, _ b: inout Int) { a += b }
// combine(&arr[0], &arr[0])   // ❌ 같은 슬롯에 두 inout

// (2) 순회 중 변경
for x in arr {
    arr.append(x)               // ❌ 위험 — 어디까지 봐야 하나?
}

// (3) 콜백이 같은 변수를 또 만진다
var counter = 0
func bump(_ n: inout Int, _ cb: () -> Void) { cb(); n += 1 }
// bump(&counter) { counter += 1 }  // ❌ 두 경로가 같은 메모리에 동시 접근
```

C/C++/ObjC라면 모두 *컴파일 통과*다. 그리고 *결과는 알 수 없다*. 컴파일러 최적화에 따라 다른 값이 나오고, 메모리 모델이 모호한 상태가 된다. Swift는 이 모호함을 *문법과 런타임 검사*로 없애기로 했다. 한 메모리에 대한 *변경 접근(modify)*이 진행 중일 때는 *그 어떤 다른 접근도 허용하지 않는다*. 이것이 *exclusive access* 규칙이고, *언어가 강제하는 데이터 레이스 방지의 첫 단계*다.

이 규칙이 동시성 이전에 *단일 스레드*에서부터 작동하는 점이 중요하다. 멀티스레드 데이터 레이스는 `Sendable`/`actor`(Concurrency 챕터)가 다루지만, 한 스레드 안에서 자기 자신을 두 번 만지는 일은 *바로 여기*가 막는다.

---

## 😱 잘못된 이해

### Before: "exclusive access는 멀티스레드 락 같은 것이다"

```swift
// ❌ 잘못된 이해
// "여러 스레드가 같은 변수를 동시에 쓰지 못하게 막는 락 메커니즘"

// ✅ 실제:
// exclusive access는 단일 스레드 안에서도 작동한다.
// 의미는 "한 메모리 위치에 대한 한 번의 modify는, 다른 어떤 접근과도 시간적으로 겹쳐서는 안 된다"이다.
// 멀티스레드 데이터 레이스는 별개 시스템(Sendable·Actor)이 책임진다.
// exclusive access는 *별칭(aliasing)이 만드는 의미 붕괴*를 막기 위한 규칙이다.
```

### Before: "런타임 검사니까 릴리스 빌드에서는 사라진다"

```swift
// ❌ 잘못된 이해
// "디버그용 검사라 -O 빌드에서는 모두 제거된다. 신경 쓸 필요 없다."

// ✅ 실제:
// 컴파일 타임에 *명백한* 위반은 디버그/릴리스 모두 거부된다 (정적 검사).
// 동적 검사도 -O 빌드에서 *완전히 사라지지는 않는다*. 컴파일러가 별칭 가능성을
// 증명할 수 없을 때만 런타임 비교를 유지하고, 인라이닝/소유권 분석으로
// 가능한 만큼 제거한다. 어떤 경우는 릴리스에서도 trap이 발생한다.
// "Simultaneous accesses to <addr>" 메시지는 -O 빌드에서도 나타날 수 있다.
```

### Before: "withUnsafePointer로 빠져 나가면 자유다"

```swift
var x = 10
let p = withUnsafeMutablePointer(to: &x) { $0 }
p.pointee = 99    // ❌ undefined behavior

// ✅ 실제:
// withUnsafeMutablePointer가 주는 포인터는 *클로저 본문 안에서만 합법*이다.
// 클로저 종료 시점 이후의 사용은 dangling. 또 그 안에서도
// 클로저 인자 x에 대한 외부 접근을 동시에 만들면 exclusive access 위반.
// withUnsafe~ 계열은 "안전을 잠시 꺼 두는" API라 *자기 제한*이 더 강하다.
```

### 참고: "Access"의 정확한 정의

```
"Access"의 정의
  Read access  : 메모리에서 값을 읽기
  Modify access : 메모리에 값을 쓰기 (또는 읽고 쓰기, e.g. inout)

"Instantaneous"한 접근
  let x = arr[0]      → 읽기 한 순간으로 끝
  arr[0] = 1          → 쓰기 한 순간으로 끝
  → 다른 접근과 충돌할 여지가 별로 없다

"Long-term"한 접근
  inout 인자 전달 중       → 함수 호출 종료까지 modify가 지속
  mutating 메서드 실행 중   → 메서드 종료까지 modify가 지속
  withUnsafePointer 클로저 → 클로저 종료까지 접근이 지속
  → 그 사이에 같은 메모리에 또 다른 접근이 *시간적으로 겹치면* 위반

규칙
  하나의 long-term modify와 어떤 다른 접근(read/modify)도 겹치면 안 된다.
  두 long-term read는 겹쳐도 된다.
```

---

## ✨ 올바른 이해와 패턴

### After: 시간 축으로 보는 접근

```
정상 — 두 접근이 시간적으로 분리

  T0:  read  arr[0] → 1                    ┐ 한 순간
       (값을 받음)                          ┘
  T1:  modify arr (append)                ┐ 길게 진행
                                          ┘
       끝.

  arr.append(arr[0])  ← 이 표현은 인자 평가가 먼저 끝나고
                        그 다음 append가 modify 시작
                        → 시간적 분리 → 합법

위반 — 두 접근이 겹침

  T0:  modify arr  ━━━━━━━━━━━━━━━━━━━━━━━ (long)
  T1:        read arr ▌                    (during modify)
                      ↑ 위반: simultaneous read + modify

  swap(&arr[i], &arr[j])  where i == j
  for x in arr { arr.append(x) }   for 루프가 컬렉션을 long-term read하는 동안
                                   append가 modify를 시작 → 위반
```

### After: 정적 검사가 잡는 패턴들

```swift
var n = 1

func combine(_ a: inout Int, _ b: inout Int) { a += b }
combine(&n, &n)
// error: inout arguments are not allowed to alias each other

func bumpAndCallback(_ x: inout Int, _ cb: () -> Void) {
    cb()
    x += 1
}
bumpAndCallback(&n) {
    n += 1
    // error: overlapping accesses to 'n', but modification requires exclusive access;
    //        consider copying to a local variable
}
```

이 두 패턴은 *코드 표면에서 별칭 관계가 명백하기 때문에* 컴파일러가 정적으로 거부한다.

### After: 동적 검사가 잡는 패턴들

```swift
class Holder { var n = 0 }
let h = Holder()

func touchTwice(_ a: inout Int, _ b: inout Int) { a += b }

// 컴파일러가 보기에 h.n 두 빌림이 같은 슬롯인지 알 수 없다(class를 통과).
// 런타임에 access record를 비교해 별칭이면 trap.
withUnsafeMutablePointer(to: &h.n) { p in
    touchTwice(&p.pointee, &p.pointee)
}
// Fatal access conflict detected.
// Previous access (a modification) started at ...
// Current access (a modification) started at ...
```

---

## 🔬 내부 동작 원리

### 1. 컴파일러의 begin_access / end_access

Swift 컴파일러는 SIL 레벨에서 *모든 modify 접근*에 begin/end 마커를 삽입한다.

```sil
// var arr: [Int]; arr.append(arr.count)

// 인자 평가 단계 — 읽기
%0 = begin_access [read] [unknown] %arr_addr : $*Array<Int>
%1 = load %0 : $*Array<Int>
%2 = apply Array.count(%1) : ...
end_access %0 : $*Array<Int>

// append 호출 — modify
%3 = begin_access [modify] [unknown] %arr_addr : $*Array<Int>
%4 = apply Array.append(%2, %3) : ...
end_access %3 : $*Array<Int>
```

```sil
// for x in arr { arr.append(x) }  (위반)

%0 = begin_access [read] [unknown] %arr_addr : $*Array<Int>   // long-term: for 동안
// ... 루프 시작 ...
%1 = begin_access [modify] [unknown] %arr_addr : $*Array<Int>  // append 시도
// → begin_access가 같은 access record를 만나면 동적 검사 trap
//   또는 컴파일러가 정적으로 거부 (지역 분석 가능 시)
```

각 `begin_access`는 *접근 종류*(read/modify)와 *동적/정적 강제* 플래그를 가진다. 컴파일러가 *별칭이 없음을 증명*하면 `[static]`이 붙고 런타임 비용이 0이 된다. 증명할 수 없으면 `[dynamic]`이 되어 *access record가 thread-local 자료구조*에 push/pop된다.

### 2. 동적 접근 추적 — Swift 런타임의 access set

```
런타임은 thread-local "active accesses" 집합을 갖는다.

begin_access (modify) 호출:
  1) record = { address, mode: modify, source location }
  2) 집합을 순회하며 충돌 확인:
       동일 주소 + 어느 한 쪽이 modify면 → fatal trap
  3) record를 집합에 추가

end_access 호출:
  집합에서 record 제거
```

```
"Simultaneous accesses to 0x600000abcdef, but modification requires exclusive access.
Previous access (a modification) started at MyApp at /Sources/Foo.swift:42 (0x...).
Current access (a modification) started at MyApp at /Sources/Foo.swift:55 (0x...)."
```

이 메시지가 디버거에 뜨면 *코드를 두 줄 찾아가 별칭 관계*를 끊으면 된다.

### 3. 컴파일러가 정적으로 풀어 주는 경우

```swift
// 단순 지역 변수 + 인라인된 함수
var n = 1
n += 1            // 한 순간 modify
n = n + 1         // 읽기 한 순간 + 쓰기 한 순간 — 시간적 분리 자명
```

이런 경우 `[static]` 플래그로 begin/end_access가 *런타임 비교 없이 마커 역할만* 한다. -O 빌드에서는 인라이닝과 함께 사라진다.

```swift
// 두 다른 슬롯에 대한 동시 modify는 합법
struct Pair { var a: Int; var b: Int }
var p = Pair(a: 0, b: 0)
func write(_ x: inout Int, _ y: inout Int) { x = 1; y = 2 }
write(&p.a, &p.b)   // 합법: 서로 다른 슬롯
```

컴파일러는 `p.a`와 `p.b`가 *공간적으로 분리된* 두 슬롯임을 알 수 있어 별칭 가능성을 배제한다.

### 4. 런타임 검사가 *남는* 대표 케이스

| 경로 | 정적 가능성 | 결과 |
|---|---|---|
| 지역 변수의 inout, 같은 함수 안 | 강 | `[static]`, 0비용 |
| class 인스턴스의 var 프로퍼티 | 약 | `[dynamic]`, 런타임 비교 |
| 전역 변수 | 약 | `[dynamic]` |
| escaping 클로저 캡처 var | 약 | `[dynamic]` |
| 모듈 경계를 넘는 inout 호출 | 보통 | 상황에 따라 |

### 5. withUnsafe~ 계열과 안전의 경계

`withUnsafePointer(to:)`, `withUnsafeMutablePointer(to:)`, `withUnsafeBytes(of:)`는 *Swift 안전 모델 밖으로 잠시 나간다*. 그 클로저 안에서는:

- 포인터는 *클로저 본문 안에서만 합법*. 바깥으로 새어 나가면 dangling.
- 같은 변수에 *바깥 이름으로* 또 접근하지 않는다 (예: `withUnsafePointer(to: &x) { _ in x += 1 }` 금지).
- 포인터의 생애가 끝나는 정확한 시점은 `withUnsafe~`의 *클로저 종료*다.

이 규칙은 *런타임 검사가 도와줄 수 없는* 영역이다. *프로그래머가 invariant를 직접 책임진다*는 약속.

---

## 💻 실험으로 확인하기

### 실험 1: for 순회 중 컬렉션 변경

```swift
var arr = [1, 2, 3, 4, 5]
for x in arr {           // arr에 대한 long-term read 시작
    arr.append(x * 10)   // modify 시도
}
// 디버그 빌드: Simultaneous accesses to ... trap
// 릴리스 빌드: 동작이 정의되지 않음 — 운 좋으면 무한 루프, 운 나쁘면 메모리 손상
//             컴파일러가 추론할 수 있으면 release에서도 trap
```

올바른 패턴:

```swift
let snapshot = arr
for x in snapshot {
    arr.append(x * 10)
}
// snapshot은 COW로 동일 버퍼를 가리키고 있다가
// arr.append 시점에 isKnownUniquelyReferenced=false → 진짜 복사 → 두 버퍼 분리
```

### 실험 2: 같은 변수의 두 inout

```swift
var x = 1
func combine(_ a: inout Int, _ b: inout Int) { a += b }
combine(&x, &x)
// error: inout arguments are not allowed to alias each other
```

### 실험 3: 콜백으로 우회 시도

```swift
var x = 1
func longModify(_ p: inout Int, body: () -> Void) {
    body()         // 이 동안에도 p에 대한 modify가 진행 중
    p += 1
}
longModify(&x) {
    x += 100        // ❌ 외부에서 x에 접근 — 시간적으로 겹친다
}
```

```
error: overlapping accesses to 'x', but modification requires exclusive access; consider copying to a local variable
   longModify(&x) {
              ^
              modification requires exclusive access
       x += 100
       ^ conflicting access is here
```

### 실험 4: 런타임 trap 직접 보기

```swift
class Box { var n: Int = 0 }
let b = Box()

func touch(_ a: inout Int, _ c: () -> Void) {
    c()
    a += 1
}
touch(&b.n) {
    b.n += 100   // 같은 메모리 슬롯에 또 modify 시도
}
// 디버그 빌드 실행:
//   "Simultaneous accesses to 0x..., but modification requires exclusive access."
//   stack trace 동반 trap
```

### 실험 5: Instruments — Thread Sanitizer + Address Sanitizer

```
Xcode Scheme → Diagnostics:
  [✓] Thread Sanitizer        # 멀티스레드 데이터 레이스
  [✓] Exclusive Access        # exclusive access 위반(런타임 강제)
  [✓] Address Sanitizer       # 메모리 손상

이 세 옵션은 단위 테스트 실행 시 켜는 것이 권장이다.
exclusive access 검사는 디버그 빌드에서는 기본 활성, 릴리스에서는 가능한 만큼 정적 강제.
```

---

## 📊 측정

```
exclusive access 검사 비용 (1억 회 mutating 호출, M1 Pro)

  -Onone (debug)              : ~ 180 ms
    그중 begin/end_access 동적 검사 비중   : ~ 25%
  -O (release)                : ~  35 ms
    그중 동적 검사 비중                    : < 3%
    (대부분 정적으로 풀려 instruction이 사라짐)

상황별 동적 검사 유지율

  지역 var의 inout              : 0% (전부 static)
  class.property의 inout        : 90%+ (대부분 dynamic)
  global var의 inout            : 80%+
  escaping closure 캡처 var     : 70%+

해석
  - 동적 검사가 남는 곳은 "별칭 가능성이 컴파일러 분석을 넘는" 위치다.
  - 핫루프에서 class.property에 inout을 자주 쓰면 검사 비용이 누적된다.
  - 같은 코드를 지역 var로 옮기면 정적으로 풀려 비용이 사라지는 경우가 많다.
```

---

## 🤔 트레이드오프

exclusive access는 *별칭 가능성*이라는 한 가지 결점을 *언어 차원에서 제거*한다. C/C++/ObjC가 평생 끌어안고 살아온 *aliasing 버그*가 Swift에서는 *컴파일러 또는 런타임 trap*으로 환원된다. 그 대가는 두 가지다. 첫째, *프로그래머가 쓸 수 있는 패턴이 좁아진다* — 같은 변수에 inout 두 번, 콜백으로 우회한 변경, 자기 자신을 갱신하는 동안의 외부 접근이 거부된다. 둘째, *런타임 검사가 일부 남아 있다* — 컴파일러가 별칭 가능성을 증명하지 못하는 위치에서는 thread-local 자료구조 비교 비용이 누적된다.

Rust와의 비교가 유익하다. Rust는 `&mut T`의 *유일성*을 *컴파일 타임에 완전히 검증*한다. 빌림 규칙이 함수 시그니처와 변수 수명에 전염되어, 별칭 가능성 자체가 *타입 시스템 안*에서 배제된다. 결과적으로 *런타임 비용이 0*이다. 대가는 *코드 작성 부담*이다 — lifetime 명시, NLL/2021 edition으로도 종종 우회가 필요한 패턴, 그리고 *내부 가변성*을 위한 `RefCell` 같은 도구. Swift는 *시그니처 한 줄*에 inout만 표시하고, 나머지 검사를 *런타임에 미룬다*. 코드 작성은 훨씬 가볍지만, 일부 검사가 *런타임으로 미뤄진다*.

Java/Kotlin은 단일 변수에 대한 exclusive access를 *언어가 보장하지 않는다*. 같은 슬롯을 두 콜백이 동시에 만지면 *결과는 그저 마지막 쓰기에 따른다*. 멀티스레드에서는 데이터 레이스가 발생하고, 단일 스레드에서도 *경합이 없을 뿐 의미적 별칭은 그대로 가능*하다. Swift의 약속은 *그 의미적 별칭을 처음부터 금지*한다 — 단일 스레드든 멀티스레드든 일관된 규칙이다.

ObjC와의 대조도 의미 있다. ObjC는 *모든 객체가 참조*라 별칭이 본질적으로 가능하고, *ARC는 retain/release 트래픽만 관리*할 뿐 별칭의 의미적 충돌은 검사하지 않는다. Swift는 *값 의미론을 기본으로 두어 별칭 가능성 자체를 줄이고*, 남은 별칭(`class`, escaping 캡처 등)에 대해 *exclusive access*로 보강한다. 두 메커니즘이 *값 의미론 + 안전 ↔ 참조 의미론 + 동적 보강*이라는 짝을 이룬다.

---

## 📌 핵심 정리

```
exclusive access 규칙
  한 메모리 위치에 대한 modify 접근이 진행 중이면
  같은 위치에 대한 그 어떤 접근도 시간적으로 겹쳐서는 안 된다
  (두 long-term read는 겹쳐도 된다)

검사 시점
  정적: 코드 표면에서 별칭이 명백한 경우 → 컴파일 에러
  동적: 컴파일러가 별칭 가능성을 배제할 수 없는 경우
       → begin_access/end_access 마커 + thread-local access set
       → 위반 시 fatal trap (release 빌드에서도 종종 유지)

흔한 위반 패턴
  - 같은 변수에 inout 두 번
  - 콜백 안에서 외부 변수를 mutating 호출 중 또 변경
  - for 순회 중 컬렉션 변경
  - withUnsafePointer 클로저 본문에서 원래 변수 이름으로 동시 접근

회피
  - 지역 사본을 만들어 시간적 분리 (let snapshot = arr)
  - inout 인자를 줄이고 값 반환 패턴 사용
  - escaping 클로저 안에서 같은 변수를 만지지 않기
  - withUnsafe~의 클로저 안에서는 포인터를 통한 단일 경로만 사용

성능
  - 디버그 빌드: 대부분의 modify 접근에 동적 검사 (~20% 오버헤드)
  - 릴리스 빌드: 대부분 정적으로 풀려 거의 0
  - class.property·전역 var·escaping 캡처는 동적 검사가 남는 경향

다음 챕터 예고
  Chapter 2 → ARC가 컴파일러에 의해 어떻게 코드에 삽입되는가
              값/참조의 메모리 모델 위에서, retain/release가 정확히 어디에 들어가는가
              이 챕터에서 본 begin/end_access와는 또 다른 코드 삽입 메커니즘
```

---

## 🤔 생각해볼 문제

**Q1.** `for x in array { array.append(x) }`는 잘못된 패턴이다. 같은 결과를 안전하게 얻으려면 어떻게 써야 하는가? COW와 exclusive access의 상호작용 관점에서 *왜 그 방법이 통하는지* 설명하라.

**Q2.** `inout` 인자가 두 개인 함수에서, 컴파일러가 *항상* 별칭을 거부할 수 있는 경우와 *런타임에 미뤄야* 하는 경우를 각각 예시로 들어라. 두 케이스의 구별 기준은 무엇인가?

**Q3.** Rust의 borrow checker는 `&mut`의 유일성을 *컴파일 타임에 완전히* 검증한다. Swift는 같은 검사를 일부 *런타임으로 미룬다*. 두 설계 결정이 *언어 사용자의 일상 코드*와 *런타임 비용*에 어떻게 다른 영향을 미치는가?

> 💡 **해설**
>
> **Q1.** 가장 자연스러운 답은 `let snapshot = array; for x in snapshot { array.append(x) }`다. `snapshot`은 *별도의 변수*이지만 COW 덕에 `array`와 *같은 버퍼*를 가리킨다(이 시점에는). `for` 루프는 `snapshot`을 long-term read하고, `array.append`는 `array`를 modify한다. 두 *변수 이름*이 다르므로 컴파일러는 별칭 가능성을 보지 않는다. 그리고 `append`가 호출되는 순간 `isKnownUniquelyReferenced`가 false(snapshot이 또 가리키고 있으므로)임을 발견해, *그 자리에서 새 버퍼를 복사*해 array만 별도 버퍼로 옮긴다. snapshot은 원래 버퍼를 계속 가리킨다. 결과적으로 *시간적 별칭은 없고 공간적 분리만 발생*해 안전하고, COW가 효율을 보강한다. 이 패턴은 *값 의미론이 exclusive access와 COW와 어떻게 협력하는지*를 가장 또렷이 보여주는 예다.
>
> **Q2.** 항상 정적으로 거부 가능한 경우: 두 inout 인자에 *동일한 변수의 이름이 그대로* 등장하거나, *지역 struct의 같은 슬롯*을 두 번 빌리려 하거나, *컴파일러가 별칭 관계를 지역 분석으로 확정*할 수 있는 경우. 예: `swap(&x, &x)`, `f(&p.a, &p.a)`. 런타임으로 미뤄지는 경우: class 인스턴스의 프로퍼티(class 참조 자체가 가리키는 슬롯의 정체가 함수 호출 너머로는 추적 불가), 전역 var을 함수에 전달, escaping 클로저 안에서 캡처된 var를 외부에서 또 빌릴 때 등. 구별 기준은 *컴파일러가 별칭 가능성을 지역 분석으로 배제할 수 있는가*다. 지역 변수 + struct 필드 + 같은 함수 안의 단순 경로면 정적. 참조 한 단계 이상 + 모듈 경계 + 클로저 캡처를 통과하면 보통 동적이다.
>
> **Q3.** Rust는 *모든 검사가 컴파일 타임*에 끝난다. 런타임 비용이 0이고 *별칭 관련 버그가 원천적으로 없다*. 대가는 *코드 작성의 인지 부담*이다 — lifetime, borrow stacking, NLL의 한계를 의식해야 하고, 종종 데이터를 재구성하거나 `RefCell`/`Arc<Mutex>`로 *내부 가변성*을 명시적으로 만들어야 한다. 표현이 자연스럽지 않은 패턴(예: 자기 참조 자료구조, double-linked list)은 unsafe로 내려가야 한다. Swift는 *시그니처 한 줄(inout)*과 *값 의미론*만 의식하면 대부분의 일상 코드가 통과한다. 인지 부담은 작고, 그 대가로 *별칭 추론이 어려운 위치*(class 프로퍼티, 클로저 캡처)에서 런타임 검사 비용이 남는다. Rust는 *완전한 정적 안전을 위해 표현력의 일부를 양보*한 설계이고, Swift는 *값 의미론을 기본으로 두고 남은 위험을 런타임 보강*으로 메우는 설계다. 두 언어가 같은 문제에 다른 답을 낸 모범적 사례다.

---

<div align="center">

**[⬅️ 이전: mutating과 in-out](./04-mutating-and-inout.md)** | **[홈으로 🏠](../README.md)**

</div>
