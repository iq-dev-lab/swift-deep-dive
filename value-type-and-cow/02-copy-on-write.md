# Copy-on-Write — Array가 복사돼도 빠른 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Array`/`String`/`Dictionary`는 어떻게 값 의미론을 *지키면서* 복사 비용을 회피하는가?
- "쓰기 시점에만 복사" — 정확히 어떤 SIL 인스트럭션 시퀀스로 구현되는가?
- `isKnownUniquelyReferenced` 호출은 무엇을 보는가? 왜 그게 안전 판정의 핵심인가?
- COW는 왜 *값 타입에만* 쓰이는가? 클래스에 적용할 수는 없는가?
- COW가 깨지는 시나리오는 무엇인가? — 의도치 않은 복사를 만드는 코드 패턴

---

## 🔍 왜 이게 존재하는가

### 문제: 값 의미론과 성능을 동시에 잡고 싶다

```swift
// 우리가 원하는 것: 값 의미론의 안전 + 참조 의미론의 성능
var a = Array(repeating: 0, count: 1_000_000)
var b = a            // [요구1] b가 a와 독립이어야 한다 (값 의미론)
                     // [요구2] 그러나 이 줄에서 100만 원소를 복사하면 망한다
b[0] = 99            // [요구3] 이 시점에서 a는 영향받지 않아야 한다
```

```
세 요구를 모두 만족하는 방법:
  [방법 A] 매번 전체 복사 → 안전하지만 느림 (100만 원소가 매번 memcpy)
  [방법 B] 항상 공유      → 빠르지만 값 의미론 깨짐 (참조 타입)
  [방법 C] 공유하다가 쓸 때만 복사 → 안전 + 빠름 = COW

COW의 핵심 통찰:
  "여러 변수가 같은 데이터를 *읽기만* 한다면 공유해도 관찰적으로 동일하다.
   *쓰기*가 일어나는 그 변수만 자기 사본을 만들면 된다."

  → 99%의 경우 데이터는 그냥 읽혀진다 (반복, 비교, 출력 ...)
  → 쓰기는 드물고, 쓸 때만 비용을 낸다 (lazy copy)
  → 평균적으로 거의 무료
```

### Swift 표준 라이브러리에서 COW를 쓰는 타입

```
COW가 적용된 값 타입:
  Array<T>              — 가변 배열
  String                — UTF-8 버퍼
  Dictionary<K, V>      — 해시 테이블
  Set<T>                — 해시 셋
  Data                  — 바이트 버퍼
  ContiguousArray<T>    — 더 빠른 Array (Foundation 의존 없음)
  Substring             — String의 슬라이스 (원본 버퍼 공유)
  AttributedString      — 속성 + 텍스트

COW가 적용 안 된 값 타입 (의도적):
  작은 struct들 (Point, CGRect, ...) — 복사가 이미 충분히 싸다
  enum                              — 보통 작음
  단순 tuple                          — 인라인
```

---

## 😱 잘못된 이해

### Before: "var b = a" 시점에 Array가 통째로 복사된다

```swift
// ❌ 잘못된 이해
var huge = Array(repeating: 0, count: 100_000_000)
var copy = huge   // "여기서 100M 원소가 복사된다" → 100MB memcpy

// ✅ 실제:
// 이 줄은 24바이트(Array 헤더)만 복사하고 retain 한 번.
// 진짜 100M 복사는 다음 중 하나가 일어날 때:
//   copy[0] = 1              ← 첫 쓰기 시점
//   copy.append(0)           ← 첫 쓰기 시점
//   copy.removeAll()         ← 첫 쓰기 시점
// 그리고 그것도 isKnownUniquelyReferenced(buffer) == false일 때만.
```

### Before: "let으로 받으면 COW가 안 일어난다"

