# Witness Table — (타입, 프로토콜) 쌍마다 만들어지는 함수 포인터 배열

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- witness table은 정확히 무엇이고, *어디에* 살고, *몇 개* 만들어지는가?
- vtable과 witness table은 왜 같지 않은가? 둘을 분리한 설계의 이유는?
- 같은 타입이 여러 프로토콜을 채택하면 witness table은 어떻게 변하는가?
- 프로토콜 메서드 호출이 *어떻게 witness_method 인스트럭션이 되어 간접 분기*되는가?
- *value witness table*과 *protocol witness table*은 어떻게 다른가? 왜 둘이 따로 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "프로토콜 메서드를 부른다"는 사실을 컴파일러는 어떻게 코드로 옮기는가

```swift
protocol Drawable { func draw() }

struct Circle: Drawable { func draw() { print("○") } }
struct Square: Drawable { func draw() { print("□") } }

func render(_ d: any Drawable) {
    d.draw()   // 어떤 draw()의 코드가 실행될지 컴파일 시 모름
}
```

호출 지점에서 컴파일러가 가진 정보는 "값이 `Drawable`을 채택한다"는 사실뿐이다. 실제 인스턴스가 `Circle`인지 `Square`인지는 런타임에야 정해진다. 따라서 *동적으로* `draw`의 주소를 찾아야 한다.

vtable로는 해결되지 않는다. `Circle`은 `struct`이므로 isa 포인터를 가지지 않는다. `Circle`의 *클래스 메타데이터*라는 개념 자체가 없다. 그렇다면 `draw`의 주소는 어디서 찾아야 하나?

```
요구사항:
  [1] 채택 타입에 isa 같은 부담을 추가하지 않아야 한다
       → 값 타입의 메모리 레이아웃을 깨끗하게 유지
  [2] 같은 타입이 여러 프로토콜을 채택할 수 있어야 한다
       → 프로토콜마다 따로 룩업 가능
  [3] 컴파일 시 (타입, 프로토콜) 쌍이 정해지면 그 시점에 테이블 생성 가능
       → 런타임 비용 최소화
  [4] retroactive conformance (외부 모듈에서 채택)도 지원
       → 채택 자체가 별도 산출물이어야 함

해결: 컴파일러가 (T, P) 쌍마다 별도의 함수 포인터 배열을 정적 데이터로 생성
      이것이 witness table이다.
      호출 시 "어느 witness table을 쓸지"를 알면 그 안에서 슬롯을 인덱싱해 호출
```

vtable은 *클래스마다 하나*이지만 witness table은 *(타입, 프로토콜) 쌍마다 하나*다. 같은 타입 `User`가 `Identifiable`과 `Named`를 채택했다면 *두 개의 witness table*이 생성된다.

---

## 😱 잘못된 이해

### Before 1: "witness table은 클래스 vtable과 같은 것"

```swift
class A { func f() {} }
struct S: P { func g() {} }
```

`A`의 vtable은 `A`의 메타데이터 안에 들어 있고, 인스턴스의 isa 포인터로부터 접근된다. `S`의 witness table은 `S` 메타데이터의 일부가 아니다. *별도의 정적 데이터*로 존재하며, 호출 지점에서 컴파일러가 적절한 witness table 주소를 *컨텍스트에 따라 함께 전달*해야 한다. 그래서 제네릭 함수는 보이지 않는 인자로 *각 타입 파라미터의 witness table*들을 받는다.

### Before 2: "witness table은 런타임에 만들어진다"

witness table은 *컴파일 시 정적 데이터*로 생성되어 바이너리의 읽기 전용 섹션에 박힌다. 런타임에 만들어지는 것이 아니다. 그래서 `nm`이나 `otool`로 바이너리를 들여다보면 `_$s4main6CircleVAA8DrawableAAWP` 같은 심볼이 보인다. 이것이 witness table 심볼이다.

### Before 3: "프로토콜 하나당 witness table 하나가 만들어진다"

