# 제네릭 vs Existential — 정적 특수화와 동적 박싱, 어떻게 고를 것인가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<T: P>`와 `any P`는 같은 제약을 표현하는데 왜 성능이 다른가?
- `[any Drawable]`과 `[T] where T: Drawable`은 무엇이 어떻게 다른가?
- 반환 타입에 `some P`와 `any P`를 둘 때 호출자가 보는 차이는?
- 이질적 컬렉션이 필요하면 existential을 피할 수 없는 이유는?
- "기본적으로 제네릭, 필요할 때만 existential"이라는 권장의 근거는?

---

## 🔍 왜 이게 존재하는가

### 문제: "프로토콜을 따르는 어떤 타입"을 표현하는 두 길

```swift
protocol Drawable {
    func draw()
}

// 길 A: 제네릭 (정적, 단형화)
func renderAll<T: Drawable>(_ items: [T]) {
    for item in items { item.draw() }
}

// 길 B: Existential (동적, 박싱)
func renderAll(_ items: [any Drawable]) {
    for item in items { item.draw() }
}
```

```
표면적으로는 같아 보이지만:

길 A — 제네릭
  - 호출자는 호출 시점에 T를 알아야 함 (모든 원소가 같은 콘크리트 타입)
  - 특수화 가능 → 박싱 없음, 직접 호출
  - 단점: 이질적 컬렉션 불가 — [Circle, Square]를 한 배열에 못 담음

길 B — Existential
  - 원소들이 서로 다른 타입이어도 됨 ([Circle(), Square(), Triangle()])
  - 각 원소가 existential container로 박싱됨
  - witness_method 동적 분기

선택은 "이질적이어야 하는가" 가 결정한다.
이질적이 필요 없으면 제네릭이 거의 항상 이긴다.
```

---

## 😱 잘못된 이해

### Before: `any P`와 `<T: P>`는 동일하다

```swift
// ❌ 잘못된 이해
// "두 표현은 같은 제약을 의미하므로 컴파일 결과도 비슷할 것이다"

// ✅ 실제:
// 두 표현의 SIL/어셈블리는 매우 다르다:
//   <T: P> → 특수화 후 정적 디스패치 (직접 호출 또는 인라인)
//   any P  → existential container 박싱 + witness_method 간접 호출
// 호출 비용 차이는 수 ns ~ 수십 ns, 핫 패스에서는 누적되어 큰 차이.
```

### Before: existential은 항상 힙 박싱이다

```swift
// ❌ 잘못된 이해
// "any Protocol에 값을 넣으면 무조건 힙에 할당된다"

// ✅ 실제:
// existential container는 "3워드 인라인 버퍼"를 가진다 (보통 24바이트).
// 값 타입이 이 버퍼에 들어가는 크기/정렬이면 인라인 저장 — 힙 박싱 없음.
// 크기를 초과하면 힙에 할당하고 버퍼에는 포인터를 저장.
// Int, Bool 같은 작은 값은 인라인.
// 큰 struct, String, Array 같은 것은 힙 박싱.
```

### Before: `[any P]`를 쓰면 다형성을 얻는다

```swift
// ❌ 잘못된 이해
// "이질적 배열을 위해서는 [any P]를 써야 한다 — 제네릭으로는 불가능"

// ✅ 실제:
// 맞는 말이지만 다른 길도 있다:
//   1. enum + 연관 값 — 가능한 타입이 유한할 때 더 빠름
//      enum Shape { case circle(Circle); case square(Square) }
//   2. 박싱된 wrapper 타입 — 명시적으로 박싱하고 옵셔너ل의 cost 통제
//   3. AnyDrawable 같은 type-erased wrapper
// existential은 "모든 타입을 미리 모르는 경우" 최후의 수단.
```

---

## ✨ 올바른 이해와 패턴

### After: 두 표현의 정확한 차이

```
<T: P>
  → 한 호출 = 한 콘크리트 타입
  → 컴파일러는 T를 알 수 있다면 특수화
  → 인자/반환을 원래 타입으로 직접 전달
  → witness_method는 비특수화 폴백에서만

any P  (Swift 5.6+, "P"보다 명시적)
  → 한 변수 = 임의의 콘크리트 타입 (런타임에 결정 가능)
  → 항상 existential container로 박싱 (인라인 또는 힙)
  → 모든 메서드 호출이 witness_method
  → 같은 변수에 다른 타입의 인스턴스를 재할당 가능

some P  (Swift 5.1+, 불투명 반환 타입)
  → 한 함수의 반환 = 하나의 콘크리트 타입 (호출자는 모름)
  → 호출자 측에서 정적 디스패치 가능
  → 같은 호출 지점은 항상 같은 콘크리트 타입을 반환
```

