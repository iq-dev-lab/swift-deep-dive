# 클로저 — 캡처 컨텍스트는 언제 힙으로 떠나는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 클로저는 메모리에서 정확히 무엇인가? "함수 포인터 + 컨텍스트"의 정확한 모양은?
- 캡처된 변수는 언제 스택에 남고, 언제 힙으로 박싱되는가?
- `@escaping`과 비-escaping 클로저의 ABI 차이는 무엇인가?
- 클로저가 클래스 참조를 캡처할 때 ARC는 어떻게 동작하는가? `[weak self]`는 어떤 변환을 일으키는가?
- 두 클로저가 같은 캡처 변수를 공유한다면 그 변수는 어디에 사는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "함수 + 자유 변수"를 일급 시민으로 표현하기

```swift
func makeCounter() -> () -> Int {
    var count = 0
    return {
        count += 1   // count는 makeCounter의 지역 변수인데, 어떻게 살아남나?
        return count
    }
}

let counter = makeCounter()
counter()  // 1
counter()  // 2
```

`count`는 `makeCounter`의 지역 변수이므로 함수 종료와 함께 스택에서 사라져야 한다. 그런데 반환된 클로저가 그것을 계속 읽고 쓴다. 이게 가능하려면 `count`는 **클로저의 수명만큼 살아남는 어딘가**에 있어야 한다. C에서는 불가능한 마법이고, JavaScript/Swift/Kotlin에서는 클로저의 **컨텍스트 객체**가 답을 제공한다.

```
요구사항:
  [1] 함수 본문을 값으로 다룰 수 있어야 함 (일급 함수)
  [2] 자유 변수를 캡처해 함수 수명만큼 보존해야 함
  [3] 캡처가 없거나 짧으면 힙 할당 비용을 안 내야 함
  [4] 캡처가 mutable이면 외부와 동기화되어야 함 (같은 메모리 공유)

해법:
  클로저 = (함수 포인터, 컨텍스트 포인터)의 페어
  컨텍스트 = 캡처된 변수들을 묶은 객체
  비-escaping이면 컨텍스트도 스택에 → 0 할당
  escaping이면 컨텍스트가 힙에 → 함수 종료 후에도 살아남음
```

---

## 😱 잘못된 이해

### Before: 클로저는 곧 람다, 비용이 없다

```swift
// ❌ "클로저는 인라인되어 비용이 0"
arr.map { $0 * 2 }

// ✅ 실제:
// 비-escaping이면 컴파일러가 종종 인라인 → 비용 거의 0
// escaping이면 컨텍스트 힙 할당 + ARC 트래픽 + 간접 호출
// 단순한 map조차 클로저가 클래스를 캡처하면 retain이 들어감
```

### Before: 캡처는 그냥 "변수 복사"다

```swift
// ❌ "캡처는 클로저 만들 때 변수 값을 스냅샷한다"
var x = 0
let f = { print(x) }
x = 10
f()    // 0? 10?

// ✅ 실제:
// 캡처는 변수의 *저장소(slot)*에 대한 참조
// f()는 10을 출력한다 — x와 같은 저장소를 가리키기 때문
// 값 스냅샷을 원하면 명시적 capture list 필요: [x]
```

### Before: `[weak self]`는 단순히 누수 방지 부적

```swift
// ❌ "self가 클래스니까 weak 붙이면 안전하다"
network.fetch { [weak self] data in
    self?.update(data)
}

// ✅ 실제:
// [weak self]는 *캡처 컨텍스트의 self 슬롯을 weak 참조로 변경*하는 지시
// → 클로저가 살아 있어도 self의 retain count를 늘리지 않음
// → 클로저 본문 안에서 self는 Optional이 됨
// → 클로저가 객체보다 오래 살 수 있을 때만 의미가 있음 (escaping)
// 비-escaping 클로저에서 [weak self]는 거의 의미 없음
```

---