정확히는 *(타입, 프로토콜) 쌍*마다 하나다. `Circle: Drawable`과 `Square: Drawable`은 *각각 다른 witness table*을 갖는다. 둘 다 같은 프로토콜을 구현하지만 채택 타입이 다르므로 *함수 포인터의 내용*이 다르다. 슬롯 순서는 같지만 각 슬롯이 가리키는 함수는 다르다.

```
Circle.Drawable witness table:
  [0] → Circle.draw 함수 주소

Square.Drawable witness table:
  [0] → Square.draw 함수 주소

같은 슬롯 구조, 다른 함수 → 다른 테이블
```

---

## ✨ 올바른 이해와 패턴

### After 1: witness table의 정의를 한 줄로

```
프로토콜 witness table (PWT)
  = (타입 T, 프로토콜 P) 쌍에 대해 컴파일러가 생성한 함수 포인터 배열
  = "T가 P의 요구사항 메서드 각각에 대해 어떤 함수를 제공하는가"의 표

값 witness table (VWT)
  = 타입 T에 대해 컴파일러가 생성한 메모리 조작 함수 포인터 배열
  = "T를 알지 못한 채 복사/소멸/이동하려면 어떤 함수를 호출해야 하는가"
  = size, alignment, copy, destroy, initialize 등의 슬롯
  → 프로토콜과 무관하게 모든 타입이 갖는 메타데이터의 일부

둘은 자주 같이 쓰이지만 역할이 다르다.
existential container = "값 + VWT + PWT"가 함께 묶인 박스 (04 문서)
```

### After 2: 슬롯 인덱싱은 컴파일 시 결정된다

```swift
protocol Service {
    func login()    // 슬롯 0
    func logout()   // 슬롯 1
    func refresh() // 슬롯 2
}

struct API: Service {
    func login()    { /* ... */ }
    func logout()   { /* ... */ }
    func refresh() { /* ... */ }
}
```

API의 witness table은 다음 모양의 정적 데이터로 컴파일된다.

```
API_Service_WitnessTable:
  +0   : API.login    함수 포인터
  +8   : API.logout   함수 포인터
  +16  : API.refresh  함수 포인터
```

호출 지점 `s.refresh()`는 SIL의 `witness_method #Service.refresh`로 표현되고, 코드 생성 단계에서 "witness table 주소 + 16바이트 오프셋에서 함수 포인터를 로드해 호출"하는 어셈블리가 만들어진다. *슬롯 인덱스는 프로토콜 정의 시점에 고정*된다. 새 요구사항을 프로토콜에 추가하면 모든 채택 타입의 witness table 슬롯 인덱스가 바뀔 수 있으므로, *프로토콜의 요구사항 추가는 ABI 호환성을 깨뜨리는 변경*이다(라이브러리 evolution 관점).

### After 3: 제네릭 함수는 witness table을 *인자로* 받는다

```swift
func render<T: Drawable>(_ d: T) {
    d.draw()
}
```

이 함수가 특수화되지 않는 경우, 즉 *일반 제네릭 디스패치*로 컴파일되는 경우의 호출 규약은 다음과 같다.

```
@convention(method) <T where T: Drawable>(@in_guaranteed T) -> ()

실제로는 다음과 같이 호출됨 (개념):
  render(d: 값, T.metadata, T_Drawable_PWT)
                ↑              ↑
                T가 누구인지   T가 Drawable을 어떻게 만족하는지
```

호출자가 *witness table 포인터를 보이지 않는 인자로 전달*하고, 함수 본문은 그 PWT에서 슬롯을 인덱싱해 `draw`를 호출한다. 컴파일러가 특수화를 적용하면 *구체 타입의 witness table 슬롯이 inlining에 의해 정적 호출로 풀리며* 사라진다. 특수화의 정체는 "witness table 룩업을 정적 호출로 치환"하는 변환이다(5장에서 자세히).

---

## 🔬 내부 동작 원리

### 1. SIL에서 witness table 정의 보기

```swift
protocol Drawable { func draw() }
struct Circle: Drawable {
    let r: Double
    func draw() { print(r) }
}
```

