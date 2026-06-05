# property wrapper / result builder — 컴파일러가 코드를 재작성하는 방식

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `@propertyWrapper`는 컴파일 시점에 코드를 어떻게 변환하는가? `_x`, `$x`, `x`의 정체는?
- SwiftUI의 `@State`는 어떻게 "값이 변하면 뷰가 갱신되는" 마법을 만드는가?
- `@Binding`은 어떻게 두 뷰가 같은 값을 공유하게 하는가?
- `@resultBuilder`는 본문의 식들을 어떻게 하나의 값으로 합치는가? SwiftUI `body`와 SwiftUI `ViewBuilder`의 관계는?
- 매크로(`#macro`)와 property wrapper, result builder는 어떻게 다른 종류의 메타프로그래밍인가?

---

## 🔍 왜 이게 존재하는가

### 문제 1: 같은 보일러플레이트가 모든 프로퍼티에 반복된다

```swift
class User {
    private var _name: String = ""
    var name: String {
        get { _name }
        set {
            assert(!newValue.isEmpty, "must not be empty")
            _name = newValue
        }
    }

    private var _email: String = ""
    var email: String {
        get { _email }
        set {
            assert(newValue.contains("@"), "must be email")
            _email = newValue
        }
    }
}
```

검증, 로깅, 캐싱, undo 추적 같은 동작이 프로퍼티마다 반복되면 보일러플레이트가 누적된다. `@propertyWrapper`는 이 패턴을 **재사용 가능한 타입**으로 추상화하고, 컴파일러가 사용 지점에 적용한다.

### 문제 2: DSL을 만들고 싶다

```swift
// 원하는 표현
let view = VStack {
    Text("Hello")
    Text("World")
    if showButton {
        Button("Go") { ... }
    }
}

// 이게 컴파일되려면 VStack의 클로저 인자가
// "여러 View를 받아 하나의 합성 View로 만드는" 마법을 부려야 함
```

`@resultBuilder`는 클로저 본문의 식들을 **빌더의 정적 메서드(`buildBlock`, `buildIf`, `buildArray` 등)**로 합성하라는 규칙을 컴파일러에 주입한다. SwiftUI의 `ViewBuilder`가 정확히 이렇게 작동한다.

```
공통점:
  둘 다 *Swift 5에서 도입된 컴파일 시 변환* 기능
  컴파일러가 사용자가 쓴 코드를 다른 형태로 재작성
  매크로보다 좁고, AST 차원의 자유는 없음
  대신 규칙이 명확해 IDE/툴 분석에 친화적

차이점:
  property wrapper: *프로퍼티 선언*을 변환
  result builder:  *클로저 본문*을 변환
```

---

## 😱 잘못된 이해

### Before: `@State`는 일종의 어노테이션일 뿐

```swift
// ❌ "@State는 SwiftUI에게 '관찰하라'고 알리는 메타데이터"
struct CounterView: View {
    @State var count = 0
    var body: some View { ... }
}

// ✅ 실제:
// @State는 property wrapper, 즉 State<Int>라는 *값 타입*
// count의 진짜 저장 형태는 State<Int>이고,
// $count는 State<Int>.projectedValue (= Binding<Int>)
// _count는 wrapper 인스턴스 자체 (State<Int>)
// 컴파일러가 count 접근을 _count.wrappedValue로 재작성한다
```

### Before: `@resultBuilder`는 매크로다

```swift
// ❌ "ViewBuilder가 매크로처럼 트리를 분해한다"

// ✅ 실제:
// ViewBuilder는 일반 struct/enum에 @resultBuilder 어트리뷰트
// 컴파일러는 클로저 본문의 *문장들*을 정해진 규칙으로
// ViewBuilder.buildBlock(...), buildIf(...) 호출로 변환할 뿐
// AST를 자유롭게 보거나 새 코드를 합성하는 매크로와는 다름
// → DSL 표현력은 매크로보다 제한적, 그러나 분석 가능성이 높음
```

### Before: `$binding`은 SwiftUI 마법 문법

`$` 접두사도 컴파일러 마법이 아니라 `@propertyWrapper`의 일반 규칙이다. `wrapper.projectedValue`에 접근하는 별칭이다.

---

## ✨ 올바른 이해와 패턴

### After: @propertyWrapper의 컴파일 시 변환 규칙

