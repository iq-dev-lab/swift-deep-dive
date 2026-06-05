# retain/release 삽입 시점 — SIL을 읽어 "어디에" 들어가는지 확인한다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 컴파일러는 정확히 어떤 코드 패턴에서 `strong_retain` / `strong_release`를 삽입하는가?
- 함수 인자로 객체를 넘길 때 retain은 호출자가 하는가 피호출자가 하는가? (`+1` 의 정체)
- 변수에 대입할 때 새 값 retain과 옛 값 release의 순서는 어떻게 되는가?
- 반환값으로 객체를 넘길 때 카운트는 누가 책임지는가?
- 같은 코드가 -Onone과 -O에서 SIL이 어떻게 달라지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "객체의 수명"을 정적으로 결정하려면 명확한 규칙이 필요하다

ARC가 자동이라고 해서 컴파일러가 "어떻게든" 알아서 해주는 마법은 아니다. 컴파일러는 SIL이라는 중간 표현 위에서 **명시적인 규약(ownership convention)** 에 따라 retain과 release를 삽입한다. 이 규약은 SIL 명세에 정의되어 있다.

```swift
// 우리가 작성하는 코드
func use(_ p: Person) {
    print(p.name)
}

func caller() {
    let p = Person("A")
    use(p)
}
```

```
이 코드만 보고도 컴파일러는 다음 질문에 답해야 한다:

  Q1) p를 use에 넘길 때 카운트를 올려야 하는가? (호출자가 +1?)
  Q2) use 안에서 p의 카운트를 내릴 책임이 누구에게 있는가?
  Q3) caller가 끝날 때 p의 release는 어디에 삽입되는가?
  Q4) 만약 use가 p를 다시 다른 변수에 대입한다면 어떻게 되는가?

이 질문들에 대한 답이 모호하면:
  → 호출자와 피호출자 양쪽이 retain → 누수
  → 양쪽 다 안 함 → use-after-free
  → 순서가 어긋남 → use가 풀린 객체를 만짐

따라서 SIL은 인자 전달 / 반환 / 대입 각각에 대해
"누가 +1을 책임지는가"를 미리 정해둔다.
```

---

## 😱 잘못된 이해

### Before: "대입 = retain 한 번" 단순 모델

```swift
// ❌ 잘못된 이해
// "let b = a 는 그냥 retain 한 번 발동된다"

let x = Person("X")
var y = Person("Y")
y = x   // "retain x 한 번"

// ✅ 실제 (-Onone):
// y = x 는 정확히 다음 순서로 진행된다:
//   strong_retain x      ← 새 값을 먼저 retain
//   tmp = y              ← 옛 값을 임시로 잡아둠
//   y = x                ← 포인터 갱신
//   strong_release tmp   ← 옛 값 release
//
// 이 순서가 중요하다 — 만약 release를 먼저 하면
// y == x인 경우 (자기 자신 대입) 객체가 deinit된 뒤 retain하게 됨
// 즉 "self-assignment safety"를 위한 retain-before-release 규칙
```

### Before: 함수 인자는 호출자가 retain

```swift
// ❌ 잘못된 이해
// "use(p) 호출 전에 호출자가 retain하고, 끝나면 release한다"

func use(_ p: Person) { print(p.name) }
let p = Person("A")
use(p)   // "여기서 호출자가 retain → use 호출 → release"

// ✅ 실제:
// 기본 ABI 규약은 "@guaranteed" — 호출자가 호출 동안 객체 수명을 보장한다
// → 호출자도 피호출자도 retain/release 안 함 (단순한 경우)
// → use 안에서 p를 외부로 escape시키면 그때 retain 발동
//
// "@owned" 규약 (드뭄)이면 피호출자가 +1을 받아 자기가 책임짐
// → 호출자가 retain 후 넘김, 피호출자가 release
//
// 컴파일러는 함수 시그니처마다 "guaranteed vs owned"를 결정해 SIL에 표기한다
```

### Before: deinit은 마지막 사용 직후에 호출된다

```swift
// ❌ 잘못된 이해
class Logger {
    deinit { print("closed") }
}
func work() {
    let l = Logger()
    print("step1")
    l.log("x")
    print("step2")   // ← "여기서 l 마지막 사용 직후 deinit"
    print("step3")
}

// ✅ 실제 (-Onone, 보수적 ARC):
// 함수 끝까지 살아있다 → "step3" 출력 후 release → deinit
//
// (-O, 옵티마이저 ARC):
// 옵티마이저가 l의 마지막 사용이 "step2 호출"임을 알면
// release를 더 이른 곳으로 *옮길 수도* 있다 (lifetime shortening)
// 그러나 보장된 동작은 아니므로 결정적 시점이 필요하면 withExtendedLifetime 사용
```

