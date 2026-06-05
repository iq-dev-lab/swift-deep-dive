# mutating과 in-out — 값을 바꾸는 두 가지 합법적 방식

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `mutating func`은 컴파일러가 보기에 무엇이 다른가? `self`의 타입이 바뀐다는 게 무슨 뜻인가?
- `inout` 파라미터는 정말 *call-by-reference*인가? 정확한 의미론은?
- `func swap<T>(_ a: inout T, _ b: inout T)`에서 `a`와 `b`가 같은 변수일 수 없는 까닭은?
- `let`으로 선언된 값에는 왜 `mutating` 메서드를 호출할 수 없는가?
- `inout`은 함수 호출 후에 *언제* 원본에 결과를 반영하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 값 의미론은 "독립"인데, 그 값을 바꾸는 메서드는 어떻게 표현할 것인가

```swift
struct Counter {
    var count: Int = 0
    // count를 1 증가시키는 메서드는?
    func increment() {
        // count += 1   // ❌ Cannot assign to property: 'self' is immutable
    }
}
```

값 타입의 `self`는 기본적으로 *불변*이다. 이는 의도된 설계다 — 값은 *그 모습 그대로 전달되고 복사된다*는 보장 위에 동시성·추론·캐싱이 서 있다. 그러면 "이 값을 안에서 바꾸고 싶다"는 자연스러운 요구는 어떻게 표현할 것인가? Swift는 두 가지 합법적 길을 만들어 두었다 — *메서드 자신이 자기 자신을 바꾼다(`mutating`)*, 그리고 *함수가 호출자의 변수를 그 자리에서 바꾼다(`inout`)*. 둘 다 *값 의미론을 깨지 않으면서* 변경을 표현한다. 어떻게 그게 가능한가가 이 문서의 주제다.

---

## 😱 잘못된 이해

### Before: "mutating은 가변성을 풀어 주는 키워드다"

```swift
struct Counter {
    var count: Int = 0
    mutating func increment() { count += 1 }
}
// ❌ 잘못된 이해
// "mutating을 붙이면 self의 잠금이 풀린다"

// ✅ 실제:
// mutating은 self의 의미를 바꾼다.
//   일반 메서드:    self: Counter            (불변 복사)
//   mutating 메서드: self: inout Counter      (호출자 변수에 대한 *쓰기 가능한 참조*)
// 즉 mutating 메서드는 "Counter를 받아 새 Counter를 만들어 같은 자리에 적어 넣는" 함수다.
// 의미적으로는 self = newValue 와 동일.
```

### Before: "inout은 C++의 reference 같은 것이다"

```swift
func tweak(_ x: inout Int) { x += 1 }
var n = 10
tweak(&n)

// ❌ 잘못된 이해
// "&n은 n의 주소다. tweak는 그 주소를 잡고 직접 쓴다."

// ✅ 실제:
// inout은 "copy-in/copy-out" 의미론이다.
//   1) 호출 시: 호출자가 n의 현재 값을 함수에 *복사해 넘긴다* (또는 주소를 직접 빌려준다)
//   2) 함수 내부: x는 그 값에 대한 별도의 슬롯에 살고, 자유롭게 변경
//   3) 함수 종료: 변경된 값이 다시 n에 *복사되어 돌아간다*
// 실제 구현은 in-place로 최적화되는 경우가 흔하지만, *언어적 의미*는 in/out 복사다.
// 그래서 swap(&x, &x)는 컴파일러가 거부 — 같은 메모리에 두 inout 별칭이 생기면 안 된다.
```

### Before: "mutating은 class에는 쓸 수 없으니 의미가 없다"

```swift
class Box { var x: Int = 0; func bump() { x += 1 } }
// ❌ 잘못된 이해
// "class에서는 mutating 키워드가 필요 없으니, mutating은 단순한 문법 표시다"

// ✅ 실제:
// class는 self가 *참조*다. self를 통해 가리키는 객체의 var 프로퍼티를 바꾸는 것은
// "참조를 통한 간접 쓰기"이지 self 자체의 변경이 아니다.
// 그래서 mutating이 필요 없는 게 아니라 *의미가 다르다*.
// struct의 mutating은 self를 통째로 새 값으로 교체할 권한이고,
// class의 일반 메서드는 self가 가리키는 박스의 일부를 갱신할 권한이다.
// 결과적으로 struct에서는 self = Counter(count: 99) 같은 코드도 mutating으로 합법.
```