```swift
@propertyWrapper
struct Clamped {
    private var value: Int
    let range: ClosedRange<Int>

    init(wrappedValue: Int, _ range: ClosedRange<Int>) {
        self.range = range
        self.value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }

    var wrappedValue: Int {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }

    var projectedValue: ClosedRange<Int> { range }
}

struct Player {
    @Clamped(0...100) var hp: Int = 50
}
```

컴파일러 변환(개념):

```swift
struct Player {
    private var _hp: Clamped = Clamped(wrappedValue: 50, 0...100)
    var hp: Int {
        get { _hp.wrappedValue }
        set { _hp.wrappedValue = newValue }
    }
    var $hp: ClosedRange<Int> { _hp.projectedValue }
}

var p = Player()
p.hp = 200   // → p._hp.wrappedValue = 200 → 내부 검증 → 100으로 clamp
print(p.hp)  // 100
print(p.$hp) // 0...100
```

세 가지 이름의 의미:
- `hp`: `_hp.wrappedValue`의 별칭 (사용자 시각의 값)
- `_hp`: 래퍼 인스턴스 자체 (private)
- `$hp`: `_hp.projectedValue` (보조 인터페이스)

### After: SwiftUI @State의 정체

`@State`는 다음과 비슷한 구조를 갖는다.

```swift
@propertyWrapper
struct State<Value>: DynamicProperty {
    private let storage: StateStorage<Value>   // 힙 박스 (수명 관리)

    init(wrappedValue: Value) {
        self.storage = StateStorage(initial: wrappedValue)
    }

    var wrappedValue: Value {
        get { storage.value }
        nonmutating set {
            storage.value = newValue
            SwiftUI.invalidate(viewID: storage.ownerID)  // 뷰 무효화
        }
    }

    var projectedValue: Binding<Value> {
        Binding(get: { storage.value }, set: { storage.value = $0 })
    }
}
```

여기서 핵심:
- `State<Value>`는 값 타입이지만 내부에 **참조 타입 storage**를 둔다 → 뷰가 재생성되어도 값이 보존됨
- `set`이 `nonmutating`이라 struct인 View 안에서도 값을 바꿀 수 있다 (참조 storage 덕에)
- `$count`는 `Binding<Int>` — 다른 뷰에 "이 값을 양방향으로 묶어줄게"라고 전달할 핸들

### After: @Binding의 양방향 연결

```swift
@propertyWrapper
struct Binding<Value> {
    let get: () -> Value
    let set: (Value) -> Void
    var wrappedValue: Value {
        get { get() }
        nonmutating set { set(newValue) }
    }
    var projectedValue: Binding<Value> { self }
}
```

`@Binding`은 자신만의 저장소가 없다. 부모로부터 `get`/`set` 클로저 페어를 받아 위임할 뿐이다. 같은 `State`를 가리키는 두 Binding은 같은 storage를 읽고 쓰므로 양방향 동기화가 자연스럽다.

### After: @resultBuilder의 변환 규칙

```swift
@resultBuilder
struct StringBuilder {
    static func buildBlock(_ components: String...) -> String {
        components.joined(separator: " ")
    }
    static func buildIf(_ component: String?) -> String {
        component ?? ""
    }
}

@StringBuilder
func sentence(name: String, withGreeting: Bool) -> String {
    if withGreeting {
        "Hello,"
    }
    name
    "welcome!"
}

print(sentence(name: "Alice", withGreeting: true))
// "Hello, Alice welcome!"
```

컴파일러 변환(개념):

```swift
func sentence(name: String, withGreeting: Bool) -> String {
    let _e0 = withGreeting ? "Hello," : nil
    let e0 = StringBuilder.buildIf(_e0)
    let e1 = name
    let e2 = "welcome!"
    return StringBuilder.buildBlock(e0, e1, e2)
}
```

각 식이 빌더의 static 메서드 호출로 합성되며, 최종 결과가 함수의 반환값이 된다.

---

## 🔬 내부 동작 원리

### 1. SIL에서 본 property wrapper

```swift
@propertyWrapper struct Doubled {
    var value: Int
    var wrappedValue: Int {
        get { value * 2 }
        set { value = newValue / 2 }
    }
    init(wrappedValue: Int) { self.value = wrappedValue / 2 }
}

struct S { @Doubled var n: Int = 10 }

func go() {
    var s = S()
    s.n = 20
    print(s.n)
}
```

