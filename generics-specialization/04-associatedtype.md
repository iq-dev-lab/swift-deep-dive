# associatedtype — PAT 제약과 Self, existential 사용의 역사적 금기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `associatedtype`은 제네릭 파라미터와 무엇이 다른가?
- 왜 Swift 5.6 이전에는 `Collection`을 변수 타입으로 쓸 수 없었는가?
- "Self or associated type requirements" 에러 메시지의 정확한 의미는?
- Swift 5.7의 some/any 개선은 이 제약을 어떻게 풀었는가?
- PAT(protocol with associated types)는 컴파일러 입장에서 왜 어려운가?

---

## 🔍 왜 이게 존재하는가

### 문제: "원소 타입을 가진 컨테이너"를 어떻게 표현할까

```swift
// 우리가 원하는 것: 어떤 원소 타입이든 받는 컨테이너 추상화
protocol Container {
    var count: Int { get }
    subscript(i: Int) -> ??? { get }  // ← 무엇을 반환하는가?
}
```

```
시도 A: 원소 타입을 제네릭 파라미터로
  protocol Container<T> { ... }  // Swift 5.7 이후엔 가능 (primary associated type)
  → 그러나 초기 Swift에는 "프로토콜에 제네릭 파라미터" 자체가 없었다

시도 B: 원소 타입을 Any로
  subscript(i: Int) -> Any
  → 타입 안전성 상실, 캐스팅 폭주

시도 C: associatedtype
  protocol Container {
    associatedtype Element
    var count: Int { get }
    subscript(i: Int) -> Element { get }
  }
  → 채택 타입이 Element가 무엇인지 "스스로" 결정
  → struct Stack<T>: Container { typealias Element = T; ... }
```

```
associatedtype의 의미:
  "이 프로토콜을 채택하는 각 타입은 Element라는 연관된 타입을 가진다"
  → 채택 타입마다 Element가 다를 수 있다
  → Stack<Int>의 Element는 Int, Set<String>의 Element는 String
  → 그러나 "프로토콜 자체"는 Element를 결정하지 않는다 (열려 있음)
```

---

## 😱 잘못된 이해

### Before: associatedtype은 그냥 typealias다

```swift
// ❌ 잘못된 이해
// "associatedtype Element 는 typealias Element 와 비슷해. 별칭일 뿐."

// ✅ 실제:
// associatedtype은 "프로토콜이 채택 타입에 요구하는 타입 슬롯"이다.
// 채택 타입이 typealias Element = ConcreteType 으로 이 슬롯을 채운다.
// 컴파일러는 채택 타입을 볼 때 이 슬롯이 채워졌는지 확인한다.
// 즉 PAT는 일종의 "타입 수준 함수" — Container를 채택하면 Element가 정해진다.
```

### Before: `let xs: Container = ...` 가 안 되는 건 단순 버그다

```swift
// ❌ 잘못된 이해
// "왜 Collection을 변수 타입으로 못 쓰지? Apple이 좀 더 잘 만들지 그랬어."

// ✅ 실제:
// 이건 버그가 아니라 본질적인 어려움이었다.
// 만약 let xs: Container = ... 가 가능하다면:
//   let xs: Container = [1, 2, 3]   // Element는 Int
//   let ys: Container = ["a", "b"]  // Element는 String
//   // xs와 ys는 모두 Container 타입 → 같은 타입?
//   func add(_ a: Container, _ b: Container) -> Container { ... }
//   add(xs, ys)   // Element 충돌!
// 컴파일러는 Element를 "타입 정보 어딘가에" 담아야 하지만,
// Container 타입에는 Element 정보가 없다 (감춰져 있음).
// → existential은 이 문제를 풀기 어려웠다.
```

### Before: Self도 associatedtype의 일종이다

```swift
// ❌ 잘못된 이해
// "associatedtype Self 같은 거구나"

// ✅ 실제:
// Self는 명시적으로 선언하지 않지만 모든 프로토콜에 암묵적으로 존재한다.
// "이 프로토콜을 채택한 콘크리트 타입 자신"을 가리킨다.
// 예: protocol Equatable { static func ==(lhs: Self, rhs: Self) -> Bool }
// 여기서 Self == 가 두 인자가 "같은 콘크리트 타입"이어야 함을 강제한다.
// any Equatable 에서는 두 값의 콘크리트 타입이 다를 수 있어
// Self 제약이 위반될 수 있다 → 그래서 == 사용 불가 (역사적으로).
```

