# 프로토콜 익스텐션 디스패치 — 기본 구현이 오버라이드되지 않는 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 프로토콜 *요구사항*과 *익스텐션 기본 구현*은 디스패치 측면에서 무엇이 다른가?
- 채택 타입이 같은 이름의 메서드를 정의해도 *기본 구현이 호출되는* 경우가 있다 — 언제, 왜?
- 컴파일러는 어떤 기준으로 요구사항 슬롯과 일반 함수를 구분해서 SIL을 만드는가?
- 이 함정이 *Swift 디스패치 모델의 결함*인가, *명시적 설계 결정*인가?
- 함정에 빠지지 않으려면 프로토콜과 익스텐션을 어떻게 설계해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 프로토콜 요구사항이 아닌 것은 *동적 디스패치 대상이 아니다*

```swift
protocol Greeter {
    func greet()
}

extension Greeter {
    func greet() {
        print("default")        // 기본 구현
    }

    func wave() {
        print("wave default")   // 익스텐션에만 존재 (요구사항 아님)
    }
}

struct Friendly: Greeter {
    func greet() {
        print("friendly")
    }

    func wave() {
        print("friendly wave")
    }
}

let g: Greeter = Friendly()
g.greet()   // 출력: "friendly"
g.wave()    // 출력: "wave default"  ← 함정!
```

`greet`는 프로토콜 *요구사항*이라 witness table에 슬롯이 있고, Friendly의 구현이 그 슬롯을 차지한다. 동적 디스패치로 `friendly`가 호출된다.

`wave`는 *요구사항이 아니다*. 익스텐션에만 정의된 일반 함수다. witness table에 슬롯이 없다. 호출 지점 `g.wave()`는 *컴파일 시 `g`의 정적 타입(Greeter)*을 기준으로 `Greeter.wave()` 익스텐션 함수를 정적 호출한다. Friendly의 `wave`는 *완전히 다른 함수*로 취급되어 무시된다.

```
원리 한 줄:
  witness table에 슬롯이 있는 메서드만 동적 디스패치 대상
  익스텐션의 일반 함수는 정적 호출 (호출 지점의 정적 타입 기준)
```

이 동작은 *바람직한가*? 논의는 아래에서 한다. 일단 *왜 이렇게 설계되었는지*는 3번째 문서에서 본 witness table 구조의 직접적 귀결이다. 요구사항 슬롯에 없으면 동적 분기점이 없다.

---

## 😱 잘못된 이해

### Before 1: "프로토콜 메서드는 다 오버라이드된다"

```swift
protocol Animal {
    func describe()
}

extension Animal {
    func describe() {
        print("some animal")
    }
}

struct Dog: Animal {
    func describe() {
        print("dog")
    }
}

let a: Animal = Dog()
a.describe()   // 무엇이 출력되나?
```

직관적으로 "dog"라 답하기 쉽다. 그런데 *애매하다*. `describe`가 *요구사항인지 익스텐션 전용인지*에 따라 답이 갈린다. 위 코드처럼 *요구사항으로 선언되어 있으면* "dog"가 출력된다(witness table 슬롯이 있고 Dog가 덮어씀). 만약 *요구사항이 아니라 익스텐션에만 정의되어 있고*, Dog가 자기 본문에 그저 같은 이름의 함수를 정의한 것이라면 "some animal"이 출력된다. 표면적으로 같아 보이는 코드인데 결과가 다르다.

```swift
// 케이스 A: 요구사항으로 선언
protocol Animal {
    func describe()       // ← 요구사항
}
extension Animal {
    func describe() { print("some animal") }
}

// 케이스 B: 요구사항 아님
protocol Animal { }
extension Animal {
    func describe() { print("some animal") }   // ← 일반 함수
}

// 두 케이스 모두에서 Dog는 자기 describe를 가짐
struct Dog: Animal {
    func describe() { print("dog") }
}

let a: Animal = Dog()
a.describe()
// A: "dog"
// B: "some animal"   ← 함정
```

