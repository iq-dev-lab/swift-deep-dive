# 값 vs 참조 타입 — 같은 변수에 대입해도, 둘이 보는 풍경은 다르다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `struct`를 변수에 대입하면 정확히 무엇이 복사되는가?
- `class` 인스턴스를 함수 인자로 넘길 때 메모리에서는 무엇이 이동하는가?
- `===` (identity 연산자)가 `struct`에 쓰일 수 없는 까닭은 무엇인가?
- `let person = Person()`의 `let`은 무엇을 불변으로 만드는가?
- 같은 `Array<Int>`를 두 변수에 대입한 직후, 두 변수는 같은 메모리를 가리키는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "값을 공유한다"는 단어 한 마디가 너무 많은 것을 숨긴다

```swift
struct Point { var x: Int; var y: Int }
class  Box   { var value: Int = 0 }

var p1 = Point(x: 1, y: 2)
var p2 = p1                  // ← p2는 p1의 무엇인가?
p2.x = 100
print(p1.x, p2.x)            // 1 100

let b1 = Box(); b1.value = 1
let b2 = b1                  // ← b2는 b1의 무엇인가?
b2.value = 100
print(b1.value, b2.value)    // 100 100
```

같은 `=` 한 줄이 어떤 타입에 쓰였느냐에 따라 의미가 갈린다. `p2 = p1`은 *값을 하나 더 만든다*. `b2 = b1`은 *같은 객체를 가리키는 이름이 늘어난다*. 이 차이는 단순히 문법의 약속이 아니다. 메모리에 무엇을 어디에 배치할 것인가, 함수 호출 규약은 어떻게 쓸 것인가, 동시성에서 누가 누구를 본다고 가정할 것인가에 대한 *언어 차원의 약속*이다.

Swift는 이 두 의미론을 한 언어 안에 의도적으로 공존시켰다. C는 `struct`만 있어 참조가 필요하면 포인터를 손으로 잡았고, Java는 원시 타입을 제외한 모든 것이 참조라 *값처럼 보이게 만들기 위해* `equals`/`hashCode`/`Cloneable`을 수동으로 발라야 한다. ObjC는 `NSObject` 계열이 모두 참조 의미론이라 `NSArray`도 결국 객체 한 덩어리를 두 이름이 공유한다. Swift는 둘을 *문법으로 분리하고 코드 한 줄의 의미가 타입 정의에서 정해지도록* 만들었다.

---

## 😱 잘못된 이해

### Before: "struct는 항상 스택, class는 항상 힙"

```swift
// ❌ 잘못된 이해
// "struct니까 무조건 스택에 살고, class니까 무조건 힙에 산다"

// ✅ 실제:
// - struct가 어디에 사느냐는 "어떻게 쓰이느냐"의 결과다.
//   지역 변수면 보통 스택, 클로저에 캡처되어 escape하면 힙으로 옮겨질 수 있고,
//   class의 저장 프로퍼티로 들어가면 그 클래스가 사는 힙 안에 같이 들어간다.
// - class 인스턴스는 ARC가 관리하는 힙 박스에 살지만,
//   그 박스를 가리키는 "참조(포인터)" 자체는 보통 스택에 있다.
// → "값 의미론 vs 참조 의미론"이 본질이고, 저장 위치는 그 결과다.
```

### Before: "let은 값을 불변으로 만든다"

```swift
// ❌ 잘못된 이해
let arr = [1, 2, 3]
// arr.append(4)   // 컴파일 에러 → "let이니까 못 바꾼다"
let box = Box()
box.value = 99    // 어? let인데 바뀐다?

// ✅ 실제:
// let은 "이 이름이 가리키는 값을 다른 값으로 바꾸지 못한다"는 약속이다.
// 값 타입(Array, Point)이면 그 값 자체의 mutation을 막아 깊은 불변성이 된다.
// 참조 타입(class)이면 "참조 자체"만 바뀌지 못할 뿐,
// 가리키는 객체의 내부 상태는 그 객체의 var 프로퍼티를 따라 자유롭게 바뀐다.
// → let은 "변수의 재대입 금지"이고, 깊은 불변성은 값 의미론과의 결합으로만 성립한다.
```

### Before: "함수에 struct를 넘기면 무조건 통째로 복사된다"

