# Existential Container — `any Protocol`이 박싱되는 3워드 buffer의 정확한 구조

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `any Protocol`로 받은 값은 메모리에 정확히 어떤 모양으로 들어 있는가?
- "3워드 buffer"는 무엇이고 *왜 하필 3워드*인가? 더 크거나 작으면 안 되었나?
- 큰 값이 들어오면 inline 저장이 안 되어 *힙 박싱*이 일어난다는 말의 정확한 의미는?
- existential container를 만들고 푸는 SIL 인스트럭션(`init_existential_addr`, `open_existential_addr`)은 어떤 일을 하는가?
- value witness table(VWT)과 protocol witness table(PWT)은 container 안에서 어떻게 함께 쓰이는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 컴파일러가 정확한 타입을 모르는 값을 어떻게 메모리에 담는가

```swift
protocol Drawable { func draw() }

let shapes: [any Drawable] = [Circle(r: 1), Square(s: 2), Triangle(...)]
```

`[any Drawable]` 배열의 각 원소는 *컴파일 시 크기를 알 수 없다*. `Circle`은 8바이트일 수도 있고 `Triangle`은 24바이트일 수도 있다. 그러나 배열은 원소를 *동일한 크기의 슬롯*에 저장한다. 그러면 모든 원소가 들어갈 수 있는 *고정 크기 박스*가 필요하다.

```
요구사항:
  [1] any P 타입은 컴파일 시 고정된 크기를 가져야 한다 (배열 슬롯, 변수, 인자)
  [2] 그 박스 안에 임의 타입의 값을 담을 수 있어야 한다
  [3] 그 박스에서 값을 꺼내 프로토콜 메서드를 호출할 수 있어야 한다
       → 함수 포인터(PWT) 정보가 박스 안에 함께 있어야 한다
  [4] 박스를 복사/소멸할 때 내부 타입에 맞는 방식으로 동작해야 한다
       → 메모리 조작 함수(VWT) 정보도 박스 안에 있어야 한다
  [5] 작은 값은 박스 안에 직접 넣고, 큰 값은 힙으로 옮기는 절충이 필요
       → 박싱 비용을 작은 값에 대해 회피하기 위한 inline buffer

결론: 박스의 모양은
  [값 또는 힙 포인터 : N 워드] [메타타입] [PWT0] [PWT1] ...
  inline에 들어갈 수 있는 크기 임계점 = N 워드
  Swift는 N = 3을 선택했다 (이유는 후술)
```

이 박스가 existential container다. "exist"하는 어떤 값의 정확한 타입은 모르지만 *프로토콜 P를 만족하는 무언가가 존재한다*는 의미에서 existential type이라 부른다.

---

## 😱 잘못된 이해

### Before 1: "any P는 그냥 포인터 하나다"

```swift
let d: any Drawable = Circle(r: 1)
// "이건 결국 8바이트 포인터 하나겠지"
```

`any P` 변수의 크기는 *최소 5워드(=40바이트, 64비트)*이다. 3워드의 값 buffer, 1워드의 메타타입 포인터, 1워드의 PWT 포인터(여러 프로토콜이면 더 많은 PWT). 단순 포인터가 아니라 *고정 크기의 구조체*다.

```swift
print(MemoryLayout<any Drawable>.size)        // 40 (5 워드)
print(MemoryLayout<any Drawable>.alignment)   // 8
print(MemoryLayout<any Drawable>.stride)      // 40
```

### Before 2: "container 안에 값이 그냥 들어간다"

값이 3워드 이내이고 alignment가 맞으면 *inline 저장*된다. 3워드를 초과하면 *힙에 박스를 새로 할당하고 그 포인터*가 inline buffer의 첫 워드에 들어간다. 즉, 같은 `any Drawable` 변수라도 안에 들어있는 값에 따라 *추가 힙 할당이 발생하는 경우와 그렇지 않은 경우*가 갈린다. 이 분기점이 성능 최적화의 핵심 지점이다.

### Before 3: "VWT와 PWT는 같은 것이다"