## ✨ 올바른 이해와 패턴

### After: 클로저는 (함수 포인터, 컨텍스트 포인터) 페어

Swift 함수 타입의 ABI 표현은 다음과 같다.

```
() -> Void  의 메모리 레이아웃 (2워드 = 16바이트):

  ┌─────────────────────┬─────────────────────┐
  │ 함수 포인터 (8B)     │ 컨텍스트 포인터 (8B) │
  └─────────────────────┴─────────────────────┘

  함수 포인터 = 클로저 본문이 컴파일된 thunk 함수의 주소
  컨텍스트 포인터 = 캡처된 변수들을 담은 힙 객체 (또는 nil)
```

호출 시점에는 함수 포인터를 호출하면서 컨텍스트 포인터를 마지막 인자로 넘긴다(자동).

### After: 캡처 컨텍스트의 정체

```swift
func makeCounter() -> () -> Int {
    var count = 0
    return {
        count += 1
        return count
    }
}
```

컴파일러는 다음과 비슷한 변환을 한다.

```swift
// 의사 코드
class CounterContext {
    var count: Int = 0
}

func makeCounter() -> () -> Int {
    let ctx = CounterContext()   // ← 힙 할당
    func thunk(_ ctx: CounterContext) -> Int {
        ctx.count += 1
        return ctx.count
    }
    return Closure(fn: thunk, ctx: ctx)
}
```

`count`가 힙의 `CounterContext` 객체로 옮겨가고, 클로저는 그 객체를 강하게 참조한다. `makeCounter`가 종료되어도 `ctx`는 클로저가 살아 있는 한 살아남는다.

### After: 캡처는 값 복사가 아니라 슬롯 공유

```swift
var x = 0
let f = { print(x) }
x = 10
f()   // 10

// 이유:
// x가 클로저에 캡처되는 순간 x는 *힙(또는 box)에 escape*됨
// 함수 바깥의 x도 같은 slot을 가리키게 됨
// f 안의 x도 같은 slot을 가리킴
// → 둘이 같은 메모리 공유 → 변경이 보임

// 값 스냅샷을 원하면
let g = { [x] in print(x) }   // 캡처 시점의 값 복사
x = 10
g()   // 0
```

### After: escaping vs non-escaping의 ABI 차이

```swift
// 비-escaping — 컨텍스트가 호출자 스택에 살 수 있음
func runOnce(_ f: () -> Void) {
    f()
}

// escaping — 컨텍스트가 호출자보다 오래 살 수 있어야 함 → 힙
func runLater(_ f: @escaping () -> Void) {
    DispatchQueue.main.async { f() }
}
```

비-escaping 클로저는 호출 동안만 살면 되므로 컨텍스트를 **스택에 둘 수 있고**, 컴파일러는 클로저를 **인라인**하기까지 한다. escaping은 컨텍스트가 힙으로 올라가고, ARC가 관리한다.

---

## 🔬 내부 동작 원리

### 1. SIL로 본 클로저 생성

```swift
func makeAdd(_ n: Int) -> (Int) -> Int {
    return { x in x + n }
}
```

`swiftc -emit-sil -O` (축약):

```sil
sil hidden @makeAdd : $@convention(thin) (Int) -> @owned @callee_guaranteed (Int) -> Int {
bb0(%n : $Int):
  %ctx = alloc_box ${ var Int }
  %ptr = project_box %ctx
  store %n to %ptr : $*Int
  %fn  = function_ref @addClosure : $@convention(thin) (Int, @guaranteed Int) -> Int
  %clo = partial_apply [callee_guaranteed] %fn(%ctx) : $...
  return %clo
}

sil shared @addClosure : $@convention(thin) (Int, @guaranteed Int) -> Int {
bb0(%x : $Int, %n : $Int):
  // x + n
  ...
}
```

핵심 명령:

- `alloc_box` — 힙에 캡처 컨텍스트(박스) 할당
- `partial_apply` — 함수 포인터와 컨텍스트를 묶어 closure 값을 만듦
- `@callee_guaranteed` — 호출자가 ARC 책임을 짐 (피호출자는 retain/release 안 함)

### 2. 클로저 호출의 SIL

```sil
%result = apply %clo(%arg) : $@callee_guaranteed (Int) -> Int
```

`apply`는 일반 함수 호출과 같다. 컴파일러가 자동으로 클로저의 함수 포인터를 통해 호출하고, 컨텍스트 포인터를 마지막 인자로 넘긴다.

### 3. 캡처 박스의 정체

`alloc_box`는 다음과 같은 객체를 할당한다.

```
HeapBox<T> 레이아웃:
  ┌──────────────┬──────────────┬──────────────┐
  │ ARC 헤더 (16) │ 정렬 패딩 (8) │ payload (T)  │
  └──────────────┴──────────────┴──────────────┘

  ARC 헤더: 객체 메타데이터 + retain count
  payload: 캡처된 변수의 슬롯
```

따라서 단일 `Int` 캡처도 박스 객체로 묶이면 16 + 8 + 8 = **32바이트 힙 할당**이 된다.

### 4. 비-escaping의 인라인

```swift
func sumIf(_ arr: [Int], _ pred: (Int) -> Bool) -> Int {
    var sum = 0
    for v in arr where pred(v) { sum += v }
    return sum
}

sumIf([1,2,3]) { $0 > 1 }
```

`-O`로 컴파일하면 `sumIf`가 호출자에 인라인되고, `pred` 클로저도 인라인된다. 결과는 일반 if 조건문으로 펼쳐져 함수 호출조차 사라진다.

```sil
// 인라인 후 (개념)
sum = 0
for v in arr {
    if v > 1 { sum += v }
}
```

### 5. escaping과 ARC

```swift
class API {
    var pending: (() -> Void)?
    func fetch(_ done: @escaping () -> Void) {
        pending = done   // 저장 → escape
    }
}
```

저장 시점에 컨텍스트의 retain count가 증가한다. 호출 후 `pending = nil`이 되어야 release가 된다. 호출자가 `self`를 캡처한 클로저를 넘겼다면 self의 retain count도 따라 올라간다.

### 6. [weak self] 변환

```swift
network.fetch { [weak self] data in
    self?.update(data)
}
```

컴파일러 변환(의사):

```swift
class _Ctx {
    weak var self_: ViewController?    // ← weak 참조
}
let ctx = _Ctx()
ctx.self_ = self
let fn: (Data) -> Void = { data in
    if let s = ctx.self_ {
        s.update(data)
    }
}
network.fetch(fn)
```

캡처 컨텍스트 안의 self 슬롯이 weak 참조가 된다. 클로저가 살아 있어도 self의 strong count는 안 늘어난다. 따라서 self가 다른 곳에서 모두 해제되면 self가 nil이 될 수 있고, 클로저 안의 self가 옵셔널이 되는 이유다.

### 7. 캡처 슬롯 공유 — 박스의 의미

```swift
var x = 0
let f = { x += 1 }
let g = { print(x) }
```

`x`가 두 클로저에 모두 캡처되었으므로 컴파일러는 `x`를 박스로 박싱하고 양쪽 클로저의 컨텍스트가 같은 박스를 참조하게 한다.

```
스택 x 슬롯 사라지고, 힙에 Box<Int> 하나 생성
f의 컨텍스트 → Box<Int> 참조 (retain +1)
g의 컨텍스트 → Box<Int> 참조 (retain +1)
박스 retain count = 2
```

`f()`가 박스의 `x`를 1로 만들면 `g()`도 1을 본다. 같은 슬롯을 공유하기 때문이다.

---

## 💻 실험으로 확인하기

### 실험 1: 클로저 값의 크기

