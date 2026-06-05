# 메타타입과 미러 — 타입을 값으로 들고 다닌다는 것의 의미

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `T.self`와 `type(of: x)`는 정확히 무엇을 반환하는가? 그 값의 크기와 메모리 모양은?
- 메타타입은 컴파일 시 결정되는가, 런타임에 결정되는가? 두 답이 다를 때는 언제인가?
- `is`/`as?` 검사는 메타타입을 어떻게 활용하는가?
- `Mirror`로 하는 리플렉션은 얼마나 비싼가? 성능 핫 패스에 써도 되는가?
- `T.Type`과 `T.Protocol`의 차이는 무엇인가? `Codable`/`Hashable` 같은 자동 합성과 어떤 관계?

---

## 🔍 왜 이게 존재하는가

### 문제: 타입을 값처럼 다뤄야 할 때

```swift
// 시리얼라이즈 — 타입에 따라 동작이 달라야 함
func decode<T: Decodable>(_ type: T.Type, from data: Data) -> T?

// 의존성 주입 — 타입을 키로 사용
container.register(UserRepository.self) { ... }

// 펙토리 — 어떤 타입의 인스턴스를 만들지 런타임에 결정
let cls: NSObject.Type = ...
let obj = cls.init()
```

이 모든 시나리오에서 "타입 자체"를 변수에 담거나 인자로 전달해야 한다. C에는 그런 개념이 없다(타입은 컴파일 시에만 존재). Java는 `Class<T>` 객체로 표현하고, Swift는 **메타타입(metatype)** 이라는 일급 시민으로 표현한다.

```
요구사항:
  [1] 타입을 일급 값으로 다룰 수 있어야 함 (변수, 인자, 반환)
  [2] 정적 타입 검사가 가능해야 함 (T.self의 정적 타입)
  [3] 동적 타입도 표현 가능해야 함 (type(of: x))
  [4] 리플렉션 — 인스턴스의 구조를 런타임에 들여다보기
  [5] 비용: 사용하지 않으면 0, 사용해도 합리적

해법:
  T.Type = 메타타입 타입
  T.self = 정적 메타타입 값
  type(of: x) = 동적 메타타입 값
  Mirror = 리플렉션 API (구조를 읽는 도구)
```

---

## 😱 잘못된 이해

### Before: T.self는 단지 컴파일러 트릭

```swift
// ❌ "T.self는 그냥 컴파일러에게 'T 타입'이라는 힌트를 주는 표현"

// ✅ 실제:
// T.self는 실제로 *값*이다. T.Type 타입의 값.
// 메모리에 메타데이터 포인터로 표현되며, 변수에 저장하거나 전달 가능
let t: Int.Type = Int.self
let arr: [Any.Type] = [Int.self, String.self, Double.self]
```

### Before: type(of: x) == T.self

`x`가 `T` 타입이라면 `type(of: x)`는 항상 `T.self`라고 생각하기 쉽지만, 다형성이 끼면 다르다.

```swift
class Animal {}
class Dog: Animal {}

let a: Animal = Dog()
print(type(of: a))   // Dog (동적 타입)
print(Animal.self)   // Animal (정적 타입)
print(a is Dog)      // true
```

`a`의 정적 타입은 `Animal`이지만 동적 타입은 `Dog`다. `type(of:)`은 런타임에 실제 객체의 타입을 반환한다.

### Before: Mirror로 모든 프로퍼티를 빠르게 읽을 수 있다

`Mirror`는 리플렉션 API이고, 모든 리플렉션은 비싸다. Mirror는 인스턴스의 메모리 레이아웃을 메타데이터로 해석해 자식 노드를 생성한다. 핫 패스에서 쓰면 안 된다.

```swift
// ❌ 매 인코딩마다 Mirror 사용
func toDict(_ x: Any) -> [String: Any] {
    var dict = [String: Any]()
    for child in Mirror(reflecting: x).children {
        if let label = child.label {
            dict[label] = child.value
        }
    }
    return dict
}

// ✅ 진짜로 빠른 인코딩이 필요하면 Codable의 컴파일 시 합성을 쓴다
```

---

## ✨ 올바른 이해와 패턴

### After: 메타타입의 정체

```swift
let t: Int.Type = Int.self
```

여기서 `Int.Type`은 "Int의 메타타입"이라는 *타입*이고, `Int.self`는 그 타입의 *값*이다.

