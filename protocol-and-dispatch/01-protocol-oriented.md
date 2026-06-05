# 프로토콜 지향 — 상속이 아니라 조합으로 다형성을 표현하기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "프로토콜 지향 프로그래밍(POP)"이 단지 인터페이스를 많이 쓰자는 말과 어떻게 다른가?
- Swift는 왜 다중 상속을 막으면서도 다중 프로토콜 채택은 허용하는가? 다이아몬드 문제는 어디로 사라지는가?
- `struct`와 `enum`이 상속을 못 하는데도 다형적으로 동작할 수 있는 메커니즘은 무엇인가?
- 프로토콜 익스텐션이 "기본 구현"을 제공할 수 있다는 사실은 디스패치에 어떤 부작용을 만드는가?
- POP의 한계는 무엇이며, 클래스 상속이 여전히 필요한 시나리오는 어떤 경우인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 클래스 상속이라는 한 가지 도구만 가지면 모든 것이 못이 된다

Objective-C 시절의 코코아는 클래스 상속을 다형성의 핵심 수단으로 사용했다. `UIView` 하나가 모든 시각 요소의 조상이 되고, `NSObject`가 모든 객체의 뿌리가 된다. 이 구조는 두 가지 문제를 만들었다.

```swift
// 문제 상황 1: 상속 트리가 깊어지면 책임이 흩어진다
class Vehicle { func move() { /* ... */ } }
class WheeledVehicle: Vehicle { func roll() { /* ... */ } }
class Car: WheeledVehicle { func honk() { /* ... */ } }
class SportsCar: Car { func boost() { /* ... */ } }

// SportsCar가 "Vehicle 이다"는 사실은 4단계 상속을 거쳐야 알 수 있다
// 중간에 끼어 있는 WheeledVehicle, Car의 변경이 SportsCar에 전부 영향
// "코드 재사용"을 위해 만든 상속이 결합도를 폭발시킨다
```

```swift
// 문제 상황 2: 값 타입은 상속이 불가능하다
struct Point { let x: Double; let y: Double }
struct ColoredPoint: Point { ... }  // 컴파일 에러
// 값 의미론을 유지하면서 다형성을 표현할 방법이 없다
// → 모든 다형적 코드를 클래스로 작성해야 한다
//   → 의도치 않은 참조 의미론과 ARC 트래픽 발생
```

```
다형성의 두 축 (Liskov):
  [1] 같은 메시지에 다른 응답을 한다 (서브타입 다형성)
  [2] 코드 재사용을 위해 부모-자식 관계를 만든다 (상속)

  → OO는 [1]을 위해 [2]를 도구로 빌려왔다
  → 그런데 [2]는 결합도를 만든다 (강한 그래프)
  → [2] 없이 [1]만 표현할 수 없을까?

해결의 두 갈래:
  [A] 상속을 더 잘 쓰자 — 추상 클래스, 인터페이스 분리 원칙
  [B] 상속을 다형성에서 분리하자 — 프로토콜(인터페이스)로 [1]을, 컴포지션으로 [2]를
```

Swift의 선택은 [B]였다. 프로토콜이 다형성의 단위가 되고, 익스텐션이 코드 재사용의 단위가 된다. 클래스 상속은 *참조 의미론을 공유해야 할 때*만 쓰는 부가 도구로 격하된다.

---

## 😱 잘못된 이해

### Before 1: "POP = 인터페이스(프로토콜)를 많이 쓰는 것"

```swift
// 잘못된 이해
protocol Drawable {
    func draw()
}

class Circle: Drawable {
    func draw() { print("circle") }
}

class Square: Drawable {
    func draw() { print("square") }
}

// "프로토콜을 썼으니 POP 한 거다"
```

이것은 정확히 자바의 인터페이스 사용 방식이다. 프로토콜을 *타입의 형식적 계약*으로만 보는 관점에 머무른다. Swift의 POP는 여기서 한 걸음 더 나간다. 프로토콜에 *기본 구현*을 붙일 수 있고, 이 기본 구현이 곧 코드 재사용의 단위가 된다는 점이다. 인터페이스가 "할 수 있는 일의 목록"에 그치지 않고 "그 일을 하는 방법까지 함께 들고 다니는 단위"가 된다.

### Before 2: "프로토콜은 클래스의 추상화일 뿐이다"

