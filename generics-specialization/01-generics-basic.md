# 제네릭 기본 — 타입 파라미터, 프로토콜 제약, where 절의 정체

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Swift의 제네릭은 Java의 제네릭과 본질적으로 무엇이 다른가?
- `<T: Equatable>`이라 쓸 때, 컴파일러는 어떤 정보를 함수 호출 지점으로 함께 보내는가?
- `where` 절은 단순한 가독성 도구인가, 아니면 서로 다른 표현력을 가지는가?
- 제네릭 함수는 정말로 모든 호출 지점에서 같은 함수인가, 다른 함수인가?
- 제네릭이 "추상화 비용 없음"을 약속할 수 있는 근거는 어디에 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "같은 알고리즘, 다른 타입"을 어떻게 표현할 것인가

```swift
// 문제 상황 1: 타입별로 함수를 복제해야 한다면
func minInt(_ a: Int, _ b: Int) -> Int { a < b ? a : b }
func minDouble(_ a: Double, _ b: Double) -> Double { a < b ? a : b }
func minString(_ a: String, _ b: String) -> String { a < b ? a : b }
// → 알고리즘은 동일한데 타입만 다르다. 복붙 코드가 누적된다.

// 문제 상황 2: Any를 쓰면 타입 안전성을 잃는다
func minAny(_ a: Any, _ b: Any) -> Any {
    // a < b 를 어떻게 호출하지? Any에는 < 가 없다.
    // 캐스팅을 손으로 해야 하고, 런타임에 실패할 수 있다.
}

// 문제 상황 3: 프로토콜 타입으로 받으면 박싱 비용
func minComparable(_ a: any Comparable, _ b: any Comparable) -> any Comparable {
    // any Comparable은 existential container로 박싱된다.
    // 또한 a와 b가 서로 다른 타입일 수도 있다 (Int vs String) — 이게 비교 가능한가?
}
```

```
Swift의 제네릭이 풀어야 하는 요구사항:
  [1] 한 번 작성, 여러 타입에 적용
  [2] 컴파일 타임 타입 안전성 (Any 같은 비검사 캐스팅 금지)
  [3] 박싱 없이 (existential 비용 없이) 원래 타입의 메서드를 호출
  [4] 호출 지점마다 "이 T는 어떤 타입인가"가 정적으로 결정

해결: 타입 파라미터 + 프로토콜 제약
  func min<T: Comparable>(_ a: T, _ b: T) -> T
  → T라는 "타입 변수"가 호출자에 의해 채워진다
  → T: Comparable 이라는 제약이 < 메서드 호출을 정당화한다
  → 컴파일러는 호출자가 어떤 T를 썼는지 알 수 있다 (정적)
```

---

## 😱 잘못된 이해

### Before: 제네릭은 Java/C#처럼 "런타임 타입 소거"다

```swift
// ❌ 잘못된 이해
// "Swift의 <T>는 Java의 <T>와 같다. 컴파일 후엔 그냥 Object/Any가 된다."

// ✅ 실제:
// Swift의 제네릭은 런타임 타입 소거가 아니다.
// 컴파일러는 호출 지점에서 T가 무엇인지를 두 가지 방법으로 처리한다:
//   [A] 특수화(specialization)가 가능하면 → T별 전용 함수를 생성
//   [B] 특수화가 불가능하면 → "런타임 타입 메타데이터 + witness table"을 인자로 전달
// 둘 다 박싱이 아니다. 인자는 여전히 원래 타입(예: Int)으로 직접 전달된다.
```

### Before: `<T: Equatable>`은 단지 "T가 Equatable이어야 한다"는 표시일 뿐

```swift
// ❌ 잘못된 이해
// "이건 그냥 컴파일 타임 검사 마커야. 런타임에는 사라져."

// ✅ 실제:
// T: Equatable이라는 제약은 컴파일러에게
// "Equatable의 witness table을 함께 전달해라" 라고 지시한다.
// 즉 일반적인 제네릭 호출의 ABI는 다음과 같다:
//   func foo<T: Equatable>(_ x: T)
//   → ABI: foo(x, T의 메타타입, T의 Equatable witness table)
// 호출자는 호출 시 이 세 가지를 모두 push해서 넘긴다.
// 이걸 통해 함수 안에서 x == y 같은 호출이 정당해진다.
```

### Before: `where` 절은 가독성용 별칭이다