---

## ✨ 올바른 이해와 패턴

### After: associatedtype 채택 패턴

```swift
protocol Container {
    associatedtype Element
    var count: Int { get }
    mutating func add(_ x: Element)
    subscript(i: Int) -> Element { get }
}

// 채택 1: typealias 명시
struct IntBag: Container {
    typealias Element = Int   // 명시
    var items: [Int] = []
    var count: Int { items.count }
    mutating func add(_ x: Int) { items.append(x) }
    subscript(i: Int) -> Int { items[i] }
}

// 채택 2: 컴파일러가 추론
struct StringBag: Container {
    // typealias 생략 — add의 인자 타입에서 Element = String 추론
    var items: [String] = []
    var count: Int { items.count }
    mutating func add(_ x: String) { items.append(x) }
    subscript(i: Int) -> String { items[i] }
}

// 채택 3: 제네릭 타입에서
struct Bag<T>: Container {
    var items: [T] = []
    var count: Int { items.count }
    mutating func add(_ x: T) { items.append(x) }
    subscript(i: Int) -> T { items[i] }
    // Element = T로 자동 추론
}
```

### After: where 절로 associatedtype에 제약

```swift
// "Element가 Equatable인 Container만 받는다"
func contains<C: Container>(_ c: C, _ x: C.Element) -> Bool
    where C.Element: Equatable {
    for i in 0..<c.count {
        if c[i] == x { return true }
    }
    return false
}

// 두 Container의 Element가 같음을 강제
func append<A: Container, B: Container>(_ a: inout A, _ b: B)
    where A.Element == B.Element {
    for i in 0..<b.count {
        a.add(b[i])
    }
}
```

### After: Swift 5.7 — some/any가 PAT를 풀다

```swift
// Swift 5.6 이전 — 이런 코드 불가능
func process(_ c: Container) { ... }  // ❌ "Protocol can only be used as generic constraint"

// 우회 1: 제네릭 함수 (정적)
func process<C: Container>(_ c: C) { ... }

// 우회 2: Type-erased wrapper (수동 박싱)
struct AnyContainer<E>: Container {
    typealias Element = E
    private let _count: () -> Int
    private let _add: (E) -> Void
    private let _get: (Int) -> E
    init<C: Container>(_ c: C) where C.Element == E { ... }
    var count: Int { _count() }
    ...
}

// Swift 5.7 이후 — some / any 가능
func process(_ c: some Container) { ... }   // 정적 (제네릭 슈가)
func process(_ c: any Container) { ... }    // 동적 (existential, PAT도 허용)
// any Container에서도 c.count, c[i] 같은 호출이 허용
```

### After: Primary associated type (Swift 5.7+)

```swift
// 프로토콜에 "주요" 연관 타입을 선언
protocol Container<Element> {
    associatedtype Element
    var count: Int { get }
    subscript(i: Int) -> Element { get }
}

// 사용
let xs: some Container<Int> = [1, 2, 3]
let ys: any Container<String> = ["a", "b"]

// 효과:
// Element를 제네릭 슬롯처럼 지정 가능
// 이질적 컬렉션에서도 Element 정보가 시그니처에 보존
// Java/C#의 List<T>와 비슷한 사용감
```

---

## 🔬 내부 동작 원리 — 왜 PAT가 어려웠는가

### 1. Existential container의 자기 참조 문제

```
프로토콜 Equatable의 ==:
  static func ==(lhs: Self, rhs: Self) -> Bool

문제: any Equatable로 박싱하면
  let a: any Equatable = 1
  let b: any Equatable = "hello"
  a == b ?

  Self == lhs:Int, rhs:String → 같은 Self가 아님 → ABI 깨짐

해결 (5.6 이전): any Equatable로는 == 호출 불가
  ┌─────────────────────────────────────────────┐
  │ Protocol 'Equatable' can only be used as a │
  │ generic constraint because it has Self or  │
  │ associated type requirements                │
  └─────────────────────────────────────────────┘

해결 (5.7+): "self-conforming protocol"의 부분 완화
  any Equatable: Equatable 가 일부 시나리오에서 자동 conform
  단, 두 any Equatable 값의 == 비교는 여전히 두 콘크리트 타입이 같을 때만 true
```

### 2. associatedtype의 ABI 표현

