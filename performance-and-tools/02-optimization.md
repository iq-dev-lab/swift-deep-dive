# 최적화 — `-O`가 SIL에 정확히 무엇을 하는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `-Onone`, `-O`, `-Osize`는 어떤 패스 집합을 활성화하는가? 셋의 차이는 단순한 "스위치 하나" 인가?
- 인라이닝은 ARC 제거와 어떤 관계가 있는가? 왜 인라인 없이는 retain/release가 잘 안 사라지는가?
- 제네릭 특수화(`[specialized]`)는 SIL에서 어떻게 나타나며, 언제 발동하지 않는가?
- SROA(Scalar Replacement of Aggregates)는 옵셔널과 튜플의 표현을 어떻게 바꾸는가?
- "릴리즈 빌드는 알아서 빠르겠지"가 거짓이 되는 시나리오는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: ARC와 디스패치는 "보수적으로" 삽입된다

Chapter 7-01에서 본 canonical SIL은 ARC와 디스패치를 **안전하게** 표현합니다. 컴파일러는 "이 retain이 정말 필요한가?"를 매번 의심하지 않고, 의미상 필요할 수 있는 모든 곳에 retain/release를 삽입합니다. 그래야 정확성이 보장되기 때문입니다.

그 결과 canonical SIL은 종종 다음 같은 형태를 띱니다.

```
%0 = alloc_ref $Box
strong_retain %0 : $Box      // ← 필요한가?
%fn = function_ref @use
%r = apply %fn(%0)
strong_release %0 : $Box     // ← 위 retain과 페어
strong_release %0 : $Box     // ← 스코프 종료 release
```

이 retain/release 페어가 **실제로 카운트에 의미 있는 영향을 주지 않는다면** — 즉 두 release 사이에 카운트가 0이 될 가능성이 없다면 — 둘 다 제거해도 안전합니다. 이런 식의 "안전한 제거"가 컴파일러 최적화 패스의 일입니다.

마찬가지로 `witness_method` 호출도 컴파일러가 정적으로 conformance를 알 수 있다면 `function_ref`로 풀 수 있고, 함수 호출 자체도 본문이 작다면 인라인할 수 있습니다. 이 모든 결정을 모아둔 것이 `-O` 옵션입니다.

```
최적화 패스의 카테고리 (단순화):

  [의미 보존 변환]
    인라이닝 (Inliner)
    함수 시그니처 최적화 (Function Signature Opt)
    제네릭 특수화 (Generic Specializer)

  [ARC 최적화]
    redundant retain/release 제거 (ARC Code Motion)
    함수 시그니처에서 owned → guaranteed 변환

  [표현 최적화]
    SROA (집합 타입을 스칼라들로 분해)
    Dead Code Elimination
    Constant Folding

  [디스패치 최적화]
    Devirtualizer (vtable/witness 호출을 정적 호출로 변환)
    Existential Specializer (any → some으로 풀기)
```

`-O`는 단순한 토글이 아니라 이 모든 패스의 시퀀스를 활성화하는 명령입니다.

---

## 😱 잘못된 이해

### Before: "릴리즈 빌드면 알아서 빠르다"

```swift
// ❌ 잘못된 이해
// "Xcode에서 Release 스킴으로 빌드하면 컴파일러가 알아서 다 최적화한다"
// "내가 짠 코드의 성능 특성을 따로 신경 쓸 필요 없다"

// ✅ 실제:
// -O는 단형화·인라인·ARC 제거를 *가능한 한* 수행하지만,
// 모듈 경계, public 함수, @inlinable이 아닌 호출, existential 사용 등의
// 조건이 끼면 최적화가 적용되지 않는다.
// "릴리즈 빌드가 빠르다"는 *조건부 진실*이지 자동이 아니다.
// 그 조건을 만들지 못한 코드는 릴리즈 빌드도 디버그만큼 느릴 수 있다.
```

### Before: "인라인은 코드 크기와의 트레이드오프일 뿐이다"

