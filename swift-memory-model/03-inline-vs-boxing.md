# 인라인 vs 박싱 — 3워드를 넘는 순간, 값은 힙으로 쫓겨난다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `any Drawable`은 메모리에서 정확히 무엇인가? 왜 40바이트인가?
- "3워드(=24바이트) 인라인 버퍼"의 경계는 어디서 결정되는가?
- `print(MemoryLayout<any P>.size)`가 `MemoryLayout<P_conforming_struct>.size`보다 크게 나오는 이유는?
- existential과 generic(`<T: P>`)은 같은 프로토콜을 만족시키는데 메모리에서는 어떻게 다른가?
- `Optional<UInt8>`은 왜 2바이트인데 `Optional<UnsafePointer<Int>>`는 8바이트인가?

---

## 🔍 왜 이게 존재하는가

### 문제: "이 자리에 어떤 타입이 올지 컴파일 시점에 모른다"

```swift
protocol Drawable { func draw() }

struct Circle:    Drawable { var r: Double;          func draw() {} }
struct Rectangle: Drawable { var w: Double; var h: Double; func draw() {} }
struct Bitmap:    Drawable { var pixels: [UInt8];    func draw() {} }   // 큰 값

var shapes: [any Drawable] = [Circle(r: 1), Rectangle(w:2,h:3), Bitmap(pixels: [0])]
```

`[any Drawable]`이라는 배열의 한 칸은 *어떤* 타입의 값이 들어올지 컴파일 시점에 알 수 없다. 그런데 배열은 한 칸의 크기를 *상수*로 알아야 인덱싱이 가능하다. `Circle`(8바이트)와 `Bitmap`(가변)이 한 자리에 들어 앉으려면, *모든* `Drawable` 적합 타입에 대해 동일한 *고정 폭의 컨테이너*가 필요하다. 이것이 existential container의 존재 이유다.

Java가 모든 객체를 참조로 통일해 `Object`라는 *한 워드 포인터*로 표준화한 것과 같은 동기다. 하지만 Java는 *모든 것이 박싱*되어 있어 따로 결정할 일이 없다. Swift는 *값을 인라인으로 유지하고 싶다*는 욕심이 있어 — 작은 값을 박싱하지 않고 컨테이너 안에 직접 박아 넣는 길을 열어 두었다. 그 경계가 3워드(24바이트)다. 이 한 줄의 결정이 `any P` 사용 시의 모든 성능 특성을 만든다.

---

## 😱 잘못된 이해

### Before: "any Protocol은 단지 포인터다"

```swift
// ❌ 잘못된 이해
// "any Drawable은 Java의 Object처럼 한 워드 포인터다.
//  어차피 동적 디스패치니까 메모리는 안 클 것이다."

// ✅ 실제:
// any Drawable은 *5워드(40바이트)*다.
//   3워드 buffer  → 작은 값이면 여기에 인라인, 크면 힙 포인터 한 워드
//   1워드 metadata → 그 안에 들어 앉은 *구체 타입*의 정보 (Circle? Rectangle?)
//   1워드 witness  → Drawable 적합성을 만드는 메서드 테이블
print(MemoryLayout<any Drawable>.size)   // 40
print(MemoryLayout<Circle>.size)         // 8
```

### Before: "큰 struct여도 existential에 그대로 들어간다"

```swift
struct Big { var a: (Int, Int, Int, Int, Int) }   // 40바이트
// ❌ 잘못된 이해
// "Big을 any P에 담아도 inline 40바이트 그대로다"

// ✅ 실제:
// existential container의 buffer는 *3워드 = 24바이트*다.
// Big은 24바이트를 초과하므로 *힙에 박싱*된다.
// buffer는 24바이트짜리 영역인데, 큰 값이면 그 24바이트가 통째로 한 워드 포인터 +
// 패딩으로 해석되어 실제 값은 힙의 박스에 들어간다.
// → existential 한 인스턴스마다 retain/release가 또 따라붙고
//   힙 할당 한 번이 더해진다.
```

### Before: "any P와 <T: P>는 비슷한 비용이다"

