# 메모리 레이아웃 — size·stride·alignment, 그리고 스택에 살 자격

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `MemoryLayout<T>.size`와 `.stride`는 왜 다른 숫자인가? `Array<T>`가 `stride`를 쓰는 이유는?
- `struct { var a: Int8; var b: Int }`의 크기가 9가 아니라 16인 이유는?
- "struct는 스택에 산다"는 명제는 어떤 조건에서 성립하고, 어떤 조건에서 깨지는가?
- 클로저에 캡처된 지역 변수는 어디로 가는가?
- 메타타입(`Box.self`)과 인스턴스(`Box()`)는 메모리에서 무엇이 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "이 타입은 얼마만큼 차지하는가"라는 질문이 한 답으로 안 끝난다

```swift
struct Tiny { var a: Int8; var b: Int }
print(MemoryLayout<Tiny>.size)        // 9?  아니다
print(MemoryLayout<Tiny>.stride)      // 16?  맞다
print(MemoryLayout<Tiny>.alignment)   // 8
```

`a`는 1바이트, `b`는 8바이트. 둘을 합치면 9다. 그런데 측정값은 16이다. 차이는 정렬(alignment)에서 온다. CPU는 자연 정렬된 주소에서만 효율적으로 읽는다 — 8바이트 `Int`는 8의 배수 주소에서 읽혀야 한 사이클로 처리된다. 그래서 `a` 뒤에 7바이트의 패딩이 들어가 `b`를 8의 배수에 맞추고, 다음 `Tiny`가 또 8의 배수에서 시작하도록 *끝에도* 패딩이 붙어 16바이트가 된다.

이 한 묶음을 이해하지 못하면 다음 질문들에 답할 수 없다 — `UnsafePointer<T>`를 +1 하면 몇 바이트 움직이는가, 배열의 한 원소당 메모리는 얼마인가, `withUnsafeBufferPointer`로 C에 데이터를 넘길 때 패딩이 끼지 않는다고 어떻게 보장하는가. Swift는 이 모든 질문에 `MemoryLayout<T>`라는 *컴파일 타임 상수* 형태의 답을 제공한다.

---

## 😱 잘못된 이해

### Before: "size가 그 타입이 메모리에서 차지하는 크기다"

```swift
struct Pair { var a: Int8; var b: Int }
// ❌ 잘못된 이해
// MemoryLayout<Pair>.size == 9 → "Pair 하나는 9바이트"

// ✅ 실제:
// .size      = 의미 있는 데이터의 비트 수 (패딩 제외, 마지막 패딩 제외)
// .stride    = 배열에서 다음 원소로 가기 위해 더해야 하는 바이트 수 (패딩 포함)
// .alignment = 시작 주소가 맞춰져야 하는 배수
//
// MemoryLayout<Pair>.size      == 9
// MemoryLayout<Pair>.stride    == 16
// MemoryLayout<Pair>.alignment == 8
//
// 즉 "한 인스턴스가 차지하는 실효 공간"은 stride이고
// "값을 채워야 할 비트"는 size다. 배열은 stride로 인덱싱한다.
```

### Before: "struct는 스택에 사니까 힙 할당이 없다"

```swift
// ❌ 잘못된 이해
struct Big { var a, b, c, d, e, f, g, h: Int }
let arr = Array(repeating: Big(...), count: 1000)
// "struct니까 힙 할당이 없다"

// ✅ 실제:
// 지역 변수로서의 Big은 스택에 살지만,
// Array<Big>의 원소들은 Array가 *힙에 잡은 버퍼*에 줄을 서서 산다.
// 또 클로저가 var을 캡처해 escape하면 그 변수는 힙으로 옮겨진다.
// "struct는 스택"이 아니라 "값 의미론을 가진 데이터의 보관 위치는
// 그것이 어떻게 쓰이느냐의 결과"가 정확한 진술이다.
```