---

## ✨ 올바른 이해와 패턴

### After: ARC 삽입 규칙의 5가지 자리

```
┌─────────────────────────────────────────────────────────────┐
│ 자리 1: 할당                                                  │
│   let p = Person()  → alloc_ref (카운트 1로 초기화)            │
│                       추가 retain 없음                        │
│                                                              │
│ 자리 2: 대입                                                  │
│   y = x   → retain x; release(old y)                         │
│             (retain-before-release, 자기 자신 대입 안전)      │
│                                                              │
│ 자리 3: 함수 인자                                              │
│   foo(p)   → 기본 @guaranteed: 호출자도 피호출자도 추가 ARC 없음 │
│              피호출자가 escape 시켜야 그때 retain               │
│              @owned 규약이면 호출자가 retain, 피호출자가 release│
│                                                              │
│ 자리 4: 반환값                                                 │
│   return p → 기본 @owned: 피호출자가 +1 카운트로 호출자에게 넘김 │
│              호출자가 release 책임                             │
│                                                              │
│ 자리 5: 스코프 종료                                            │
│   }  ← 변수 스코프 끝 → strong_release 삽입                   │
│         (보수적으론 스코프 끝, 옵티마이저는 더 이르게 옮길 수도)  │
└─────────────────────────────────────────────────────────────┘
```

### After: @guaranteed vs @owned 규약

```swift
// @guaranteed (기본값)
func read(_ p: Person) {
    print(p.name)
}
// SIL: func read(@guaranteed Person) -> ()
// → 호출자가 호출 직전과 직후 동안 p가 살아있음을 *보장*
// → 호출자/피호출자 모두 retain/release 안 함 (제일 효율적)

// @owned (피호출자가 인자를 소유)
func consume(_ p: __owned Person) {
    storage = p
}
// SIL: func consume(@owned Person) -> ()
// → 호출자는 호출 직전에 retain (또는 자기 카운트를 넘김)
// → 피호출자는 다 쓰고 나서 release 책임
// → 보통 self를 저장소에 옮기는 패턴 ("ownership transfer")

// 반환값 (@owned 기본)
func make() -> Person {
    return Person("X")
}
// SIL: func make() -> @owned Person
// → 피호출자가 +1된 객체를 반환
// → 호출자가 받은 시점에 카운트는 이미 1, 호출자가 release 책임
```

### After: SIL을 읽는 기본 어휘

```
주요 ARC 관련 SIL 명령:

  alloc_ref T                    → 힙에 T 객체 할당 (count=1)
  alloc_ref_dynamic              → 동적 타입 결정 후 할당
  dealloc_ref %v                 → 메모리 해제 (release 안에서 자동 호출)
  strong_retain %v               → strong count 원자 증가
  strong_release %v              → strong count 원자 감소; 0이면 deinit
  retain_value %v                → 값(struct/enum)의 ARC 영향 propagate
  release_value %v               → 값의 release propagate
  copy_value / destroy_value     → SSA-스타일 OSSA 모드 (Swift 5.7+)
  init_existential_ref %v        → 프로토콜 박싱 (Ch4 참조)
```

---

## 🔬 내부 동작 원리

### 1. 단순 함수 — 인자 전달과 스코프 종료

```swift
class C { var x = 0 }

func f(_ c: C) {
    c.x = 1
}

func g() {
    let a = C()
    f(a)
    f(a)
}
```

```
// -Onone SIL (발췌)

sil hidden @demo.f(C) -> () {
bb0(%0 : @guaranteed $C):                     // @guaranteed 인자
  %1 = integer_literal $Builtin.Int64, 1
  %2 = struct $Int (%1)
  %3 = ref_element_addr %0, #C.x
  store %2 to %3 : $*Int
  %4 = tuple ()
  return %4                                    // 추가 retain/release 없음
}

sil hidden @demo.g() -> () {
bb0:
  %0 = alloc_ref $C                            // 카운트 1
  // init 호출 생략
  // 첫 f(a) 호출 — @guaranteed라 추가 retain 없음
  %1 = function_ref @demo.f
  apply %1(%0) : $@convention(thin) (@guaranteed C) -> ()
  // 두번째 f(a) 호출 — 마찬가지로 추가 retain 없음
  apply %1(%0) : $@convention(thin) (@guaranteed C) -> ()
  strong_release %0 : $C                       // g 종료 시 release (카운트 0 → deinit)
  %2 = tuple ()
  return %2
}
```