---

## ✨ 올바른 이해와 패턴

### After: mutating은 self의 타입을 inout으로 바꾼다

```swift
struct Counter {
    var count: Int = 0
    mutating func increment() {
        count += 1
        // 또는: self = Counter(count: self.count + 1)
    }
}

var c = Counter()
c.increment()
print(c.count)        // 1
```

내부적으로 메서드 시그니처는 이렇게 풀린다.

```
// 일반 메서드 (개념)
static func area(self: Rectangle) -> Double

// mutating 메서드 (개념)
static func increment(self: inout Counter) -> Void
                            ^^^^^
                            호출자의 변수에 대한 쓰기 가능한 참조
```

따라서 *`let`으로 선언된 값에는 `mutating` 메서드를 호출할 수 없다*. `let` 변수에는 inout으로 빌려줄 권한 자체가 없기 때문이다.

```swift
let frozen = Counter()
// frozen.increment()   // ❌ Cannot use mutating member on immutable value
```

### After: inout의 정확한 의미 — copy-in / mutate / copy-out

```swift
func reset(_ n: inout Int, to v: Int) {
    n = v
}

var x = 10
reset(&x, to: 0)
print(x)   // 0
```

```
호출 시점
  호출자: x = 10
                                                              호출자: x = 10 (아직 변경 없음)
                                                              ↓ 함수에 진입
                                                              함수: n (별도 슬롯, 초기값 10)

함수 본문 실행
  n = 0
                                                              함수: n = 0
                                                              호출자: x = 10 (아직 동기화 안 됨, 의미적으로)

함수 종료
                                                              copy-out: 호출자 x ← n
                                                              호출자: x = 0
```

물리적으로는 *주소를 그대로 빌려주는* 최적화가 자주 일어난다(특히 단순 타입). 그러나 *언어적 의미*는 copy-in/copy-out이다. 이 의미가 *exclusive access 규칙*과 *swap에서의 같은 변수 금지*의 근거다.

### After: exclusive access — 한 번에 하나의 쓰기 권한

```swift
func swap_<T>(_ a: inout T, _ b: inout T) {
    let tmp = a
    a = b
    b = tmp
}

var n = 7
// swap_(&n, &n)   // ❌ Inout arguments are not allowed to alias each other
                   //    (또는 런타임 검사로 trap)
```

`inout` 두 개가 같은 메모리를 빌릴 수 없다는 것은 단순한 규칙이 아니다 — 의미적으로 `copy-out` 시점에 *두 결과를 같은 자리에 쓰면 한쪽이 다른 쪽을 덮는다*. 같은 정신이 *동일 변수에 대한 동시 접근*에도 적용된다 — 다음 문서의 주제다.

---

## 🔬 내부 동작 원리

### 1. mutating 메서드의 SIL — self는 `@inout`

```swift
struct Counter { var count: Int = 0 }
extension Counter { mutating func increment() { count += 1 } }
```

```sil
// 단순화된 SIL
sil hidden @Counter.increment : $@convention(method) (@inout Counter) -> () {
bb0(%0 : $*Counter):                       // self는 *주소*로 전달됨
  %1 = struct_element_addr %0 : $*Counter, #Counter.count
  %2 = load %1 : $*Int
  %3 = integer_literal $Builtin.Int64, 1
  %4 = struct $Int (%3)
  %5 = integer_arith_add %2, %4 : ...
  store %5 to %1 : $*Int
  return %5 : $()
}
```

`@inout Counter`로 self를 받는 이 호출 규약 한 줄이 mutating의 모든 의미를 담는다. 컴파일러는 호출 측에서 `Counter` 변수의 *주소*를 전달하고, 메서드는 그 자리를 직접 갱신한다. retain/release는 없다 — 값 타입이라 ARC 트래픽이 없다.

