# Instruments — 메모리·누수·핫스팟을 실측으로 잡는 도구상자

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Allocations 도구가 보여주는 "Persistent" vs "Transient" 카운트는 정확히 무엇이며, 어떻게 해석하는가?
- Leaks 도구는 어떤 메커니즘으로 "도달 불가능한 객체 그래프"를 검출하는가? 순환 참조가 보이는 결정적 이유는?
- Time Profiler의 호출 트리에서 "Self Time"과 "Heaviest Stack Trace"를 어떻게 구분해 읽는가?
- ARC 트래픽은 어떻게 측정할 수 있는가? `swift_retain`/`swift_release` 호출 빈도가 핫스팟이 되는 시나리오는?
- Instruments는 SIL이 답해주지 못하는 어떤 질문에 답하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: SIL이 답해주지 못하는 두 가지 질문

Chapter 7-01/02에서 우리는 SIL을 통해 "컴파일러가 어떤 결정을 내렸는가" 라는 질문에 답했습니다. 그러나 SIL은 다음 두 질문에 답하지 못합니다.

1. **실제 시간이 어디로 가는가**: SIL은 어떤 함수에 인스트럭션이 몇 줄 들어있는지 알려주지만, 그 함수가 런타임에 얼마나 자주 호출되고 얼마나 오래 실행되는지는 알려주지 않습니다.
2. **메모리가 어떻게 자라는가**: SIL에는 `strong_retain`이 한 줄 들어있지만, 그 retain이 런타임에 몇 번 실행되어 카운트를 얼마까지 끌어올리는지는 알려주지 않습니다.

이 두 질문에 답하는 것이 **Instruments**의 역할입니다. Instruments는 Xcode에 포함된 프로파일러 묶음으로, dtrace 기반의 샘플링·트레이싱 인프라 위에서 동작합니다. 우리가 가장 자주 쓰는 세 가지 도구는 다음과 같습니다.

```
Allocations  — 모든 힙 할당을 추적, 카운트와 크기를 시계열로 표시
Leaks        — 도달 불가능하지만 카운트가 0이 아닌 객체(누수)를 검출
Time Profiler — 일정 간격으로 콜 스택을 샘플링, 시간 분포를 호출 트리로 표시
```

이 셋을 능숙하게 다루는 것이 Swift 성능 작업의 마지막 퍼즐입니다.

---

## 😱 잘못된 이해

### Before: "Leaks가 안 잡히면 메모리 문제는 없다"

```swift
// ❌ 잘못된 이해
// "Leaks 도구를 돌렸는데 깨끗하니까 메모리는 문제 없다"

// ✅ 실제:
// Leaks는 "도달 불가능한데 카운트가 0이 아닌" 객체만 검출한다.
// 도달 가능하지만 *불필요하게 살아있는* 객체(abandoned memory)는 잡지 못한다.
// 예: 캐시에 무한정 쌓이는 객체, 정적 컬렉션에 보관된 옛 객체, NotificationCenter 옵저버.
// 이런 경우는 Allocations의 Persistent 카운트 추세를 봐야 잡힌다.
// "Leaks 깨끗 = 문제 없음"이 아니라 "Leaks 깨끗 + Persistent 안 자람 = 문제 없음".
```

### Before: "Time Profiler에서 가장 위에 있는 함수가 범인이다"

```swift
// ❌ 잘못된 이해
// "Heaviest Stack Trace의 맨 위 함수가 가장 느린 함수다"

// ✅ 실제:
// 호출 트리의 "Total Time"과 "Self Time"은 다른 의미를 가진다.
// Total Time: 이 함수와 그 자손들이 차지한 시간 합
// Self Time: 이 함수 본문에서만 보낸 시간 (자식 호출 제외)
// 진짜 핫스팟은 "Self Time이 큰 함수"다. Total Time만 보면 main 함수가 항상 100%로 보인다.
// Heaviest는 *경로*를 보여주는 것이지 단일 함수를 지목하는 것이 아니다.
```

### Before: "Allocations의 # Allocations 숫자만 보면 된다"

