# 값 타입 성능 — 언제 struct가 class보다 빠른가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "struct는 빠르고 class는 느리다"는 통념의 정확한 조건은 무엇인가?
- 복사 비용과 retain/release 비용의 분기점은 어디인가? — 몇 바이트가 임계점인가?
- 캐시 친화성(cache friendliness)은 값 타입과 어떻게 연결되는가?
- 박싱(boxing) 비용이 값 타입을 참조 타입보다 *느리게* 만드는 시나리오는?
- Instruments Allocations로 값 타입의 숨은 힙 할당을 어떻게 찾는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "값 타입은 빠르다"라는 미신과 그 한계

```swift
// 흔한 주장: "WWDC가 struct를 쓰라고 했으니 무조건 struct"
// 그러나 실제로는 다음 모든 경우가 가능하다:

// 경우 1: struct가 class보다 빠르다 (작고 자주 복사 안 됨)
struct Point2D { var x, y: Double }   // 16 bytes, 스택에 산다

// 경우 2: struct가 class와 비슷하다 (COW로 보호됨)
struct ImageBuffer { var pixels: [UInt8] }  // Array의 COW에 무임승차

// 경우 3: struct가 class보다 느리다 (큰 인라인 데이터 + 잦은 복사)
struct BigInline {
    var values: (Int, Int, Int, Int, Int, Int, Int, Int)   // 64 bytes
    var meta: (Double, Double, Double, Double, Double)     // 40 bytes
    // ... 매번 인자로 넘기면 100바이트 이상이 복사된다
}

// 경우 4: struct가 박싱되어 class보다 더 느릴 수 있다
let drawables: [any Drawable] = [point, image, big]  // existential 박싱
```

```
"빠름"의 의미를 분해하자:
  [a] 함수 호출 비용 (인자 전달, retain/release)
  [b] 메모리 할당 비용 (스택 vs 힙)
  [c] 메모리 접근 비용 (캐시 라인 친화성)
  [d] 디스패치 비용 (정적 vs vtable vs witness)
  [e] 박싱 비용 (existential, 클로저 캡처)

각 차원에서 struct와 class의 분기점이 다르다.
"값 타입이 빠르다"는 명제는 [a],[b],[c]가 동시에 만족될 때만 참이다.
```

---

## 😱 잘못된 이해

### Before: "struct는 스택, class는 힙. 끝."

```swift
// ❌ 잘못된 이해
struct A { var x = 0 }      // "스택에 살아 빠르다"
class B { var x = 0 }       // "힙에 살아 느리다"

// ✅ 실제:
// struct도 다음 상황에서는 힙으로 옮겨간다:
//   [1] 클래스 안의 stored property로 보관됨
//   [2] 클로저에 캡처됨 (escaping)
//   [3] existential 컨테이너에 박싱 (any Protocol)
//   [4] 너무 커서 ABI상 byref 전달이 더 효율적
//   [5] 제네릭 컨텍스트에서 특수화가 안 풀린 경우
// 즉 "struct = 스택"은 *대부분*의 단순 경우에만 성립.
```

### Before: "복사는 항상 비싸니 struct를 inout으로 넘기면 더 빠르다"

```swift
// ❌ 잘못된 이해
struct Small { var x = 0 }
func add(_ s: inout Small) { s.x += 1 }
// "복사 안 하니까 무조건 더 빠를 것"

// ✅ 실제:
// Small이 8바이트라면 by-value 호출은 레지스터로 그냥 들어간다 (사실상 무료).
// inout으로 받으면 호출자가 변수의 *주소*를 넘기고 피호출자가 indirect access.
// 메모리 접근 한 번 더 들어가서 *오히려 약간 느릴 수 있다*.
// 작은 값 타입은 그냥 by-value가 정답.
// inout이 빛나는 건 큰 struct(>32바이트)나 COW가 들어간 복합 타입.
```

### Before: "값 타입이 캐시에 친화적이라 빠르다"