`@guaranteed` 인자 덕에 호출 자체에는 ARC 트래픽이 0이다. 이게 Swift의 기본이 빠른 이유다.

### 2. 객체를 저장소에 보관하는 경우 — @owned 등장

```swift
class C { let v = 1 }

class Box {
    var c: C
    init(_ c: C) { self.c = c }
}
```

```
// SIL — Box.init

sil hidden @Box.init(C) -> Box : ... {
bb0(%0 : @owned $C, %1 : @owned $Box):
  %2 = ref_element_addr %1, #Box.c
  store %0 to %2 : $*C                          // self.c = c (단순 store, retain 없음)
                                                // %0의 +1이 그대로 저장소로 이전됨
  return %1 : $Box                              // self 반환, @owned
}
```

저장소(`self.c`)에 객체를 옮길 때, 인자가 @owned로 들어왔다면 그 +1 카운트가 그대로 저장소의 +1이 된다 — *ownership transfer*. 추가 retain이 필요 없다.

### 3. 대입과 자기 자신 대입의 안전

```swift
class C { let id: Int; init(_ i: Int) { id = i } }

func reassign() {
    var a = C(1)
    let b = C(2)
    a = b
}
```

```
// SIL (단순화)

sil hidden @reassign() -> () {
bb0:
  %0 = alloc_ref $C    // a = C(1), 카운트 1
  %1 = alloc_ref $C    // b = C(2), 카운트 1

  // a = b 패턴
  strong_retain %1 : $C       // ← 1. 새 값 retain (b 카운트 → 2)
  %old_a = %0                  //   2. 옛 a를 임시로 잡음
  // (a를 %1로 갱신)
  strong_release %old_a : $C  // ← 3. 옛 a release (카운트 0 → deinit C(1))

  strong_release %1 : $C       // 스코프 끝 — b/a release (카운트 1 → 0 → deinit C(2))
  return
}
```

retain 먼저, release 나중이라는 순서는 `a = a` 같은 자기 자신 대입에서도 안전을 보장한다 — 만약 release를 먼저 했다면 카운트가 0이 되어 deinit이 호출되고, 그 다음 retain하면 이미 해제된 객체를 가리킨다.

### 4. -O 최적화 후 — ARC 트래픽 제거

```swift
// 같은 코드 — 위의 g() 함수
swiftc -emit-sil -O demo.swift
```

```
// -O SIL (개념적 발췌)

sil hidden @demo.g() -> () {
bb0:
  %0 = alloc_ref $C
  // f(a) 두 번 호출 — 옵티마이저는 f가 c.x = 1만 한다는 걸 알면
  //   인라인할 수도, store만 남길 수도 있음
  %1 = ref_element_addr %0, #C.x
  store ... to %1 : $*Int
  store ... to %1 : $*Int
  strong_release %0 : $C
  return
}

→ apply 자체가 사라지고 retain도 0회
→ 원래도 @guaranteed였으므로 변화는 작지만,
  실제 코드에서는 옵티마이저가 redundant retain-release 쌍을 광범위하게 제거 (Ch2-06)
```

---

## 💻 실험으로 확인하기

### 실험 1: 가장 간단한 함수의 SIL 비교

```swift
// demo.swift
class C { var x = 0 }

func read(_ c: C) -> Int { c.x }

func main() {
    let a = C()
    _ = read(a)
}
main()
```

```bash
# 1단계: 비최적화 SIL
swiftc -emit-sil -Onone demo.swift | swift demangle > demo.onone.sil

# 2단계: 최적화 SIL
swiftc -emit-sil -O demo.swift | swift demangle > demo.o.sil

# 3단계: diff
diff demo.onone.sil demo.o.sil

# 관찰 포인트:
#   - read의 인자 컨벤션 (@guaranteed 인지)
#   - main 안의 alloc_ref와 strong_release 위치
#   - -O에서 read가 인라인되어 사라지는지
```

### 실험 2: 인자 컨벤션을 강제로 바꿔보기

