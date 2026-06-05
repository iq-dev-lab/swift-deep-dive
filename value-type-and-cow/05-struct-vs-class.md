# struct vs class — 정체성·공유·상속·관찰성에 기반한 의사결정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Apple의 공식 가이드라인 "기본은 struct, 필요할 때만 class"의 정확한 의미는?
- 어떤 도메인 개념에 *정체성(identity)* 이 본질적인가? — `===` 비교가 의미를 갖는 순간은?
- 공유된 가변 상태가 필요한 경우 어떻게 class로 모델링하고 동시성을 다루는가?
- 상속이 *진짜로* 필요한 시나리오는 무엇인가? — 프로토콜 + composition으로 대체 가능한 경우는?
- "관찰성(observability)" — KVO·`@Published` 같은 변경 통지가 필요할 때 왜 class가 자연스러운가?

---

## 🔍 왜 이게 존재하는가

### 문제: 잘못된 선택이 만드는 두 종류의 비용

```swift
// 잘못된 선택 1: 정체성이 필요한 곳에 struct
struct NetworkSession {
    var requestCount: Int = 0
    func send(_ r: Request) async -> Response { /* ... */ }
}

let session = NetworkSession()
DispatchQueue.global().async {
    var s = session     // ← 복사! 다른 세션 인스턴스가 됨
    let r = await s.send(req)
    // s의 requestCount만 증가. 원본 session은 영향 없음
    // → "한 세션의 상태" 개념이 깨짐
}

// 잘못된 선택 2: 정체성이 불필요한 곳에 class
final class Coordinate {
    var x = 0.0
    var y = 0.0
}
let positions = (0..<1_000_000).map { _ in Coordinate() }
// → 100만 개의 힙 할당. 매번 ARC 트래픽.
//   값 의미론으로 충분한데 참조 의미론을 강제 → 메모리 + CPU 비용
```

```
두 종류의 함정:
  [A] 값 타입에 정체성을 기대 → 의미론적 버그
      "Session", "Window", "Connection" 같은 *고유 인스턴스*가 복사되면 의미 상실
  [B] 참조 타입에 값 의미론을 강제 → 성능 + 동시성 버그
      "Color", "Point", "Vector" 같은 *데이터 묶음*이 공유 가변 상태가 되면 race

선택의 기준은 "어떤 의미론이 자연스러운가" — 성능이 아니다.
성능은 그 다음 단계에서 COW와 박싱 회피로 조정한다.
```

### Apple 공식 가이드라인 (요약)

```
Apple's "Choosing Between Structures and Classes" (Developer Documentation):

Use a structure by default.
  → 값 의미론으로 모델링 가능하면 거의 항상 struct

Use classes when you need Objective-C interoperability.
  → NSObject 계열을 상속하거나, Objective-C에서 직접 다뤄야 할 때

Use classes when you need to control the identity of the data you're modeling.
  → 같은 인스턴스인지 (===)가 의미를 가질 때

Use structures along with protocols to adopt behavior by sharing implementations.
  → 코드 공유는 상속이 아닌 프로토콜 + 익스텐션으로

이 가이드라인은 *우선순위*에 주목해야 한다:
  struct가 default — 명시적 사유 없으면 struct.
```

---

## 😱 잘못된 이해

### Before: "성능을 위해 struct를 쓴다"

```swift
// ❌ 잘못된 이해
// "WWDC에서 struct가 빠르다고 했으니까 무조건 struct"

struct UIView {        // ❌ — 정체성이 본질적인 객체를 struct로
    var subviews: [UIView]
    var frame: CGRect
}

// ✅ 실제:
// UIView는 화면에 *고유한* 픽셀을 가진다. 같은 view가 두 부모를 가질 수 없다.
// "이 view"라는 정체성이 필수 → class가 자연스럽다.
// (실제 UIKit/AppKit이 UIView/NSView를 클래스로 둔 이유)
// 성능은 *적절한 의미론을 고른 다음의 최적화* 문제다.
```

### Before: "상속이 필요하니까 class"