```swift
// ❌ 잘못된 이해
// func f<T: Equatable & Hashable>(_ x: T)
// func f<T>(_ x: T) where T: Equatable, T: Hashable
// "이 둘은 100% 같다. 그냥 보기 좋게 쓴 것."

// ✅ 실제:
// 단순 프로토콜 제약은 두 형태가 동치이지만,
// where 절은 "더 복잡한 관계"를 표현할 수 있다:
//   - 연관 타입에 대한 제약: where T.Element: Comparable
//   - 두 타입의 동등성: where T.Element == U.Element
//   - 부등호 형태: where T.Index == Int
// 이런 표현은 <T: ...> 슬롯에 끼울 방법이 없다.
// 즉 where는 "꺾쇠 안에 안 들어가는 제약"을 위한 출구다.
```

---

## ✨ 올바른 이해와 패턴

### After: 제네릭 함수의 정체 — "타입 파라미터 + 제약 + 본문"

```swift
// 가장 단순한 형태
func identity<T>(_ x: T) -> T {
    return x
}
// T에는 아무 제약이 없다 → 본문에서 T의 값에 대해 할 수 있는 일도 없다
// (대입, 반환, 변수 저장은 가능 — 값을 들고 다닐 뿐)

// 제약을 추가하면 "능력"이 생긴다
func areEqual<T: Equatable>(_ a: T, _ b: T) -> Bool {
    return a == b   // T: Equatable 덕분에 == 호출 가능
}

// 여러 타입 파라미터
func pair<A, B>(_ a: A, _ b: B) -> (A, B) {
    return (a, b)
}

// 복합 제약 — & 로 결합
func sortedFirst<T: Comparable & Hashable>(_ xs: [T]) -> T? {
    Set(xs).sorted().first
}
```

### After: where 절의 진짜 표현력

```swift
// 사례 1: 연관 타입(associated type)에 대한 제약
func sumAll<C: Collection>(_ c: C) -> Int where C.Element == Int {
    c.reduce(0, +)
}
// "Collection을 받되 그 원소가 Int인 경우만"
// → C.Element == Int 는 꺾쇠 안에 표현할 방법이 없다

// 사례 2: 두 제네릭 파라미터의 연관 타입을 동일하게 묶기
func zipSum<A: Collection, B: Collection>(_ a: A, _ b: B) -> [A.Element]
    where A.Element == B.Element, A.Element: Numeric {
    zip(a, b).map { $0 + $1 }
}

// 사례 3: 익스텐션에서 조건부 확장
extension Array where Element: Numeric {
    func total() -> Element { reduce(0, +) }
}
// [Int]에는 total()이 있지만 [String]에는 없다
// → 조건부 conformance / 조건부 메서드
```

### After: 제네릭은 호출 지점마다 다르게 컴파일될 수 있다

```swift
func describe<T>(_ x: T) -> String { "\(x)" }

// 호출 지점 1
describe(42)        // T = Int   로 결정
// 호출 지점 2
describe("hello")   // T = String 로 결정

// 컴파일러의 선택:
// [경로 A — 특수화 가능]
//   describe<Int>(_:), describe<String>(_:) 두 개의 전용 함수를 만든다
//   각 호출 지점에서 그 전용 함수를 직접 호출 (정적 분기)
//
// [경로 B — 특수화 불가능]
//   describe<T>(_:)의 "범용 버전" 한 개만 둔다
//   호출 시 T의 메타타입과 witness table을 함께 넘긴다
//   본문에서는 메타타입을 통해 간접적으로 동작 (런타임 분기)
//
// 특수화 가능 여부 = 호출자가 컴파일 시점에 T를 안다 + 본문이 호출자에게 보인다(@inlinable 등)
// 다음 문서 02에서 이 분기를 상세히 본다.
```

---

## 🔬 내부 동작 원리 — 컴파일러가 제네릭을 다루는 두 방식

### 1. 비특수화(unspecialized) 호출의 ABI

```swift
// 모듈 경계로 인해 특수화가 안 되는 경우의 SIL (단순화)
sil hidden @$s4Demo8areEqualySbx_xtSQRzlF : $@convention(thin)
    <T where T : Equatable> (@in_guaranteed T, @in_guaranteed T) -> Bool {
bb0(%0 : $*T, %1 : $*T):
  // 핵심: T가 무엇인지 정적으로 모르기 때문에
  //  - 인자가 in_guaranteed 로 주소 전달됨 (크기를 모르므로 값이 아닌 포인터)
  //  - == 호출은 witness_method로 분기
  %2 = witness_method $T, #Equatable."==" : <Self where Self : Equatable>
       (Self.Type) -> (Self, Self) -> Bool : $@convention(witness_method: Equatable)
       <τ_0_0 where τ_0_0 : Equatable> (@in_guaranteed τ_0_0, @in_guaranteed τ_0_0,
                                         @thick τ_0_0.Type) -> Bool
  %3 = apply %2<T>(%0, %1, ...) : ...
  return %3
}
```