```swift
// ❌ 잘못된 이해
// "할당 횟수가 적으면 메모리는 효율적"

// ✅ 실제:
// Instruments의 Allocations는 두 가지 다른 숫자를 보여준다.
// # Allocations: 누적 할당 횟수 (해제된 것도 포함)
// # Persistent: 지금 살아있는 객체 수
// 누수의 단서는 Persistent의 *추세*(상승)지 누적 횟수가 아니다.
// 또 작은 객체 100만 개 할당이 큰 객체 한 개보다 GC/ARC 트래픽이 훨씬 비쌀 수 있다.
```

---

## ✨ 올바른 이해와 패턴

### After: 세 도구의 역할 분담

```
어떤 증상에 어떤 도구를 쓰는가:

  "앱이 느리다"                  → Time Profiler
  "메모리가 계속 자란다"          → Allocations (Persistent 추세)
  "닫은 화면이 해제되지 않는다"   → Leaks + Allocations 비교
  "GC가 없는데 왜 갑자기 느려지나" → Time Profiler에서 swift_release 비율 확인
  "어떤 코드 경로가 가장 자주 도는가" → Time Profiler 호출 트리

세 도구가 서로 보완:
  Allocations → "누가 메모리를 차지하는가" (정량)
  Leaks      → "그중 도달 불가능한 것은 무엇인가" (정성, 누수)
  Time Profiler → "그 모든 것을 만드는 데 얼마나 시간이 드는가" (시간)
```

### After: "Heap Generation"으로 누수 단서 좁히기

Allocations의 가장 강력한 기능 중 하나는 **Generation 마킹**입니다. 분석 도중 특정 시점에 "Mark Generation" 버튼을 누르면, 그 이후 새로 할당된 객체만 별도 그룹으로 추적할 수 있습니다.

```
워크플로우:
  [1] 앱 시작 후 안정 상태 도달 → Mark Generation A
  [2] 의심 동작 수행 (예: 화면 열고 닫기) → Mark Generation B
  [3] 안정 상태 복귀 → Mark Generation C
  [4] Generation B의 Persistent 카운트가 0이 되어야 정상
       0이 아니면 그 세대의 객체들이 화면을 닫은 후에도 살아남았다는 뜻
  [5] 살아남은 객체의 스택 트레이스를 따라 어떤 강한 참조가 잡고 있는지 추적
```

이 패턴은 SIL이 절대 보여주지 못하는 정보 — **"의도된 생명 주기 vs 실제 생명 주기의 차이"** — 를 정확히 잡아냅니다.

### After: Time Profiler에서 ARC 트래픽 찾기

```
Time Profiler 결과에서 다음 심볼이 상위에 보이면 ARC가 핫스팟이다:

  swift_retain
  swift_release
  swift_retain_n
  swift_release_n
  objc_retainAutoreleasedReturnValue
  bridge_object_retain

이 심볼들이 자주 보인다 → 컴파일러가 ARC를 제거하지 못한 경로가 있다
→ 그 호출자 스택을 따라 올라가면 ARC를 유발한 Swift 코드가 보인다
→ 보통 클로저 escape, existential, 클래스 타입의 잦은 대입이 원인
```

---

## 🔬 내부 동작 원리 — 도구들의 메커니즘

### 1. Allocations — malloc 후킹

Allocations는 macOS의 malloc 라이브러리 hook을 사용해 모든 힙 할당을 가로챕니다. `malloc`, `calloc`, `realloc`, `free` 같은 호출이 발생할 때마다 다음을 기록합니다.

- 할당된 크기
- 할당된 주소
- 할당 시점의 백트레이스 (각 프레임의 함수 심볼)
- 해당 객체의 카테고리 (Swift 클래스 이름, NSObject 서브클래스 등)

해제(`free`)도 동일하게 추적해 객체의 생존 기간을 계산합니다. "Persistent" 카운트는 "할당되었으나 아직 해제되지 않은 객체"의 수이며, "Transient" 카운트는 "할당되었다가 이미 해제된 객체"의 수입니다.

### 2. Leaks — Mark and Sweep 기반 도달성 검사