```swift
func drawAny(_ d: any Drawable) { d.draw() }      // 동적 디스패치 + 박싱
func drawGen<T: Drawable>(_ d: T) { d.draw() }    // 정적 디스패치 (단형화 시)

// ❌ 잘못된 이해
// "둘 다 프로토콜 통과니까 비슷한 비용이다"

// ✅ 실제:
// drawAny  : 호출 시 existential container 구성, witness_method 분기, 큰 값이면 힙 박싱
// drawGen  : 컴파일러가 타입 T마다 *전용 함수를 생성*(specialization). draw 호출은 직접 분기.
// SIL에서 보면 전혀 다른 인스트럭션 집합이 나온다.
// (Ch4-05 some vs any, Ch5-02 단형화에서 자세히)
```

---

## ✨ 올바른 이해와 패턴

### After: existential container의 5워드 구조

```
any P  (Swift opaque existential container, 40 bytes on arm64)

  offset 0   ┌───────────────────────────────┐
             │ value buffer  word 0          │
             │ (24 bytes)    word 1          │ ← 인라인 가능 영역
             │               word 2          │
  offset 24  ├───────────────────────────────┤
             │ type metadata pointer (8B)    │ ← 구체 타입 정보
  offset 32  ├───────────────────────────────┤
             │ protocol witness table (8B)   │ ← P 적합성 만드는 메서드들
  offset 40  └───────────────────────────────┘

값의 크기 ≤ 24바이트  →  buffer에 *인라인 저장*
값의 크기 > 24바이트  →  buffer는 "힙 박스 포인터 + 여백"으로 사용,
                          진짜 값은 힙에 별도 박싱
```

### After: 인라인이 되는 경계

```swift
struct S0 { }                                         // 0 bytes  → 인라인
struct S1 { var a: Int }                              // 8 bytes  → 인라인
struct S2 { var a, b: Int }                           // 16 bytes → 인라인
struct S3 { var a, b, c: Int }                        // 24 bytes → 인라인 (경계)
struct S4 { var a, b, c, d: Int }                     // 32 bytes → 힙 박싱

protocol P {}
extension S0: P {}; extension S1: P {}; extension S2: P {}; extension S3: P {}; extension S4: P {}
```

S0~S3는 그 자리에 인라인된다. S4는 힙으로 쫓겨난다. 같은 `var x: any P` 변수 하나가 S3을 담을 때와 S4를 담을 때, 메모리에서 일어나는 일은 완전히 다르다.

```
case [var x: any P = S3(...)]                case [var x: any P = S4(...)]

  ┌───────────────────────────┐                ┌───────────────────────────┐
  │ S3.a  S3.b  S3.c          │                │ heap-box-ptr  (+ padding) │
  │ (인라인 24바이트)           │                │ (3워드 중 1워드만 의미)     │
  ├───────────────────────────┤                ├───────────────────────────┤
  │ metadata: S3.self          │                │ metadata: S4.self          │
  ├───────────────────────────┤                ├───────────────────────────┤
  │ witness : P_witness_S3     │                │ witness : P_witness_S4     │
  └───────────────────────────┘                └───────────────────────────┘
                                                          │
                                          힙 ←────────────┘
                                          ┌──────────────────────────┐
                                          │ refCount + metadata 헤더  │
                                          │ S4.a  S4.b  S4.c  S4.d    │
                                          └──────────────────────────┘
```

### After: 호출 한 줄이 다르다

```swift
let s: any P = S3(...)
let t: any P = S4(...)

// 어떤 메서드를 호출하면
s.foo()   // [인라인] buffer를 그 자리에서 펼쳐 self 포인터로 줌
t.foo()   // [박싱]  buffer의 한 워드를 읽어 힙 박스로 점프
```

이 차이가 *왜 큰 값의 existential이 비싼가*의 답이다. 메서드 디스패치는 둘 다 witness_method 한 단계 간접이지만, 박싱된 경우 *데이터 접근에도 한 단계 간접*이 추가된다.

---

## 🔬 내부 동작 원리

### 1. SIL이 보여주는 init_existential과 open_existential