### Before 2: "익스텐션도 결국 채택 타입의 메서드가 된다"

객체 지향 직관으로 보면 "Dog가 Animal을 채택하니까 Dog가 Animal의 익스텐션 메서드도 *자동으로 갖는다*"가 자연스럽다. *맞다, 그러나 디스패치 방식이 다르다*. Dog는 익스텐션 메서드를 *호출할 수 있지만*, 그 호출은 *정적 디스패치*다. 동적으로 분기되지 않는다.

```swift
extension Animal {
    func walk() { print("walk default") }
}

struct Dog: Animal {
    func walk() { print("dog walks") }
}

let d = Dog()
d.walk()            // "dog walks"  ← Dog 타입으로 호출 시 Dog.walk

let a: Animal = d
a.walk()            // "walk default"  ← Animal 타입으로 호출 시 익스텐션 함수
```

같은 인스턴스에 대해 호출 측의 *정적 타입*이 무엇이냐에 따라 다른 함수가 호출된다. 이것이 "정적 디스패치는 호출 지점의 정적 타입을 기준으로 결정된다"의 의미다.

### Before 3: "어차피 실수해도 어디서든 에러로 알려준다"

컴파일러는 이 패턴을 *경고로 잡으려 시도*하지만 완벽하지 않다. 같은 시그니처를 채택 타입에 정의해도 `override` 키워드가 강제되지 않고, 컴파일러는 "익스텐션의 기본 구현을 가립니다"라는 의미의 경고만 띄울 뿐 *에러는 아니다*. 그래서 익스텐션 메서드의 함정은 *런타임에야 드러나는 미묘한 버그*가 되기 쉽다.

---

## ✨ 올바른 이해와 패턴

### After 1: 디스패치 결정의 정확한 규칙

```
호출 시점에 컴파일러가 보는 것:
  (1) 호출 대상의 *정적 타입* (변수의 선언 타입)
  (2) 그 정적 타입에서 메서드 이름을 *어떻게 해석할지*

분기:
  - 메서드 이름이 프로토콜 *요구사항* 슬롯에 있다면
      → witness_method 인스트럭션 (동적 디스패치)
      → 채택 타입의 구현이 호출됨

  - 메서드 이름이 요구사항이 아니고 *익스텐션의 일반 함수*에만 있다면
      → function_ref + apply (정적 디스패치)
      → 호출 지점의 정적 타입에 묶인 함수가 호출됨
      → 채택 타입의 동명 메서드는 무시됨
```

### After 2: 의도된 오버라이드를 보장하는 패턴

함정을 피하려면 *오버라이드되어야 할 메서드는 반드시 요구사항에 선언*한다.

```swift
// 안전한 패턴
protocol Greeter {
    func greet()        // 요구사항으로 선언 → witness table 슬롯
}

extension Greeter {
    func greet() {
        print("default") // 기본 구현 (옵셔널 요구사항처럼 동작)
    }
}

struct Friendly: Greeter {
    func greet() {
        print("friendly")  // 슬롯을 채우므로 동적 디스패치 대상
    }
}

let g: Greeter = Friendly()
g.greet()   // "friendly" ✅
```

### After 3: 익스텐션 전용 함수의 적절한 용도

익스텐션에만 정의되고 요구사항이 아닌 함수에도 정당한 용도가 있다. *"오버라이드되면 안 되는 알고리듬"*을 표현할 때다.

```swift
protocol Container {
    associatedtype Element
    var count: Int { get }
    subscript(i: Int) -> Element { get }
}

extension Container {
    // map의 구현이 채택 타입마다 달라야 할 이유가 없음
    // 오히려 "표준 구현"으로 고정해야 안전
    func map<T>(_ f: (Element) -> T) -> [T] {
        var result: [T] = []
        for i in 0..<count { result.append(f(self[i])) }
        return result
    }
}
```