```swift
// ❌ 잘못된 이해
let arr = someArray   // "let이라 변경 없으니 복사 영영 안 일어남"

// ✅ 실제:
// let은 *이 변수에 대한 재할당과 mutating*만 막는다.
// 다른 변수가 원본을 변경하는 것을 막지는 않는다.
//
// 다만 let arr 이후 arr를 mutating하지 않는 한 arr 입장에서 복사 트리거는 없다.
// 핵심은 "arr 자신을 mutating할 때만 isKnownUniquelyReferenced를 본다".
```

### Before: "Array(arr)로 명시 복사하면 항상 deep copy"

```swift
// ❌ 잘못된 이해
let copy = Array(arr)  // "이건 명시적이니 무조건 전체 복사"

// ✅ 실제:
// Array(_:Sequence)는 일반적인 sequence를 받는 이니셜라이저.
// arr가 Array<T>면 컴파일러는 단순 대입과 동일하게 처리 — 여전히 버퍼 공유.
// 진짜 강제 deep copy가 필요하면:
//   var forced = arr; forced.reserveCapacity(arr.count + 1); forced.removeLast()
//   또는 ContiguousArray로 변환 → 새 버퍼
//   또는 arr + [] / arr.map { $0 } 같은 패턴
//
// 보통은 deep copy를 *강제할 필요가 없다* — COW가 알아서 한다.
```

---

## ✨ 올바른 이해와 패턴

### After: COW의 메커니즘 한 줄 요약

```
COW = (변경 시도 시) refCount > 1 이면 새 버퍼로 분리, 1이면 그대로 변형

  매번 mutating 메서드의 시작에:
    if !isKnownUniquelyReferenced(&buffer) {
        buffer = buffer.copy()   // 새 버퍼 할당 + 데이터 memcpy + 카운트 1
    }
    // 이제 buffer는 내 것 → 마음대로 변형
```

### After: 4가지 시나리오의 복사 발동 여부

```swift
var a = [1, 2, 3]
let b = a       // [시나리오 A] 대입 — 헤더 복사 + retain. 버퍼 공유. 카운트 2

a[0] = 99       // [시나리오 B] *공유 중* mutating
                //   → isKnownUniquelyReferenced(&buffer) = false (카운트 2)
                //   → a는 새 버퍼 할당, b는 옛 버퍼 그대로
                //   → 이제 카운트 [a:1, b:1]
print(b[0])     // 1 — b는 영향 없음

// ───
var c = [1, 2, 3]
c[0] = 99       // [시나리오 C] 단독 변수 mutating
                //   → c는 유일 소유자. isKnownUniquelyReferenced = true
                //   → 버퍼 재사용. 새 할당 없음 (in-place 변형)

// ───
func process(_ arr: inout [Int]) {
    arr.append(99)  // [시나리오 D] inout 파라미터 — 원본 변수의 별칭
                    //   → 원본이 단독이면 in-place
                    //   → 다른 변수가 잡고 있으면 새 버퍼 (호출 시 exclusive access 보장)
}
```

### After: in-place 보장을 위한 패턴

```swift
// 안티 패턴: 의도치 않은 공유로 매번 COW 트리거
var src = [Int](repeating: 0, count: 1_000_000)
let backup = src        // ← 이게 살아 있으면 src.append이 계속 새 버퍼 할당

for i in 0..<1000 {
    src.append(i)       // 첫 append만 복사, 이후는 in-place
                        // 그러나 backup이 살아있는 동안은 매번 복사
}
// 해결: backup 스코프를 짧게 유지, 또는 아예 두지 않음

// 권장 패턴: var를 단독 소유자로 유지 → in-place 100%
var arr = [Int]()
arr.reserveCapacity(1000)   // capacity 미리 잡기 — 재할당 0회
for i in 0..<1000 { arr.append(i) }
```

---

## 🔬 내부 동작 원리

### 1. Array의 내부 구조 (간략화)