```sil
// let s: any P = S3(a: 1, b: 2, c: 3)

%0 = alloc_stack $any P              // 40바이트 슬롯
%1 = init_existential_addr %0 : $*any P, $S3
// %1 : $*S3  — buffer 안의 S3 자리
store %s3 to %1 : $*S3               // 인라인 저장 (S3는 24바이트 이하)
```

```sil
// let t: any P = S4(a:1,b:2,c:3,d:4)

%0 = alloc_stack $any P
%1 = alloc_box $S4                   // 힙 박스 할당
%2 = project_box %1 : $S4
store %s4 to %2 : $*S4               // 힙 박스에 S4 저장
%3 = init_existential_addr %0 : $*any P, $S4
// %3 가 가리키는 buffer 한 워드에 %1 박스 포인터를 적재
store %1 to %3 : $*Builtin.NativeObject
```

```sil
// s.foo() 호출
%a = open_existential_addr immutable_access %0 : $*any P to $*@opened P
%b = witness_method $@opened P, #P.foo : ...
apply %b<@opened P>(%a) : ...
// witness_method = 동적 분기. 인라인이든 박싱이든 분기 자체는 동일.
```

`init_existential_addr` 한 줄이 *컨테이너 구성*을 담당한다. 그 안에서 값이 인라인이냐 박싱이냐는 *value witness table*이 결정한다 — Swift 런타임이 타입마다 "이 타입을 컨테이너에 넣는 방법"을 기록한 함수 묶음을 들고 있다.

### 2. Value Witness Table (개략)

```
struct ValueWitnessTable {
  initializeBufferWithCopy   (dest, src, type)   // 인라인 or 박싱 분기
  destroy                   (value, type)        // 값 해제(retain count 등)
  copy                      (dest, src, type)
  size                       Int
  stride                     Int
  flags                     // IsBitwiseTakable, IsInline, ...
}
```

`IsInline` 플래그가 그 타입이 컨테이너 안에 인라인으로 들어갈 수 있는지를 결정한다. 크기가 3워드 이하이고 정렬이 워드 정렬과 호환되면 인라인이고, 아니면 박싱이다.

### 3. Class를 담는 경우

`class` 인스턴스를 `any P`에 넣으면 *원래도 한 워드 포인터*이므로 buffer에 그대로 들어간다. 추가 박싱이 없다 — 이미 박싱된 데이터를 또 박싱하지는 않는다.

```sil
class C: P { func foo() {} }
let v: any P = C()

// buffer: [class C 포인터, _, _]
//   refCount는 C가 들어 앉으면서 +1 됨
// metadata: C.self
// witness : C의 P-witness
```

따라서 *모든 메서드가 class에 올라와 있는 코드*에서는 existential의 추가 박싱 비용이 0에 가깝다. struct 중심 설계에서만 buffer 경계가 본격적으로 등장한다.

### 4. Optional과 spare bit — 다른 방식의 "박싱 회피"

`Optional<T>`도 어떻게 보면 *컨테이너*다. 두 가지 케이스(`some`, `none`) 중 하나를 표현해야 한다. 단순하게 짠다면 *태그 1바이트 + payload*가 된다.

```
Optional<UInt8>
  ┌─────────────────┐
  │ tag    (1)      │  ← 0 = .some, 1 = .none
  │ payload(1)      │
  └─────────────────┘
  size = 2, stride = 2
```

하지만 `UnsafePointer<T>`처럼 *유효하지 않은 비트 패턴*이 있는 타입이면, 그 패턴 하나를 `nil`로 약속해 *추가 바이트 없이* 표현한다. 이를 *spare bit 활용*이라 한다.

```
Optional<UnsafePointer<Int>>
  ┌──────────────────┐
  │ 8 bytes          │  ← 0x0000_0000_0000_0000 이면 nil
  │                  │     그 외 패턴이면 .some(주소)
  └──────────────────┘
  size = 8, stride = 8
```