### After: 컬렉션에서의 선택

```swift
// 시나리오 1: 같은 타입 원소 — 제네릭
func area<S: Shape>(_ shapes: [S]) -> Double {
    shapes.reduce(0) { $0 + $1.area() }
}
// → [Circle] 또는 [Square]만 가능, 섞은 배열 불가
// → 특수화되면 reduce 안의 area() 호출이 직접 분기 또는 인라인

// 시나리오 2: 이질적 원소 — existential
func totalArea(_ shapes: [any Shape]) -> Double {
    shapes.reduce(0) { $0 + $1.area() }
}
// → [Circle(), Square(), Triangle()] 가능
// → 각 원소가 existential container, area()는 witness_method

// 시나리오 3: 알려진 유한 타입 — enum
enum Shape {
    case circle(Circle); case square(Square); case triangle(Triangle)
    var area: Double {
        switch self {
        case .circle(let c): return c.area()
        case .square(let s): return s.area()
        case .triangle(let t): return t.area()
        }
    }
}
// → 새 도형 추가 시 enum 수정 필요 (확장성 ↓)
// → 그러나 박싱 없음, 정적 분기, 최고 성능
```

### After: 반환 타입에서의 선택

```swift
// some P: 호출자는 콘크리트 타입을 모르지만 정적이다
func makeShape() -> some Shape {
    return Circle(radius: 1)
}
let s = makeShape()  // s의 타입은 컴파일러만 안다, 그러나 정적
// 호출 시 s.area()는 직접 호출 가능 (witness_method 아님)
// 단점: 함수 안에서 조건에 따라 다른 타입을 반환 불가
//   if cond { return Circle(...) } else { return Square(...) }  // 컴파일 에러!

// any P: 런타임에 결정되는 콘크리트 타입
func makeShape(_ kind: String) -> any Shape {
    if kind == "circle" { return Circle(radius: 1) }
    else                { return Square(side: 1) }
}
let s = makeShape("circle")  // s는 existential container
// s.area()는 witness_method 동적 호출
```

### After: 메모리 레이아웃 비교

```
struct Big { var data: (Int, Int, Int, Int, Int) }  // 40 바이트
let big: Big = ...

// 1. T 제네릭 인자로:
func generic<T>(_ x: T) -> Void { ... }
generic(big)
  → x는 Big의 메모리 그대로 인자에 들어감 (특수화 시) 또는
    포인터로 (비특수화 시)
  → 박싱 0

// 2. any P 변수로:
let any: any Shape = big
  → existential container (보통 24 바이트):
    [ buffer (24 바이트, big이 안 들어감) | metadata 포인터 | witness table 포인터 ]
  → big은 힙에 할당, buffer에는 포인터만
  → 힙 할당 비용 + 간접 분기

// 3. some P 반환으로:
func make() -> some Shape { big }
let s = make()
  → s의 타입은 Big으로 굳음
  → 인라인, 박싱 0
```

---

## 🔬 내부 동작 원리 — SIL/어셈블리 비교

### 1. 제네릭 vs Existential 호출의 SIL

```swift
protocol P { func foo() }
struct S: P { func foo() { print("S") } }

// 제네릭
func generic<T: P>(_ x: T) { x.foo() }

// Existential
func existential(_ x: any P) { x.foo() }

let s = S()
generic(s)
existential(s)
```

```
// 제네릭의 SIL (특수화됨, -O)
sil shared [noinline] @generic_S_specialized : $(S) -> () {
bb0(%0 : $S):
  %1 = function_ref @S_foo : $(S) -> ()
  apply %1(%0) : $(S) -> ()
  return
}
// → S.foo() 직접 호출, 인자 값 전달

// Existential의 SIL
sil @existential : $(@in_guaranteed any P) -> () {
bb0(%0 : $*any P):
  %1 = open_existential_addr immutable_access %0 : $*any P to $*@opened("X") P
  %2 = witness_method $@opened("X") P, #P.foo : $@convention(witness_method: P)
       <Self where Self : P> (@in_guaranteed Self) -> ()
  %3 = apply %2<@opened("X") P>(%1) : ...
  return
}
// → open_existential로 박스 열고
// → witness_method로 동적 분기
// → 인자는 포인터로 (Self 크기 모름)
```