VWT는 *타입 T 자체*의 메모리 조작 함수표(복사, 소멸, 크기 등). PWT는 *(T, P) 쌍*의 요구사항 함수표. existential container는 *둘 다* 필요하다. VWT는 박스의 복사/소멸을 위해, PWT는 프로토콜 메서드 호출을 위해 쓰인다. container를 복사하면 내부 값도 VWT를 통해 복사된다.

---

## ✨ 올바른 이해와 패턴

### After 1: existential container의 정확한 레이아웃

```
any Drawable 변수 (64비트 시스템):

  +0   ┌──────────────────────────────┐
       │  value buffer word 0          │  ─┐
  +8   ├──────────────────────────────┤   │
       │  value buffer word 1          │   ├ inline buffer (3 words = 24 bytes)
  +16  ├──────────────────────────────┤   │
       │  value buffer word 2          │  ─┘
  +24  ├──────────────────────────────┤
       │  metatype pointer (→ VWT)     │  ← 타입 T의 메타데이터, VWT 접근의 시작점
  +32  ├──────────────────────────────┤
       │  protocol witness table       │  ← (T, Drawable)용 PWT
       └──────────────────────────────┘

크기: 5 워드 = 40 바이트
정렬: 8 바이트

여러 프로토콜을 갖는 경우 (any A & B):
  inline buffer (3) + metatype (1) + PWT_A (1) + PWT_B (1) = 6 워드 = 48 바이트
```

inline buffer의 크기 3워드는 임의의 선택이 아니다. 이는 *작은 값들의 대다수를 inline 저장하면서도 박스 자체가 너무 커지지 않는* 절충점이다. `Int`, `Double`, `String`(2워드 표현), 작은 enum 등 흔한 값들이 inline에 들어간다.

### After 2: inline 저장과 힙 박싱의 분기

```
조건: sizeof(T) ≤ 3 워드 (24바이트) AND alignof(T) ≤ 8

  inline 저장:
    +0  ┌──────────────────────────────┐
        │       T의 값 (그대로)          │   ← 추가 할당 없음
        └──────────────────────────────┘

조건: sizeof(T) > 3 워드 OR alignof(T) > 8

  힙 박싱:
    +0  ┌──────────────────────────────┐
        │  힙 포인터 ───────────────────┼─→ ┌─────────────┐
        │  (나머지 두 워드는 사용 안 함)  │   │ T의 값 (전체) │
        └──────────────────────────────┘   └─────────────┘
                                            힙 할당된 박스

힙 박싱은 다음 비용을 만든다:
  [1] 박싱: malloc / Swift 런타임 allocator 호출
  [2] 박싱 해제: free
  [3] 캐시 친화성 손상: 값을 보려면 한 번 더 메모리 접근
  [4] 박스 자체에 retain count 헤더 (참조 카운트 1로 시작)
```

이 분기점은 성능 직관에서 핵심이다. "any를 쓰면 느리다"의 *대부분*은 vtable/witness 호출 비용이 아니라 *큰 값의 힙 박싱*이다.

### After 3: container 생성과 사용의 SIL 흐름

```
1. 값을 박싱 (생성)
   init_existential_addr  : container 안의 값 슬롯 주소를 얻음
                           (inline이면 buffer 내부 주소, 힙 박싱이면 alloc 후 주소)
   store T → 값 슬롯       : 그 주소에 T의 값을 복사
   (PWT와 metatype은 컨테이너 헤더에 자동으로 세팅)

2. 값을 사용 (호출)
   open_existential_addr  : container 안의 값 슬롯 주소를 얻음 (read-only)
   witness_method          : PWT에서 함수 포인터 찾기
   apply                   : self를 위 주소로 함수 호출

3. 값을 해제 (소멸)
   destroy_addr            : VWT.destroy 호출, 힙 박싱이면 박스도 해제
```

---

## 🔬 내부 동작 원리

### 1. 작은 값의 inline 저장 — SIL과 메모리

```swift
protocol Drawable { func draw() }

struct SmallShape: Drawable {
    let id: Int    // 8 바이트
    func draw() {}
}

func wrap() -> any Drawable {
    return SmallShape(id: 42)
}
```