```
Int                  → 일반 타입
Int.Type             → Int의 메타타입 타입 (Int 자체를 다루는 타입)
Int.self             → 메타타입 값 (런타임에 메타데이터 포인터)
```

메타타입은 값으로 변수에 담을 수 있다.

```swift
let types: [Any.Type] = [Int.self, String.self, Bool.self]
for t in types {
    print(t)         // Int, String, Bool
}
```

### After: T.Type vs T.Protocol

프로토콜에 대해서는 두 종류의 메타타입이 존재한다.

```swift
protocol P {}
struct A: P {}
struct B: P {}

// P.Type — "P를 따르는 모든 타입의 메타타입" 집합
// P.Protocol — "프로토콜 P 자체"

let any: any P.Type = A.self    // OK — A는 P를 따르므로
let proto: P.Protocol = P.self  // OK — P 자체

func use(_ t: any P.Type) {
    // t는 A.self, B.self 등 P를 따르는 어떤 메타타입이든 받을 수 있음
}
```

거의 모든 일상 코드에서는 `P.Type`이 쓰인다. `P.Protocol`은 매우 드물게, 프로토콜 자체를 가리킬 때만 쓰인다.

### After: 메타타입의 메모리 표현

```
Class metatype:
  포인터 한 워드 (8바이트) → Swift 메타데이터 객체
  메타데이터에는 vtable, 필드 오프셋, 프로토콜 conformance 등이 담김

Struct/Enum metatype:
  포인터 한 워드 → 정적 메타데이터
  더 단순 (vtable 없음)

Existential metatype (any P.Type):
  2워드 — (witness table 포인터, 메타타입 포인터)
  프로토콜 디스패치를 위한 witness 정보 동반
```

### After: is / as? 검사의 정체

```swift
let any: Any = 42
if any is Int { ... }       // 동적 타입 확인
if let n = any as? Int { ... }  // 동적 캐스트
```

내부적으로는 다음과 비슷하다.

```swift
if type(of: any) == Int.self { ... }
```

좀 더 정확히는 Swift 런타임의 `swift_dynamicCast` 함수가 호출되어 메타데이터 호환성을 검사한다. 단순 클래스 계층은 빠르지만, 프로토콜 conformance 검사는 conformance 테이블을 뒤져야 해서 좀 더 비싸다.

### After: Mirror의 의미

```swift
struct User { let name: String; let age: Int }

let m = Mirror(reflecting: User(name: "Alice", age: 30))
for child in m.children {
    print(child.label ?? "_", "=", child.value)
}
// name = Alice
// age = 30
```

Mirror는 인스턴스의 메모리 레이아웃을 메타데이터로 해석해 라벨/값 쌍을 펼친다. 비용은 다음과 같다.

- 메타데이터에서 필드 정보 조회
- 각 필드 값을 `Any`로 박싱 (값 타입이면 복사도)
- `children`은 lazy하게 산출하지만 한 번 순회 시 모든 필드를 만진다

---

## 🔬 내부 동작 원리

### 1. SIL에서 본 메타타입

```swift
func use<T>(_ t: T.Type) {
    print(t)
}
use(Int.self)
```

`swiftc -emit-sil`:

```sil
sil hidden @use : $@convention(thin) <T> (@thick T.Type) -> () {
bb0(%t : $@thick T.Type):
  // print 호출 ...
}

sil hidden @main : $... {
  %t = metatype $@thin Int.Type
  // ... use 호출 시 thin → thick 변환
}
```

SIL에서 메타타입은 두 가지로 나뉜다.

- `@thin T.Type` — 컴파일 시 알려진 정적 메타타입 (메모리 차지 0, 정보는 타입 시스템에)
- `@thick T.Type` — 런타임 메타데이터 포인터 (포인터 한 워드)
- `@objc T.Type` — Objective-C 클래스 객체

제네릭 함수에 `T.Type`을 전달할 때는 thick으로 통일된다. 정적으로 알려진 `Int.self`는 thin이다.

### 2. 메타데이터 객체의 구조

Swift 런타임의 메타데이터(`TargetMetadata`)는 대략 다음과 같은 모양이다(단순화).