### 2. inout의 호출 규약

```swift
func reset(_ n: inout Int, to v: Int) { n = v }
```

```sil
sil hidden @reset : $@convention(thin) (@inout Int, Int) -> () {
bb0(%0 : $*Int, %1 : $Int):                // n: 주소, v: 값
  store %1 to %0 : $*Int
  return %1 : $()
}

// 호출 측
%addr = alloc_stack $Int, var, name "x"
store ... to %addr
%fn = function_ref @reset
%_ = apply %fn(%addr, %v) : ...
// 종료 후 호출자는 %addr를 다시 읽으면 갱신된 값
```

`@inout Int`는 *주소*다. 의미적으로는 copy-in/copy-out이지만, 실제로는 *주소를 빌려주고 그 자리에 쓰는* 형태로 컴파일된다. 그 이유는 단순하다 — *항상 in-place 갱신과 동일한 결과*가 되도록 *언어적 의미*가 설계되어 있기 때문이다. 동일 메모리 별칭이 없고, 함수 안에서 외부에서 그 메모리를 동시에 보지 않는다면 (= exclusive access를 지키면) in-place와 copy-in/copy-out은 구별 불가능하다.

### 3. 두 inout 사이의 별칭 — 컴파일 타임 vs 런타임 검사

직접적인 별칭(예: `swap(&n, &n)`)은 컴파일러가 *컴파일 타임에* 거부한다. 그러나 *간접 별칭*은 런타임에 잡힌다.

```swift
struct Container { var pair: (Int, Int) }
var c = Container(pair: (1, 2))

// 같은 변수의 서로 다른 부분에 대한 inout — OK
func setPair(_ a: inout Int, _ b: inout Int) { a = b }
setPair(&c.pair.0, &c.pair.1)   // 서로 다른 슬롯 → 합법

// 같은 변수 자체에 두 번 — 컴파일 거부
// setPair(&c.pair.0, &c.pair.0)   // ❌

// 함수 경유로 같은 변수를 두 인자에 넘기는 시도 → 런타임 trap
class Indirect { var v = 0 }
var ind = Indirect()
func double(_ a: inout Int, _ b: inout Int) { a += b }
// 만약 _modify accessor 등을 우회해 같은 슬롯이 두 inout으로 빌려진다면,
// "Simultaneous accesses ... but modification requires exclusive access"
// 런타임 메시지와 함께 trap.
```

다음 문서에서 이 *exclusive access* 규칙이 컴파일·런타임 양쪽에서 어떻게 검사되는지 자세히 다룬다.

### 4. mutating 메서드 안에서 self를 통째로 교체

```swift
struct Counter {
    var count: Int
    mutating func reset() {
        self = Counter(count: 0)     // ← self 통째로 교체. 합법.
    }
}
```

`self`가 `inout Counter`이므로 새 `Counter`를 만들어 그 슬롯에 덮어쓰는 것이 가능하다. 이것이 `class`에서는 의미가 다른 또 하나의 이유다 — `class`의 self는 참조라, `self = ...`로 *호출자가 가리키는 참조 자체*를 바꿀 수 없다.

### 5. enum의 mutating

값 타입의 강력함 중 하나는 *enum에서도 mutating이 자연스럽다*는 점이다.

```swift
enum State {
    case loading
    case loaded(items: [Int])
    case failed(Error)

    mutating func loadComplete(_ items: [Int]) {
        self = .loaded(items: items)
    }
}
```

`self = .loaded(...)`는 *enum의 케이스를 통째로 바꾸는* 합법적 표현이다. enum payload의 크기가 다른 케이스로 자유롭게 전이될 수 있다 — `self`가 `inout State`이므로 호출자 변수의 슬롯에 새 케이스가 채워진다. 이것이 Swift에서 *상태 머신을 enum으로 표현하는 패턴*의 기반이다.

---

## 💻 실험으로 확인하기

### 실험 1: let 위에서는 mutating이 거부된다