```swift
// ❌ 잘못된 이해
struct PersonStruct { var name: String; var age: Int }
class PersonClass { var name: String = ""; var age: Int = 0 }

let manyStructs = [PersonStruct](...) // "캐시 친화적"
let manyClasses = [PersonClass](...)  // "포인터 체이싱이라 느림"

// ✅ 실제 (부분적으로 맞다):
// PersonStruct는 *Array<PersonStruct>* 안에 인라인으로 깔린다 → 연속 메모리.
// PersonClass는 Array<PersonClass>가 *포인터의 배열* → 각 객체는 힙 어딘가.
//   → name(String)을 읽으면 다른 캐시 라인으로 점프 → 캐시 미스 ↑
//
// BUT PersonStruct의 name도 String — String의 *버퍼*는 어차피 힙에 있다.
// 즉 String 같은 *간접 데이터*에는 캐시 이득이 부분적.
// 캐시 친화의 진짜 효과는 Int, Double, 작은 POD 같은 *전부 인라인* 타입에서 극대화.
```

---

## ✨ 올바른 이해와 패턴

### After: "빠름"을 5축으로 분해

| 축 | 값 타입(struct) | 참조 타입(class) |
|----|----------------|----------------|
| 할당 | 스택 우선 — 0ns | 힙 할당 — 30~100ns |
| 인자 전달 | 비트 복사 (작으면 무료) | retain — 12ns |
| 캐시 | Array에서 인라인 — 연속 | 포인터 + 힙 — 미스 가능 |
| 디스패치 | 정적 (직접 호출) | vtable — 1~3ns |
| 박싱 | existential/클로저 시 박싱 | 본래부터 참조 — 박싱 없음 |

### After: 임계점 — 복사 비용이 retain 비용을 넘는 지점

```
복사 비용 (memcpy):
  16 bytes   :  ~0.5 ns (레지스터 1쌍)
  32 bytes   :  ~1 ns
  64 bytes   :  ~2 ns
  128 bytes  :  ~4 ns
  256 bytes  :  ~8 ns
  1024 bytes :  ~30 ns
  10 KB      :  ~250 ns

retain/release 한 쌍 비용:
  비경쟁 atomic: ~24 ns (12ns × 2)
  경쟁 (다른 스레드도 같은 객체) : ~100 ns

분기점:
  값 타입이 ~1KB를 넘기 시작하면 retain보다 비싸진다.
  그 이전에는 값 타입의 단순 복사가 retain보다 싸다.
  
  단, 이것은 *함수 호출 한 번당* 비용. 인스턴스 생성 시점의 힙 할당(~30ns)은 별도.

결론: 작은 데이터는 struct. 큰 데이터는 *COW가 들어간 struct* 또는 class.
```

### After: 인라인 캐시 친화성의 실측

```swift
// 1M개 Point2D를 다 더하는 시뮬레이션
struct PointS { var x, y: Double }     // 16 bytes, inline
final class PointC { var x = 0.0, y = 0.0 }

let structs = (0..<1_000_000).map { _ in PointS(x: 1, y: 2) }
let classes = (0..<1_000_000).map { _ in PointC() }

// 합산
let s1 = structs.reduce(0.0) { $0 + $1.x + $1.y }    // 측정
let s2 = classes.reduce(0.0) { $0 + $1.x + $1.y }    // 측정

// 결과 예시 (M1 Pro):
//   structs : 0.8 ms   (캐시 라인당 4 points = 4점이 한 번에 들어옴)
//   classes : 8 ms     (각 포인트가 힙 어딘가 → 캐시 미스 빈번)
//   → 10배 차이
```

---

## 🔬 내부 동작 원리

### 1. 인자 전달 ABI

```swift
struct Small { var a, b: Int }       // 16 bytes
struct Medium { var data: (Int, Int, Int, Int) }  // 32 bytes
struct Large { var data: (Int, Int, Int, Int, Int, Int, Int, Int) }  // 64 bytes

func f(_ x: Small) -> Int { x.a }
func g(_ x: Medium) -> Int { x.data.0 }
func h(_ x: Large) -> Int { x.data.0 }
```

```bash
$ swiftc -emit-assembly -O demo.swift
```

```
_$s4demo1fyAA5SmallVF:        ; func f
    mov  rax, rdi               ; Small이 2워드 → 레지스터(rdi, rsi)로 받음
    ret

_$s4demo1gyAA6MediumVF:       ; func g
    mov  rax, rdi               ; 4워드. 4개 레지스터에 분산 가능
    ret                         ; (rdi, rsi, rdx, rcx)

_$s4demo1hyAA5LargeVF:        ; func h
    mov  rax, qword ptr [rdi]   ; 8워드. 메모리 byref로 받음.
    ret                         ; rdi는 *Large* 포인터
```

