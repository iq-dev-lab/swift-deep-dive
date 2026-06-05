# 제네릭 성능 — 모듈 경계의 함정과 @inlinable / @_specialize 의 실전

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 같은 함수인데 같은 모듈에서는 빠르고 다른 모듈에서는 느린 이유는?
- `@inlinable`을 붙이면 정확히 무엇이 모듈 인터페이스에 노출되는가?
- `@usableFromInline`은 왜 따로 필요한가? `internal`로는 안 되는가?
- `@_specialize`는 언제 `@inlinable`보다 나은 선택인가?
- 라이브러리 작성자가 사용자에게 zero-cost 제네릭을 약속하려면 어떻게 해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모듈 경계는 특수화의 사각지대

```swift
// MyLib 모듈
public func libMax<T: Comparable>(_ a: T, _ b: T) -> T {
    return a > b ? a : b
}

// MyApp 모듈
import MyLib
let r = libMax(1, 2)
```

```
MyApp 컴파일러의 시각:
  libMax는 MyLib에서 import된 함수
  → 시그니처는 보임: <T: Comparable>(T, T) -> T
  → 본문은 안 보임: 이미 컴파일된 .o/.dylib 안에 있음
  → "특수화"는 본문을 복제해서 만드는 일 → 본문 없으면 불가
  → 폴백: 비특수화 호출 (witness 전달)

문제의 심각성:
  Swift 표준 라이브러리는 거의 전부 제네릭이다
  Array.map, Sequence.reduce, Optional.flatMap, ...
  모듈 경계로 인해 모든 호출이 비특수화라면 → Swift 자체가 느렸을 것

해결: 라이브러리 작성자가 "본문 노출"을 선언
  @inlinable  → 함수 본문을 모듈 인터페이스(.swiftinterface)에 포함
  @_specialize → 특정 T의 특수화 변종을 미리 만들어 ABI에 굳힘
```

---

## 😱 잘못된 이해

### Before: 컴파일러가 알아서 특수화한다

```swift
// ❌ 잘못된 이해
// "Swift는 zero-cost 추상화를 표방하니까 어떤 호출이든 특수화될 것이다"

// ✅ 실제:
// 모듈 경계가 핵심 변수다.
// 같은 모듈 내 호출: 거의 항상 특수화 (본문이 보임)
// 다른 모듈에서 import한 함수 호출: 특수화 안 됨 (본문 없음)
// 라이브러리 작성자가 @inlinable / @_specialize 로 명시적으로 노출해야 한다.
// Apple의 표준 라이브러리는 거의 모든 핵심 제네릭에 @inlinable이 붙어 있다.
```

### Before: `@inlinable`은 그냥 인라인 힌트다

```swift
// ❌ 잘못된 이해
// "@inlinable = @inline(__always)? 그냥 인라인하라는 힌트?"

// ✅ 실제:
// @inlinable은 인라인 힌트가 아니라 "본문 노출 약속"이다.
// 효과:
//   [1] 함수 본문이 모듈 인터페이스에 포함됨
//   [2] 호출자 모듈이 이 본문을 보고 자체 특수화/인라인 가능
//   [3] 본문이 ABI의 일부가 됨 — 본문 변경이 ABI 호환성 영향
// 인라인 여부는 여전히 호출자 측 컴파일러의 휴리스틱이 결정.
// @inline(__always)는 별도의 강제 인라인 어트리뷰트.
```

### Before: `@usableFromInline`은 그냥 `public`이다

```swift
// ❌ 잘못된 이해
// "internal 도우미가 @inlinable 함수에서 호출되면 public으로 만들어야 한다"

// ✅ 실제:
// @usableFromInline은 "API 노출 없이 본문에서 참조 가능"하게 한다.
// 차이:
//   public: 사용자가 직접 호출 가능 (공식 API)
//   @usableFromInline internal: 사용자가 직접 호출 불가지만
//                               @inlinable 본문에서 참조 가능 (도우미)
// 즉 ABI에는 노출되지만 표면 API에는 없음.
// 라이브러리 내부 헬퍼를 @inlinable 함수에서 부르고 싶을 때 사용.
```

---

## ✨ 올바른 이해와 패턴

### After: `@inlinable` 의 정확한 효과

```swift
// MyLib.swift
@inlinable
public func libMax<T: Comparable>(_ a: T, _ b: T) -> T {
    return a > b ? a : b
}
```

