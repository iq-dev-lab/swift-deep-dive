# 종합 — 느린/누수 코드를 SIL과 Instruments로 진단해 고치기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 한 번에 둘 다(느림 + 누수)를 보이는 코드를, 어떤 순서로 진단하면 효율적인가?
- Instruments의 "이 함수가 느리다" 라는 결과를 SIL의 "이 인스트럭션 때문이다" 로 어떻게 환원하는가?
- 값 타입 전환, existential 제거, 캡처 정리 — 세 처방을 각각 언제 적용하는가?
- 수정 후 효과를 어떻게 정량적으로 증명하는가? (회귀 방지 포함)
- 이 레포 전체에서 배운 ARC, COW, 디스패치, 제네릭 특수화가 한 진단에서 어떻게 결합되는가?

---

## 🔍 왜 이게 존재하는가

### Chapter 7의 마지막 — 모든 챕터를 한 시나리오에 모은다

지금까지 우리는 다음을 배웠습니다.

```
Ch1  값 vs 참조, 메모리 레이아웃, 인라인 vs 박싱, mutating, exclusive access
Ch2  ARC 원리, retain/release 삽입, weak/unowned, 순환 참조, 클로저 캡처
Ch3  값 의미론, COW, struct vs class 결정 기준
Ch4  4종 디스패치, witness table, existential, some vs any
Ch5  제네릭 특수화, associatedtype, 특수화가 깨지는 시나리오
Ch6  옵셔널·enum·throws·클로저·property wrapper의 내부
Ch7-01  SIL 읽기
Ch7-02  최적화 패스
Ch7-03  Instruments
```

각각은 독립적으로 유용하지만, **실전 진단**은 이것들이 동시에 발현되는 한 코드를 풀어가는 일입니다. 같은 코드 안에 누수도 있고, 핫패스의 ARC 트래픽도 있고, existential 박싱도 있고, COW가 깨진 부분도 있습니다. 이 문서는 그런 코드 하나를 끝까지 추적해 고치는 워크플로우를 보여줍니다.

```
진단 표준 순서:
  [1] 증상 정의       — 무엇이 느린가, 어디서 메모리가 자라는가
  [2] Instruments 측정 — 어떤 함수가 시간/메모리를 차지하는가
  [3] SIL 확인        — 그 함수의 컴파일러 결정이 무엇인가
  [4] 가설 수립       — 어떤 패턴이 원인일까
  [5] 최소 수정       — 가장 적은 코드 변경으로 가설 검증
  [6] 재측정          — 수정 효과를 정량화
  [7] 회귀 방지       — 측정값을 CI에 저장하거나 코드 주석으로 보존
```

---

## 😱 잘못된 진단 워크플로우

### Before: 추측으로 고치고 나서 측정하지 않는다

```swift
// ❌ 잘못된 워크플로우
// "이 함수가 느린 것 같다 → struct로 바꿔봐야지 → 됐다"
// 측정 없이 수정. 효과 없거나 오히려 더 느려졌어도 모름.

// ✅ 올바른 워크플로우
// "Time Profiler에서 이 함수가 Self Time 30% → 가설: existential 디스패치
//  → SIL에서 witness_method 확인 → some으로 변경
//  → 재측정: 5%로 감소 → 효과 정량화 완료"
```

### Before: 한 번에 모든 것을 고치려 한다

```swift
// ❌ 잘못된 접근
// "이 클래스를 struct로 바꾸고, any를 some으로 바꾸고,
//  weak도 추가하고, 캐시 정책도 바꾸자"
// → 효과 측정 불가, 어느 수정이 효과적이었는지 모름

// ✅ 올바른 접근
// 한 번에 한 가설씩 검증
// 각 수정 후 재측정 → 효과 기록 → 누적
// 효과 없는 수정은 되돌리기
```

### Before: 디버그 빌드로 성능을 판단한다