SIL을 보면 `s.n = 20`이 사실 `s._n.wrappedValue = 20` 호출로, `print(s.n)`이 `s._n.wrappedValue` getter 호출로 변환되어 있다. property wrapper에는 컴파일러 마법 코드가 들어가지 않는다. 모든 동작은 `Doubled`의 `wrappedValue` getter/setter에서 일어난다.

### 2. SwiftUI @State의 storage가 클래스인 이유

```swift
struct CounterView: View {
    @State var count = 0
    var body: some View {
        Button("\(count)") { count += 1 }   // ← Button 클로저 안에서 set
    }
}
```

`CounterView`는 struct다. 그런데 `body` 안의 클로저가 `count += 1`을 호출할 수 있다. struct는 immutable이어야 하지 않은가?

답은 `@State`의 storage가 클래스라는 점에 있다. `count = 1`은 사실 `_count.wrappedValue = 1`이고, 이는 storage 클래스의 인스턴스 멤버를 바꾸는 것이다. struct 자신은 변하지 않으므로 컴파일러가 허용한다(`nonmutating set` 덕분).

SwiftUI는 매 렌더 시 새로운 `CounterView` 인스턴스를 만들지만, `@State`의 storage는 SwiftUI 내부 캐시에 매핑되어 같은 인스턴스를 다시 제공한다. 따라서 뷰는 재생성되어도 값은 유지된다.

### 3. @Binding의 위임 구조

```swift
struct CounterView: View {
    @State var count = 0
    var body: some View {
        Counter(value: $count)   // $count = Binding<Int>
    }
}

struct Counter: View {
    @Binding var value: Int
    var body: some View {
        Button("\(value)") { value += 1 }
    }
}
```

`$count`로 만들어진 `Binding<Int>`는 부모의 storage를 가리키는 get/set 클로저를 들고 있다. `Counter`에서 `value += 1`을 하면 부모의 storage가 바뀌고, 부모와 자식 뷰 모두 무효화된다. 같은 메모리를 가리키는 두 시각의 핸들이다.

### 4. @resultBuilder의 빌더 메서드들

빌더가 지원해야 하는 메서드(전부 선택적, 있으면 컴파일러가 활용):

| 메서드 | 변환 대상 |
|---|---|
| `buildBlock(_:)` | 식 목록 → 합성 결과 |
| `buildIf(_:)` | `if` 한 가지 (else 없음) |
| `buildEither(first:)` / `buildEither(second:)` | `if-else` 양쪽 |
| `buildArray(_:)` | `for-in` |
| `buildOptional(_:)` | `if let` |
| `buildLimitedAvailability(_:)` | `if #available` |
| `buildFinalResult(_:)` | 최종 후처리 |
| `buildExpression(_:)` | 개별 식의 래핑 |

`ViewBuilder`는 이 중 대부분을 정의해 SwiftUI의 풍부한 뷰 컴파일을 가능케 한다.

### 5. SwiftUI ViewBuilder의 핵심

```swift
@resultBuilder
public struct ViewBuilder {
    public static func buildBlock<V: View>(_ content: V) -> V
    public static func buildBlock<V1: View, V2: View>(_ v1: V1, _ v2: V2)
        -> TupleView<(V1, V2)>
    public static func buildBlock<V1: View, V2: View, V3: View>(...)
        -> TupleView<(V1, V2, V3)>
    // ... 10개까지 ...
    public static func buildIf<V: View>(_ content: V?) -> V?
    public static func buildEither<T, F: View>(first: T) -> _ConditionalContent<T, F>
}
```

`buildBlock`의 오버로드가 N=1..10까지 있어, 자식이 10개를 넘으면 `Group`이나 `ForEach`로 분리해야 한다. 이게 SwiftUI에서 "한 뷰 아래에 10개 이상 자식을 둘 때 그룹화하라"는 제약의 출처다.

### 6. @resultBuilder의 변환을 직접 보기

```swift
@resultBuilder
struct Print {
    static func buildBlock(_ parts: String...) -> String {
        parts.joined(separator: "|")
    }
    static func buildEither(first: String) -> String { "[\(first)]" }
    static func buildEither(second: String) -> String { "(\(second))" }
}

@Print
func make(flag: Bool) -> String {
    "a"
    if flag { "b" } else { "c" }
    "d"
}

print(make(flag: true))   // "a|[b]|d"
print(make(flag: false))  // "a|(c)|d"
```

`if-else`가 `buildEither`로 변환되는 모습이 직접 보인다.

### 7. 매크로와의 비교