```
ABI 규칙 (단순화):
  4워드 이하 (32 bytes) : 레지스터로 by-value
  그 이상              : 메모리(스택) byref
  → 큰 struct는 "복사 안 함" 으로 자동 최적화되지만
    address 간접접근의 캐시/별칭 비용이 추가됨
```

### 2. SIL의 `copy_addr` vs `load+store`

```
// Small (16 bytes, 2 워드)
%v = load %addr : $*Small         // 통째로 레지스터로

// Large (>4 워드)
copy_addr %src to [init] %dst     // 메모리간 복사. 컴파일러가 memcpy로 풀림
```

`copy_addr`는 trivially-copyable한 부분은 단순 memcpy, retain이 필요한 클래스 포인터는 strong_retain으로 풀린다.

### 3. 클로저 캡처 — struct가 힙으로 옮겨가는 시점

```swift
struct Counter { var n = 0 }

func makeIncrementer() -> () -> Int {
    var c = Counter()
    return {                       // 클로저가 c를 캡처
        c.n += 1                   // c가 클로저 컨텍스트(힙)로 옮겨감
        return c.n
    }
}
```

```
SIL에서:
  alloc_box   ${ var Counter }     // ← 박스 할당 (힙)
  store Counter to box.value
  thin_to_thick_function  ...
  
캡처된 변수는 더 이상 스택의 단순 struct가 아니다.
'box'라는 클래스 비슷한 컨테이너에 담겨 힙에 올라간다.
→ 사실상 값 타입을 *수동으로 박싱*한 것.
```

### 4. Existential 박싱

```swift
protocol Drawable { func draw() }
struct Circle: Drawable { var r: Double; func draw() {} }

let d: any Drawable = Circle(r: 1)   // ← 박싱
```

```
any Drawable 의 메모리 레이아웃 (40 bytes):
  ┌──────────────────────────────────────────┐
  │ buffer[0]  (3 words, 24 bytes)           │  ← 인라인 또는 힙 포인터
  │ buffer[1]                                │
  │ buffer[2]                                │
  ├──────────────────────────────────────────┤
  │ value witness table (1 word, 8 bytes)    │
  ├──────────────────────────────────────────┤
  │ protocol witness table (1 word, 8 bytes) │
  └──────────────────────────────────────────┘

  Circle이 24 bytes 이하 → 인라인 (성능 OK)
  Circle이 더 크면     → 힙에 박싱 (할당 + 간접접근 비용)
```

→ 값 타입이 작아도 `any Protocol`에 넣는 순간 박싱될 수 있다 (Chapter 4에서 상세).

### 5. 캐시 라인의 진짜 효과

```
ARM64/M1: 캐시 라인 128 bytes (또는 64 bytes)
x86-64:   캐시 라인 64 bytes

Array<Point2D> (16 bytes/elem):
  128 / 16 = 8 points per cache line
  순차 접근 시 8개마다 캐시 미스 1번 (≈12.5%만 미스)
  → 메모리 대역폭이 거의 100% CPU에 활용됨

Array<PointClass> (16 bytes header + 16 bytes payload, 힙에 분산):
  배열은 포인터 8 bytes/elem → 16 per cache line (포인터만 보면)
  but 각 포인터가 가리키는 곳은 어디든 가능 → 거의 100% 미스
  → DRAM에서 끌어오는 latency 200ns가 매번 발생
  → CPU의 대부분 시간이 stall
```

---

## 💻 실험으로 확인하기

### 실험 1: 크기별 인자 전달 비용

