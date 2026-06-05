# some vs any — 같은 프로토콜, 정반대의 디스패치

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `some P`와 `any P`는 같은 자리에서 무엇이 다른가? *문법 설탕*인가 *의미 차이*인가?
- 컴파일러가 두 키워드를 보고 *SIL을 어떻게 다르게* 생성하는가?
- `some`이 "불투명 반환 타입(opaque return type)"이라 불리는 이유는?
- `func foo() -> some P`와 `func foo<T: P>() -> T`의 차이는 무엇인가?
- 언제 some을 쓰고 언제 any를 써야 하는가? 결정의 기준은?

---

## 🔍 왜 이게 존재하는가

### 문제: "프로토콜을 만족하는 어떤 타입"이라는 표현은 두 가지 의미를 갖는다

```swift
// 1. 호출자가 타입을 선택한다 (제네릭)
func first<T: Collection>(_ c: T) -> T.Element? { c.first }

// 2. 함수가 타입을 결정하고 숨긴다 (불투명)
func makeShape() -> some Shape { Circle(r: 1) }

// 3. 런타임에 결정되며 박싱된다 (존재)
func anyShape() -> any Shape { Circle(r: 1) }
```

세 표현 모두 "Shape를 만족하는 어떤 타입"을 말한다. 그러나 *의미와 비용*은 전혀 다르다. 누가 타입을 결정하느냐, 컴파일러가 그 타입을 알고 있느냐, 호출 지점에서 정적 디스패치가 가능하느냐가 갈린다.

```
타입 정보의 흐름:

[제네릭 <T: P>]
  호출자가 T를 결정한다
  컴파일러는 호출 지점별로 T를 안다
  → 특수화 가능, 정적 디스패치

[some P]  (불투명 반환)
  함수 본문이 T를 결정해 숨긴다
  호출자는 T를 모르지만, *고정된 어떤 한 타입*이라는 사실은 안다
  컴파일러는 함수 정의 시점에 T를 안다 (인라인 가능)
  → 정적 디스패치 (호출자 입장에서 T가 무엇인지 모르지만 컴파일러는 안다)

[any P]  (존재)
  값이 들어오는 시점마다 다른 T일 수 있다 (이종 컬렉션 가능)
  컴파일러는 T를 모름 (런타임 메타데이터 필요)
  → 동적 디스패치 (witness table + existential container)
```

`some`이 등장하기 전(Swift 5.1 이전)에는 *반환 위치에서 "어떤 한 가지 타입"이라고 말할 방법*이 없었다. 제네릭은 호출자가 결정, `any`는 박싱. 중간 지점이 비어 있었다. SwiftUI의 `body`가 *한 가지 뷰 트리이지만 그 정확한 타입은 끔찍하게 복잡*한 패턴을 위해 `some View` 표기가 필요했다.

---

## 😱 잘못된 이해

### Before 1: "some과 any는 같은 의미인데 새 키워드만 추가된 것"

이 오해는 가장 흔하다. 둘은 *서로 다른 시점에 도입*되었고 *완전히 다른 디스패치 방식*을 만든다.

```swift
let a: any Shape = Circle()    // 박싱 (witness + existential)
let s: some Shape = Circle()   // 컴파일 에러 (지역 변수에선 일반적으로 불가)
                               // some은 *반환 타입과 인자 타입*의 위치에서 의미
```

`some`은 변수 타입 어노테이션이 아니라 *반환 타입과 인자 타입의 위치 한정자*다. "이 위치의 타입은 고정된 하나지만 호출자에게는 숨겨진다"는 뜻이다.

### Before 2: "some은 제네릭과 같다"

```swift
func a() -> some Shape { Circle() }
func b<T: Shape>() -> T { ... }   // 컴파일 에러: T를 결정할 수 없음
```

`b`는 *호출자가 T를 결정*해야 하는데 호출자가 어떻게 결정할까? 반환 타입을 외부에서 강제할 수 없으므로 이 형태는 부적절하다. `some`은 *함수가 T를 결정하고 호출자는 모른다*. 둘은 정보의 흐름이 정반대다.