| 메커니즘 | 변환 시점 | 대상 | 자유도 |
|---|---|---|---|
| `@propertyWrapper` | 컴파일 시 | 프로퍼티 선언 | 정해진 규칙 (`wrappedValue`, `projectedValue`) |
| `@resultBuilder` | 컴파일 시 | 클로저/함수 본문 | 정해진 규칙 (`buildBlock` 등) |
| `#macro` (Swift 5.9+) | 컴파일 시 | 임의 AST 위치 | 매우 자유 (Swift 코드 생성) |

매크로가 가장 자유롭지만 분석/디버깅이 어렵다. wrapper/builder는 규칙이 정해져 있어 IDE 도구가 도움을 줄 수 있다.

---

## 💻 실험으로 확인하기

### 실험 1: property wrapper 동작 확인

```swift
@propertyWrapper
struct Logged<T> {
    private var value: T
    init(wrappedValue: T) {
        print("init Logged with \(wrappedValue)")
        self.value = wrappedValue
    }
    var wrappedValue: T {
        get {
            print("get → \(value)")
            return value
        }
        set {
            print("set ← \(newValue)")
            value = newValue
        }
    }
}

struct Demo {
    @Logged var x: Int = 0
}

var d = Demo()    // "init Logged with 0"
d.x = 10          // "set ← 10"
_ = d.x           // "get → 10"
```

### 실험 2: $와 _ 접근

```swift
@propertyWrapper
struct Boxed<T> {
    var wrappedValue: T
    var projectedValue: String { "Boxed<\(T.self)>(\(wrappedValue))" }
}

struct S {
    @Boxed var x: Int = 42
    func describe() {
        print(x)        // 42 — wrappedValue
        print(_x)       // wrapper 자체에 접근 (해당 스코프 내에서만)
        print($x)       // projectedValue
    }
}

S().describe()
```

### 실험 3: result builder 변환 보기

```swift
@resultBuilder
struct Trace {
    static func buildBlock(_ parts: String...) -> String {
        print("buildBlock(\(parts))")
        return parts.joined(separator: "|")
    }
    static func buildOptional(_ p: String?) -> String {
        print("buildOptional(\(p ?? "nil"))")
        return p ?? ""
    }
    static func buildEither(first: String) -> String { print("first"); return first }
    static func buildEither(second: String) -> String { print("second"); return second }
}

@Trace
func sample(b: Bool) -> String {
    "x"
    if b { "y" } else { "z" }
    "w"
}

print("---")
print(sample(b: true))
// 출력 순서로 빌더 메서드 호출 순서를 확인
```

### 실험 4: SwiftUI @State 시뮬레이션

```swift
final class StorageBox<T> { var value: T; init(_ v: T) { value = v } }

@propertyWrapper
struct MyState<T> {
    private let box: StorageBox<T>
    init(wrappedValue: T) { self.box = StorageBox(wrappedValue) }
    var wrappedValue: T {
        get { box.value }
        nonmutating set { box.value = newValue }
    }
    var projectedValue: MyBinding<T> {
        MyBinding(get: { self.box.value }, set: { self.box.value = $0 })
    }
}

struct MyBinding<T> {
    let get: () -> T
    let set: (T) -> Void
}

struct ViewLike {
    @MyState var count = 0
    func tap() { count += 1 }      // struct 안에서 가변 — nonmutating set 덕
}

let v = ViewLike()
v.tap(); v.tap(); v.tap()
print(v.count)   // 3
```

---

## 📊 측정

```
property wrapper의 런타임 비용:

  wrappedValue getter/setter 호출 = 일반 메서드 호출
  컴파일러 인라인 후 거의 0 비용
  단, wrapper struct의 크기만큼 메모리 증가

  @Clamped 한 개      = Int + ClosedRange<Int> = 24 바이트 (8 + 16)
  @State 한 개        = 클래스 storage 참조 = 8 바이트 (+ 힙 박스 ~32바이트)
  @Published 한 개    = Combine subject 참조 = 8 바이트 (+ heap)

result builder 비용:

  컴파일 시 변환이므로 런타임 비용 0
  단, buildBlock의 오버로드별로 반환 타입(TupleView 등)이 다름
  → SwiftUI는 타입 시스템에 정적으로 인코딩되어 뷰 차이를 컴파일러가 식별

SwiftUI @State invalidate 비용:
  count += 1 한 번 = ~100 ns (값 set + invalidate dispatch)
  무효화 후 body 재호출은 SwiftUI 내부 스케줄러가 batching
  → 한 frame에 여러 set이 모이면 body 한 번 호출

vs Kotlin delegated property:
  Swift @propertyWrapper와 거의 동일 모델
  Kotlin은 by 키워드 + getValue/setValue 연산자
  의미 동등, 문법 다름

vs SwiftUI 매크로 (#Observable):
  매크로가 더 자유 — 클래스에 자동으로 invalidation 코드 삽입
  @State는 값 타입 + storage, @Observable은 참조 타입 + 매크로
```