Leaks 도구는 일정 간격으로 다음 절차를 수행합니다.

```
[1] 모든 스레드를 일시 정지
[2] 루트 집합 식별:
     - 각 스레드의 스택과 레지스터에 있는 포인터
     - 전역 변수 영역
     - Autorelease 풀
[3] 루트에서 시작해 힙의 객체 그래프를 탐색 (mark)
[4] 모든 살아있는 객체와 비교
[5] "살아있지만 루트에서 도달할 수 없는" 객체 = 누수
[6] 스레드 재개
```

이는 본질적으로 가비지 컬렉터의 mark 단계와 동일한 알고리즘입니다. 차이점은 누수를 "수집"하지 않고 "보고"한다는 것입니다. 순환 참조는 이 알고리즘에 정확히 걸립니다 — 두 객체가 서로를 참조해 카운트가 0이 되지 않지만, 외부에서 도달할 수 없으므로 mark 단계에서 도달 불가능으로 분류되기 때문입니다.

### 3. Time Profiler — 주기적 콜 스택 샘플링

Time Profiler는 1ms(기본) 간격으로 모든 활성 스레드의 콜 스택을 떠와 기록합니다. 통계적 프로파일러이므로 **샘플링 노이즈**가 있지만, 충분히 오래 실행하면 함수별 시간 비율이 안정적으로 수렴합니다.

핵심 개념:
- **Self Time**: 해당 샘플에서 콜 스택의 맨 위에 있던 함수 — 본문 실행 중
- **Total Time**: 해당 샘플에서 콜 스택의 어디에든 있던 함수 — 본문 또는 자식 함수 실행 중
- **Heaviest Stack Trace**: 가장 많은 샘플을 차지한 단일 콜 스택 경로

함수 호출이 인라인되면 그 함수는 스택 트레이스에서 사라지므로, `-O` 빌드의 Time Profiler 결과는 디버그 빌드와 다르게 보일 수 있습니다.

### 4. 디버그 빌드 vs 릴리즈 빌드

성능 측정은 항상 **릴리즈 구성**에서 수행해야 합니다. 디버그 빌드는 ARC 트래픽도 많고 인라인이 안 되어 성능 특성이 완전히 다릅니다. 그러나 **메모리 누수 검출**은 디버그 빌드에서도 의미가 있습니다 — 누수의 원인이 코드 구조이지 최적화의 산물이 아니기 때문입니다.

```
권장 빌드 구성:
  Allocations + Leaks (메모리)      : 디버그 또는 릴리즈
  Time Profiler (성능)             : 반드시 릴리즈 + dSYM 보존
  System Trace (스레드/스케줄링)    : 릴리즈
```

---

## 💻 실험으로 확인하기

### 실험 1: Allocations로 COW 복사 시점 관찰

Chapter 3에서 다룬 Copy-on-Write가 실제로 언제 발동하는지를 Allocations로 직접 확인합니다.

```swift
import Foundation

func experiment() {
    var a = Array(repeating: 0, count: 100_000)
    var b = a                  // 버퍼 공유 — 새 할당 없음
    print(b[0])                // 읽기 — 여전히 공유
    b[0] = 1                   // 쓰기 — 여기서 복사 발동
    print(a[0], b[0])
}
```

Instruments 워크플로우:
```
[1] Xcode → Product → Profile (Cmd+I) — 릴리즈 빌드로 Instruments 실행
[2] Allocations 템플릿 선택
[3] Record 시작
[4] experiment() 호출
[5] 정지 후 "Allocation Summary"에서 "Swift.ContiguousArray<Int>" 검색
[6] # Allocations 카운트와 # Persistent 카운트 확인
    → 한 번 할당, b의 쓰기 시점에 또 한 번 할당이 보임
[7] 두 번째 할당의 백트레이스를 펼쳐 어떤 코드 라인에서 발생했는지 확인
```

이 한 실험으로 "Array 대입은 무료, 쓰기에서만 복사" 라는 COW의 본질이 실측으로 보입니다.

### 실험 2: Leaks로 순환 참조 검출