```swift
// 의미 정리
func generic<T: P>(arg: T) -> Void    // 호출자가 T 결정 (입력 위치)
func opaque() -> some P                // 함수가 T 결정 (출력 위치)
func existential() -> any P            // 런타임 박스 (입출력 어디든)
```

Swift 5.7부터는 `some`을 *인자 위치*에도 쓸 수 있게 확장되었고(`func foo(s: some P)`), 이는 `<T: P>` 제네릭 인자의 짧은 표기다. 의미상 입력 위치의 `some`은 제네릭과 동일하지만 출력 위치의 `some`은 *opaque return*의 의미 그대로다.

### Before 3: "any가 SIL에서 무거우면 some은 SIL에서 가볍다"

옳지만 *왜* 그런지가 중요하다. 가벼움의 정체는 "*박싱이 없다*"가 아니라 "*컴파일러가 구체 타입을 안다*"이다. 구체 타입을 알면 inline, 인라인, 특수화 등 일련의 최적화가 가능해진다. 같은 witness table 호출이라도 some 경로에서는 디바이러얼라이즈된 직접 호출로 풀린다.

---

## ✨ 올바른 이해와 패턴

### After 1: 두 키워드의 의미를 한 줄로

```
some P
  "어떤 하나의 P 채택 타입 — 함수 본문이 결정하고 호출자는 모른다"
  컴파일 시 정해진 단일 타입 (호출자에게만 숨겨짐)
  → 정적 디스패치, 인라인 가능, 박싱 없음

any P
  "P를 채택한 어떤 값 — 런타임에 매번 다른 타입일 수 있다"
  컴파일러는 구체 타입을 모름, 런타임 메타데이터로 다룸
  → 동적 디스패치, existential container 박싱
```

### After 2: 결정 규칙

```
호출자가 타입을 정해야 한다 (입력)
  → <T: P> 제네릭 또는 some P (인자 위치, Swift 5.7+)

함수가 타입을 정해 숨긴다 (출력)
  → some P (불투명 반환)
  → 예: SwiftUI body, 복잡한 합성 타입을 외부에 노출 안 함

런타임에 매번 다른 타입이 올 수 있다 (이종 컬렉션, 동적 디스패치 필요)
  → any P
  → 예: [any Shape], any Error, 플러그인 시스템

PAT(associatedtype 있는 프로토콜)의 호출 결과를 잡아야 한다
  → 가능하면 some, Swift 5.7+ any 가능하나 비용 큼
```

### After 3: 같은 코드가 어떻게 다른 SIL을 만드는가

```swift
protocol Shape { func area() -> Double }
struct Circle: Shape {
    let r: Double
    func area() -> Double { .pi * r * r }
}

// 패턴 A: any
func sumA(_ ss: [any Shape]) -> Double {
    ss.reduce(0) { $0 + $1.area() }
}

// 패턴 B: some (제네릭 인자로 풀림, Swift 5.7+)
func sumB(_ ss: [some Shape]) -> Double {
    ss.reduce(0) { $0 + $1.area() }
}

// 패턴 C: 명시 제네릭
func sumC<S: Shape>(_ ss: [S]) -> Double {
    ss.reduce(0) { $0 + $1.area() }
}
```

A와 (B, C)는 *완전히 다른 SIL*을 만든다.

```
A의 SIL (핵심):
  open_existential_addr ...
  witness_method #Shape.area ...
  apply ...
  → 매 원소마다 witness 룩업 + 박싱된 값 추출

B / C의 SIL (특수화 후):
  function_ref @specialized_sum_Circle ...
  apply ...
  → Circle.area가 직접 호출되거나 인라인됨
```

`[some Shape]`는 *균질 컬렉션*이다 — 배열의 모든 원소가 같은 타입 S여야 한다. 이종 컬렉션이 필요하면 `[any Shape]`가 필요하다. 이 차이는 단순한 디스패치 비용이 아니라 *표현력의 차이*다.