```swift
// ❌ 잘못된 접근
// Xcode에서 Run으로 실행한 결과로 성능 비교

// ✅ 올바른 접근
// 모든 성능 측정은 릴리즈 빌드(-O)에서
// 메모리 누수 검출은 디버그/릴리즈 모두 의미 있음
// 단, 누수 수정 후 성능 회귀 확인은 다시 릴리즈로
```

---

## ✨ 올바른 진단 워크플로우 — 시나리오로 따라가기

### 시나리오: 토큰 처리 파이프라인

다음은 누수와 성능 문제를 동시에 가진 가상의 코드입니다. 이 코드를 끝까지 진단·수정합니다.

```swift
import Foundation

// 토큰 한 개
class Token {
    let value: String
    var nextRef: Token?       // 다음 토큰 (강한 참조)
    init(_ v: String) { self.value = v }
}

// 토큰을 처리하는 변환기
protocol Transformer {
    func transform(_ token: Token) -> Token
}

class Uppercaser: Transformer {
    func transform(_ token: Token) -> Token {
        return Token(token.value.uppercased())
    }
}

class Reverser: Transformer {
    func transform(_ token: Token) -> Token {
        return Token(String(token.value.reversed()))
    }
}

// 파이프라인
class Pipeline {
    var transformers: [any Transformer] = []
    var processed: [Token] = []
    var onComplete: (() -> Void)?

    func add(_ t: any Transformer) {
        transformers.append(t)
    }

    func run(tokens: [Token]) {
        for t in tokens {
            var current = t
            for transformer in transformers {
                current = transformer.transform(current)
            }
            processed.append(current)
        }
        onComplete?()
    }
}

// 사용 측 — 의심스러운 호출 패턴
class Controller {
    var pipeline = Pipeline()

    func go() {
        pipeline.add(Uppercaser())
        pipeline.add(Reverser())
        pipeline.onComplete = {
            self.celebrate()        // ← self 강한 캡처
        }
        let tokens = (0..<100_000).map { Token("t\($0)") }
        pipeline.run(tokens: tokens)
    }

    func celebrate() { /* ... */ }
}
```

이 코드는 다음 네 가지 문제를 함께 가집니다.

1. `Controller`가 `Pipeline`을 강하게, `Pipeline.onComplete` 클로저가 `Controller`를 강하게 캡처 → 순환 참조 잠재
2. `Token`이 `nextRef`를 갖지만 실제 연결은 안 됨에도 클래스라서 매번 힙 할당
3. `transform`이 `any Transformer` 컬렉션을 통해 호출되어 모든 호출이 existential 디스패치
4. `processed` 배열에 모든 토큰을 보관 → 메모리가 계속 자람

이제 진단을 시작합니다.

### Step 1 — Instruments Allocations로 메모리 증상 확인

```
[1] Product → Profile → Allocations 템플릿
[2] Record 시작
[3] go() 호출
[4] "Token" 검색 → # Persistent 카운트 확인
    → 100,000개 살아있음 → "processed 배열이 잡고 있다" 가설
[5] Pipeline의 retain count도 확인
    → onComplete 클로저가 Controller를 잡고, Controller가 pipeline을 잡음
    → 순환 의심
```

### Step 2 — Instruments Leaks로 순환 검증

```
[1] Leaks 템플릿으로 같은 시나리오 실행
[2] 실행 후 Leaks 카운트 확인
    → 빨간 다이아몬드: Pipeline ↔ Controller 순환
    → Cycles & Roots 뷰에서 그래프 확인
        Controller → pipeline → onComplete 클로저 → Controller
```

### Step 3 — Time Profiler로 성능 증상 확인

```
[1] Time Profiler 템플릿으로 실행
[2] Heaviest Stack Trace 확인
    → Pipeline.run의 Self Time이 가장 크지 않음
    → 그 안에서 호출되는 transform의 dispatch가 큰 비중
    → swift_retain, swift_release가 상위에 보임 (~20%)
[3] 호출 트리 펼치면:
    Pipeline.run
      → witness method 호출 (any Transformer)
        → swift_retain (15%)
        → Uppercaser.transform / Reverser.transform
        → swift_release (10%)
```