```swift
// 표준 라이브러리의 실제 구현 (apple/swift, 단순화)
public struct Array<Element> {
    // 단 하나의 저장 프로퍼티 — 힙 버퍼를 가리키는 클래스 참조
    @usableFromInline
    internal var _buffer: _ArrayBuffer<Element>
}

@_fixed_layout
public struct _ArrayBuffer<Element> {
    internal var _storage: _ArrayBuffer<Element>.Storage   // class 참조
}

internal class _ContiguousArrayStorage<Element>
    : _ContiguousArrayStorageBase {
    // 헤더 (count, capacity)
    // 그 뒤에 가변 길이 Element 영역 (tail-allocated)
}
```

```
ASCII 메모리 다이어그램

  스택                          힙
  ┌──────────────────┐          ┌───────────────────────────────┐
  │ var a: Array     │          │ _ContiguousArrayStorage       │
  │  ┌──────────┐    │          │ ┌─────────────────────────┐   │
  │  │ _buffer ─┼────┼─────────►│ │ isa  (8 byte)           │   │
  │  └──────────┘    │          │ │ refCount (8 byte)       │   │
  └──────────────────┘          │ │ count = 3               │   │
                                │ │ capacity = 4            │   │
                                │ ├─────────────────────────┤   │
                                │ │ elements [0]=1          │   │
                                │ │ elements [1]=2          │   │
                                │ │ elements [2]=3          │   │
                                │ │ elements [3]=?? (예약)   │   │
                                │ └─────────────────────────┘   │
                                └───────────────────────────────┘

  Array struct 자체는 16바이트 안팎 (포인터 + 일부 메타).
  실제 데이터는 *클래스 인스턴스(스토리지)* 안의 tail-allocated 영역.
  → "값 타입이 안에 참조 타입을 한 개 품고 있다"는 게 COW의 본질 구조.
```

### 2. mutating 메서드의 진짜 코드

```swift
// 단순화된 의사 코드
extension Array {
    public mutating func append(_ newElement: Element) {
        _makeUniqueAndReserveCapacityIfNotUnique()
        if _slowPath(_buffer.capacity == _buffer.count) {
            _buffer = _buffer.copy(newCapacity: _growBufferCapacity())
        }
        _buffer[_buffer.count] = newElement
        _buffer.count += 1
    }
    
    @inlinable
    internal mutating func _makeUniqueAndReserveCapacityIfNotUnique() {
        if !isKnownUniquelyReferenced(&_buffer._storage) {
            _buffer = _buffer.copy()    // ← COW 분기
        }
    }
}
```

핵심 호출: **`isKnownUniquelyReferenced(&_buffer._storage)`**

### 3. `isKnownUniquelyReferenced`의 실체

```
Builtin이다 (컴파일러 인트린식).
의미: "이 클래스 참조가 *현재* 유일한 강한 참조인가?"

내부적으로 수행하는 것:
  1) 객체의 strong refCount를 atomic load
  2) 값이 1이면 true, 그 외 false
  3) (weak/unowned는 계산에서 빠짐 — 단지 strong 비교)

비용:
  ~ 5ns (atomic load 1회. 캐시에 있으면 더 빠름)

왜 정확한가:
  Swift는 ARC. 다른 변수가 같은 버퍼를 가리키면 retain되어 카운트 ≥ 2.
  나만 가리키면 카운트 == 1.
  → 카운트가 정확히 "공유 여부"의 답.

함정:
  멀티스레드에서 호출 시 다른 스레드가 retain/release 중일 수 있다.
  그러나 Swift의 exclusive access 규칙이 inout/mutating의 동시 접근을 차단하므로
  실제로 race가 일어나지 않는다.
```

### 4. SIL로 보는 COW 분기

```swift
func demo() {
    var a = [1, 2, 3]
    var b = a       // 공유
    b.append(4)     // ← 여기 SIL을 보자
}
```

