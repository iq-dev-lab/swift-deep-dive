# 메서드 디스패치 4종 — static·vtable·witness table·objc_msgSend의 분류와 발동 조건

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "디스패치(dispatch)"라는 단어는 무엇을 의미하는가? 컴파일러와 CPU가 정확히 어떤 결정을 내리는가?
- Swift가 같은 메서드 호출을 *왜 4가지로 다르게* 컴파일하는가? 통일하면 안 되었나?
- 어떤 코드를 작성하면 어떤 디스패치가 발생하는지 *결정 규칙*은 무엇인가?
- 클래스 상속의 vtable과 프로토콜의 witness table은 *왜 별개*인가?
- `@objc dynamic`이 붙으면 왜 갑자기 다른 세계로 들어가는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "이 메서드 호출이 어떤 함수로 가는가"는 자명하지 않다

```swift
func render(_ s: SomeShape) {
    s.draw()   // 어느 draw() 함수의 코드가 실행되나?
}
```

`SomeShape`가 정확히 어떤 종류인지에 따라 정답이 달라진다. 만약 `SomeShape`가 *final 구조체*라면 컴파일러는 이미 `draw()`의 정확한 주소를 안다. 정적 호출이면 충분하다. 만약 `SomeShape`가 *클래스의 추상 타입*이고 실제 인스턴스는 런타임에야 결정된다면, 호출 지점에서 *어떤 함수를 부를지를 런타임에 결정*해야 한다. 이 결정을 어떻게 빠르게 만드느냐가 디스패치 메커니즘 설계의 핵심이다.

```
"디스패치"의 정의:
  메서드 호출 명령어 → 실제 실행될 함수 주소 결정
  이 결정이 컴파일 시 끝나면 → 정적 디스패치 (static dispatch)
  이 결정이 런타임에 일어나면 → 동적 디스패치 (dynamic dispatch)

동적 디스패치의 비용:
  [1] 추가 메모리 접근 (테이블에서 함수 포인터 로드)
  [2] 간접 호출 (call 명령어가 register 또는 memory operand)
  [3] 분기 예측이 어려움 (특히 콜드 캐시에서)
  [4] 인라인 최적화 차단 (호출 대상을 모르므로 본문 인라인 불가)

빠르게 만들기 위한 메커니즘 후보:
  [A] 같은 클래스의 메서드 → 클래스마다 vtable
  [B] 같은 프로토콜의 메서드 → 컨포먼스마다 witness table
  [C] Objective-C 호환 → 메시지 셀렉터 + 캐시 (objc_msgSend)
  [D] 그냥 컴파일 시 결정 가능 → 정적 호출
```

Swift는 위 네 가지 후보를 *모두 사용*한다. 코드의 형태가 어떤 디스패치를 만드는지를 이해하는 것이 성능 직관의 출발점이다.

---

## 😱 잘못된 이해

### Before 1: "Swift는 정적 디스패치를 기본으로 한다"

```swift
class Animal {
    func sound() -> String { "..." }
}

class Dog: Animal {
    override func sound() -> String { "woof" }
}

let a: Animal = Dog()
print(a.sound())   // 어느 sound()가 호출되나?
```

"Swift는 빠르니까 정적 디스패치이고, `Dog.sound()`가 직접 호출된다"고 답하면 틀린다. 클래스의 메서드는 `final`이거나 `private`이 아닌 한 *vtable 디스패치* 대상이다. 컴파일러는 `a`가 `Animal` 타입이라는 정적 정보만 알 뿐 실제 인스턴스가 `Dog`라는 사실은 런타임에야 알게 된다. 그러므로 vtable 슬롯을 통한 간접 호출이 발생한다.

### Before 2: "프로토콜 메서드는 항상 witness table을 거친다"

```swift
protocol Drawable { func draw() }

struct Circle: Drawable {
    func draw() { print("○") }
}

func render<T: Drawable>(_ s: T) {
    s.draw()   // witness table?
}

render(Circle())
```

이 코드는 *witness table을 거치지 않는다*. 제네릭 함수가 컴파일 시 `T = Circle`로 *특수화*되면 컴파일러는 `Circle.draw()`의 주소를 직접 안다. 결과는 정적 호출, 인라인까지 가능하다. 같은 프로토콜 호출이 호출 문맥에 따라 정적이 되기도 하고 동적이 되기도 한다.