---

## 🤔 트레이드오프

```
@propertyWrapper:
  ✅ 횡단 관심사(검증/로깅/캐싱) 한 군데에 정의
  ✅ 사용 측 코드 변화 최소 (어트리뷰트 한 줄)
  ✅ 컴파일 시 변환 → 런타임 비용 0 (인라인 후)
  ❌ 표현력 제한 — wrappedValue/projectedValue 외 자유 없음
  ❌ 디버깅 시 변환된 코드가 직접 보이지 않음
  ❌ 여러 wrapper의 조합/순서가 미묘 (composable wrapper)

@resultBuilder:
  ✅ DSL 표현력 — SwiftUI body가 마크업처럼 보이는 이유
  ✅ 타입 안전 — 빌더 메서드 시그니처가 정적 검증
  ❌ buildBlock 오버로드 수 제한 (10개)
  ❌ 클로저 본문의 명령형 코드는 부분만 지원 (변수 선언 등)
  ❌ 빌더 자체를 디자인하기 미묘 — 어떤 빌더 메서드를 제공할지

매크로 (#macro):
  ✅ 가장 자유로운 메타프로그래밍
  ❌ 복잡, 디버깅 어려움
  ❌ 컴파일 시간 증가

언제 매크로 대신 wrapper/builder를?
  - 변환 규칙이 단순하고 정형 (어트리뷰트 한 줄 + getter/setter)
  - DSL 본문이 SwiftUI body 류의 구조
  - 분석 가능성이 중요 (IDE 인텔리센스)

언제 매크로가 필요한가?
  - 새 타입을 합성해야 할 때 (예: Codable 자동 합성)
  - 어트리뷰트가 클래스 전체의 코드를 다시 짜야 할 때 (@Observable)
  - 진단/검사가 본문에 따라 동적이어야 할 때
```

---

## 📌 핵심 정리

```
@propertyWrapper
  컴파일러 변환:
    @Wrapper var x: T = init
  →  var _x: Wrapper = Wrapper(wrappedValue: init)
     var x: T  { get { _x.wrappedValue } set { _x.wrappedValue = newValue } }
     var $x:    { _x.projectedValue }
  주요 약속: wrappedValue, projectedValue, init(wrappedValue:)

SwiftUI @State의 정체
  값 타입 wrapper + 내부 클래스 storage
  nonmutating set으로 struct View 안에서도 값 변경
  set 시 SwiftUI에 무효화 통지 → 다음 프레임에 body 재호출
  $state = Binding<T>로 자식 뷰에 전달 → 양방향 연결

@resultBuilder
  컴파일러 변환:
    클로저 본문의 식/문장을 빌더의 static 메서드 호출로 합성
  주요 메서드:
    buildBlock, buildIf, buildEither, buildArray, buildExpression, buildFinalResult
  SwiftUI ViewBuilder가 대표 사례

매크로 vs wrapper/builder
  wrapper/builder: 정형 규칙, IDE 친화
  매크로: 자유 도, 새 코드 합성 가능

다음 문서 예고
  06 → T.self가 만드는 메타타입 객체
       (property wrapper 컴파일러 변환도 결국 타입 정보를 활용한다)
```

---

## 🤔 생각해볼 문제

**Q1.** SwiftUI에서 `@State var count = 0` 후 `count += 1` 을 호출하면 뷰가 갱신된다. 그런데 `CounterView`는 struct고 `body`는 변경된 새 인스턴스를 보여줘야 한다. SwiftUI는 어떻게 같은 뷰의 "정체성"을 유지하고 storage를 재사용하는가?

**Q2.** 다음 두 코드는 의미적으로 같아 보인다. 무엇이 다른가?
```swift
struct A { @State private var x = 0 }
struct B {
    private let _x = StorageBox(0)
    var x: Int {
        get { _x.value }
        nonmutating set { _x.value = newValue }
    }
}
```

