# 값 의미론 — 복사가 만드는 독립성과 동시성의 안전

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "값 타입은 복사된다"는 말의 정확한 의미는 무엇인가? — SIL에서 무엇이 일어나는가?
- 값 의미론(value semantics)은 왜 공유 상태 문제와 동시성 문제를 동시에 해결하는가?
- struct를 함수에 넘기면 *정말* 전체가 복사되는가? — 인라인과 in-out의 차이
- Rust의 소유권/이동 의미론과 Swift의 값 복사는 무엇이 같고 무엇이 다른가?
- 함수형 사고(불변성)와 Swift의 값 타입은 어떻게 연결되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "참조 공유"는 모든 버그의 어머니다

```swift
// 문제 상황 1: 클래스(참조 타입)가 만드는 원격 작용(spooky action at a distance)
final class Box {
    var value: Int
    init(_ v: Int) { value = v }
}

let a = Box(10)
let b = a              // 같은 인스턴스를 가리킨다 (참조 복사)
b.value = 999
print(a.value)         // 999 — a를 건드린 적 없는데 바뀐다
```

```swift
// 문제 상황 2: 다중 스레드에서의 공유 가변 상태
final class Counter {
    var n: Int = 0
}
let shared = Counter()
DispatchQueue.concurrentPerform(iterations: 1_000_000) { _ in
    shared.n += 1    // ← 데이터 레이스. 결과 비결정적
}
// 결과: 매번 다른 값. 1_000_000보다 항상 작다
```

```
참조 타입의 본질적 위험:
  공유(sharing)      : 같은 인스턴스를 가리키는 변수가 N개
  비국소성(non-locality) : "지금 내 변수만 봐서는 안전 여부를 모른다"
  동기화 비용         : 락/원자 연산이 강제됨
  추론의 폭발         : 어떤 함수가 내 객체를 바꿀 수 있는지 추적해야 함

해결책의 두 후보:
  [A] 참조는 그대로 두고 동시 접근을 막는다 → 락, 원자 변수
  [B] 애초에 공유 자체를 없앤다           → 값 의미론 (Swift, Rust 일부, Haskell)

Swift의 선택: B
  → struct, enum, tuple은 모두 값 타입
  → 표준 라이브러리의 거의 모든 컬렉션이 struct (Array, String, Dictionary, Set ...)
```

---

## 😱 잘못된 이해

### Before: "값 타입은 무조건 전체가 복사된다 → 비싸다"

```swift
// ❌ 잘못된 이해
struct Image {
    var pixels: [UInt8]  // 10MB
}
func process(_ img: Image) { /* ... */ }

var img = Image(pixels: Array(repeating: 0, count: 10_000_000))
process(img)
// "이 호출에서 10MB가 통째로 복사된다" — 라는 두려움
```

```swift
// ✅ 실제:
// pixels는 Array<UInt8>이며, Array는 COW를 적용한 값 타입이다.
// process(img) 호출 시 복사되는 것은 Array의 "헤더(버퍼 포인터 + count + capacity)"
// 즉 3워드(24바이트)만이고, 실제 10MB 버퍼는 공유된다.
// process 안에서 img.pixels를 *변경*하지 않는 한 진짜 복사는 일어나지 않는다.
//
// 즉 값 의미론은 "독립성의 *환상*을 비용 없이 제공"한다 — 다음 문서의 COW가 그 비밀.
```

### Before: "let으로 선언하면 내부 필드도 자동으로 불변"

```swift
// ❌ 잘못된 이해
struct Config {
    var url: String
    var timeout: Int
}
let c = Config(url: "x", timeout: 1)
// c.url = "y"   // 컴파일 에러 — 여기까지는 맞다

final class Logger {
    var messages: [String] = []
}
struct Container {
    let logger: Logger   // let인데 안의 messages를 바꿀 수 있다
}
let cont = Container(logger: Logger())
cont.logger.messages.append("hi")   // ✅ 됨. let의 의미가 깨진다
```