### Before 3: "@objc를 안 붙이면 Objective-C와 무관하다"

```swift
class MyController: UIViewController {
    override func viewDidLoad() { super.viewDidLoad() }
}
```

`UIViewController`는 Objective-C 클래스다. 그 메서드인 `viewDidLoad`는 *암묵적으로 `@objc`*이고, 그러므로 *`objc_msgSend`로 디스패치*된다. "내 코드에 `@objc`를 한 번도 안 썼다"는 사실이 디스패치 방식과 무관하다. Cocoa 상속 자체가 메시지 디스패치 세계를 끌어들인다.

---

## ✨ 올바른 이해와 패턴

### After 1: 디스패치 4종의 발동 조건 매트릭스

```
타입 종류        | 메서드 종류                         | 디스패치
─────────────────┼─────────────────────────────────────┼──────────────────
struct / enum    | 일반 메서드                          | static
struct / enum    | 프로토콜 요구사항 (제네릭/some 호출)  | static (특수화 후)
struct / enum    | 프로토콜 요구사항 (any 호출)         | witness table
struct / enum    | 프로토콜 익스텐션 기본 구현          | static (06 참조)
final class      | 인스턴스 메서드                      | static
class            | 일반 메서드                          | vtable
class            | final / private 메서드               | static
class            | @objc dynamic                       | objc_msgSend
class            | extension 메서드                    | static (override 불가)
NSObject 서브클래스 | 자동으로 @objc인 메서드            | objc_msgSend
프로토콜         | @objc protocol의 요구사항            | objc_msgSend
```

이 표를 외우기보다는, 다음 *원리*로 환원해 기억하는 것이 낫다.

```
원리 1: "오버라이드 가능성"이 동적 디스패치를 만든다
  값 타입은 상속이 없으니 오버라이드 불가능 → 정적
  final/private는 오버라이드 차단 → 정적
  일반 class 메서드는 서브클래스가 오버라이드 가능 → vtable

원리 2: "동일 컴파일 단위에서 구체 타입을 안다" → 정적으로 풀린다
  제네릭 특수화로 구체 타입이 결정되면 그 함수 주소를 안다
  any로 박싱되면 구체 타입을 소실 → witness table 필요

원리 3: "Objective-C 호환성을 선언하면" → objc_msgSend 세계로 진입
  @objc, @objc dynamic, NSObject 상속이 신호
  메시지는 인터셉트 가능 (KVO, method swizzling)
```

### After 2: 각 디스패치의 메커니즘을 한 줄로

```
static dispatch
  call <함수의 직접 주소>
  → 인라인 가능, 가장 빠름

vtable dispatch (class)
  ld   tmp, [object + vtable_offset]    ; 객체에서 vtable 포인터 로드
  ld   tmp, [tmp + method_index*8]      ; vtable에서 함수 포인터 로드
  call tmp                              ; 간접 호출

witness table dispatch (protocol, existential)
  ld   tmp, [witness_table + method_index*8]  ; witness table에서 로드
  call tmp                                    ; 간접 호출
  (existential인 경우 self는 container에서 추출)

objc_msgSend dispatch
  ; 컴파일러는 셀렉터 이름만 알고 함수는 모름
  mov  x0, object
  mov  x1, @selector(sound)
  call _objc_msgSend
  ; _objc_msgSend가 객체의 isa → class → method_list에서
  ; 셀렉터에 매칭되는 IMP를 찾아 호출 (캐시 있음)
```

vtable과 witness table의 형태가 비슷해 보이지만, *어디에 사는지*가 다르다. vtable은 클래스 메타데이터의 일부로 *클래스마다 하나*다. witness table은 *(타입, 프로토콜) 쌍마다 하나*다. 그래서 `User: Identifiable`과 `User: Named`는 *서로 다른 두 witness table*을 가진다.

### After 3: 호출 비용의 대략적 순서

```
빠름 ←─────────────────────────────────────────→ 느림

static call ≪ vtable ≈ witness table ≪ objc_msgSend (캐시 hit) ≪ objc_msgSend (캐시 miss)

  1 ns           3~5 ns                       5~15 ns               50+ ns

위 숫자는 대략적인 자릿수. 7번째 문서에서 실측.
```