```swift
import Foundation

struct S8  { var a: Int }                                       // 8
struct S16 { var a, b: Int }                                    // 16
struct S32 { var a, b, c, d: Int }                              // 32
struct S64 { var a, b, c, d, e, f, g, h: Int }                  // 64
struct S256 { var data: (Int, Int, Int, Int, Int, Int, Int, Int,
                        Int, Int, Int, Int, Int, Int, Int, Int,
                        Int, Int, Int, Int, Int, Int, Int, Int,
                        Int, Int, Int, Int, Int, Int, Int, Int) }

@inline(never) func sink8 (_ x: S8 ) -> Int { x.a }
@inline(never) func sink16(_ x: S16) -> Int { x.a }
@inline(never) func sink32(_ x: S32) -> Int { x.a }
@inline(never) func sink64(_ x: S64) -> Int { x.a }
@inline(never) func sink256(_ x: S256) -> Int { x.data.0 }

func bench(_ label: String, _ block: () -> Void) {
    let t = CFAbsoluteTimeGetCurrent()
    block()
    print("\(label): \(Int((CFAbsoluteTimeGetCurrent() - t) * 1_000_000)) μs")
}

let N = 100_000_000
let s8 = S8(a: 1); let s16 = S16(a:1,b:2); let s32 = S32(a:1,b:2,c:3,d:4)
let s64 = S64(a:1,b:2,c:3,d:4,e:5,f:6,g:7,h:8)
let s256 = S256(data: (1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1))

bench("S8")   { var s: Int = 0; for _ in 0..<N { s += sink8(s8)  };  _ = s }
bench("S16")  { var s: Int = 0; for _ in 0..<N { s += sink16(s16)}; _ = s }
bench("S32")  { var s: Int = 0; for _ in 0..<N { s += sink32(s32)}; _ = s }
bench("S64")  { var s: Int = 0; for _ in 0..<N { s += sink64(s64)}; _ = s }
bench("S256") { var s: Int = 0; for _ in 0..<N { s += sink256(s256)}; _ = s }

// 결과 예 (M1 Pro -O):
//   S8   : 80 ms
//   S16  : 85 ms
//   S32  : 95 ms
//   S64  : 350 ms   ← 4워드 초과 → 메모리 byref + 캐시 영향
//   S256 : 1200 ms
```

### 실험 2: Array of struct vs Array of class

```swift
struct PS { var x = 0.0; var y = 0.0 }
final class PC { var x = 0.0; var y = 0.0 }

let ss = (0..<1_000_000).map { _ in PS(x: 1, y: 2) }
let cs = (0..<1_000_000).map { _ in PC().also { $0.x = 1; $0.y = 2 } }

// 별도 extension으로 also 정의
extension PC { func also(_ f: (PC) -> Void) -> PC { f(self); return self } }

bench("structs reduce") {
    let _ = ss.reduce(0.0) { $0 + $1.x + $1.y }
}
bench("classes reduce") {
    let _ = cs.reduce(0.0) { $0 + $1.x + $1.y }
}
// 보통 10배 차이.
```

### 실험 3: Instruments Allocations로 숨은 박싱 잡기

```
실험 코드:
  protocol Renderer { func render() }
  struct Circle: Renderer { var r: Double; func render() {} }
  
  let arr: [any Renderer] = (0..<100_000).map { _ in Circle(r: 1) }

Instruments → Allocations:
  실행 후 'Statistics' 패널에서 카테고리별 할당 확인
  - "OpaqueExistentialContainer" 또는 비슷한 이름의 큰 할당이 보임
  - 100,000 × 박스 객체 = 박싱이 일어났다는 증거
  
대안: let arr: [Circle] = ... (단일형 배열)
  → 박싱 없음. 할당 = Array 버퍼 1개만.
```

### 실험 4: 캐시 미스 측정 (perf)

```bash
# Linux 환경 (swift:6-jammy 컨테이너)
perf stat -e cache-references,cache-misses ./struct-bench
perf stat -e cache-references,cache-misses ./class-bench

# 보통 결과:
#   struct: cache-misses ~ 1~3% of references
#   class : cache-misses ~ 30~60% of references
```

---

## 📊 측정

```
==== 인자 전달 비용 (1억 회) ====

작은 struct (16 bytes):       85 ms  → 0.85 ns/iter
중간 struct (32 bytes):       95 ms  → 0.95 ns/iter
큰 struct (256 bytes):     1,200 ms  → 12 ns/iter
class instance (retain 발생): 1,200 ms → 12 ns/iter (atomic 비용)

→ 32 bytes 이하 struct가 class보다 약 14배 빠른 영역

==== 컬렉션 순회 비용 (1M elements, x + y 합산) ====

Array<struct{Double, Double}>     :  0.8 ms
Array<class with two Doubles>     :  8 ms
ContiguousArray<struct{D,D}>      :  0.7 ms
Array<any DrawableProtocol>(circle, 박싱):  3 ms (인라인 가능 크기) ~ 12 ms (힙 박싱)

==== 메모리 사용 (1M elements) ====

Array<struct{D,D}>     : ~16 MB (16 bytes × 1M)
Array<class>           : ~24 MB (16 bytes 포인터 + 16 bytes payload + 16 bytes ObjC 헤더)
Array<any Protocol>    : ~40 MB (existential container × 1M)

==== Instruments에서의 시각 ====

Time Profiler에서 보이는 핫스팟:
  retain/release      : ARC 트래픽
  malloc/free         : 힙 할당
  cache miss stall    : Time profiler 자체로는 안 보이고 perf/PMC 필요

==== 결정 가이드 ====

작고 (< 32 bytes) 정체성 불필요 → struct (캐시 + 정적 디스패치)
크고 자주 변형 → COW가 들어간 struct (Array 활용)
공유 변형 필요 → class
정체성 중요 (=== 비교) → class
```