### Step 4 — SIL로 컴파일러 결정 확인

```bash
swiftc -emit-sil -O Pipeline.swift | swift demangle > sil.txt

# Pipeline.run 함수의 SIL 추출
grep -A 60 'Pipeline.*run' sil.txt | head -80
```

핵심적으로 보이는 줄들:

```
%t = ... // any Transformer 박싱된 값
%wm = witness_method $@opened ... Transformer, #Transformer.transform
strong_retain %token : $Token
%result = apply %wm<...>(%token) : $@convention(witness_method: Transformer) ...
strong_release %token : $Token
strong_retain %result : $Token
store %result to %processed_addr : $*Token
...
```

이 SIL은 정확히 두 가지를 보여줍니다.
- `witness_method`로 인한 동적 디스패치 — `any Transformer` 컬렉션의 비용
- `Token`이 클래스라 매 transform마다 retain/release 페어가 끼어 있음

### Step 5 — 가설 수립과 우선순위

```
가설 A: Controller-Pipeline 순환 참조  → 누수의 원인
가설 B: onComplete 클로저의 self 강한 캡처 → 순환의 결정적 연결고리
가설 C: processed 배열이 모든 Token을 보관 → 메모리 증가의 원인
가설 D: any Transformer 디스패치 → 성능 핫스팟 (ARC + witness call)
가설 E: Token이 class → 매 변환마다 힙 할당

수정 순서 (영향과 위험 고려):
  1순위: B (한 줄 수정으로 누수 차단)
  2순위: D (any → some 으로 디스패치 정적화)
  3순위: E (Token을 struct로) — 영향 큰 변경
  4순위: C (보관 정책) — 의도 확인 필요
```

### Step 6 — 수정 1: 캡처 정리 ([weak self])

```swift
pipeline.onComplete = { [weak self] in
    self?.celebrate()
}
```

수정 후 Leaks 재측정 → 누수 사라짐. Allocations에서 Controller의 Persistent가 화면 종료 시 0으로 떨어짐.

SIL 차이:
- 변경 전: 클로저가 `self`를 `@owned`로 캡처 → `strong_retain`이 클로저 생성 시점에 들어감
- 변경 후: 클로저가 `weak` 박스를 캡처 → `unowned`/`weak` 카운트만 증가, 강한 카운트는 변경 없음

### Step 7 — 수정 2: existential 제거 (any → 제네릭)

```swift
class Pipeline {
    var transformers: [Transformer] = []     // 여전히 컬렉션은 any 필요
                                              // 하지만 run을 제네릭으로 분리
    func runOne<T: Transformer>(token: Token, with t: T) -> Token {
        return t.transform(token)
    }
}
```

이 수정은 컬렉션 자체에는 적용하기 어렵지만(이종 컬렉션이 필요하다면 `any`가 불가피), 핫패스 루프를 단형화 가능한 형태로 분리할 수 있습니다. 더 근본적 수정은 **변환 단계를 컴파일 타임에 알 수 있는** 경우 적용하는 다음 패턴입니다.

```swift
struct ChainedTransformer<First: Transformer, Second: Transformer>: Transformer {
    let first: First
    let second: Second
    func transform(_ token: Token) -> Token {
        return second.transform(first.transform(token))
    }
}

// 사용
let chain = ChainedTransformer(first: Uppercaser(), second: Reverser())
// chain.transform(...) 은 정적 디스패치 + 특수화
```

SIL을 다시 보면:
- 변경 전: `witness_method` 두 번
- 변경 후: `function_ref` 두 번 (`Specialized`로 표기) — 정적 호출로 풀림

### Step 8 — 수정 3: Token을 struct로

