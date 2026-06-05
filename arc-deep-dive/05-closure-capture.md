# 클로저 캡처 — self를 강하게 잡는 함정과 capture list

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 클로저는 캡처된 변수를 어디에 어떻게 저장하는가? 컨텍스트 객체의 실체는?
- 왜 클로저가 self를 자동으로 strong으로 캡처하는가? 컴파일러는 다른 선택지가 없는가?
- `[weak self]`와 `[unowned self]`는 SIL에서 정확히 무엇이 다른가?
- `@escaping`과 non-escaping 클로저는 캡처 비용이 어떻게 다른가?
- 캡처 리스트가 *언제* 평가되는가? 클로저 생성 시점인가, 호출 시점인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 클로저는 함수 + 자기를 둘러싼 상태의 합이다

클로저(closure)는 함수와 그 함수가 참조하는 외부 변수의 묶음이다. "둘러싸는(close over)" 변수가 있다는 뜻에서 이름이 붙었다. 그런데 함수가 끝난 뒤에도 클로저가 살아남으려면, 그 외부 변수도 함께 살아남아야 한다. 어떻게?

```swift
class Counter {
    var count = 0
    
    func makeIncrementer() -> () -> Int {
        return {
            self.count += 1   // 외부의 self를 캡처
            return self.count
        }
    }
}

let c = Counter()
let inc = c.makeIncrementer()
// 여기서 c가 사라진다면 inc는 어떻게 동작해야 하는가?
//   case 1: inc는 c를 잡고 있어 c가 안 사라진다 (strong capture)
//   case 2: inc는 c가 없으니 동작 안 함 (weak capture)
//   case 3: inc는 c를 가리키지만 c는 죽음 (unowned, dangling)
```

```
클로저 캡처의 기본 규칙:
  변수가 클로저 본문에서 참조되면 자동으로 캡처
  객체 타입(class)은 기본 strong 캡처 → 객체의 retain count +1
  값 타입(struct)은 값을 클로저 컨텍스트에 *복사*
  inout 캡처는 (특별한 처리, 다음 챕터)

클로저는 그 자체가 객체:
  함수 포인터 + 캡처된 변수들의 컨텍스트 객체 (힙 할당)
  컨텍스트 객체도 ARC 관리됨 (refCount 가짐)

→ "self → 클로저 → self" 사이클이 매우 흔하게 만들어진다
   특히 self.something = { self.foo() } 패턴은 즉시 사이클
```

---

## 😱 잘못된 이해

### Before: 캡처 리스트는 클로저를 빠르게 만든다

```swift
// ❌ 잘못된 이해
class VM {
    var data: Data?
    func fetch() {
        api.call { [weak self] in
            self?.data = $0
        }
    }
}
// "[weak self]는 성능 최적화다"

// ✅ 실제:
// [weak self]는 *사이클 방지* 도구다. 성능 도구가 아니다.
// 오히려 매번 weak read(side table 인디렉션 + 원자 retain)가 일어나 살짝 느리다.
// 사이클의 위험이 없다면 안 쓰는 게 더 빠르다.
```

### Before: non-escaping 클로저도 캡처를 걱정해야 한다

```swift
// ❌ 잘못된 이해
class C {
    var items: [Int] = []
    func sum() -> Int {
        return items.reduce(0) { acc, x in
            acc + x   // self.items 캡처?
        }
    }
}
// "reduce 클로저가 self를 잡으니 [weak self]?"

// ✅ 실제:
// reduce의 클로저는 @rethrows의 non-escaping이다.
// reduce가 끝나면 클로저도 같이 죽는다 → 사이클 불가능
// non-escaping은 [weak self] 불필요 (실제로 self가 묵시적으로 허용됨, self. 생략 가능)
// 캡처 리스트는 @escaping 일 때만 진지하게 고민
```

### Before: 캡처 리스트의 값은 클로저 호출 시 결정된다