```swift
// ❌ 잘못된 이해
class Animal { func speak() {} }
class Dog: Animal { override func speak() { print("woof") } }
class Cat: Animal { override func speak() { print("meow") } }
// "다형성이 필요하니 class 상속이 정답"

// ✅ 실제:
// Swift에서는 이런 다형성을 *프로토콜*로 더 깔끔히 표현할 수 있다.
protocol Animal { func speak() }
struct Dog: Animal { func speak() { print("woof") } }
struct Cat: Animal { func speak() { print("meow") } }

// 클래스 상속이 진짜 필요한 경우:
//   - Objective-C 프레임워크 (UIViewController 등) 상속
//   - 기본 구현 + override 패턴에 *저장 프로퍼티 상속*이 필요할 때
//   - 그 외 대부분은 protocol + extension으로 충분
```

### Before: "Hashable·Equatable이 필요하면 class에 ===로 쉽게"

```swift
// ❌ 잘못된 이해
final class User { var id: UUID = UUID() }
let s = Set([User(), User()])   // === 비교로 Set에 들어감 (사실 ObjectIdentifier 기반)

// ✅ 실제:
// Set, Dictionary는 *값 동등성(==)*을 기반으로 한다.
// 참조 타입은 기본 == 가 === 와 같지만 의미가 흐려진다.
// 같은 'User'를 두 번 만들면 Set은 둘을 다른 원소로 본다.
// 의도가 "id가 같으면 같다"라면 struct + Hashable이 더 명확.

struct User: Hashable {
    let id: UUID
    let name: String
}
// 두 인스턴스가 id, name이 같으면 == true → Set에 한 번만 들어감
```

---

## ✨ 올바른 이해와 패턴

### After: 4축 의사결정 트리

```
                      ┌─────────────────────┐
                      │  이 타입을 모델링한다 │
                      └──────────┬──────────┘
                                 │
                ┌────────────────┴────────────────┐
                │ [축1] 정체성(identity)이 본질적? │
                └────────────────┬────────────────┘
                          예 │     │ 아니오
                  ┌───────────┘     └───────────┐
                  ▼                             ▼
          ┌──────────────┐         ┌────────────────────────┐
          │  → class      │         │ [축2] 공유 변형이 필요? │
          │   final 권장   │         │ (한 곳 변경, 모두 봐야)│
          └──────────────┘         └───────────┬────────────┘
                                          예 │   │ 아니오
                                  ┌───────────┘   └───────────┐
                                  ▼                           ▼
                          ┌──────────────┐       ┌────────────────────────┐
                          │  → class     │       │ [축3] 외부 SDK 상속 필요? │
                          │  주의: 동시성 │       └───────────┬────────────┘
                          └──────────────┘                예 │   │ 아니오
                                                  ┌───────────┘   └───────────┐
                                                  ▼                           ▼
                                          ┌──────────────┐       ┌────────────────────────┐
                                          │  → class     │       │ [축4] @Published/KVO 필요? │
                                          └──────────────┘       └───────────┬────────────┘
                                                                          예 │   │ 아니오
                                                                  ┌───────────┘   └───────────┐
                                                                  ▼                           ▼
                                                          ┌──────────────┐       ┌──────────────┐
                                                          │ → class      │       │ → struct ✅   │
                                                          │ ObservableObj │       └──────────────┘
                                                          └──────────────┘
```

### After: 4축의 정확한 정의

#### 축 1 — 정체성(identity)
> "두 인스턴스의 데이터가 같아도 *다른 것*인가?"
- 예: 두 `URLSession`은 데이터가 같아도 별개. → class
- 예: 두 `Point(x:1, y:2)`는 데이터가 같으면 같은 점. → struct

#### 축 2 — 공유 변형(shared mutation)
> "한 곳에서 바꾸면 다른 모든 곳도 그 변경을 봐야 하는가?"
- 예: ViewModel — UI와 비즈니스 로직이 같은 인스턴스를 봐야. → class
- 예: Cart — 카피해서 안전하게 변형. → struct (또는 class + 동시성 제어)

#### 축 3 — 상속(inheritance) 외부 강제
> "UIKit/AppKit/Foundation의 클래스를 *반드시* 상속해야 하는가?"
- 예: `class MyVC: UIViewController` → class 필수
- 예: 내가 만든 Animal 계층 → 프로토콜로 대체 가능

#### 축 4 — 관찰성(observability)
> "값 변경 시 *외부에 통지*가 필요한가?"
- 예: `@Published`, KVO, NotificationCenter ↔ ObservableObject → class
- 예: 단순 데이터 계산 결과 → struct

### After: 케이스 스터디 — SwiftUI에서