```swift
// ❌ 잘못된 이해
// "인라인은 함수 호출 비용을 없애는 것"

// ✅ 실제:
// Swift에서 인라인의 가장 큰 효과는 호출 비용 제거가 아니라
// "호출 지점의 컨텍스트에서 ARC와 디스패치를 재분석할 기회"를 만드는 것이다.
// 인라인되지 않으면 컴파일러는 "이 함수가 인자를 어떻게 사용할지" 모르므로
// 안전을 위해 retain/release를 페어로 넣어둔다.
// 인라인 후에는 사용 패턴이 보이므로 페어가 제거된다.
// 즉 인라인은 "다른 최적화의 게이트키퍼"다.
```

### Before: "제네릭은 항상 zero-cost로 풀린다"

```swift
// ❌ 잘못된 이해
// "<T: P>를 쓰면 컴파일러가 항상 특수화해서 비용이 사라진다"

// ✅ 실제:
// 특수화는 호출 지점과 함수 정의가 *같은 컴파일 단위*(모듈)에 있을 때 일어난다.
// 다른 모듈의 generic public 함수는 기본적으로 특수화되지 않는다.
// 호출하는 쪽 모듈은 정의를 볼 수 없으므로 특수화된 사본을 만들 수 없고,
// 정의가 있는 모듈은 어떤 타입으로 호출될지 모르므로 사본을 만들 수 없다.
// 이 함정을 풀려면 @inlinable 또는 @_specialize 어트리뷰트가 필요하다.
```

---

## ✨ 올바른 이해와 패턴

### After: `-O`의 SIL은 "diff로" 읽는다

`-O`의 SIL을 그 자체로 읽는 것은 비효율적입니다. 인라인 결과로 함수가 통합되고 변수 이름이 사라져 본문이 낯설어지기 때문입니다. 대신 다음 워크플로우가 가장 효과적입니다.

```
[1] -Onone SIL을 먼저 본다 — 컴파일러의 *결정*을 본다
[2] -O SIL을 본다 — 무엇이 *살아남았는가*를 본다
[3] 두 SIL을 diff한다 — 무엇이 사라졌는지, 무엇이 합쳐졌는지가 보인다
[4] 사라진 인스트럭션을 보며 어떤 패스가 동작했는지 추론
```

`witness_method`가 `function_ref`가 되었다 → Devirtualizer 또는 Generic Specializer.
`strong_retain`/`strong_release` 페어가 사라졌다 → ARC Optimizer.
함수 자체가 사라졌다 → Inliner.

### After: 최적화를 "유도"하는 어트리뷰트들

Swift는 컴파일러가 최적화를 발동하기 어려운 상황에 대비해 명시적 힌트를 제공합니다.

```swift
@inlinable
public func map<T, U>(_ xs: [T], _ f: (T) -> U) -> [U] {
    // 본문이 외부 모듈에서도 보이므로 특수화 가능
}

@_specialize(where T == Int)
public func process<T: Numeric>(_ x: T) -> T {
    // Int에 대한 특수화 사본이 미리 생성됨
}

@inline(__always)
func criticalPath(_ x: Int) -> Int {
    // 컴파일러에 인라인을 강하게 권고
}

@_optimize(none)
func benchmarkTarget() {
    // 이 함수만큼은 최적화하지 않음 (벤치마크 측정에 유용)
}
```

이 어트리뷰트들은 "컴파일러가 하지 못하는 결정"을 사용자가 보강하는 도구이며, SIL을 읽을 줄 알면 어디서 필요한지 정확히 판단할 수 있습니다.

---

## 🔬 내부 동작 원리 — 주요 패스의 메커니즘

### 1. Inliner — 다른 모든 최적화의 게이트키퍼

인라이너는 호출 지점에 함수 본문을 그대로 복사해 넣는 패스입니다. 단순해 보이지만, 그 결과로 다른 모든 패스의 분석 정확도가 크게 올라갑니다.