```swift
class Person {
    var car: Car?
}

class Car {
    var owner: Person?
}

func makeCycle() {
    let p = Person()
    let c = Car()
    p.car = c
    c.owner = p              // 강한 순환 참조
    // p와 c가 함수 종료 시 release되지만 카운트는 0이 되지 않음
}

for _ in 0..<1000 {
    makeCycle()
}
```

Instruments에서 Leaks 템플릿을 선택하고 위 코드를 실행하면, 빨간색 다이아몬드 마커가 타임라인에 나타납니다. "Cycles & Roots" 뷰로 전환하면 `Person ↔ Car`의 순환 그래프가 시각적으로 표시됩니다.

해결책으로 `Car.owner`에 `weak`를 붙이고 다시 측정하면 누수가 사라지는 것이 확인됩니다.

### 실험 3: Time Profiler로 ARC 트래픽 핫스팟 찾기

```swift
protocol Logger {
    func log(_ msg: String)
}

class ConsoleLogger: Logger {
    func log(_ msg: String) { /* no-op for benchmark */ }
}

func hot(_ logger: any Logger, n: Int) {
    for _ in 0..<n {
        logger.log("event")
    }
}

let l = ConsoleLogger()
hot(l, n: 10_000_000)
```

Time Profiler 결과:
```
[1] 호출 트리에서 "Invert Call Tree"와 "Hide System Libraries" 체크
[2] Self Time 기준 정렬
[3] 상위 항목 확인:
     swift_retain  (전체 시간의 15~25%)
     swift_release
     existential dispatch 관련 심볼
[4] 이 심볼들의 호출자 트리를 펼치면 hot 함수가 보임
[5] any Logger를 some Logger 또는 ConsoleLogger 직접 타입으로 바꾸고 재측정
[6] swift_retain의 비율이 거의 0으로 떨어지는 것이 보임
```

이 실험은 SIL의 `witness_method` + ARC 페어가 **실제 실행 시간의 1/4까지** 차지할 수 있음을 정량적으로 보여줍니다.

### 실험 4: Generation 마킹으로 화면 누수 추적

```
[1] iOS 앱을 Instruments + Allocations로 실행
[2] 홈 화면에 진입 → Mark Generation
[3] 의심 뷰컨트롤러를 열기 → 닫기를 5회 반복
[4] 매번 Mark Generation
[5] Generation A, B, C... 각각에서
    "VC 클래스 이름"의 Persistent 카운트가 0이 되는지 확인
[6] 0이 아니라면, 해당 객체의 백트레이스로 가서
    어떤 강한 참조가 잡고 있는지 추적
[7] 보통은 클로저 캡처([weak self] 누락) 또는 NotificationCenter 옵저버가 원인
```

---

## 📊 측정

```
Instruments의 정량적 가이드라인 (Apple Silicon, 일반 iOS 앱 기준):

  Allocations
    측정 오버헤드 : 10~30%
    이상적 사용   : 짧은 시나리오(30초~3분) 반복
    핵심 지표     : Persistent 카운트 추세, Heap Growth bytes

  Leaks
    측정 오버헤드 : 5~15%
    동작 주기     : 기본 10초마다 도달성 검사 (수동 트리거 가능)
    한계         : Abandoned memory는 잡지 못함

  Time Profiler
    측정 오버헤드 : 1~5%
    샘플링 간격   : 기본 1ms (10초 → 10000 샘플)
    필요 시간     : 통계적 의미를 가지려면 최소 5~10초 측정
    스코프 효과   : 부분 측정 시 측정 구간만 분석 가능

전형적 핫스팟 분포 (잘 최적화된 Swift 앱):
  swift_retain/release 합계 : 1~3% (정상)
  Foundation/UIKit 시스템   : 30~50%
  실제 비즈니스 로직        : 40~60%

ARC 트래픽이 5%를 넘으면 의심:
  any P existential 과다 사용
  클래스 타입의 빈번한 함수 인자 전달
  escaping closure의 캡처 빈도
  Foundation NSObject와의 빈번한 변환
```

---

## 🤔 트레이드오프

