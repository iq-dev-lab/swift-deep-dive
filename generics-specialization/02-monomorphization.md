# 단형화(Specialization) — 컴파일러가 타입별 전용 함수를 찍어내는 방식

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "제네릭은 zero-cost"라는 말은 어떤 컴파일러 동작에 근거하는가?
- SIL의 `[specialized]` 어트리뷰트는 무엇을 의미하며, 어떤 함수에 붙는가?
- `generic_specialize` 인스트럭션은 호출 지점에서 어떤 변환을 일으키는가?
- 단형화가 일어나기 위한 세 가지 조건은 무엇인가?
- Rust의 monomorphization과 Swift의 specialization은 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 비특수화 제네릭은 zero-cost가 아니다

```swift
// 제네릭 함수
func add<T: Numeric>(_ a: T, _ b: T) -> T { a + b }

let r = add(1, 2)
```

```
컴파일러가 아무것도 안 한다면:
  call add<T>(1, 2)
  → 함수는 T가 무엇인지 모르므로:
     [1] 인자를 포인터(@in_guaranteed)로 받음 → 메모리 우회
     [2] + 를 witness_method로 디스패치 → 간접 호출
     [3] T의 메타타입을 인자로 받음 → 추가 인자 + 스택 사용
  → 결과: Int끼리 단순 더하는 일에 10배 가까운 비용

그러나 Swift는 "추상화 비용이 없어야" 한다 — 적어도 작성자가 의도할 때는.

해결: 호출 지점에서 T가 정적으로 알려져 있다면
      컴파일러가 T = Int 로 굳힌 "특수화된 add"를 만든다.
      → add$specialized_Int(_:_:) 같은 함수가 자동 생성됨
      → 본문은 그냥 Int + Int → 빌트인 add 인스트럭션 한 줄
      → 호출 지점은 그 특수화 함수를 직접 호출
```

```
"단형화(monomorphization)"의 어원:
  poly-morphism (여러 형태) ↔ mono-morphism (한 형태)
  T를 콘크리트 타입으로 굳혀 "한 형태"만 갖게 만든다는 뜻
  Swift에서는 흔히 "specialization"이라 부른다 (동의어)
```

---

## 😱 잘못된 이해

### Before: Swift 제네릭은 항상 zero-cost다

```swift
// ❌ 잘못된 이해
// "Swift 컴파일러는 알아서 다 특수화해줘. 제네릭은 무료야."

// ✅ 실제:
// 특수화에는 조건이 있다:
//   [1] 호출 지점에서 T가 콘크리트 타입으로 결정되어야 함
//   [2] 컴파일러가 함수 본문을 볼 수 있어야 함
//   [3] 최적화 레벨이 -O여야 함 (-Onone에서는 거의 안 일어남)
// 한 조건이라도 빠지면 비특수화 경로(witness 전달)로 동작.
// 모듈 경계가 가장 흔한 함정 — 다음 모듈은 본문을 못 봄.
```

### Before: `[specialized]` 어트리뷰트는 우리가 붙이는 것

```swift
// ❌ 잘못된 이해
// "[specialized] 를 함수에 붙여서 특수화를 강제할 수 있다"

// ✅ 실제:
// SIL의 [specialized]는 컴파일러가 자동 생성한 함수에 붙이는 메타데이터.
// 사용자가 직접 붙이는 것이 아니다.
// 사용자가 특수화를 강제하고 싶다면:
//   @_specialize(where T == Int)
//   @_specialize(where T == String)
// 이런 어트리뷰트를 함수 선언에 붙인다 (밑줄 prefix — 내부 API).
// 그러면 SIL에 [specialized] 함수가 미리 생성된다.
```

### Before: 특수화는 호출 지점마다 무조건 일어난다