```bash
swiftc -emit-sil circle.swift | swift demangle
```

핵심 출력:

```
sil_witness_table hidden Circle: Drawable module main {
  method #Drawable.draw: <Self where Self : Drawable> (Self) -> () -> ()
    : @$s4main6CircleVAA8DrawableA2aDP4drawyyFTW   // ← Circle용 draw thunk
}

sil private [transparent] [thunk] @$s4main6CircleVAA8DrawableA2aDP4drawyyFTW
  : $@convention(witness_method: Drawable) (@in_guaranteed Circle) -> () {
bb0(%0 : $*Circle):
  %1 = load %0 : $*Circle
  %2 = function_ref @$s4main6CircleV4drawyyF : $@convention(method) (Circle) -> ()
  %3 = apply %2(%1) : $@convention(method) (Circle) -> ()
  return
}
```

`sil_witness_table`이 (Circle, Drawable) 쌍의 witness table 정의다. 슬롯 하나에 *thunk*가 들어 있다. thunk는 `witness_method` 호출 규약과 `Circle.draw`의 정상 호출 규약 사이의 어댑터다. 규약이 같다면 직접 가리킬 수도 있지만, in/out 인자 처리나 self 포인터 형태가 다르면 어댑터가 필요하다.

### 2. existential 호출에서 witness table을 가져오는 흐름

```swift
func use(_ d: any Drawable) {
    d.draw()
}
```

```
sil hidden @$s4main3useyyAA8Drawable_pF : $@convention(thin) (@in_guaranteed any Drawable) -> () {
bb0(%0 : $*any Drawable):
  %1 = open_existential_addr immutable_access %0 : $*any Drawable to $*@opened("...") Drawable
  %2 = witness_method $@opened("...") Drawable, #Drawable.draw : ...
        : $@convention(witness_method: Drawable) <τ_0_0 where τ_0_0 : Drawable> (@in_guaranteed τ_0_0) -> ()
  %3 = apply %2<@opened("...") Drawable>(%1) : ...
  return
}
```

- `open_existential_addr`: existential container 안에서 *내부 타입의 메모리 주소*를 가져온다 (04 문서에서 자세히).
- `witness_method`: container가 가지고 있는 *PWT*에서 슬롯을 찾는다. 코드 생성 시 "PWT 베이스 + 슬롯 오프셋"의 메모리 로드로 변환된다.
- `apply`: 그 함수 포인터를 호출한다. self는 위에서 얻은 주소.

어셈블리는 대략 다음과 같다(개념).

```
; arm64 (개념적)
ldr   x0, [sp, #self_addr]       ; self의 주소
ldr   x1, [sp, #pwt_addr]        ; PWT 주소
ldr   x9, [x1, #draw_slot_off]   ; PWT 슬롯에서 함수 포인터
blr   x9
```

### 3. 다중 프로토콜 채택의 메모리 그림

```swift
protocol A { func a() }
protocol B { func b() }
struct S: A, B {
    func a() {}
    func b() {}
}
```

```
바이너리의 정적 데이터 섹션:
  ┌─────────────────────────────┐
  │ S_A_WT                       │
  │   slot 0 → S.a (thunk)       │
  └─────────────────────────────┘
  ┌─────────────────────────────┐
  │ S_B_WT                       │
  │   slot 0 → S.b (thunk)       │
  └─────────────────────────────┘
  ┌─────────────────────────────┐
  │ S_VWT (값 witness table)     │
  │   size, alignment, stride    │
  │   copy, destroy, init...     │
  └─────────────────────────────┘

S 인스턴스 자체:
  ┌─────────────────────────────┐
  │ (S의 저장 프로퍼티만)         │
  └─────────────────────────────┘
  → S 인스턴스에는 isa도, witness table 포인터도 없음
  → 채택 수가 늘어도 인스턴스 크기 그대로
```