```
Instruments를 쓰는 것의 한계와 비용:

  과한 신뢰의 위험
    Instruments 측정값은 *그 시나리오*에서만 유효
    실제 사용 패턴과 다른 시나리오를 측정하면 잘못된 결론
    → 측정 대상은 실제 사용 시나리오를 충실히 재현해야 함

  관측자 효과
    측정 자체가 실행 시간에 영향
    특히 Allocations는 10~30% 느려짐
    → 절대 시간이 아니라 *비율*과 *추세*에 집중

  메모리 vs 시간의 분리 불가능성
    Allocations와 Time Profiler를 동시에 켤 수 없는 경우가 많음
    → 별도 세션으로 두 번 측정하고 교차 검증

  심볼 가시성
    릴리즈 빌드는 인라인으로 함수가 사라지고
    dSYM이 없으면 스택 트레이스가 16진수로 표시
    → 항상 dSYM을 보존하고 Instruments 실행 시 경로 지정

  SIL과의 상호 보완 필요
    Instruments는 *현상*을 보여주지만 *원인*을 설명하지 못함
    예: "Self Time이 큰 함수"는 보이지만 "왜 그 함수가 느린지"는 모름
    → SIL로 어떤 디스패치/ARC가 일어났는지 함께 확인

언제 Instruments가 적합하지 않은가:
  마이크로벤치마크 (1ms 미만 측정) — 샘플링 노이즈가 큼
  머신 코드 수준 최적화 — Counters/PMU가 더 적합
  멀티스레드 데드락 — System Trace가 더 직접적
```

`Instruments는 만능이 아닙니다`. 측정값을 SIL 분석과 결합할 때만 "왜 그러한가"의 답을 줍니다. 다음 문서는 이 결합을 한 시나리오에 모아 실제 진단 워크플로우로 보여줍니다.

---

## 📌 핵심 정리

Instruments는 SIL이 답해주지 못하는 두 질문 — **"실제 시간이 어디로 가는가"** 와 **"메모리가 어떻게 자라는가"** — 에 답합니다. Allocations는 malloc 후킹으로 모든 힙 할당의 백트레이스를 수집하고, Persistent vs Transient 카운트의 추세로 메모리 패턴을 진단합니다. Leaks는 주기적으로 mark and sweep을 수행해 도달 불가능한 객체 그래프, 즉 누수를 검출합니다. Time Profiler는 1ms 간격으로 콜 스택을 샘플링해 시간 분포를 보여줍니다.

가장 강력한 사용 패턴은 **Generation 마킹**(메모리 측면)과 **Heaviest Stack Trace 분석**(시간 측면)입니다. 전자는 의심 동작의 전후를 표시해 그 사이에 살아남은 객체를 좁히고, 후자는 가장 많은 시간을 차지한 콜 스택 경로를 단일 화면에 보여줍니다.

`swift_retain`/`swift_release` 같은 ARC 심볼이 Time Profiler 상위에 나타나면 그것 자체가 진단 단서입니다 — 컴파일러가 ARC를 제거하지 못한 경로가 있다는 신호이고, 그 호출자 스택을 따라가면 existential, escaping closure, 잦은 클래스 인자 전달 같은 패턴이 보입니다. Leaks가 깨끗해도 Allocations의 Persistent가 계속 자라면 abandoned memory 문제가 있는 것이고, 이는 도달성으로는 잡히지 않으므로 캐시·옵저버·정적 컬렉션을 의심해야 합니다.

마지막 문서에서는 이 모든 도구를 결합한 한 시나리오를 진단부터 수정까지 끝까지 따라갑니다.

---

## 🤔 생각해볼 문제

**Q1.** Leaks 도구가 "누수 없음"을 보고했는데도 앱의 메모리 사용량이 시간에 따라 계속 증가한다. 어떤 가능성을 의심해야 하며, 어떤 도구로 확인하는가?

**Q2.** Time Profiler에서 `swift_retain`이 Self Time의 상위 3위 안에 들어 있다. 이 사실에서 어떤 코드 패턴이 의심되며, SIL의 어떤 인스트럭션을 확인해야 하는가?