```swift
// 잘못된 이해
protocol Repository {
    func find(id: Int) -> User?
}

class UserRepository: Repository { ... }
// "프로토콜은 인터페이스, 구현은 클래스" — 자바 패턴 그대로
```

이 관점은 `struct`와 `enum`이 1급 시민이라는 사실을 놓친다. Swift에서 `Equatable`, `Hashable`, `Codable`, `Collection`은 죄다 프로토콜이고 표준 라이브러리의 거의 모든 값 타입이 이를 채택한다. 다형성의 단위가 클래스가 아니라 *어떤 타입이든* 채택할 수 있는 프로토콜이라는 사실이 POP의 출발점이다.

### Before 3: "프로토콜은 항상 동적 디스패치다"

```swift
func render<T: Drawable>(_ shape: T) {
    shape.draw()   // 동적 디스패치?
}

func render(_ shape: any Drawable) {
    shape.draw()   // 동적 디스패치?
}
```

둘 다 프로토콜을 쓰지만 디스패치 방식은 정반대다. 위쪽 제네릭 버전은 컴파일 시 *특수화*되어 정적 호출로 풀린다. 아래쪽 `any` 버전은 *existential container*로 박싱되어 witness table을 통한 간접 분기로 호출된다. "프로토콜을 쓴다"는 표현은 어떤 종류의 디스패치가 발생할지에 대해 아무 정보도 주지 않는다. 이 분기점은 5장에서 자세히 본다.

---

## ✨ 올바른 이해와 패턴

### After 1: 프로토콜은 "동사의 집합", 익스텐션은 "그 동사의 표준 구현"

```swift
// 능력을 나타내는 프로토콜
protocol Drawable {
    func draw()
}

// 그 능력으로부터 자연스럽게 도출되는 구현은 익스텐션에 둔다
extension Drawable {
    func drawTwice() {
        draw()
        draw()
    }

    func drawWithFrame() {
        print("┌────┐")
        draw()
        print("└────┘")
    }
}

// 채택자는 핵심 동사 한 개만 구현하면 파생 동사들을 공짜로 얻는다
struct Circle: Drawable {
    func draw() { print("○") }
}

let c = Circle()
c.drawTwice()       // ○ ○
c.drawWithFrame()   // 프레임 안에 ○
```

이 패턴이 `Collection`이나 `Sequence`의 설계 그대로다. `Sequence`는 단 하나, `makeIterator()`만 요구하고 `map`, `filter`, `reduce` 같은 수십 개의 알고리듬은 *기본 구현*으로 제공된다. 채택자는 최소 요구사항만 만족시키면 모든 알고리듬을 얻는다. 이것이 POP의 "최소 요구사항 → 풍부한 파생 능력" 패턴이다.

### After 2: 다중 프로토콜 채택은 다이아몬드 문제를 만들지 않는다

```swift
protocol Identifiable {
    var id: Int { get }
}

protocol Named {
    var name: String { get }
}

protocol Stored: Identifiable, Named {
    // 상속 트리가 아니라, "동시에 채택해야 할 능력의 합"
}

struct User: Stored {
    let id: Int
    let name: String
}
```

여기서 `Stored`가 `Identifiable`과 `Named`를 동시에 요구하지만, 다이아몬드 상속의 핵심 문제(*같은 메서드를 양쪽 부모가 다르게 구현*했을 때 어떤 것을 쓸 것인가)는 발생하지 않는다. 프로토콜은 *요구사항만* 가지고 *구현을 가지지 않기* 때문이다. 익스텐션 기본 구현이 겹친다면 컴파일 에러로 명시적 해소를 요구한다. C++ virtual 상속 같은 런타임 트릭이 필요 없다.

```
클래스 다이아몬드:
       A
      / \
     B   C   <- A의 멤버를 각자 어떻게 가질지(공유? 복제?) 결정해야 함
      \ /
       D     <- A.foo() 호출 시 B.foo()와 C.foo() 중 어느 것?

프로토콜 다이아몬드:
       P_A   <- 요구사항만 존재 (멤버 저장 없음)
      / \
   P_B   P_C
      \ /
     struct D
     → D는 자신의 저장 프로퍼티를 갖고, 어떤 메서드든 자신이 구현
     → "공유할 멤버"라는 개념 자체가 없으므로 다이아몬드가 사라짐
```

### After 3: 값 타입도 다형성의 1급 시민이 된다