이 그림에서 핵심은, 인스턴스가 *어떤 witness table을 써야 하는지를 모른다*는 사실이다. 호출 측이 witness table 주소를 컴파일 컨텍스트에서 알아내 *호출자가 함께 전달*해야 한다. 그래서 `any Drawable`로 박싱하는 순간 *witness table 주소를 container 안에 함께 담는다*. 이것이 existential container의 정체다(04).

### 4. value witness table — 잊지 말아야 할 옆 친구

value witness table(VWT)은 프로토콜과 별개로 *모든 타입의 메타데이터의 일부*다. 슬롯에는 다음 함수들이 들어 있다.

```
initializeWithCopy(dest, src)   : src의 값을 dest로 복사 초기화
assignWithCopy(dest, src)       : dest에 src의 값을 대입(기존 값 destroy)
initializeWithTake(dest, src)   : src에서 dest로 move (src destroy)
assignWithTake(dest, src)       : 위와 유사하지만 assign
destroy(value)                  : 값 소멸 (자원 해제)
size, stride, alignment, flags
```

왜 필요한가? *제네릭 함수가 타입 T에 대해 무지한 상태로 복사/소멸*을 수행해야 할 때 쓰인다. 컴파일러가 특수화하지 못한 경우, T의 값 복사는 `T.VWT.initializeWithCopy(dst, src)`로 호출된다. 4번째 문서에서 보겠지만 existential의 박싱/언박싱도 VWT를 통해 일어난다.

```
"witness table"이 두 종류라는 사실의 의미
  PWT : 어떤 메서드(요구사항)를 호출할까
  VWT : 값 자체를 어떻게 다룰까 (크기, 복사, 소멸)
  → 프로토콜 디스패치와 메모리 조작이 직교적 메커니즘
```

---

## 💻 실험으로 확인하기

### 실험 1: 채택 수에 따른 witness table 개수 확인

```swift
// many_confs.swift
protocol A { func a() }
protocol B { func b() }
protocol C { func c() }

struct S: A, B, C {
    func a() {}
    func b() {}
    func c() {}
}
```

```bash
swiftc -emit-sil many_confs.swift | grep '^sil_witness_table'
# 출력:
#   sil_witness_table hidden S: A module main { ... }
#   sil_witness_table hidden S: B module main { ... }
#   sil_witness_table hidden S: C module main { ... }
```

3개 채택 → 3개 witness table. 인스턴스 크기 측정도 함께 해 보면 채택과 무관하다.

```swift
print(MemoryLayout<S>.size)  // 0 (저장 프로퍼티 없음)
```

### 실험 2: witness_method 호출 추적

```swift
// dispatch_trace.swift
protocol Greeter { func greet() -> String }

struct EnglishGreeter: Greeter {
    func greet() -> String { "hello" }
}

struct KoreanGreeter: Greeter {
    func greet() -> String { "안녕" }
}

func sayHi(_ g: any Greeter) -> String {
    g.greet()
}

print(sayHi(EnglishGreeter()))
print(sayHi(KoreanGreeter()))
```

```bash
swiftc -emit-sil dispatch_trace.swift | swift demangle | grep -A 5 sayHi

# 관찰:
#   sayHi 함수 안에 witness_method가 한 번
#   호출 측은 init_existential_addr → existential 박싱
#   → witness table은 호출자가 init_existential 시 함께 박싱
```

### 실험 3: 슬롯 순서 확인

```swift
// slot_order.swift
protocol P {
    func one()
    func two()
    func three()
}

struct Q: P {
    func three() { print("3") }
    func one()   { print("1") }
    func two()   { print("2") }   // 구현 순서를 일부러 바꿈
}
```

```bash
swiftc -emit-sil slot_order.swift | grep -A 10 'sil_witness_table hidden Q: P'

# 관찰:
#   slot 0 = one
#   slot 1 = two
#   slot 2 = three
#   → 슬롯 순서는 프로토콜의 *요구사항 선언 순서*에 따른다
#   → Q의 구현 순서는 무관
```

이것은 ABI 호환성과 직결된다. 프로토콜 정의에 요구사항을 *중간에 끼워 넣으면* 기존 슬롯 인덱스가 뒤로 밀려 모든 바이너리가 깨진다.