### 2. 호출자 측의 변환

```
// 제네릭 호출 (특수화됨)
let s = S()
generic(s)
  → SIL: apply %generic_S_specialized(%s)
  → 어셈블리: 1 call + 인자 1개

// Existential 호출
let any_s: any P = s
existential(any_s)
  → SIL:
    %box = alloc_stack $any P
    %addr = init_existential_addr %box : $*any P, $S
    store %s to %addr : $*S
    apply %existential(%box) : ...
    deinit_existential_addr %box
    dealloc_stack %box
  → 어셈블리: 박스 할당 + 메타데이터 로드 + witness table 로드 + 간접 call
```

### 3. Existential Container의 정확한 레이아웃

```
inline 표현 (값이 3워드 이내):
  +---+---+---+----------+----------+
  | val(0~2워드)        | metadata | witness  |
  +---+---+---+----------+----------+

heap-allocated 표현 (값이 3워드 초과):
  +---+---+---+----------+----------+
  | ptr | unused | unused | metadata | witness  |
  +-----+--------+--------+----------+----------+
     |
     ↓ 힙 할당된 box
     +-------------+
     | refcount    |
     | type info   |
     | value bytes |
     +-------------+

워드 = 8 바이트 (64비트)
구조 자체는 5 워드 (40 바이트) 또는 시스템마다 조금 다름
```

### 4. 컬렉션의 차이

```swift
// [T] where T: P
let xs: [S] = [S(), S(), S()]
// 메모리: [refcount | count | capacity | S(...) | S(...) | S(...)]
// 원소들이 연속된 메모리에 인라인 → 캐시 친화적

// [any P]
let ys: [any P] = [S(), S(), S()]
// 메모리: [refcount | count | capacity |
//          existential1 (5W) | existential2 (5W) | existential3 (5W)]
// 각 원소가 5워드 existential container
// 큰 타입이면 추가로 힙 박스 따라가야 함 (pointer chasing)
// → 캐시 미스 증가
```

---

## 💻 실험으로 확인하기

### 실험 1: 두 함수의 어셈블리 비교

```bash
cat > demo.swift << 'EOF'
public protocol P { func foo() }
public struct S: P { public func foo() {} }

public func generic<T: P>(_ x: T) { x.foo() }
public func existential(_ x: any P) { x.foo() }

public let s = S()
public func callGeneric() { generic(s) }
public func callExistential() { existential(s) }
EOF

# 제네릭 호출의 어셈블리
swiftc -emit-assembly -O demo.swift | sed -n '/callGeneric/,/ret/p'
# → 거의 빈 함수 (foo가 빈 함수이고 인라인됨)

# Existential 호출의 어셈블리
swiftc -emit-assembly -O demo.swift | sed -n '/callExistential/,/ret/p'
# → init_existential 호출, witness table 로드, callq로 간접 분기
```

### 실험 2: 컬렉션 처리 벤치마크

```swift
import Foundation

protocol Shape { func area() -> Double }
struct Circle: Shape { let r: Double; func area() -> Double { 3.14*r*r } }

let n = 1_000_000

// 제네릭 컬렉션
let circles: [Circle] = (0..<n).map { Circle(r: Double($0)) }
var t1 = Date()
let s1 = circles.reduce(0.0) { $0 + $1.area() }
print("generic:     \(Date().timeIntervalSince(t1))")  // 예: 0.005s

// Existential 컬렉션
let anyShapes: [any Shape] = circles.map { $0 as any Shape }
t1 = Date()
let s2 = anyShapes.reduce(0.0) { $0 + $1.area() }
print("existential: \(Date().timeIntervalSince(t1))")  // 예: 0.040s (~8배 느림)
```

### 실험 3: existential container 크기 측정

```swift
print(MemoryLayout<any Shape>.size)        // 40 (8 워드 * 5)
print(MemoryLayout<Circle>.size)           // 8 (Double 한 개)
print(MemoryLayout<[any Shape]>.size)      // 8 (Array는 1 워드 포인터)
print(MemoryLayout<[Circle]>.size)         // 8

// 배열 원소 자체의 크기는 stride로
print(MemoryLayout<any Shape>.stride)      // 40 — 원소 1개당 40바이트 사용
print(MemoryLayout<Circle>.stride)         // 8  — 원소 1개당 8바이트
// → 1백만 원소 배열의 메모리: existential 40MB vs 콘크리트 8MB
```