```swift
// ❌ 잘못된 이해 (Rust 모델과 혼동)
// "Rust처럼 컴파일러가 모든 호출 지점에 대해 특수화 함수를 만든다"

// ✅ 실제:
// Swift는 휴리스틱으로 특수화를 결정한다.
//   - 호출이 핫 패스로 추정되는가
//   - 본문이 너무 크지 않은가 (인라인 한계)
//   - 호출 지점이 본문에 접근 가능한가
// 같은 모듈 내 호출은 거의 항상 특수화되지만
// 모듈 경계 너머는 본문이 안 보이면 특수화 불가.
// Rust는 무조건 특수화 — 코드 크기 폭발 감수.
// Swift는 절충안 — 비특수화 함수도 ABI로 남겨둠.
```

---

## ✨ 올바른 이해와 패턴

### After: 특수화가 일어나는 3단계

```
[1] 호출 지점 분석
    add(1, 2) → 컴파일러는 T가 Int임을 알아냄

[2] 특수화 함수 생성 (없으면)
    sil shared [noinline] @specialized add<T>(_:_:) [with T = Int]
    → 본문이 T = Int 로 굳혀진 새 함수가 SIL 모듈에 추가됨

[3] 호출 지점 재작성
    원래: apply %add_generic<Int>(1, 2)
    변환: apply %add_Int_specialized(1, 2)
    → witness table 인자 제거, 인자 타입이 Int로 굳음
```

### After: SIL에서 보이는 특수화

```swift
// 원본
public func myMin<T: Comparable>(_ a: T, _ b: T) -> T {
    return a < b ? a : b
}
public let x = myMin(3, 5)
```

```
// -Onone SIL (비특수화, 비최적화)
sil [ossa] @$s4Demo5myMin_2bxx_xtSLRzlF :
    $@convention(thin) <T where T : Comparable> (@in_guaranteed T, @in_guaranteed T) -> @out T {
  ...
  %X = witness_method $T, #Comparable."<" :
       <Self where Self : Comparable> (Self.Type) -> (Self, Self) -> Bool ...
  ...
}

// -O SIL (특수화 생성됨)
sil shared [noinline] [signature_optimized_thunk]
    @$s4Demo5myMin_2bxx_xtSLRzlFSi_Tg5 : $@convention(thin) (Int, Int) -> Int {
  // T = Int 로 굳음. 인자가 값. witness_method 사라짐.
  %r = builtin "cmp_slt_Int64"(%0, %1) : $Builtin.Int1
  cond_br %r, bb_a, bb_b
  ...
}

// 함수 이름 끝의 "Si_Tg5":
//   Si = Swift Int (mangled 타입 인코딩)
//   Tg = Generic specialization
//   5  = generation/variant 번호
```

### After: `generic_specialize` 인스트럭션

```
SIL에는 특수화를 명시적으로 요청하는 인스트럭션이 있다.

원본 SIL (-Onone):
  %0 = function_ref @myMin : $@convention(thin) <T : Comparable> ...
  %1 = apply %0<Int>(%a, %b, ...) : ...

최적화 후 SIL:
  %0 = function_ref @myMin_specialized_Int : $@convention(thin) (Int, Int) -> Int
  %1 = apply %0(%a, %b) : ...

내부에서는 generic_specialize 패스가 다음 변환을 수행:
  function_ref %generic + apply %generic<Int>
  → function_ref %specialized + apply %specialized

SIL.rst 문서에 따르면 generic_specialize는 패스(pass)이며
인스트럭션 자체는 apply의 substitutions list로 표현된다.
```

### After: `@_specialize` 로 강제하기

```swift
// 라이브러리 작성자가 특수화를 미리 굽고 싶을 때
@_specialize(where T == Int)
@_specialize(where T == Double)
@_specialize(where T == String)
public func transform<T: Hashable>(_ x: T) -> T {
    return x
}

// → SIL 컴파일 시점에 [specialized] 변종들이 미리 생성됨
// → 다른 모듈에서 transform(42) 호출 시
//   본문 접근 없이도 transform_Int 직접 호출 가능
// → @inlinable의 대안 (본문 노출 없이 특수화 제공)
```