SIL (단순화):

```
sil hidden @$s4main4wrapAA8Drawable_pyF : $@convention(thin) () -> @out any Drawable {
bb0(%0 : $*any Drawable):
  // %0이 호출자가 준비한 5워드 buffer의 주소
  %1 = init_existential_addr %0 : $*any Drawable, $SmallShape
  // %1 = container 안의 값 슬롯 주소 (inline 가능하므로 buffer +0)
  %2 = struct $SmallShape (%int_42)
  store %2 to %1 : $*SmallShape
  return
}
```

`init_existential_addr`는 컴파일 시 *값이 inline에 들어갈 수 있는지*를 판단한다. `SmallShape`는 8바이트이므로 inline. 호출자 측의 5워드 buffer에 다음 모양이 만들어진다.

```
+0  : id (Int 8바이트, 나머지 buffer 16바이트는 unused)
+24 : SmallShape의 metatype 포인터
+32 : (SmallShape, Drawable) PWT 포인터
```

### 2. 큰 값의 힙 박싱 — SIL과 메모리

```swift
struct BigShape: Drawable {
    let a: Int
    let b: Int
    let c: Int
    let d: Int    // 4 × 8 = 32 바이트 (3워드 초과)
    func draw() {}
}

func wrap() -> any Drawable {
    return BigShape(a: 1, b: 2, c: 3, d: 4)
}
```

SIL (단순화):

```
%0 : $*any Drawable
%1 = alloc_box $BigShape   // ← 힙에 박스 할당
%2 = project_box %1        // ← 박스 안의 값 슬롯 주소
%3 = struct $BigShape (...)
store %3 to %2 : $*BigShape

%4 = init_existential_addr %0 : $*any Drawable, $BigShape
// init_existential_addr는 inline buffer가 부족하므로
// container의 첫 워드에 힙 박스 포인터를 저장하도록 코드 생성
```

container의 모양은 다음과 같다.

```
+0  : 힙 박스 포인터 ──────┐
+8  : (unused)              │
+16 : (unused)              │
+24 : BigShape metatype     │
+32 : PWT (BigShape, Drawable)
                            ↓
                        ┌──────────────┐
                        │ refcount     │  Swift 런타임 박스 헤더
                        ├──────────────┤
                        │ a, b, c, d    │
                        └──────────────┘
```

박스에는 *참조 카운트가 붙는다*. existential container를 복사하면 새 container도 같은 박스를 가리키며 카운트가 증가한다. 둘 다 소멸하면 카운트 0이 되어 박스가 free된다.

### 3. open_existential_addr — 값을 다시 꺼내는 것

```swift
func use(_ d: any Drawable) {
    d.draw()
}
```

```
sil hidden @$s4main3useyyAA8Drawable_pF : $@convention(thin) (@in_guaranteed any Drawable) -> () {
bb0(%0 : $*any Drawable):
  %1 = open_existential_addr immutable_access %0 : $*any Drawable to $*@opened(...) Drawable
  // %1 = 값 슬롯의 주소
  //  - inline이면 container +0
  //  - 힙 박싱이면 박스 내부 슬롯의 주소
  %2 = witness_method ...
  %3 = apply %2(%1) : ...
  return
}
```

`open_existential_addr`은 컴파일 시 *inline인지 힙 박싱인지를 알지 못한다*. 코드 생성 단계에서 *VWT의 flag*를 읽어 분기한다. inline이면 container 자체의 buffer 주소를, 힙 박싱이면 buffer 첫 워드에서 박스 포인터를 로드한다.

### 4. VWT가 박스를 어떻게 다루는가

container를 복사할 때 발생하는 일.

```c
// 개념적 의사 코드
void copyContainer(Container* dst, Container* src) {
    dst->metatype = src->metatype;
    dst->pwt = src->pwt;
    VWT* vwt = metatype->vwt;
    if (vwt->isInline()) {
        // 3워드 buffer를 그냥 복사
        vwt->initializeWithCopy(&dst->buffer, &src->buffer);
    } else {
        // 힙 박스의 retain count 증가
        retain(src->buffer.heapBox);
        dst->buffer.heapBox = src->buffer.heapBox;
    }
}
```