```
컴파일 시 .swiftinterface 파일에 들어가는 내용:

@inlinable public func libMax<T>(_ a: T, _ b: T) -> T where T : Comparable {
    return a > b ? a : b   // ← 본문이 그대로 포함됨
}

호출자 모듈 컴파일 시:
  let r = libMax(1, 2)
  → 컴파일러가 .swiftinterface에서 본문을 읽음
  → T = Int 로 특수화
  → 인라인 후 builtin "cmp_sgt_Int64" 한 줄로 컴파일
  → 호출 비용 = 0 (인라인됨)

ABI 영향:
  .o 파일에는 비특수화 버전이 여전히 존재 (옛 호출자용)
  새로 컴파일하는 호출자는 본문을 보고 특수화
  본문을 바꾸면 ABI 비호환 (옛 컴파일 결과와 다름)
```

### After: `@usableFromInline` 의 역할

```swift
// 라이브러리 내부 헬퍼
@usableFromInline
internal func _helper(_ x: Int) -> Int { x * 2 }

@inlinable
public func process(_ x: Int) -> Int {
    return _helper(x) + 1   // ← @inlinable 본문에서 internal 호출
}
```

```
없으면 어떻게 되는가:
  internal func _helper(_ x: Int) -> Int { x * 2 }
  @inlinable public func process(_ x: Int) -> Int {
      return _helper(x) + 1
  }
  → 컴파일 에러:
    "Global function '_helper' is internal and cannot be referenced
     from an '@inlinable' function"
  → process의 본문이 호출자 모듈에 노출되는데
    그 본문이 internal _helper를 참조하면 호출자가 못 찾음
  → @usableFromInline 으로 "노출은 안 하지만 참조는 허용" 표시
```

### After: `@_specialize` 의 활용

```swift
// 자주 쓰일 타입을 미리 굽기
@_specialize(where T == Int)
@_specialize(where T == Double)
@_specialize(where T == String)
public func search<T: Equatable>(_ xs: [T], _ target: T) -> Int? {
    for (i, x) in xs.enumerated() {
        if x == target { return i }
    }
    return nil
}
```

```
효과:
  [1] 라이브러리 빌드 시 SIL에 specialized 변종이 미리 만들어짐
      - search_Int(_:_:)
      - search_Double(_:_:)
      - search_String(_:_:)
  [2] 호출자 모듈에서 search(intArray, 42) 호출 시
      본문 노출 없이 search_Int를 직접 호출
  [3] 본문은 .swiftinterface에 노출 안 됨 — 라이브러리 비밀 유지
  [4] 미리 굽지 않은 타입 호출 시 비특수화 폴백

@inlinable과의 차이:
  @inlinable    — 본문 노출, 모든 T에 호출자 측 특수화 가능
  @_specialize  — 특정 T 변종을 라이브러리 측에 굳힘, 본문 안 보임
  실무 — 핫한 타입은 @_specialize, 일반은 @inlinable
       두 어트리뷰트를 함께 쓰는 경우도 많음
```

### After: 표준 라이브러리의 패턴

```swift
// Swift stdlib의 실제 예 (단순화)

extension Collection {
    @inlinable
    public func first(where predicate: (Element) -> Bool) -> Element? {
        for e in self where predicate(e) { return e }
        return nil
    }
}

extension Sequence {
    @inlinable
    public __consuming func map<T>(_ transform: (Element) -> T) -> [T] {
        var result: [T] = []
        for x in self { result.append(transform(x)) }
        return result
    }
}

// 사용자 코드:
let xs = [1, 2, 3]
let doubled = xs.map { $0 * 2 }
// → @inlinable 덕에 map 본문이 사용자 모듈에서 보임
// → T = Int, Element = Int 로 특수화
// → result.append는 또 @inlinable이므로 또 인라인
// → 결국 for 루프 하나의 비용으로 압축
```

---

## 🔬 내부 동작 원리 — 모듈 인터페이스와 SIL

### 1. .swiftmodule vs .swiftinterface

```
.swiftmodule  바이너리, 모듈 시맨틱 정보 + (선택적으로) SIL
.swiftinterface  텍스트, 소스에 가까운 표현 — ABI-stable distribution용

@inlinable 함수의 본문은 두 곳에 모두 보존:
  - .swiftmodule 안의 SIL 본문 (호출자 컴파일러가 직접 읽음)
  - .swiftinterface 의 텍스트 본문 (재컴파일 가능)

비-@inlinable 함수:
  - .swiftmodule에는 시그니처만
  - .swiftinterface에는 본문 없음
  - 호출자는 .o의 컴파일된 코드만 호출 (비특수화)
```