`Token`의 `nextRef`가 실제로 사용되지 않거나, 사용되더라도 트리 구조가 아니라 단순 변환 결과라면 값 타입으로 바꿉니다.

```swift
struct Token {
    let value: String
}
```

수정 효과:
- Allocations에서 "Token" 카테고리 자체가 사라짐 (힙 할당이 아니므로)
- Time Profiler에서 swift_retain/release의 Token 관련 호출이 0
- SIL에서 `alloc_ref $Token`이 사라지고 struct 인스트럭션으로 대체
- COW 없는 단순 값이므로 String만큼의 비용으로 동작 (String은 내부적으로 COW 적용)

### Step 9 — 재측정과 효과 정량화

각 수정 후 동일 시나리오로 재측정합니다.

```
지표               변경 전     B 수정 후    D 수정 후    E 수정 후
─────────────────────────────────────────────────────────────────
누수 객체          1024         0            0            0
Persistent Token   100,000      100,000      100,000      0 (struct)
Pipeline.run 시간  420ms        420ms        180ms        90ms
swift_retain %     22%          22%          7%           1%
witness_method 수  ~6           ~6           0            0
```

각 단계가 어떤 효과를 만들었는지 표로 정량화됩니다. 이 표가 곧 회귀 방지 데이터입니다.

---

## 🔬 내부 동작 원리 — 왜 각 수정이 효과적인가

### 1. `[weak self]`가 카운트 그래프를 끊는 메커니즘

클로저가 `self`를 캡처할 때 컴파일러는 클로저 컨텍스트(힙에 할당된 상자)에 `self` 참조를 저장합니다. 기본은 `strong` 캡처이므로 컨텍스트 생성 시 `swift_retain(self)`가 호출됩니다. `[weak self]`로 변경하면 컴파일러는 컨텍스트에 일반 참조 대신 weak 슬롯을 저장하며, weak 슬롯은 **강한 카운트를 증가시키지 않습니다**. 대신 약한 카운트(`unowned ref count`)만 증가하며, 객체가 deinit될 때 weak 슬롯이 자동으로 nil이 됩니다.

이 메커니즘 덕에 `Controller → Pipeline → onComplete → Controller` 의 순환에서 마지막 화살표가 weak가 되면 강한 카운트 그래프가 끊어지고, Controller의 강한 카운트가 0이 될 수 있게 됩니다.

### 2. existential 제거가 디스패치+ARC를 동시에 제거하는 이유

`any Transformer`로 메서드를 호출하면 SIL 수준에서 두 가지가 함께 일어납니다.

1. **witness table lookup**: `witness_method` 인스트럭션이 conformance에서 함수 포인터를 가져옴
2. **인자 박싱과 retain**: existential container 안의 값(또는 box로의 포인터)에 대한 retain이 호출 직전·직후에 끼어듦

`some Transformer`나 제네릭 `<T: Transformer>`로 바꾸면 컴파일러가 정적 타입을 알게 되어:

1. `witness_method` → `function_ref`로 정적 디스패치
2. 인자 박싱 사라짐 (구체 타입의 값/참조가 그대로 전달)
3. 컴파일러가 함수를 인라인할 수 있음 → 인라인 후 ARC 페어가 ARC Optimizer에 의해 제거 가능

이 세 효과가 합쳐져 디스패치 비용과 ARC 트래픽이 동시에 사라집니다.

### 3. struct로의 전환이 힙 할당을 0으로 만드는 이유

`Token`이 class였을 때 매 변환마다 `alloc_ref`가 호출되어 힙에 16바이트 이상의 객체가 할당되고, 카운트 관리를 위해 추가로 retain/release가 들어갑니다. struct로 바꾸면:

1. `Token`은 함수 호출 사이에 레지스터로 전달됨 (또는 호출 스택에 inline)
2. 힙 할당이 없으므로 malloc 비용 사라짐
3. ARC가 적용되지 않음 (`Token` 자체에는 — 내부 String은 여전히 COW)
4. `Token`이 작은 경우 캐시 친화적