---

## 🔬 내부 동작 원리 — generic_specialize 패스 추적

### 1. SIL 옵티마이저의 generic_specialize 패스

```
파이프라인 단계:
  Raw SIL → Canonical SIL → SIL Optimizer → IRGen → LLVM IR

SIL Optimizer 내부에 GenericSpecializer라는 패스가 있다.
이 패스의 동작:

for each apply instruction A:
    if A is calling a generic function G:
        if all type substitutions are concrete (no remaining type variables):
            spec_name = mangle(G, substitutions)
            if spec_name not in module:
                clone G with substitutions applied → new function F
                F.attribute = [specialized]
                add F to module
            rewrite A: function_ref G → function_ref spec_name
            remove witness table arguments
```

### 2. Witness table 인자 제거

```swift
// 비특수화 ABI
@convention(thin) <T : Equatable> (@in_guaranteed T, @in_guaranteed T,
                                    Metadata<T>, WitnessTable<T : Equatable>) -> Bool

// 특수화 후 ABI (T = Int)
@convention(thin) (Int, Int) -> Bool

// 제거된 것:
//   - T 타입 파라미터 → Int로 굳음
//   - Metadata<T> 인자 → 불필요 (정적으로 안다)
//   - WitnessTable 인자 → 불필요 (== 가 builtin으로 변함)
//   - @in_guaranteed (포인터) → 값으로 (Int는 인라인)
```

### 3. 함수 본문의 inlining 결정

```swift
public func sumArray<T: Numeric>(_ xs: [T]) -> T {
    var s = T.zero
    for x in xs { s += x }
    return s
}

// 호출
let r = sumArray([1, 2, 3, 4, 5])
```

```
컴파일러 동작 (-O):
  [1] T = Int 로 특수화 생성:
      sil shared [noinline] @sumArray_specialized_Int : $([Int]) -> Int
  [2] 본문이 충분히 작으면 호출 지점에 직접 인라인:
      let r = sumArray([1,2,3,4,5])
      → let r = { var s = 0; for x in [...] { s += x }; return s }()
  [3] 더 나아가 [1,2,3,4,5]가 상수면 컴파일 시점 계산:
      let r = 15  // 컴파일 시 결정
```

### 4. 특수화가 실패하는 시나리오

```swift
// 시나리오 1: 모듈 경계 + @inlinable 없음
// LibraryModule:
public func foo<T>(_ x: T) -> T { x }  // 본문은 라이브러리만 본다

// AppModule:
let r = foo(42)
// → AppModule 컴파일러는 foo의 본문을 못 봄
// → 특수화 불가 → witness 전달 경로

// 시나리오 2: 동적으로 결정되는 T
func dispatch(_ value: Any) {
    if let x = value as? Int { foo(x) }
    // x는 Int지만 if 안에서 결정됨 → 특수화 가능
}

func dispatchAny(_ value: Any) {
    foo(value as! Comparable)
    // T = any Comparable → existential, 특수화 무의미
}

// 시나리오 3: 본문이 너무 큼
public func huge<T>(_ x: T) -> T {
    // 수백 줄... → 휴리스틱이 인라인 거부 → 특수화는 되지만 인라인은 안 됨
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 특수화 함수 직접 보기

```swift
// demo.swift
public func myMax<T: Comparable>(_ a: T, _ b: T) -> T {
    return a > b ? a : b
}
public let r1 = myMax(1, 2)
public let r2 = myMax(1.0, 2.0)
public let r3 = myMax("a", "b")
```

```bash
# -O 로 SIL 출력, demangle 적용
swiftc -emit-sil -O demo.swift | swift demangle > demo.sil

# 특수화 함수 검색
grep "\[specialized\]" demo.sil
# 결과:
#   sil shared [noinline] [specialized] @specialized Demo.myMax<A>(_:_:) [with A = Int]
#   sil shared [noinline] [specialized] @specialized Demo.myMax<A>(_:_:) [with A = Double]
#   sil shared [noinline] [specialized] @specialized Demo.myMax<A>(_:_:) [with A = String]