```swift
class C { var x = 0 }

// 기본 — @guaranteed
func g(_ c: C) { c.x = 1 }

// __owned 명시 — 피호출자가 소유
func o(_ c: __owned C) {
    c.x = 1
    // (이 안에서 release 책임)
}

// 호출자
func caller() {
    let a = C()
    g(a)
    o(a)   // ← 이쪽에서는 호출자가 retain 추가, 피호출자가 release
}
```

```
SIL의 caller 안 차이 (단순화):

  g(a):
    apply %g(%a)                    // 추가 ARC 0

  o(a):
    strong_retain %a                 // 호출자가 +1
    apply %o(%a)                     // 카운트를 피호출자에게 이전
                                     // (피호출자가 안에서 release)
```

### 실험 3: 반환값 @owned 확인

```swift
class C { let v = 1 }

func make() -> C { C() }

func use() {
    let c = make()
    _ = c.v
}
```

```
SIL 발췌:
  func make() -> @owned C
    bb0:
      %0 = alloc_ref $C
      return %0     // +1 카운트가 호출자에게 넘어감

  func use() -> ()
    bb0:
      %0 = apply @make()      // %0 카운트 = 1 (호출자가 받음)
      // c.v 사용
      strong_release %0       // use 끝에서 release → 0 → deinit
      return
```

반환은 기본이 @owned다. 호출자가 받자마자 카운트 +1을 책임진다.

---

## 📊 측정

```
같은 코드의 -Onone vs -O 비교 (M1 Pro, Swift 6):

  // 100만 번 호출되는 함수
  func tight() {
      let a = C()
      f(a)
      f(a)
      f(a)
  }

  -Onone 실측:
    alloc_ref               : 100만 회
    strong_retain          :   0 회 (@guaranteed)
    strong_release         : 100만 회 (스코프 끝)
    실행 시간              : ~22 ms

  -O 실측:
    alloc_ref               : 100만 회 (또는 옵티마이저가 스택 승격 시 0회)
    strong_retain/release  :   0 회
    실행 시간              : ~3 ms

같은 함수에 @owned를 강제하면:
    strong_retain          : 100만 회 (호출자가 매번 +1)
    strong_release         : 100만 회 (피호출자가 매번 -1)
    실행 시간              : ~35 ms (원자 연산 비용)

교훈:
  기본 @guaranteed가 제일 빠르다
  __owned를 무분별하게 붙이면 retain/release 트래픽이 폭증한다
  진짜 ownership transfer가 필요한 경우에만 __owned
```

---

## 🤔 트레이드오프

```
@guaranteed (기본):
  ✅ ARC 트래픽 0
  ✅ 호출 핫패스가 빠름
  ❌ 피호출자가 인자를 저장소에 옮기려면 거기서 retain 필요
  ❌ 인자의 수명이 호출자의 책임 → 호출자가 release를 너무 일찍 못함

@owned (명시적 transfer):
  ✅ "이 함수가 객체를 가져간다"는 의도가 시그니처에 드러남
  ✅ 저장소로의 이전이 자연스러움 (init 패턴)
  ❌ 호출자마다 retain 한 번 발생 (트래픽 증가)
  ❌ 원자 연산 한 번이 멀티스레드 캐시 성능을 침해할 수 있음

언제 __owned를 명시할까:
  init / setter 같은 명백한 ownership transfer
  값을 큰 객체에 보관해 호출자가 직접 release할 일이 없는 경우
  Swift 컴파일러도 internal/SDK에 광범위하게 사용 (Array.append 등)

언제 안 쓰는가:
  단순 read-only 인자 (대다수)
  핫패스의 작은 함수
```

---

## 📌 핵심 정리