```swift
// ❌ 잘못된 이해
var x = 1
let f = { [x] in print(x) }   // "x를 캡처"
x = 99
f()   // "99 출력?"

// ✅ 실제:
// [x]는 클로저 *생성 시점*에 x의 값을 복사해 컨텍스트에 박는다.
// 출력: 1
// 캡처 리스트 안에서는 캡처 시점의 스냅샷이 확정됨
//
// 반면 캡처 리스트 없이 그냥 x를 본문에서 쓰면:
let g = { print(x) }
x = 99
g()   // 99 출력 — 참조로 캡처(또는 inout 식 박스로 캡처)
```

---

## ✨ 올바른 이해와 패턴

### After: 클로저의 메모리 구조

```
클로저 값은 (function_ptr, context_ptr) 쌍이다:

  ┌──────────────┐
  │ function_ptr │ ─────▶ 컴파일된 함수 본문 코드 주소
  ├──────────────┤
  │ context_ptr  │ ─────▶ 힙에 할당된 캡처 컨텍스트 객체
  └──────────────┘

캡처 컨텍스트 객체 (힙):

  ┌───────────────────────┐
  │ isa + refCounts (16B) │
  ├───────────────────────┤
  │ captured_var_1        │ ← strong 캡처면 그 객체의 retain된 참조
  │ captured_var_2        │
  │ ...                    │
  └───────────────────────┘

클로저 자체에도 카운트가 있고, 클로저가 죽으면 컨텍스트도 release.
컨텍스트가 release되면 그 안의 captured 객체들도 release.
```

### After: capture list의 정확한 의미

```swift
// 패턴 1: 기본 캡처 (참조)
let f = { self.foo() }
// 컨텍스트에 self의 strong 참조 보관 (retain +1)

// 패턴 2: 캡처 리스트 strong
let g = { [self] in self.foo() }
// 동일하게 strong, 단 명시적

// 패턴 3: 캡처 리스트 weak
let h = { [weak self] in self?.foo() }
// 컨텍스트에 self의 weak 참조 보관 (count 안 올림)
// self가 옵셔널이 됨 (self?로 접근)

// 패턴 4: 캡처 리스트 unowned
let i = { [unowned self] in self.foo() }
// 컨텍스트에 self의 unowned 참조 (count 안 올림)
// self는 옵셔널 아님, dangling 접근 시 트랩

// 패턴 5: 값 캡처 (복사)
let x = 42
let j = { [x] in print(x) }
// 컨텍스트에 x의 값을 복사해 박음 (값 타입이면 진짜 복사, class면 retain된 참조 복사)
```

### After: escaping vs non-escaping의 차이

```
non-escaping 클로저:
  호출 함수의 수명 안에서만 살아남음 (인자 받은 함수가 반환되기 전 호출됨)
  컨텍스트를 스택에 둘 수 있음 (힙 할당 회피)
  사이클 위험 없음 — 호출 함수가 끝나면 클로저도 끝남
  Swift 기본값

escaping 클로저 (@escaping):
  호출 함수가 반환된 후에도 살아남음 (저장됨, 비동기 콜백 등)
  컨텍스트가 반드시 힙
  사이클 위험 — self가 클로저를 보관하고 클로저가 self를 캡처하면 사이클

판단 기준:
  - 받은 클로저를 ivar에 저장? → @escaping
  - 비동기 큐/스레드에 넘김? → @escaping
  - 그냥 호출만 하고 끝? → 기본 non-escaping
```

---

## 🔬 내부 동작 원리

### 1. 캡처 컨텍스트 객체의 SIL 표현

```swift
class Service {
    var data: [Int] = []
    func register(callback: @escaping () -> Void) {
        // 어딘가 저장
    }
    func setup() {
        register { 
            self.data.append(1)
        }
    }
}
```

