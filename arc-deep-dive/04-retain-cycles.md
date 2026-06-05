# 순환 참조 — 카운트가 0에 도달할 수 없는 그래프와 그것을 끊는 법

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 두 객체가 서로를 강하게 가리키면 왜 둘 다 영원히 풀리지 않는가? 수학적으로 증명할 수 있는가?
- GC 언어는 순환 참조를 어떻게 처리하는가? 왜 ARC는 그렇게 못 하는가?
- 순환을 끊을 때 weak / unowned 중 어느 쪽을 골라야 하는지의 결정 기준은?
- 3개 이상의 객체가 만드는 사이클(A→B→C→A)은 어떻게 끊는가?
- Instruments Leaks는 실제로 어떤 알고리즘으로 순환을 찾는가?

---

## 🔍 왜 이게 존재하는가

### 문제: ARC의 본질적 한계 — 도달 불가능 ≠ 카운트 0

GC는 "도달 불가능한 객체"를 모두 수거한다. mark-sweep 알고리즘은 루트(스택, 전역)에서 출발해 도달 가능한 객체에 마크를 찍고, 마크 안 된 모든 것을 쓸어버린다. 순환은 자연스럽게 처리된다 — 루트에서 도달 불가능한 사이클은 마크가 안 되니까 다 풀린다.

ARC는 다르다. ARC는 *지역적 정보*만으로 판단한다 — "내 strong count는 몇인가?" 카운트가 0이면 풀고, 1 이상이면 살린다. 사이클은 서로가 서로를 1씩 잡고 있어서 양쪽 다 0이 될 수 없다.

```swift
// 가장 단순한 사이클
class Person {
    var pet: Pet?
    deinit { print("Person deinit") }
}
class Pet {
    var owner: Person?
    deinit { print("Pet deinit") }
}

func makeCycle() {
    let p = Person()
    let q = Pet()
    p.pet = q          // p 강참조 q (q count = 2)
    q.owner = p        // q 강참조 p (p count = 2)
}
makeCycle()
// 함수가 끝나도 deinit이 호출되지 않는다 — 누수
```

```
함수 종료 시점의 카운트:

  지역변수 p, q 스코프 끝 →
    strong_release p  (count: 2 → 1)   ← 0이 안 됨
    strong_release q  (count: 2 → 1)   ← 0이 안 됨

  남은 참조:
    Person 객체 ── strong ──▶ Pet 객체
    Pet 객체    ── strong ──▶ Person 객체

  외부에서는 둘 다 도달 불가능 (지역변수 스코프 떠남)
  그러나 ARC 시각에서는 카운트가 1씩 살아있음 → 영원히 살아남음
  → 메모리 누수
```

ARC는 "도달 가능성"이라는 전역 정보를 못 본다. 보려면 GC처럼 트레이싱이 필요한데, 그건 ARC의 전제(전역 컬렉터 없음)를 깨버린다. 따라서 Swift는 *프로그래머가 표시*하도록 한다 — "이 참조는 카운트를 올리지 않는다(weak/unowned)"로.

---

## 😱 잘못된 이해

### Before: deinit이 호출 안 되면 코드 버그가 있는 거다

```swift
// ❌ 잘못된 이해
// "deinit이 안 불리네? deinit 안에 뭐가 잘못됐겠지"

// ✅ 실제:
// deinit 본문은 멀쩡하다. 그 deinit이 *호출조차 안 됨*
// 카운트가 0에 도달 못 했기 때문.
// 문제는 deinit이 아니라 "참조 그래프"에 있다.
```

### Before: weak를 어디든 붙이면 안전하다

```swift
// ❌ 잘못된 이해
class A {
    weak var b: B?     // weak로 안전!
}
class B {
    weak var a: A?     // weak로 안전!
}
let a = A()
let b = B()
a.b = b
b.a = a
// "이제 둘 다 weak이라 순환이 없겠지?"

// ✅ 실제:
// 양쪽 다 weak이면 *둘 중 누구도 서로를 살리지 못함*
// 지역변수 a, b가 사라지면 둘 다 카운트 0 → 즉시 deinit
// 원하던 게 "한쪽이 다른 쪽을 소유하는 관계"였다면 망가짐
// 한 쪽은 strong이어야 의미가 있고, 다른 쪽이 weak/unowned
```

### Before: 순환 참조는 두 객체에만 생긴다

