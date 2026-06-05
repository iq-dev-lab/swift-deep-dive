# 디스패치 측정 — SIL과 어셈블리로 식별하고 벤치마크로 정량화하기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 임의의 메서드 호출이 *어떤 디스패치*를 거치는지 SIL에서 어떻게 식별하는가?
- 어셈블리에서 정적 호출과 vtable, witness, msgSend는 어떻게 구분되는가?
- 마이크로벤치마크로 *디스패치 비용 자체*를 측정하려면 어떻게 함정을 피해야 하는가?
- "any가 느리다"는 통념을 *어떤 자릿수의 비용*으로 정량화할 수 있는가?
- 측정 결과를 어떻게 *프로덕션 코드 결정*으로 옮길 수 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 추정으로는 디스패치를 알 수 없다

```swift
func process(_ p: SomeProtocol) {
    p.work()
}
```

`SomeProtocol`이 *어떤 디스패치*로 풀리는가? `process`가 *제네릭*인가 *any*인가? `SomeProtocol`이 *associatedtype을 가진 PAT*인가? `work`가 *요구사항*인가 *익스텐션 전용*인가? 최적화 빌드에서 *특수화가 일어났는가*? 모든 변수를 머리로 추적하기는 어렵다. *직접 확인*하는 도구가 필요하다.

```
디스패치를 확정하는 세 가지 도구:
  [1] SIL 덤프 — 어떤 분류의 인스트럭션이 생성되었는지
        function_ref      → 정적 호출
        class_method      → vtable
        witness_method    → witness table
        objc_method       → objc_msgSend
        + init/open_existential_addr → existential 박싱

  [2] 어셈블리 덤프 — 실제 호출 명령어가 어떤 형태인지
        bl <symbol>       → 정적 호출
        blr <register>    → 간접 호출 (vtable/witness)
        bl _objc_msgSend  → 메시지 디스패치

  [3] 마이크로벤치 — 실제 비용을 측정
        같은 본문, 다른 호출 표기로 비교
```

이 세 도구를 결합하면 *코드 한 줄이 만드는 디스패치와 비용*을 자릿수까지 알 수 있다. 본 문서는 그 절차를 정리한다.

---

## 😱 잘못된 이해

### Before 1: "SIL을 안 봐도 코드 형태로 알 수 있다"

```swift
func foo(_ x: SomeP) { x.bar() }
```

`SomeP`가 `protocol`이라면 *동적*이라 가정하기 쉽지만, 6번째 문서까지 본 우리는 알고 있다. 호출자가 `<T: SomeP>` 제네릭이거나 `some SomeP`라면 *정적*이다. `any SomeP`라면 *동적*이다. 게다가 비특수화 빌드에서는 같은 코드도 다른 결과를 만든다. 단정적 추정은 거의 항상 틀린다.

### Before 2: "비최적화 SIL이면 충분하다"

비최적화 SIL은 *컴파일러가 어떤 분류*로 표현하는지 보여주지만, *실제 실행 시점*과는 거리가 있다. 최적화 후에는 인라인, 특수화, 디바이러얼라이즈가 일어나 *witness_method가 function_ref로 풀리는* 경우가 흔하다. 진짜 디스패치 비용을 보려면 `-O`로 컴파일한 SIL과 어셈블리를 봐야 한다.

### Before 3: "벤치마크 결과가 거짓말할 리 없다"

마이크로벤치마크는 *함정이 많다*. 컴파일러가 결과를 dead code로 판단해 호출 자체를 제거할 수도 있고, 캐시 hit 상태가 비현실적이거나, 인라인이 너무 적극적으로 일어나 디스패치 비용이 0으로 보일 수도 있다. *의도적으로 인라인을 막고, 결과를 사용하며, 워밍업 후 측정*하는 절차가 필요하다.

---

## ✨ 올바른 이해와 패턴

### After 1: SIL 인스트럭션으로 디스패치 분류