이 `map`이 오버라이드 가능하면 *채택 타입마다 map 의미가 달라질 수 있다*. 표준 라이브러리의 `Sequence`/`Collection`은 거의 모든 알고리듬을 익스텐션 전용 함수로 두어 *알고리듬의 일관성을 강제*한다. 채택 타입이 더 빠른 구현을 가지고 있어도 *별도의 요구사항으로 노출*되어야 동적으로 호출된다.

이 패턴이 표준 라이브러리에 보이는 미묘한 *최적화 훅* 메커니즘이다. 예를 들어 `Sequence.contains`의 기본 구현은 선형 탐색이지만, `Set.contains`는 자체 요구사항으로 오버라이드되어 해시 룩업으로 동작한다. 핵심은 *오버라이드 가능성이 명시적 설계*여야 한다는 점이다.

---

## 🔬 내부 동작 원리

### 1. 요구사항 메서드의 SIL

```swift
protocol P {
    func f()    // 요구사항
}

extension P {
    func f() { print("default f") }
}

struct S: P {
    func f() { print("S.f") }
}

func use(_ p: P) {
    p.f()
}
```

```
sil_witness_table hidden S: P module main {
  method #P.f: <Self where Self : P> (Self) -> () -> ()
    : @$s4main1SVAA1PA2aDP1fyyFTW       // ← thunk가 S.f를 가리킴
}

sil hidden @$s4main3useyyAA1P_pF : $@convention(thin) (@in_guaranteed P) -> () {
bb0(%0 : $*P):
  %1 = open_existential_addr immutable_access %0 : ...
  %2 = witness_method $...P, #P.f : ...   // ← 동적 분기
  %3 = apply %2(...) : ...
  return
}
```

핵심: SIL의 `witness_method` 인스트럭션은 *witness table 슬롯에서 함수 포인터를 가져오는* 동적 분기를 의미한다. `use`가 받은 정적 타입이 P이지만 *실제 호출은 슬롯이 가리키는 함수*(S.f)가 된다.

### 2. 익스텐션 전용 함수의 SIL

```swift
protocol P { }    // 요구사항 없음

extension P {
    func f() { print("default f") }   // 일반 함수
}

struct S: P {
    func f() { print("S.f") }
}

func use(_ p: P) {
    p.f()
}
```

```
sil_witness_table hidden S: P module main { }   // ← 빈 테이블

sil hidden @$s4main3useyyAA1P_pF : $@convention(thin) (@in_guaranteed P) -> () {
bb0(%0 : $*P):
  %1 = function_ref @$s4main1PPAAE1fyyF : $@convention(method) <τ_0_0 where τ_0_0 : P> (@in_guaranteed τ_0_0) -> ()
  // ← 익스텐션 일반 함수의 직접 참조 (정적)
  %2 = apply %1<...>(%0) : ...
  return
}
```

분명한 차이가 보인다. witness table은 비어 있고(요구사항이 없으므로), 호출은 `function_ref`로 *익스텐션 함수의 정적 주소*를 가져온다. S에 정의된 `f`는 호출 후보가 아니다 — 그 함수는 *전혀 다른 시그니처*(`S.f`)의 별개 함수다.

### 3. 같은 인스턴스, 다른 호출 결과

```swift
let s = S()
s.f()              // 정적 타입 S로 호출 → S.f

let p: P = S()
p.f()              // 정적 타입 P로 호출 → 익스텐션의 f
```

이 두 호출의 SIL은 *완전히 다른 function_ref*를 가진다. 같은 인스턴스에 대해서도 호출 컨텍스트의 정적 타입이 다르면 다른 함수가 호출된다.

### 4. 채택 타입에서 요구사항을 다시 선언하는 효과

```swift
protocol Greeter {
    func greet()
}
extension Greeter {
    func greet() { print("default") }
}

struct A: Greeter { }   // 요구사항 채택, 별도 구현 없음

struct B: Greeter {
    func greet() { print("B") }   // 슬롯을 자기 함수로 채움
}

let a: Greeter = A()
let b: Greeter = B()
a.greet()  // "default" (witness slot이 기본 구현을 가리킴)
b.greet()  // "B"
```