---

## 🔬 내부 동작 원리

### 1. some의 SIL — 구체 타입이 살아 있다

```swift
protocol Greeter { func greet() -> String }
struct Hello: Greeter {
    func greet() -> String { "hi" }
}

func make() -> some Greeter {
    Hello()
}

func use() {
    let g = make()
    print(g.greet())
}
```

```
sil hidden @$s4main4makeQryF : $@convention(thin) () -> @out Hello {
                                                         ↑
                                  실제 반환 타입이 Hello로 그대로 노출됨
                                  (외부에서는 some으로 보이지만 컴파일러는 알고 있음)
}

sil hidden @$s4main3useyyF : $@convention(thin) () -> () {
bb0:
  // make() 호출 결과를 Hello로 받음
  %0 = alloc_stack $Hello
  %1 = function_ref @$s4main4makeQryF : ...
  apply %1(%0) : ...

  // greet() 호출은 일반 정적 호출
  %2 = function_ref @$s4main5HelloV5greetSSyF : ...
  apply %2(...) : ...
  ...
}
```

`@out Hello`가 보인다. 외부 인터페이스 시그니처에는 `some Greeter`로 표기되지만, SIL은 `Hello`를 보고 있다. `use()`는 `greet`을 *직접 호출*한다. witness table을 거치지 않는다. 이것이 some의 정적 디스패치다.

### 2. any의 SIL — existential 박싱

```swift
func make() -> any Greeter {
    Hello()
}

func use() {
    let g = make()
    print(g.greet())
}
```

```
sil hidden @$s4main4makeAA7Greeter_pyF : $@convention(thin) () -> @out any Greeter {
bb0(%0 : $*any Greeter):
  %1 = init_existential_addr %0 : $*any Greeter, $Hello
  %2 = struct $Hello ()
  store %2 to %1 : $*Hello
  return
}

sil hidden @$s4main3useyyF : $@convention(thin) () -> () {
bb0:
  // make()가 existential을 채워줌
  %0 = alloc_stack $any Greeter
  %1 = function_ref @$s4main4makeAA7Greeter_pyF : ...
  apply %1(%0) : ...

  // greet() 호출 — 박싱을 풀고 witness method
  %2 = open_existential_addr immutable_access %0 : $*any Greeter to ...
  %3 = witness_method ...
  apply %3(%2) : ...
  ...
}
```

분명한 두 가지 차이가 보인다. (1) 반환은 `@out any Greeter`이고 본문에서 `init_existential_addr`이 호출된다. (2) 호출 측은 `open_existential_addr + witness_method`로 메서드를 부른다. 양쪽 모두 *런타임 비용*을 의미한다.

### 3. 인자 위치의 some — 제네릭과 같다

```swift
func sayHi(_ g: some Greeter) {
    g.greet()
}

// 이것은 다음과 동등:
func sayHi<T: Greeter>(_ g: T) {
    g.greet()
}
```

SIL을 보면 정확히 같은 코드가 생성된다. 인자 위치의 `some`은 *제네릭 인자의 짧은 표기*다. 컴파일러는 *호출 사이트별로 특수화*를 시도한다. witness table 룩업은 비특수화 경로의 안전망이고, 핫패스는 정적 호출로 풀린다.

### 4. 반환 위치의 some — 진정한 opaque

```swift
func make() -> some Greeter {
    if Bool.random() { return Hello() }
    else { return Hello() }   // 모두 같은 타입이어야 함
}
```

`some` 반환은 *함수가 항상 같은 단일 타입을 반환*한다는 약속이다. 본문에서 분기마다 다른 타입을 반환하려 하면 컴파일 에러다. 이 제약 덕분에 컴파일러는 *함수 정의 시점에 단일 타입을 결정*할 수 있고 호출자에게 숨길 수 있다.