같은 정신이 enum 전체에 적용된다. enum 케이스 수가 적어 페이로드의 spare bit 안에 들어가면 *태그가 사라진다*. `Optional<Bool>`이 1바이트가 아니라 2바이트인 이유, `Optional<Optional<Int>>`이 17바이트가 되는 이유가 여기서 나온다 — 첫 번째 `Optional`이 이미 `Int`의 모든 비트 패턴을 사용하고 있어 두 번째 `Optional`은 자기 태그를 따로 들고 있어야 한다.

---

## 💻 실험으로 확인하기

### 실험 1: existential의 크기는 *프로토콜*이 정한다, *적합 타입*이 아니다

```swift
protocol P {}
struct A: P { var x: Int }              // 8
struct B: P { var x, y, z, w: Int }     // 32

print(MemoryLayout<A>.size)             // 8
print(MemoryLayout<B>.size)             // 32
print(MemoryLayout<any P>.size)         // 40 — 무엇이 들어가든 동일
```

### 실험 2: 인라인 vs 박싱의 분기점

```swift
protocol P {}
struct S24: P { var a, b, c: Int }      // 24 bytes
struct S32: P { var a, b, c, d: Int }   // 32 bytes

func boxIt(_ x: any P) -> UnsafeRawPointer {
    return withUnsafePointer(to: x) { UnsafeRawPointer($0) }
}

let i: any P = S24(a:1,b:2,c:3)
let j: any P = S32(a:1,b:2,c:3,d:4)

// i의 buffer 첫 워드를 들여다보면 S24.a (=1)
// j의 buffer 첫 워드를 들여다보면 힙 박스의 포인터 값
```

SIL로 본격 확인하려면:

```bash
swiftc -emit-sil -Onone demo.swift | swift demangle | grep -E "init_existential|alloc_box"
# S24 케이스: init_existential_addr 만, alloc_box 없음
# S32 케이스: alloc_box ... + init_existential_addr 동시 등장
```

### 실험 3: 같은 호출이 SIL에서 두 가지 모습이 된다

```swift
protocol P { func go() -> Int }
struct Small: P { var x: Int; func go() -> Int { x } }

// (A) existential
func callAny(_ p: any P) -> Int { p.go() }

// (B) generic
func callGen<T: P>(_ p: T) -> Int { p.go() }

print(callAny(Small(x: 1)))   // 1
print(callGen(Small(x: 1)))   // 1
```

```bash
swiftc -emit-sil -O demo.swift | swift demangle | grep -E "witness_method|specialized"
# callAny → witness_method
# callGen → specialized callGen<Small>, 직접 호출(call)
```

### 실험 4: Mirror로 컨테이너 들여다보기 (간접 관찰)

`Mirror`는 리플렉션이지만, 동일 변수에 다른 타입의 값을 담을 때 *구조가 같다는 사실*을 보여 준다.

```swift
protocol Speaker { func say() -> String }
struct Dog: Speaker { func say() -> String { "woof" } }
struct Cat: Speaker { func say() -> String { "meow" } }

var s: any Speaker = Dog()
print(Mirror(reflecting: s).subjectType)   // Dog
s = Cat()
print(Mirror(reflecting: s).subjectType)   // Cat — 같은 변수, 다른 metadata
```

---

## 📊 측정

```
크기 (Swift 6, arm64)

  Circle(r: Double)                              8
  Rectangle(w,h: Double)                        16
  Bitmap(pixels: [UInt8])                        8  (Array는 포인터)
  any Drawable                                  40  (3워드 + meta + witness)

호출 비용 (1억 회, -O)

  static call (specialized generic)         ~  70 ms
  witness method via any P, inline payload  ~ 110 ms
  witness method via any P, boxed payload   ~ 180 ms   (+ retain/release)
  objc_msgSend via @objc protocol          ~ 220 ms

메모리 풋프린트 (10만 개 컬렉션)

  [Circle]              (struct, 8 bytes/elem)        ~  800 KB
  [any Drawable]        (40 bytes/elem + 박싱 없는 케이스)  ~ 4.0 MB
  [any Drawable]        (큰 값 30바이트, 박싱 케이스)        ~ 4.0 MB
                                + 힙 박스 100,000개         ~ 6.4 MB  → 합 ~10 MB

해석
  - 컬렉션을 통째로 any P로 바꾸면 원소당 5배 메모리.
  - 박싱 케이스는 추가로 ARC 트래픽과 힙 단편화가 따라온다.
  - 동일 의미를 generic으로 표현하면 단형화로 zero-cost가 가능 (Ch5).
```