힙 박싱된 container의 복사는 *얕은 복사*다. 박스 포인터를 공유하고 카운트만 올린다. 그래서 값 의미론을 갖는 타입의 existential도 *내부적으로는 참조 카운팅*이 도입된다. 작은 값(inline)은 그냥 복사되므로 ARC 트래픽이 없다.

### 5. 다중 프로토콜 합성의 container

```swift
protocol A { func a() }
protocol B { func b() }

let x: any A & B = SomeType()
```

container 크기는 *프로토콜 개수만큼 PWT 슬롯이 추가*된다.

```
+0   : value buffer (3 words)
+24  : metatype
+32  : PWT_A
+40  : PWT_B
```

이론적으로 더 많은 프로토콜을 합성하면 container가 커진다. 실무에서는 보통 2~3개 합성이 한계다.

---

## 💻 실험으로 확인하기

### 실험 1: any 타입의 크기 측정

```swift
import Foundation

protocol P {}
protocol Q {}

print(MemoryLayout<any P>.size)        // 40 (5 워드)
print(MemoryLayout<any P & Q>.size)    // 48 (6 워드)
print(MemoryLayout<any AnyObject>.size) // 8 (참조 1개)
print(MemoryLayout<any Error>.size)    // 8 (특별 처리)
```

`AnyObject`나 `Error` 같은 *class-bound* existential은 *5워드 컨테이너가 아니라 단일 참조*로 표현된다. 클래스 인스턴스는 항상 isa 포인터를 통해 메타데이터에 접근 가능하므로 별도 metatype/PWT 슬롯이 필요 없다.

### 실험 2: inline vs 힙 박싱의 어셈블리 비교

```swift
// inline_vs_heap.swift
protocol Drawable { func draw() }

struct Small: Drawable {
    let x: Int
    func draw() {}
}

struct Large: Drawable {
    let a, b, c, d, e: Int
    func draw() {}
}

@inline(never)
func makeSmall() -> any Drawable { Small(x: 1) }

@inline(never)
func makeLarge() -> any Drawable { Large(a: 1, b: 2, c: 3, d: 4, e: 5) }
```

```bash
swiftc -emit-assembly -O inline_vs_heap.swift > out.s

grep -A 30 makeSmall out.s
# 관찰: malloc 같은 외부 호출 없음. 그냥 buffer에 값을 채움.

grep -A 30 makeLarge out.s
# 관찰: __swift_allocObject 또는 swift_allocBox 호출 있음.
# 힙 박스를 할당하는 코드.
```

### 실험 3: 박싱 비용 측정

```swift
import Foundation

protocol P { var v: Int { get } }

struct Inline: P {
    let v: Int
}

struct Big: P {
    let v: Int
    let pad1: Int = 0
    let pad2: Int = 0
    let pad3: Int = 0   // 4 워드 = inline 초과
}

func benchmark() {
    let N = 1_000_000

    var t = Date()
    var sum = 0
    for i in 0..<N {
        let x: any P = Inline(v: i)
        sum &+= x.v
    }
    print("inline:", Date().timeIntervalSince(t), sum)

    t = Date()
    sum = 0
    for i in 0..<N {
        let x: any P = Big(v: i)
        sum &+= x.v
    }
    print("heap-boxed:", Date().timeIntervalSince(t), sum)
}

benchmark()

// 예상 (M1, -O):
//   inline:     ~0.02 s
//   heap-boxed: ~0.50 s   (수십 배 차이)
```

### 실험 4: Instruments Allocations로 확인

```
Xcode → Product → Profile → Allocations
대상: 위 두 루프
관찰:
  - Inline 루프: 추가 할당 없음 (또는 매우 적음)
  - Big 루프:    Swift heap에 1M 박스 할당 → 즉시 해제
                "swift_allocObject" 호출이 핫스팟에 등장
```

---

## 📊 측정