```swift
struct Big { var buf: (Int,Int,Int,Int,Int,Int,Int,Int) }

func consume(_ b: Big) { _ = b.buf.0 }

// ❌ 잘못된 이해
// "Big을 함수에 넘기면 64바이트가 항상 메모리 복사된다"

// ✅ 실제:
// 컴파일러는 호출 규약 + 인라이닝 + SROA(Scalar Replacement of Aggregates)로
// 실제로는 레지스터에 흩어 넘기거나 호출자/피호출자 스택 슬롯을 공유하기도 한다.
// "값 의미론"은 의미적 보장이지, "물리적으로 매번 memcpy 한다"는 약속이 아니다.
// COW도 같은 정신의 연장이다 — 의미는 복사, 물리는 공유 → 쓰기 직전에만 실제 복사.
```

---

## ✨ 올바른 이해와 패턴

### After: 두 의미론을 한 문장으로 — "복사하면 독립되는가, 공유되는가"

```swift
struct ValuePoint { var x: Int; var y: Int }
class  RefBox     { var value: Int }

var v1 = ValuePoint(x: 1, y: 2)
var v2 = v1               // 값을 한 벌 더 만든다 (의미적 복사)
v2.x = 999
// v1.x == 1, v2.x == 999  → 독립

let r1 = RefBox(value: 1)
let r2 = r1               // 같은 객체를 가리키는 이름이 늘어난다 (참조 복사)
r2.value = 999
// r1.value == 999, r2.value == 999  → 공유
```

ASCII로 정리하면 이렇다.

```
값 타입 — "독립 사본"

  스택                       스택
  ┌──────────┐               ┌──────────┐
  │ v1: x=1  │               │ v1: x=1  │
  │     y=2  │   v2 = v1     │     y=2  │
  └──────────┘   ────────▶   ├──────────┤
                             │ v2: x=1  │
                             │     y=2  │   ← 새 슬롯, 새 값
                             └──────────┘

참조 타입 — "두 개의 이름, 하나의 객체"

  스택                       힙
  ┌──────────┐               ┌──────────────┐
  │ r1 ─────────────────────▶│ refCount=1   │
  └──────────┘               │ value = 1    │
                             └──────────────┘
       │
       │ r2 = r1
       ▼

  스택                       힙
  ┌──────────┐               ┌──────────────┐
  │ r1 ─────────────────────▶│ refCount=2   │
  │ r2 ─────────────────────▶│ value = 1    │
  └──────────┘               └──────────────┘
```

### After: 정체성(identity) — 값 타입에는 그 개념이 없다

```swift
let a = RefBox(value: 1)
let b = a
print(a === b)   // true — "같은 객체인가?"는 참조 타입에만 의미 있는 질문

let p = ValuePoint(x: 1, y: 2)
let q = p
// p === q  // 컴파일 에러: '===' is unavailable on values
print(p == q)    // true — Equatable로 "내용이 같은가"는 비교 가능
```

`Box`는 "그 박스 자체"라는 정체성을 가지며, 두 변수가 같은 박스를 가리키는지를 물을 수 있다. 반면 `ValuePoint(1,2)`라는 값은 *그저 두 정수의 짝*이다. 어디에 살든, 다른 좌표라도 동일한 두 정수의 짝이면 서로 구별할 이유가 없다. 이 차이가 `Equatable`(내용)과 `===`(identity)을 갈라놓는다.

---

## 🔬 내부 동작 원리

### 1. SIL로 보는 "값 복사"와 "참조 복사"의 차이

대입과 인자 전달이 SIL에서는 다른 인스트럭션 묶음으로 풀린다. 다음은 단순화한 SIL 스케치다.

```sil
// struct ValuePoint { var x: Int; var y: Int }
// var v2 = v1

// %0 : $*ValuePoint (스택 슬롯 v1)
%2 = alloc_stack $ValuePoint, var, name "v2"
%3 = load %0 : $*ValuePoint            // v1의 값 로드
store %3 to %2 : $*ValuePoint          // v2 슬롯에 값 저장 (= 복사)
// retain/release 없음 — 트리비얼 값 타입은 ARC와 무관
```