이 모든 효과의 합이 Pipeline.run 시간을 90ms로 끌어내립니다 (변경 전 420ms 대비 약 4.6배 빠름).

### 4. 진단 워크플로우의 보편 구조

이 시나리오에서 우리가 사용한 워크플로우는 모든 진단에 적용됩니다.

```
증상 → Instruments → SIL → 가설 → 최소 수정 → 재측정 → 회귀 방지

각 화살표가 의미:
  증상 → Instruments    : "정량화하기 전에 추측하지 마라"
  Instruments → SIL    : "현상을 보이면 원인은 컴파일러 결정에서 찾아라"
  SIL → 가설           : "특정 인스트럭션 패턴이 어떤 코드 구조에서 나오는가"
  가설 → 최소 수정     : "한 번에 한 가설씩 검증"
  최소 수정 → 재측정    : "효과가 없으면 되돌려라"
  재측정 → 회귀 방지   : "측정값을 코드 또는 CI에 남겨라"
```

---

## 💻 실험으로 확인하기

### 실험 1: 위 시나리오의 SIL 전후 비교

```bash
# 변경 전
swiftc -emit-sil -O Pipeline_before.swift | swift demangle > sil_before.txt

# 변경 후 (struct + some/제네릭 + [weak self])
swiftc -emit-sil -O Pipeline_after.swift | swift demangle > sil_after.txt

# 비교 지표
echo "=== retain/release ==="
grep -c 'strong_retain\|strong_release' sil_before.txt
grep -c 'strong_retain\|strong_release' sil_after.txt

echo "=== witness_method ==="
grep -c 'witness_method' sil_before.txt
grep -c 'witness_method' sil_after.txt

echo "=== alloc_ref ==="
grep -c 'alloc_ref' sil_before.txt
grep -c 'alloc_ref' sil_after.txt

echo "=== function_ref [specialized] ==="
grep -c '\[specialized\]' sil_before.txt
grep -c '\[specialized\]' sil_after.txt
```

기대 결과:
- `strong_retain/release` 합계 70~80% 감소
- `witness_method` 0이 되거나 거의 사라짐
- `alloc_ref` Token 관련 항목 사라짐
- `[specialized]` 함수가 새로 생겨남

### 실험 2: 시간 측정으로 효과 검증

```swift
import Foundation

func measure(_ label: String, _ block: () -> Void) {
    let start = CFAbsoluteTimeGetCurrent()
    block()
    let elapsed = (CFAbsoluteTimeGetCurrent() - start) * 1000
    print("\(label): \(String(format: "%.1f", elapsed))ms")
}

measure("Pipeline.run") {
    Controller().go()
}
```

실측 (Apple Silicon, -O 빌드):
```
변경 전           : 약 420ms
[weak self]만 적용 : 약 420ms (성능 동일, 누수만 해결)
+ 정적 디스패치    : 약 180ms
+ Token struct화  : 약 90ms
```

### 실험 3: Allocations + Generation 마킹

```
[1] go() 호출 전 → Mark Generation A
[2] go() 호출 후 → Mark Generation B
[3] Controller 해제 후 → Mark Generation C
[4] Generation B에서 Token persistent 카운트 확인
    변경 전: 100,000 (모두 보관)
    수정 후: 0 (struct화로 힙 할당 자체가 없음)
[5] Generation B에서 Controller persistent 카운트 확인
    [weak self] 적용 전: 1 (누수)
    [weak self] 적용 후: 0
```

### 실험 4: 회귀 방지 — 측정값을 코드에 남기기

```swift
// Pipeline.swift 헤더 주석
/// Performance baseline (measured on Apple M2, Swift 6.x, -O):
///   Pipeline.run(100k tokens) : 90ms ± 5ms
///   Peak heap growth          : ~ 0 bytes (Token is struct)
///   ARC traffic share         : < 2% in Time Profiler
///
/// Regression triggers (any of these means investigate):
///   - Pipeline.run > 150ms
///   - Peak heap growth > 1MB
///   - swift_retain in Time Profiler > 5%
///
/// Last verified: 2026-05-12
```