```swift
// ✅ 실제:
// let은 "이 변수에 다른 값을 대입할 수 없다"는 뜻이지
// "이 변수가 참조하는 객체의 내부 상태가 불변"이라는 뜻이 아니다.
// 참조 타입을 let으로 보관해도 안의 클래스는 자유롭게 변형 가능.
// 따라서 진짜 불변성을 원하면 전체 그래프가 값 타입이어야 한다.
```

### Before: "Swift의 값 의미론은 Rust의 이동 의미론과 같다"

```swift
// ❌ 잘못된 이해
// "Swift의 struct도 이동(move)이므로 Rust처럼 빌림 검사가 있다"

// ✅ 실제:
// Rust:  let a = vec![1,2,3]; let b = a; println!("{:?}", a);
//        → 컴파일 에러. a는 b로 *이동*했고 더는 유효하지 않다.
// Swift: var a = [1,2,3]; let b = a; print(a)
//        → "[1, 2, 3]" 출력. a는 여전히 살아있다 (복사).
// Rust   = 컴파일 타임 소유권 추적 (move-by-default, 복사는 Copy trait)
// Swift  = 런타임 복사 (copy-by-default, 단 COW로 지연)
// 둘 다 "공유 가변 상태가 없다"는 결과는 같지만 메커니즘이 정반대다.
// Swift 5.9+의 `consuming`/`borrowing` 파라미터가 일부 Rust스러운 개념을 도입했으나
// 기본 모델은 여전히 복사다.
```

---

## ✨ 올바른 이해와 패턴

### After: 값 의미론의 정의

```
값 의미론(value semantics):
  "변수 a에 값 v를 대입한 후 다른 코드가 무엇을 하든
   a를 다시 읽을 때 v와 *관찰적으로 동일*한 값이 보장된다"

  공식적으로:
    let a = v
    /* 임의의 코드 — a를 직접 대입하지 않음 */
    assert(a == v)   // 항상 성립

  반례 (참조 타입은 이게 안 됨):
    let a = SharedBox(10)
    /* 다른 코드가 a.value = 0을 했을 수도 있다 */
    a.value == 10   // 보장 못 함
```

```
값 의미론의 함의 3가지:
  [1] 독립성(independence)
      변수마다 자기 값을 갖는다 → 한쪽 변경이 다른 쪽에 영향 없음
  [2] 국소 추론(local reasoning)
      "이 함수 안의 변수가 어떻게 바뀌는지"를 보려면 이 함수만 보면 된다
  [3] 동시성 안전(thread safety)
      공유가 없으므로 데이터 레이스가 원천적으로 불가능 (struct를 두 스레드가 *같이*
      쓸 수 없음 — 각자 복사본을 갖는다)
```

### After: 함수에 넘기는 것은 "복사"가 아니라 "전달 규약"

```swift
// 인자 전달의 4가지 방식 (Swift 5.9 기준)
func passByCopy(_ x: Image) { /* x는 빌린 복사본, x를 mutating 불가 */ }
func passByInOut(_ x: inout Image) { /* x는 원본 변수의 별칭. copy-in/copy-out */ }
func passByBorrowing(_ x: borrowing Image) { /* 빌리기만 — 변경 불가. 복사도 안 일어남 */ }
func passByConsuming(_ x: consuming Image) { /* 소유권을 넘김 — 호출자는 이후 x 사용 금지 */ }
```

`func passByCopy(_ x: Image)`에서 SIL상 실제로 일어나는 일은 **호출 규약 + COW**에 따른다.
- `Image` 자체가 trivially-copyable한 작은 struct면 → 레지스터/스택에 복사
- 안에 `Array` 같은 COW 타입이 있으면 → 헤더만 복사되고 retain이 발생
- `borrowing`이면 → retain 없이 그대로 빌림

즉 "값 타입은 복사된다"는 *추상적 의미론*이고, 실제 구현은 컴파일러가 가장 싼 방법을 고른다.

### After: 값 의미론으로 사고하기