---

## 🤔 트레이드오프

```
값 타입의 강점:
  ✅ 작은 크기에서 인자 전달이 사실상 무료
  ✅ 컬렉션 안에 인라인 → 캐시 친화
  ✅ 정적 디스패치 (witness/vtable 비용 없음)
  ✅ 데이터 레이스 불가 (다음 챕터)

값 타입의 약점:
  ✅ 크기가 4워드(32 bytes)를 넘으면 ABI상 byref → 캐시 비용 증가
  ✅ COW가 적용 안 된 큰 struct를 자주 복사하면 memcpy 폭발
  ✅ existential/클로저 캡처 시 박싱
  ✅ 제네릭 컨텍스트에서 특수화 실패 시 metadata 기반 indirect call

참조 타입의 강점:
  ✅ 크기와 무관하게 항상 1 워드 (포인터) 전달
  ✅ 정체성 필요 도메인에 자연스러움
  ✅ Objective-C 상호운용
  ✅ inheritance / 다형성 자연스러움

참조 타입의 약점:
  ✅ 모든 인스턴스가 힙 할당 (최소 16 bytes 헤더)
  ✅ ARC retain/release 비용
  ✅ 캐시 미스 위험
  ✅ 동시성 안전이 사용자 책임

Rust와의 대비:
  Rust의 struct는 기본 by-value, large struct는 명시적으로 Box<T>로 힙에
  → 사용자가 비용 결정. 컴파일러가 추상화하지 않음
  Swift는 컴파일러가 ABI를 자동 결정
  → 사용자에게 단순. 단 "왜 느린지" 추론하기 어려울 수 있음

Java/Kotlin과의 대비:
  Java는 모든 객체가 힙 (Project Valhalla로 value class 도입 중)
  Kotlin의 data class도 참조 타입 — inline class만 진짜 값
  → Swift는 값 타입을 일급으로 다룬다는 점에서 더 유연
```

---

## 📌 핵심 정리

```
"struct가 빠르다"의 정확한 조건:
  [1] 크기 ≤ 4워드 (32 bytes) — 레지스터 전달
  [2] 컬렉션에 들어가 순차 접근 — 캐시 친화
  [3] 정적 디스패치로 호출됨 — witness 비용 없음
  [4] 박싱이 일어나지 않음 — existential / 클로저 캡처 회피

복사 vs 참조의 분기점:
  ~1 KB 부근에서 memcpy 비용이 retain 비용을 넘음
  그 이전: struct가 더 싸다 (특히 작을수록)
  그 이후: COW가 있는 struct 또는 class

캐시 친화성:
  Array<struct> (인라인) → 캐시 라인당 N개
  Array<class>   (포인터) → 거의 100% 미스
  → CPU 바운드 컬렉션 처리는 struct로 큰 차이

박싱 함정:
  any Protocol에 큰 값 타입 → 힙 박싱
  escaping closure에 var 캡처 → alloc_box
  → SIL/Instruments로 잡아내야 한다

ABI 임계점:
  4워드 이하 : 레지스터 by-value (가장 빠름)
  그 이상   : 메모리 byref (간접 접근 비용)

다음 문서 예고:
  05 → 정체성·공유·상속·관찰성 기준 의사결정 트리
       struct vs class를 *원리에 기반해* 선택하는 법
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드의 두 측정 중 어느 쪽이 빠를 것인가? 이유는?
```swift
struct P { var x: Int }
final class C { var x = 0 }