```swift
func wrong() -> some Greeter {
    if Bool.random() { return Hello() }
    else { return Bonjour() }
    // ❌ 분기 반환 타입이 다름
}
```

분기마다 다른 타입을 반환하려면 `any Greeter`가 필요하다. 이 제약의 부재가 표현력 차이의 본질이다.

### 5. SwiftUI body가 some View인 이유

```swift
struct MyView: View {
    var body: some View {
        VStack {
            Text("Hello")
            Image(systemName: "star")
            Button("Tap") {}
        }
    }
}
```

`body`의 실제 타입은 `VStack<TupleView<(Text, Image, Button<Text>)>>` 같은 끔찍한 합성 타입이다. 이 타입을 사용자에게 노출하지 않으면서도 *컴파일러는 알고 있어* 정적 디스패치와 인라인이 가능하다. SwiftUI의 zero-cost 추상화는 some View 덕분이다. 만약 `any View`였다면 매 뷰가 박싱되어 SwiftUI의 핵심 성능 모델이 깨진다.

---

## 💻 실험으로 확인하기

### 실험 1: some과 any의 SIL 직접 비교

```swift
// some_vs_any.swift
protocol P { func f() }

struct Impl: P {
    let v: Int
    func f() { print(v) }
}

@inline(never)
func someReturn() -> some P { Impl(v: 1) }

@inline(never)
func anyReturn() -> any P { Impl(v: 1) }

@inline(never)
func useSome() { someReturn().f() }

@inline(never)
func useAny() { anyReturn().f() }
```

```bash
swiftc -emit-sil -O some_vs_any.swift | swift demangle > out.sil

# useSome 안:
#   function_ref Impl.f
#   apply
#   → 정적 호출

# useAny 안:
#   open_existential_addr + witness_method
#   apply
#   → 동적 호출
```

### 실험 2: 어셈블리 차이

```bash
swiftc -emit-assembly -O some_vs_any.swift > out.s

grep -A 15 useSome out.s
# 직접 call _$s4main4ImplV1fyyF 같은 호출이 보임

grep -A 15 useAny out.s
# init_existential + open + witness 관련 코드, 그리고 간접 호출
```

### 실험 3: 성능 측정

```swift
import Foundation

protocol P { func compute() -> Int }
struct Impl: P {
    let v: Int
    func compute() -> Int { v &* v }
}

@inline(never)
func bench<T: P>(_ x: T, n: Int) -> Int {
    var s = 0
    for _ in 0..<n { s &+= x.compute() }
    return s
}

@inline(never)
func benchAny(_ x: any P, n: Int) -> Int {
    var s = 0
    for _ in 0..<n { s &+= x.compute() }
    return s
}

let x = Impl(v: 3)
let n = 10_000_000

var t = Date()
_ = bench(x, n: n)
print("generic (some):", Date().timeIntervalSince(t))

t = Date()
_ = benchAny(x, n: n)
print("any:", Date().timeIntervalSince(t))

// 예상 (M1, -O):
//   generic: ~0.003 s  (특수화 + 인라인)
//   any:     ~0.080 s  (witness call, 박싱은 한 번만)
```

### 실험 4: 반환 위치의 some 제약

```swift
protocol Container { func count() -> Int }

struct ListA: Container { func count() -> Int { 1 } }
struct ListB: Container { func count() -> Int { 2 } }

// 컴파일 에러: 분기 반환 타입 다름
func make(_ flag: Bool) -> some Container {
    if flag { return ListA() }
    else    { return ListB() }
}

// any로는 가능
func makeAny(_ flag: Bool) -> any Container {
    if flag { return ListA() }
    else    { return ListB() }
}
```

이 차이가 *언제 some이 안 되고 any가 필요한가*의 본질이다.

---

## 📊 측정