```swift
// ❌ 잘못된 이해
// "A→B, B→A 같은 직접 순환만 누수다"

// ✅ 실제:
// 3개 이상도 가능: A→B→C→A
// 클로저가 self를 캡처하면서 self가 클로저를 보관: self → closure → self
// 컬렉션 안에 자기 자신: self.items.append(self)
// 비동기 콜백이 self를 잡고 있는데 self가 콜백 핸들을 들고 있을 때
//
// 검출은 그래프 탐색 — 보통 Instruments Leaks가 cycle-detection 알고리즘으로 찾아준다
```

---

## ✨ 올바른 이해와 패턴

### After: 사이클을 끊는 결정 트리

```
질문 1: 두 객체 사이의 관계가 "소유"인가 "참조"인가?
   소유  → 그쪽이 strong
   참조  → 그쪽이 weak/unowned

질문 2: 참조 대상의 수명이 자기 자신의 수명보다 길다는 보장이 있나?
   있다  → unowned (빠름, 옵셔널 X)
   없다  → weak (안전, 옵셔널 O)

전형적 예시:
  Person ── strong ──▶ Apartment    (Person이 Apartment를 소유?)
  Apartment ── weak ──▶ Person      (delegate 같은 관계)

  Child ── unowned ──▶ Parent       (Parent가 Child보다 먼저 안 죽음 명백)
  Parent ── strong ──▶ Child        (Parent가 Child를 소유)

  Closure ── unowned ──▶ self       (closure가 self 안에 저장된 경우 self가 closure를 살림)
                                    또는 weak (closure가 비동기로 살아남을 수 있으면)
```

### After: 메모리 그래프 보는 법

```
사이클 (누수):

   외부 강참조 모두 사라진 후

   ┌────────┐  strong   ┌────────┐
   │ Person │──────────▶│  Pet   │
   │ count=1│           │ count=1│
   └────────┘◀──────────└────────┘
              strong

   양쪽 카운트 1, 그러나 외부에서 도달 불가
   → 누수


끊은 그래프:

   ┌────────┐  strong   ┌────────┐
   │ Person │──────────▶│  Pet   │
   │ count=1│           │ count=1│
   └────────┘◀ ─ ─ ─ ─ ─└────────┘
              weak (count 0)

   외부 강참조 사라지면:
   Person count = 0 → deinit → Pet 참조 해제
   Pet count = 0 → deinit
```

### After: 클래스 정의 시 명확히 표시

```swift
class Person {
    var pet: Pet?       // 보통 strong
    var apartment: Apartment?
    deinit { print("Person deinit") }
}

class Pet {
    weak var owner: Person?     // 명시: 주인은 자기보다 오래 살 거지만 보장 못 함
    deinit { print("Pet deinit") }
}

class Apartment {
    weak var tenant: Person?    // delegate스러운 관계
    deinit { print("Apt deinit") }
}

// 함수에서
let p = Person()
let a = Apartment()
p.apartment = a
a.tenant = p
// 함수 종료 시: 
//   p release (count 1→0) → Person deinit → p.apartment release → a count 1→0 → Apt deinit
//   p.deinit이 a를 풀면 weak tenant는 자동 nil (side table 통해)
```

---

## 🔬 내부 동작 원리

### 1. 카운트 추적 — 사이클이 0에 못 가는 증명

```
정리: 두 객체 A, B 가 서로 strong이고 외부 strong이 모두 사라진 후
      A.count >= 1 이고 B.count >= 1 이다.

증명:
  외부 참조 사라진 시점에 A.count = a, B.count = b 라 하자.
  A는 B에 대해 strong 참조 1개를 가짐 → B.count의 1은 A로부터.
  B는 A에 대해 strong 참조 1개를 가짐 → A.count의 1은 B로부터.

  release가 발동되려면 누군가의 카운트가 0이 되어야 한다.
  A.count=0 이 되려면 B로부터의 참조도 사라져야 함 → B.deinit 호출 필요
  B.deinit이 호출되려면 B.count=0 이 필요 → A로부터의 참조 사라져야 함 → A.deinit
  순환 의존 → 둘 다 절대 0이 안 됨

→ ARC가 사이클을 자동으로 못 푸는 이유의 정확한 형식
```

### 2. SIL에서 보이는 사이클

```swift
class A { var b: B? }
class B { var a: A? }

func leak() {
    let a = A()
    let b = B()
    a.b = b
    b.a = a
}
```

```
// SIL 발췌 (단순화)

sil hidden @leak() -> () {
bb0:
  %0 = alloc_ref $A
  %1 = alloc_ref $B
  
  // a.b = b
  strong_retain %1                       // A가 B를 잡음 (B count: 1→2)
  %2 = ref_element_addr %0, #A.b
  store %1 to %2                         // 옛 nil은 release 없음
  
  // b.a = a
  strong_retain %0                       // B가 A를 잡음 (A count: 1→2)
  %3 = ref_element_addr %1, #B.a
  store %0 to %3
  
  // 함수 종료
  strong_release %1                      // 지역변수 b release (B count: 2→1)
  strong_release %0                      // 지역변수 a release (A count: 2→1)
  // 끝 — A count=1, B count=1, deinit 안 호출됨
  return
}
```