---

## 🤔 트레이드오프

3워드 인라인 버퍼는 *작은 값을 위한 사치*다. `Optional`이 nil 표현으로 1바이트도 아끼는 언어가 동시에 existential에는 40바이트를 쓴다. 그 결정의 동기는 명확하다 — 작은 값을 인라인으로 유지해 *대부분의 일상적 쓰임*에서 힙 할당을 피하기 위해서다. `Int`, `Bool`, 작은 enum, 작은 struct가 protocol에 적합해도 추가 박싱 없이 컨테이너 안에 그대로 들어 앉는다.

그러나 경계는 24바이트로 *고정*이다. 한 필드가 추가되어 25바이트가 되는 순간, 동일한 호출 한 줄이 *힙 할당과 ARC 한 쌍*을 추가로 짊어진다. 이 임계점은 코드를 읽는 사람에게는 보이지 않는다. SIL이나 측정 없이는 알 수 없다. 그래서 *기본은 generic*이고 *동질적 컬렉션 + 정적 디스패치*가 권장되는 것이다.

대조해 보면 Java/Kotlin은 *모든 객체가 포인터*다. 박싱 비용이 *모든 곳에 균질하게* 깔려 있고, JIT가 escape analysis로 그 일부를 걷어낸다. Rust는 *기본이 값*이고, 다형성이 필요하면 `Box<dyn Trait>`로 *명시적으로 박싱*하거나 `impl Trait`로 *정적 단형화*를 택한다. Swift는 *문법은 같아 보이지만 컨테이너는 자동 박싱 결정을 내린다*는 점에서 양쪽의 절충이다. ObjC와 비교하면, ObjC는 객체 한 워드 포인터에 *모든 다형성 정보가 런타임 메타데이터*에 살아 *무한히 동적*이다. existential은 그 정보를 *witness table*로 추출해 *컴파일 시 결정된 다형성*만 표현한다.

---

## 📌 핵심 정리

```
any P 의 5워드 구조
  buffer       3워드(24바이트) — 인라인 가능 영역
  metadata     1워드          — 구체 타입 정보
  witness      1워드          — P 적합성 메서드 테이블

인라인 경계
  값의 stride ≤ 24바이트 + 정렬 호환  →  buffer에 직접 박힘
  초과                              →  힙 박스 + buffer 한 워드에 포인터

기억할 SIL 인스트럭션
  init_existential_addr            컨테이너 구성
  open_existential_addr            안의 값에 접근
  witness_method                   프로토콜 메서드 분기
  alloc_box                        큰 값의 박싱

성능 인텔리전스
  any P, 작은 값         → buffer 인라인. witness 한 단계 간접.
  any P, 큰 값           → buffer 박싱. 데이터 접근에 또 한 단계 간접 + ARC.
  any P, class 적합 타입 → 이미 한 워드 포인터. 추가 박싱 없음.
  <T: P>                 → 단형화 가능하면 정적 디스패치, 박싱 없음.

선택 가이드
  컬렉션이 *한 종류*의 값을 담는다 → generic / 구체 타입
  컬렉션이 *여러 종류*를 담아야 한다 → any P (이때만 비용을 받아들임)
  반환 타입이 추상이지만 *한 타입으로 고정* → some P (정적)
  반환 타입이 동적으로 바뀐다 → any P

다음 문서 예고
  04 → 값 타입을 안에서 바꾸는 mutating, 그리고 inout의 copy-in/copy-out
       값 의미론을 깨지 않고 변경을 표현하는 두 메커니즘
```

---

## 🤔 생각해볼 문제

**Q1.** `var arr: [any P] = [...]`로 다양한 타입의 값을 담는 컬렉션이 있다. 이 컬렉션을 자주 순회하며 메서드를 호출하는 코드에서 성능이 문제가 되었다. 어떤 *세 가지* 접근으로 개선할 수 있고, 각 접근이 메모리·디스패치 측면에서 어떻게 다른가?