### 2. 호출자 측 SIL 변환

```swift
// MyLib (with @inlinable)
@inlinable public func libMap<T, U>(_ xs: [T], _ f: (T) -> U) -> [U] {
    var r: [U] = []
    for x in xs { r.append(f(x)) }
    return r
}

// MyApp
import MyLib
let r = libMap([1, 2, 3]) { $0 * 2 }
```

```
MyApp의 비최적화 SIL (단순화):
  // libMap의 본문이 .swiftinterface에서 가져와짐
  %map_ref = function_ref @libMap : ...
  %closure = thin_to_thick_function ...
  %r = apply %map_ref<Int, Int>([1,2,3], %closure)

MyApp의 최적화 SIL:
  // libMap이 T=Int, U=Int 로 특수화 → 새 SIL 함수 생성
  sil shared [noinline] @libMap_Int_Int_specialized : ...
  // 클로저도 인라인 → for 루프 본문에 $0*2 가 직접 박힘
  // result.append는 또 @inlinable이라 인라인
  // → 최종 SIL은 손으로 짠 for 루프와 거의 동일
```

### 3. ABI 안정성과 @inlinable 의 위험

```
@inlinable 함수의 본문은 ABI의 일부:
  - 옛 호출자가 옛 본문으로 컴파일됨 → 옛 .o에 들어 있음
  - 새 호출자가 새 본문으로 컴파일됨 → 새 .o에 들어 있음
  - 라이브러리가 새 .dylib로 배포돼도 옛 .o의 본문은 그대로

본문 변경의 영향:
  버그 수정 → 두 버전의 동작이 다름 (옛 호출자는 버그 가짐)
  최적화 → 옛 .o는 옛 코드 그대로 (혜택 못 받음)
  의미 변경 → 위험: 옛 호출자가 가정한 동작이 깨질 수 있음

이 때문에 @inlinable은 신중하게:
  - 알고리즘이 안정된 함수에만
  - 본문 변경이 의미를 안 바꿀 때
  - 또는 @_specialize로 본문 숨기고 특수화만 제공
```

### 4. @_specialize 의 SIL 출력

```swift
@_specialize(where T == Int)
public func square<T: Numeric>(_ x: T) -> T { x * x }
```

```
SIL 결과:
sil @$s4Demo6squareyxxSjRzlF : $@convention(thin)
    <T where T : Numeric> (@in_guaranteed T) -> @out T {
  // 비특수화 본체
}

sil shared [noinline] [_specialize exported: false, kind: full, where T == Int]
    @$s4Demo6squareyxxSjRzlFSi_Tg5 : $@convention(thin) (Int) -> Int {
  // T = Int로 특수화된 본체
  %1 = builtin "mul_with_overflow_Int64"(%0, %0) : ...
  ...
}

호출자 모듈에서:
  square(42)  → 시그니처 매칭으로 specialized 함수 직접 호출
  square(42.0) → 미리 굽지 않은 → 비특수화 호출
```

---

## 💻 실험으로 확인하기

### 실험 1: 모듈 경계의 영향 측정

```bash
# 라이브러리 모듈 (no @inlinable)
mkdir SlowLib && cd SlowLib
cat > Lib.swift << 'EOF'
public func add<T: Numeric>(_ a: T, _ b: T) -> T { a + b }
EOF
swiftc -emit-library -emit-module -module-name SlowLib Lib.swift -O
cd ..

# 같은 모듈 (@inlinable 효과)
mkdir FastLib && cd FastLib
cat > Lib.swift << 'EOF'
@inlinable
public func add<T: Numeric>(_ a: T, _ b: T) -> T { a + b }
EOF
swiftc -emit-library -emit-module -module-name FastLib Lib.swift -O
cd ..

# 사용자 코드 + SIL 비교
cat > app.swift << 'EOF'
import SlowLib  // 또는 FastLib
public let r = add(1, 2)
EOF

# SlowLib: 비특수화 호출 SIL
swiftc -emit-sil -O -I SlowLib -L SlowLib -lSlowLib app.swift | swift demangle | grep "add"
# → apply %add<Int>(_, _, witness) 같은 호출

# FastLib: 특수화 + 인라인
swiftc -emit-sil -O -I FastLib -L FastLib -lFastLib app.swift | swift demangle | grep "add"
# → builtin "add_Int64" 한 줄로 인라인
```