```
existential 비용 분해 (M1 Pro, -O, 1M iter)

  값이 inline (size ≤ 3 워드)
    - container 생성:        ~10 ns / iter  (스택 buffer 채우기)
    - witness method 호출:   ~3~5 ns
    - container 소멸:        ~5 ns          (대부분 trivial)
    - 합계:                  ~20 ns / iter

  값이 힙 박싱 (size > 3 워드)
    - swift_allocBox:        ~50 ns
    - 박스에 값 복사:         ~10 ns
    - container 헤더 채우기: ~5 ns
    - witness method 호출:   ~3~5 ns
    - 박스 해제 (release):    ~30 ns
    - 합계:                  ~100~150 ns / iter

  inline 대비 힙 박싱: 약 5~8배 비용

메모리 footprint
  inline existential 변수 한 개: 5 워드 (40 바이트)
  힙 박싱 시 추가:               박스 헤더(16) + 값
  100만 개 any 배열에 큰 값:      100만 × (40 + 박스 크기) ≈ 수십 MB
```

힙 박싱이 발생하는 경우 *루프 안에서* `any P`를 매번 만드는 코드는 GC 없는 환경에서도 메모리 압력을 만든다. Allocations Instruments로 "swift_allocBox" 핫스팟이 보이면 inline 임계를 넘는 타입을 박싱하고 있다는 신호다.

---

## 🤔 트레이드오프

```
existential container 설계의 이득
  ✅ 임의 크기의 값을 고정 크기 박스에 담을 수 있음 → 컬렉션 가능
  ✅ 작은 값은 inline으로 처리되어 박싱 비용 없음
  ✅ 값 의미론을 박스 차원에서 유지 (큰 값은 COW 유사 메커니즘으로 공유)
  ✅ 임의 시점에 어떤 프로토콜을 채택했는지 알 수 있음 (PWT 포함)

비용
  ❌ 변수 크기가 5+ 워드 → 캐시 라인 압력
  ❌ 큰 값의 힙 박싱은 비용이 큼 (수십 ns + GC 없는 환경의 메모리 압력)
  ❌ 박스 카운팅으로 ARC 트래픽 추가
  ❌ 컴파일러가 구체 타입을 알 수 없어 인라인/특수화 불가

설계 결정 가이드
  핫패스에 다양한 타입의 컬렉션이 필요 → some / 제네릭 우선 검토
  컬렉션이 진짜 이종(heterogeneous)이라면 → any 필요, 그러나 박싱 최소화
  메서드 본문이 작고 호출이 자주 → some으로 정적화 시 인라인 가능
  큰 타입의 다형 컬렉션이 필수 → 차라리 class로 가서 ARC 트래픽 수용
```

---

## 📌 핵심 정리

```
existential container = 5 워드 박스
  [0..2]   value buffer (3 워드 inline)
  [3]      metatype 포인터 (VWT 접근의 시작)
  [4]      protocol witness table (프로토콜 수만큼 추가)

inline vs 힙 박싱
  sizeof(T) ≤ 3 워드 AND alignof(T) ≤ 8 → inline
  그 외 → 힙에 박스 할당, buffer 첫 워드에 박스 포인터
  inline은 ARC 트래픽 없음, 힙 박싱은 박스에 참조 카운트

생성/사용/소멸 SIL
  init_existential_addr    : 값 슬롯 주소 획득 (inline 또는 힙 alloc)
  open_existential_addr    : 값 슬롯 주소 획득 (read)
  witness_method            : PWT에서 함수 포인터
  destroy_addr              : VWT.destroy로 정리 (박스도 해제)

VWT와 PWT의 역할 구분
  VWT: 박스 자체의 복사/소멸/크기 (값 차원)
  PWT: 프로토콜 메서드 호출 (메서드 차원)
  container는 둘 다 들고 다님

class-bound existential은 다름
  any AnyObject, any Error → 단일 참조로 표현
  isa 포인터가 메타데이터의 시작점 → 별도 metatype 불필요

다음 문서 예고
  05 → some vs any의 SIL 차이
       some Protocol이 정적 디스패치로 풀리는 메커니즘과 비교
```

---

## 🤔 생각해볼 문제

**Q1.** Swift는 왜 inline buffer를 *3워드*로 정했을까? 만약 5워드였다면 어떤 이득과 손실이 있겠는가?