A는 별도 구현이 없으므로 witness table 슬롯이 *기본 구현 함수*를 가리킨다. B는 자기 구현이 슬롯을 차지한다. 두 경우 모두 동적 디스패치 메커니즘이 *같은 SIL 흐름*으로 처리되지만, 슬롯의 내용물이 다르다.

### 5. 그래프로 정리

```
요구사항으로 선언된 메서드:
  호출(witness_method)
       ↓
  witness table slot
       ↓
  ┌── 채택 타입에서 구현했으면 → 채택 타입의 함수
  └── 안 했으면              → 익스텐션 기본 구현

요구사항이 아닌 메서드 (익스텐션 전용):
  호출(function_ref)
       ↓
  호출 지점의 정적 타입에 매핑된 함수
       ↓
  ┌── 정적 타입이 프로토콜  → 익스텐션 함수
  └── 정적 타입이 채택 타입 → 채택 타입의 동명 함수 (있다면)
```

---

## 💻 실험으로 확인하기

### 실험 1: 함정을 직접 재현

```swift
// extension_trap.swift
protocol Animal {
    func sound()        // 요구사항
}

extension Animal {
    func sound() { print("(default sound)") }
    func walk()  { print("(default walk)") }      // 익스텐션 전용
}

struct Dog: Animal {
    func sound() { print("woof") }    // 요구사항 채움
    func walk()  { print("dog walks") } // 익스텐션 동명 (재정의 아님)
}

let d = Dog()
let a: Animal = d

d.sound()  // woof
d.walk()   // dog walks
a.sound()  // woof          ← 요구사항이라 동적 디스패치
a.walk()   // (default walk) ← 정적 디스패치, 익스텐션 함수
```

`a`로 호출했을 때 `walk`가 *Dog의 것이 아니라 기본 구현*이 불린다. 이것이 함정이다.

### 실험 2: SIL로 차이 확인

```bash
swiftc -emit-sil extension_trap.swift | swift demangle > out.sil

# a.sound() 호출 부근:
#   open_existential_addr + witness_method
#   → 동적 디스패치

# a.walk() 호출 부근:
#   function_ref Animal.walk (익스텐션 함수)
#   → 정적 디스패치
```

### 실험 3: 컴파일러 경고 확인

```swift
struct Cat: Animal {
    func sound() { print("meow") }
    func walk()  { print("cat walks") }
}
// 컴파일 시 경고:
// warning: instance method 'walk()' nearly matches optional requirement
// 'walk()' of protocol 'Animal'
// note: candidate has non-matching type ...
```

컴파일러가 *경고*를 띄우는 경우와 *조용히 넘어가는 경우*가 있다. 경고를 띄우는 경우라도 *에러는 아니므로* 함정이 그대로 남는다. 안전하려면 *프로토콜에 요구사항으로 선언*해야 한다.

### 실험 4: 안전한 패턴으로 수정

```swift
// 익스텐션 함수를 요구사항으로 승격
protocol Animal {
    func sound()
    func walk()       // ← 요구사항으로 명시
}

extension Animal {
    func sound() { print("(default sound)") }
    func walk()  { print("(default walk)") }
}

// 이제 a.walk()도 동적 디스패치
let a: Animal = Dog()
a.walk()   // "dog walks" ✅
```

---

## 📊 측정

```
같은 호출 코드, 디스패치 방식만 다른 경우 (M1 Pro, -O, 10M iter)

  요구사항 호출 (witness 동적)        : ~30 ms
  익스텐션 함수 호출 (정적, 인라인 X)  : ~15 ms
  익스텐션 함수 호출 (정적, 인라인 O)  :  ~3 ms

성능만 보면 익스텐션 정적 디스패치가 빠르지만,
디스패치 모델이 사용자의 의도와 어긋날 때 발생하는 *논리 버그* 비용이
성능 이득을 압도한다.

핵심:
  - 알고리듬을 표준 구현으로 고정하고 싶다 → 익스텐션 전용 (성능 이득)
  - 채택 타입이 오버라이드해야 한다 → 요구사항으로 선언 (안전성)
  - 둘 다 필요하면 요구사항 + 익스텐션 기본 구현
```