```swift
import Foundation

func makeAdd(_ n: Int) -> (Int) -> Int {
    { x in x + n }
}

let add5: (Int) -> Int = makeAdd(5)

print(MemoryLayout.size(ofValue: add5))   // 16 (fn + ctx)
```

### 실험 2: 박스 할당이 일어남을 확인

```swift
import Foundation

func makeCounter() -> () -> Int {
    var n = 0
    return {
        n += 1
        return n
    }
}

let c = makeCounter()
print(c())   // 1
print(c())   // 2
print(c())   // 3

// Instruments Allocations로 makeCounter 호출 시
// Swift._ContiguousArrayBuffer 또는 swift_allocBox에 의한
// 32바이트 힙 할당이 관찰됨
```

### 실험 3: 캡처 슬롯 공유 보기

```swift
var x = 0
let inc = { x += 1 }
let read = { x }
inc(); inc(); inc()
print(read())   // 3
print(x)        // 3 (같은 슬롯)
```

세 호출 모두 같은 박스의 `x`를 조작했다. 외부의 `x`와도 같은 슬롯.

### 실험 4: [weak self]의 ARC 영향 확인

```swift
class Owner {
    var f: (() -> Void)?
    deinit { print("Owner deinit") }
}

func strongCycle() {
    let o = Owner()
    o.f = { print(o) }   // strong self capture → 순환
    // 함수 종료 후 o의 strong count = 1 (클로저에 잡혀 있음)
    // → deinit 안 됨
}

func weakBreak() {
    let o = Owner()
    o.f = { [weak o] in print(o as Any) }
    // strong count = 0 → deinit 호출됨
}

strongCycle()   // (deinit 없음 — leak)
weakBreak()     // "Owner deinit" 출력
```

### 실험 5: 비-escaping의 인라인

```bash
cat > inl.swift <<'EOF'
public func runIf(_ cond: () -> Bool, _ body: () -> Void) {
    if cond() { body() }
}
public func go() {
    var x = 0
    runIf({ true }) { x += 1 }
    print(x)
}
EOF

swiftc -emit-sil -O inl.swift | grep -A20 'go : '
```

`runIf` 호출과 두 클로저가 모두 인라인되어 사실상 `x = 1; print(x)` 한 줄로 컴파일된다.

---

## 📊 측정

```
클로저 호출 비용 (-O, 1억 회):

  비-escaping (인라인 가능):
    arr.filter { $0 > 0 }       ~30 ms   (인라인 → 인덱스 루프)
    함수 직접 호출과 거의 동일

  escaping, 캡처 없음:
    let f = { 1 }; (0..<1e8).forEach { _ in f() }
    ~80 ms   (간접 호출, 인라인 안 됨)

  escaping, Int 한 개 캡처:
    ~120 ms   (박스 할당은 한 번, 호출은 박스 참조)

  escaping, 클래스 self 캡처 (strong):
    호출마다 retain/release  +200~400 ms  (ARC 트래픽)

  [weak self] 변환:
    호출마다 weak load (원자적)  ~100 ns/회

캡처 박스 메모리:
  단일 Int 캡처    : 32 바이트 (헤더 16 + 패딩 + Int 8)
  세 변수 캡처    : 32~48 바이트 (변수 패킹)
  클래스 self만 캡처: 종종 박스 생략 — self 자체가 이미 힙

클로저 값 자체:
  16 바이트 (fn 8 + ctx 8)
  배열에 클로저를 보관 = 원소당 16바이트 + 박스 참조 한 칸

vs C 함수 포인터:
  C: 8바이트, 컨텍스트 표현 불가
  Swift: 16바이트, 컨텍스트로 임의의 상태 표현 가능
  → 8바이트의 ABI 비용으로 클로저의 유연성을 산다
```

---

## 🤔 트레이드오프