```swift
protocol Shape {
    func area() -> Double
}

struct Circle: Shape {
    let radius: Double
    func area() -> Double { .pi * radius * radius }
}

struct Square: Shape {
    let side: Double
    func area() -> Double { side * side }
}

// 제네릭으로 사용하면 정적 디스패치 (특수화)
func totalArea<S: Shape>(_ shapes: [S]) -> Double {
    shapes.reduce(0) { $0 + $1.area() }
}

// any로 사용하면 동적 디스패치 (existential)
func totalArea(_ shapes: [any Shape]) -> Double {
    shapes.reduce(0) { $0 + $1.area() }
}
```

값 타입이 클래스 없이 다형적으로 동작한다는 사실은 *복사 의미론을 유지한 채 다형성을 표현*할 수 있다는 뜻이다. ARC 트래픽이 발생하지 않고, 스택 할당이 가능하며, 캐시 친화적인 메모리 레이아웃을 갖는다. 4장 뒷부분에서 보겠지만 이 차이가 성능에서 큰 의미를 갖는다.

---

## 🔬 내부 동작 원리

### 1. 프로토콜 채택은 무엇을 만드는가

프로토콜을 채택한다는 것은 컴파일러에게 두 가지 산출물을 만들도록 지시하는 일이다. (1) 그 타입이 프로토콜의 모든 요구사항을 만족한다는 *컨포먼스 메타데이터*, (2) 요구사항 메서드들을 가리키는 *witness table* — 함수 포인터의 배열이다. 자세한 구조는 3번째 문서에서 본다. 여기서는 SIL이 어떻게 보이는지만 가볍게 확인하자.

```swift
protocol Drawable {
    func draw()
}

struct Circle: Drawable {
    func draw() { print("○") }
}

func render(_ d: any Drawable) {
    d.draw()
}

render(Circle())
```

`swiftc -emit-sil` 출력을 핵심만 발췌하면 다음과 같다.

```
// Circle의 Drawable 컨포먼스용 witness table
sil_witness_table hidden Circle: Drawable module main {
  method #Drawable.draw: <Self where Self : Drawable> (Self) -> () -> ()
    : @$s4main6CircleVAA8DrawableA2aDP4drawyyFTW
}

// render 함수 본문
sil hidden @$s4main6renderyyAA8Drawable_pF : $@convention(thin) (@in_guaranteed any Drawable) -> () {
bb0(%0 : $*any Drawable):
  %1 = open_existential_addr immutable_access %0 : $*any Drawable to $*@opened("...") Drawable
  %2 = witness_method $@opened("...") Drawable, #Drawable.draw : ...
  %3 = apply %2(%1) : ...
  return
}
```

핵심 두 가지가 보인다. `open_existential_addr`은 박싱된 existential을 풀어 내부 타입에 접근하는 인스트럭션이고, `witness_method`는 witness table에서 함수 포인터를 꺼내는 인스트럭션이다. 이 두 단계를 거쳐야 `draw()`가 호출된다. 정적 디스패치보다 분명히 비싸지만, *상속이 아니라 컨포먼스로* 다형성을 표현하기 위한 메커니즘이다.

### 2. 익스텐션 기본 구현은 별도의 함수다

```swift
extension Drawable {
    func drawTwice() {
        draw()
        draw()
    }
}
```

SIL을 보면 `drawTwice`는 *witness table에 등록되지 않는다*. 단지 프로토콜 타입을 첫 인자로 받는 일반 함수로 컴파일된다.

```
sil hidden @$s4main8DrawablePAAE9drawTwiceyyF : $@convention(method) <Self where Self : Drawable> (@in_guaranteed Self) -> () {
  // ... self.draw()를 두 번 호출 ...
}
```

이 사실은 6번째 문서에서 다룰 "익스텐션 디스패치의 함정"의 직접적 원인이다. 익스텐션의 기본 구현은 *요구사항이 아니라 일반 함수*이므로 정적 디스패치되고, 채택 타입이 같은 이름의 메서드를 정의해도 *오버라이드되지 않는다*.

### 3. 다중 프로토콜 채택의 메모리 표현

여러 프로토콜을 채택해도 채택 타입의 메모리 레이아웃은 변하지 않는다. 각 프로토콜에 대해 *별도의 witness table*이 만들어질 뿐이다.

```swift
struct User: Identifiable, Named, Equatable {
    let id: Int
    let name: String
}
```