---

## 🤔 트레이드오프

```
익스텐션 정적 디스패치의 이득
  ✅ 호출 비용 최소화 (인라인 가능)
  ✅ 알고리듬 일관성 (오버라이드 불가)
  ✅ 라이브러리 작성자의 의도 보호 (Sequence/Collection의 패턴)

비용
  ❌ "오버라이드되리라" 직관과 어긋남
  ❌ 다형성 의도가 있을 때 미묘한 버그
  ❌ 같은 인스턴스가 호출 컨텍스트에 따라 다른 함수를 부르는 비대칭

요구사항 동적 디스패치의 이득
  ✅ 채택 타입의 오버라이드 보장
  ✅ 직관과 일치
  ✅ 기본 구현을 익스텐션에 두면 옵셔널 요구사항처럼 동작

비용
  ❌ witness table 슬롯 추가 (ABI 영향)
  ❌ 요구사항이 많아지면 채택 비용 증가
  ❌ witness 룩업 오버헤드 (특수화/인라인되면 사라지지만)

설계 가이드
  "오버라이드되어야 한다" → 요구사항 + 익스텐션 기본 구현
  "표준 알고리듬을 고정한다" → 익스텐션 전용 (의도적 정적)
  "성능 핫패스" → 가능하면 some/제네릭으로 호출 측 정적화
```

---

## 📌 핵심 정리

```
디스패치 결정의 황금 규칙
  - witness table 슬롯에 있는 메서드 (요구사항) → 동적 디스패치
  - 익스텐션 전용 메서드                       → 정적 디스패치

함정의 정체
  같은 시그니처의 함수가 두 곳에 있어도 (익스텐션 + 채택 타입)
  요구사항이 아니면 채택 타입의 함수는 호출되지 않을 수 있음
  → 호출 지점의 정적 타입이 결정 기준

같은 인스턴스, 다른 호출
  let d = Dog()           // 정적 타입 Dog → Dog.method
  let a: Animal = d       // 정적 타입 Animal
  a.method()              // 요구사항이면 Dog.method (동적)
                          // 아니면 익스텐션 기본 구현 (정적)

표준 라이브러리의 활용
  Sequence.contains       익스텐션 (기본은 선형 탐색)
  Set.contains            요구사항 오버라이드 (해시 룩업)
  → 알고리듬 일관성과 최적화 훅의 조화

안전한 설계
  오버라이드되어야 한다       → 요구사항으로 선언
  표준 알고리듬을 고정한다    → 익스텐션 전용
  같은 시그니처 중복 시       → 컴파일러 경고를 신호로 받아들이고 재설계

다음 문서 예고
  07 → 디스패치를 어떻게 측정하는가
       SIL/어셈블리로 어떤 디스패치인지 식별
       마이크로벤치로 각 디스패치 비용 정량화
```

---

## 🤔 생각해볼 문제

**Q1.** 표준 라이브러리의 `Sequence`는 `contains(_:)`를 어떻게 정의하고 있을까? 그리고 `Set`이 `contains`를 *해시 룩업*으로 처리하려면 어떤 설계 결정이 필요한가?

**Q2.** 다음 코드가 의도와 다르게 동작한다. 무엇이 잘못되었고, 어떻게 고칠 수 있는가?

```swift
protocol Logger { }
extension Logger {
    func log(_ message: String) {
        print("[LOG] \(message)")
    }
}

struct FileLogger: Logger {
    let path: String
    func log(_ message: String) {
        // 파일에 쓰는 구현
        FileManager.default.createFile(atPath: path, contents: Data(message.utf8))
    }
}

func write(_ l: Logger, message: String) {
    l.log(message)   // 의도: FileLogger.log가 불려야 함
}

write(FileLogger(path: "/tmp/log"), message: "hello")
// 실제: 파일에 안 써짐, 그냥 print만 됨
```