```sil
// class RefBox { var value: Int }
// let r2 = r1

%2 = alloc_stack $RefBox, let, name "r2"
%3 = load %0 : $*RefBox                // 참조(포인터) 로드
strong_retain %3 : $RefBox             // 카운트 +1
store %3 to %2 : $*RefBox              // r2에 "같은 포인터"를 저장

// 스코프 끝
strong_release %3 : $RefBox            // 카운트 -1
dealloc_stack %2 : $*ValuePoint
```

차이의 본질은 단어 두 개다. **값 타입의 대입은 `store`로 끝난다**. **참조 타입의 대입은 `strong_retain`이 따라붙는다**. ARC의 모든 후속 이야기는 이 한 줄에서 시작한다.

### 2. 함수 호출 규약

값 타입은 작으면 레지스터에, 크면 *값으로* 스택에 복사되어 전달된다. 참조 타입은 *포인터 한 워드*가 전달되며 호출자가 retain하고 피호출자가 release한다(또는 `@guaranteed` 규약으로 retain/release 쌍을 생략한다).

```sil
// func consume(_ p: ValuePoint) -> Int
sil @consume_value : $@convention(thin) (ValuePoint) -> Int {
bb0(%0 : $ValuePoint):                 // 값 자체를 받음
  %1 = struct_extract %0 : $ValuePoint, #ValuePoint.x
  return %1 : $Int
}

// func consume(_ b: RefBox) -> Int  (단순화)
sil @consume_ref : $@convention(thin) (@guaranteed RefBox) -> Int {
bb0(%0 : @guaranteed $RefBox):         // 포인터 한 워드, 카운트는 호출자가 보장
  %1 = ref_element_addr %0 : $RefBox, #RefBox.value
  %2 = load %1 : $*Int
  return %2 : $Int
}
```

### 3. 메모리 레이아웃 한 장면

```
스택 프레임 (caller)
┌───────────────────────────────────┐
│ v1: ValuePoint {x=1, y=2}         │  ← 값 자체가 스택에
│ r1: 0x0000600003ab1280 ──────┐    │  ← 참조는 포인터 한 워드
└──────────────────────────────│────┘
                               │
힙                              ▼
                          ┌──────────────────┐
                          │ refCount  = 1    │
                          │ metadata  = …    │  ← class는 메타데이터 헤더가 있다
                          │ value     = 1    │
                          └──────────────────┘
```

값 타입은 *그 자리에* 산다. 참조 타입은 *어딘가의 박스*에 살고, 그 박스를 가리키는 한 워드짜리 포인터가 자리를 차지한다. 이 사실이 "왜 작은 값을 class로 감싸면 보통 손해인가"의 답이기도 하다 — 박스 헤더(metadata + refCount, 보통 16바이트)와 한 번의 힙 할당, 그리고 retain/release 트래픽이 추가된다.

---

## 💻 실험으로 확인하기

### 실험 1: 대입의 결과를 직접 비교

```swift
struct Point { var x: Int; var y: Int }
class  Box   { var value: Int = 0 }

var p1 = Point(x: 1, y: 2)
var p2 = p1
p2.x = 999
print("value:", p1.x, p2.x)             // 1 999

let b1 = Box(); b1.value = 1
let b2 = b1
b2.value = 999
print("ref:  ", b1.value, b2.value)     // 999 999
print("same:", b1 === b2)                // true
```

### 실험 2: 함수 인자에서의 의미

```swift
func mutateValue(_ p: Point) {
    var local = p          // 인자도 let이라 var local로 별도 사본
    local.x = -1
    print("inside value:", local.x)
}

func mutateRef(_ b: Box) {
    b.value = -1           // 같은 객체를 변경
}

var p = Point(x: 10, y: 20)
mutateValue(p)
print("after value:", p.x)                // 10 — 영향 없음

let box = Box(); box.value = 10
mutateRef(box)
print("after ref:", box.value)             // -1 — 영향 있음
```

### 실험 3: SIL로 직접 보기

```bash
# 위 코드를 demo.swift 로 저장
swiftc -emit-sil -Onone demo.swift | swift demangle | less

# 확인 포인트
#   ValuePoint 대입 부근       : load / store, retain/release 없음
#   RefBox 대입 부근           : strong_retain, strong_release 쌍
#   mutateRef 호출 부근        : @guaranteed 호출 규약이 보임
```

### 실험 4: 정체성과 동등성의 분리