컴파일 결과 `User`의 sizeof는 여전히 `Int + String`의 합이다. 별도로 `User: Identifiable`, `User: Named`, `User: Equatable` 세 개의 witness table이 컴파일 단위 어딘가에 정적 데이터로 박혀 있을 뿐이다. 채택 수가 늘어도 인스턴스 메모리는 늘지 않는다. 자바의 인터페이스가 클래스에 vtable을 합치는 방식과 본질적으로 다르다.

---

## 💻 실험으로 확인하기

### 실험 1: 클래스 상속 없이 값 타입 다형성 구현

```swift
import Foundation

protocol Shape {
    func area() -> Double
    func describe() -> String
}

extension Shape {
    func describe() -> String {
        "shape with area \(area())"
    }
}

struct Circle: Shape {
    let radius: Double
    func area() -> Double { .pi * radius * radius }
}

struct Square: Shape {
    let side: Double
    func area() -> Double { side * side }
}

struct Triangle: Shape {
    let base: Double
    let height: Double
    func area() -> Double { 0.5 * base * height }
    func describe() -> String { "triangle area=\(area())" }   // 커스텀 구현
}

let shapes: [any Shape] = [
    Circle(radius: 1),
    Square(side: 2),
    Triangle(base: 3, height: 4)
]

for s in shapes {
    print(s.describe())
}
// 출력:
//   shape with area 3.141592...
//   shape with area 4.0
//   triangle area=6.0
```

핵심 관찰: 어떤 구조체도 상속 관계가 없다. `Shape`를 채택했다는 사실만으로 `[any Shape]` 배열에 함께 담기고 `describe()`가 다형적으로 호출된다. `Triangle`처럼 기본 구현을 가진 메서드를 *요구사항으로 다시 선언하지 않고* 익스텐션 외부에서 다시 정의한 경우의 동작은 6번째 문서에서 다룬다 — 결론만 미리 말하면 `any Shape`로 호출하면 `Triangle`의 구현이 불리지만 정의 위치에 따라 함정이 있다.

### 실험 2: 다중 프로토콜 채택 후 witness table 개수 확인

```bash
# user.swift
protocol Identifiable { var id: Int { get } }
protocol Named { var name: String { get } }
struct User: Identifiable, Named {
    let id: Int
    let name: String
}

# SIL에서 witness table 확인
swiftc -emit-sil user.swift | grep sil_witness_table
# 출력:
#   sil_witness_table hidden User: Identifiable module main { ... }
#   sil_witness_table hidden User: Named module main { ... }
```

채택한 프로토콜 개수만큼 witness table이 생성된다. 인스턴스 크기는 변하지 않지만 컴파일 결과물의 정적 데이터 크기는 증가한다.

### 실험 3: 기본 구현으로 알고리듬 재사용

```swift
protocol Container {
    associatedtype Element
    var count: Int { get }
    subscript(i: Int) -> Element { get }
}

extension Container {
    func forEach(_ body: (Element) -> Void) {
        for i in 0..<count { body(self[i]) }
    }

    func map<T>(_ transform: (Element) -> T) -> [T] {
        var result: [T] = []
        for i in 0..<count { result.append(transform(self[i])) }
        return result
    }
}

struct FixedArray: Container {
    let storage: [Int]
    var count: Int { storage.count }
    subscript(i: Int) -> Int { storage[i] }
}

let a = FixedArray(storage: [1, 2, 3])
a.forEach { print($0) }
let squared = a.map { $0 * $0 }
print(squared)  // [1, 4, 9]
```

`FixedArray`는 `count`와 `subscript` 두 요구사항만 만족했을 뿐인데 `forEach`와 `map`을 자동으로 얻었다. 이것이 표준 라이브러리의 `Sequence`와 `Collection`이 동작하는 방식 그대로다.

---

## 📊 측정

각 디스패치 방식의 비용은 7번째 문서에서 정량적으로 측정한다. 여기서는 *설계 차원*에서 POP가 어떤 자원 영향을 갖는지만 정리한다.