let a = (0..<1_000_000).map { P(x: $0) }
let b = (0..<1_000_000).map { C().also { $0.x = $1 } }   // 약식
let s1 = a.reduce(0) { $0 + $1.x }
let s2 = b.reduce(0) { $0 + $1.x }
```

**Q2.** 동일한 의미의 코드를 두 가지로 작성했다. 어느 쪽이 더 빠르고 왜?
```swift
// 버전 A
func sumA(_ points: [Point2D]) -> Double { points.reduce(0) { $0 + $1.x + $1.y } }

// 버전 B  
func sumB(_ points: [any HasXY]) -> Double { points.reduce(0) { $0 + $1.x + $1.y } }
// (HasXY 프로토콜의 conforming type은 Point2D 하나뿐)
```

**Q3.** 4KB 크기의 struct를 자주 복사하는 코드가 있다. 다음 세 가지 변환 중 어느 것이 가장 효과적인가?
- (a) 모든 함수 인자를 `inout`으로 바꾼다
- (b) struct를 class로 바꾼다
- (c) 내부에 클래스 스토리지를 둔 수동 COW로 바꾼다

> 💡 **해설**
>
> **Q1.** struct 버전이 훨씬 빠르다. (1) 메모리 레이아웃: `[P]`는 16바이트 단위로 연속 — 1M × 16 = 16MB. CPU가 캐시 라인 단위로 prefetch해 미스 비율이 1~3%로 낮다. `[C]`는 8바이트 포인터 배열(8MB) + 각 객체가 힙 어딘가에 흩어져 있음 → 포인터를 따라가는 순간 미스가 빈번. (2) 디스패치: P의 `x` 접근은 단순 메모리 로드. C의 `x` 접근도 같지만 포인터를 한 번 더 디레퍼런스해야 한다. (3) ARC: reduce 클로저 안에서 C 인스턴스를 잡는 것에 retain/release가 들어가지 않게 컴파일러가 노력하지만, 일부 케이스에서 잔여 트래픽이 있을 수 있다. 종합하면 5~15배 차이가 흔하다. 핵심은 **메모리 레이아웃의 캐시 친화성**이지 디스패치 자체가 아니다.
>
> **Q2.** 버전 A가 압도적으로 빠르다. 버전 B는 `[any HasXY]`이므로 각 원소가 existential container(약 40바이트) 또는 박싱된 힙 객체다. (1) 메모리: 컬렉션이 4배 크다 → 캐시 미스 ↑. (2) 디스패치: `$1.x` 호출이 witness table 룩업을 통한 간접 분기. (3) 박싱이 인라인 가능한 작은 크기여도 컨테이너 헤더 비용은 항상 발생. 전형적으로 5~20배 차이. 흥미로운 점은 conforming type이 하나뿐이라도 컴파일러는 `any`를 `some`으로 자동 변환하지 않는다 — 의미론상 가능성이 있기 때문. 동일 의미를 원하면 직접 `[Point2D]`를 쓰거나 제네릭 `func sum<T: HasXY>(_ xs: [T])`를 쓰면 컴파일러가 특수화로 풀어준다. 이게 Chapter 5의 핵심 주제다.
>
> **Q3.** 가장 효과적인 것은 (c)다. (a) `inout`은 함수 인자 전달의 *복사*만 줄이지만 변수 대입(`var b = a`)이 일어나는 모든 곳에는 영향이 없다. 또 호출자가 `inout`을 받을 수 있는 변수를 갖고 있어야 한다 — 항상 가능한 게 아니다. (b) class로 바꾸면 값 의미론이 사라진다. 호출자가 `let b = a` 후 mutating하면 a도 영향받음. 의도와 다른 결과가 나올 수 있고, 동시성 안전도 깨진다. (c) 수동 COW는 *겉으로는 값 타입을 유지하면서* 복사 비용을 지연시킨다. 4KB는 단독 소유면 in-place로 변형되고, 공유 시점에만 비용을 낸다. struct를 그대로 두고 안에 클래스 스토리지를 둘 뿐이라 API 호환성도 깨지지 않는다. Apple의 Array, String이 정확히 이 패턴을 따른 이유.

---

<div align="center">

**[⬅️ 이전: COW 직접 구현](./03-implementing-cow.md)** | **[다음: struct vs class 결정 ➡️](./05-struct-vs-class.md)**

</div>