SIL을 봐도 명백하다 — release 4번이 있지만 어디서도 카운트가 0이 되지 않는다.

### 3. weak를 도입한 경우

```swift
class A { var b: B? }
class B { weak var a: A? }

func noLeak() {
    let a = A()
    let b = B()
    a.b = b
    b.a = a
}
```

```
// SIL 발췌

sil hidden @noLeak() -> () {
bb0:
  %0 = alloc_ref $A
  %1 = alloc_ref $B   // B를 만든 직후 — A를 weak로 가짐
                       // B 입장에서 처음에는 weak 슬롯은 nil

  // a.b = b — A가 B를 strong으로 잡음 (B count: 1→2)
  strong_retain %1
  %2 = ref_element_addr %0, #A.b
  store %1 to %2

  // b.a = a — weak 대입
  %3 = ref_element_addr %1, #B.a
  store_weak %0 to %3                    // 카운트 안 올림, side table 등록
                                          // A에 side table lazy 할당, weakCount += 1

  // 함수 종료
  strong_release %1                       // 지역변수 b release (B count: 2→1)
  strong_release %0                       // 지역변수 a release (A count: 1→0)
                                          // → A deinit 시작
                                          //   → A.b release (B count: 1→0)
                                          //     → B deinit 시작
                                          //       → B.a (weak) destroy
                                          //         → A의 side table weakCount: 1→0
                                          //         → side table 해제 + A 메모리 dealloc
                                          //     → B 메모리 dealloc
  return
}
```

연쇄적 해제가 정상적으로 작동한다. weak이 카운트를 안 올렸으므로 A의 release가 1→0을 만들 수 있었다.

### 4. Instruments Leaks의 알고리즘

```
Instruments Leaks의 검출 흐름:

  1) 주기적으로 (또는 manual snapshot) heap의 모든 객체 enumeration
  2) 각 객체를 "도달 가능" 마크 — 스택, 전역, 등록된 root에서 출발
  3) 도달 불가능한 객체 중 *strong 참조 카운트가 0이 아닌* 객체 → 누수
  4) DFS로 그 객체의 strong 참조 그래프를 따라가며 cycle 식별
  5) cycle 내 객체들을 "Leak Cycle"로 그룹화하여 UI에 표시

이 알고리즘은 mark-sweep과 같은 그래프 탐색이지만
실시간 GC가 아니라 *진단 도구*이다 — 누수를 찾기만 하고 풀지는 않는다.
```

---

## 💻 실험으로 확인하기

### 실험 1: deinit 호출 여부로 누수 감지

```swift
class A {
    var b: B?
    deinit { print("A deinit") }
}
class B {
    var a: A?       // strong 사이클
    deinit { print("B deinit") }
}

func cycle() {
    let a = A()
    let b = B()
    a.b = b
    b.a = a
}

cycle()
print("after cycle()")

// 출력:
// after cycle()
// (deinit 출력 없음 — 둘 다 누수)
```

```swift
// B.a를 weak로 바꾸면:
class B {
    weak var a: A?
    deinit { print("B deinit") }
}

// 출력:
// A deinit
// B deinit
// after cycle()
```

### 실험 2: 3-사이클

```swift
class X { var y: Y? }
class Y { var z: Z? }
class Z { var x: X? }

func threeCycle() {
    let x = X(); let y = Y(); let z = Z()
    x.y = y; y.z = z; z.x = x
}
threeCycle()
// 셋 다 deinit 안 됨 (셋 다 누수)
// 한 곳만 weak으로 바꾸면 전체가 풀림:
//   z.x를 weak으로 → x release → x deinit → y release → y deinit → z release → z deinit
```

### 실험 3: Instruments Leaks로 검출

```
macOS + Xcode에서:

  1. iOS/macOS 앱 타겟 만들고 위 cycle() 코드 실행
  2. Product → Profile (Cmd+I) → Leaks 템플릿 선택
  3. Record 시작 → cycle() 호출
  4. 잠시 후 "Leaks" 막대가 빨갛게 표시됨
  5. Cycles & Roots 뷰에서 A ──▶ B ──▶ A 사이클이 그래프로 표시
  6. 클릭하면 어느 ivar가 strong인지, 어디서 할당됐는지 stack trace

Instruments는 자동으로 cycle 그래프를 그려서
어느 참조를 weak로 바꿔야 할지 시각적으로 알려준다.
```