### 실험 2: @_specialize 의 SIL 확인

```bash
cat > demo.swift << 'EOF'
@_specialize(where T == Int)
@_specialize(where T == Double)
public func cube<T: Numeric>(_ x: T) -> T { x * x * x }
EOF

swiftc -emit-sil -O demo.swift | swift demangle | grep -E "(_specialize|cube)" | head
# 결과:
#   sil @cube<T>(_:) : ...                          // 비특수화
#   sil shared [_specialize ... T == Int] @cube_Int_specialized : (Int) -> Int
#   sil shared [_specialize ... T == Double] @cube_Double_specialized : (Double) -> Double
```

### 실험 3: 표준 라이브러리의 @inlinable 검증

```bash
# stdlib 인터페이스 파일 위치 (Xcode 설치 경로)
find / -name "Swift.swiftinterface" 2>/dev/null | head -1
# /Applications/Xcode.app/.../Swift.swiftinterface

# 인터페이스에서 @inlinable 함수 검색
grep "@inlinable" /Applications/Xcode.app/.../Swift.swiftinterface | head
# → Sequence.map, Sequence.reduce, Collection.first 등 핵심 함수들이 모두 @inlinable
# 본문이 텍스트로 노출되어 있어 호출자 측 특수화/인라인 가능
```

### 실험 4: 본문 노출 비교

```swift
// 비-@inlinable
public func a(_ x: Int) -> Int { x * 2 }
// .swiftinterface: public func a(_ x: Int) -> Int      ← 본문 없음

// @inlinable
@inlinable public func b(_ x: Int) -> Int { x * 2 }
// .swiftinterface: @inlinable public func b(_ x: Int) -> Int { x * 2 }  ← 본문 포함
```

---

## 📊 측정

```
실험: libMax<T: Comparable>(_ a: T, _ b: T) -> T 를 외부 모듈에서 1억 번 호출

[no attribute, 외부 모듈]
  비특수화 호출 — witness_method
  실행 시간: ~ 4.5 sec

[@_specialize(where T == Int), 외부 모듈]
  미리 구워진 specialized 함수 직접 호출
  실행 시간: ~ 0.8 sec  (5.6배 빠름)

[@inlinable, 외부 모듈]
  호출자 측에서 특수화 + 인라인
  실행 시간: ~ 0.4 sec  (11배 빠름)
  → 같은 모듈 호출과 동일

[@inlinable + @_specialize(외부 모듈)]
  미리 구워진 변종 + 추가 인라인 기회
  실행 시간: ~ 0.4 sec (대동소이, 단 컴파일 시간 약간 ↓)

[비제네릭 max 직접 호출]
  실행 시간: ~ 0.4 sec — 제네릭과 동일 (zero-cost 달성)

요약:
  @inlinable이 가장 빠른 결과 (호출자가 자유롭게 특수화)
  @_specialize는 본문 숨기면서도 핵심 타입에 대해 빠름
  둘 다 안 붙이면 모듈 경계 손해 약 10배
```

---

## 🤔 트레이드오프

```
@inlinable 선택:
  ✅ 모든 T에 대해 호출자 측 특수화 가능
  ✅ 인라인까지 일어나 zero-cost
  ✅ 표준 라이브러리 패턴 (Sequence.map 등)
  ❌ 본문이 ABI의 일부 — 변경 시 호환성 위험
  ❌ 본문이 .swiftinterface에 노출 — 라이브러리 비밀 X
  ❌ 큰 본문은 호출자 컴파일 시간/바이너리 크기 ↑

@_specialize 선택:
  ✅ 본문 숨기면서 특정 T에 zero-cost 제공
  ✅ ABI 안정성 유지 (본문 노출 안 됨)
  ✅ 미리 구워둔 변종 — 라이브러리 빌드 시간에 비용 부담
  ❌ 미리 굽지 않은 T는 여전히 비특수화 폴백
  ❌ 모든 T 변종을 예상해 굽기는 불가능

@usableFromInline 선택:
  ✅ 내부 헬퍼를 @inlinable 본문에서 부를 수 있게 함
  ✅ public API에 노출하지 않음
  ❌ ABI에는 노출 (옛 호출자가 본문에서 부르고 있을 수 있음)
  ❌ 의미 변경 시 호환성 위험

함께 쓰는 패턴:
  @inlinable + @_specialize(where T == 핫타입)
  → 모든 T에 특수화 허용 + 핫 타입은 빠른 직접 호출
  → 사용자 측 컴파일 시간 절약 + 일반성 유지

전략 가이드:
  핫 패스의 작은 함수 → @inlinable
  핫 타입 알려진 큰 함수 → @_specialize
  비공개 헬퍼 + 노출된 @inlinable 함수에서 호출 → @usableFromInline
  ABI 안정성이 절대적 → 본문 노출 피하고 @_specialize 활용

비교 — Rust:
  Rust의 monomorphization은 무조건 — 모든 라이브러리 함수가 호출자 모듈에서 특수화
  대신 .rlib 안에 IR/MIR 형태로 본문이 항상 포함 — Swift의 @inlinable이 옵션인 것과 대비
  Swift는 ABI 안정성을 위해 "본문 노출은 작성자 결정"
```