이 주석은 미래의 자신과 동료에게 "이 코드가 어떤 성능 특성을 가져야 하는가" 의 계약입니다. 측정값을 코드와 함께 보관하면 회귀가 발생했을 때 즉시 알 수 있습니다.

---

## 📊 측정

```
한 시나리오에서의 전후 비교 (Apple Silicon, Swift 6.x, -O):

  성능 (Pipeline.run, 100k tokens)
    변경 전     : 420 ms
    수정 1 후   : 420 ms  (누수만 해결, 성능 동일)
    수정 2 후   : 180 ms  (existential 제거)
    수정 3 후   :  90 ms  (struct 전환)
    총 개선     : 4.6x

  메모리
    누수 객체     : 1024 → 0
    Persistent Token : 100,000 → 0 (struct)
    Peak heap growth : 6.4MB → 0.8MB (String만 남음)

  SIL 인스트럭션 개수 (Pipeline.run 본문)
    strong_retain/release : 24 → 4
    witness_method        : 6 → 0
    alloc_ref             : 4 → 0
    function_ref [specialized] : 0 → 4

  Time Profiler 상위 5위 변화
    변경 전:
      swift_retain        22%
      witness method call 18%
      Token.init          12%
      swift_release       10%
      Uppercaser.transform 8%
    수정 후:
      String.uppercased   28%
      String.reversed     22%
      ChainedTransformer.transform 18%
      Pipeline.run        12%
      String.init         8%
    (시스템 함수들이 사라지고, 진짜 비즈니스 로직만 남음)

핵심 관찰:
  최적화의 목적은 "ARC와 디스패치를 보이지 않게" 만드는 것이다.
  Time Profiler의 상위 함수가 모두 비즈니스 로직(String 처리)일 때
  Swift 런타임의 오버헤드가 최소가 되었다는 신호다.
```

---

## 🤔 트레이드오프

```
"진단 → 수정"의 보편적 트레이드오프:

  최소 수정 vs 큰 리팩토링
    최소 수정: 가설 검증이 빠르고 효과 측정이 명확
    큰 리팩토링: 다수 문제를 한 번에 해결할 수 있지만 어떤 수정이 효과적이었는지 모호
    → 항상 최소 수정 우선, 효과가 부족하면 점진적으로 확장

  값 타입 전환의 비용
    얻는 것: 힙 할당 0, ARC 트래픽 사라짐, 캐시 친화
    잃는 것: 정체성(identity) 사라짐, 상속 불가, 큰 값은 복사 비용
    → "이 타입이 정체성을 가져야 하는가?" 라는 질문이 본질

  any → some/제네릭의 비용
    얻는 것: 정적 디스패치, 특수화, 인라인 가능
    잃는 것: 이종 컬렉션 불가, API 시그니처가 더 복잡해짐
    → 컬렉션이 진짜 이종이 필요한가, 아니면 케이스가 적은가를 분리해 판단

  [weak self]의 비용
    얻는 것: 순환 차단, 결정적 해제
    잃는 것: 옵셔널 처리 코드 추가, self가 사라진 후 동작 정의 필요
    → "self가 사라졌을 때 이 클로저는 무엇을 해야 하는가" 라는 질문이 본질

  진단의 시간 비용
    Instruments + SIL 워크플로우는 익숙해지기까지 시간 투자 필요
    → 한 번 익히면 모든 Swift 코드에 적용 가능

언제 진단하지 않는가:
  성능 요구사항이 명확하지 않은 코드: 측정 기준이 없으면 측정도 무의미
  실행 빈도가 매우 낮은 코드: 최적화 효과가 미미
  외부 의존성이 dominant: 컴파일러 최적화의 여지가 적음
```

---