```
class metadata 객체:
  ┌──────────────────────────┐
  │ kind            (8 bytes)│  ← Class/Struct/Enum/...
  ├──────────────────────────┤
  │ superclass meta (8 bytes)│  (클래스의 경우)
  ├──────────────────────────┤
  │ destructor      (8 bytes)│
  ├──────────────────────────┤
  │ value witness table ptr  │  ← 복사/소멸/이동의 vtable
  ├──────────────────────────┤
  │ vtable ... methods       │  ← 메서드 디스패치 테이블
  ├──────────────────────────┤
  │ field offsets / generic args
  └──────────────────────────┘
```

`Int.self`의 메타데이터는 컴파일 시 만들어져 read-only 영역에 박혀 있고, 클래스 메타데이터는 객체 헤더가 가리키는 isa 포인터로 접근된다.

### 3. type(of:)의 정체

```swift
let a: Animal = Dog()
let t = type(of: a)
```

`type(of: a)`는 컴파일러 인트린식이다. SIL에서는 `value_metatype` 명령으로 표현된다.

```sil
%t = value_metatype $@thick Animal.Type, %a : $Animal
```

런타임은 객체의 isa 포인터를 따라가 실제 메타데이터를 얻는다. 그 결과의 정적 타입은 `Animal.Type`이지만 런타임 값은 `Dog`의 메타데이터를 가리킨다.

### 4. is / as?의 호출

```swift
let any: Any = Dog()
let d = any as? Dog
```

SIL:

```sil
%result = checked_cast_addr_br take_always %any : $*Any to $Dog, bb_success, bb_fail
```

런타임 헬퍼 `swift_dynamicCast`가 호출되어 다음을 검사한다.

- 소스의 동적 타입 메타데이터 조회
- 타겟 타입의 메타데이터와 호환 검사 (계층/conformance)
- 호환이면 캐스트, 아니면 nil

단순한 클래스 계층은 isa 체인을 따라가는 정도로 끝나지만, 프로토콜 conformance는 conformance 테이블 조회가 필요해 더 비싸다.

### 5. Mirror의 구현

`Mirror`는 메타데이터의 필드 정보를 사용해 인스턴스의 메모리에서 각 필드를 읽는다.

```swift
public struct Mirror {
    public let subjectType: Any.Type
    public let children: Children   // AnyCollection<Child>
    public let displayStyle: DisplayStyle?
    public let superclassMirror: Mirror?
}
```

구현 핵심(개념):

```
Mirror(reflecting: x):
  1) type(of: x)로 메타데이터 획득
  2) 메타데이터의 필드 디스크립터 순회
  3) 각 필드의 (이름, 오프셋, 타입) 정보로 인스턴스 메모리에서 값 추출
  4) 값을 Any로 박싱해 Child 생성
```

이 모든 게 매 호출마다 일어난다. 캐싱은 없다.

### 6. Codable과의 비교 — 자동 합성

`Codable` 적합성을 자동 합성하는 경우, 컴파일러는 매크로처럼 `init(from:)`/`encode(to:)`를 컴파일 시 합성한다. Mirror로 런타임에 필드를 읽지 않는다.

```swift
struct User: Codable {
    let name: String
    let age: Int
    // 컴파일러가 자동 합성한 init(from:), encode(to:)가 들어감
}
```

따라서 `JSONEncoder().encode(user)`는 Mirror가 아니라 컴파일 시 생성된 코드가 직접 필드를 인코딩한다. **빠르다**. 반대로 `Codable`이 아닌 임의의 `Any`를 인코딩해야 한다면 Mirror를 써야 하고, 느려진다.

### 7. 메타타입을 키로 쓴 딕셔너리

```swift
var registry: [ObjectIdentifier: Any] = [:]
registry[ObjectIdentifier(User.self)] = User(...)
```

`Any.Type`은 `Hashable`이 아니다. `ObjectIdentifier(T.self)`로 감싸야 키로 쓸 수 있다. `ObjectIdentifier`는 메타데이터 포인터의 주소를 그대로 해시한다.

---

## 💻 실험으로 확인하기

### 실험 1: 메타타입의 크기

```swift
import Foundation

class C {}
struct S {}
enum E { case a }
protocol P {}
struct ConformS: P {}

print(MemoryLayout<C.Type>.size)            // 8 (포인터 한 워드)
print(MemoryLayout<S.Type>.size)            // 8
print(MemoryLayout<E.Type>.size)            // 8
print(MemoryLayout<P.Type>.size)            // 16 (existential metatype)
print(MemoryLayout<Any.Type>.size)          // 8
```