기억할 점: vtable과 witness table의 *순수 호출 비용*은 큰 차이가 없다. 그러나 `any Protocol`로 호출 시 *existential container의 박싱과 언박싱*이 함께 발생하므로 전체 비용은 분명히 더 크다. 이 부분은 4번째 문서에서 다룬다.

---

## 🔬 내부 동작 원리

### 1. static dispatch — 가장 단순한 경우

```swift
struct Point {
    var x: Double
    var y: Double
    func distance() -> Double { (x * x + y * y).squareRoot() }
}

func use() {
    let p = Point(x: 3, y: 4)
    print(p.distance())
}
```

SIL 핵심:

```
sil hidden @$s4main3useyyF : $@convention(thin) () -> () {
  // ...
  %p = struct $Point (%3 : $Double, %4 : $Double)
  %5 = function_ref @$s4main5PointV8distanceSdyF : $@convention(method) (Point) -> Double
  %6 = apply %5(%p) : $@convention(method) (Point) -> Double
  // ...
}
```

`function_ref`가 핵심이다. 컴파일러가 `Point.distance()`의 *정확한 함수*를 안다. arm64 어셈블리에서는 `bl _<mangled_name>`처럼 *직접 호출* 명령어 하나로 끝난다. 게다가 함수 본문이 짧으면 인라인되어 호출 자체가 사라질 수도 있다.

### 2. vtable dispatch — 클래스의 일반 메서드

```swift
class Animal {
    func sound() -> String { "..." }
}

class Dog: Animal {
    override func sound() -> String { "woof" }
}

func bark(_ a: Animal) {
    print(a.sound())
}
```

SIL 핵심:

```
sil hidden @$s4main4barkyyAA6AnimalCF : $@convention(thin) (@guaranteed Animal) -> () {
bb0(%0 : @guaranteed $Animal):
  %1 = class_method %0 : $Animal, #Animal.sound : (Animal) -> () -> String, $@convention(method) (@guaranteed Animal) -> @owned String
  %2 = apply %1(%0) : $@convention(method) (@guaranteed Animal) -> @owned String
  // ...
}
```

`class_method` 인스트럭션이 *vtable에서 슬롯을 가져오는* 단계다. SIL은 슬롯 인덱스를 직접 노출하지 않지만, 코드 생성 단계에서 `Animal`의 메타데이터에서 `sound`의 vtable 오프셋을 읽어 함수 포인터를 로드한 뒤 호출한다. 어셈블리는 대략 다음과 같다.

```
; arm64 (단순화)
ldr   x8, [x0]              ; x0 = self, x0의 첫 워드는 isa(메타데이터 포인터)
ldr   x9, [x8, #sound_offset]   ; vtable의 sound 슬롯
blr   x9                    ; 간접 호출
```

### 3. witness table dispatch — 프로토콜 + any

```swift
protocol Drawable {
    func draw()
}

struct Circle: Drawable {
    func draw() { print("○") }
}

func render(_ d: any Drawable) {
    d.draw()
}
```

SIL 핵심:

```
sil hidden @$s4main6renderyyAA8Drawable_pF : $@convention(thin) (@in_guaranteed any Drawable) -> () {
bb0(%0 : $*any Drawable):
  %1 = open_existential_addr immutable_access %0 : $*any Drawable to $*@opened(...) Drawable
  %2 = witness_method $@opened(...) Drawable, #Drawable.draw : <Self where Self : Drawable> (Self) -> () -> ()
        : $@convention(witness_method: Drawable) <τ_0_0 where τ_0_0 : Drawable> (@in_guaranteed τ_0_0) -> ()
  %3 = apply %2<@opened(...) Drawable>(%1) : ...
  return
}
```

세 단계가 보인다. `open_existential_addr`로 박싱을 풀어 내부 타입의 포인터를 얻고, `witness_method`로 witness table에서 함수 포인터를 가져오고, `apply`로 호출한다. 어셈블리는 vtable과 매우 유사하지만 *witness table의 위치*가 existential container 안에서 결정된다는 차이가 있다.

### 4. objc_msgSend dispatch — Objective-C 호환