```
포인트:
  [1] 인자가 @in_guaranteed (T의 크기를 모르므로 포인터)
  [2] == 가 witness_method 디스패치로 풀림
  [3] 호출자는 T의 메타타입을 묵시적으로 전달 (calling convention)
  [4] T가 Int든 String이든 같은 함수가 동작 — "런타임 다형성"
```

### 2. 특수화(specialized) 호출의 ABI

```swift
// 같은 함수를 -O로 컴파일하면
sil shared [noinline] @$s4Demo8areEqualySbx_xtSQRzlFSi_Tg5 :
    $@convention(thin) (Int, Int) -> Bool {
bb0(%0 : $Int, %1 : $Int):
  // T = Int 로 굳어짐
  %2 = builtin "cmp_eq_Int64"(%0, %1) : $Builtin.Int1
  %3 = struct $Bool (%2)
  return %3
}
```

```
포인트:
  [1] 인자가 값(@in 아님)으로 직접 전달
  [2] == 가 컴파일러 빌트인으로 인라인
  [3] witness table 인자 없음
  [4] Int 전용 — 다른 타입에 못 씀

SIL 이름의 Tg5 접미사 = "Generic specialization" (자동 생성된 특수화 함수)
다음 문서 02에서 [specialized] 어트리뷰트와 generic_specialize를 본격적으로 다룬다.
```

### 3. 호출자(Caller) 코드 비교

```swift
let a = 1, b = 2
let r = areEqual(a, b)

// 비특수화 호출:
//   alloc_stack $Int
//   store %a to %stack
//   alloc_stack $Int
//   store %b to %stack
//   metatype $@thick Int.Type
//   witness_method Int, Equatable conformance
//   apply areEqual<Int>(%stackA, %stackB, ...witness_table...)
//   → 6~10개의 인스트럭션

// 특수화 호출:
//   apply areEqual_Int_specialized(%a, %b)
//   → 1개의 인스트럭션 (인라인되면 0개)
```

### 4. 다른 언어와의 비교

```
Rust monomorphization:
  → 모든 호출 지점에서 무조건 특수화 (코드 크기 폭발 감수)
  → fn foo<T>(x: T) 가 foo_Int, foo_String 등으로 갈라짐

C++ templates:
  → 헤더에 본문이 있어야 하고, 인스턴스화 시 코드 생성
  → Rust와 비슷한 monomorphization 모델

Java/Kotlin type erasure:
  → 런타임에 <T>가 사라지고 Object가 됨
  → 박싱 필요, 원시 타입 못 씀, instanceof T 불가
  → 한 메서드, 모든 타입 — Swift의 "비특수화 경로"와 비슷하지만 박싱이 추가됨

Swift:
  → 기본적으로 비특수화 (witness 전달) 가능
  → -O 시 가능한 호출 지점부터 특수화
  → 박싱은 강제되지 않음 — 인자는 원래 타입의 포인터/값으로 전달
  → "최고의 두 세계" 시도: Rust처럼 빠를 수도, Java처럼 유연할 수도
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 함수의 두 가지 SIL

```bash
# demo.swift
cat > demo.swift << 'EOF'
public func areEqual<T: Equatable>(_ a: T, _ b: T) -> Bool {
    return a == b
}

public let r1 = areEqual(1, 2)
public let r2 = areEqual("a", "b")
EOF

# 비최적화 SIL — 비특수화 함수가 보임
swiftc -emit-sil demo.swift | swift demangle | grep -A 5 "areEqual"

# 최적화 SIL — 호출 지점별 특수화 함수가 보임
swiftc -emit-sil -O demo.swift | swift demangle | grep "specialized"
# 결과 예시:
#   sil shared [noinline] @specialized areEqual<A>(_:_:) [with A = Int]
#   sil shared [noinline] @specialized areEqual<A>(_:_:) [with A = String]
```

### 실험 2: where 절의 표현력 확인

```swift
// 같은 의미를 가진 두 선언
func a1<T: Comparable>(_ x: T, _ y: T) -> Bool { x < y }
func a2<T>(_ x: T, _ y: T) -> Bool where T: Comparable { x < y }
// → 컴파일 결과 동일