# 각 함수의 본문 확인
grep -A 10 "specialized.*A = Int" demo.sil
# → builtin "cmp_sgt_Int64" 같은 인스트럭션 보임
```

### 실험 2: @_specialize의 효과

```swift
// 일반 제네릭
public func generic<T>(_ x: T) -> T { x }

// 강제 특수화
@_specialize(where T == Int)
@_specialize(where T == Double)
public func specialized<T>(_ x: T) -> T { x }
```

```bash
swiftc -emit-sil -O demo.swift | swift demangle | grep -E "(generic|specialized)<" | head
# generic은 호출 지점에서만 특수화
# specialized는 미리 변종이 SIL에 굳혀져 있음
```

### 실험 3: 모듈 경계에서의 특수화 실패

```bash
# 라이브러리 모듈
mkdir Lib && cd Lib
cat > Lib.swift << 'EOF'
public func libFoo<T>(_ x: T) -> T { x }
EOF
swiftc -emit-library -emit-module -module-name Lib Lib.swift
cd ..

# 앱 모듈
cat > app.swift << 'EOF'
import Lib
public let r = libFoo(42)
EOF
swiftc -emit-sil -O -I Lib -L Lib -lLib app.swift | swift demangle | grep libFoo
# → 특수화 함수 없음, libFoo<T>의 비특수화 호출만 보임
# → 05 문서에서 @inlinable로 해결하는 방법
```

### 실험 4: SIL의 apply 인스트럭션 추적

```
비특수화 호출:
  %5 = function_ref @$s4Demo5myMaxyxx_xtSLRzlF : ...
  %6 = apply %5<Int>(%a, %b, %meta, %witness) : ...
                  ^^^^^             ^^^^^^^^^^
                  타입 substitution  witness table 인자

특수화 호출:
  %5 = function_ref @$s4Demo5myMaxyxx_xtSLRzlFSi_Tg5 : ...
  %6 = apply %5(%a, %b) : $@convention(thin) (Int, Int) -> Int
       ^^^^^^^^^^^^^^^
       substitution 없음, 인자 둘만
```

---

## 📊 측정

```
실험: myMax<T: Comparable>(_ a: T, _ b: T) -> T  를 Int에 대해 10억 번 호출

[비특수화 호출]                 어셈블리 ~ 15 줄/호출
  callq  myMax<T : Comparable>(...)
  내부: witness_method, in_guaranteed, metadata access
  실행 시간: ~ 4.2 sec

[특수화 호출, noinline]          어셈블리 ~ 4 줄/호출
  callq  myMax_Int_specialized
  내부: cmp + cmov
  실행 시간: ~ 0.6 sec  (7배 빠름)

[특수화 + 인라인]                어셈블리 ~ 2 줄/호출
  cmpq, cmovgq
  실행 시간: ~ 0.4 sec  (10배 빠름, 비제네릭 max와 동일)

코드 크기:
  비특수화만:                    1 함수 (300 B)
  특수화 (Int, Double, String):  4 함수 (1.2 KB)
  비교: Rust 같은 무차별 특수화는 호출 지점 수 만큼 폭증

요약: 특수화가 "추상화 비용 없음"의 정체.
      비특수화 경로도 박싱은 아니지만, 호출 비용은 분명히 있다.
      모듈 경계에서의 특수화 보장은 05 문서에서.
```

---

## 🤔 트레이드오프

```
특수화의 장점:
  ✅ 추상화 비용 제거 — 비제네릭 함수와 동일한 성능
  ✅ witness 호출 제거 — builtin/직접 호출로 인라인
  ✅ 호출자/피호출자 양쪽에서 더 많은 최적화 기회 (인라인, escape analysis)