```swift
struct Coord: Equatable { var x: Int; var y: Int }

let c1 = Coord(x: 1, y: 1)
let c2 = Coord(x: 1, y: 1)
print(c1 == c2)         // true — "같은 값"
// print(c1 === c2)     // compile error — 정체성 개념이 없음

class Tag {}
let t1 = Tag(), t2 = Tag()
print(t1 === t2)        // false — "다른 박스"
let t3 = t1
print(t1 === t3)        // true  — "같은 박스"
```

---

## 📊 측정

```
MemoryLayout (Swift 6.x, arm64 macOS) — 값/참조의 *지역 변수 비용*

  struct Point { var x: Int; var y: Int }
    MemoryLayout<Point>.size       == 16
    MemoryLayout<Point>.stride     == 16
    MemoryLayout<Point>.alignment  == 8
    → 변수 자체가 16바이트. 힙 할당 없음.

  class Box { var value: Int }
    MemoryLayout<Box>.size         == 8
    MemoryLayout<Box>.stride       == 8
    MemoryLayout<Box>.alignment    == 8
    → "참조 한 워드"의 크기. 실제 객체(헤더 16 + value 8 = 24바이트)는 힙에 별도.

대입 1억 회 마이크로벤치 (Swift 6, -O, M1 Pro):

  var b = a   where a: struct Point        ~  90 ms     (값 복사, ARC 0)
  let b = a   where a: class Box           ~ 160 ms     (포인터 + retain/release)
  let b = a   where a: class Box  (-O 인라인 + ARC 제거 후)
                                            ~  95 ms     (컴파일러가 쌍을 제거)

해석:
  - struct 대입은 거의 메모리 이동 비용만 든다.
  - class 대입은 retain/release 한 쌍의 원자적 카운트 조작이 따라붙는다.
  - 최적화가 충분히 강하면 ARC 트래픽이 제거되어 두 비용이 가까워진다.
```

---

## 🤔 트레이드오프

값 의미론의 강점은 *공유 상태가 없다는 것*이다. 한 변수의 값이 바뀌어도 다른 변수가 보는 풍경이 변하지 않는다. 이 보장은 동시성에서 특히 빛난다. 다른 스레드와 공유되지 않는다는 사실 하나만으로 락이 필요 없어지고, `Sendable` 적합성이 자연스럽게 따라온다. 단점은 명백하다 — 큰 값을 자주 복사하면 비용이 든다. Swift는 이 문제를 **COW(Copy-on-Write)**로 풀어, *의미는 값이지만 물리는 공유*인 길을 열어 두었다.

참조 의미론의 강점은 *정체성을 공유한다는 것*이다. UI의 한 노드, 캐시의 한 슬롯, 파일 핸들처럼 "그 자체로 단 하나"인 대상을 표현할 때 자연스럽다. 또 한 객체를 여러 곳에서 가리키게 만들기 쉽다. 단점은 공유 상태가 만드는 인지적·동시성적 부담이다 — 한쪽이 값을 바꾸면 다른 모든 참조자에게 영향이 가고, 누가 마지막에 release를 부르느냐를 ARC에 맡겨야 하며, 순환 참조의 가능성도 함께 들어온다.

Rust와 비교하면 또렷해진다. Rust의 기본은 *값을 옮긴다(move)* 이고, 공유는 `&`/`&mut`로 빌린다. Swift는 그 결정을 *타입 단위*로 미리 내려 두었다 — `struct`/`enum`이면 값, `class`면 참조다. Java는 모두 참조라 값처럼 쓰려면 손으로 만들어야 하고, ObjC는 모든 객체가 참조에 ARC 카운트를 단다. Swift의 선택은 *둘 다 일급으로 두되, 한 줄의 의미는 타입이 결정한다*는 절충이다.

---

## 📌 핵심 정리