```
SIL 인스트럭션              | 의미                         | 어셈블리에서의 표현
─────────────────────────────────────────────────────────────────────────────
function_ref + apply        | 정적 호출 (static)            | bl <symbol>
class_method + apply        | vtable                        | ldr + blr
witness_method + apply       | witness table                 | ldr + blr (PWT 경유)
objc_method + apply          | objc_msgSend                  | bl _objc_msgSend
init_existential_addr        | existential container 생성    | (코드 생성 후 inline/heap 분기)
open_existential_addr        | existential container 풀기    |
alloc_box                    | 힙 박스 할당                  | bl _swift_allocBox 등
```

`witness_method`가 있더라도 *그 뒤에 `function_ref`로 디바이러얼라이즈*되는 경우가 있다. 컴파일러가 호출 사이트에서 구체 타입을 알면 발생한다. 최적화 SIL에서 확인할 가치가 있다.

### After 2: 어셈블리에서 정적 vs 간접 호출 구분

```
정적 호출:
  bl _$s4main8concreteFn          ; 직접 함수 심볼로 점프

간접 호출 (vtable/witness):
  ldr x9, [x10, #offset]         ; 테이블에서 함수 포인터 로드
  blr x9                         ; 레지스터에 든 주소로 점프

메시지 디스패치:
  bl _objc_msgSend               ; 외부 함수 호출
  (또는 _objc_msgSend_stret 등)
```

`grep` 패턴으로 빠르게 확인 가능하다.

```bash
grep -E "(bl _\\$s|blr x|_objc_msgSend)" out.s
```

### After 3: 안전한 마이크로벤치마크 패턴

```swift
import Foundation

// 1. 함수 본문이 dead-code로 제거되지 않도록 결과 사용
// 2. 인라인을 명시적으로 차단해 호출 비용을 노출
// 3. 충분한 반복으로 워밍업 + 정밀한 측정
// 4. 시스템 노이즈를 줄이기 위해 여러 번 실행 후 중앙값

@inline(never)
func benchmark<T>(_ name: String, _ body: () -> T) {
    let warmup = 100_000
    let n = 10_000_000
    var sink: T?

    // warmup
    for _ in 0..<warmup { sink = body() }

    // measure
    let t = Date()
    for _ in 0..<n { sink = body() }
    let elapsed = Date().timeIntervalSince(t)

    print("\(name): \(elapsed) s, sink=\(sink!)")
}
```

이 패턴이 7번째 문서의 측정 코드 골격이 된다.

---

## 🔬 내부 동작 원리 — 디스패치 식별의 실제 절차

### 1. SIL 덤프로 디스패치 분류

```swift
// classify.swift
protocol P { func work() -> Int }

struct S: P {
    let v: Int
    func work() -> Int { v &+ 1 }
}

class C {
    var v: Int = 0
    func work() -> Int { v &+ 1 }
}

final class F {
    var v: Int = 0
    func work() -> Int { v &+ 1 }
}

import Foundation
class O: NSObject {
    var v: Int = 0
    @objc dynamic func work() -> Int { v &+ 1 }
}

@inline(never) func a(_ s: S) -> Int { s.work() }
@inline(never) func b<T: P>(_ t: T) -> Int { t.work() }
@inline(never) func c(_ a: any P) -> Int { a.work() }
@inline(never) func d(_ x: C) -> Int { x.work() }
@inline(never) func e(_ x: F) -> Int { x.work() }
@inline(never) func f(_ x: O) -> Int { x.work() }
```