---

## 📌 핵심 정리

```
모듈 경계 = 특수화의 디폴트 사각지대
  같은 모듈 호출: 특수화 자유
  다른 모듈 호출: 본문이 안 보여 특수화 불가
  폴백: 비특수화 호출 (witness 전달, 약 10배 느림)

해결 어트리뷰트
  @inlinable        → 함수 본문을 모듈 인터페이스에 노출
                       호출자가 본문을 보고 자체 특수화 + 인라인
                       표준 라이브러리의 핵심 함수에 거의 모두 적용
  @usableFromInline → internal 헬퍼를 @inlinable 본문에서 참조 가능
                       표면 API에는 노출하지 않음
                       그러나 ABI에는 노출
  @_specialize      → 특정 T의 특수화 변종을 라이브러리 측에 굳힘
                       본문은 숨기고 핫 타입은 직접 호출 가능

ABI 호환성 함의
  @inlinable 함수의 본문은 ABI의 일부 — 변경 시 옛/새 호출자 동작 차이
  @_specialize는 본문 비공개 유지 → ABI 안정성 우수

표준 라이브러리 패턴
  대부분의 시퀀스/컬렉션 메서드: @inlinable
  핫 타입 (Int, String) 처리: @_specialize 보조 사용
  내부 헬퍼: @usableFromInline internal

전략
  핫 패스 작은 함수 → @inlinable
  핫 타입 명확, 본문 큼 → @_specialize
  ABI 안정성 절대 → 본문 노출 피하고 @_specialize만

레포 마무리
  이 챕터에서 본 것:
  - 제네릭은 컴파일러가 두 방식(특수화/비특수화)으로 처리
  - 특수화가 zero-cost를 달성하는 메커니즘 (SIL [specialized])
  - <T: P> vs any P 의 정적/동적 디스패치 트레이드오프
  - associatedtype과 Self 의 역사적 제약, 5.7의 해결
  - 모듈 경계의 함정과 @inlinable / @_specialize / @usableFromInline

다음 챕터 예고 (Chapter 6)
  → enum, optional, 에러 처리, 클로저 같은 Swift 언어 기능이
    메모리 표현과 디스패치 차원에서 어떻게 작동하는지
  → 옵셔널의 spare bit 활용, enum의 tag+payload 레이아웃,
    throws의 ABI, 클로저 컨텍스트 할당까지
```

---

## 🤔 생각해볼 문제

**Q1.** Swift 표준 라이브러리의 `Array.map`은 `@inlinable`이다. 만약 이 어트리뷰트가 사라진다면 어떤 일이 일어날까? 사용자 코드의 SIL/성능에 어떤 변화가 생길지 구체적으로 설명하라.

**Q2.** 다음 두 코드 중 어느 쪽이 라이브러리 작성자에게 더 안전한가? 각각의 ABI 영향을 비교하라.
```swift
// A
@inlinable
public func sum<T: Numeric>(_ xs: [T]) -> T {
    return xs.reduce(0, +)
}

// B
@_specialize(where T == Int)
@_specialize(where T == Double)
public func sum<T: Numeric>(_ xs: [T]) -> T {
    return xs.reduce(0, +)
}
```

**Q3.** `@usableFromInline internal func _impl()`를 `public func _impl()`로 바꿔도 동작은 같아 보인다. 그러나 라이브러리 설계 관점에서 둘은 매우 다르다. 어떻게 다른가?