```swift
// 함수형 스타일: 입력 → 출력. 부수효과 없음
struct Cart {
    var items: [Item]
    
    func adding(_ item: Item) -> Cart {       // 새 Cart 반환
        var copy = self
        copy.items.append(item)
        return copy
    }
    
    mutating func add(_ item: Item) {         // self 변형 (mutating)
        items.append(item)
    }
}

// 두 스타일 다 가능. 핵심:
//   Cart는 값 타입이라 외부에 공유될 수 없다 (호출자에게 새 카피)
//   동시성에서: 두 스레드가 Cart 인스턴스를 *공유*하지 않으므로 락 불필요
```

---

## 🔬 내부 동작 원리 — SIL이 보는 "복사"

### 1. 단순 struct의 대입 — SIL 덤프

```swift
// demo.swift
struct Point { var x: Int; var y: Int }
func demo() {
    var a = Point(x: 1, y: 2)
    var b = a            // ← 여기서 무엇이 일어나는가?
    b.x = 99
    print(a.x)           // 1 — 독립성 확인
}
```

```bash
$ swiftc -emit-sil demo.swift | swift demangle
```

```
// demo()
sil hidden @demo : $@convention(thin) () -> () {
bb0:
  %0 = alloc_stack $Point, var, name "a"
  %1 = integer_literal $Builtin.Int64, 1
  ...
  store %point_a to %0 : $*Point          // a = Point(1, 2)
  
  %5 = alloc_stack $Point, var, name "b"
  copy_addr %0 to [init] %5 : $*Point     // ← b = a : 전체 비트 복사
  
  %7 = struct_element_addr %5 : $*Point, #Point.x
  %8 = integer_literal $Builtin.Int64, 99
  store %8 to %7 : $*Builtin.Int64        // b.x = 99 (b 메모리만 변경)
  
  // load a.x → 여전히 1
}
```

핵심 인스트럭션: **`copy_addr %src to [init] %dst`** — 메모리에서 메모리로 비트 단위 복사. `Point`는 16바이트(Int 2개)라 사실상 2 × `mov` 명령으로 풀린다.

```
메모리 다이어그램 (스택 프레임)

  높은 주소
    ┌──────────────┐  
    │   y=2        │ ← %0 (a)
    │   x=1        │
    ├──────────────┤
    │   y=2        │ ← %5 (b)  copy_addr 직후
    │   x=99       │           store 후
    └──────────────┘
  낮은 주소

  a와 b는 *물리적으로 다른 위치*에 산다.
  대입 = 비트 복사 = 독립.
```

### 2. Array를 포함한 struct — retain이 추가된다

```swift
struct Bag { var data: [Int] }
func demo2() {
    var a = Bag(data: [1, 2, 3])
    let b = a       // ← 무엇이 복사되나?
}
```

```
// demo2()
sil hidden @demo2 : $@convention(thin) () -> () {
bb0:
  %a = alloc_stack $Bag, var, name "a"
  // ... Array 초기화 ...
  %b = alloc_stack $Bag, let, name "b"
  copy_addr %a to [init] %b : $*Bag       // ← 호출 1
  // copy_addr가 풀리면 내부적으로:
  //   1) Bag의 비트를 복사한다
  //   2) Bag 내부의 Array가 갖고 있는 *버퍼 클래스 포인터*에 대해 strong_retain
  //      → 참조 카운트 1 → 2
  //   3) Array의 count, capacity는 그냥 복사
  
  destroy_addr %b : $*Bag                 // strong_release
  destroy_addr %a : $*Bag                 // strong_release → 카운트 0 → dealloc
}
```

여기서 보이는 것이 COW의 *준비 단계*다.

```
ASCII 메모리 (간단화):

  스택                          힙
  ┌────────────┐                ┌──────────────────────┐
  │  a (Bag)   │                │  ArrayBuffer         │
  │  ┌─────┐   │                │  refCount = 2  ←──┐  │
  │  │buf ─┼───┼───────────────►│  [1, 2, 3]        │  │
  │  │cnt=3│   │                │                   │  │
  │  └─────┘   │                │                   │  │
  ├────────────┤                │                   │  │
  │  b (Bag)   │                │                   │  │
  │  ┌─────┐   │                │                   │  │
  │  │buf ─┼───┼────────────────┘                   │  │
  │  │cnt=3│   │                                    │  │
  │  └─────┘   │                                    │  │
  └────────────┘                                    │  │
                                                    └──┘
  → 24바이트(Bag) 두 개가 같은 버퍼를 가리킨다.
  → 진짜 복사는 b.data를 *쓸 때* 발생 (다음 문서).
```