### Before: "Int 8개짜리 struct는 64바이트지만 함수 인자로 넘기면 64바이트가 복사된다"

```swift
struct Eight { var a, b, c, d, e, f, g, h: Int }
// ❌ 잘못된 이해
// "Eight를 인자로 넘기면 항상 memcpy 64바이트"

// ✅ 실제:
// 작은 값은 레지스터 여러 개에 흩어 전달되는 경우가 흔하다 (arm64 ABI는
// 보통 8개 정수 인자 레지스터를 갖는다). 크면 호출자 스택 슬롯의 주소가
// 넘어가고 호출자/피호출자가 사본을 공유한다. SROA·인라이닝까지 더하면
// 실제 memcpy는 종종 사라진다. "값 의미론"은 의미적 보장이지
// "물리적 memcpy의 발생"이 아니다.
```

---

## ✨ 올바른 이해와 패턴

### After: 세 숫자의 정확한 정의

```
MemoryLayout<T>.size
  의미 있는 데이터가 차지하는 바이트 수. 끝의 패딩은 제외.
  Optional<Int8>.size 는 2 (값 1 + 태그 1, 또는 spare bit 활용 시 1)

MemoryLayout<T>.alignment
  T의 인스턴스 시작 주소가 맞춰져야 하는 정렬.
  배수: 1, 2, 4, 8, 16…

MemoryLayout<T>.stride
  다음 인스턴스가 시작할 수 있는 주소까지의 거리.
  stride = size를 alignment의 배수로 올림(round-up).
  배열 인덱싱과 ptr.advanced(by:)에서 쓰는 값.
```

```swift
print(MemoryLayout<Int>.size,        MemoryLayout<Int>.stride,        MemoryLayout<Int>.alignment)   // 8 8 8
print(MemoryLayout<Bool>.size,       MemoryLayout<Bool>.stride,       MemoryLayout<Bool>.alignment)  // 1 1 1
print(MemoryLayout<(Int,Bool)>.size, MemoryLayout<(Int,Bool)>.stride, MemoryLayout<(Int,Bool)>.alignment) // 9 16 8
```

### After: "스택에 살 자격"의 정확한 조건

`struct`가 스택에 살 수 있는가는 *데이터 자체가 함수 활성 레코드(스택 프레임) 안에서 끝나느냐*에 달려 있다. 다음 조건 중 하나라도 깨지면 (전체든 일부든) 힙으로 옮겨가는 일이 생긴다.

```
스택에 살 수 있다 (지역 변수, 컴파일러가 보기 좋게)
  ├ 크기가 알려져 있다(타입의 size가 컴파일 타임 상수)
  ├ 함수 종료와 함께 사라져도 되는 수명
  └ 어떤 클로저에도 잡혀 escape하지 않는다

힙으로 옮겨가거나, 힙에 사는 무엇인가의 일부가 된다
  ├ class의 저장 프로퍼티가 된다 (그 class의 박스 안에 자리 잡음)
  ├ Array/Dictionary/Set의 원소가 된다 (컬렉션의 힙 버퍼 안에)
  ├ escaping closure에 var로 캡처된다 ("box"가 만들어져 힙으로)
  ├ existential의 인라인 버퍼(3워드)를 초과한다 (Ch3에서 다룸)
  └ 동적 크기를 가진다 (existential, generic with metadata 등)
```

---

## 🔬 내부 동작 원리

### 1. 정렬과 패딩 — 컴파일러가 만드는 레이아웃

```
struct Tiny { var a: Int8; var b: Int }

  offset 0  ┌──────────┐
            │ a (1)    │
  offset 1  ├──────────┤
            │ padding  │
            │  (7)     │   ← b를 8의 배수로 맞추기 위한 패딩
  offset 8  ├──────────┤
            │ b (8)    │
  offset 16 └──────────┘
                ↑
        size = 9, stride = 16, alignment = 8
        (size는 마지막 의미 있는 바이트의 끝까지: 1 + 7 + 8 = 16…
         실제로 Swift는 size를 9로 보고하고, stride만 16)
```