```
escaping 클로저:
  ✅ 비동기/저장/지연 호출에 필수
  ✅ 컨텍스트 힙 보존으로 호출자 종료 후에도 안전
  ❌ 박스 할당 + ARC 트래픽 + 인라인 불가
  ❌ self를 strong 캡처하면 순환 참조 위험

비-escaping 클로저:
  ✅ 스택 컨텍스트 또는 인라인 → 0 할당
  ✅ self의 retain 증가 없음
  ❌ 저장/지연 호출 불가
  ❌ 기본값이므로 명시적 @escaping을 안 쓰면 저장 시 컴파일 에러

캡처 시점의 값 vs 슬롯 공유:
  슬롯 공유 (기본): 자유롭게 동기화, 그러나 동시성 위험
  [x] 캡처 리스트: 값 스냅샷, 외부 변경 무시 → 함수형 스타일에 안전

[weak self] 선택 기준:
  클로저가 self보다 오래 살 가능성이 있으면 → [weak self]
  같은 수명 보장이 있으면 → strong이 더 명료하고 약간 빠름
  비-escaping이면 → 보통 strong (캡처 컨텍스트가 호출 동안만 삶)

언제 클로저를 안 쓸까:
  핫 루프에서 캡처 박스 할당이 부담일 때 — 일반 함수로 풀기
  많은 클로저를 자료구조에 저장할 때 — 프로토콜 + 객체가 더 효율적일 수도
  알고리즘이 단순해 클로저의 표현력이 과한 경우
```

---

## 📌 핵심 정리

```
클로저 = (함수 포인터, 컨텍스트 포인터)
  크기: 16바이트 (2워드)
  컨텍스트가 nil이면 일반 함수 포인터와 동등

캡처 컨텍스트
  비-escaping: 스택 (또는 인라인되어 사라짐)
  escaping: 힙의 box 객체 (alloc_box)
  단일 Int 캡처도 ~32바이트 힙 할당

캡처는 슬롯 공유
  변수의 *주소*가 박스로 escape됨
  여러 클로저가 같은 박스를 공유 → 동기화된 변경
  [x] 캡처 리스트 = 값 스냅샷 (별개 슬롯)

@escaping
  컨텍스트가 호출자보다 오래 살 수 있다고 선언
  ARC가 컨텍스트를 관리
  비-escaping이 기본 (Swift 3 이후)

[weak self]
  캡처 슬롯을 weak 참조로 변경
  클로저 안의 self는 옵셔널
  escaping에서 self 순환 끊는 표준 패턴

호출 비용
  비-escaping (인라인) ≈ 일반 함수 호출
  escaping ≈ 간접 호출 + ARC

vs C 함수 포인터: 컨텍스트 표현력 — 8바이트 ABI 비용
vs JS 클로저: JS는 늘 escaping 모델, V8이 hidden class로 최적화
vs Rust FnOnce/Fn/FnMut: 세 트레이트로 캡처 의미 명시 — Swift는 escaping/non-escaping 이분법

다음 문서 예고
  05 → @propertyWrapper/@resultBuilder가 어떻게 컴파일러 변환을 일으키는가
       (이들도 본질적으로 클로저와 캡처 위에서 동작)
```

---

## 🤔 생각해볼 문제

**Q1.** `[weak self]`로 캡처한 클로저 안에서 `self?.method()` 패턴이 흔하다. 이 패턴이 안전한가? "weak self의 race"는 무엇이고 어떻게 다루는가?

**Q2.** 비-escaping 클로저는 컨텍스트를 스택에 둘 수 있다고 했다. 그런데 다음 코드는 어떻게 컴파일되는가?
```swift
func runTwo(_ a: () -> Void, _ b: () -> Void) {
    a()
    b()
}
runTwo({ x = 1 }, { x = 2 })
```

**Q3.** Swift는 캡처 시 슬롯을 공유한다고 했다. 그런데 다음 코드는 어떤 결과를 내며, 이유는 무엇인가?
```swift
var arr: [() -> Int] = []
for i in 0..<3 {
    arr.append({ i })
}
print(arr.map { $0() })
```