단점:
  ❌ 바이너리 크기 증가 — 타입별 함수가 복제됨
  ❌ 컴파일 시간 증가
  ❌ 캐시 압박 (작은 함수가 여러 번 복제되면 I-cache 불리)
  ❌ 모듈 경계에서는 자동으로 일어나지 않음 → @inlinable / @_specialize 필요

Swift vs Rust 모델 비교:
  Rust:   호출 지점마다 무조건 특수화 (단형화의 극단)
          → 작은 한 라이브러리도 거대한 바이너리
  Swift:  비특수화 함수를 ABI로 보존
          → 호출 지점은 가능하면 특수화, 어쩔 수 없으면 비특수화 폴백
          → "ABI 안정성"을 위한 선택 — 라이브러리를 새로 컴파일하지 않아도 새 타입 지원

언제 특수화를 강제할 것인가:
  - 라이브러리 함수가 핫 패스에 있을 것이라 예측될 때 (@_specialize)
  - 공개 제네릭 함수의 본문이 작아 인라인 가치가 있을 때 (@inlinable)
  - 사용자 측 모듈에서 특수화가 안 되는데 성능이 중요할 때

언제 비특수화로 두는 것이 나은가:
  - 본문이 큰 함수 — 코드 크기 vs 성능 트레이드 불리
  - 거의 호출되지 않는 함수
  - ABI 안정성이 중요한 공개 API (특수화 강제는 ABI 변경)
```

---

## 📌 핵심 정리

```
단형화(specialization) = T를 콘크리트로 굳혀 전용 함수 생성
  generic_specialize 패스가 SIL 옵티마이저에서 수행
  결과 함수는 SIL에서 [specialized] 어트리뷰트를 가짐
  ABI에서 witness table 인자가 제거되고 인자가 값으로 직접 전달

조건 세 가지
  [1] 호출 지점에서 T가 콘크리트 (Any/existential 아님)
  [2] 호출자에게 함수 본문이 보임 (같은 모듈 / @inlinable / @_specialize)
  [3] 최적화 레벨 -O

핵심 SIL 표현
  비특수화: apply %f<Int>(%a, %b, %witness) : ...
  특수화:   apply %f_Int_specialized(%a, %b) : (Int, Int) -> Int
  Tg5 같은 mangled 접미사로 특수화 변종 식별

@_specialize / @inlinable 의 역할
  @_specialize(where T == X) — 특수화 변종을 미리 만들어 ABI에 굳힘
  @inlinable                — 본문을 호출자 모듈에 노출 (특수화 가능 만듦)
  자세한 활용은 05 문서

타 언어 비교
  Rust: 무차별 특수화 (단형화 강제, 코드 크기 폭발)
  C++:  template 인스턴스화 (헤더에 본문 노출)
  Java: 타입 소거 (특수화 없음, 박싱 발생)
  Swift: 절충 — 비특수화 ABI 유지 + 가능한 곳에서 특수화

다음 문서 예고
  03 → 같은 인터페이스를 정적(<T: P>)으로 vs 동적(any P)으로 처리하는 트레이드오프
       특수화의 반대편에 있는 existential 모델을 본격적으로 본다