```sil
// alloc_stack는 stride 크기를 잡는다 (배열로 쓰일 가능성을 항상 열어 둠)
%0 = alloc_stack $Tiny, var, name "t"
```

### 2. struct가 스택을 떠나는 순간들

#### (a) class의 저장 프로퍼티가 될 때

```swift
struct Point { var x: Int; var y: Int }
class  Node  { var p: Point; init(p: Point) { self.p = p } }
```

```
힙 (Node 박스)
┌──────────────────────────┐
│ refCount        (8)      │
│ metadata ptr    (8)      │  ← class 헤더
├──────────────────────────┤
│ p.x             (8)      │  ← struct가 박스 안에 인라인 저장
│ p.y             (8)      │
└──────────────────────────┘

스택
┌──────────────────┐
│ node: 0x... ─────┼─→ (위의 박스)
└──────────────────┘
```

`Point` 자체는 여전히 값 의미론을 갖지만, *그 데이터가 어느 메모리에 들어 앉느냐*는 `Node` 박스 안이다. 이는 캐시 친화성과 ARC 트래픽 양쪽에 영향을 준다 — `Point`의 필드를 읽기 위해 `node`의 ARC를 우회할 수 없다.

#### (b) Array의 원소가 될 때

```swift
let pts = [Point(x: 0, y: 0), Point(x: 1, y: 1), Point(x: 2, y: 2)]
```

```
스택                힙 (Array의 버퍼)
┌────────┐         ┌────────────────────────────────┐
│ pts ───┼────────▶│ header (size, capacity, ...)   │
└────────┘         ├────────────────────────────────┤
                   │ [0] x=0, y=0      (16 bytes)   │
                   │ [1] x=1, y=1      (16 bytes)   │
                   │ [2] x=2, y=2      (16 bytes)   │
                   └────────────────────────────────┘
                       ↑
                stride(=16)씩 연속 배치
```

`pts.withUnsafeBufferPointer { ... }`로 그 버퍼를 직접 본 적이 있다면, 이 그림이 그 메모리다. C 라이브러리에 넘길 때 *연속·정렬된 메모리*를 보장한다는 약속의 근거가 여기 있다.

#### (c) 클로저가 var을 캡처해 escape할 때

```swift
func makeCounter() -> () -> Int {
    var n = 0                  // 원래는 스택 슬롯
    return { n += 1; return n } // ← 이 클로저가 escape하므로 n은 힙 box로 옮겨짐
}
```

```sil
// 단순화된 SIL
%0 = alloc_box ${ var Int }, var, name "n"      // 힙 박스 할당
%1 = project_box %0 : ${ var Int }, 0
store %2 to %1 : $*Int

// 클로저 만들 때 박스를 캡처
%3 = function_ref @counter_thunk : $@convention(thin) ...
%4 = partial_apply [callee_guaranteed] %3(%0) : ...
return %4 : $@callee_guaranteed () -> Int
```

`alloc_box`는 힙 박스 할당을 명시한다. 이 박스에 대한 ARC가 클로저의 수명을 따라 살아 있고, 클로저가 release되면 박스도 release된다. *값 타입이지만 힙으로 옮겨간 사례*의 전형이다.

### 3. existential과 generic 활성 레코드 (예고)

`func f<T>(_ x: T)`에서 `T`의 size는 컴파일 시 모르므로, 컴파일러는 *value witness table*을 통해 런타임에 크기를 알아내 `alloc_stack` 또는 더 큰 슬롯을 잡는다. `any P`는 3워드 인라인 버퍼 + 메타데이터 + witness table 한 묶음으로 표현되고, 들어 앉을 값이 3워드를 초과하면 힙 박싱된다. 자세한 내용은 다음 문서.

---

## 💻 실험으로 확인하기

### 실험 1: 정렬·stride 측정