---

## 📊 측정

```
witness table 디스패치 자체의 비용 (M1 Pro, -O, 100M 호출)

  some / generic (특수화됨, 인라인 가능)     :  ~80~100 ms
  some / generic (특수화됨, 인라인 안 됨)    :  ~150 ms
  any (existential 박싱 + witness table)   :  ~280 ms
  any 박싱 비용을 제외한 순수 witness call  :  ~160 ms   (vtable과 비슷)

메모리 비용
  witness table 자체    : (요구사항 N개) × 8바이트 + 헤더
  요구사항 5개의 PWT    : 약 48~64 바이트
  10개 채택 타입이 P 채택 → 10 × PWT_size 만큼 정적 데이터

기억할 점
  witness call 자체는 vtable과 비슷한 자릿수 (수 ns)
  any로 박싱했을 때 추가되는 비용이 핵심 (04 참조)
  특수화가 적용되면 witness table은 사실상 사라짐 (5장)
```

---

## 🤔 트레이드오프

```
witness table 설계의 가치
  ✅ 값 타입에 isa/메타포인터를 박지 않아도 다형성 가능
  ✅ 같은 타입이 N개 프로토콜 채택 시 N개의 독립적 테이블
  ✅ retroactive conformance (외부 모듈의 채택) 자연스럽게 지원
     — 외부 모듈에서 추가 PWT를 정적 데이터로 추가
  ✅ 슬롯 인덱싱이 O(1), vtable과 같은 자릿수

비용
  ❌ existential 호출 시 PWT 주소를 container에 함께 보관해야 함
  ❌ 요구사항 추가 시 ABI 호환성 깨짐 (slot index 변화)
  ❌ associatedtype 있는 프로토콜은 existential 사용 자체가 제약
  ❌ retroactive conformance의 충돌은 컴파일러가 잡지 못하는 경우 있음

vtable 대비
  - vtable: 클래스마다 1개, 인스턴스 isa로 접근, 상속 트리에 잘 맞음
  - witness: (타입, 프로토콜)마다 1개, 호출자가 컨텍스트로 전달, 채택 모델에 잘 맞음
  → 두 메커니즘은 표현하려는 다형성의 모델이 다르다
```

---

## 📌 핵심 정리

```
witness table = 함수 포인터 배열
  = (타입 T, 프로토콜 P) 쌍에 대한 정적 데이터
  = T가 P의 요구사항을 어떤 함수로 구현했는가의 표

vtable과의 차이
  vtable: 클래스마다 1개, 인스턴스 isa에서 접근
  witness: (타입, 프로토콜)마다 1개, 호출자가 컨텍스트로 전달
  → 값 타입에 메타포인터 부담 없이 다형성 표현

호출 메커니즘
  SIL: witness_method #P.method → 슬롯 인덱스 결정
  코드 생성: PWT 베이스 + 슬롯 오프셋 메모리 로드 + 간접 호출

슬롯 인덱스
  프로토콜 정의의 요구사항 선언 순서로 고정
  요구사항 중간 추가는 ABI 호환성 파괴

VWT (value witness table)는 별도
  size/alignment/copy/destroy 등 메모리 조작 함수
  모든 타입의 메타데이터의 일부
  existential은 PWT와 VWT를 함께 들고 다님 (04 문서에서)

특수화의 의미
  제네릭이 특수화되면 witness table 룩업이 정적 호출로 치환됨
  → witness table은 "비특수화 경로의 안전망"

다음 문서 예고
  04 → existential container의 정확한 메모리 레이아웃
       3워드 buffer + VWT + PWT가 어떻게 묶이는지
       큰 타입의 힙 박싱 비용
```

---

## 🤔 생각해볼 문제

**Q1.** `protocol P { func a(); func b(); func c() }`가 있다. 이미 출시된 라이브러리에 `func b2()`를 *b와 c 사이에 끼워 넣고 싶다*. 어떤 일이 벌어지는가? 안전한 추가 방법은 무엇인가?