```swift
// View — 매 프레임 새로 만들고 비교 → struct가 자연스러움
struct ProfileView: View { ... }    // ✅

// Model — UI 갱신을 트리거해야 함 → ObservableObject(class)
final class UserModel: ObservableObject {
    @Published var name: String = ""
    @Published var avatar: UIImage?
}

// 값 데이터 (Color, Font, EdgeInsets) → 모두 struct ✅
// → SwiftUI 자체가 이 가이드라인의 좋은 예시
```

### After: 외부 자원의 값 의미론 래핑

```swift
// 외부 C 핸들은 class가 자연스럽지만,
// 값 의미론을 원한다면 COW로 감쌀 수도 있다.

fileprivate final class _SqliteStmt {
    let handle: OpaquePointer
    init(_ db: OpaquePointer, _ sql: String) { /* sqlite3_prepare_v2 */ ... }
    func copy() -> _SqliteStmt { /* DEEP_COPY는 어렵다 — 대신 클래스로 갖기 */ ... }
    deinit { sqlite3_finalize(handle) }
}

// 이 경우 정체성(같은 statement)이 의미를 가지므로 보통 class로 그냥 노출.
public final class PreparedStatement { /* ... */ }
```

---

## 🔬 내부 동작 원리

### 1. 정체성의 ABI — 클래스의 메모리 헤더

```
class 인스턴스의 메모리 레이아웃:
  ┌─────────────────────────┐
  │ isa (8 bytes) → metadata │  ← 클래스 식별. 정체성의 핵심
  │ refCount (8 bytes)       │  ← strong + unowned counts
  ├─────────────────────────┤
  │ stored property 1       │
  │ stored property 2       │
  │ ...                     │
  └─────────────────────────┘

ObjectIdentifier(obj) ≡ unsafeBitCast(obj, to: Int.self) ≡ 객체의 주소
=== 비교 ≡ 두 주소가 같은지

struct는 이런 헤더가 없다. 그래서 ObjectIdentifier도 ===도 못 한다.
```

### 2. struct의 stored property는 인라인. class의 stored property는 한 번 더 점프

```swift
struct S { var a, b: Int }      // 16 bytes 통째
final class C { var a, b: Int = 0 }   // 8 bytes 포인터, 가리키는 곳에 16+16=32 bytes

// S 접근:
//   let s = S(a:1, b:2)
//   s.a → 같은 캐시 라인 안의 +0 오프셋 로드 (1 cycle)

// C 접근:
//   let c = C()
//   c.a → 포인터 디레퍼런스 + 헤더 16 bytes 스킵 + 0 오프셋 로드
//   → 포인터의 캐시 미스 가능 (200ns 가능)
```

### 3. 상속과 vtable

```swift
class Base { func f() { print("base") } }
class Sub: Base { override func f() { print("sub") } }

let b: Base = Sub()
b.f()    // 어느 f인가?
```

```
SIL:
  %vtable = class_method %b : $Base, #Base.f : (Base) -> () -> ()
  %result = apply %vtable(%b)

vtable 구조:
  Base의 vtable: [Base.f]
  Sub의 vtable:  [Sub.f]   ← override되었으므로 자신의 구현

class_method = vtable 인덱스 lookup → indirect call
→ 정적 디스패치(struct + 프로토콜 some)보다 1~3ns 느림
→ 그러나 inheritance가 핵심인 경우는 이 비용을 받아들임
```

`final class`는 override 가능성이 없어 컴파일러가 정적 디스패치로 풀 수 있다.
**class 작성 시 final을 적극적으로 붙이는 게 성능 모범.**

### 4. @Published의 실제 구현 (개념)

```swift
@propertyWrapper
final class Published<Value> {
    var wrappedValue: Value {
        didSet {
            subject.send(wrappedValue)   // PassthroughSubject가 외부에 통지
        }
    }
    var projectedValue: Publisher { subject.eraseToAnyPublisher() }
    private let subject = PassthroughSubject<Value, Never>()
    init(wrappedValue: Value) { self.wrappedValue = wrappedValue }
}
```

→ 값 변경 시 외부에 *알림*을 보내야 하므로 *어딘가에 등록된 옵저버 목록*이 살아 있어야 함 → class 컨테이너 필수.
→ struct에 `@Published`를 넣어도 의미가 없다 — struct는 값 복사이므로 "어디서 바뀐 건지" 추적할 곳이 없음.

### 5. 동시성과의 연결