**Q2.** `Array<any P>` 안에 큰 타입 `T1`과 작은 타입 `T2`가 섞여 있다. 메모리에서 두 원소의 크기는 같은가, 다른가? 그리고 그 사실이 시사하는 바는?

**Q3.** 다음 코드에서 `result`의 정체는 무엇이고, 같은 `any Drawable`이라도 어떤 부담의 차이를 가지는가?

```swift
let result1: any Drawable = Circle(r: 1)        // Circle = 8바이트
let result2: any Drawable = BigShape(...)        // BigShape = 80바이트
```

> 💡 **해설**
>
> **Q1.** 3워드는 *흔한 작은 값 타입의 대다수*를 inline으로 포섭하는 임계점이다. `Int`, `Double`, `Bool`(1워드), `String`(2워드의 내부 표현), `UnsafePointer`(1워드), 작은 2~3 필드 구조체 등이 3워드 이내에 들어간다. 5워드로 키웠다면 더 많은 타입이 inline에 들어가 박싱을 회피할 수 있겠지만, *모든 `any P` 변수가 7워드(56바이트)로 커지면서* 캐시 라인을 더 압박하고, `[any P]` 배열의 메모리 footprint가 비대해진다. 또한 작은 값들이 대부분이라면 늘어난 buffer가 *사용되지 않는 메모리*가 된다. Swift의 선택은 "대다수의 작은 값이 inline에 들어가는 가장 작은 정수"였고, 측정과 빈도 분석에 근거해 3이 결정된 것이다. 한편 합성 프로토콜이나 큰 구조체가 자주 등장하는 도메인 코드에서는 이 임계 때문에 힙 박싱이 자주 일어나는 핫스팟이 생긴다. 측정해 보고 임계에 걸리면 some으로 회피하는 것이 패턴이다.
>
> **Q2.** *배열 슬롯의 크기는 같다*. `Array<any P>`의 stride는 `MemoryLayout<any P>.stride = 40바이트(5 워드)`로 고정이다. 두 원소가 차지하는 *배열 슬롯*은 동일하다. 그러나 *전체 메모리 footprint*는 다르다. `T1`은 inline에 안 들어가므로 슬롯에 박스 포인터만 있고 *추가 힙 박스*가 어딘가에 산다. `T2`는 inline에 들어가므로 슬롯 자체에 값이 있다. 시사점: (1) `[any P]`의 sizeof는 원소 종류와 무관하게 *N × 40바이트*, (2) 실제 총 메모리 사용량은 힙 박스 포함이라 측정 도구로 확인해야 함, (3) Allocations Instruments는 inline은 보이지 않고 힙 박싱만 잡으므로 보이는 할당 수가 실제 다형 컬렉션 크기보다 적게 보일 수 있음.
>
> **Q3.** 두 변수 모두 컴파일 시 타입은 `any Drawable`이지만 *런타임 표현*이 다르다. `result1`은 5워드 container의 inline buffer 안에 Circle 값이 직접 들어 있다. ARC 트래픽 없음, 추가 할당 없음. `result2`는 5워드 container의 첫 워드가 *힙 박스 포인터*이고, 다른 어딘가의 힙에 박스가 할당되어 BigShape가 들어 있다. 박스에는 참조 카운트가 있어 retain/release가 발생한다. 부담 차이: (1) `result2`의 *대입과 복사는 ARC 트래픽*을 만들지만 `result1`은 만들지 않음, (2) `result2`는 힙 메모리를 점유하며 GC 없는 환경의 fragmentation 압력 기여, (3) `result2`에 대한 `draw()` 호출은 데이터를 가져오기 위해 *추가 메모리 indirection*이 필요해 캐시 측면에서 살짝 더 비쌈. 둘 다 같은 메서드 디스패치(witness) 비용은 갖지만, 박싱 비용이 전체 비용의 대부분을 차지하는 경우가 흔하다.

---

<div align="center">

**[⬅️ 이전: Witness Table](./03-witness-table.md)** | **[다음: some vs any ➡️](./05-some-vs-any.md)**

</div>