```
// SIL (단순화)

sil hidden @Service.setup() -> () : ... {
bb0(%0 : @guaranteed $Service):
  // 캡처 컨텍스트 할당
  %1 = alloc_box $<τ_0_0> { var Service }, "$context"
                            // 힙에 박스 객체 할당
  %2 = project_box %1
  strong_retain %0 : $Service          // self를 retain (strong 캡처)
  store %0 to %2 : $*Service

  // 클로저 값 생성: (function_ptr, context_ptr)
  %3 = function_ref @closure#1 : $@convention(thin) (@guaranteed Service) -> ()
  %4 = partial_apply [callee_guaranteed] %3(%1) 
       : $@convention(thin) (@guaranteed Service) -> ()
       // partial_apply가 (fn, ctx) 클로저를 만듦

  // register 호출
  %5 = function_ref @Service.register
  apply %5(%4, %0) : ...
  
  // self는 register 안에서 살아있어야 함 — 추가 보호 없음 (@guaranteed)
  return
}

// 클로저 본문
sil private @closure#1 : $@convention(thin) (@guaranteed Service) -> () {
bb0(%0 : @guaranteed $Service):
  // self.data.append(1)
  // ...
  return
}
```

핵심 명령어:
- `alloc_box` — 캡처 컨텍스트(박스) 힙 할당
- `project_box` — 박스 안의 페이로드 주소
- `partial_apply` — 함수 포인터 + 컨텍스트를 묶어 클로저 값 생성
- 클로저 자체도 release 시 박스의 strong_release → 박스 안 self도 release

### 2. [weak self] 캡처의 SIL

```swift
class Service {
    func setup() {
        register { [weak self] in
            self?.work()
        }
    }
}
```

```
// SIL (단순화)

sil hidden @Service.setup() -> () : ... {
bb0(%0 : @guaranteed $Service):
  %1 = alloc_box $<τ_0_0> { var Weak<Service> }, "$weakSelf"
  %2 = project_box %1
  store_weak %0 to [initialization] %2 : $*Weak<Service>
                  // weak 저장: side table 통한 등록, strong count 안 올림

  %3 = function_ref @closure#weakSelf : ...
  %4 = partial_apply [callee_guaranteed] %3(%1) : ...
  
  apply @register(%4, %0)
  return
}

// 클로저 본문
sil private @closure#weakSelf : ... {
bb0(%0 : @guaranteed $Box<Weak<Service>>):
  %1 = project_box %0
  %2 = load_weak %1 : $*Weak<Service>      // strong 변환 시도
                                            // 좀비면 nil
  switch_enum %2 : $Optional<Service>, case #some: bb1, case #none: bb2
bb1(%3 : @owned $Service):
  // self?.work()
  strong_release %3
  br bb_exit
bb2:
  br bb_exit
bb_exit:
  return
}
```

`load_weak`는 매 호출마다 발생한다 — 클로저 호출이 빈번하면 weak 비용이 누적.

### 3. [unowned self] 캡처의 SIL

```swift
register { [unowned self] in
    self.work()
}
```

```
// SIL (단순화)
%1 = alloc_box $<τ_0_0> { var @sil_unowned Service }
%2 = project_box %1
%3 = ref_to_unowned %0 : $Service to $@sil_unowned Service
unowned_retain %0                            // unownedCount += 1
store %3 to %2

// 클로저 본문
bb0(%0 : @guaranteed $Box<@sil_unowned Service>):
  %1 = project_box %0
  %2 = load %1                                // unowned 로드
  %3 = unowned_to_ref %2                       // 좀비 체크 → 트랩 가능
  strong_retain %3                             // 호출 동안 strong 보장
  // self.work()
  strong_release %3
```

`unowned_to_ref`가 좀비 체크를 수행한다. dangling이면 즉시 트랩.

### 4. non-escaping 최적화 — 스택 컨텍스트

```swift
func doWork(_ block: () -> Void) {
    block()
}

class C {
    var x = 0
    func use() {
        doWork {
            self.x += 1
        }
    }
}
```

```
// -O SIL (개념적)

sil hidden @C.use() -> () : ... {
bb0(%0 : @guaranteed $C):
  // non-escaping이므로 컨텍스트를 스택에 할당 (또는 인라인)
  %1 = alloc_stack $C                          // 힙 아닌 스택!
  store %0 to %1
  
  %2 = function_ref @closure#stack : ...
  %3 = partial_apply [callee_guaranteed] [on_stack] %2(%1) : ...
                                                // [on_stack] — 힙 X
  apply @doWork(%3)
  
  dealloc_stack %3
  dealloc_stack %1
  return
}
```