```
Container를 채택한 콘크리트 타입은 컴파일 시 다음을 생성:
  - Element를 채운 typealias (or 추론)
  - Container의 witness table:
    [vtable for count, add, subscript]
    [Element의 type metadata 포인터]   ← 이게 추가됨

비특수화 generic 호출:
  func contains<C: Container>(_ c: C, _ x: C.Element) -> Bool

ABI:
  contains(
    @in_guaranteed c: C,
    @in_guaranteed x: C.Element,
    %meta_C,
    %witness_C_Container
  )

본문에서 C.Element 타입 정보 얻는 법:
  associated_type_metadata #Container.Element from %witness_C_Container
  → witness table에서 Element의 metadata 포인터 추출
```

### 3. Existential container가 PAT를 못 담은 이유

```
any P (P가 PAT가 아닌 경우):
  [3워드 buffer | metadata | witness_table]
  → witness_table은 P의 메서드 vtable
  → 메서드 호출 가능

any Container (PAT):
  [3워드 buffer | metadata | witness_table_for_Container]
  → witness_table_for_Container 안에는 Element의 metadata 위치 정보가 있음
  → 그런데 Container의 "함수 시그니처"에 Element가 등장한다:
       subscript(i: Int) -> Element
  → 반환 타입이 콘크리트 타입에 따라 달라짐
  → existential 호출자 입장에서 "반환된 값의 타입"이 모호함
  → 5.6 이전: 그냥 금지
  → 5.7+: Element를 박싱해 반환 (또는 primary associated type으로 노출)
```

### 4. Swift 5.7의 "Implicit existential opening"

```
Swift 5.7 SE-0352: Implicit Opened Existentials
  func feed(_ animal: any Animal) {
      animal.eat()  // 5.7+: 컴파일러가 자동으로 콘크리트 타입을 "연다"
  }

내부:
  call_existential_method(animal, Animal.eat)
  → 컴파일러가 animal의 metadata에서 콘크리트 타입을 꺼내
  → 그 타입으로 임시 제네릭 호출처럼 dispatch

효과:
  PAT 프로토콜에 대해서도 eat() 같은 기본 메서드 호출이 가능해짐
  단, 반환 타입에 Self/Element가 등장하면 여전히 박싱 필요
```

---

## 💻 실험으로 확인하기

### 실험 1: PAT 프로토콜의 existential 사용 변화

```swift
// Swift 5.6 이전
protocol Container {
    associatedtype Element
    var count: Int { get }
}
let xs: Container = ...  // ❌ ERROR
// "Protocol 'Container' can only be used as a generic constraint
//  because it has Self or associated type requirements"

// Swift 5.7 이후
let xs: any Container = ...      // ✅ OK
print(xs.count)                   // OK — Element가 시그니처에 없는 메서드
// let e = xs[0]                   // Element 타입이 모호 → 박싱 필요
```

### 2. Primary associated type 사용

```swift
// 5.7+
protocol Container<Element> {
    associatedtype Element
    var count: Int { get }
    subscript(i: Int) -> Element { get }
}

let xs: any Container<Int> = ...
let first = xs[0]   // first: Int — Element가 시그니처에 명시되어 OK
```

### 실험 3: SIL에서 witness table의 associated type 확인

```bash
cat > demo.swift << 'EOF'
protocol Container {
    associatedtype Element
    var count: Int { get }
}
struct IntBag: Container {
    typealias Element = Int
    var count: Int { 0 }
}
EOF

swiftc -emit-sil -O demo.swift | swift demangle | grep -A 10 "sil_witness_table.*IntBag"
# 결과:
# sil_witness_table hidden IntBag: Container {
#   associated_type Element: Int    ← associated type entry
#   method #Container.count!getter: ...
# }
```

### 실험 4: AnyContainer type-erasure 패턴

```swift
// 5.6 이전 시대의 정석
struct AnyContainer<E>: Container {
    typealias Element = E
    private let _count: () -> Int
    private let _at: (Int) -> E
    
    init<C: Container>(_ c: C) where C.Element == E {
        _count = { c.count }
        _at = { c[$0] }
    }
    
    var count: Int { _count() }
    subscript(i: Int) -> E { _at(i) }
}

let bag1: AnyContainer<Int> = AnyContainer(IntBag(items: [1,2,3]))
let bag2: AnyContainer<Int> = AnyContainer(MyOtherBag(...))
// 같은 AnyContainer<Int> 타입 → 같은 변수에 다른 콘크리트 담을 수 있음
// 그러나 클로저 캡처와 박싱 비용이 있음 → any Container<Int>로 대체 가능 (5.7+)
```

---

## 📊 측정