```
struct (값) + Sendable     → 어디든 안전하게 전달
class (참조)                → Sendable이 되기 어렵다
class + @MainActor          → 메인 액터에서만 접근. race 차단
final class + 내부 잠금     → 직접 동기화 책임
actor                      → 자동 직렬화 (Chapter 4 Concurrency)

값 타입은 동시성 안전이 *공짜*.
참조 타입은 동시성 안전이 *설계 비용*.
```

---

## 💻 실험으로 확인하기

### 실험 1: 정체성이 필요한지 자가 진단

```swift
// 다음 문장을 자연어로 답해보자
//   "두 인스턴스가 데이터는 같은데 *다른 것*이다" — 말이 되는가?

// 케이스 1: Point
//   "Point(1,2)와 Point(1,2)는 데이터는 같은데 다른 것이다" — ❌ 부자연스럽다
//   → struct

// 케이스 2: NetworkSession
//   "두 NetworkSession은 설정이 같아도 다른 세션이다" — ✅ 자연스럽다
//   → class

// 케이스 3: UIView
//   "프레임이 같아도 두 view는 다른 view다" — ✅ 자연스럽다  
//   → class

// 케이스 4: Color
//   "RGB(1,0,0)인 두 Color는 같은 빨강이다" — ✅ 자연스럽다
//   → struct
```

### 실험 2: ObservableObject로 인한 강제 class

```swift
import Combine

// SwiftUI ViewModel
final class TodoListModel: ObservableObject {
    @Published var items: [Todo] = []
}

// View
struct TodoListView: View {
    @ObservedObject var model: TodoListModel
    var body: some View {
        List(model.items) { item in Text(item.title) }
    }
}

// 만약 model이 struct였다면:
//   - @Published가 동작 안 함 (변경 통지의 주체가 사라짐)
//   - View가 model의 *복사본*만 가지므로 외부 변경을 못 봄
//   - SwiftUI의 reactivity 모델이 깨짐
// 결론: ObservableObject = class가 *프로토콜 차원에서 강제*된 케이스
```

### 실험 3: 상속을 protocol + composition으로 대체

```swift
// Before: 상속
class Vehicle {
    var speed = 0
    func accelerate() { speed += 1 }
}
class Car: Vehicle {
    var doors = 4
    func honk() { print("beep") }
}

// After: 프로토콜 + composition
protocol Accelerating { mutating func accelerate() }
extension Accelerating where Self: HasSpeed {
    mutating func accelerate() { speed += 1 }
}
protocol HasSpeed { var speed: Int { get set } }

struct Car: HasSpeed, Accelerating {
    var speed = 0
    var doors = 4
    func honk() { print("beep") }
}

// 장점:
//   값 의미론 (복사 안전)
//   조합 자유 (Accelerating + Braking + Honking)
//   다이아몬드 문제 없음
// 단점:
//   stored property를 재사용하는 패턴은 약간 장황
```

### 실험 4: 동일 도메인을 두 가지로 모델링

```swift
// 값 모델
struct CartV { var items: [Item]; var discount: Decimal = 0 }

// 참조 모델
final class CartR { var items: [Item] = []; var discount: Decimal = 0 }

// 어느 쪽이 자연스러운가? — 도메인 시나리오에 따라 다르다.
// "장바구니가 화면 여러 곳에서 *같은 상태로* 보여야 한다" → CartR
// "각 사용자가 자기 장바구니를 *독립적*으로 가진다 + 동시성 안전" → CartV
// 보통 ViewModel은 CartR로 두고, 내부 데이터(Item 등)는 struct로 — 흔한 조합
```

---

## 📊 측정

```
==== 의사결정의 *비용 차이* ====

작은 도메인 타입 (Point2D, Color):
  struct  : 인라인. 캐시 친화. 정적 디스패치
  class   : 매 인스턴스 16+ bytes 헤더 + 힙 할당 + 캐시 미스
  → struct가 보통 5~15배 빠름

대형 도메인 타입 (Document, Project):
  struct  : 자체 COW 또는 Array 안에 두면 사실상 class와 비슷
  class   : 자연스럽지만 동시성 추가 비용
  → 성능보다는 의미론 우선

ViewModel / 컨트롤러:
  struct  : @Published 불가, 변경 통지 안 됨 → 부적합
  class   : 자연스러움
  → class 강제

==== Apple 표준 라이브러리의 실제 분포 ====

값 타입 (struct/enum):
  Int, Double, Bool, String, Character
  Array, Dictionary, Set, Range
  Optional, Result
  Date, URL, URLRequest, IndexPath
  CGFloat, CGPoint, CGRect, CGSize, Color
  SwiftUI의 모든 View, Modifier
  → "데이터"라는 본질을 가진 거의 모든 것

참조 타입 (class):
  URLSession, FileHandle, OperationQueue
  UIView, UIViewController, UIWindow (전부 UI 정체성 보유)
  NSObject 계열 전부
  ObservableObject 구현체
  Combine의 Publisher 등 일부 인프라
  → "정체성/외부 자원/관찰성"이 본질인 것

→ 통계적으로도 struct가 압도적으로 많다.
```