```swift
struct A { var x: Int8 }                                       // 1 / 1 / 1
struct B { var x: Int8; var y: Int }                           // 9 / 16 / 8
struct C { var x: Int; var y: Int8 }                           // 9 / 16 / 8
struct D { var x: Int8; var y: Int8; var z: Int }              // 10 / 16 / 8
struct E { var x: Int; var y: Int; var z: Int8 }               // 17 / 24 / 8

func dump<T>(_ t: T.Type, _ name: String) {
    print("\(name): size=\(MemoryLayout<T>.size) stride=\(MemoryLayout<T>.stride) align=\(MemoryLayout<T>.alignment)")
}
dump(A.self, "A"); dump(B.self, "B"); dump(C.self, "C"); dump(D.self, "D"); dump(E.self, "E")
```

> 같은 필드 집합이라도 *선언 순서를 바꾸면* 크기가 바뀌는 점에 주목하자. `D`처럼 작은 필드를 모아 앞에 두면 `B`보다 패딩이 줄어든다(이 예에서는 결과적으로 같지만, 더 많은 필드에서는 차이가 난다). C++의 *struct packing*과 같은 고민이지만 Swift는 표준 라이브러리 수준에서 *spare bit* 활용까지 한다(다음 문서 — `Optional`의 nil 표현).

### 실험 2: 배열은 `stride`로 인덱싱한다

```swift
var arr = [Tiny(a: 1, b: 10), Tiny(a: 2, b: 20), Tiny(a: 3, b: 30)]
arr.withUnsafeBufferPointer { buf in
    let raw = UnsafeRawPointer(buf.baseAddress!)
    for i in 0..<arr.count {
        let p = raw.advanced(by: i * MemoryLayout<Tiny>.stride)
                    .assumingMemoryBound(to: Tiny.self)
        print(p.pointee)
    }
}
// stride 대신 size를 곱하면 두 번째 원소부터 정렬이 깨져 잘못된 값이 읽힌다.
```

### 실험 3: class 안의 struct는 어디에 있나

```swift
class Wrap { var t = Tiny(a: 1, b: 2) }
let w = Wrap()
withUnsafePointer(to: &w.t) { tPtr in
    let rawT = UnsafeRawPointer(tPtr)
    let rawW = Unmanaged.passUnretained(w).toOpaque()  // class 인스턴스 시작
    let offset = rawT - rawW
    print("Tiny offset inside Wrap =", offset)         // 16 (헤더 직후)
}
```

### 실험 4: escape하는 var은 힙 박스로

```swift
func makeAdder() -> (Int) -> Int {
    var sum = 0
    return { x in sum += x; return sum }
}
let f = makeAdder()
print(f(1), f(2), f(3))   // 1 3 6
// SIL을 보면 sum에 대해 alloc_box, project_box, partial_apply가 보인다.
```

```bash
swiftc -emit-sil -Onone demo.swift | swift demangle | grep -E "alloc_box|project_box|partial_apply"
```

### 실험 5: Instruments — Allocations

작은 struct 1000개와 작은 class 1000개의 할당 패턴을 비교하려면 `Instruments → Allocations`을 띄우고 "All Heap Allocations" 트랙에서 *class의 인스턴스 카운트만 늘어나는 것*을 본다. struct는 (스택에 살면) 할당 추적기에 잡히지 않는다.

---

## 📊 측정

```
주요 표준 라이브러리 타입의 레이아웃 (Swift 6, arm64)

  Int          : size 8  stride 8  alignment 8
  Bool         : size 1  stride 1  alignment 1
  Double       : size 8  stride 8  alignment 8
  Optional<Int>: size 9  stride 16 alignment 8    ← payload 8 + tag 1, stride는 16
  String       : size 16 stride 16 alignment 8    ← 인라인 저장 가능한 작은 문자열 + 외부 버퍼
  Array<Int>   : size 8  stride 8  alignment 8    ← 버퍼 참조 한 워드
  AnyObject    : size 8  stride 8  alignment 8
  any P (proto): size 40 stride 40 alignment 8    ← 3워드 buf + meta + witness
                                                   (Ch1-03에서 자세히)

배열 인덱싱 비용 (-O, 100M iter):

  for i in 0..<arr.count { sum &+= arr[i] }     ~ 50 ms
  arr.withUnsafeBufferPointer { ptr -> ... }    ~ 35 ms
  → 인덱싱은 stride * i + 경계 체크, ptr 직접 접근은 경계 체크가 빠짐
```