```swift
struct Counter { var count = 0; mutating func bump() { count += 1 } }

var v = Counter()
v.bump()             // OK

let f = Counter()
// f.bump()          // ❌ Cannot use mutating member on immutable value
```

### 실험 2: inout이 copy-in/copy-out임을 관찰

```swift
struct Witness {
    var value: Int
    init(_ v: Int) { value = v; print("init \(v)") }
}

func touch(_ w: inout Witness) {
    print("inside before:", w.value)
    w.value = 999
    print("inside after :", w.value)
}

var w = Witness(1)
print("outside before:", w.value)
touch(&w)
print("outside after :", w.value)
// 출력:
//   init 1
//   outside before: 1
//   inside before: 1
//   inside after : 999
//   outside after: 999
// → 호출자 슬롯이 함수 종료와 함께 갱신된 모습
```

### 실험 3: mutating이 SIL에서 어떻게 풀리는가

```swift
struct C { var n: Int = 0; mutating func bump() { n += 1 } }
var x = C(); x.bump()
```

```bash
swiftc -emit-sil -Onone demo.swift | swift demangle | grep -A2 "C.bump"
```

기대 결과: `$@convention(method) (@inout C) -> ()` 시그니처와 `struct_element_addr` 로드/스토어.

### 실험 4: enum에서 self 통째로 교체

```swift
enum Light {
    case red, yellow, green
    mutating func next() {
        switch self {
        case .red:    self = .green
        case .green:  self = .yellow
        case .yellow: self = .red
        }
    }
}

var l = Light.red
l.next(); print(l)   // green
l.next(); print(l)   // yellow
l.next(); print(l)   // red
```

### 실험 5: 같은 변수에 대한 두 inout — trap 관찰

```swift
class Holder { var n = 1 }
let h = Holder()

func add(_ a: inout Int, _ b: inout Int) { a += b }

// h.n 한 슬롯에 두 inout 별칭을 만들면 런타임 trap이 발생한다.
// (Swift의 _modify accessor를 통과해 두 번 빌리는 패턴)
withUnsafeMutablePointer(to: &h.n) { p in
    // 직접 같은 메모리에 두 inout을 줄 수는 없지만,
    // 의도적으로 별칭을 시도하면 컴파일러 또는 런타임이 막는다.
    add(&p.pointee, &p.pointee)   // ❌ overlapping accesses, runtime trap
}
```

런타임에는 `Fatal access conflict detected: Simultaneous accesses ...` 메시지로 trap이 발생한다.

---

## 📊 측정

```
호출 비용 비교 (1억 회, -O, M1 Pro)

  v.count += 1                                       ~  35 ms   (직접 필드 갱신)
  v.bump()                  (mutating method)        ~  35 ms   (인라인되어 동일)
  reset(&n, to: 0)          (inout)                  ~  40 ms   (주소 빌려줌, 인라인 시 0 차이)
  let new = v.with(count:)  (값 반환 패턴)            ~  55 ms   (struct 한 번 복사)

해석
  - mutating과 inout은 SIL상 모두 @inout 주소 전달. 본질적으로 동일 비용.
  - 컴파일러 인라이닝 + SROA가 끼면 직접 필드 갱신과 구별 불가.
  - "값 반환" 패턴(immutable update)은 약간 더 비싸지만 의미적 우위가 큰 경우가 많다.

mutating의 진짜 비용은 호출 규약이 아니라 *변경된 자리에서 일어나는 일*에 있다 —
배열 append 한 번이 COW 트리거가 되면 그 한 호출이 수십 KB의 복사를 부른다(Ch3).
```

---

## 🤔 트레이드오프

`mutating`은 값 의미론과 *변경*을 양립시키는 정직한 도구다. self의 타입이 `inout`이라는 사실이 시그니처에 노출되어, 호출자는 *let에는 호출할 수 없다*는 것을 컴파일러로부터 명확하게 통보받는다. enum의 케이스 전이도 자연스럽고, 상태 머신 표현이 깔끔해진다. 그러나 *깊은 객체 그래프*에서 mutating을 자주 쓰면 *변경의 흐름이 코드 안에 흩어진다*. 어떤 메서드가 어떤 시점에 어디를 바꾸는지를 따라가기 위해 호출 그래프를 더 멀리 추적해야 한다.