```
$ swiftc -emit-sil -O demo.swift | swift demangle

// b.append(4) 부분의 핵심 SIL:
%cow_check = builtin "isUnique"<...>(%storage_ptr)
                                       : $Builtin.Int1
cond_br %cow_check, bb_unique, bb_shared

bb_shared:                            // 다른 변수가 잡고 있음
  %new_storage = function_ref @swift_allocObject
  %copied = apply %copyBuffer(%old_storage, %new_storage)
  store %copied to %_buffer
  br bb_continue

bb_unique:                            // 나만 가리킴
  br bb_continue                      // 그대로 진행

bb_continue:
  // 실제 append (메모리 in-place 쓰기)
  %elem_ptr = ...
  store %4 to %elem_ptr
  ...
```

위는 단순화이지만 *분기의 골격*은 정확하다. `Builtin.isUnique`가 `isKnownUniquelyReferenced`의 SIL 대응.

### 5. 왜 클래스에는 COW를 못 쓰나

```
값 타입에는 항상 "현재 변수가 자신을 소유하는 유일자"라는 개념이 의미 있다 — 대입이 곧 복사.
참조 타입에는 그 개념이 없다 — 대입은 공유이고, 인스턴스가 곧 정체성.

만약 클래스에 COW를 흉내내려 하면:
  let a = Foo()
  let b = a
  b.value = 99   // 여기서 b만의 사본을 만든다?
                 // 그럼 a === b 였던 정체성이 깨진다 — 참조 타입의 의미 위반

값 타입이 안에 *내부적으로* 클래스(스토리지)를 두고 COW 하는 패턴이
바로 우리가 보는 Array/String/Dictionary의 구조. 다음 문서에서 직접 구현한다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 공유 카운트 확인

```swift
import Swift

var a = [1, 2, 3]
print(isKnownUniquelyReferenced(&a))   // 일반적으로 true

var b = a
// isKnownUniquelyReferenced는 &가 필요해서 a, b에 직접 못 부른다 (var 자체 검사 X)
// 그러나 실험 가능: append 시 새 버퍼가 생기는지 본다

let addr1 = a.withUnsafeBufferPointer { $0.baseAddress }
b.append(4)
let addr2 = a.withUnsafeBufferPointer { $0.baseAddress }
print(addr1 == addr2)   // true — a의 버퍼는 변함 없음

let addrB = b.withUnsafeBufferPointer { $0.baseAddress }
print(addr1 == addrB)   // false — b만 새 버퍼로 분리됨
```

### 실험 2: capacity가 충분할 때의 in-place

```swift
var arr = [Int]()
arr.reserveCapacity(1000)
let initialAddr = arr.withUnsafeBufferPointer { $0.baseAddress }
for i in 0..<1000 {
    arr.append(i)
}
let finalAddr = arr.withUnsafeBufferPointer { $0.baseAddress }
print(initialAddr == finalAddr)   // true — 단 한 번도 새 버퍼 없음
```

### 실험 3: 의도치 않은 공유 시뮬레이션

```swift
import Foundation

func benchmark(_ label: String, _ block: () -> Void) {
    let start = CFAbsoluteTimeGetCurrent()
    block()
    let dt = CFAbsoluteTimeGetCurrent() - start
    print("\(label): \(Int(dt * 1000))ms")
}

let N = 100_000

benchmark("no sharing") {
    var arr = [Int]()
    for i in 0..<N { arr.append(i) }
}

benchmark("backup held") {
    var arr = [Int]()
    var snapshots: [[Int]] = []         // ← 매 append마다 snapshot 보관
    for i in 0..<N {
        arr.append(i)
        snapshots.append(arr)           // ← 공유 발생
    }
}

// 결과 예: no sharing 5ms vs backup held 수 초.
// snapshots에 저장하는 순간 다음 append마다 새 버퍼 할당.
```

### 실험 4: String도 같은 메커니즘

```swift
var s = String(repeating: "x", count: 1_000_000)
let t = s   // 버퍼 공유
// s.append("y")는 두 번째 호출부터 t와 분리 — 첫 변형 시 새 버퍼

// String은 더 복잡 — 작은 문자열(15바이트 이하)은 인라인 저장 (small string)
let small = "hi"   // 힙 버퍼 없음. struct 안에 인라인.
```

---

## 📊 측정

```
COW의 비용 분해 (M1 Pro, -O)