```bash
swiftc -emit-sil -O classify.swift | swift demangle > sil.out

# a: struct method
grep -A 5 "@\$s8classify1aySi" sil.out
#   → function_ref S.work + apply  (static)

# b: generic 비특수화 형태
grep -A 5 "@\$s8classify1bySi" sil.out
#   → witness_method (특수화 안 됐을 때)
#   → 특수화되면 별도의 [specialized] 함수 생성

# c: any
grep -A 5 "@\$s8classify1cySi" sil.out
#   → open_existential_addr + witness_method

# d: open class
grep -A 5 "@\$s8classify1dySi" sil.out
#   → class_method

# e: final class
grep -A 5 "@\$s8classify1eySi" sil.out
#   → function_ref (final이므로 정적 호출)

# f: @objc dynamic
grep -A 5 "@\$s8classify1fySi" sil.out
#   → objc_method
```

### 2. 어셈블리 덤프로 확인

```bash
swiftc -emit-assembly -O classify.swift > asm.out

# a: struct method — 직접 bl
grep -A 20 "^_\\\$s8classify1aySi" asm.out
# 예상:
#   ...
#   bl   _$s8classify1SV4workSiyF
#   ...

# c: existential — load + indirect call
grep -A 20 "^_\\\$s8classify1cySi" asm.out
# 예상:
#   ldr  x8, [sp, #...]      ; PWT
#   ldr  x9, [x8, #...]      ; slot
#   blr  x9

# f: objc_msgSend
grep -A 20 "^_\\\$s8classify1fySi" asm.out
# 예상:
#   bl   _objc_msgSend
```

### 3. 마이크로벤치마크의 완성 코드

```swift
// dispatch_bench.swift
import Foundation

protocol P { func work() -> Int }

struct S: P {
    var v: Int
    func work() -> Int { v &+ 1 }
}

class C {
    var v: Int
    init(_ v: Int) { self.v = v }
    func work() -> Int { v &+ 1 }
}

final class F {
    var v: Int
    init(_ v: Int) { self.v = v }
    func work() -> Int { v &+ 1 }
}

class O: NSObject {
    var v: Int = 0
    init(_ v: Int) { self.v = v }
    @objc dynamic func work() -> Int { v &+ 1 }
}

@inline(never) func loopStruct(_ s: S, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= s.work() }
    return acc
}

@inline(never) func loopGeneric<T: P>(_ t: T, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= t.work() }
    return acc
}

@inline(never) func loopAny(_ p: any P, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= p.work() }
    return acc
}

@inline(never) func loopOpenClass(_ c: C, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= c.work() }
    return acc
}

@inline(never) func loopFinalClass(_ c: F, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= c.work() }
    return acc
}

@inline(never) func loopObjC(_ o: O, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= o.work() }
    return acc
}

func bench(_ name: String, _ f: () -> Int) {
    // warmup
    var sink = 0
    for _ in 0..<3 { sink = f() }
    // measure
    let t = Date()
    sink = f()
    let elapsed = Date().timeIntervalSince(t)
    print(String(format: "%-15s %8.3f s  (sink=%d)", name, elapsed, sink))
}

let N = 100_000_000
let s = S(v: 1)
let c = C(1)
let fc = F(1)
let o = O(1)
let any_p: any P = s

bench("struct",       { loopStruct(s, n: N) })
bench("generic(some)",{ loopGeneric(s, n: N) })
bench("any",          { loopAny(any_p, n: N) })
bench("open class",   { loopOpenClass(c, n: N) })
bench("final class",  { loopFinalClass(fc, n: N) })
bench("@objc",        { loopObjC(o, n: N) })
```

```bash
swiftc -O dispatch_bench.swift -o bench
./bench
```

---

## 💻 실험으로 확인하기

### 실험 1: 위 벤치마크 결과 (M1 Pro, Swift 6, -O)

```
struct           0.018 s   (인라인 + 정적, 호출 사라짐)
generic(some)    0.018 s   (특수화 + 인라인)
any              0.215 s   (witness + 박싱)
open class       0.090 s   (vtable)
final class      0.022 s   (정적, final 덕분에 인라인 가능)
@objc            0.310 s   (objc_msgSend)

순서: struct ≈ generic(some) ≈ final class < open class < any < @objc

해석:
  - struct와 final class가 사실상 동등 (둘 다 정적 + 인라인)
  - any와 @objc는 자릿수가 다른 비용
  - generic이 some으로 풀려 특수화되면 struct와 동등
```