```
실험: 1백만 번 Container.subscript(i: Int) -> Element 호출

[제네릭 호출, 특수화됨]                       ~ 5 ms
  contains<C: Container>(...) — direct call

[any Container<Int> (5.7+, primary type)]    ~ 35 ms (7배)
  witness_method 호출, Element=Int 박싱 없음

[any Container (5.6+, Element 모름)]         ~ 50 ms (10배)
  witness_method + Element 박싱 (Element가 다른 타입일 수 있음)

[AnyContainer<Int> wrapper]                  ~ 40 ms
  클로저 호출 비용 + 박싱

메모리:
  [SomeContainer<Int>]:    8 byte / element
  [any Container<Int>]:    40 byte / element + 힙 박스 (큰 타입)
  [AnyContainer<Int>]:     수 워드 (클로저 ref 등)
```

---

## 🤔 트레이드오프

```
PAT (associatedtype) 선택:
  ✅ 채택 타입이 Element를 자유롭게 결정
  ✅ 컴파일 시 타입 안전 유지
  ✅ 제네릭 함수 시그니처가 깔끔 (Container 하나로 표현)
  ❌ 5.6 이전 existential 불가 — 변수 타입으로 못 씀
  ❌ 5.7+ 에서도 Element가 노출 안 되면 사용 제한
  ❌ where 절 복잡도 증가

Primary associated type (5.7+) 선택:
  ✅ Java/C#의 List<T>처럼 사용감
  ✅ existential에서도 Element 노출
  ✅ some Container<Int> / any Container<Int> 양쪽 사용 가능
  ❌ 채택 타입 수정 필요 없음 (primary 지정은 프로토콜 측)
  ❌ ABI 변경 — 라이브러리 측 신중

제네릭 파라미터 vs associatedtype:
  protocol Foo<T> ≠ protocol Foo { associatedtype T }  (의미는 비슷하지만 ABI 다름)
  primary associated type은 둘을 잇는 다리
  → "프로토콜의 T는 채택 타입이 정한다 + 시그니처에 노출"

언제 PAT를 쓸 것인가:
  컬렉션 추상화 (Element)
  변환기 패턴 (Input → Output)
  팩토리 패턴 (Self를 반환)

언제 PAT를 피할 것인가:
  단순 인터페이스 (메서드 호출만) — 그냥 일반 프로토콜
  여러 PAT가 얽힌 복잡한 시그니처 — 가독성 ↓

비교 — Java의 wildcard:
  Java: List<? extends Number> — wildcard로 부분적 타입 정보 보존
  Swift PAT: any Container<some Numeric> — 좀 더 명시적, 박싱 비용 보임
```

---

## 📌 핵심 정리

```
associatedtype = "프로토콜이 채택 타입에 요구하는 타입 슬롯"
  채택 타입이 typealias 또는 추론으로 이 슬롯을 채움
  Self도 암묵적 associatedtype의 일종

"Self or associated type requirements" 제약 (역사)
  5.6 이전: PAT 프로토콜은 변수 타입으로 사용 불가
  이유: existential container에 Element 정보를 담을 표준 방법이 없었음
  메서드 시그니처에 Self/Element가 등장하면 호출자가 반환 타입을 모름

Swift 5.7의 해결책
  some/any 키워드 명시 → 정적/동적 의도 분리
  Implicit opened existentials → any P에서도 메서드 호출 가능
  Primary associated type → any Container<Int> 같은 표현
  → "PAT를 가진 프로토콜도 1급 시민으로"

ABI 메커니즘
  비특수화 제네릭은 witness table에 associated type metadata 포인터를 포함
  본문에서 C.Element 타입 정보는 witness table에서 추출
  특수화되면 모두 콘크리트 타입으로 굳어 사라짐

Type-erasure wrapper (AnyContainer)
  5.7 이전엔 PAT existential의 표준 대체
  클로저 캡처로 콘크리트 타입을 숨김
  5.7+에서는 any Container<E>로 대체 가능

다음 문서 예고
  05 → 모듈 경계에서 특수화가 안 되는 이유와 해결
       @inlinable, @usableFromInline, @_specialize 실전 활용
       라이브러리 작성자가 zero-cost 제네릭을 보장하는 방법
```

---

## 🤔 생각해볼 문제

**Q1.** "Self or associated type requirements" 에러가 떴을 때 어떤 우회 방법들이 있었는가? 각 방법의 장단점을 비교하라.