isKnownUniquelyReferenced 호출 자체:
  ~ 5 ns (atomic load + 비교)

대입 (`let b = a`)의 Array<Int> 비용:
  헤더 16~24 바이트 복사: 1 ns
  strong_retain        : 12 ns
  total                : ~13 ns
  → 데이터 크기와 무관 — O(1)

첫 mutating의 비용 (공유 상태):
  isKnownUniquelyReferenced false 판정: 5 ns
  새 버퍼 할당 (1M 원소, 8MB):       1 ms 이상 (memcpy 지배)
  + 실제 mutating 연산

연속 mutating (단독 상태):
  isKnownUniquelyReferenced true 판정: 5 ns
  + in-place 쓰기                    : ~1 ns
  → 거의 무료

벤치마크: 1M append, capacity 미리 잡음
  in-place           : 4 ms
  매 append마다 공유   : ~수 초 (1000배 이상 느림)

실용 함의:
  reserveCapacity로 capacity 확보
  중간 결과를 다른 변수에 저장하지 않기
  inout 인자 사용으로 in-place 강제
```

---

## 🤔 트레이드오프

```
COW의 장점:
  ✅ 값 의미론 유지 + 대입 비용 O(1)
  ✅ 읽기 전용 사용 패턴에서 거의 무료
  ✅ 사용자에게는 투명 — 자동으로 적용됨

COW의 단점:
  ❌ atomic refCount 연산 비용 (mutating마다)
  ❌ 멀티스레드 read도 retain/release 트래픽 발생 (다음 다음 문서)
  ❌ "정말 in-place인가"가 코드만 보고 즉시 명백하지 않음
  ❌ 의도치 않은 공유로 성능 절벽 발생 가능

대안과의 비교:
  Persistent Data Structures (Clojure, Immutable.js):
    구조 공유 + 부분 트리만 재할당 → log(N) 변형 비용
    Swift COW는 O(N)이지만 *공유 시에만*. 평균은 O(1)에 가까움
  
  Move Semantics (Rust, C++):
    소유권 이동 — 컴파일 타임에 유일성 보장. 카운트 불필요.
    더 빠르지만 사용자가 빌림 규칙을 지켜야 함.
  
  Pure Reference (Kotlin, Java):
    공유 by default — 카운트 0. 가장 빠름.
    동시성 안전은 사용자 책임.

언제 COW가 깨지나:
  많은 변수가 동시에 살아있는 스냅샷 패턴
  멀티스레드 read에서 false sharing 비슷한 패턴
  → ContiguousArray 또는 UnsafeBufferPointer로 우회 가능
```

---

## 📌 핵심 정리

```
COW의 한 줄 정의:
  "공유하다가 mutating 시점에 카운트>1이면 새 버퍼로 분리"

핵심 함수:
  isKnownUniquelyReferenced(&ref) → Bool (atomic refCount 비교)

값 타입과 참조 타입의 결합:
  바깥은 struct (값 의미론)
  안은 class 한 개 (refCount 가짐)
  → struct가 *내부적으로* class를 활용해 비용 지연

발동 시점:
  mutating 메서드 진입 시 매번 한 번 체크
  대입 시점이 아님 (대입은 항상 헤더만 복사 + retain)

성능 모델:
  대입       : O(1) — 헤더 복사 + retain
  단독 변형   : O(1) — in-place
  공유 후 변형: O(N) — 새 버퍼 할당 + memcpy

함정 회피:
  reserveCapacity로 reallocation 최소화
  중간 스냅샷 변수 피하기
  inout 인자로 단독 소유 강제
  ContiguousArray로 Foundation 오버헤드 제거

다음 문서 예고:
  03 → isKnownUniquelyReferenced로 *내가 직접* COW 타입 만들기
       — 내부 클래스 스토리지 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드에서 `inner.append`가 새 버퍼를 할당하는가, in-place로 동작하는가?