### 실험 4: 클로저 사이클 (Ch2-05 예고)

```swift
class Vault {
    var key: String = "secret"
    var onAccess: (() -> Void)?
    
    func setup() {
        // self → onAccess → self (클로저가 self 캡처)
        onAccess = {
            print(self.key)
        }
    }
    deinit { print("Vault deinit") }
}

let v = Vault()
v.setup()
// v 풀려도 deinit 호출 안 됨 — self가 self를 가짐

// 해결:
//   onAccess = { [weak self] in print(self?.key ?? "") }
// 자세한 건 다음 문서.
```

---

## 📊 측정

```
누수가 메모리를 얼마나 잡는가:

  단순 2-객체 사이클 1개:
    Person(16헤더 + 8 멤버) + Pet(24바이트) ≈ 40바이트

  반복 누수 (예: 매 화면 전환마다 1개 발생):
    100번 누적 = 4 KB
    10,000번 누적 = 400 KB
    → 사용자가 체감하기 전에 한참 누적되어 결국 메모리 경고로 강제 종료

진단 비용:
  Instruments Leaks 활성 시: 일반 실행 대비 2~5x 느림
                              (모든 alloc/free에 훅 + 주기적 mark-sweep)
  Debug Memory Graph (Xcode): 일시 정지 + 그래프 dump → 거의 즉각

가장 흔한 누수의 원인 분포 (실무 경험적):
  1. 클로저에서 self 강캡처             ~60%
  2. delegate를 strong으로 잡음          ~20%
  3. NotificationCenter observer 미해제 ~10%
  4. 명시적 양방향 강참조                 ~10%

→ "[weak self]"와 "weak var delegate"만 잘 써도 80%는 막힘
```

---

## 🤔 트레이드오프

```
순환을 두는 트레이드오프:

  weak로 끊기:
    ✅ 자동 nil — 안전
    ❌ 옵셔널 처리 비용
    ❌ 읽기 비용 (side table)
    쓰는 곳: delegate, 양방향 관계, 부모↔자식의 자식이 부모 임의 시점 죽을 수 있을 때

  unowned로 끊기:
    ✅ 빠름
    ✅ 옵셔널 아님
    ❌ 약속 깨지면 크래시
    쓰는 곳: 부모 수명이 자식 수명을 항상 포함 (클로저 캡처에서 self가 즉시 호출되는 경우)

  애초에 사이클 안 만들기:
    ✅ 가장 안전
    ❌ 자료구조 제약 (양방향 그래프 못 만듦)
    예: child가 parent를 가리키지 않고, parent.findChild(...)로 매번 탐색

  의도된 사이클 + 명시적 break:
    ✅ 자료구조 그대로 유지
    ❌ 코드에서 명시적으로 cycle을 끊는 호출 필요 (cleanup() 같은)
    예: 부모.removeChild()가 child의 parent 참조를 nil로 만드는 패턴

순환 검출 도구의 트레이드오프:
  Instruments Leaks:
    ✅ 자동 cycle detection
    ❌ 실행 느림, 모든 누수가 cycle은 아님 (live root에서 도달 가능한 살아있는 누수도 있음)
  Debug Memory Graph:
    ✅ 즉시 시각화
    ❌ snapshot 기반 — 직전까지의 상태만 보임
```

---

## 📌 핵심 정리

```
ARC의 본질적 한계
  지역 정보(카운트)만으로 판단 → 전역 도달성 모름
  사이클은 양쪽 카운트가 서로를 1씩 살려 영원히 0 안 됨
  GC는 mark-sweep으로 처리, ARC는 못 함

사이클 끊기
  소유 관계의 *한쪽*을 weak 또는 unowned로 표시
  양쪽 weak는 둘 다 즉시 죽어 의미 없음
  3-사이클도 한 곳만 끊으면 전체가 풀림

선택 기준
  weak    : 옵셔널 처리 가능 + 수명 보장 없음 + 안전 우선
  unowned : 옵셔널 싫음 + 수명 보장 있음 + 성능 우선

검출 도구
  Instruments Leaks       → cycle detection 자동
  Debug Memory Graph     → snapshot 시각화
  deinit print 추가       → 호출 여부로 누수 직접 확인 (가장 빠른 방법)

흔한 패턴
  delegate: weak var delegate
  parent ←→ child: child 쪽이 weak (또는 unowned)
  closure capture: [weak self] in (Ch2-05)

다음 문서 예고
  05 → 클로저의 self 캡처가 만드는 사이클
       [weak self] / [unowned self] capture list
       @escaping vs non-escaping에 따른 캡처 차이
```