```
1. 인스턴스 메모리 (struct + 프로토콜 채택 N개)
   sizeof(struct) 자체는 N과 무관 — witness table은 정적 데이터
   → 클래스 상속처럼 vtable 포인터를 인스턴스에 박지 않음

2. 컴파일 산출물 크기
   N개 프로토콜 채택 → N개 witness table 추가
   각 witness table ≈ (요구사항 개수 × 포인터 크기) + 헤더
   요구사항 5개 프로토콜의 witness table ≈ 약 50~60 바이트

3. 호출 비용 (대략적 비교, 정확한 측정은 07 참조)
   static call          : ~1 ns       (직접 호출 / 인라인 가능)
   witness-table call   : ~3~5 ns     (테이블 인덱스 + 간접 호출)
   existential 박싱+호출 : ~10~30 ns   (위에 박싱 비용 추가)
   objc_msgSend         : ~5~15 ns    (캐시 hit / miss 따라)

4. 익스텐션 기본 구현 vs 직접 구현
   같은 시그니처라면 호출 비용은 동일
   차이는 디스패치 방식 결정 시점 — 06 문서에서 자세히
```

POP의 핵심은 "다형성의 단위를 클래스에서 프로토콜로 옮기면 *값 타입이 정적 디스패치로* 다형적이 될 수 있다"는 것이다. 제네릭 + 프로토콜 제약 조합이 zero-cost 추상화의 출발점이 된다.

---

## 🤔 트레이드오프

```
POP 채택의 이득
  ✅ 값 타입(struct/enum)을 다형성의 1급 시민으로 사용
  ✅ 다이아몬드 상속 문제 자체가 발생하지 않음
  ✅ "최소 요구사항 + 풍부한 기본 구현" 패턴으로 라이브러리 설계 단순화
  ✅ 제네릭과 결합 시 zero-cost 다형성 (특수화 후 정적 호출)
  ✅ 클래스 상속이 만드는 강한 결합 그래프를 깨뜨림

POP의 한계
  ❌ "상태(저장 프로퍼티)를 상속받고 싶다"는 요구는 클래스가 더 자연스러움
  ❌ 익스텐션 기본 구현의 디스패치 함정 (06 참조)
  ❌ associatedtype을 가진 프로토콜은 existential 사용에 제약 (Swift 5.7부터 완화)
  ❌ 프로토콜 컨포먼스가 모듈 경계를 넘으면 retroactive conformance 충돌 가능성
  ❌ 큰 프로토콜의 자동 합성(Codable 등)은 컴파일 시간 비용을 만든다

클래스 상속이 여전히 적절한 경우
  Cocoa/Cocoa Touch와의 상호운용 (UIView 서브클래싱 등)
  참조 의미론과 정체성이 의미적으로 필수일 때 (네트워크 세션, 캐시)
  부모 클래스의 저장 프로퍼티 자체를 상속하고 싶을 때
  Objective-C에 노출해야 할 때 (NSObject 상속 + @objc)
```

---

## 📌 핵심 정리

```
프로토콜 지향(POP)의 본질
  다형성의 단위를 "클래스 상속 트리"에서 "프로토콜 채택"으로 이동
  코드 재사용의 단위를 "부모 클래스"에서 "프로토콜 익스텐션"으로 이동
  → 상속과 다형성이 분리됨

값 타입도 다형성의 1급 시민
  struct/enum이 프로토콜을 채택하면 같은 다형적 코드를 공유 가능
  복사 의미론을 유지한 채 다형성을 표현 → ARC 비용 없는 다형성

다이아몬드 문제의 소멸
  프로토콜은 요구사항만, 멤버 저장이 없음
  채택 타입이 자신의 저장과 구현을 책임짐 → "어느 부모 것을 쓰나" 질문 자체가 발생 안 함

최소 요구사항 + 풍부한 기본 구현
  Sequence가 makeIterator()만 요구하고 수십 알고리듬을 기본 제공
  채택자는 최소 동사만 구현, 파생 동사는 익스텐션이 책임

디스패치 방식과 별개 개념
  "프로토콜을 쓴다" ≠ "동적 디스패치"
  제네릭 + 프로토콜 제약 → 정적(특수화)
  any Protocol           → 동적(existential)
  → 다음 문서에서 디스패치 4종을 분류한다

다음 문서 예고
  02 → 메서드 디스패치 4종 (static·vtable·witness table·objc_msgSend)
       각 디스패치가 어떤 조건에서 발동되는지, 어셈블리 수준에서 어떻게 보이는지
```

---

## 🤔 생각해볼 문제

**Q1.** "프로토콜 지향은 인터페이스를 많이 쓰는 것과 같다"는 주장은 자바 개발자가 자주 한다. 이 주장이 부분적으로만 맞는 이유를 두 가지 들어보라.