```swift
struct Outer { var inner: [Int] = [] }
var o = Outer()
o.inner.append(1)
o.inner.append(2)
```

**Q2.** Swift 표준 라이브러리는 왜 `Set`과 `Dictionary`에도 COW를 적용했는가? "구조 공유 트리(persistent data structure)"가 더 효율적이지 않은가?

**Q3.** 다음 두 패턴 중 어느 쪽이 더 빠른가, 그리고 그 이유는?
```swift
// 패턴 A
var arr = [Int]()
for i in 0..<1_000_000 { arr.append(i) }

// 패턴 B
var arr = Array<Int>(); arr.reserveCapacity(1_000_000)
for i in 0..<1_000_000 { arr.append(i) }
```

> 💡 **해설**
>
> **Q1.** in-place로 동작한다. `o.inner.append(1)` 시점에 `o` 자체는 단독 소유자이고, `o.inner` 또한 단독 버퍼 소유자다. `isKnownUniquelyReferenced`가 true이므로 새 버퍼 할당 없이 in-place. 다만 capacity가 0에서 시작하므로 첫 append는 *capacity 부족*으로 새 버퍼를 한 번 할당한다(그 후 doubling 전략으로 점진적 확장). 이건 COW와 무관한 grow 비용이다. 핵심: `Outer`가 값 타입이고 단독이므로 내부 Array의 mutation이 안전하게 in-place로 풀린다. 만약 `let backup = o`가 위에 있었다면 `inner.append` 시점에 카운트 ≥ 2가 되어 매번 새 버퍼를 할당했을 것이다.
>
> **Q2.** 두 가지 이유다. (1) **단순함과 일관성**: Array, String, Dictionary, Set이 모두 같은 모델을 따르면 사용자가 한 가지 멘탈 모델만 익히면 된다 — "값 의미론이고 mutating 시 사본". 구조 공유 트리는 (HAMT, RBTree 등) 구현이 복잡하고 캐시 친화성이 떨어진다. (2) **일반적 사용 패턴에 최적**: 실측해보면 대부분의 dictionary는 만들고 한참 채운 뒤 거의 변경 없이 읽기만 한다. 이 경우 COW의 분할 비용은 거의 발생하지 않는다. 반면 구조 공유 트리는 모든 조회/변경이 O(log N) 트리 워크라 작은 상수가 크다. Clojure처럼 *지속성*이 핵심 의미론인 언어는 트리를 쓰고, Swift처럼 *변형*이 일상인 언어는 평탄한 버퍼 + COW가 더 실용적이다. 단, 매우 큰 컬렉션에서 빈번한 partial mutation이 있다면 HAMT 기반의 외부 라이브러리(swift-collections의 `TreeDictionary`)가 유리하다.
>
> **Q3.** 패턴 B가 더 빠르다. 그러나 *COW 때문이 아니라* Array의 capacity grow 정책 때문이다. 패턴 A는 capacity가 0부터 시작해 매번 부족할 때마다 2배로 늘린다(amortized O(1)). 즉 1, 2, 4, 8, ..., 1M까지 약 20번의 reallocation + memcpy가 일어난다. 각 재할당은 모든 기존 원소를 새 버퍼로 옮긴다. 총 작업량은 합산해 약 2M 원소 이동. 패턴 B는 처음에 한 번 1M 슬롯을 잡고 끝까지 in-place — 재할당 0회. 측정해보면 보통 3~5배 차이. COW 측면에서 두 패턴 모두 단독 소유자라 새 버퍼 할당은 없다. 만약 변수를 외부에 노출했다면 패턴 B는 "처음 1회 새 버퍼 + 이후 in-place", 패턴 A는 "매 재할당마다 COW 트리거 가능"이 되어 차이가 더 벌어졌을 것이다. 결론: *capacity는 미리 잡아라.*

---

<div align="center">

**[⬅️ 이전: 값 의미론](./01-value-semantics.md)** | **[다음: COW 직접 구현 ➡️](./03-implementing-cow.md)**

</div>