```

---

## 🤔 생각해볼 문제

**Q1.** Swift가 Rust처럼 "무차별 특수화"를 택하지 않은 이유는 무엇인가? Swift가 라이브러리 생태계에서 보존하려는 속성은 무엇인가?

**Q2.** `@_specialize(where T == Int)`을 붙인 함수와 `@inlinable` 만 붙인 함수는 다른 모듈에서 호출될 때 어떤 차이를 만드는가?

**Q3.** 다음 코드에서 특수화가 일어나지 않는 시나리오를 셋 이상 들고, 각각의 이유를 설명하라.
```swift
public func sortInPlace<T: Comparable>(_ xs: inout [T]) { xs.sort() }
```

> 💡 **해설**
>
> **Q1.** Rust의 단형화는 단순하고 성능이 매우 예측 가능하지만 세 가지 비용을 강제한다. (1) 코드 크기 폭발 — 사용된 타입 수에 비례해 함수가 복제된다. (2) 컴파일 시간 증가 — 각 변종을 따로 LLVM이 처리한다. (3) ABI 비안정성 — 라이브러리가 새 타입의 호출자를 위해 변종을 미리 가질 방법이 없어, 사용자가 라이브러리 코드를 다시 컴파일해야 한다. Swift는 Objective-C 시대부터 "동적 라이브러리 + 안정 ABI" 생태계를 가지고 있었고, iOS/macOS SDK의 표준 라이브러리는 OS 함께 배포되어야 했다. 따라서 Swift는 "비특수화 함수 = ABI 안정 함수"라는 모델을 유지해야 했다. 사용자가 새 타입으로 표준 라이브러리 제네릭을 호출하더라도 다시 컴파일된 stdlib이 필요하지 않다 — 비특수화 경로가 폴백으로 항상 존재한다. 동시에 같은 모듈 내 / @inlinable / @_specialize 표시된 함수는 특수화되어 Rust 수준의 성능을 낸다. 이 절충이 Swift가 "iOS 시스템 언어이면서 추상화 비용도 낮은" 위치를 잡는 핵심 설계 결정이다.
>
> **Q2.** 두 어트리뷰트는 모듈 경계에서 특수화를 가능하게 한다는 공통점이 있지만 방식이 다르다. `@inlinable`은 함수의 SIL 본문을 모듈 인터페이스에 노출한다. 결과적으로 호출자 모듈은 호출 지점에서 본문을 보고 자체적으로 특수화하거나 인라인한다. 모든 T에 대해 동작하고, 새 타입을 호출자가 도입해도 작동한다. 단 본문이 인터페이스의 일부가 되므로 본문을 바꾸면 ABI 호환성이 깨질 위험이 있다. `@_specialize`는 라이브러리 측에서 특정 T에 대한 특수화 변종을 SIL에 미리 굽는다. 호출자 모듈은 그 변종을 직접 호출하면 된다 — 본문이 노출되지 않는다. 새 T(미리 굽지 않은 타입)에 대해서는 여전히 비특수화 호출이 일어난다. 둘을 함께 쓰는 패턴도 흔하다: `@inlinable`로 본문을 노출해 모든 T에 대해 호출자 측 특수화를 허용하고, `@_specialize`로 특정 핫 T 변종을 라이브러리에 미리 굽는다. 다음 문서 05에서 본격적으로 다룬다.
>
> **Q3.** (1) 호출자가 다른 모듈에서 호출하고 `sortInPlace`에 `@inlinable`/`@_specialize`가 없는 경우 — 호출자 모듈이 본문을 못 봐 특수화 불가, witness 전달로 호출. (2) `-Onone`으로 컴파일하는 경우 — SIL 옵티마이저가 generic_specialize 패스를 돌리지 않음, 디버그 빌드에선 항상 비특수화. (3) T가 동적으로 결정되는 경우, 예: `func wrapper(_ xs: inout [any Comparable]) { sortInPlace(&xs) }` — `[any Comparable]`은 콘크리트 타입이 아니라 existential 배열, 호출 지점에서 T를 콘크리트로 결정할 수 없어 특수화 불가. (4) 보너스: 본문이 너무 커서 SIL 옵티마이저의 인라인 휴리스틱이 거부하는 경우 — 특수화 함수는 만들어지지만 인라인은 안 되어 부분적인 이득에 그친다. (5) 보너스: `Array.sort()` 내부 구현이 또 제네릭이고 본문이 stdlib에 묶여 있으면, sortInPlace를 특수화해도 그 안의 sort 호출이 또 비특수화일 수 있다(stdlib은 대부분 @inlinable이지만 모든 함수가 그런 건 아님).

---

<div align="center">

**[⬅️ 이전: 제네릭 기본](./01-generics-basic.md)** | **[다음: 제네릭 vs Existential ➡️](./03-generic-vs-existential.md)**

</div>