---

## 🤔 트레이드오프

자연 정렬은 *공짜가 아니다*. 패딩만큼 메모리가 낭비되고, 캐시 라인 하나에 들어가는 인스턴스 수가 줄어 캐시 미스가 늘어난다. 그러나 그 대가로 단일 로드/스토어 명령이 한 사이클로 끝난다. 정렬을 깬 채로 읽으면(misaligned access) CPU에 따라 두 번의 로드로 쪼개지거나 트랩이 발생한다.

필드 순서는 작지만 누적되면 큰 차이를 만든다. 자주 함께 읽히는 필드를 같은 캐시 라인에 모으는 것(*hot/cold splitting*)도 디자인 결정이다. `Equatable` 자동 합성처럼 *코드 생성*에 의존하는 기능은 필드 순서를 사용해 동등성 비교를 펼치므로, 순서 변경이 ABI 변화를 의미할 수도 있다.

스택 친화성은 *지역성과 GC-없음*을 동시에 준다. 함수 활성 레코드 안에 데이터가 사는 동안은 ARC 트래픽이 없고 캐시에도 우호적이다. 그러나 escape하는 순간 박스가 생기고 ARC가 따라붙으며, "값이지만 사실은 힙"이라는 사실이 코드를 읽는 사람에게는 가려진다. SIL을 한 번 보는 습관이 이 가려짐을 푼다.

ObjC와 비교하면 차이가 또렷하다. ObjC는 객체가 모두 힙이라 *모든 인스턴스마다 헤더 + retain count* 비용이 든다. C는 *모든 것이 값*이지만 동적 크기 자체가 표현하기 어렵다. Swift는 *값과 참조를 한 언어 안에 정직하게 두고*, 컴파일러가 레이아웃을 계산해 size/stride/alignment를 공개한다.

---

## 📌 핵심 정리

```
세 숫자
  size       = 실제 의미 있는 바이트
  alignment  = 시작 주소의 배수
  stride     = 배열·포인터 산술에 쓰는 "한 인스턴스의 보폭"
  배열은 항상 stride로 인덱싱한다

스택에 살 자격
  - 크기가 알려져 있고
  - 함수 종료와 운명을 같이 해도 되며
  - 어떤 클로저에도 escape하지 않을 때
  하나라도 깨지면 힙 박스나 다른 컨테이너 안으로 옮겨간다

자주 마주치는 escape 시나리오
  - class의 저장 프로퍼티 → 그 class 박스 안에 인라인
  - Array/Dictionary/Set 원소 → 컬렉션 버퍼 안에 인라인
  - escaping closure에 var 캡처 → alloc_box로 힙 박스
  - existential의 3워드 buffer 초과 → 힙 박싱(다음 문서)

필드 순서가 레이아웃을 바꾼다
  큰 정렬 필드를 앞에, 작은 정렬 필드를 뒤에 모으면 패딩이 줄어든다
  단, 자동 합성 동등성·디코딩과 함께 *ABI 안정성*도 고려해야 한다

다음 문서 예고
  03 → existential container의 3워드 buffer
       값이 인라인으로 들어가는 경계와 힙 박싱의 임계점
       "any P가 느린 이유"를 메모리 레이아웃으로 본다
```

---

## 🤔 생각해볼 문제

**Q1.** `MemoryLayout<Optional<Int8>>.size`는 2다. 그런데 `MemoryLayout<Optional<UnsafePointer<Int>>>.size`는 8이다. 같은 `Optional<T>`인데 왜 한쪽은 페이로드보다 커지고 한쪽은 그대로인가?