---

## 🤔 트레이드오프

```
struct를 선택할 때의 비용:
  ✅ 정체성이 필요한 도메인을 모델링 못함 (또는 어색해짐)
  ✅ Objective-C 상호운용 불가
  ✅ 상속 불가 (대안: 프로토콜)
  ✅ ObservableObject 같은 변경 통지 못 함
  ✅ 너무 큰 struct는 ABI 비용

class를 선택할 때의 비용:
  ✅ 모든 인스턴스가 힙 (작은 객체에는 과함)
  ✅ ARC 트래픽 (retain/release)
  ✅ 데이터 레이스 위험 — 동시성 설계 비용
  ✅ 캐시 친화성 손실
  ✅ 의도치 않은 공유로 인한 버그

언어 비교:
  Rust:    enum/struct 위주. trait object(dyn Trait)로 다형성. 클래스 개념 없음
  Kotlin:  대부분 class. data class는 == 동등성을 자동 제공
  Java:    모든 사용자 정의 타입이 class. Record가 값 비슷
  Haskell: 모든 게 불변 값. 정체성 자체가 사실상 없음 (참조 투명성)
  C++:     값/포인터/참조 명시. struct·class 키워드는 거의 동일 (디폴트 접근만 다름)
  Swift:   값/참조의 *선택*을 일급으로. 두 모델이 모두 자연스럽게 사용됨

SwiftUI가 보여주는 모범:
  뷰(View) = struct (선언적, 매번 새로 만들고 비교)
  모델(Model) = class (변경 통지, 정체성)
  → "값으로 표현 → 참조로 보관" 패턴
```

---

## 📌 핵심 정리

```
의사결정 트리:
  [축1] 정체성 본질적? → class
  [축2] 공유 변형 필요? → class
  [축3] UIKit/Foundation 상속? → class
  [축4] @Published/KVO 필요? → class
  그 외 → struct

성능은 *고른 다음의 최적화*:
  struct가 너무 크면 → COW 수동 구현
  class가 너무 빈번하면 → final 추가 + 풀링 고려

코드 공유는 protocol + extension으로:
  inheritance는 *외부 강제*에서만 (UIVC 상속 등)

class 작성 시의 모범:
  final 디폴트 → 정적 디스패치 가능
  Sendable / @MainActor / actor 중 하나로 동시성 안전
  weak/unowned로 순환 참조 회피 (Chapter 2)

값 vs 참조의 비교 (체크리스트):
  ┌──────────────────────┬─────────┬─────────┐
  │ 특성                 │ struct  │ class   │
  ├──────────────────────┼─────────┼─────────┤
  │ 정체성 (===)         │ ❌      │ ✅       │
  │ 복사 시 독립          │ ✅      │ ❌       │
  │ 상속                 │ ❌      │ ✅       │
  │ 변경 통지 (@Published)│ ❌      │ ✅       │
  │ 데이터 레이스 안전    │ ✅      │ 설계 비용 │
  │ 스택 할당 가능       │ ✅      │ ❌       │
  │ 캐시 친화 (인라인)   │ ✅      │ ❌       │
  └──────────────────────┴─────────┴─────────┘

Chapter 3 마무리:
  값 의미론은 안전과 동시성의 토대
  COW는 그 안전을 무료에 가깝게 만드는 마법
  의사결정 트리는 "성능"이 아닌 "의미론"이 정답
  
다음 챕터 예고 (Chapter 4 — 프로토콜과 디스패치):
  protocol이 어떻게 inheritance를 대체하면서 더 강력해지는가
  some Protocol과 any Protocol의 SIL 차이 — 정적/동적 디스패치
  Witness Table과 Existential Container의 메모리 레이아웃
```

---

## 🤔 생각해볼 문제