> 💡 **해설**
>
> **Q1.** `self?.method()`는 옵셔널 체이닝으로 self가 nil이 아닐 때만 호출하므로 nil 안전은 보장된다. 하지만 "weak self의 race"는 다른 종류의 문제다. 예를 들어 `self?.flag = true; self?.commit()` 같은 코드는 두 옵셔널 체이닝 사이에 self가 해제될 수 있다. 첫 호출에서 self가 살아 있어 flag를 세팅했는데, 그 직후 self가 해제되어 commit이 호출되지 않으면 일관성이 깨진다. 표준 해결은 클로저 진입 시 self를 한 번에 strong으로 잡는 것이다. `guard let self else { return }` 패턴이다. 이렇게 하면 클로저 본문 전체가 self의 strong 참조 아래에서 실행되어 race가 사라진다. 클로저 종료 시 strong 참조도 해제된다. 호출자 스레드가 main이고 self도 main에 묶여 있다면 race가 사실상 없지만, 멀티스레드/Concurrency 환경에서는 guard let 패턴이 표준이다. Swift 5.7부터는 `guard let self` 자체가 weak를 strong으로 promote하는 관용구로 자리잡았다.
>
> **Q2.** 두 클로저 모두 비-escaping이고, 각각 `x`라는 동일 변수를 캡처한다. 컴파일러는 이 시나리오에서 `x`를 박스로 박싱한다. 두 클로저의 컨텍스트가 같은 박스를 공유해야 첫 클로저의 변경을 두 번째 클로저가 볼 수 있기 때문이다. 비-escaping이라 박스를 *스택*에 둘 수 있고, ARC 트래픽도 컴파일러가 정적으로 제거 가능하다. 실제로 `-O`에서는 두 클로저가 모두 인라인되고 박스도 사라지면서 `x = 1; x = 2`로 간단해진다. 비-escaping의 매력은 컴파일러의 escape analysis가 정확해 박스 자체를 제거할 수 있다는 점이다. escaping이라면 컨텍스트가 호출자 종료 후에도 살아야 하므로 힙에 두는 것이 안전하다. 그러나 컴파일러가 escape이 실제로 일어나지 않는다고 증명할 수 있으면(예: 클로저가 어디로도 저장되지 않음) 스택 박스로 강등하는 최적화(closure-promotion)가 적용되기도 한다. 실무에서는 비-escaping 어노테이션이 이런 최적화의 안전한 보장 역할을 한다.
>
> **Q3.** 결과는 `[0, 1, 2]`다. Swift의 for 루프는 매 반복마다 `i`를 *새로운 슬롯*에 바인딩한다. 따라서 각 클로저는 서로 다른 박스를 캡처하고, 각각 0/1/2를 보존한다. 같은 코드를 JavaScript에서 `var`로 작성하면 `[3, 3, 3]`이 나오는 함정이 있다. JS의 `var`는 함수 스코프라서 세 클로저가 같은 `i` 슬롯을 공유하고, 루프 종료 시 `i = 3`이 되기 때문이다. (JS는 ES6 `let`으로 이 함정을 고쳤다.) Swift는 처음부터 for 루프 변수가 반복마다 새 바인딩이라 이 함정이 없다. 더 미묘하게는, Swift 클로저가 i를 캡처할 때 i가 immutable(let)이라면 컴파일러는 *값 스냅샷*으로 최적화해 박스 자체를 생략하기도 한다. for의 i는 본문 안에서 immutable이므로 클로저 안에 직접 임베드되고 박스 할당 없이 끝난다. 따라서 결과 `[0, 1, 2]`는 의미적으로도 성능적으로도 최적이다.

---

<div align="center">

**[⬅️ 이전: 에러 처리](./03-error-handling.md)** | **[다음: property wrapper / result builder ➡️](./05-wrapper-and-builder.md)**

</div>