```swift
import Foundation

class MyView: NSObject {
    @objc dynamic func didTap() {
        print("tapped")
    }
}

func trigger(_ v: MyView) {
    v.didTap()
}
```

SIL 핵심:

```
sil hidden @$s4main7triggeryyAA6MyViewCF : $@convention(thin) (@guaranteed MyView) -> () {
bb0(%0 : @guaranteed $MyView):
  %1 = objc_method %0 : $MyView, #MyView.didTap!foreign : (MyView) -> () -> (), $@convention(objc_method) (MyView) -> ()
  %2 = apply %1(%0) : $@convention(objc_method) (MyView) -> ()
  // ...
}
```

`objc_method`는 Objective-C 메시지 디스패치를 의미한다. 어셈블리는 다음과 같다.

```
; arm64
mov   x0, self
adrp  x1, L_OBJC_SELECTOR_REFERENCES_(didTap)@PAGE
ldr   x1, [x1, ...@PAGEOFF]   ; SEL
bl    _objc_msgSend
```

`_objc_msgSend`는 객체의 `isa` 포인터를 따라 클래스 메타데이터에 가서, *셀렉터 캐시*를 검사하고, hit이면 캐시된 IMP를 호출, miss면 메서드 리스트를 선형 탐색해서 IMP를 찾는다. 캐시 hit의 경우에도 분명히 vtable보다 단계가 많지만, *런타임 인터셉션*(KVO, method swizzling)이 가능하다는 강력한 이점을 제공한다.

### 5. 네 디스패치의 메모리 구조 비교

```
[static call]
  call site → [함수 코드]
  중간에 아무 데이터 구조 없음

[vtable dispatch]
  객체 → [isa]
            ↓
          [클래스 메타데이터]
            ├─ ...
            └─ vtable: [sound, eat, sleep, ...]
                          ↓
                       [함수 코드]

[witness table dispatch]
  existential container → [witness table 포인터]
                            ↓
                          [draw, fill, stroke, ...]
                            ↓
                          [함수 코드]
  (해당 (타입, 프로토콜) 쌍 전용 테이블)

[objc_msgSend]
  객체 → [isa]
            ↓
          [클래스 메타데이터]
            ├─ method cache (SEL → IMP 해시 테이블)
            └─ method list   (SEL, IMP, types)
                                ↓
                              [함수 코드]
  중간에 _objc_msgSend 함수가 캐시 룩업을 수행
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 호출이 디스패치 따라 SIL이 어떻게 다른가

```bash
# dispatch_compare.swift
protocol P { func f() }

struct Val: P {
    func f() { print("val") }
}

class Cls {
    func g() { print("cls") }
}

final class FinalCls {
    func h() { print("final") }
}

func staticCall(_ v: Val) { v.f() }
func genericCall<T: P>(_ v: T) { v.f() }
func existCall(_ v: any P) { v.f() }
func classCall(_ v: Cls) { v.g() }
func finalCall(_ v: FinalCls) { v.h() }

# 비최적화 SIL
swiftc -emit-sil dispatch_compare.swift | swift demangle

# 관찰 포인트:
#   staticCall   → function_ref Val.f                  (직접 호출)
#   genericCall  → witness_method (특수화 전엔 일반 호출)
#   existCall    → open_existential_addr + witness_method
#   classCall    → class_method
#   finalCall    → function_ref FinalCls.h             (final이라 정적)
```

```bash
# 최적화 SIL
swiftc -emit-sil -O dispatch_compare.swift | swift demangle

# 관찰 포인트:
#   genericCall<Val>이 호출되는 지점이 있으면
#     → [specialized] genericCall<Val>이 생성되고 그 안은 function_ref Val.f
```

### 실험 2: vtable과 objc_msgSend의 어셈블리 비교

```swift
// vtable_vs_msgsend.swift
import Foundation

class Plain {
    func swift() {}      // vtable
    @objc dynamic func obj() {}  // objc_msgSend
}

func a(_ p: Plain) { p.swift() }
func b(_ p: Plain) { p.obj() }
```

```bash
swiftc -emit-assembly -O vtable_vs_msgsend.swift > out.s
grep -A 10 '_$s4main1ayyAA5PlainCF' out.s   # function a (vtable)
grep -A 10 '_$s4main1byyAA5PlainCF' out.s   # function b (objc_msgSend)