`inout`은 함수가 *호출자의 변수*를 그 자리에서 갱신할 수 있게 한다. 의미적으로 copy-in/copy-out이라는 약속 덕에 *함수는 그 변수가 자기만 보는 것처럼 코딩*할 수 있다. 그러나 같은 메모리에 두 inout이 들어 앉을 수 없다는 제약이 *별칭 가능성*을 차단해, C/C++의 *aliasing 문제*가 Swift에서는 처음부터 일어나지 않는다. 대가는 명확하다 — 두 부분을 한꺼번에 바꾸고 싶을 때 일부 코딩 패턴이 까다로워진다.

함수형 사고와의 비교가 흥미롭다. Haskell/Elm은 *변경 없음 + 새 값 반환*을 강제한다. 변경을 표현하고 싶으면 새 값을 만들어 반환한다. Swift의 `mutating`/`inout`은 *물리적으로는 in-place지만 의미적으로는 값 반환*과 구별되지 않게 만든 절충이다. 결과적으로 *값 의미론을 유지하면서 in-place 효율을 얻는다*. 이 절충의 대가는 *컴파일 타임 별칭 검사*다 — exclusive access 규칙(다음 문서).

Rust와 비교하면 또 한 번 또렷해진다. Rust의 `&mut T`는 *유일한 가변 빌림* 보장이다. Swift의 `inout`도 같은 정신이지만, *전염은 함수 시그니처 한 줄*에서 끝난다. 빌림 추론을 코드 전반에 흘려보낼 필요가 없다. 그 대가로 별칭 검사의 일부가 *런타임으로 미뤄진다*. Swift는 *컴파일 시 잡을 수 있는 것은 잡고, 나머지는 런타임에 trap*한다.

---

## 📌 핵심 정리

```
mutating
  의미: 메서드가 self를 inout으로 받는다 → 호출자의 변수를 직접 갱신
  필요 조건: 호출 측의 그 변수가 var이어야 한다
  부가 능력: 메서드 안에서 self = newValue 통째 교체 가능
  enum: 케이스 전이의 자연스러운 표현

inout
  의미: copy-in / mutate / copy-out
  구현: 보통 주소를 빌려주는 in-place로 컴파일
  제약: 같은 메모리에 두 inout 별칭 금지 (컴파일/런타임 검사)
  호출 측: &변수 (var 또는 다른 inout/var의 일부)

let과의 관계
  let → 그 슬롯은 외부로 inout 빌려줄 권한이 없다
  → mutating 호출 불가, inout 인자로 넘기기 불가

class와의 차이
  class에서는 self가 참조라 self 자체 교체 불가
  class의 일반 메서드는 *참조를 통한 객체 내부 갱신*
  struct의 mutating은 *값 슬롯 자체의 갱신*
  → 같은 "안에서 바꾼다"가 두 의미

성능
  mutating·inout·직접 필드 갱신은 SIL 레벨에서 동일
  인라이닝 + SROA로 어셈블리에서는 거의 구별되지 않음
  진짜 비용은 호출 규약이 아니라 변경이 트리거하는 일(COW 복사 등)

다음 문서 예고
  05 → exclusive access 규칙의 컴파일·런타임 검사
       두 inout이 별칭일 수 없다는 약속이
       동시 읽기·쓰기, 클로저 캡처, ref 변수에까지 확장되는 모습
```

---

## 🤔 생각해볼 문제

**Q1.** `func push<T>(_ stack: inout [T], _ x: T)` 같은 inout 사용은 `stack.append(x)`와 어떻게 다른가? 의미적으로 동일하다면, 왜 표준 라이브러리는 `append`를 `mutating method`로 두고 `push(&arr, x)` 같은 함수형 시그니처를 두지 않았는가?