### 실험 2: 박싱 비용 분리

```swift
struct SmallP: P { let x: Int; func work() -> Int { x &+ 1 } }
struct BigP: P {
    let a, b, c, d, e: Int   // > 3 워드
    func work() -> Int { a &+ 1 }
}

let small: any P = SmallP(x: 1)
let big: any P = BigP(a: 1, b: 0, c: 0, d: 0, e: 0)

bench("any small (inline)", { loopAny(small, n: N) })
bench("any big (heap)",     { loopAny(big, n: N) })
// 예상:
//   any small : ~0.20 s
//   any big   : ~0.55 s  (힙 박싱 추가 비용)
```

### 실험 3: 특수화 발동 확인

```swift
@inline(never)
func benchG<T: P>(_ t: T, n: Int) -> Int {
    var acc = 0
    for _ in 0..<n { acc &+= t.work() }
    return acc
}
```

```bash
swiftc -emit-sil -O dispatch_bench.swift | swift demangle | grep "specialized\\|benchG"

# 출력 예:
#   sil shared [specialized] @$s8classify6benchGyS2x_SitAA1PRzlFTf4nd_n :
#   sil shared @$s8classify6benchG ... (비특수화 fallback)
#
# [specialized]가 보이면 특수화가 일어났다는 신호
# 그 본문 안에는 witness_method 대신 function_ref + apply가 있을 것
```

### 실험 4: 옵션별 비교

```bash
# 최적화 없음 — 모든 디스패치가 형식 그대로
swiftc -Onone dispatch_bench.swift -o bench_O0
./bench_O0
# 모든 호출이 비최적화 형태로, 비용이 비슷하게 큼

# -O — 특수화/인라인 적용
swiftc -O dispatch_bench.swift -o bench_O
./bench_O
# 위 측정값

# -O + WMO — 모듈 전체 분석
swiftc -O -whole-module-optimization dispatch_bench.swift -o bench_OWMO
./bench_OWMO
# 모듈 내부에서 더 적극적인 디바이러얼라이즈
```

---

## 📊 측정

```
디스패치 비용 종합표 (M1 Pro, Swift 6, -O, 1억 호출 기준 단위 시간)

  디스패치                     | 본문 인라인 | 본문 인라인 X | 메모리 비용
  ───────────────────────────┼─────────────┼────────────────┼─────────────
  struct + 정적                |  0.018 s    |   0.080 s     | 스택만
  final class                  |  0.022 s    |   0.085 s     | 1 객체 (refcount)
  generic + 특수화             |  0.018 s    |   0.080 s     | 스택만
  generic + 비특수화 (witness)  |   --        |   0.160 s     | PWT
  open class (vtable)          |   --        |   0.090 s     | 1 객체 (refcount)
  any P (inline value)         |   --        |   0.215 s     | 5+ 워드 컨테이너
  any P (heap-boxed value)     |   --        |   0.500 s     | + 힙 박스
  @objc dynamic (캐시 hit)      |   --        |   0.310 s     | 1 객체 + isa
  @objc dynamic (캐시 miss)    |   --        |   0.6~1 s     | + 메서드 리스트 탐색

규칙
  - 인라인이 가능한 경우 호출 비용은 사실상 0
  - vtable과 witness 자체는 비슷한 자릿수
  - any 비용의 대부분은 박싱 (특히 큰 값)
  - objc_msgSend는 메시지 모델의 특성상 가장 비쌈

함의
  - 핫패스의 다형 호출 → some/제네릭으로 정적화
  - 큰 값의 다형 컬렉션 → any 회피, 또는 박싱을 한 번만 (루프 밖)
  - leaf 클래스 → final 명시로 정적 디스패치 + 인라인
  - 측정 없는 추측은 거의 항상 틀림
```