---

## 🤔 생각해볼 문제

**Q1.** Apple은 왜 ARC에 cycle collector를 추가하지 않았는가? CPython은 ARC + cycle collector를 둘 다 가지는데, Swift에서는 왜 그러지 않았을까? 트레이드오프를 분석해 보라.

**Q2.** 다음 코드는 누수인가 아닌가? 누수라면 어디를 weak/unowned로 바꿔야 하는가?

```swift
class Node {
    var children: [Node] = []
    var parent: Node?
}
let root = Node()
let child = Node()
root.children.append(child)
child.parent = root
```

**Q3.** 만약 컴파일러가 *정적으로* 사이클을 분석해서 자동으로 weak 표시를 추천해줄 수 있다면, 어떤 경우에 그 분석이 실패할까? 즉 weak를 자동 추론할 수 없는 본질적 어려움은 무엇인가?

> 💡 **해설**
>
> **Q1.** CPython의 cycle collector는 주기적으로 모든 객체를 순회하며 사이클을 찾고 끊는다 — 본질적으로 mini-GC다. 이걸 추가하면 (a) ARC의 결정성이 깨진다(언제 풀리는지 다시 불확실), (b) 백그라운드에서 도는 컬렉터가 추가 메모리와 CPU를 잡아먹는다, (c) cycle collector가 만질 객체를 "tracked" 카테고리로 별도 관리해야 해서 모든 객체에 추가 오버헤드. Swift는 모바일(iOS) 우선 언어로 시작했고, 모바일에서는 결정성과 풋프린트가 우선이다 — 60fps UI 루프에서 GC 스파이크는 치명적이다. CPython은 인터프리터 언어로 이미 오버헤드가 크고 사이클이 일상적이라(예: 함수 객체와 클로저의 상호참조) 트레이드오프가 다르다. Swift의 결정: "사이클은 흔치 않고, 프로그래머가 명시적으로 다룰 수 있다" — weak/unowned 키워드로 책임을 언어 사용자에게 넘긴다. 단점은 weak를 잊으면 누수, 장점은 ARC의 단순성과 결정성 유지.
>
> **Q2.** 누수다. `root` 강참조 → `child` (root.children 배열을 통해). `child` 강참조 → `root` (child.parent를 통해). 사이클 형성. `root`와 `child` 지역변수가 사라져도 둘은 서로를 1씩 잡고 누수. 끊는 방법: `var parent: Node?`를 `weak var parent: Node?`로 바꾼다. 이는 트리 구조의 표준 패턴이다 — parent는 child를 소유하고, child는 parent를 단지 참조만 한다. 트리 외부에서 root만 가지면 그 트리 전체 수명이 root에 묶이므로 child가 parent를 weak로 봐도 안전(parent는 child보다 먼저 죽지 않음). 더 적극적으로는 `unowned`도 가능하지만, 분리(child.removeFromParent)가 일어날 수 있으면 weak가 안전하다.
>
> **Q3.** 본질적 어려움은 "수명은 동적이고 참조 그래프는 자료구조와 사용 패턴에 따라 결정된다"는 점이다. 컴파일러가 정적으로 보려면 (a) 모든 가능한 객체 생성 경로, (b) 모든 가능한 참조 연결 패턴, (c) 외부 입력에 따라 달라지는 그래프 모양을 다 분석해야 한다. 예컨대 `func add(a: Node, b: Node) { a.children.append(b); b.parent = a }` 같은 함수는 호출자에 따라 사이클을 만들 수도 안 만들 수도 있다(`add(a, b)`만 호출하면 사이클 발생, 다른 호출에선 그렇지 않음). 또 자료구조의 의미는 라이브러리 작성자만 안다 — `var children: [Node]`가 소유 관계인지 단순 참조인지 컴파일러는 모른다. Rust의 borrow checker는 이를 우회하려 "참조의 lifetime을 사용자가 명시"하게 만들었지만 그 대가가 큰 학습 곡선이다. Swift는 명시적 weak/unowned를 통해 *어노테이션 부담은 최소*로 두는 절충안을 골랐다. 자동 추론은 보수적이거나(많은 false positive로 모든 곳에 weak 추천) 너무 공격적이거나(실제 사이클을 놓침) 둘 중 하나가 되기 쉽다.

---

<div align="center">

**[⬅️ 이전: strong / weak / unowned](./03-strong-weak-unowned.md)** | **[다음: 클로저 캡처 ➡️](./05-closure-capture.md)**

</div>