**Q2.** 다음 두 설계 중 어느 쪽이 POP의 정신에 더 부합하는가? 그리고 어떤 비용/이득의 차이가 있는가?

```swift
// 설계 A
protocol Animal { func sound() -> String }
class Dog: Animal { func sound() -> String { "woof" } }
class Cat: Animal { func sound() -> String { "meow" } }

// 설계 B
protocol Animal { func sound() -> String }
struct Dog: Animal { func sound() -> String { "woof" } }
struct Cat: Animal { func sound() -> String { "meow" } }
```

**Q3.** 프로토콜 익스텐션의 기본 구현이 *witness table에 등록되지 않는다*는 사실은 6번째 문서에서 다룰 함정의 원인이 된다. 왜 컴파일러는 기본 구현을 witness table에 넣지 않는가? 만약 넣는다면 어떤 일이 발생할까?

> 💡 **해설**
>
> **Q1.** 첫째, 자바 인터페이스는 *멤버를 가지지 못한다*(자바 8의 default 메서드 이전). 자바에서 인터페이스에 메서드 본문을 붙일 수 없으므로 "인터페이스로 코드 재사용"이라는 개념 자체가 약했고 상속이 재사용의 거의 유일한 수단이었다. Swift의 프로토콜은 익스텐션을 통해 *대량의 메서드 구현*을 인터페이스 쪽에 둘 수 있어 재사용 패턴이 근본적으로 다르다. 둘째, 자바의 인터페이스 채택자는 *원칙적으로 클래스*다(record/sealed는 예외적). Swift는 struct, enum, actor 등 모든 타입 종류가 동등하게 채택할 수 있어 값 의미론과 다형성을 결합할 수 있다. 이 두 차이 때문에 POP는 "인터페이스를 많이 쓰자"의 단순 확장이 아니라 *다형성을 표현하는 방법론 자체의 변화*다.
>
> **Q2.** B가 POP의 정신에 더 부합한다. 동물이라는 추상은 *행동(소리를 낸다)*으로 정의되고 *정체성을 공유할 필요가 없다*. `Dog`와 `Cat` 사이에 부모-자식 관계가 의미적으로 필요하지 않으며, 둘 다 값 의미론을 가질 수 있다. 비용/이득의 차이는 (1) A는 클래스이므로 ARC retain/release 트래픽이 발생, B는 스택 할당 가능 — 짧은 수명의 객체에서 큰 차이, (2) A는 인스턴스마다 vtable 포인터를 갖지만 B는 인스턴스가 깨끗한 데이터만 가짐 — 캐시 친화성 차이, (3) 그러나 A는 정체성을 표현하기 쉽다 — 같은 강아지인지 확인 가능. 그러므로 "동물이 정체성을 가져야 한다"(병원 시스템에서 같은 환자인지 확인)면 A가 적절하고, "동물의 행동 분류만 한다"(소리 시뮬레이션)면 B가 적절하다. POP는 *기본값을 B로 두고 정체성이 필요할 때만 클래스로 전환*하는 사고방식을 권장한다.
>
> **Q3.** witness table은 *프로토콜의 요구사항*에 해당하는 함수 포인터의 배열이다. 익스텐션의 기본 구현은 요구사항이 아니라 "프로토콜을 채택하면 자동으로 사용 가능한 별도 함수"이므로 요구사항 슬롯이 존재하지 않는다. 만약 컴파일러가 기본 구현도 witness table에 넣는다면 *모든* 프로토콜 익스텐션 메서드가 동적 디스패치 대상이 되어버려 (1) 어셈블리에서 항상 간접 호출 비용을 치르고 (2) 인라인 최적화가 차단되며 (3) 채택 타입이 같은 이름의 메서드를 정의해도 동적 디스패치로 잡혀 "기본 구현을 오버라이드"하는 동작이 자연스러워진다 — 이것은 클래스 상속과 사실상 같아진다. Swift 설계자는 "요구사항만 동적, 기본 구현은 정적"으로 명확히 분리했고 그 대가로 6번째 문서에서 볼 함정이 생긴 것이다. 이 함정을 피하려면 *오버라이드되어야 할 메서드는 요구사항으로 명시*하는 것이 규율이다.

---

<div align="center">

**[다음: 메서드 디스패치 4종 ➡️](./02-dispatch-types.md)**

</div>