**Q2.** 다음 두 struct는 같은 필드를 갖지만 크기가 다르게 측정될 수 있다. 어느 쪽이 더 작고 그 이유는 무엇인가? `struct A { var x: Int; var y: Int8; var z: Int }` vs `struct B { var x: Int; var z: Int; var y: Int8 }`

**Q3.** `func sum(_ pts: [Point]) -> Int`를 자주 호출하는 코드에서 `Point`를 class로 바꿨더니 전체 처리량이 떨어졌다. 메모리 관점에서 어떤 일이 일어났는가? 두 가지 이상의 영향을 짚어라.

> 💡 **해설**
>
> **Q1.** Swift 컴파일러는 *spare bit*을 활용한다. `Int8`은 유효한 비트가 8개라 nil을 표현할 여유 비트가 없다 — 그래서 tag 바이트가 따로 붙어 size 2가 된다. 반면 포인터 타입은 정렬이 8이므로 하위 3비트가 항상 0이고 *유효 주소 공간*도 64비트 전체를 쓰지 않는다 — 이 사용하지 않는 비트 패턴 중 하나를 nil로 약속하면 8바이트 안에서 nil과 valid 포인터를 구분할 수 있다(같은 원리로 class 참조의 Optional, enum의 spare bit 최적화도 동작한다). 결과적으로 `Optional<UnsafePointer<Int>>.size`는 8이다. 이는 단지 메모리 절약이 아니라 *옵셔널이 zero-cost 추상화*가 되는 핵심 메커니즘이다 — 비-옵셔널 포인터와 같은 크기·정렬로 표현된다.
>
> **Q2.** `B`가 작다. `A`는 `Int(8) | Int8(1) + padding(7) | Int(8)`로 24바이트가 되어 stride 24, alignment 8. `B`는 `Int(8) | Int(8) | Int8(1) + 끝 패딩(7)`로 size는 17이지만 stride 24이긴 마찬가지인 경우도 있다. 그러나 *원소를 별도 컨테이너에 인라인*하는 시나리오에서는 마지막 패딩이 종종 흡수되어 차이가 난다. 또 `B`처럼 *큰 정렬을 앞에 모으는 패턴*은 hot 필드가 같은 캐시 라인에 머무를 확률을 높여 실측 성능에서 더 좋게 나타나는 경우가 흔하다. 핵심 교훈은 *필드 순서 = 무료 최적화*라는 것이다.
>
> **Q3.** 세 가지가 동시에 일어난다. (1) 각 `Point`마다 16바이트 헤더(refCount + metadata)와 힙 할당이 추가되어 *원소당 메모리가 두 배 이상*이 된다. (2) `[Point]`(class)는 더 이상 *연속 메모리에 좌표가 줄지어 있는* 구조가 아니다. 배열 버퍼에는 *포인터 8바이트*가 줄을 서고, 진짜 데이터는 힙 곳곳에 흩어진다. 캐시 라인 한 줄에 들어가던 좌표 수가 줄고, 데이터 의존적 포인터 추적이 prefetcher의 도움도 받지 못한다. (3) 배열을 인덱싱할 때마다 *retain/release 쌍*이 ARC 트래픽으로 들어간다(컴파일러가 `@guaranteed`로 일부 제거하긴 하지만 모든 경우는 아니다). 의미적으로 정체성이 필요 없는 데이터에 class를 쓰면, *메모리 사용량과 캐시 친화성과 ARC 비용*을 동시에 잃는다. WWDC16 "Understanding Swift Performance"가 가장 먼저 보여주는 사례다.

---

<div align="center">

**[⬅️ 이전: 값 vs 참조 타입](./01-value-vs-reference.md)** | **[다음: 인라인 vs 박싱 ➡️](./03-inline-vs-boxing.md)**

</div>