### 3. 인자 전달 규약 — `@guaranteed` vs `@owned`

```swift
struct Big { var arr: [Int] }
func takesOwned(_ b: Big) { /* ... */ }
func takesGuaranteed(_ b: borrowing Big) { /* ... */ }
```

SIL에서:
- `func takesOwned(_ b: Big)` → 파라미터 어트리뷰트 `@owned` — 호출자가 retain하고 넘김, 피호출자가 release 책임
- `func takesGuaranteed(_ b: borrowing Big)` → 어트리뷰트 `@guaranteed` — 호출 중에만 빌림, retain/release 없음

```
sil @takesOwned : $@convention(thin) (@owned Big) -> ()
sil @takesGuaranteed : $@convention(thin) (@guaranteed Big) -> ()
```

이것이 "값 타입을 넘기는 비용"의 실체다. 컴파일러는 가능하면 `@guaranteed`로 추론한다.

---

## 💻 실험으로 확인하기

### 실험 1: 독립성 확인

```swift
import Foundation

struct Counter {
    var n: Int
    mutating func inc() { n += 1 }
}

var a = Counter(n: 0)
var b = a            // 복사 — 독립
b.inc()
b.inc()
b.inc()
print("a.n = \(a.n)")   // 0
print("b.n = \(b.n)")   // 3
// → 값 의미론이 보장하는 독립성
```

### 실험 2: 클래스와의 대비

```swift
final class CounterClass {
    var n: Int = 0
    func inc() { n += 1 }
}

let a = CounterClass()
let b = a            // 참조 복사 — 공유
b.inc()
b.inc()
b.inc()
print("a.n = \(a.n)")   // 3 ← !
print("b.n = \(b.n)")   // 3
// → a는 손도 안 댔는데 변형됨 (원격 작용)
```

### 실험 3: 동시성에서의 차이

```swift
import Foundation

struct ValueCounter { var n: Int = 0 }
var local = ValueCounter()
// local을 두 스레드가 *공유*하려면? — Swift는 사실상 막는다 (Sendable/inout 규칙)
// 같은 변수에 동시 쓰기는 컴파일 에러 또는 런타임 exclusive access 위반

final class ClassCounter { var n: Int = 0 }
let shared = ClassCounter()
DispatchQueue.concurrentPerform(iterations: 1_000_000) { _ in
    shared.n += 1   // 데이터 레이스. 결과 비결정적
}
print(shared.n)     // 항상 1_000_000보다 작음
```

### 실험 4: 인자 전달 시 실제 복사량 측정

```swift
struct LargeStruct {
    var pixels: [UInt8]            // COW
    var meta: (Int, Int, Int, Int) // 32 bytes 인라인
}

func passLarge(_ x: LargeStruct) -> Int {
    return x.pixels.count
}

let big = LargeStruct(pixels: Array(repeating: 0, count: 100_000_000), meta: (0,0,0,0))
// passLarge(big) 호출 시:
//   meta(32바이트) + Array 헤더(24바이트) = 56바이트만 복사 (스택/레지스터)
//   100MB 버퍼는 *공유*. retain 한 번 발생.
```

---

## 📊 측정