**Q2.** witness table은 (타입, 프로토콜) 쌍마다 만들어진다고 했다. 그렇다면 같은 타입 `User`가 같은 프로토콜 `Encodable`을 *모듈 A와 모듈 B에서 각각 채택*했다면 어떻게 되는가?(retroactive conformance) 컴파일러는 이 충돌을 잡을 수 있는가?

**Q3.** 다음 두 함수 중 어느 쪽이 witness table 룩업을 *실행 시* 수행하는가? 그 결정에 영향을 주는 컴파일 옵션은?

```swift
func a<T: Drawable>(_ d: T) { d.draw() }
func b(_ d: any Drawable)    { d.draw() }
```

> 💡 **해설**
>
> **Q1.** `b`와 `c` 사이에 `b2`를 끼우면 *c의 슬롯 인덱스가 하나 뒤로 밀린다*. 이 라이브러리에 의존하던 기존 바이너리는 컴파일 시 슬롯 인덱스 2(=원래 c)를 박아두었으므로, 새 PWT에서 슬롯 2는 `b2`를 가리키게 된다. 호출 결과는 *예측 불가*가 아니라 *완전히 다른 함수가 불린다*. 안전한 추가는 (1) 새 요구사항을 *프로토콜 끝에 추가*하고 (2) *기본 구현을 익스텐션으로 제공*해서 기존 채택자가 다시 컴파일하지 않아도 채택을 유지할 수 있게 하는 것이다. Swift의 라이브러리 evolution 모델은 이를 위한 ABI 호환 규칙을 가진다. 더 안전한 방식은 *별도의 새 프로토콜 P2를 만들고 P를 상속*하게 하여 슬롯 자체를 분리하는 것이다.
>
> **Q2.** 같은 (타입, 프로토콜) 쌍에 대한 채택이 *두 모듈에서 동시에 일어나면* witness table이 둘 만들어진다. 링크 단계에서 같은 심볼이 중복되면 다중 정의 에러로 잡힐 수도 있고, 모듈 빌드 순서나 link 옵션에 따라 *한쪽이 우선*되어 다른 쪽이 의도와 다르게 동작할 수 있다. Swift는 이런 모호함을 컴파일 시 잡을 수 없는 경우가 있어 warning을 띄운다(다른 모듈이 같은 conformance를 정의했음). 안전한 해결책은 (1) *타입을 소유한 모듈*이 conformance를 정의하거나, (2) *프로토콜을 소유한 모듈*이 conformance를 정의하거나, (3) *둘 다 외부인 경우 래퍼 타입을 만들어* 충돌을 피하는 것이다. 표준 라이브러리의 `String: Hashable` 같은 conformance가 이미 있으므로 외부에서 다시 정의하면 안 된다.
>
> **Q3.** 두 함수 모두 *비최적화 빌드(-Onone)에서는* witness table 룩업을 수행한다. 차이는 *특수화 가능성*에 있다. `a<T>`는 호출자가 구체 타입을 가지고 호출하므로 컴파일러가 *호출 사이트별로 특수화*할 수 있다. `-O`와 *Whole Module Optimization*이 켜져 있으면 `a<Circle>`, `a<Square>` 등의 특수화 버전이 만들어져 *witness 룩업이 정적 호출로 치환*된다. 반대로 `b`는 `any Drawable`을 인자로 받으므로 *호출자가 박싱한 시점에 구체 타입을 소실*했다. 컴파일러가 호출 사이트에서 구체 타입을 알 방법이 없으므로 특수화가 불가능하고, witness table 룩업이 *항상* 실행 시 수행된다. 영향을 주는 옵션: `-O`(최적화), `-whole-module-optimization`(WMO), `@inlinable`(모듈 경계를 넘는 특수화 허용), `@_specialize`(특정 타입에 대한 특수화 강제). 다음 5장에서 자세히 다룬다.

---

<div align="center">

**[⬅️ 이전: 메서드 디스패치 4종](./02-dispatch-types.md)** | **[다음: Existential Container ➡️](./04-existential-container.md)**

</div>