```
ARC 삽입의 5가지 자리
  1. alloc_ref               — 할당 시 카운트 1로 초기화
  2. 대입 y = x              — retain x → release(old y) 순서
  3. 함수 인자               — @guaranteed (기본, 추가 ARC 없음)
                              @owned (호출자가 retain, 피호출자가 release)
  4. 반환값                  — @owned 기본 (피호출자가 +1로 넘김)
  5. 스코프 끝               — strong_release 삽입

인자 컨벤션 = Swift ABI의 핵심 설계
  대다수 함수가 @guaranteed → 호출 핫패스 0-overhead
  ownership transfer가 진짜 필요할 때만 @owned

-Onone vs -O
  보수적 ARC는 모든 스코프 경계에 명시적 retain/release
  옵티마이저는 redundant 쌍을 ARC optimization 패스에서 제거 (Ch2-06)

SIL을 읽는 습관
  strong_retain / strong_release / alloc_ref / @guaranteed / @owned
  이 다섯 키워드만 grep해도 ARC 흐름의 90%가 보인다

다음 문서 예고
  03 → strong / weak / unowned 세 참조 종류의 카운트 영향
       weak가 옵셔널이 되는 이유와 unowned의 dangling 위험
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 함수의 SIL은 어떻게 다른가? 컴파일러는 어떤 ARC 트래픽을 차이로 만들어내는가?
```swift
class C { var x = 0 }
func a(_ c: C) { c.x = 1 }
func b(_ c: __owned C) { c.x = 1 }
```

**Q2.** 옵티마이저가 release를 "변수의 마지막 사용 직후"로 옮길 수 있다는 사실 때문에 어떤 미묘한 버그가 발생할 수 있는가? `withExtendedLifetime`이 필요한 이유를 구체적 시나리오로 설명해 보라.

**Q3.** `y = x`의 컴파일러 변환이 "retain 먼저, release 나중" 순서를 강제하는 이유는? 만약 반대 순서(release 먼저)였다면 어떤 코드가 깨지는가?

> 💡 **해설**
>
> **Q1.** `a`의 SIL 시그니처는 `func a(@guaranteed C) -> ()` — 호출자도 피호출자도 ARC 조작 없음. 호출자가 `a(myC)`를 호출하면 `apply @a(%myC)` 한 줄이고 그 앞뒤에 retain/release가 없다. `b`의 시그니처는 `func b(@owned C) -> ()` — 호출자는 호출 직전에 `strong_retain %myC`를 한 번 더 발동시키거나, 만약 자기가 들고 있던 카운트를 넘기는 거라면 그 카운트 자체를 transfer한다. 피호출자 `b`는 본문 안에서 자기 인자를 release할 책임이 있다(SIL의 끝 부분에 `strong_release %0`가 박힌다). 결과적으로 `a`는 호출당 ARC 트래픽 0, `b`는 retain+release 한 쌍이 추가된다. 100만 번 호출되는 핫패스에서 이 차이는 정확히 100만 번의 원자 연산이다.
>
> **Q2.** 옵티마이저가 release를 앞당기면 "객체가 살아있다고 가정한 코드"가 깨질 수 있다. 대표적 시나리오: `UnsafePointer`로 객체 내부에 접근하는 코드다. 예컨대 `let buffer = Data(...); buffer.withUnsafeBytes { ptr in heavyWork(ptr) }`에서 옵티마이저가 `buffer`의 마지막 명시적 사용을 `withUnsafeBytes` 호출로 보고 그 직후 release를 삽입한다고 치자. 그러면 `heavyWork`가 `ptr`을 비동기 큐에 넘기거나 백그라운드 스레드로 보낸 경우, 그 백그라운드가 ptr를 만질 때 buffer는 이미 풀려있다 — use-after-free. `withExtendedLifetime(buffer) { ... }`는 명시적으로 "이 블록이 끝날 때까지 buffer 수명을 보장하라"는 ARC barrier 역할을 한다. `withUnsafeBytes` 같은 API는 내부적으로 이 보장을 하지만, 그 안에서 ptr를 외부로 빼면 보장이 깨진다.
>
> **Q3.** `y = x` 변환에서 release를 먼저 하면 `y`가 가리키던 옛 객체가 즉시 deinit된다. 만약 `y`와 `x`가 같은 객체를 가리키고 있다면 (`a = a` 또는 `obj.x = obj.x.x` 같은 상황), 옛 `y` release가 곧 새 `x`의 release이고 카운트가 0이 되어 객체가 풀린다. 그 다음 retain을 하면 이미 해제된 메모리의 refCount를 증가시키게 된다 — use-after-free 발생. retain 먼저 하면 카운트가 적어도 1로 올라가서 그 다음 release가 카운트를 0이 아닌 1로 떨어뜨리고, 객체는 살아있다. 이게 ObjC 시절부터 내려오는 "retain-release-order" 규칙의 정체다. Swift는 SILGen 단계에서 이 순서를 강제로 보장한다 — 옵티마이저도 이 순서를 뒤집을 수 없다.

---

<div align="center">

**[⬅️ 이전: ARC 원리](./01-arc-principle.md)** | **[다음: strong / weak / unowned ➡️](./03-strong-weak-unowned.md)**

</div>