```
인라인 전:
  // caller
  %r = apply %f(%x)        // %x가 어떻게 쓰일지 caller는 모름
  strong_release %x        // 안전을 위한 release

  // f의 본문은 별도 함수에 있음
  func f(_ p: P) { ... }

인라인 후:
  // caller (f의 본문이 통합됨)
  // %x를 어떻게 쓰는지 모두 보임
  ... (f의 본문) ...
  // ARC 분석기가 "이 retain/release는 불필요"라고 판단 가능
```

Swift 컴파일러의 인라이너는 단순 휴리스틱이 아니라 **이익(benefit) vs 비용(cost)** 모델을 씁니다. 함수 본문이 작거나, 인라인 후 ARC가 제거될 가능성이 높거나, 디스패치를 정적으로 풀 수 있을 때 인라인이 발동합니다. `@inline(__always)`는 이 휴리스틱을 무시하도록 강제합니다.

### 2. ARC Optimizer — retain/release 페어의 안전한 제거

ARC 최적화는 두 가지 핵심 변환을 수행합니다.

**a. Redundant retain/release 제거**: 한 변수에 대해 `retain` 다음 `release`가 곧바로 등장하고, 그 사이에 카운트가 0이 될 가능성이 없다면 둘 다 제거할 수 있습니다.

```
변환 전:
  strong_retain %0 : $Node
  // 그 사이 다른 카운트 조작 없음
  strong_release %0 : $Node

변환 후:
  // 두 줄 모두 제거
```

**b. ARC Code Motion**: retain을 release 직전까지 미루거나, release를 retain 직후까지 당겨 페어를 인접하게 만든 뒤 위의 규칙으로 제거합니다.

이 패스가 효과적으로 동작하려면 인라이너가 먼저 함수 경계를 허물어 두어야 합니다. 그래서 인라이너가 "게이트키퍼" 라고 불립니다.

### 3. Generic Specializer — 단형화

제네릭 함수가 구체 타입으로 호출되는 지점이 같은 모듈에서 보이면, 컴파일러는 그 타입에 특수화된 사본을 만듭니다.

```swift
func double<T: Numeric>(_ x: T) -> T { x + x }

let r1 = double(3)        // Int 특수화
let r2 = double(3.14)     // Double 특수화
```

SIL에서는 다음과 같은 모양으로 나타납니다.

```
sil @$s6demo016doubleyxxAA7NumericRzlF : ...      // 원본 제네릭
sil shared [specialized] @$s6demo016doubleySiSiF : ...   // Int 특수화
sil shared [specialized] @$s6demo016doubleySdSdF : ...   // Double 특수화
```

`[specialized]` 어트리뷰트가 보이면 특수화 사본이 만들어진 것이고, 호출 지점은 원본 제네릭이 아닌 특수화 사본을 `function_ref`로 가리킵니다. 이 한 줄이 zero-cost 추상화의 증거입니다.

### 4. Devirtualizer — 디스패치를 정적으로 풀기

`class_method`나 `witness_method`로 표현된 동적 호출도, 컴파일러가 정적으로 구체 타입을 알 수 있다면 `function_ref`로 풀 수 있습니다.

```
변환 전:
  %m = class_method %obj : $Dog, #Animal.speak : (Animal) -> () -> ()
  apply %m(%obj)

변환 후 (Devirtualizer):
  %m = function_ref @$s4main3Dog5speakyyF
  apply %m(%obj)
```

이 변환의 조건은 `final` 클래스이거나, 호출자에서 구체 타입이 추론 가능하거나(클래스 전용 모듈, sealed 동작 등), `@objc` 가 아닌 경우입니다. `final` 키워드 한 줄이 종종 큰 성능 차이를 만드는 이유가 여기 있습니다.

### 5. SROA — 집합 타입을 스칼라로 분해

`Optional<Int>`, 튜플, 작은 struct는 SIL에서는 `struct`/`tuple` 인스트럭션으로 표현되지만, SROA(Scalar Replacement of Aggregates) 패스가 동작하면 이 집합 타입을 각 필드로 분해해 별도의 SSA 값으로 다룹니다. 이 변환 덕에 옵셔널의 박싱이 사라지거나, 튜플 반환의 메모리 복사가 레지스터 전달로 바뀝니다.