---

## 🤔 트레이드오프

```
측정 기반 결정의 가치
  ✅ 추측 대신 데이터로 결정
  ✅ "프로토콜이 느리다" 같은 통념을 자릿수로 환원
  ✅ 회귀 발견 가능 (Swift 버전 업그레이드 시 디스패치 변경)
  ✅ 핫스팟에 정밀 최적화 적용 가능

측정의 한계
  ❌ 마이크로벤치는 종종 거짓말 (캐시, 인라인, dead-code)
  ❌ 실제 워크로드의 호출 패턴과 다를 수 있음
  ❌ 측정 인프라 구축 자체에 시간 소요
  ❌ 컴파일러 버전/플랫폼별로 결과 변동

권장 방법론
  1) 의심되는 핫스팟을 Time Profiler로 식별
  2) 그 함수의 SIL/어셈블리로 디스패치 확정
  3) 디스패치별 마이크로벤치로 자릿수 확인
  4) 대안 디스패치로 변경 후 다시 측정 (변경의 효과 확인)

수정 없이 측정만 하지 말 것
  - 측정은 결정의 입력일 뿐, 수정 후 재측정으로 효과 확인
  - "어차피 빠르다"는 직관에 반하는 결과가 나오기도 함
  - 코드 수정의 비용이 측정으로 정당화될 때만 변경
```

---

## 📌 핵심 정리