`[on_stack]` partial_apply는 alloc_box 대신 스택 슬롯을 쓴다. 힙 할당과 ARC 트래픽이 모두 사라진다. 이게 non-escaping의 진짜 이점.

---

## 💻 실험으로 확인하기

### 실험 1: 클래스 안의 클로저 사이클

```swift
class Vault {
    let key: String
    var onAccess: (() -> Void)?
    init(_ k: String) { key = k }
    deinit { print("Vault \(key) deinit") }
}

func cycle() {
    let v = Vault("master")
    v.onAccess = {
        print(v.key)        // 클로저가 v를 strong 캡처
    }
}
cycle()
// 출력: (deinit 출력 없음 — 누수)
//   v → onAccess → 클로저 컨텍스트 → v (사이클)

// 고침:
func noCycle() {
    let v = Vault("master")
    v.onAccess = { [weak v] in
        print(v?.key ?? "")
    }
}
noCycle()
// 출력: Vault master deinit
```

### 실험 2: capture list 평가 시점

```swift
class Box { var x: Int }
extension Box { init(_ v: Int) { x = v } }

var b = Box(1)
let f = { [b] in print(b.x) }   // 캡처 시점: b의 *참조*를 복사 (Box가 class)
b = Box(99)                       // b 변수는 새 객체를 가리키지만
f()                                // 클로저는 옛 객체를 잡고 있음 → 1 출력

// 값 타입이면 진짜 복사:
struct Pair { var a: Int }
var p = Pair(a: 1)
let g = { [p] in print(p.a) }
p.a = 99
g()   // 1 출력 — Pair의 스냅샷이 컨텍스트에 박힘
```

### 실험 3: escaping vs non-escaping SIL 비교

```swift
// demo.swift
class C { var x = 0 }

func nonEsc(_ block: () -> Void) { block() }
func esc(_ block: @escaping () -> Void) { /* 저장 */ }

extension C {
    func useNon() { nonEsc { self.x += 1 } }
    func useEsc() { esc { self.x += 1 } }
}
```

```bash
swiftc -emit-sil -O demo.swift | swift demangle | grep -E "alloc_box|partial_apply|on_stack"

# 관찰:
#   useNon → alloc_stack + partial_apply [on_stack] (힙 X)
#   useEsc → alloc_box + partial_apply (힙 컨텍스트)
```

### 실험 4: [weak self] 호출 비용 측정

```swift
class C {
    var count = 0
    var handler: (() -> Void)?
}

let c = C()

// strong 캡처
c.handler = { c.count += 1 }
let t1 = measure {
    for _ in 0..<1_000_000 { c.handler!() }
}

// weak 캡처
c.handler = { [weak c] in c?.count += 1 }
let t2 = measure {
    for _ in 0..<1_000_000 { c.handler!() }
}

// 결과 (M1 Pro, -O):
//   strong: ~3 ms
//   weak  : ~15 ms (5x — side table 인디렉션 + 원자 retain/release 매번)
```

### 실험 5: 디스패치큐 비동기 콜백의 [weak self] 패턴

```swift
class Loader {
    var data: Data?
    func load() {
        DispatchQueue.global().async { [weak self] in
            // 네트워크 / 무거운 작업
            let result = Data()
            DispatchQueue.main.async { [weak self] in
                self?.data = result
                self?.didLoad()
            }
        }
    }
    func didLoad() {}
    deinit { print("Loader deinit") }
}

// 이 패턴이 표준인 이유:
// 1. .async 클로저는 @escaping (큐에 보관됨)
// 2. self가 self를 잡으면 사이클은 아니지만,
//    Loader가 다른 곳에서 release되어도 큐가 들고 있어 살아남음 (메모리 길어짐)
// 3. [weak self]로 큐가 self의 카운트를 안 올리게 함
// 4. self가 정상적으로 풀리면 클로저 안에서 self는 nil → 추가 작업 안 함
```

---

## 📊 측정