// 꺾쇠로 표현 불가능 — where만 가능
func sumElements<C: Collection>(_ c: C) -> C.Element
    where C.Element: Numeric {
    c.reduce(0 as C.Element, +)
}
// "C.Element: Numeric"은 C 자체에 대한 제약이 아니라
// "C의 연관 타입(Element)"에 대한 제약 → where 절 필수
```

### 실험 3: 호출 지점이 다르면 SIL 함수도 다르다

```swift
// demo.swift
public func wrap<T>(_ x: T) -> [T] { [x] }

public let a = wrap(1)        // T = Int
public let b = wrap("hello")  // T = String
public let c = wrap(3.14)     // T = Double
```

```bash
swiftc -emit-sil -O demo.swift | swift demangle | grep "specialized wrap"
# 출력:
#   sil shared @specialized wrap<A>(_:) [with A = Int]
#   sil shared @specialized wrap<A>(_:) [with A = String]
#   sil shared @specialized wrap<A>(_:) [with A = Double]
# → 호출 지점마다 별개의 특수화 함수 생성
```

---

## 📊 측정

```
실험: areEqual<T: Equatable> 을 Int 1억 번 호출

[비특수화] (-Onone 또는 모듈 경계 너머)
  실행 시간       : ~ 350 ms
  주요 비용       : witness table 인덱싱, in_guaranteed 포인터 우회

[특수화] (-O, 모듈 내)
  실행 시간       : ~  35 ms (10배 빠름)
  주요 비용       : 거의 없음 (builtin == 으로 인라인됨)

[일반 == 직접 호출 (제네릭 아님)]
  실행 시간       : ~  35 ms
  → 특수화된 제네릭과 사실상 동일 = "zero-cost abstraction" 달성

코드 크기:
  비특수화만:  1개 함수 (모든 T에 공유)
  특수화 폭주: 호출 지점마다 N개 함수 → 바이너리 증가
  → Swift는 절충점: 특수화 후보를 휴리스틱으로 선별
```

---

## 🤔 트레이드오프

```
타입 파라미터 + 제약 모델의 장점:
  ✅ 한 번 작성, 다양한 타입에 적용
  ✅ 컴파일 타임에 타입 안전 (Any 캐스팅 없음)
  ✅ 박싱 강제 없음 — 특수화 시 원시 타입 그대로
  ✅ 제약을 통한 표현력 (where 절로 복잡한 관계 표현)

단점:
  ❌ 비특수화 경로에서는 witness 호출 비용
  ❌ 특수화는 모든 호출 지점이 본문을 봐야 함 (모듈 경계 문제)
  ❌ 코드 크기 증가 (특수화 폭주)
  ❌ 에러 메시지가 길어진다 (제약 추론 실패)

언제 제네릭을 쓸 것인가:
  - "동일 알고리즘, 여러 타입" — 컬렉션, 비교, 변환
  - 호출자가 타입을 알아야 의미 있는 API
  - 박싱 비용을 피해야 하는 핫 패스

언제 existential(any P)을 쓸 것인가:
  - 이질적 컬렉션 ([any Animal])
  - 반환 타입을 호출자가 알 필요 없을 때
  - 동적 다형성이 필요할 때
  → 03 문서에서 본격적으로 비교
```

---

## 📌 핵심 정리

```
제네릭 = "타입 파라미터를 가진 일반화된 함수/타입"
  Swift는 Java의 타입 소거와 다르다 — 박싱이 강제되지 않음
  Rust monomorphization과 다르다 — 항상 특수화하지 않음
  → 비특수화(witness 전달) + 특수화(코드 복제) 의 혼합

타입 파라미터의 ABI
  비특수화: T의 메타타입 + witness table을 함수 인자로 전달
            본문에서 witness_method로 동적 분기
  특수화:   T를 콘크리트 타입으로 굳혀 전용 함수 생성
            인자는 값으로 직접 전달, == 등은 builtin으로 인라인

제약(constraint)의 의미
  T: P → "P의 witness table을 함께 전달"
  본문에서 P의 메서드 호출이 정당해짐

where 절의 진짜 가치
  단순 제약은 <T: P>와 동치
  연관 타입 제약 (T.Element: Q), 등호 제약 (T.Index == Int),
  두 제네릭 파라미터의 연관 타입 묶기는 where만 가능

호출 지점 = 컴파일 결정 지점
  같은 함수라도 호출 지점마다 다른 SIL이 생길 수 있다 (특수화)
  컴파일러는 호출자가 본문을 볼 수 있는지에 따라 결정

다음 문서 예고
  02 → 단형화(specialization)가 정확히 어떻게 일어나는가
       SIL의 [specialized], generic_specialize 인스트럭션, zero-cost의 메커니즘