**Q2.** 다음 코드는 합법인가? `var arr = [1, 2, 3]; arr.append(arr.count)` — `count`가 읽히는 동안 `append`가 `arr`을 변경한다. 컴파일러는 이를 어떻게 처리하는가?

**Q3.** mutating 메서드를 자주 호출하는 핫루프가 있다. 프로파일러는 메서드 자체에는 시간이 거의 안 쓴다고 보고하지만, *호출 위치의 주변*에서 큰 비용을 본다. 어떤 가설이 가능하고, SIL/Instruments로 어떻게 확인할 것인가?

> 💡 **해설**
>
> **Q1.** 두 표현은 *의미적으로 동등*하지만 *사용 위치의 정직성*이 다르다. `arr.append(x)`는 *arr의 메서드*라 메서드 디스패치 규약이 적용되고, 호출 사이트가 "이 변수가 자기 자신을 갱신한다"는 의도를 점 표기법으로 명료하게 드러낸다. IDE 자동완성, 메서드 체이닝, 익스텐션을 통한 발견 가능성 등이 모두 메서드 형태일 때 자연스럽다. 함수형 시그니처 `push(&arr, x)`는 *두 인자가 동등한 위치*에 있어 *주체와 객체의 비대칭*을 표현하기 어렵다. 또 `arr.append(arr.first!)`처럼 *읽기와 쓰기가 같은 변수 안에서 일어나는* 패턴에서 exclusive access 분석이 더 단순해진다(메서드의 self는 한 위치이므로). Swift는 *대상이 명확한 변경은 메서드, 두 개 이상의 동등한 변수를 함께 바꾸는 변경은 함수*라는 분리 위에 서 있다.
>
> **Q2.** 합법이다. `arr.count`는 *읽기 접근*을 시작하지만 *그 결과 값을 받자마자 접근을 종료*한다. 그 다음 `append`가 *쓰기 접근*을 시작한다. 두 접근이 *시간적으로 분리*되어 있으므로 exclusive access 규칙을 깨지 않는다. 만약 `arr.append(arr.removeFirst())`처럼 두 접근이 *겹쳐 보이게* 작성되더라도, 인자 평가 순서가 *왼쪽→오른쪽*으로 표준화되어 있어 `removeFirst()`의 쓰기가 먼저 끝나고 그 반환값이 `append`의 인자로 전달된다. 컴파일러는 이를 *순차적 접근*으로 인식한다. 실제 trap이 발생하는 경우는 *동일 슬롯에 동시에 inout이 두 개* 들어 앉거나 *클로저가 자신의 컨테이너 변수를 캡처해 호출 중에 또 변경*할 때처럼 *시간적으로 겹치는* 케이스다.
>
> **Q3.** 가장 흔한 가설은 *COW 트리거*다. 호출 측에서 동일 배열을 다른 변수가 함께 가리키고 있어 `append` 시점에 `isKnownUniquelyReferenced`가 false가 되고, 매 호출마다 새 버퍼가 복사된다. SIL에서 `bb`에 진입할 때 호출 측 변수가 다른 곳에 retain되어 있는지를 추적하고, Instruments → Allocations로 *Anonymous allocations*이 호출 횟수와 비례해 증가하는지 본다. 두 번째 가설은 *exclusive access 검사 비용*이다. 디버그 빌드에서는 매 mutating 호출마다 access tracker가 동작해 트래픽이 생긴다 — 릴리스 빌드에서 사라지는지 확인한다. 세 번째 가설은 *컴파일러가 인라인하지 못한 호출 경로*다. 모듈 경계나 `@objc`/`final이 아닌 class`를 통과하는 호출은 인라인이 막혀, 본문이 사소해도 호출 규약 비용이 본문 대비 크게 나타난다. 셋 다 SIL과 Instruments의 *Allocations + Time Profiler + Inline 트리* 조합으로 식별 가능하다.

---

<div align="center">

**[⬅️ 이전: 인라인 vs 박싱](./03-inline-vs-boxing.md)** | **[다음: 메모리 안전 ➡️](./05-memory-safety.md)**

</div>