**Q2.** `protocol Container<Element>` (primary associated type)와 `protocol Container { associatedtype Element }` 는 채택 타입 측에서 보면 거의 같은 일을 한다. 그러나 사용자 측에서는 다르다. 왜인가?

**Q3.** `Equatable`은 PAT는 아니지만 `Self`를 가진다. `any Equatable`이 5.7 이전에 변수 타입으로 사용 가능했는지, 그리고 그 변수에서 `==` 호출이 가능했는지 정확히 설명하라.

> 💡 **해설**
>
> **Q1.** 5.7 이전 시대에 PAT existential 우회법은 셋이었다. (1) 제네릭 함수: `func process<C: Container>(_ c: C)` — 가장 깔끔, 호출자가 콘크리트 타입을 알아야 함, 특수화 가능. 단점은 동질적 인자(이질적 컬렉션 불가). (2) Type-erased wrapper: `AnyContainer<E>` 같은 박스로 콘크리트 타입을 숨김. 클로저 캡처 또는 vtable 클래스 패턴으로 구현. 장점은 같은 `AnyContainer<E>` 타입에 다른 콘크리트 담기 가능. 단점은 작성 보일러플레이트가 크고 (모든 메서드 wrap), 클로저 호출 비용 발생. Apple stdlib도 `AnySequence`, `AnyHashable` 등을 이렇게 만들었다. (3) PAT를 포기하고 enum으로 가능한 타입을 나열 — 확장성 ↓. 5.7 이후엔 (1)+`some` 또는 `any Container<E>`로 대부분 대체된다. AnyContainer 패턴은 여전히 유용한 경우가 있다 — Equatable Self 같은 더 까다로운 제약을 우회할 때.
>
> **Q2.** 채택 타입 측에서 `Container<Element>`는 단순히 `associatedtype Element`를 "주요"로 선언한 것일 뿐이다. `IntBag: Container`라 채택하고 `typealias Element = Int`나 추론으로 채우는 절차는 동일하다. 그러나 사용자 측에서 차이가 크다. (a) `let xs: any Container = ...`는 Element 정보 없음 → `xs[0]`의 타입이 박싱된 형태. (b) `let xs: any Container<Int> = ...`는 Element=Int를 시그니처에 노출 → `xs[0]: Int` 직접 사용. (c) `func f(_ c: some Container<Int>)`는 제네릭 함수 슈가, Element=Int 콘크리트로 굳어 특수화 친화적. 즉 primary associated type은 "프로토콜이 사용자에게 노출할 핵심 타입 파라미터"를 선언하는 슬롯이다. 모든 associated type을 primary로 둘 필요는 없다 — 사용자가 자주 지정하고 싶은 것만 primary로 노출하면 된다. Swift stdlib의 `Sequence<Element>`, `Collection<Element>` 등이 5.7에서 이렇게 업데이트됐다.
>
> **Q3.** `Equatable`은 `associatedtype`은 없지만 `static func ==(lhs: Self, rhs: Self) -> Bool` 에서 `Self`를 사용한다. 5.7 이전에는 "Self를 사용하는 프로토콜도 PAT와 같은 카테고리로 분류"되어 `let x: any Equatable = ...` 같은 표현이 금지되었다 — 정확히 같은 "Self or associated type requirements" 에러. 따라서 변수 타입으로 사용 자체가 불가능했다. 5.7부터는 `any Equatable` 변수 선언이 허용된다. 그러나 `==` 호출은 미묘하다. `let a: any Equatable = 1; let b: any Equatable = 1; a == b`는 5.7+에서 호출 가능하지만, 두 값의 콘크리트 타입이 다르면 `false`를 반환한다(런타임에 메타데이터 비교). 두 값이 모두 `Int`(1)이면 `true`, 한쪽이 `Int(1)`, 다른 쪽이 `Double(1.0)`이면 `false`. 즉 컴파일러가 "self-conforming"이라 부르는 도우미를 자동 생성해, existential 두 개를 받아 런타임에 콘크리트 타입을 비교하고 같으면 진짜 == 호출, 다르면 false 반환하는 디스패치를 한다. 단 모든 PAT/Self 프로토콜이 self-conform되는 건 아니다 — `Hashable`은 5.0부터 자동, 사용자 정의 PAT는 여전히 제한이 많다.

---

<div align="center">

**[⬅️ 이전: 제네릭 vs Existential](./03-generic-vs-existential.md)** | **[다음: 제네릭 성능 ➡️](./05-generic-performance.md)**

</div>