```

---

## 🤔 생각해볼 문제

**Q1.** Swift의 제네릭은 "박싱하지 않는다"는 약속을 어떻게 지키는가? Java의 `<T>`가 박싱을 강제하는 것과 비교해 핵심 차이를 설명하라.

**Q2.** `func f<T: Equatable>(_ x: T)`와 `func f(_ x: any Equatable)`는 표면적으로 비슷해 보인다. 호출자/피호출자 관점에서 어떤 차이가 생기는가?

**Q3.** `where T.Element == Int`라는 제약은 왜 꺾쇠 안에 표현할 수 없는가? 컴파일러 입장에서 이 제약을 표현하기 위해 어떤 정보가 필요한가?

> 💡 **해설**
>
> **Q1.** Java의 제네릭은 컴파일 후 타입 정보가 소거되고 모든 `T`가 `Object`로 변환된다. 이 모델에서는 `T`가 `int` 같은 원시 타입이면 `Integer`로 박싱해야만 `Object` 슬롯에 들어갈 수 있다. 따라서 박싱은 "Object 균일성"이라는 ABI 요구로부터 강제된다. Swift는 다른 길을 택했다. 컴파일러는 비특수화 경로에서도 인자를 `Object`로 균일화하지 않고, 대신 "T의 크기/정렬을 모르는 채로 포인터를 받는다"는 ABI를 정의한다(`@in_guaranteed`). 즉 함수는 T를 직접 다루지 않고, 함께 전달된 "value witness table"(타입의 size/align/copy/destroy 함수 포인터)을 통해 T의 메모리 레이아웃을 다룬다. 이로써 Int든 String이든 원래 표현 그대로 함수에 전달되며, 박싱은 발생하지 않는다. 특수화 경로에서는 아예 T가 콘크리트 타입으로 굳어 일반 함수와 같다. 두 경로 모두에서 "Object 균일성"이 필요 없으므로 박싱 없는 제네릭이 가능해진다.
>
> **Q2.** `<T: Equatable>` 형은 정적 다형성이다. 호출자는 호출 시점에 T가 어떤 타입인지 알고, 컴파일러는 그 정보를 함수 호출 ABI에 묶어 보낸다(메타타입 + witness table). 본문에서 `==`는 그 witness table을 통해 호출되거나 특수화되면 builtin으로 인라인된다. 두 인자는 반드시 같은 T여야 한다(`f(1, "x")` 불가). 반면 `any Equatable`은 동적 다형성이다. 인자는 existential container(3워드 버퍼 + 메타데이터 + witness table)로 박싱된다. 두 인자가 서로 다른 타입일 수 있다(`f(1)` 한 번, `f("x")` 한 번처럼 호출은 가능). 그러나 `any Equatable`은 Self-referencing이라 `==(any Equatable, any Equatable)` 같은 함수를 직접 만들 수 없다(Swift 5.7 이전 PAT 제약처럼 사용 불가). 호출자 비용도 다르다 — 전자는 호출 비용 낮고 코드 크기는 커질 수 있다. 후자는 호출 비용 높고 코드는 한 벌이다. 03 문서에서 자세히 비교한다.
>
> **Q3.** 꺾쇠 안의 제약은 "타입 파라미터 자체"에 직접 거는 형태로 설계되었다. `<T: Comparable>`는 "T는 Comparable이다"를 단언한다. 그런데 `T.Element == Int`라는 제약은 T 자체가 아니라 T의 **연관 타입**(associated type)에 대한 단언이다. 컴파일러가 이를 처리하려면 (1) T가 어떤 프로토콜의 연관 타입을 가지는지 알아야 하고(예: `Collection`), (2) 그 연관 타입을 끌어와 `Int`와 동등성 검사를 해야 한다. 꺾쇠 문법은 "타입 식별자 + 콜론 + 프로토콜" 형태에 묶여 있어 이런 복잡한 표현을 끼울 자리가 없다. `where` 절은 이름 그대로 별도의 제약 절을 두어, 임의의 타입 표현식(`T.Element`, `T.Index.Stride` 등)을 좌변에, 임의의 관계(`:`, `==`)와 표현식을 우변에 둘 수 있게 한다. 컴파일러는 where 절을 시그니처에 추가 제약으로 흡수해 단형화 시 함께 검사한다. 결국 where는 "꺾쇠로 표현 불가능한 제약을 위한 분리된 슬롯"이다.

---

<div align="center">

**[다음: 단형화(Specialization) ➡️](./02-monomorphization.md)**

</div>