**Q1.** "User"라는 도메인 객체를 모델링한다. (a) 데이터베이스에서 매번 새로 fetch하는 read-only 형태와 (b) 앱 전역에 한 명만 살아있고 변경 통지가 필요한 형태가 있다. 각각 struct/class 중 무엇이 적절하고, 왜인가?

**Q2.** 다음 코드의 문제점을 지적하고, struct/class 선택과 연결해 설명하라.
```swift
struct Logger {
    var messages: [String] = []
    mutating func log(_ s: String) { messages.append(s) }
}
let logger = Logger()
DispatchQueue.global().async { var l = logger; l.log("a") }
DispatchQueue.global().async { var l = logger; l.log("b") }
print(logger.messages)  // 무엇이 찍히는가?
```

**Q3.** SwiftUI의 `View`가 모두 struct인 이유는 무엇인가? 만약 UIKit의 UIView처럼 class였다면 어떤 문제가 생길까?

> 💡 **해설**
>
> **Q1.** (a) Read-only User는 **struct**가 자연스럽다. 두 번 fetch한 User가 데이터가 같으면 의미상 같은 User. Hashable/Equatable로 비교, Sendable로 스레드 간 전달 자유. (b) 전역 단일 + 변경 통지가 필요한 User는 **class**(`final class UserStore: ObservableObject`)가 정답. 정체성("이 앱의 현재 로그인 사용자"라는 *유일한* 인스턴스), 공유 변형(어디서 update해도 모두가 봐야), 관찰성(@Published로 UI 자동 갱신) 세 축이 모두 class를 요구한다. 흔한 패턴: 도메인 User는 struct, "현재 사용자를 보관하는 store"는 class. 같은 이름의 두 타입을 만들거나, `UserStore.current: User?`처럼 struct 데이터를 class wrapper가 들고 있는 형태로 분리.
>
> **Q2.** 이 코드는 출력이 빈 배열 `[]`이다. `Logger`는 struct이므로 `var l = logger`에서 *복사*가 일어난다. 각 thread가 자기만의 복사본 `l`에 append하고, 그 복사본은 클로저가 끝나면 사라진다. 원본 `logger`는 영향받지 않는다. 추가로 `logger`는 `let`이라 `logger.log("...")`도 못 한다. 문제의 핵심: **로깅은 "공유 변형"이 본질이다 — 어디서든 한 곳의 로그 컬렉션에 추가하고 싶다**. 이 의미론을 struct로 표현할 수 없다. 올바른 모델: `final class Logger { var messages: [String] = []; func log(_ s: String) { lock.lock(); defer{lock.unlock()}; messages.append(s) } }` — class + 동기화. 더 나은 현대적 답: `actor Logger { var messages: [String] = []; func log(_ s: String) { messages.append(s) } }`. 액터는 자동 직렬화로 race를 차단. 핵심 교훈: **공유 변형이 필요한 곳에 값 타입을 쓰면 의미론 자체가 작동하지 않는다.**
>
> **Q3.** SwiftUI의 View가 struct인 이유는 SwiftUI의 *모델*이 함수형이기 때문이다. (1) View는 **선언(description)**이지 인스턴스가 아니다. 매 프레임마다 새로 빌드해서 *이전 View*와 비교해 diff를 적용한다 — React의 가상 DOM 같은 모델. (2) struct는 값 의미론으로 *경량* — 매번 만들고 버리는 비용이 거의 0. class였다면 매 프레임 수천 개의 힙 할당. (3) 변경 감지는 ObservableObject(=class)가 담당하고, View는 그 state를 *순수 함수처럼* 받아 UI 트리를 생성. (4) 의도치 않은 공유가 불가능 — View 코드가 부수효과 없이 작동하기 쉬움. 만약 View가 class였다면: 매 빌드마다 힙 할당 + ARC 트래픽으로 비싸고, 인스턴스 공유로 인한 미묘한 상태 버그 + 동시 렌더링 시 race 위험, 그리고 SwiftUI의 핵심인 "선언적 diff" 모델이 *명령적 트리 변형* 모델로 퇴보. UIKit은 명령적이라 UIView가 class인 게 자연스럽지만, SwiftUI의 함수형 패러다임에는 struct가 본질적으로 맞다.

---

<div align="center">

**[⬅️ 이전: 값 타입 성능](./04-value-type-performance.md)** | **[홈으로 🏠](../README.md)**

</div>