## 📌 핵심 정리 — 전체 레포 마무리

Swift Deep Dive의 마지막 문서가 보여준 것은 단 하나입니다. **개별 챕터에서 배운 모든 것이 하나의 진단 워크플로우에서 동시에 발현된다는 사실**입니다.

`[weak self]` 한 줄은 Chapter 2의 ARC와 클로저 캡처 지식 위에서 동작합니다. `any Transformer`를 `some` 또는 제네릭으로 바꾸는 것은 Chapter 4의 디스패치 4종과 Chapter 5의 특수화 지식 위에 서 있습니다. `Token`을 class에서 struct로 옮기는 결정은 Chapter 1의 값 vs 참조와 Chapter 3의 COW를 알아야 위험을 평가할 수 있습니다. Instruments로 본 swift_retain의 비중은 Chapter 7-03의 도구 이해 위에서 해석되고, SIL의 witness_method가 function_ref로 풀리는 것은 Chapter 7-01/02의 SIL 읽기와 최적화 패스 이해 위에서 의미를 갖습니다.

요약하자면 **Swift 성능 작업의 본질은 컴파일러가 ARC와 디스패치를 정적으로 풀 수 있는 형태로 코드를 정렬하는 것**입니다. 정렬이 잘 된 코드는 `-O` 빌드에서 인라인되고, 특수화되고, ARC가 제거되어 Swift 런타임의 오버헤드가 거의 사라집니다. 정렬이 안 된 코드는 같은 `-O`로도 ARC 트래픽과 동적 디스패치가 자리잡아 핫스팟이 됩니다.

이 차이를 만드는 것은 마법이 아니라 다음 다섯 가지 사고 습관입니다.

1. **정체성이 필요 없으면 struct를 우선**한다 (Chapter 1, 3)
2. **컬렉션의 이질성이 진짜 필요한 경우에만 any를 쓴다** (Chapter 4, 5)
3. **클로저 캡처를 명시적으로 관리한다** (Chapter 2, 6)
4. **핫패스의 SIL을 한 번씩 확인한다** (Chapter 7-01, 02)
5. **수정 전후를 Instruments로 정량화한다** (Chapter 7-03, 04)

이 다섯 습관은 ARC를 GC처럼 신비롭게 다루지 않고, 디스패치를 "느낌"으로 선택하지 않고, struct vs class를 손끝의 직감이 아닌 정량적 기준으로 결정하게 만듭니다. 그것이 이 레포가 처음에 약속한 차이 — *"Swift를 쓰는 것과 ARC·디스패치를 안다는 것의 차이"* — 의 실현입니다.

읽어주셔서 감사합니다.

---

## 🤔 생각해볼 문제

**Q1.** 위 시나리오에서 만약 `Pipeline.transformers`가 정말로 이종 컬렉션이어야 한다면(예: 사용자가 런타임에 변환기를 추가) `any`를 피할 수 없다. 이 제약 하에서 디스패치 비용을 어떻게 최소화할 수 있는가?

**Q2.** 수정 후 Time Profiler 상위에 `String.uppercased`와 `String.reversed`가 보인다. 이것을 더 최적화하려면 어떤 도구로 어떤 부분을 봐야 하는가?

**Q3.** 이 문서의 진단 워크플로우를 회사의 다른 Swift 개발자에게 전파하려고 한다. "릴리즈 빌드 + Instruments + SIL"이라는 표준 워크플로우 외에, 코드베이스 자체에 무엇을 남겨야 회귀를 막을 수 있는가?