---

## 📊 측정

```
실험: 1백만 원소 reduce(area)

[some Shape (콘크리트 [Circle])]
  실행 시간      : ~  5 ms
  메모리         : 8 MB
  area() 호출    : 직접 분기 (또는 인라인)

[any Shape ([any Shape])]
  실행 시간      : ~ 40 ms  (8배 느림)
  메모리         : 40 MB
  area() 호출    : witness_method 간접 분기

[enum Shape (.circle(Circle))]
  실행 시간      : ~ 7 ms
  메모리         : ~ 16 MB (tag + payload, 정렬에 따라)
  area() 호출    : switch 정적 분기

핵심 비교:
  generic vs any: 호출 비용 5~10배, 메모리 4~5배
  generic vs enum: 호출 비용 비슷, 메모리는 enum이 약간 더
  enum vs any: enum이 더 빠르고 가볍지만 확장성은 any가 우세
```

---

## 🤔 트레이드오프

```
제네릭 (<T: P>) 선택:
  ✅ 추상화 비용 0 (특수화)
  ✅ 메모리 인라인
  ✅ 캐시 친화적
  ❌ 한 변수/컬렉션 = 한 콘크리트 타입
  ❌ 모듈 경계에서 특수화 보장 필요 (@inlinable 등)

Existential (any P) 선택:
  ✅ 이질적 컬렉션 가능
  ✅ 런타임 타입 결정 가능
  ✅ 함수 시그니처 단순 (제네릭 파라미터 없음)
  ❌ 호출당 witness_method 비용
  ❌ 큰 값은 힙 박싱
  ❌ Self/associated type 제약 있는 프로토콜은 사용 불가 (Swift 5.6 이전; 04 문서)

Opaque (some P) 선택:
  ✅ 호출자 측에 콘크리트 타입을 숨김 (API 안정성)
  ✅ 정적 디스패치 유지
  ❌ 한 함수가 한 콘크리트 타입만 반환 가능
  ❌ 호출자가 같은 타입의 인스턴스를 받음을 알 방법 (값 비교 등에 제약)

선택 가이드 (Apple의 "Embrace Swift Generics" WWDC22 권장):
  1. 정적 다형성이 가능하면 제네릭 (또는 some)
  2. "정말로" 이질적 컬렉션이 필요하면 any
  3. 가능한 타입이 유한하면 enum
  4. 라이브러리 ABI 안정성이 중요하면 some 반환
  
"any는 명시적 의도 표현용" — 박싱 비용을 코드에 보이게 함
```

---

## 📌 핵심 정리

```
정적 (<T: P>, some P) vs 동적 (any P)
  정적 — 콘크리트 타입이 컴파일 시 결정, 특수화 가능, 박싱 없음
  동적 — 런타임에 결정 가능, existential container 박싱, witness 호출

핵심 메모리 차이
  콘크리트 / 제네릭: 원래 타입의 stride 만큼
  Existential:      5워드 컨테이너 + (큰 타입은) 힙 박스

호출 비용 차이 (대략)
  특수화된 제네릭:   1 직접 호출
  비특수화 제네릭:   1 witness_method (간접)
  Existential:      open + witness_method (간접 + 박스 접근)

컬렉션 선택
  같은 타입 → [T] 제네릭
  유한한 타입 → enum
  이질적 + 미리 모름 → [any P]

반환 타입 선택
  콘크리트 숨김, 한 타입 → some P
  여러 타입 분기 → any P
  콘크리트 노출 가능 → 그냥 그 타입

WWDC22 권장 — "기본은 제네릭, any는 명시적 의도"
  any는 박싱 비용을 코드에 보이게 한다 (명시성)

다음 문서 예고
  04 → 왜 Swift 5.6 이전엔 PAT(associated type)을 가진 프로토콜이 existential로 못 쓰였는가
       "Self or associated type" 문제와 5.7의 some/any 개선
```

---

## 🤔 생각해볼 문제

**Q1.** `[any Shape]`가 `[Shape]` 처럼 자연스럽게 작성되지 않고 `any` 키워드가 강제된 이유는 무엇인가? Swift는 무엇을 시그널로 만들고 싶었는가?