### 실험 2: type(of:) vs T.self

```swift
class Animal { class func name() -> String { "Animal" } }
class Dog: Animal { override class func name() -> String { "Dog" } }

let a: Animal = Dog()

let dynamic = type(of: a)       // Dog
let stat: Animal.Type = Animal.self

print(dynamic.name())   // "Dog"  — 동적 디스패치
print(stat.name())      // "Animal"

print(dynamic == Animal.self)   // false
print(dynamic == Dog.self)      // true
```

### 실험 3: is / as? 비용

```swift
import Foundation

protocol P {}
struct A: P {}

let arr: [Any] = Array(repeating: A(), count: 10_000_000)

var hits = 0
let t0 = Date()
for x in arr {
    if x is P { hits += 1 }
}
print("is P: \((Date().timeIntervalSince(t0) * 1000).rounded()) ms")

let t1 = Date()
for x in arr {
    if x is A { hits += 1 }
}
print("is A: \((Date().timeIntervalSince(t1) * 1000).rounded()) ms")
```

전형적 결과:

```
is P: ~250 ms  (conformance 검사, 메타데이터 조회)
is A: ~120 ms  (구체 타입 비교, 더 단순)
```

### 실험 4: Mirror 비용

```swift
import Foundation

struct U { var a: Int; var b: String; var c: Double }
let u = U(a: 1, b: "x", c: 2.0)

let t0 = Date()
for _ in 0..<1_000_000 {
    _ = Mirror(reflecting: u).children.first?.value
}
print("Mirror: \((Date().timeIntervalSince(t0) * 1000).rounded()) ms")

let t1 = Date()
for _ in 0..<1_000_000 {
    _ = u.a
}
print("Direct: \((Date().timeIntervalSince(t1) * 1000).rounded()) ms")
```

전형적 결과:

```
Mirror: ~1200 ms   (메타데이터 + Any 박싱)
Direct: ~5 ms      (직접 필드 접근)
```

약 200~300배 차이. 핫 패스 금지.

### 실험 5: 메타타입을 ID로

```swift
import Foundation

class Service { let label: String; init(_ s: String) { label = s } }

var registry: [ObjectIdentifier: Service] = [:]

func register<T>(_ type: T.Type, _ instance: Service) {
    registry[ObjectIdentifier(type)] = instance
}

func resolve<T>(_ type: T.Type) -> Service? {
    registry[ObjectIdentifier(type)]
}

class Foo {}
class Bar {}

register(Foo.self, Service("for foo"))
register(Bar.self, Service("for bar"))

print(resolve(Foo.self)?.label ?? "nil")  // "for foo"
print(resolve(Bar.self)?.label ?? "nil")  // "for bar"
```

---

## 📊 측정

```
메모리 (Swift 6, arm64 macOS):

  Int.Type, String.Type, MyClass.Type   8 바이트 (포인터)
  any P.Type                            16 바이트 (existential metatype)
  Mirror 인스턴스 자체                  ~40+ 바이트 (subjectType + children sequence)

메타타입 비교 (==):
  T.self == U.self  ≈ 5 ns  (포인터 비교)

캐스트 비용 (1억 회, -O):
  x is ConcreteClass    ~30 ms
  x is Protocol         ~80 ms   (conformance 룩업)
  x as? ConcreteClass   ~50 ms
  x as? Protocol        ~120 ms

Mirror 비용 (100만 회):
  Mirror(reflecting:) 생성       ~400 ms
  + .children 한 번 순회        ~800 ms
  → 인스턴스당 ~1.2 마이크로초

Codable 자동 합성 vs Mirror:
  JSONEncoder + Codable          ~10x 빠름  (정적 코드)
  JSONSerialization + Mirror-like ~10x 느림 (런타임 룩업)

ObjectIdentifier 해시:
  포인터 그대로 해싱 → O(1), 거의 0 비용
```

---

## 🤔 트레이드오프