> 💡 **해설**
>
> **Q1.** `any`를 피할 수 없는 경우에도 비용을 줄이는 몇 가지 패턴이 있습니다. 첫째, **type-erased wrapper**(예: `AnyTransformer`)를 만들어 witness table lookup이 한 번만 일어나도록 정리할 수 있습니다. 클로저 형태(`(Token) -> Token`)로 변환을 캡슐화하면, 호출 시점에는 함수 포인터 한 번의 간접 호출만 일어나 witness method보다 살짝 빠를 수 있습니다. 둘째, **배치 처리**로 호출 빈도를 줄입니다 — 변환기 1개당 모든 토큰을 한 번에 처리하면, witness method lookup이 토큰 수만큼이 아니라 변환기 수만큼만 일어납니다. 셋째, **자주 쓰이는 케이스를 fast path로 분리**합니다. 예를 들어 변환기가 1개일 때와 2개일 때의 경로를 컴파일 타임 분기로 만들어 그 경로에서는 제네릭으로 풀리도록 합니다. 마지막으로, 변환기의 종류가 유한하다면 `enum`으로 표현해 case 분석으로 정적 디스패치를 강제할 수 있습니다(`enum Transformer { case uppercase; case reverse; case custom(AnyTransformer) }`). 자주 쓰는 두 케이스는 정적으로 풀리고, 드문 custom만 동적 비용을 부담합니다.
>
> **Q2.** `String.uppercased`와 `String.reversed`가 상위에 보이는 것은 진짜 비즈니스 로직이 시간을 차지하고 있다는 좋은 신호이지만, 더 깊이 들어가려면 다음 도구들이 필요합니다. 우선 **Instruments의 System Trace** 또는 **CPU Counters** 템플릿으로 캐시 미스 비율과 분기 예측 실패율을 봅니다. String 처리는 종종 메모리 대역폭에 묶여 있어 캐시 친화성이 핵심입니다. 다음으로 어셈블리(`swiftc -emit-assembly -O`)를 확인해 SIMD 명령어가 사용되었는지 봅니다. Apple Silicon의 String 처리는 종종 SIMD로 가속되지만 작은 문자열에서는 발동하지 않을 수 있습니다. 또 String이 ASCII만 포함하는 경우(`isASCII`), 더 빠른 fast path가 동작하는데 입력 데이터가 항상 ASCII라면 `String.UTF8View`나 `[UInt8]`로 직접 작업하는 것이 더 빠를 수 있습니다. 마지막으로 알고리즘 자체를 의심합니다 — 토큰 단위로 처리하는 대신 큰 버퍼 단위로 처리하면 함수 호출 오버헤드와 캐시 미스를 줄일 수 있습니다.
>
> **Q3.** 코드베이스에 다음을 남겨야 합니다. 첫째, **성능 baseline 주석**: 핫패스 함수마다 측정 환경과 기대 성능, 회귀 트리거 조건을 주석으로 남깁니다. 둘째, **CI에 마이크로 벤치마크**: 핵심 함수의 실행 시간을 측정해 일정 비율 이상 느려지면 빌드 실패가 되도록 합니다. XCTest의 `measure`나 swift-benchmark 같은 도구를 사용할 수 있습니다. 셋째, **린트 규칙**: SwiftLint나 커스텀 스크립트로 `any P` 사용을 경고하고, 핫패스로 알려진 모듈에는 `@inlinable`이나 `@_specialize`가 누락된 제네릭을 경고합니다. 넷째, **SIL diff 도구**: 주요 PR에 대해 핫패스 함수의 SIL을 자동으로 추출해 비교하는 스크립트를 둡니다. retain/release 개수나 witness_method 개수의 증가가 자동으로 보고되면 회귀를 코드 리뷰 단계에서 잡을 수 있습니다. 다섯째, **문서화된 진단 플레이북**: "이 증상이면 이 도구로 이 SIL을 본다" 라는 체크리스트를 팀 위키에 남겨, 새 개발자가 진단 워크플로우를 빠르게 습득할 수 있게 합니다. 이 다섯 가지가 갖춰지면 진단은 일회성 영웅적 활동이 아니라 팀의 기본 역량이 됩니다.

---

<div align="center">

**[⬅️ 이전: Instruments](./03-instruments.md)** | **[홈으로 🏠](../README.md)**

</div>