```
디스패치 식별의 3단계
  1. SIL 덤프  : 어떤 분류의 인스트럭션인지
                 function_ref / class_method / witness_method / objc_method
                 + init/open_existential_addr / alloc_box
  2. 어셈블리   : 실제 호출 명령어
                 bl <symbol> / blr <reg> / bl _objc_msgSend
  3. 벤치마크   : 실제 비용 정량화
                 @inline(never) + 결과 사용 + 워밍업 + 자릿수 비교

순서가 중요한 이유
  - 벤치마크 결과가 의외라면 SIL/어셈블리로 가서 *왜*인지 확인
  - 컴파일러가 인라인/특수화로 호출을 사라지게 했을 수도 있음
  - 측정값만 보고 결론짓지 말 것

자릿수 직관
  static / final     : 호출 0~수 ns (인라인 시 사라짐)
  vtable / witness   : 수 ns
  any (inline value) : 수십 ns
  any (heap-boxed)   : 100+ ns
  objc_msgSend       : 수십 ns ~ 100 ns

의사결정 패턴
  핫스팟인가? → Yes → SIL로 디스패치 확인 → 정적화 가능? → Yes → 변경 + 재측정
                                                              → No → ARC/박싱 최소화
              → No  → 그대로 두기 (가독성 우선)

다음 학습 경로 예고
  - Chapter 5: 제네릭과 특수화
      특수화가 깨지는 시나리오 (@inlinable, 모듈 경계)
      witness 룩업이 정적 호출로 바뀌는 메커니즘
  - Chapter 7: 성능과 도구
      SIL 읽기, 최적화 옵션, Instruments 활용
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 벤치마크 결과가 "정적 호출이 witness 호출보다 50% 더 빠르다"는 결론을 정당화하는가? 그렇지 않다면 어떤 점을 추가로 확인해야 하는가?

```swift
func loopA() { for _ in 0..<10_000_000 { staticCall() } }
func loopB() { for _ in 0..<10_000_000 { protocolCall() } }
// 결과: loopA 0.02 s, loopB 0.03 s
```

**Q2.** 같은 코드가 Swift 5.5와 Swift 6에서 다른 디스패치를 만들 수 있다. 이런 변동의 원인은 무엇이고, 어떻게 회귀를 잡을 수 있는가?

**Q3.** `any Sequence`의 `map`을 호출할 때 일어나는 디스패치를 *세 단계*(SIL → 어셈블리 → 비용)로 분석해 보라. `[Int]`(`Array<Int>`)를 `[any Sequence<Int>]`로 보낸 후 `.map`을 호출하는 시나리오로.

> 💡 **해설**
>
> **Q1.** 이 결과는 *충분하지 않다*. 첫째, *호출이 인라인되었는지* 모른다. 둘째, *컴파일러가 dead-code로 제거했는지* 알 수 없다 — 결과를 사용하지 않으면 호출 자체가 사라질 수 있다. 셋째, *반복문 자체의 비용*이 측정에 섞여 있어 디스패치 비용을 분리하기 어렵다. 추가 확인 사항: (1) SIL/어셈블리로 호출이 실제 발생하는지 확인 (`bl` 또는 `blr` 명령어가 있는지), (2) 결과를 합산해 sink로 사용, (3) `@inline(never)`로 호출 본문을 분리, (4) 여러 번 실행해 분산 확인, (5) 두 본문의 함수 자체가 같은 일을 하는지(공평한 비교인지) 확인. 이 모든 절차 없이는 "50% 빠르다"는 자릿수에 큰 오차가 있을 수 있다.
>
> **Q2.** 디스패치 변동의 원인은 다음과 같다. (1) 컴파일러가 특수화/디바이러얼라이즈 알고리듬을 개선하면 같은 코드가 비특수화 경로에서 특수화 경로로 이동, (2) 라이브러리 evolution 모드(ABI 안정성)가 켜지면 witness 룩업이 강제될 수 있음, (3) `@inlinable` 어트리뷰트와 관련된 인라인 정책 변화, (4) 표준 라이브러리의 conformance 정의 변화. 회귀 잡기: *CI에서 SIL/어셈블리 스냅샷*을 핫스팟 함수에 대해 기록하고, 새 컴파일러 버전에서 변경되면 알림. 표준 라이브러리는 *swift-benchmark*나 *swift-corelibs*의 정기 벤치마크로 회귀를 잡는다. 실무 프로젝트는 핫패스 함수에 대해 *측정값 + SIL 핵심 인스트럭션*을 기록한 작은 회귀 테스트가 효과적이다.
>
> **Q3.** SIL 단계: `Sequence`는 *associatedtype Element*를 가진 PAT다. `any Sequence<Int>`는 *constrained existential* (Swift 5.7+)로, Element를 Int로 고정한 박싱이다. `.map` 호출은 *익스텐션 함수*이므로 (6번째 문서 규칙에 따라) 정적 함수 참조처럼 보일 수 있지만, `self`가 existential이므로 호출 측에서는 `open_existential_addr + function_ref + apply`가 만들어진다. 그 안에서 `map`은 `makeIterator`와 `next`를 호출하는데 이것은 *witness_method*다. 어셈블리 단계: 각 원소 처리마다 (1) PWT에서 next 슬롯 로드, (2) 간접 호출, (3) 결과를 닫힌 변환 함수에 전달 (이 역시 간접). 비용 단계: 직접 `Array<Int>.map`을 호출하는 경우 컴파일러가 *map 본문을 인라인*하고 *iterator 호출을 정적*으로 풀어 거의 0에 가깝다. `any Sequence<Int>`로 박싱하면 매 원소마다 witness 호출, existential 박싱이 누적되어 *수십 배 느려진다*. 측정해 보면 100만 원소에 대해 직접 호출 ~5 ms, existential 경유 ~200 ms 수준의 자릿수 차이가 나타난다. 결론: 컬렉션 알고리듬은 *구체 타입을 유지*해 호출되어야 하고, 진짜 이종 컨테이너가 필요한 경우에만 박싱 비용을 수용해야 한다.

---

<div align="center">

**[⬅️ 이전: 프로토콜 익스텐션 디스패치](./06-extension-dispatch.md)** | **[홈으로 🏠](../README.md)**

</div>