```
변환 전:
  %opt = enum $Optional<Int>, #Optional.some!enumelt, %x : $Int
  %extracted = unchecked_enum_data %opt : $Optional<Int>, #Optional.some

변환 후 (SROA + 후속 패스):
  // %opt와 %extracted가 사라지고 %x를 직접 사용
```

이 패스는 ARC와도 상호작용해, 옵셔널 안의 참조에 대한 retain/release를 별도로 분석할 수 있게 해줍니다.

---

## 💻 실험으로 확인하기

### 실험 1: 인라인이 ARC를 제거하는 순간

```swift
// demo04.swift
class Box { var value = 0 }

@inline(never)
func bump(_ b: Box) {
    b.value += 1
}

func test() {
    let b = Box()
    bump(b)
    bump(b)
}
```

```bash
swiftc -emit-sil -Onone demo04.swift | swift demangle | grep -E 'strong_(retain|release)' | wc -l
swiftc -emit-sil -O     demo04.swift | swift demangle | grep -E 'strong_(retain|release)' | wc -l
```

`@inline(never)` 어트리뷰트로 `bump` 인라인을 막아두면 `-O`로 빌드해도 retain/release가 상당수 살아남습니다. 어트리뷰트를 제거하면 인라인 후 ARC가 거의 모두 사라집니다. **인라인이 ARC 제거의 전제조건**이라는 사실을 한 실험으로 확인할 수 있습니다.

### 실험 2: 모듈 경계가 특수화를 막는 시나리오

두 개의 파일로 모듈을 흉내냅니다.

```swift
// LibA.swift
public protocol Numeric2 { static func + (a: Self, b: Self) -> Self }
extension Int: Numeric2 {}

public func slowDouble<T: Numeric2>(_ x: T) -> T { x + x }

@inlinable
public func fastDouble<T: Numeric2>(_ x: T) -> T { x + x }
```

```swift
// Main.swift
let r1 = slowDouble(3)
let r2 = fastDouble(3)
```

두 함수의 SIL을 비교하면, `slowDouble`은 호출 지점에서 여전히 제네릭 호출 규약을 거치지만 `fastDouble`은 본문이 호출 측에서 가시화되어 특수화·인라인 모두 발동합니다.

```bash
swiftc -emit-sil -O -module-name LibA -emit-module LibA.swift -o LibA.o
swiftc -emit-sil -O -I . Main.swift | swift demangle | grep -E 'specialized|fastDouble|slowDouble'
```

### 실험 3: Devirtualization과 `final`의 효과

```swift
// demo05.swift
class Base {
    func foo() -> Int { 1 }
}

final class FinalSub: Base {
    override func foo() -> Int { 2 }
}

func useBase(_ o: Base) -> Int { o.foo() }
func useFinal(_ o: FinalSub) -> Int { o.foo() }
```

```bash
swiftc -emit-sil -O demo05.swift | swift demangle | grep -E 'class_method|function_ref' | head
```

`useFinal`의 본문에서는 `class_method`가 없거나 `function_ref`로 풀려 있고, `useBase`는 여전히 `class_method`를 사용합니다. `final` 키워드 한 줄이 디스패치의 종류를 바꾸는 모습이 보입니다.

### 실험 4: -Onone vs -O 어셈블리 비교

```bash
swiftc -emit-assembly -Onone demo05.swift > asm_debug.s
swiftc -emit-assembly -O     demo05.swift > asm_optimized.s

wc -l asm_*.s
grep -c 'call\|bl' asm_*.s
```

`-O` 쪽의 명령어 수가 보통 절반 이하로 줄고, 함수 호출 명령(`call`, `bl`)이 크게 감소한 것이 보입니다. 줄어든 호출이 인라인되거나 특수화로 정적 호출로 바뀐 결과입니다.

---

## 📊 측정