**Q3.** "익스텐션 전용 함수가 정적 디스패치된다"는 설계는 *Swift의 결함*인가, *명시적 트레이드오프*인가? 양쪽 입장을 정리하라.

> 💡 **해설**
>
> **Q1.** `Sequence`의 `contains(_:)`는 *익스텐션의 기본 구현*으로 *Equatable Element를 가정한 선형 탐색*으로 정의되어 있다. 요구사항이 아니다. 그렇다면 `Set.contains`가 어떻게 해시 룩업으로 빠를까? 답은 *`Set` 자체가 별도의 `contains(_:)`를 자신의 메서드로 정의*하기 때문이다. `Set.contains`는 Set 타입에서 호출하면 *Set.contains*가 직접 불리고(정적 디스패치, 해시 룩업), `Sequence`로 업캐스팅된 변수에서 호출하면 익스텐션의 *선형 탐색* 기본 구현이 불린다. 사용자가 `let s: any Sequence = mySet; s.contains(...)`로 부르면 의도와 달리 O(n)이 되는 함정이 여기서 발생한다. 안전한 보장을 위해서는 (1) `SetAlgebra` 같은 *별도 프로토콜*에서 `contains`를 요구사항으로 만들거나, (2) 호출 측이 `Set`의 정적 타입을 유지하는 것이 필요하다. 실제로 표준 라이브러리는 `SetAlgebra.contains`를 요구사항으로 두어 이 함정을 부분적으로 해결한다.
>
> **Q2.** 문제는 `Logger`가 `log`를 *요구사항으로 선언하지 않았다*는 것이다. `Logger`는 빈 프로토콜이고 `log`는 익스텐션 전용 함수다. `write(_ l: Logger, ...)`의 정적 타입은 `Logger`이므로 `l.log(...)`는 정적 디스패치로 *익스텐션의 기본 구현*을 호출한다. `FileLogger.log`는 호출되지 않는다. 컴파일러는 "instance method 'log' nearly matches an optional requirement"라는 경고를 띄울 수 있지만 에러는 아니다. 고치는 방법은 `Logger`에 `func log(_ message: String)`을 *요구사항으로 명시*하는 것이다. 이렇게 하면 witness table 슬롯이 생기고, FileLogger의 `log`가 슬롯을 채워 동적 디스패치 대상이 된다.
>
> **Q3.** *결함 입장*: 사용자의 직관은 "오버라이드된다"이고, *호출 컨텍스트의 정적 타입에 따라 다른 함수가 호출*되는 비대칭은 미묘한 버그를 만든다. Swift가 익스텐션 전용 함수에도 동적 디스패치를 적용하면(예: 모든 익스텐션 메서드를 witness table에 등록) 직관과 동작이 일치한다. 자바의 default 메서드가 인터페이스 차원에서 오버라이드 가능한 것과 같은 방식이다. *트레이드오프 입장*: 모든 익스텐션을 동적 디스패치 대상으로 만들면 (1) 인라인/특수화 차단으로 성능 저하, (2) 알고리듬 일관성을 강제할 수단 상실(`Sequence.map`의 의미가 채택 타입마다 달라질 수 있음), (3) witness table 크기와 ABI 영향 증가, (4) 라이브러리 작성자가 "이 알고리듬은 표준 구현으로 고정한다"고 선언할 수단 부재. Swift는 명시적으로 *요구사항 = 동적, 익스텐션 = 정적*을 선택해 라이브러리 작성자에게 *오버라이드 가능성을 명시적으로 선택*하게 했다. 그 대가로 사용자의 직관을 잠시 어기지만, *경고로 신호*를 보내고, *습관적 패턴(요구사항 + 익스텐션 기본 구현)*으로 함정을 회피하도록 안내한다. 결함보다는 *Swift의 zero-cost 추상화 모델을 위한 명시적 트레이드오프*로 보는 것이 정확하다.

---

<div align="center">

**[⬅️ 이전: some vs any](./05-some-vs-any.md)** | **[다음: 디스패치 측정 ➡️](./07-measuring-dispatch.md)**

</div>