**Q2.** `func make() -> any Shape`와 `func make() -> some Shape`는 같은 함수 시그니처로 보이지만 호출자가 받는 정보는 다르다. 정확한 차이는?

**Q3.** 다음 두 코드 중 어느 쪽이 더 빠를지 예측하고, 그 이유를 메모리 레이아웃 관점에서 설명하라.
```swift
// A
var sum = 0.0
for s in shapesAsAny { sum += s.area() }
// B
var sum = 0.0
for s in shapesAsEnum { sum += s.area }
```

> 💡 **해설**
>
> **Q1.** Swift 초기에는 프로토콜 이름 그대로(`Shape`) existential을 표현했고, `[Shape]`라 쓰면 자동으로 existential 배열이 되었다. 그러나 이게 두 가지 문제를 일으켰다. (1) 사용자가 "Shape를 따르는 임의의 타입" 박싱 비용을 모르고 사용 — 핫 패스에서 갑작스러운 성능 저하. (2) `Shape`가 메타타입(`Shape.self`)인지, 콘크리트 타입인지, existential인지 헷갈림. Swift 5.6의 SE-0335는 existential에 `any` 키워드를 도입해 이 셋을 분리했다. 이제 `[any Shape]`라 써야 existential 배열이고, 사용자는 "여기서 박싱이 일어난다"는 신호를 코드에서 본다. 같은 시기 `some`(불투명) 도입과 짝을 이뤄, 사용자는 `any`(동적, 박싱)와 `some`(정적, 인라인)을 명시적으로 선택하게 됐다. 즉 Swift는 "추상화 비용을 보이게 한다"는 철학을 언어 문법에 반영했다.
>
> **Q2.** `any Shape`를 반환하면 호출자가 받는 값은 existential container다. 호출자는 그 안의 콘크리트 타입을 정적으로 모른다(런타임 검사로만 알 수 있음). 같은 함수의 두 호출이 다른 콘크리트 타입을 반환할 수 있다. 메서드 호출은 witness_method로 디스패치된다. `some Shape`를 반환하면 호출자가 받는 값은 콘크리트 타입이다. 호출자는 그 타입이 무엇인지 정적으로 안다(이름은 모르지만 "Shape를 따르는 어떤 정해진 타입"). 같은 함수의 모든 호출은 같은 콘크리트 타입을 반환한다. 메서드 호출은 정적 디스패치(특수화/인라인 가능). 그래서 `some`은 "함수가 반환하는 콘크리트 타입을 숨기지만 일관성을 약속" 하는 도구이고, `any`는 "런타임에 다른 타입을 줄 수 있는 박싱된 값"이다. SwiftUI의 `var body: some View`가 전형적 예 — view의 정확한 타입을 숨기되 정적 디스패치로 성능 유지.
>
> **Q3.** B(enum)가 거의 항상 더 빠르다. (1) 메모리 레이아웃: `[any Shape]`의 각 원소는 5워드 existential container이고, 원소가 3워드를 초과하면 힙 박스로 가서 pointer chasing이 발생한다 — for 루프에서 메모리 접근이 캐시 적중률을 떨어뜨린다. `enum Shape`는 tag + payload를 인라인으로 가지며 (가장 큰 케이스 크기 + 1바이트 tag, 정렬에 따라 패딩) 원소들이 연속 메모리에 들어가 캐시 친화적이다. (2) 디스패치: `any`의 `area()`는 매 원소마다 metadata와 witness table을 로드한 뒤 간접 분기한다(분기 예측 실패율 ↑). `enum`의 `area`는 switch가 jump table 또는 cmp 시퀀스로 컴파일되어 정적 분기다 — 본문이 작으면 컴파일러가 인라인까지 한다. (3) 박싱: `any`는 작은 값(Double 하나만 들어간 Circle)도 5워드 슬롯을 쓰지만, enum은 가장 큰 케이스를 기준으로 한 번만 패딩. 측정상 약 5~10배 차이가 흔하다. 대신 enum은 새 케이스 추가가 모든 사용처 변경을 요구해 확장성이 떨어진다 — 가능 타입이 안정적이고 핫 패스라면 enum, 확장 가능해야 하면 any를 선택한다.

---

<div align="center">

**[⬅️ 이전: 단형화(Specialization)](./02-monomorphization.md)** | **[다음: associatedtype ➡️](./04-associatedtype.md)**

</div>