# 예상:
#   a: ldr x8, [x0]; ldr x9, [x8, #..]; blr x9   ← vtable
#   b: mov x0, ...; bl _objc_msgSend             ← message
```

### 실험 3: final 키워드 하나의 효과

```swift
class A { func f() {} }
class B { func f() {} }
final class C { func f() {} }

func test() {
    A().f()
    B().f()
    C().f()
}
```

`-O`로 컴파일해 SIL을 비교하면 `C().f()` 호출은 *완전히 인라인되어 사라질 수 있다*. `final` 키워드 하나가 vtable 디스패치에서 정적 디스패치로, 나아가 인라인까지 가능하게 만드는 분기점이 된다.

---

## 📊 측정

대략적인 자릿수만 미리 확인하고, 정확한 측정은 7번째 문서에서 진행한다.

```
M1 Pro, Swift 6, -O, 100M 호출, 함수 본문 = "x += 1"만 수행

  static (struct method)        :  ~80 ms     (인라인되면 ~20 ms)
  static (final class)          :  ~85 ms
  vtable (open class)           : ~150 ms
  witness table (some P)        : ~160 ms     (특수화 가능 시 ~85 ms)
  witness table (any P)         : ~280 ms     (existential 박싱 비용 포함)
  objc_msgSend (캐시 hit)        : ~210 ms
  objc_msgSend (캐시 miss 반복)  : ~600 ms+

해석:
  - static이 압도적으로 빠른 이유는 인라인 가능성 때문 (호출 자체가 사라짐)
  - vtable과 witness table 자체는 비슷한 비용
  - any로 호출 시 추가 비용의 대부분은 existential 박싱
  - objc_msgSend는 캐시 hit일 때 vtable과 비슷, miss일 때 크게 차이

실무 함의:
  - "프로토콜이 느리다"가 아니라 "any로 박싱되면 느리다"
  - 같은 프로토콜이라도 some/제네릭으로 받으면 정적 디스패치 가능
  - 핫패스의 클래스 메서드에 final을 붙이면 vtable → static 전환 가능
```

---

## 🤔 트레이드오프

```
디스패치 종류별 가치와 비용

static
  ✅ 가장 빠름, 인라인 가능
  ❌ 다형성 표현 불가 (호출 대상이 컴파일 시 결정되어야 함)

vtable
  ✅ 클래스 상속 + 오버라이드 표현 가능
  ❌ 모든 인스턴스에 isa(메타데이터 포인터) 비용
  ❌ 호출마다 두 번의 메모리 접근

witness table
  ✅ 값 타입도 다형적으로 사용 가능
  ✅ 같은 타입이 여러 프로토콜 채택 가능 (각 컨포먼스마다 별도 테이블)
  ❌ existential 사용 시 박싱 비용 추가
  ❌ associatedtype 있으면 existential 제약

objc_msgSend
  ✅ 런타임 인터셉션 가능 (KVO, method swizzling, isa swizzling)
  ✅ 동적 클래스 추가/메서드 추가 (런타임 reflection)
  ❌ 가장 비싼 디스패치
  ❌ ARC와 메모리 관리 규약이 더 복잡
  ❌ 컴파일 시 타입 안전성 일부 양보

선택 가이드라인
  값 의미론으로 충분 + 다형성 필요 → struct + protocol
  클래스 상속 트리 필요 → class + open / 명시적 vtable
  핫패스의 leaf 클래스 → final로 정적 디스패치 유도
  KVO / 인터페이스 빌더 연동 → @objc dynamic 명시
  성능 핵심 경로 → any 회피, some 또는 제네릭으로 정적화
```

---

## 📌 핵심 정리

```
디스패치는 "어느 함수의 코드를 실행할지 결정하는 절차"
  컴파일 시 결정되면 static, 런타임에 결정되면 dynamic

Swift의 4종 디스패치
  static          : 직접 호출 (call → 함수 주소)
  vtable          : 클래스 메타데이터의 vtable 슬롯
  witness table   : (타입, 프로토콜) 쌍별 테이블
  objc_msgSend    : 셀렉터 + 캐시 + 메서드 리스트