**Q3.** 디버그 빌드의 Time Profiler 결과와 릴리즈 빌드의 결과가 크게 다르다. 어느 쪽이 진실인가? 두 결과의 차이가 의미하는 바는 무엇인가?

> 💡 **해설**
>
> **Q1.** 가장 가능성이 높은 원인은 **abandoned memory** 입니다. 누수가 아닌, 도달은 가능하지만 더 이상 필요하지 않은 객체들이 어딘가에 보관되어 계속 쌓이는 상황입니다. 전형적 사례는 첫째, 정적 또는 싱글턴 컬렉션(예: `static var cache: [String: Object] = [:]`)에 객체를 계속 추가만 하고 비우지 않는 경우. 둘째, NotificationCenter나 KVO 옵저버를 등록하고 해제하지 않아 객체가 옵저버 목록을 통해 도달 가능하게 유지되는 경우. 셋째, Combine의 `AnyCancellable`을 set에 저장하고 정리하지 않는 경우. 진단 도구는 Allocations이며, 핵심 워크플로우는 **Generation 마킹** 입니다. 의심 동작 전후로 Generation을 마킹하고, 그 세대의 Persistent 객체가 동작 종료 후에도 0으로 돌아가지 않는지 확인합니다. 살아남은 객체의 백트레이스를 따라 어디서 강한 참조가 유지되고 있는지 추적하면 원인이 보입니다.
>
> **Q2.** `swift_retain`이 상위에 보이면 컴파일러가 ARC 트래픽을 제거하지 못한 코드 경로가 있다는 신호입니다. 가장 흔한 원인은 첫째, `any Protocol` existential을 함수 인자나 컬렉션 원소로 자주 사용하는 경우입니다 — existential은 컴파일러가 정적 타입을 알 수 없어 ARC 분석이 보수적으로 동작합니다. 둘째, escaping closure가 클래스 인스턴스를 캡처하는 경우 — escape 분석이 끝나지 않으면 retain이 제거되지 않습니다. 셋째, 클래스 타입을 함수 인자로 자주 전달하는 경우 — 호출 규약이 `@guaranteed`로 풀리지 못하면 페어가 남습니다. SIL에서는 핫패스 함수의 `strong_retain`/`strong_release` 개수를 세어 보고, 그 retain이 `@owned` 인자 전달인지, `witness_method` 직전인지, escaping closure 캡처인지 확인합니다. 해결책은 보통 `any` 를 `some` 으로 바꾸기, 클로저 캡처 리스트로 명시적 `[weak]`/`[unowned]` 사용, struct 값 타입으로의 전환입니다.
>
> **Q3.** 어느 쪽도 단독으로는 "진실"이 아니지만, **릴리즈 빌드가 사용자에게 닿는 진실**입니다. 디버그 빌드는 ARC 페어가 거의 제거되지 않고, 인라인이 안 되고, 제네릭 특수화가 보존됩니다. 그 결과 디버그 Time Profiler는 "ARC와 디스패치가 압도적 비중을 차지하는" 그림을 보여주지만, 이는 출시 후 사용자가 경험하는 성능과는 거리가 멉니다. 반대로 릴리즈 빌드의 결과는 사용자가 실제로 보는 성능이지만, 인라인으로 호출 트리가 평탄해져 "어떤 함수가 어떤 함수를 호출하는가" 라는 구조가 보이지 않을 수 있습니다. 두 결과의 차이가 의미하는 바는 컴파일러 최적화가 정확히 무엇을 했는지의 양적 측정입니다. 디버그에서 90%였던 함수가 릴리즈에서 5%가 되었다면 그 함수는 인라인+ARC 제거로 거의 사라진 것이고, 디버그와 릴리즈에서 비슷한 비율을 유지한 함수는 최적화가 손대지 않은 진짜 핫스팟입니다. 실무 워크플로우는 항상 릴리즈로 측정하고, 추가 단서가 필요할 때 디버그로 보강하는 것입니다.

---

<div align="center">

**[⬅️ 이전: 최적화](./02-optimization.md)** | **[다음: 종합 — 진단부터 수정까지 ➡️](./04-diagnose-and-fix.md)**

</div>