```
값 타입(struct, enum)
  대입·인자 전달 = 의미적으로 복사
  변수 자체가 그 값. 정체성 개념 없음 (=== 불가)
  let이면 깊은 불변

참조 타입(class)
  대입·인자 전달 = 포인터 복사 + ARC retain
  값은 힙의 박스에 있고 변수는 그 박스의 이름
  let은 "이름을 다른 박스로 바꾸지 못한다"는 약속일 뿐
  같은 박스의 var 프로퍼티는 자유롭게 변경됨

대입 시 SIL의 한 줄 차이
  값:  load → store
  참조: load → strong_retain → store

선택 기준
  "정체성이 의미를 갖는가?"  → class
  "이 값을 다른 곳에 공유해도 같은 모습으로 보여야 하는가?" → class
  그 외 (수치, 좌표, 작은 데이터 묶음, 함수형 변환의 결과) → struct/enum

다음 문서 예고
  02 → MemoryLayout으로 크기·정렬·stride 측정
       struct가 스택에 사는 조건과 힙으로 옮겨가는 시나리오
```

---

## 🤔 생각해볼 문제

**Q1.** `let arr = [1, 2, 3]`는 깊은 불변을 보장한다. 같은 의미의 보장을 `let box = Box()`로 얻으려면 무엇이 추가로 필요한가? 왜 Swift의 `let`만으로는 부족한가?

**Q2.** `Array<Int>`는 분명히 값 타입이고, `var b = a`는 의미적으로 복사다. 그런데 `MemoryLayout<[Int]>.size`는 배열 길이와 무관하게 8바이트로 측정된다. 이 두 사실을 어떻게 화해시킬 수 있는가?

**Q3.** 어떤 데이터를 `struct`로 정의해 두었더니, 항상 `inout`으로 함수에 넘기게 되었고 모듈 곳곳에서 같은 인스턴스를 공유한다는 가정이 점점 코드에 스며들었다. 이 신호는 무엇을 말해주는가? 어떤 결정을 다시 검토해야 하는가?

> 💡 **해설**
>
> **Q1.** `let box = Box()`는 `box`라는 이름이 다른 박스를 가리키도록 재대입되는 것만 막는다. 박스 내부의 `var value`는 여전히 가변이다. 깊은 불변을 얻으려면 `Box`의 모든 저장 프로퍼티를 `let`으로 선언해 객체 자체가 불변이도록 만들어야 한다. 더 깊게 보면, `class`는 정체성을 갖는 *공유 가능한* 상태를 표현하기 위한 도구다. 진짜 불변이 필요하다면 그 데이터는 값 타입의 후보일 가능성이 크다 — `struct`로 정의하면 `let` 한 번으로 깊은 불변이 따라온다. 자바의 `final` 필드를 사방에 박는 패턴이 Swift에서는 보통 `struct`로 환원된다.
>
> **Q2.** `Array`는 *값 타입이지만 내부에 클래스 참조 한 워드*(버퍼 참조)를 가진다. `MemoryLayout<[Int]>.size == 8`은 그 *버퍼 참조*의 크기다. 진짜 원소들은 힙의 버퍼에 있고, 두 변수에 같은 배열을 대입하면 이 참조가 retain되어 공유된다(여기까진 class와 같다). 차이는 *쓰기 직전*에 발생한다. `isKnownUniquelyReferenced`로 버퍼가 자신 혼자만 가리키는지를 검사해, 공유 중이면 그 시점에 새 버퍼를 복사해 들어 그쪽에만 쓴다. 의미는 값(복사), 물리는 지연된 공유(COW). 이 메커니즘은 Chapter 3 전체의 주제다.
>
> **Q3.** 그 데이터에 *정체성이 생기고 있다는* 신호다. 값으로 두기 위해 `inout`을 늘리는 순간 의미적으로는 "공유되는 가변 상태"를 다루는 것이지만, 구현은 값 의미론으로 위장되어 있다. 컴파일러가 강제하는 exclusive access 규칙과도 자주 충돌하게 된다. 두 가지 검토가 필요하다 — 첫째, 그 데이터가 정말 *공유되어야 하는가*? 그 한 인스턴스에 모두가 의존하는 이유가 명확하다면 `class`가 더 정직한 표현이고, 동시성까지 고려한다면 `actor`가 적절하다. 둘째, "정말 부분 갱신이 필요한가, 아니면 *변환된 새 값*으로 대체해도 되는가?" 후자라면 `struct`를 유지하고 `var x = transform(x)` 패턴으로 바꿔, 의미와 구현을 일치시킬 수 있다.

---

<div align="center">

**[다음: 메모리 레이아웃 ➡️](./02-memory-layout.md)**

</div>