```
메타타입 사용:
  ✅ 의존성 주입, 팩토리, 시리얼라이즈에 필수
  ✅ 포인터 한 워드라 가벼움
  ✅ 정적 타입 검사 + 런타임 다형성 모두 표현 가능
  ❌ 메타타입 자체를 비교할 때 어셈블리 차원의 포인터 비교지만,
     P.Type 같은 existential metatype은 witness 룩업이 따라옴

Mirror (리플렉션):
  ✅ Any 타입의 구조를 들여다보는 유일한 표준 방법
  ✅ 디버깅, 디스크립션, 일회성 변환에 유용
  ❌ 매 호출마다 메타데이터 룩업 + Any 박싱
  ❌ 캐싱이 없음 — 같은 타입을 반복 미러링해도 비용 그대로
  ❌ 핫 패스에서는 200~1000배 느림

대안:
  Codable 자동 합성 — 컴파일 시 코드 생성, Mirror 안 씀
  매크로 (#macro) — 컴파일 시 보일러플레이트 합성
  KeyPath — 컴파일 시 결정된 필드 접근자, 미러보다 훨씬 빠름

vs Java reflection:
  Java: Class<T>, Field, Method 모두 객체. 캐싱은 사용자 책임
  Swift: T.Type은 값. Mirror는 매 호출 새로 생성. 둘 다 사용자가 캐싱

vs Rust:
  Rust는 표준 리플렉션 없음 (TypeId, std::any::Any 정도)
  대안: serde + procedural macros (컴파일 시 코드 생성)
  Swift의 Codable + 매크로와 유사한 방향

언제 Mirror를 쓸까:
  로깅/디버깅 dump 함수
  CustomReflectable 구현 (대화형 디버거 표시)
  비-Codable 타입의 일회성 변환

언제 쓰지 말까:
  매 프레임마다 호출되는 코드
  대량 데이터 시리얼라이즈 (Codable 사용)
  성능이 중요한 헬퍼 (직접 접근 또는 KeyPath)
```

---

## 📌 핵심 정리

```
메타타입은 일급 시민
  Int                 = 타입
  Int.Type            = 메타타입 타입
  Int.self            = 메타타입 값 (8바이트 포인터)
  type(of: x)         = 동적 메타타입 (런타임 isa 추적)

T.Type vs T.Protocol
  P.Type — "P를 따르는 어떤 타입의 메타타입"
  P.Protocol — "프로토콜 P 자체"
  일상 코드는 P.Type이 거의 전부

is / as?
  swift_dynamicCast 호출
  클래스 계층: isa 추적 — 빠름
  프로토콜: conformance 테이블 룩업 — 더 느림

Mirror = 리플렉션
  매 호출마다 메타데이터 룩업 + Any 박싱
  핫 패스 절대 금지 (200~1000배 느림)
  대안: Codable 자동 합성, 매크로, KeyPath

메타데이터 객체
  Swift 런타임이 관리하는 구조체
  클래스: vtable, 슈퍼클래스, isa
  값 타입: value witness table (복사/소멸 vtable)
  컴파일 시 생성, read-only 영역에 배치

ObjectIdentifier
  메타타입을 Hashable 키로 쓸 때 wrapper
  DI 컨테이너, 캐시 키의 표준 패턴

vs Java Class<T>: Java는 객체, Swift는 값(포인터)
vs Rust TypeId: 비슷한 모델, Rust가 더 제한적
vs C: 메타타입 개념 자체 없음, sizeof 한정

다음 챕터 예고
  Chapter 7 → SIL/Instruments로 ARC·디스패치·메모리를 진단하기
              (지금까지 본 모든 내부 동작을 도구로 직접 관찰)
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 코드는 정적/동적 메타타입의 차이를 보여준다. 각각 무엇이 출력되며, 이유는 무엇인가?
```swift
class Animal { class func sound() -> String { "?" } }
class Dog: Animal { override class func sound() -> String { "Woof" } }