```
같은 호출, 다른 표기 (M1 Pro, -O, 10M iter, 함수 본문 짧음)

  some / generic (특수화 + 인라인)  :  ~5 ms      (호출 자체가 사라짐)
  some / generic (특수화, 인라인 X)  :  ~30 ms     (witness 룩업 제거)
  any (small inline)                :  ~80 ms
  any (heap-boxed)                  :  ~400 ms   (박싱 비용 포함)

메모리
  some 반환: 호출자가 미리 준비한 구체 타입 sizeof만 사용
  any 반환:  5+ 워드 container + (큰 값이면) 힙 박스

핵심 함의
  - some은 단순 키워드 절약이 아니라 디스패치 패러다임의 전환
  - SwiftUI 같은 라이브러리는 some 없이는 성능 모델을 유지할 수 없었음
  - any가 등장하는 모든 자리는 박싱/witness 비용의 후보
  - 핫패스에는 some, 이종 컬렉션 같은 진짜 동적 경우에만 any
```

---

## 🤔 트레이드오프

```
some 채택의 이득
  ✅ 정적 디스패치, 인라인 가능, 특수화 가능
  ✅ 박싱 없음 → ARC 트래픽 없음
  ✅ 복잡한 합성 타입을 외부에 숨김 (캡슐화)
  ✅ SwiftUI 스타일의 표현력 + 성능 양립
  ❌ 분기마다 다른 타입 반환 불가 (단일 타입 제약)
  ❌ 이종 컬렉션 표현 불가
  ❌ 함수 시그니처를 보고 정확한 타입을 추론하기 어려움 (외부에서)

any 채택의 이득
  ✅ 이종 컬렉션 가능 [any P]
  ✅ 런타임에 타입 결정 가능 (플러그인, IoC 컨테이너)
  ✅ 분기마다 다른 타입 반환 가능
  ❌ existential container 박싱 비용
  ❌ 큰 타입의 힙 박싱 추가 비용
  ❌ witness table 룩업이 매 호출마다 발생
  ❌ 인라인/특수화 차단

선택의 결정 트리
  반환에서 단일 타입을 숨기고 싶다 → some
  인자에서 짧은 제네릭 표기 → some
  이종 컬렉션이 필요 → any
  분기마다 다른 타입 → any
  PAT가 있고 컬렉션이 필요 → any (Swift 5.7+) 또는 type erasure
  핫패스의 다형 호출 → 가능하면 some
```

---

## 📌 핵심 정리

```
some
  의미: "함수가 정해 숨기는 어떤 한 타입"
  반환 위치: opaque return type, 단일 타입 강제
  인자 위치: 제네릭의 짧은 표기 (Swift 5.7+)
  디스패치: 정적, 인라인 가능, 박싱 없음
  SIL: 구체 타입이 살아있어 function_ref로 직접 호출

any
  의미: "P를 채택한 어떤 값, 매번 다를 수 있음"
  위치: 어디든
  디스패치: 동적, witness_method, existential container
  SIL: init_existential / open_existential, 박싱

같은 코드가 정반대 비용
  some Shape       → 호출 0~수 ns
  any Shape (작은) → 수십 ns
  any Shape (큰)   → 100+ ns + 힙 박싱

SwiftUI body가 some View인 이유
  복잡한 합성 타입을 캡슐화하면서 정적 디스패치 유지
  any였다면 SwiftUI의 zero-cost 모델 깨짐

결정 기준
  컴파일러가 단일 타입을 알 수 있는가?
   ├─ 예 → some
   └─ 아니오 → any (또는 type erasure 패턴)

다음 문서 예고
  06 → 프로토콜 익스텐션 디스패치의 함정
       기본 구현이 정적 디스패치라 오버라이드되지 않는 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** SwiftUI의 `body`는 `some View`로 선언된다. 만약 SwiftUI가 `any View`로 설계되었다면 어떤 일이 일어났을까? 성능과 표현력 양면을 고려해 답하라.

**Q2.** 다음 코드는 컴파일되는가, 안 되는가? 그 이유는?

```swift
protocol Animal { func sound() -> String }
struct Dog: Animal { func sound() -> String { "woof" } }
struct Cat: Animal { func sound() -> String { "meow" } }