**Q3.** `@resultBuilder`로 만든 DSL에서 클로저 본문에 `let y = something()` 같은 변수 선언을 넣으면 어떻게 처리되는가? buildBlock의 인자 목록에 들어가는가?

> 💡 **해설**
>
> **Q1.** SwiftUI는 뷰의 정체성을 "뷰 트리에서의 위치 + 타입"으로 결정한다. 부모 뷰의 body가 평가될 때 자식 뷰의 종류와 위치가 같으면 같은 노드로 간주하고, 그 노드에 연결된 storage(예: `@State`의 storage)를 재사용한다. 즉 `CounterView()`를 새 인스턴스로 만들어도 SwiftUI는 트리에서의 노드를 인식해 이전 storage를 다시 주입한다. struct 인스턴스는 가벼우니 매번 만들지만, storage는 클래스라 한 번 만들어진 후 인식자에 의해 유지된다. 노드의 정체성이 바뀌면(예: 부모에서 `if flag { CounterView() } else { OtherView() }` 같은 분기로 자식이 다른 타입이 되면) storage도 새로 만들어진다. 그래서 SwiftUI 패턴에서 같은 뷰의 storage를 유지하려면 분기 없이 같은 위치에 같은 타입을 두라는 권장이 따라온다. `@StateObject`와 `@State`의 정체성 규칙도 동일하다. iOS 17+에서 도입된 Observation 매크로(`@Observable`)는 다른 모델로, 객체의 참조 정체성에 의존한다.
>
> **Q2.** B는 A의 "동작"을 흉내내지만 SwiftUI와 통합되지 않는다. A의 `@State`는 SwiftUI가 알고 있는 wrapper라 storage 등록 + 무효화 통지가 자동이다. set 시 SwiftUI 내부 그래프에 "이 뷰가 더럽다"고 알리고, 다음 프레임에 body가 재호출된다. B의 `StorageBox`는 단순 클래스라 storage 등록도, 무효화도 없다. View struct가 새로 만들어지면(부모의 body 평가에 따라) `_x = StorageBox(0)`도 새로 호출되어 매번 초기화되거나, 영속화 메커니즘이 없어 값이 사라진다. 또 set이 되어도 뷰는 갱신되지 않아 사용자는 변경을 못 본다. 즉 `@State`는 단순히 "nonmutating setter가 있는 wrapper"가 아니라, SwiftUI 런타임과 깊게 연결된 약속이다. DynamicProperty 프로토콜이 그 약속의 표면이고, SwiftUI는 뷰 안의 모든 DynamicProperty를 찾아 storage를 등록하고 무효화 채널을 연결한다.
>
> **Q3.** `let y = something()` 같은 지역 변수 선언은 `buildBlock`의 인자가 아니라 본문의 일반 코드로 남는다. result builder는 *식*만 빌더에 흘리고, 변수 선언/명령형 문장은 그 자리에 남겨둔다. 따라서 다음 코드는:
> ```swift
> @MyBuilder
> func make() -> Foo {
>     let helper = compute()
>     ItemA()
>     ItemB(helper)
> }
> ```
> 다음과 비슷하게 변환된다.
> ```swift
> func make() -> Foo {
>     let helper = compute()
>     let e0 = MyBuilder.buildExpression(ItemA())
>     let e1 = MyBuilder.buildExpression(ItemB(helper))
>     return MyBuilder.buildBlock(e0, e1)
> }
> ```
> 본문 안에서 변수 선언, `defer`, throwing 호출 같은 명령형 요소들을 자유롭게 쓸 수 있되, 마지막에 빌더가 받는 것은 식들의 목록이다. 단, 빌더에 따라 명령형 요소 지원 정도가 다르다. SwiftUI ViewBuilder는 변수 선언과 `if`/`else`/`for`/`if let`/`#available`까지 지원한다. 반대로 함수 호출 결과를 무시하는 식(예: `print("debug")` 같은 Void 식)은 빌더가 처리할 수 있어야 한다. ViewBuilder는 EmptyView 변환으로 처리한다. 빌더 설계의 묘미는 어떤 메서드를 제공할지 결정해 본문에서 허용할 문법을 정하는 데 있다.

---

<div align="center">

**[⬅️ 이전: 클로저](./04-closures.md)** | **[다음: 메타타입과 미러 ➡️](./06-metatype-and-mirror.md)**

</div>