```
값 복사 vs 참조 공유 비용 (M1 Pro, -O, 100M회)

struct Small (16 bytes, Point):
  복사            : 0.8 ns / iter   (mov 2개)
  참조 카운트 증감 : 12 ns / iter   (원자 연산)
  → 작은 값은 복사가 16배 싸다

struct WithArray (Bag, 1만 원소):
  복사 (실제 데이터 X, 헤더 + retain): 13 ns / iter
  full memcpy (만약 했다면)         : 약 11_000 ns / iter
  → COW가 1000배 비용을 절약

동시성 처리량 (1M iter, 8 스레드):
  ValueCounter (스레드별 로컬 + 마지막에 합산):  매번 8_000_000 (정확)
  ClassCounter (공유, 락 없음)               :  3M ~ 7M (비결정적, 손실)
  ClassCounter (NSLock):                     :  매번 8_000_000 (정확) 단 8배 느림

함수 인자 전달 (struct, COW 포함):
  by-copy (@owned)        : retain 1 + release 1
  by-borrowing (@guaranteed): retain 0 + release 0  → 10~30% 빠름

핵심: "값 타입은 비싸다"는 통념은 COW를 모르고 들어선 두려움.
      실제 값 타입은 작거나 COW로 보호된다.
```

---

## 🤔 트레이드오프

```
값 의미론의 장점:
  ✅ 독립성으로 인한 국소 추론
  ✅ 공유 상태가 없으므로 동시성 안전이 무료
  ✅ 함수형 스타일과 자연스러운 결합
  ✅ 캐시 친화적 메모리 레이아웃 (다음 문서 참조)

값 의미론의 한계:
  ❌ "정체성(identity)"이 필요한 도메인: 같은 View Controller, 같은 Network Session
  ❌ 매우 큰 데이터를 자주 변형하면서 외부에 노출해야 할 때
     (단, COW로 대부분 해결됨)
  ❌ 상속이 필요한 경우 (값 타입은 상속 불가, 프로토콜로 대체)
  ❌ 객체 그래프 (DOM 트리 등)에서 같은 노드를 여러 곳이 가리켜야 할 때

언제 참조 타입(class)을 골라야 하는가:
  - 정체성: ===로 비교해 "같은 객체인지" 물을 일이 있을 때
  - 공유된 변경: 한 곳의 변경을 모두가 봐야 할 때 (e.g. ViewModel)
  - 외부 리소스 핸들: 파일, 네트워크, 디바이스
  - Objective-C 상호 운용 (NSObject 계열)
  → 마지막 문서에서 의사결정 트리로 정리

언어 비교:
  Swift:    값 by default, 참조 선택 (struct vs class)
  Rust:     모두 값. 공유는 &T, 가변 공유는 Arc<Mutex<T>>
  Haskell:  모두 불변. 공유는 자동 (변할 일이 없으므로 안전)
  Kotlin:   참조 by default (data class도 참조). 값 클래스 도입 중
  Java:     참조 by default. 14+ records로 값 비슷한 의미론
  
  Swift는 "값 by default + COW로 비용 숨김"이라는 독특한 위치.
```

---

## 📌 핵심 정리

```
값 의미론 = 대입/전달 시 독립적 사본을 받은 듯한 관찰적 보장
  실제 구현은 컴파일러가 자유: 비트 복사, retain 한 번, 빌림 모두 가능
  → "독립적인 것처럼 보이게" 하는 추상화

대입의 SIL:
  copy_addr %src to [init] %dst   ← 단순 비트 복사
  + 내부 클래스 참조에는 strong_retain (COW 준비)

세 가지 무료 이득:
  [1] 국소 추론 — 한 함수만 보면 변형 추적 가능
  [2] 동시성 안전 — 공유가 없으므로 데이터 레이스 불가
  [3] 함수형 스타일 — 순수 함수처럼 다룰 수 있음

let의 정확한 의미:
  값 타입의 let → 진짜 불변 (재할당 불가 + 내부 mutating 불가)
  참조 타입의 let → 변수 재할당만 불가, 객체 상태는 변형 가능

Rust 소유권과의 차이:
  Rust: 이동 by default, 컴파일 타임 빌림 검사
  Swift: 복사 by default, COW로 비용 지연. Swift 5.9+ borrowing/consuming으로
         일부 소유권 개념 도입

다음 문서 예고:
  02 → Array/String/Dictionary가 어떻게 "복사가 비싸지 않은 척" 하는가
       — Copy-on-Write의 정확한 메커니즘
```