```
캡처 방식별 클로저 호출 비용 (1억 회, M1 Pro, -O):

  non-escaping, self 캡처:
    스택 컨텍스트, ARC 트래픽 0
    ~50 ms (거의 일반 함수 호출)

  @escaping, [strong self]:
    힙 컨텍스트, 생성 시 retain 1번
    호출당 ARC 0 (이미 컨텍스트가 self를 잡고 있음)
    ~80 ms

  @escaping, [unowned self]:
    힙 컨텍스트, unowned_retain 1번
    호출당 좀비 체크 (cheap)
    ~85 ms

  @escaping, [weak self]:
    힙 컨텍스트, side table 등록
    호출당 swift_weakLoadStrong → 원자 retain + release
    ~250 ms (3~5x 느림)

메모리 비용:
  non-escaping: 스택 X바이트
  @escaping strong: 힙 박스 (헤더 16 + 캡처 변수)
  @escaping weak  : 힙 박스 + 캡처 대상에 side table 강제 (~40B 추가)

→ 캡처를 줄이는 게 메모리/성능에 항상 유리
→ self 외의 변수를 캡처하면 컨텍스트가 커짐
→ 캡처는 의도적으로 최소화
```

---

## 🤔 트레이드오프

```
[strong self] (기본):
  ✅ 빠름, 코드 간결
  ❌ 사이클 위험 (self가 클로저 보관 + 클로저가 self 캡처)
  쓰는 곳: non-escaping, 또는 self가 클로저를 들고 있지 않은 경우

[weak self]:
  ✅ 사이클 없음, 자동 nil
  ❌ side table 비용, 옵셔널 처리
  ❌ 호출 시 self가 nil일 수 있어 분기 코드
  쓰는 곳: 비동기 콜백, 큐/타이머/노티 옵저버

[unowned self]:
  ✅ 빠름, 옵셔널 아님
  ❌ self가 클로저 호출 전 풀리면 트랩
  쓰는 곳: self가 항상 클로저 수명을 포함하는 경우
           (예: SwiftUI의 일부 lazy var 초기화 클로저)

캡처 줄이는 패턴:
  ✅ 클로저 안에서 self 대신 자기가 필요한 값만 캡처
     [oldValue, newID] in ... (self 대신 필요한 변수만)
  ✅ guard let self = self else { return } (weak를 한 번만 변환)
  ✅ 작은 함수로 추출해 캡처 명시화

흔한 안티패턴:
  ❌ 모든 클로저에 무지성 [weak self] — non-escaping에 불필요
  ❌ [unowned self] 남용 — 자기 코드 흐름 확신 없으면 weak 우선
  ❌ self.method 캡처 — self 전체 캡처를 부르는 함정
     (해결: { [weak self] in self?.method() })
```

---

## 📌 핵심 정리