func random() -> some Animal {
    Bool.random() ? Dog() : Cat()
}
```

**Q3.** `[any Shape]`와 `[some Shape]`는 같은 자료를 담을 수 있는가? 표현력과 메모리 측면에서 어떻게 다른가?

> 💡 **해설**
>
> **Q1.** 성능 측면: 모든 View 인스턴스가 existential container(5+ 워드)로 박싱되고, 큰 합성 뷰는 힙 박싱되어 *프레임당 수천 개의 박스 할당/해제*가 일어난다. SwiftUI의 다이아 그래프 diffing은 view identity와 type identity에 의존하는데 existential 박싱이 끼면 *타입 비교가 런타임으로 옮겨가* 비용이 폭증한다. 표현력 측면: any View였다면 분기마다 다른 뷰 타입을 반환할 수 있어 코드가 더 자유로워 보였겠지만, 실제로는 *컴파일러가 뷰의 정확한 트리 구조를 알아야 diffing 알고리듬이 영리하게 동작*하므로 표현력의 자유는 일시적 이득에 그쳤을 것이다. 결국 SwiftUI는 some View를 통해 (1) 컴파일러가 정확한 트리를 보면서 (2) 사용자에게는 끔찍한 합성 타입을 숨기고 (3) 정적 디스패치와 인라인을 유지하는 균형을 찾았다. 분기마다 다른 뷰가 필요할 때는 `AnyView`라는 *type erasure 래퍼*를 명시적으로 쓰게 해서 박싱 비용을 사용자가 자각하게 만들었다.
>
> **Q2.** *컴파일되지 않는다*. `some Animal`은 *단일 타입을 반환*해야 한다는 제약을 갖는데, 분기 두 곳이 각각 `Dog`와 `Cat`을 반환하므로 컴파일러가 단일 타입을 결정할 수 없다. 에러 메시지는 대략 "function declares an opaque return type 'some Animal', but the return statements in its body do not have matching underlying types"가 된다. 해결책: (1) `any Animal`로 바꿔 런타임 박싱 허용, (2) `AnyAnimal`이라는 type erasure 래퍼를 만들어 단일 타입으로 만든 뒤 some으로 반환, (3) 분기 자체를 호출자로 끌어올려 각 분기가 별도 함수에서 some으로 반환되게 함. 일반적으로 SwiftUI 같은 도메인에서는 (3)이 권장되고, 진짜 동적 결정이 필요하면 (1)을 쓴다.
>
> **Q3.** *같은 자료를 담는 능력이 다르다*. `[any Shape]`는 *이종*(heterogeneous)을 담을 수 있다 — Circle, Square, Triangle을 같은 배열에 섞을 수 있다. 각 원소가 existential container로 표현되어 슬롯 크기는 5+ 워드 고정이고, 큰 원소는 힙 박싱된다. `[some Shape]`는 *균질*(homogeneous)이다 — 배열 안의 모든 원소가 *같은 한 가지 타입*이어야 한다. 컴파일러가 그 타입을 알기 때문에 슬롯 크기는 정확히 `MemoryLayout<S>.stride`다. 메모리: same Shape의 균질 배열이 압도적으로 작고 캐시 친화적이다. 표현력: any가 더 자유롭다. 또 한 가지 차이: `[some Shape]`의 some은 사실상 제네릭이므로 *호출 사이트가 타입을 정한다* — 즉 `let arr: [some Shape] = [Circle()]`처럼 이미 한 타입으로 결정된 자료만 받을 수 있고, 한 변수에 여러 타입을 섞을 수 없다. 진짜 다형 컬렉션은 any가 강제된다.

---

<div align="center">

**[⬅️ 이전: Existential Container](./04-existential-container.md)** | **[다음: 프로토콜 익스텐션 디스패치 ➡️](./06-extension-dispatch.md)**

</div>