```
demo05.swift 기준 (대략적 값, Swift 6.x):

  SIL 라인 수
    -Onone : ~600
    -O     : ~120

  retain/release 개수 (간단한 클래스 사용 함수)
    -Onone : 8회
    -O     : 0~1회 (대부분 페어 제거)

  디스패치 (final 클래스 메서드)
    -Onone : class_method → apply
    -O     : function_ref → apply (Devirtualizer 효과)

  인라인 후 함수 수
    -Onone : 10개
    -O     : 3개 (작은 함수는 호출자에 흡수)

-Osize vs -O:
  -Osize는 인라인 임계값을 낮춰 코드 크기를 우선
  → SIL 라인 수는 -O보다 다소 많을 수 있고,
    실행 속도는 -O 대비 5~15% 정도 느릴 수 있다.
  → 라이브러리·임베디드 환경에서 유용.

핵심 관찰:
  같은 코드가 -O 하나로 4~5배 작은 SIL이 되고
  retain/release가 거의 모두 사라지는 것이
  "ARC가 GC만큼 비용을 만들지 않는" 메커니즘의 핵심.
  단, 이 모든 이득은 *인라인이 가능한 코드 구조* 위에서만 발현된다.
```

---

## 🤔 트레이드오프

```
-O를 켜는 것 자체는 무료가 아니다:

  컴파일 시간
    인라인·특수화·디버치는 모두 함수마다 분석이 필요
    → 큰 프로젝트의 -O 빌드는 -Onone보다 5~10배 느릴 수 있다

  바이너리 크기
    인라인은 코드 복제를 만든다
    제네릭 특수화는 타입별 사본을 만든다
    → -O로 빌드한 바이너리가 -Onone보다 클 수 있다
    → -Osize는 이 둘 사이의 절충

  디버깅
    인라인된 함수는 스택 트레이스에서 사라진다
    SIL의 변수 이름이 사라져 추적이 어려워진다
    → 디버그 빌드는 -Onone, 릴리즈 빌드는 -O가 표준

  최적화의 의외성
    @inlinable이 없는 외부 모듈 함수는 특수화되지 않는다
    @objc 메서드는 devirtualize되지 않는다
    클로저가 escape하면 인라인되지 않을 수 있다
    → "릴리즈는 알아서 빠르다"는 보장이 아니다

  레이블링이 필요한 이유
    중요한 핫패스에는 @inlinable, @inline(__always), @_specialize를
    적극적으로 사용해 최적화 발동을 보장한다
    중요한 벤치마크 타겟에는 @_optimize(none)을 써서
    최적화에 의해 사라지지 않도록 보호한다
```

`-O`는 마법이 아닙니다. 컴파일러가 "안전하다고 증명할 수 있는" 결정만 수행합니다. 안전 증명이 어려운 코드 구조(public 제네릭, escaping closure, dynamic dispatch가 필요한 다형성)에서는 사용자가 어트리뷰트로 보강해야 합니다.

---

## 📌 핵심 정리

`-O`는 단일 스위치가 아니라 인라이너, ARC Optimizer, Generic Specializer, Devirtualizer, SROA 같은 여러 패스의 시퀀스를 활성화하는 명령입니다. 각 패스는 SIL의 특정한 패턴을 다른 패턴으로 변환하며, 그 결과를 `-Onone` SIL과 diff하면 무엇이 사라지고 무엇이 합쳐졌는지가 정확히 보입니다.

인라이너는 다른 모든 최적화의 게이트키퍼입니다. 인라인이 되어야 호출 지점의 컨텍스트에서 ARC를 재분석할 수 있고, 그래야 redundant retain/release 페어가 제거됩니다. 제네릭 특수화는 모듈 경계를 만나면 멈추므로, 라이브러리 API에는 `@inlinable`이나 `@_specialize`로 명시적 힌트를 제공해야 합니다. 디바치는 `final`이나 정적 타입 추론이 가능한 호출에서만 동작하며, 어셈블리에서 `call`/`bl` 명령의 감소로 그 효과가 드러납니다.

릴리즈 빌드가 "알아서 빠르다"는 보장은 코드 구조가 최적화 가능한 형태일 때만 성립합니다. 그 조건을 SIL로 검증하고, 부족한 부분을 어트리뷰트로 보강하는 능력이 Swift 성능 작업의 핵심입니다. 다음 문서에서는 SIL이 답해주지 못하는 "실제 시간이 어디로 가는가" 라는 질문을 Instruments로 추적합니다.