발동 조건 요약
  struct/enum 메서드           → static
  final class / private 메서드 → static
  일반 class 메서드            → vtable
  @objc dynamic / NSObject     → objc_msgSend
  any Protocol                 → witness table (+ existential)
  some Protocol / 제네릭 (특수화) → static
  some Protocol / 제네릭 (비특수화) → witness table

원리로 외우기
  오버라이드 가능성 → 동적 디스패치 필요
  구체 타입을 컴파일 시 안다 → 정적으로 풀 수 있음
  Objective-C 호환 선언 → 메시지 디스패치 세계

다음 문서 예고
  03 → witness table의 정확한 구조와 conformance마다 생성되는 메커니즘
       프로토콜 메서드 호출이 어떻게 간접 분기되는지 SIL과 메모리 그림으로
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드에서 `print(x.area())`는 어떤 디스패치를 거치는가? 그리고 그 결정에 가장 큰 영향을 준 단어는 무엇인가?

```swift
protocol Shape { func area() -> Double }
struct Circle: Shape {
    let r: Double
    func area() -> Double { .pi * r * r }
}

func main() {
    let x: any Shape = Circle(r: 1)
    print(x.area())
}
```

**Q2.** `class A { func f() {} }`를 그대로 두고, 호출 측에서 `let a = A(); a.f()`라고만 작성했다. 컴파일러는 이 `f()`가 *서브클래스에서 오버라이드되지 않을 것*임을 알 수 있을까? 알 수 있다면 어떤 디스패치를 쓸까? 모른다면 왜인가?

**Q3.** Objective-C와 무관한 순수 Swift 프로젝트에서 `@objc dynamic`을 일부러 붙여야 하는 경우가 있다. 어떤 경우인가? 그리고 그 비용은 어떻게 정당화되는가?

> 💡 **해설**
>
> **Q1.** `any Shape`로 받은 시점에서 *witness table 디스패치*가 확정된다. SIL은 `init_existential_addr`로 `Circle`을 existential container에 박싱한 뒤, `open_existential_addr` + `witness_method`로 `area`를 호출한다. 결정에 가장 큰 영향을 준 단어는 `any`다. 만약 `any` 대신 `some Shape`나 `Circle`로 받았다면 정적 디스패치(특수화 후 직접 호출)로 풀린다. "프로토콜을 쓰니까 동적"이 아니라 "`any`를 쓰니까 동적"이 정확한 인과관계다.
>
> **Q2.** 컴파일러는 모듈 경계에서의 *서브클래싱 가능성*을 가정한다. `A`가 `open`(또는 모듈 외부에 노출된 `public`)이면 외부 모듈이 서브클래스를 만들 수 있으므로 vtable 디스패치를 유지한다. 같은 모듈 안에서는 *Whole Module Optimization(WMO)*이 켜져 있고 `A`를 상속한 클래스가 없는 것이 확인되면, 컴파일러가 vtable을 정적 호출로 *de-virtualize*할 수 있다. 그러므로 답은 "WMO + 같은 모듈에 서브클래스가 없을 때만 정적으로 풀린다". 가장 확실한 방법은 `final class A`로 선언하는 것이다. 이는 컴파일러에게 "더는 오버라이드되지 않는다"는 사실을 명시해 vtable 슬롯 자체를 만들지 않게 한다.
>
> **Q3.** 대표적인 경우는 (1) *Key-Value Observing(KVO)*가 필요할 때 — KVO는 Objective-C 런타임의 isa swizzling에 의존하므로 관찰 대상 프로퍼티는 `@objc dynamic`이어야 한다. (2) *method swizzling*이나 *런타임 메서드 교체*가 필요한 라이브러리 훅. (3) *Storyboard/IBOutlet/IBAction* 연결. (4) *Objective-C 코드와의 상호운용*. 비용은 호출당 5~15ns 추가와 캐시 miss 시 더 큰 비용이지만, KVO/swizzling 같은 *런타임 메타프로그래밍 기능*을 얻는 대가다. 일반 핫패스에는 부적합하고, 관찰자/콜백/프록시처럼 *호출 빈도가 낮지만 동적 행위가 필요한 경계*에서만 쓰는 것이 원칙이다.

---

<div align="center">

**[⬅️ 이전: 프로토콜 지향](./01-protocol-oriented.md)** | **[다음: Witness Table ➡️](./03-witness-table.md)**

</div>