let a: Animal = Dog()
print(Animal.sound())
print(type(of: a).sound())
```

**Q2.** `as?`로 프로토콜 캐스트를 하는 비용이 구체 클래스 캐스트보다 비싸다. 정확히 어떤 단계가 추가되며, 핫 패스에서 이걸 회피하는 방법은?

**Q3.** Mirror가 매 호출마다 메타데이터를 룩업한다고 했다. 그렇다면 같은 타입을 100만 번 미러링할 때, 메타데이터 룩업 자체를 캐싱하는 메커니즘을 사용자가 만들 수 있는가? 만들 수 있다면 얼마나 빨라지는가?

> 💡 **해설**
>
> **Q1.** 출력은 `"?"`와 `"Woof"`다. `Animal.sound()`는 메타타입이 컴파일 시 `Animal`로 못 박힌 정적 호출이라 Animal의 구현이 호출된다. 반면 `type(of: a).sound()`는 `type(of: a)`가 런타임에 Dog의 메타데이터를 반환하고, 클래스 메서드 호출은 vtable을 통한 디스패치라 Dog의 오버라이드가 호출된다. 이 동작은 일반 인스턴스 메서드의 다형성과 정확히 같은 메커니즘을 클래스 메서드(metatype 메서드)에도 적용한 것이다. 흥미로운 점은 struct에는 이런 다형성이 없다는 것이다. struct는 상속이 없으므로 type(of: s)와 S.self는 항상 같은 메타타입이고 디스패치는 정적이다. 클래스의 동적 메타타입은 ARC 런타임이 isa 포인터를 추적하는 것과 같은 메커니즘으로 결정된다.
>
> **Q2.** 구체 클래스 캐스트는 isa 체인을 따라가며 슈퍼클래스 비교를 하는 정도라 보통 0~3회의 포인터 비교로 끝난다. 프로토콜 캐스트는 다르다. 런타임은 소스 타입의 *protocol conformance table*을 찾아 해당 프로토콜의 witness가 등록되어 있는지 확인해야 한다. conformance 테이블은 모듈마다 분산되어 있고, 동적으로 등록될 수도 있어(예: extension에서의 conformance 추가) 룩업 자체가 해시 테이블 또는 선형 탐색이 된다. 핫 패스에서 회피하려면 첫째, 정적으로 타입을 알 수 있게 코드를 재구성한다(제네릭 `<T: P>`로 받으면 컴파일 시 정적 디스패치). 둘째, 캐스트 결과를 변수에 저장해 반복 캐스트를 피한다. 셋째, "P를 따른다"는 사실을 enum으로 인코딩한다(`enum Item { case foo(Foo), case bar(Bar) }`)면 switch가 한 번의 태그 검사로 끝난다. 넷째, `class`가 아닌 `protocol` 기반 디자인이 정말 필요한지 재검토한다 — `any P` 대신 `some P`나 제네릭이 가능한지. 인덱서 자체를 `[ConcreteType]`로 두는 게 보통 가장 빠르다.
>
> **Q3.** 가능하다. 캐싱 키는 `ObjectIdentifier(T.self)`로 만들 수 있고, 값은 한 번 Mirror로 얻은 필드 정보(라벨, 오프셋, 추출 함수)를 보관한 구조체로 만들면 된다.
> ```swift
> struct FieldInfo {
>     let label: String
>     let offset: Int
>     let extract: (Any) -> Any
> }
> var cache: [ObjectIdentifier: [FieldInfo]] = [:]
>
> func reflect<T>(_ x: T) -> [FieldInfo] {
>     let id = ObjectIdentifier(T.self)
>     if let cached = cache[id] { return cached }
>     let m = Mirror(reflecting: x)
>     let infos = m.children.compactMap { ... }
>     cache[id] = infos
>     return infos
> }
> ```
> 이렇게 하면 첫 호출만 Mirror 비용을 내고 이후엔 딕셔너리 룩업으로 끝난다. 성능은 10~50배 향상 가능하다. 단, 함정이 있다. 첫째, 캐시 자체가 다중 스레드 환경에서 안전하지 않다(NSLock 등 필요). 둘째, 제네릭/연관 타입을 가진 타입은 같은 구조라도 다른 `T.self`로 인식되어 캐시 중복이 발생할 수 있다. 셋째, 가장 빠른 방법은 여전히 Codable 자동 합성이다. 자동 합성된 `encode(to:)` 는 Mirror를 우회하고 직접 필드를 만진다. Mirror를 캐싱해 빨라진 결과보다 자동 합성이 보통 더 빠르다. Mirror는 "Any를 다뤄야만 하는" 경우의 마지막 도구이고, Codable이나 매크로가 가능한 영역에서는 후자가 항상 정답이다. iOS 17/Swift 5.9+에서 도입된 `Observable` 매크로도 같은 철학으로, 런타임 KVO/리플렉션 대신 컴파일 시 코드 합성을 택했다.

---

<div align="center">

**[⬅️ 이전: property wrapper / result builder](./05-wrapper-and-builder.md)** | **[홈으로 🏠](../README.md)**

</div>