---

## 🤔 생각해볼 문제

**Q1.** Swift의 `Array<Int>`는 값 타입이다. 그러나 `let a = [1, 2, 3]; let b = a`에서 두 변수가 같은 힙 메모리를 가리킨다는 사실은 값 의미론을 위반하는 것 아닌가? 위반이 아니라면 어떤 논리로 정당화되는가?

**Q2.** 다음 코드의 출력을 예측하고, 그 결과가 값 의미론과 어떻게 일치하는지 설명하라.
```swift
struct Wrapper { var arr: [Int] = [] }
final class Holder { var w = Wrapper() }
let h = Holder()
var w2 = h.w
w2.arr.append(1)
print(h.w.arr.count, w2.arr.count)
```

**Q3.** "값 타입은 동시성에 안전하다"는 명제는 항상 참인가? 반례를 들거나, 명제가 성립하는 정확한 조건을 진술하라.

> 💡 **해설**
>
> **Q1.** 값 의미론은 *관찰적(observable)* 보장이다. 두 변수가 같은 힙 메모리를 가리키더라도, 한쪽에 mutating 연산이 일어나는 순간 그 변수만의 새 버퍼가 할당되어 분리된다(Copy-on-Write). 따라서 외부에서 보기에는 "각 변수가 독자적인 값을 가진다"는 환상이 *항상* 유지된다. 만약 `b`를 수정하기 전에 `a`의 내용이 바뀌는 시나리오가 단 한 번이라도 있다면 값 의미론 위반이지만, COW는 그런 가능성을 원천 차단한다. 즉 SIL/메모리 수준에서는 공유가 있지만, *언어 의미론 수준에서는 독립*이다 — 추상화의 좋은 예시.
>
> **Q2.** 출력은 `0 1`이다. `h.w`를 읽어 `w2`에 대입하는 순간 `Wrapper` 전체가 값 복사된다(내부의 `Array`는 같은 버퍼를 가리키지만 COW로 보호됨). `w2.arr.append(1)`은 `w2`의 `Array`에만 영향을 준다 — append 시점에 `isKnownUniquelyReferenced`가 false(원본 `h.w.arr`이 같은 버퍼를 가리키므로)이므로 *새 버퍼*가 할당되고 `w2`만 그 새 버퍼를 갖는다. `h.w.arr`는 여전히 빈 배열. 이 동작이 값 의미론을 *완벽히* 보존한다. 만약 `Holder`가 아닌 `struct`였다면 코드의 의미는 동일하다(`h`가 그대로 `w` 필드를 갖는 값일 뿐). 그러나 `Holder`가 참조 타입이라는 사실은 `let h`가 가리키는 인스턴스 *자체*가 공유될 수 있다는 뜻이다 — 별개 변수에서 `h2.w.arr.append(...)`를 하면 `h`도 영향받는다(같은 클래스 인스턴스).
>
> **Q3.** "값 타입은 동시성에 안전하다"는 명제는 *해당 값을 두 스레드가 공유하지 않을 때만* 참이다. 이게 디폴트지만 반례가 존재한다. (1) `inout`으로 같은 변수에 동시 접근하면 exclusive access 위반 — Swift 런타임이 trap 시킨다. (2) 값 타입 안에 클래스 참조가 들어 있으면 그 *클래스 인스턴스*는 공유되어 데이터 레이스 가능 — `struct Container { var logger: Logger }`처럼. 이래서 Swift 5.5+의 `Sendable` 프로토콜이 도입되었다. `Sendable`은 "이 타입의 인스턴스를 스레드 간에 안전하게 전달할 수 있다"는 표시이고, 컴파일러가 위 두 케이스를 잡아준다. 정확한 명제: "모든 저장 프로퍼티가 `Sendable`인 값 타입은 동시성에 안전하다 — 단, 동일 변수에 동시 mutating 접근을 하지 않는 한."

---

<div align="center">

**[다음: Copy-on-Write ➡️](./02-copy-on-write.md)**

</div>