```
클로저 = 함수 포인터 + 캡처 컨텍스트
  컨텍스트는 힙 박스 (@escaping) 또는 스택 슬롯 (non-escaping)
  컨텍스트 자체가 refcounted 객체

캡처 기본
  class 변수: strong 캡처 (retain +1)
  값 타입: 캡처 시점 스냅샷 복사
  inout: 박스 공유 캡처 (다음 챕터)

capture list 의미
  [self]         — 명시적 strong (가독성용)
  [weak self]    — side table 통한 weak, self는 Optional
  [unowned self] — strong 카운트 안 올림, 옵셔널 아님, dangling이면 트랩
  [x]            — x 캡처 시점 스냅샷

@escaping vs non-escaping
  non-escaping: 스택 컨텍스트 가능, ARC 트래픽 거의 0
  @escaping: 힙 컨텍스트 강제, 사이클 위험 시작
  [weak self]는 @escaping에서만 진지하게 고려

흔한 사이클
  self → onCallback → 클로저 → self
  → 해결: [weak self] + guard let self = self else { return }

성능 (빠름→느림)
  non-escaping ≈ @escaping strong < unowned < weak

다음 문서 예고
  06 → ARC의 원자 연산 비용
       컴파일러의 redundant ARC 제거 최적화 (-O)
       핫패스에서 retain/release 트래픽 줄이는 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 사이클을 만드는가? 만든다면 어떻게 고치는가?

```swift
class TimerVC {
    var timer: Timer?
    func start() {
        timer = Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { _ in
            self.update()
        }
    }
    func update() { /* ... */ }
    deinit { timer?.invalidate() }
}
```

**Q2.** `guard let self = self else { return }` 패턴이 단순히 `self?.method()`보다 우월한 경우는 언제이며 그 이유는?

**Q3.** non-escaping 클로저 안에서 self를 캡처해도 `self.` 접두사 없이 멤버에 접근할 수 있는 이유는 Swift의 어떤 안전 보장과 연결되는가? @escaping은 왜 다른가?

> 💡 **해설**
>
> **Q1.** 사이클이다. `self(TimerVC)` → `self.timer(Timer)` → `Timer 내부의 클로저` → `self`. Timer가 클로저를 strong으로 잡고, 클로저가 self를 strong으로 캡처하고, self가 timer를 ivar로 잡는다. deinit이 호출되지 않아 timer.invalidate()도 안 불리고, 타이머가 영원히 돌면서 self를 살린다. 고치는 법은 두 가지: (1) 클로저에 `[weak self]`를 박아 self?.update() 호출 — 가장 흔한 방법. (2) Timer 사용을 init/deinit 라이프사이클 메서드에서 명시적으로 invalidate하는 패턴(viewDidDisappear 등에서). 사실상 모든 Timer 사용 패턴은 `[weak self]`가 표준이다. self가 살아있는 동안만 업데이트가 발생하고, self가 풀리면 클로저는 nil-coalesce되어 무동작이 된다.
>
> **Q2.** `guard let self = self else { return }` 패턴은 (a) self를 한 번만 strong으로 변환해 나머지 본문에서 옵셔널 처리를 안 해도 되게 한다 — 가독성이 좋아진다, (b) 클로저 한 번 실행 동안 self의 strong 참조를 유지하므로 본문 중간에 self가 풀려 부분적으로만 실행되는 race condition을 피한다. `self?.method1(); self?.method2()`는 두 호출 사이에 self가 풀릴 수 있어 method1만 실행되고 method2는 안 될 수 있다(특히 멀티스레드/비동기 환경). guard let 패턴은 method1과 method2가 둘 다 실행되거나 둘 다 안 되거나의 원자성을 보장한다. 단점은 strong 참조를 잠시 유지하므로 클로저가 실행되는 짧은 동안 self가 추가로 살아있게 된다 — 보통 무시할 만한 비용. Swift 5.7부터는 `guard let self else { return }`로 더 간결하게 쓸 수 있다.
>
> **Q3.** non-escaping 클로저는 함수가 끝나기 전에 호출이 완료된다 — 즉 self의 수명이 호출 함수의 수명에 포함된다. 컴파일러는 이 사실로부터 (a) self가 클로저 호출 동안 절대 풀릴 수 없음을 알고, (b) 그러므로 self를 strong 캡처해도 사이클이 만들어질 수 없으며, (c) self 캡처가 묵시적이고 안전하므로 `self.` 접두사를 생략해도 무방하다고 판단한다. 이는 Swift의 "명시적 self 요구"가 단순한 스타일 규칙이 아니라 *escaping 캡처에서 발생할 수 있는 강한 참조의 위험을 알리는 안전 표시*임을 보여준다. @escaping에서는 self가 클로저보다 먼저 죽을 가능성이 있고, 클로저가 self를 잡으면 사이클 위험이 있다 — 그래서 컴파일러가 self를 명시하라고 강제해 "여기서 강한 self 캡처가 일어난다"는 사실을 코드 작성자가 의식하게 한다. SwiftUI의 View body 클로저나 escape하지 않는 high-order function이 self 생략을 허용하는 것도 같은 안전 보장 때문이다.

---

<div align="center">

**[⬅️ 이전: 순환 참조](./04-retain-cycles.md)** | **[다음: ARC 성능 ➡️](./06-arc-performance.md)**

</div>