---

## 🤔 생각해볼 문제

**Q1.** `-O`로 빌드한 SIL에서 `[specialized]` 어트리뷰트를 가진 함수가 보이지 않는다면, 어떤 가능성을 의심해야 하는가? 무엇을 추가하면 특수화가 발동되는가?

**Q2.** `@inline(__always)`를 모든 함수에 붙이면 모든 최적화가 발동되어 코드가 무조건 빨라지는가? 그렇지 않다면 왜인가?

**Q3.** ARC Optimizer가 retain/release 페어를 제거할 때, "그 사이에 카운트가 0이 될 가능성이 없는지"를 어떻게 증명하는가? 어떤 코드 패턴이 이 증명을 무력화하는가?

> 💡 **해설**
>
> **Q1.** 첫째 가능성은 호출 지점과 함수 정의가 **다른 모듈**에 있어 특수화가 불가능한 경우입니다. 라이브러리에서 정의된 `public func` 제네릭은 기본적으로 본문이 외부에 노출되지 않으므로 사용자 모듈에서 특수화 사본을 만들 수 없습니다. 해결책은 함수에 `@inlinable`을 붙여 본문을 외부에 노출시키는 것입니다. 둘째 가능성은 함수가 너무 커서 인라인 임계값을 넘는 경우입니다 — 특수화는 이익 분석을 통과해야 발동하므로, 큰 본문은 자동으로는 특수화되지 않을 수 있습니다. 이 경우 `@_specialize(where T == Int)` 같은 어트리뷰트로 컴파일 타임에 미리 특정 타입의 사본을 생성하도록 강제합니다. 셋째 가능성은 호출 지점에서 타입이 정적으로 확정되지 않은 경우입니다 — `any P` 같은 existential을 거치면 컴파일러는 어떤 구체 타입에 특수화할지 알 수 없습니다.
>
> **Q2.** 아닙니다. 인라인의 비용은 "코드 복제"입니다. 모든 함수를 인라인하면 바이너리 크기가 폭발적으로 늘어나고, instruction cache 미스가 증가해 오히려 느려질 수 있습니다. 또 큰 함수를 매 호출 지점에 인라인하면 컴파일러의 후속 분석(예: 레지스터 할당, 분기 예측 힌트)이 더 어려워지는 경우도 있습니다. 그래서 `@inline(__always)`는 "정말로 작고 핫패스에서 호출되며 인라인이 이익을 만든다고 확신할 때" 사용해야 합니다. 일반적으로는 컴파일러의 휴리스틱이 충분히 똑똑하므로 이 어트리뷰트는 예외적으로 써야 하고, 효과는 SIL/어셈블리로 검증해야 합니다.
>
> **Q3.** ARC Optimizer는 retain과 release 사이의 모든 인스트럭션을 검사해 "이 사이에 카운트를 변경할 수 있는 작업이 있는가"를 분석합니다. 함수 호출 중 `@owned` 인자로 넘기는 호출이 있다면 그 호출 내부에서 release가 일어날 수 있으므로 안전하지 않습니다. 다른 변수에 대입하는 작업도 마찬가지로 카운트 흐름을 바꿉니다. 가장 강력하게 이 증명을 무력화하는 코드 패턴은 **클로저로 캡처되어 escape하는 경우** 입니다. 클로저가 escape하면 그 변수의 생존 기간이 컴파일러가 알 수 없는 영역으로 확장되므로, 해당 변수에 대한 retain은 보수적으로 보존되어야 합니다. 또 `withUnsafePointer` 같은 unsafe API를 통과하면 컴파일러는 포인터가 무엇을 할지 모르므로 분석을 포기합니다. ARC가 사라지지 않는 경우의 대부분은 이 두 패턴 중 하나입니다.

---

<div align="center">

**[⬅️ 이전: SIL 읽기](./01-reading-sil.md)** | **[다음: Instruments ➡️](./03-instruments.md)**

</div>