> 💡 **해설**
>
> **Q1.** `Array.map`의 본문이 호출자 모듈에서 보이지 않게 된다. 첫 번째 즉각적 영향은 모든 `.map { ... }` 호출이 비특수화 경로로 전환되는 것이다. (a) 클로저가 thin_to_thick으로 박싱되어 (b) Sequence/Collection witness table을 전달받고 (c) 내부 for 루프가 비특수화 reduce 본문으로 분기한다 — 호출 비용이 약 10배 늘어난다. 두 번째 영향은 인라인 손실이다. 현재는 `.map { $0 * 2 }` 같은 호출이 종종 `(x: Int) -> Int in $0 * 2` 클로저까지 인라인되어 단순 for 루프로 압축된다 — 본문이 안 보이면 이 인라인이 사라지고 함수 호출 + 클로저 호출이 매번 일어난다. 세 번째 영향은 더 깊다 — Array의 buffer 할당, append 같은 작업도 보통 stdlib 안의 @inlinable 함수 체인을 타며 인라인된다. 끊기는 곳마다 호출 비용이 누적된다. 측정상 단순 `[Int].map { $0 * 2 }`가 약 5~20배 느려지는 것이 흔하다. 표준 라이브러리 작성자에게 @inlinable은 "성능 약속"이며 본문 변경 시 호환성 위험을 감수하는 정치적 결정이다.
>
> **Q2.** B(`@_specialize`)가 ABI 안정성 측면에서 더 안전하다. (1) A는 본문이 `.swiftinterface`에 텍스트로 노출되고 ABI의 일부가 된다. 본문 안의 `reduce(0, +)`가 사용자 모듈에 인라인된 옛 컴파일 결과는 새 라이브러리 버전이 본문을 바꿔도 변경되지 않는다. 의미 변경(예: 정밀도 조정)을 했다면 옛 호출자는 옛 동작, 새 호출자는 새 동작 — 호환성 미묘. (2) B는 본문 비공개. specialized 변종(`sum_Int`, `sum_Double`)만 ABI에 노출되며 그 인터페이스(인자/반환 타입)만 안정되면 본문은 자유롭게 바꿔도 사용자 .o가 깨지지 않는다 — 사용자는 specialized 함수의 심볼만 호출한다. (3) 단 B는 미리 굽지 않은 타입(`Float80`, `UInt32` 등)은 비특수화 폴백 — 성능이 떨어진다. 반대로 A는 모든 T에 대해 호출자 측 특수화 보장. 그래서 실무 패턴은 둘을 함께 쓰는 것 — `@inlinable` + `@_specialize(where T == 핫타입)` — 유연성과 핫 패스 보장을 모두 얻는다. ABI 안정성이 절대적인 stdlib/Apple 프레임워크는 B를 더 선호한다.
>
> **Q3.** 둘은 표면 API 의도와 진화 가능성에서 다르다. `public func _impl()`은 사용자에게 "이건 공식 API다, 호출해도 됨"이라는 신호를 준다. 사용자는 자신의 코드에 직접 호출을 쓸 수 있고, 그렇게 되면 라이브러리는 이 함수를 사실상 못 제거한다 — 제거하면 사용자 코드가 깨진다. 즉 `_` prefix 관습이 있더라도 `public`인 이상 사실상 공식 API. `@usableFromInline internal func _impl()`은 다르다. 사용자는 이 함수를 호출할 수 없다(internal). 그러나 라이브러리 안의 `@inlinable` 함수가 이를 호출할 수 있고, 그 본문이 사용자 모듈에 노출되면서 `_impl`의 심볼도 .dylib에서 export된다(ABI에는 있음). 즉 사용자는 못 쓰지만 ABI에는 존재하는 "반쪽 노출". 라이브러리 진화 측면에서 라이브러리는 `_impl`을 자유롭게 리네임/리팩토링할 수 있다 — 단 ABI 호환성을 위해 옛 심볼은 남겨두거나, 옛 `@inlinable` 본문에서 부르는 시그니처는 유지해야 한다. 요약하면 `public`은 "사용 가능 + 영구 약속", `@usableFromInline internal`은 "사용 불가 + ABI 약속만". 라이브러리 설계자는 표면 API를 깔끔히 유지하면서도 인라인 가능 함수를 만들기 위해 후자를 쓴다 — Apple 표준 라이브러리에는 `_ContiguousArrayBuffer` 같은 `@usableFromInline internal` 도우미가 수두룩하다.

---

<div align="center">

**[⬅️ 이전: associatedtype](./04-associatedtype.md)** | **[홈으로 🏠](../README.md)**

</div>