**Q2.** `protocol P {}` 자체에는 메서드가 없다. 그런데도 `MemoryLayout<any P>.size`는 40이다. *witness table*에는 무엇이 들어 있는가? 메서드가 없어도 왜 한 워드를 쓰는가?

**Q3.** Swift의 existential container는 *값을 인라인으로 유지하려는* 설계 결정의 산물이다. 같은 문제를 Rust는 `Box<dyn Trait>`로, Java는 *모든 객체를 박싱*해 해결한다. 세 언어의 선택이 *프로그래머의 실수 모드*에 어떻게 다른 결과를 가져오는가?

> 💡 **해설**
>
> **Q1.** 첫째, *동질 컬렉션으로 분리*. `[Circle]`, `[Rectangle]`처럼 타입별로 분리하면 generic 메서드를 단형화해 호출당 정적 분기로 만들 수 있고 메모리는 8~16바이트로 줄어든다. 둘째, *enum으로 닫힌 다형성*. `enum Shape { case circle(Circle); case rect(Rectangle) }`로 표현하면 컨테이너는 enum payload + tag로 표현되어 witness table이 사라지고, 호출은 switch + 정적 분기로 풀린다. 다만 *외부에서 새 케이스를 추가할 수 없다는 닫힌 세계*가 된다. 셋째, *추상의 위치를 옮긴다*. `func draw(shapes: [Shape])`가 아니라 `func drawAll<C: Collection>(_ c: C) where C.Element == any Drawable`처럼 *호출 경계 한 곳*에만 existential을 두고, 내부 핫루프는 generic으로 단형화. 세 접근 모두 *동적 디스패치의 위치를 미루거나 좁히는* 패턴이다.
>
> **Q2.** 빈 프로토콜의 witness table도 *protocol descriptor 포인터*는 들고 있다. 그 안에 *value witness table 참조*가 포함되어, 컨테이너 안에 들어 있는 값을 *어떻게 복사·해제·동등 비교할지* 런타임이 알 수 있게 한다. `any P`에 담긴 값이 class면 retain/release를, struct면 size에 따른 memcpy를, COW 타입이면 적절한 copy 호출을 각각 다른 방식으로 처리해야 하는데, 이 모든 분기를 value witness가 들고 있다. 메서드가 0개라도 *컨테이너 자체의 동작*이 적합 타입마다 달라야 하므로 witness 한 워드는 항상 필요하다. 빈 marker protocol(예: `Sendable`)을 `any` 형태로 쓰는 일이 드문 까닭이기도 하다 — 의미는 컴파일 타임 마커지만 비용은 런타임 컨테이너다.
>
> **Q3.** Java는 *비용이 균질해서 보이지 않는다*. 모든 호출에 한 단계 간접이 있고, JIT가 인라인 캐시·devirtualize·escape analysis로 일부를 걷어내지만 개발자의 코드는 거의 변하지 않는다. 실수 모드는 *모든 곳이 약간씩 느리다*는 것이고, 이는 *측정하지 않으면 알기 어렵다*. Rust는 `Box<dyn>`이 *명시적*이라 박싱이 코드 표면에 드러난다. 모르고 박싱하는 일이 거의 없는 대신, 다형성 컬렉션 코드의 *작성 비용*이 커진다(타입 명시·소유권 표시 등). Swift는 *같은 문법이 두 경계 사이에서 다르게 작동*하는 절충을 택했다. 작은 값에는 zero-cost지만, 24바이트를 넘으면 *코드 한 줄을 바꾸지 않고도 비용이 두 배가 된다*. 이 *조용한 비용 단층*이 Swift 특유의 실수 모드다. SIL을 한 번 보거나 `MemoryLayout`을 찍는 습관만이 그 단층을 드러나게 한다.

---

<div align="center">

**[⬅️ 이전: 메모리 레이아웃](./02-memory-layout.md)** | **[다음: mutating과 in-out ➡️](./04-mutating-and-inout.md)**

</div>
