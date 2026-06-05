# SIL 읽기 — 컴파일러의 속내를 들여다보는 중간 언어

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- SIL(Swift Intermediate Language)은 LLVM IR이 아니라 별도로 존재하는가? 왜 또 하나의 IR이 필요한가?
- `swiftc -emit-sil` 출력에서 `strong_retain`/`strong_release`가 어디에 끼워 넣어졌는지를 어떻게 읽는가?
- `apply`, `witness_method`, `class_method`, `function_ref`는 각각 어떤 디스패치를 의미하는가?
- 제네릭이 특수화되었는지 SIL의 `[specialized]` 마커로 어떻게 확인하는가?
- "raw SIL"과 "canonical SIL"의 차이는 무엇이며, 우리가 보통 보는 SIL은 어느 단계인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 소스 코드와 어셈블리 사이의 간극이 너무 크다

Swift 컴파일러가 처리해야 할 책임은 다른 언어보다 무겁습니다. ARC 삽입, 제네릭 특수화, 프로토콜 witness table 디스패치, exclusive access 검사, 값 의미론과 COW 코딩 규약, 옵셔널의 spare bits 표현까지 — 이 모든 변환이 일어나야 비로소 LLVM IR로 내릴 수 있는 "평범한 함수 호출"이 됩니다. 그런데 LLVM IR은 C/C++을 위해 설계되었기 때문에 "이 지점에 retain을 끼워라"라거나 "여기서 witness table을 찾아라" 같은 Swift 고유의 의미를 직접 표현할 수가 없습니다.

```
원본 Swift 코드
       │
       ▼ (Parse + Sema)
   AST (의미적 트리)
       │
       ▼ (SILGen)
   Raw SIL          ←  ARC 미삽입, 진단 패스 적용 전
       │
       ▼ (Mandatory passes — 진단·필수 변환)
   Canonical SIL    ←  ARC 삽입 완료, 우리가 보통 보는 SIL
       │
       ▼ (Optional passes — 인라인·특수화·ARC 제거)
   Optimized SIL    ←  -O 옵션의 결과
       │
       ▼ (IRGen)
   LLVM IR
       │
       ▼
   Machine code
```

SIL은 이 사이를 메우기 위해 만들어진 **Swift 전용 중간 언어**입니다. 함수 호출이 가상 디스패치인지 직접 호출인지, 값을 retain해야 하는지, 어떤 프로토콜 conformance를 통해 호출하는지를 인스트럭션 수준에서 명시적으로 들고 다닙니다. 그래서 SIL 한 줄을 읽으면 컴파일러가 어떤 결정을 내렸는지 정확히 보입니다.

이 문서는 **SIL을 "읽을 줄 안다"** 는 능력을 만드는 데 집중합니다. 이후 챕터의 모든 측정·최적화·디버깅은 SIL을 읽는 능력 위에서 동작합니다.

---

## 😱 잘못된 이해

### Before: "SIL은 LLVM IR의 다른 이름이다"

```swift
// ❌ 잘못된 이해
// "swiftc -emit-sil이나 -emit-ir이나 어차피 같은 중간 표현 아닌가"
// "SIL은 곧 LLVM IR로 직역되니까 굳이 별도로 읽을 필요 없다"

// ✅ 실제:
// LLVM IR에는 ARC, witness table, 값 의미론 같은 Swift 의미가 사라져 있다.
// SIL에서는 strong_retain, witness_method, copy_addr 같은 명령으로
// "지금 무슨 의미적 작업이 일어나는가"가 그대로 보인다.
// IR을 본다는 것은 변환이 끝난 결과만 보는 것이고
// SIL을 본다는 것은 컴파일러의 결정을 본다는 것이다.
```

### Before: "SIL을 본다 = 어셈블리 수준의 디테일을 본다"

```swift
// ❌ 잘못된 이해
// "SIL은 레지스터 할당이나 명령어 인코딩 같은 저수준 정보를 준다"

// ✅ 실제:
// SIL은 의미 수준의 정보만 들고 있다.
// 레지스터, 명령어 인코딩, 스택 프레임 같은 저수준 정보는 LLVM IR과 어셈블리 단계의 일.
// SIL은 "이 함수 호출이 vtable인가 witness table인가" 같은 질문에만 답한다.
// 그래서 ARC와 디스패치 분석에는 SIL이 정답이고,
// 캐시 미스 분석이나 명령어 수준 최적화에는 어셈블리가 정답이다.
```

### Before: "최적화되지 않은 SIL은 의미가 없다"

```swift
// ❌ 잘못된 이해
// "-O 없이 본 SIL은 디버그 빌드라 실제 동작과 다르다"

// ✅ 실제:
// -Onone(혹은 옵션 없이)의 SIL은 컴파일러가 어떤 ARC와 디스패치 결정을 내렸는지를
// 정직하게 보여준다 — 그 결정이 잠재적 비용의 출처다.
// -O의 SIL은 그 결정 중 무엇이 *살아남았는가*를 보여준다.
// 둘은 다른 질문에 답하므로 둘 다 봐야 한다.
// "코드의 본래 의미"는 -Onone SIL, "런타임에 실제로 일어나는 일"은 -O SIL.
```

---

## ✨ 올바른 이해와 패턴

### After: SIL의 4가지 핵심 구성요소

SIL 출력을 처음 마주하면 알 수 없는 기호로 가득 차 보이지만, 사실은 단 네 가지로 분해됩니다.

```
[1] sil_stage             — raw 인가 canonical 인가
[2] sil_global, sil_vtable, sil_witness_table — 모듈 차원의 메타데이터
[3] sil @function_name : $T → R — 함수 정의
[4] 함수 본문 = 베이직 블록(bb0, bb1...) + SIL 인스트럭션
```

가장 많이 읽게 될 것은 [4]입니다. 베이직 블록 안의 각 줄은 SSA(Static Single Assignment) 형식이며, `%0`, `%1` 같은 가상 레지스터가 한 번씩만 정의됩니다. 그래서 "어떤 값이 어디서 만들어져 어디로 흘러가는가"를 눈으로 따라갈 수 있습니다.

### After: 핵심 인스트럭션 12개를 알면 SIL 90%가 읽힌다

```
[메모리]
  alloc_stack $T              스택에 T 크기의 공간 할당
  dealloc_stack %x             해당 스택 슬롯 해제
  load %x                      값 읽기
  store %v to %x               값 쓰기
  copy_addr %src to %dst       주소-주소 복사 (값 의미론 보존)

[ARC]
  strong_retain %x             참조 카운트 +1
  strong_release %x            참조 카운트 -1 (0이면 deinit)
  retain_value %x              값 타입 안에 포함된 참조들에 대해 retain
  release_value %x             값 타입 안에 포함된 참조들에 대해 release

[호출 / 디스패치]
  function_ref @foo            — 함수 심볼 참조 (정적 호출의 1단계)
  class_method %obj : #C.f     — 클래스 vtable 슬롯 조회
  witness_method $T, #P.f      — 프로토콜 witness table 조회
  apply %fn(%a, %b) : $...     — 함수 호출 (디스패치 종류는 위 셋 중 무엇이 앞에 왔는지로 결정)
```

이 12개를 알면 SIL의 거의 모든 행동을 식별할 수 있습니다. 나머지는 enum 페이로드 추출, existential 박싱, generic 적용 같은 도메인 특수 명령들인데, 처음 마주칠 때 문맥에서 추론하면 됩니다.

### After: SIL을 "질문 도구"로 쓴다

```
질문 1: 이 코드에 retain/release가 몇 번 들어갔는가?
        → swiftc -emit-sil demo.swift | grep -c 'strong_retain\|strong_release'

질문 2: 이 프로토콜 호출은 정적인가 동적인가?
        → grep 'witness_method\|apply' 출력을 보면 witness_method가 앞에 있으면 동적

질문 3: 제네릭 함수가 특수화되었는가?
        → swiftc -emit-sil -O demo.swift | grep '@.*specialized'

질문 4: 어떤 ARC가 -O로 제거되었는가?
        → -Onone의 SIL과 -O의 SIL을 diff
```

---

## 🔬 내부 동작 원리 — SILGen에서 IRGen까지

### 1. SILGen: AST에서 raw SIL로

Swift 컴파일러의 `SILGen` 단계는 의미 분석이 끝난 AST를 SIL로 내립니다. 이 시점의 SIL은 **raw SIL** 이라 부르며, 다음과 같은 특징이 있습니다.

- ARC retain/release가 **아직 삽입되지 않은** 상태 (단, 소유권 표기는 있음)
- exclusive access 검사가 **아직 들어가지 않은** 상태
- 일부 진단(예: 변수의 초기화 여부)이 **아직 검증되지 않은** 상태

raw SIL은 컴파일러의 진단 패스가 동작하는 "캔버스" 역할을 합니다. 우리가 명령줄에서 직접 보는 SIL은 일반적으로 그다음 단계인 canonical SIL입니다.

### 2. Mandatory passes: canonical SIL로

진단 패스가 끝나면 컴파일러는 다음 변환을 **반드시** 수행합니다.

- ARC 삽입 (raw SIL의 소유권 표기를 기반으로 구체적인 `strong_retain`/`strong_release` 명령을 삽입)
- exclusive access 검사 명령 삽입 (`begin_access`/`end_access`)
- 옵셔널의 자동 변환, mandatory inlining 등

이 단계가 끝난 결과가 **canonical SIL** 이며, `-Onone`로 빌드해도 우리는 이 SIL을 보게 됩니다. 즉 "최적화 안 한 SIL"이라고 부르지만 실제로는 ARC가 들어간 상태입니다.

```swift
class Person { var name = "" }

func greet(_ p: Person) {
    print(p.name)
}
```

위 코드의 canonical SIL은 다음과 같은 모양으로 나옵니다(단순화).

```
sil hidden @$s4main5greetyyAA6PersonCF : $@convention(thin) (@guaranteed Person) -> () {
bb0(%0 : $Person):
  debug_value %0 : $Person, let, name "p", argno 1
  // p.name 읽기
  %1 = ref_element_addr %0 : $Person, #Person.name
  %2 = begin_access [read] [dynamic] %1 : $*String
  %3 = load [copy] %2 : $*String      // String 복사 (COW이므로 버퍼 retain)
  end_access %2 : $*String
  // print 호출 (생략) ...
  release_value %3 : $String           // 복사한 String 해제
  %r = tuple ()
  return %r : $()
}
```

여기서 `@guaranteed`는 "이 함수는 인자의 카운트를 책임지지 않는다" 는 호출 규약을 의미합니다. 그래서 함수 진입과 탈출에 retain/release가 들어가지 않습니다. 반대로 `@owned`라면 함수가 인자를 소비할 책임을 지며, 함수 내부에서 release를 책임지게 됩니다. 이 규약 차이만 알아도 ARC 트래픽의 절반이 설명됩니다.

### 3. 디스패치를 분간하는 법

```
정적 호출 (가장 빠름):
  %fn = function_ref @foo : $@convention(thin) (Int) -> Int
  %r = apply %fn(%0) : $@convention(thin) (Int) -> Int

vtable 호출 (클래스 인스턴스 메서드):
  %fn = class_method %obj : $Animal, #Animal.speak : (Animal) -> () -> ()
  %r = apply %fn(%obj) : $@convention(method) (@guaranteed Animal) -> ()

witness table 호출 (프로토콜 디스패치):
  %fn = witness_method $T, #Drawable.draw : <Self where Self : Drawable> (Self) -> () -> ()
  %r = apply %fn<T>(%obj) : $@convention(witness_method: Drawable) ...

Objective-C 메시지:
  %fn = objc_method %obj : $UIView, #UIView.setNeedsDisplay!1.foreign
  %r = apply %fn(%obj) : ...
```

`apply` 자체가 디스패치 종류를 말해주지 않습니다. 그 **직전에 어떤 인스트럭션으로 함수를 얻었는가**가 디스패치 종류를 결정합니다. 그래서 SIL을 분석할 때는 `apply` 한 줄만 보지 말고 바로 위 줄까지 함께 봐야 합니다.

### 4. ARC가 어디에 들어가는지 — 4가지 규칙

컴파일러가 retain/release를 삽입하는 규칙은 단순합니다.

1. **함수 진입**: `@owned` 인자라면 retain이 이미 호출 측에서 발생했고 함수는 그 인자를 소비할 권리/책임을 갖습니다. `@guaranteed` 인자라면 호출 측이 카운트를 유지하므로 함수 본문에서 별도 retain 없이 사용할 수 있습니다.
2. **대입 및 인자 전달**: 변수에 참조가 새로 대입되면, 이전 값에 대한 release와 새 값에 대한 retain이 한 쌍으로 들어갑니다. 함수 호출에서 `@owned` 파라미터로 넘기면 retain이, `@guaranteed`로 넘기면 retain이 보통 생략됩니다.
3. **저장 프로퍼티 로드**: 클래스의 참조 프로퍼티를 읽으면, 그 시점에서 사용할 수 있도록 retain이 들어가고, 사용 끝에 release가 들어갑니다. `load [copy]`가 이 의미를 인스트럭션 한 줄에 압축한 표현입니다.
4. **스코프 종료**: 지역 변수의 스코프가 끝나면 그 변수가 보유하던 참조에 대한 release가 들어갑니다.

이 네 규칙을 머리에 넣어두면 어떤 SIL을 봐도 retain/release의 위치를 추론할 수 있습니다.

---

## 💻 실험으로 확인하기

### 실험 1: 가장 단순한 함수의 SIL

먼저 진짜 단순한 예제부터 시작합니다.

```swift
// demo01.swift
func add(_ a: Int, _ b: Int) -> Int {
    return a + b
}
```

```bash
swiftc -emit-sil demo01.swift | swift demangle | less
```

핵심 함수만 추리면 다음과 같은 모양이 나옵니다.

```
sil hidden @$s6demo013addyS2i_SitF : $@convention(thin) (Int, Int) -> Int {
bb0(%0 : $Int, %1 : $Int):
  %2 = struct_extract %0 : $Int, #Int._value
  %3 = struct_extract %1 : $Int, #Int._value
  %4 = integer_literal $Builtin.Int1, -1
  %5 = builtin "sadd_with_overflow_Int64"(%2, %3, %4) : $(Builtin.Int64, Builtin.Int1)
  %6 = tuple_extract %5, 0
  %7 = tuple_extract %5, 1
  cond_fail %7, "arithmetic overflow"
  %8 = struct $Int (%6 : $Builtin.Int64)
  return %8 : $Int
}
```

`Int`가 사실은 `Builtin.Int64`를 감싼 struct이고, `+` 연산이 오버플로 검사 빌트인을 통해 표현되는 것이 그대로 보입니다. retain/release는 한 줄도 없습니다 — `Int`가 값 타입이고 안에 참조가 없기 때문입니다.

### 실험 2: 클래스 사용으로 ARC가 등장

```swift
// demo02.swift
class Node {
    var value = 0
}

func use(_ n: Node) -> Int {
    return n.value
}

func make() -> Int {
    let n = Node()
    return use(n)
}
```

```bash
swiftc -emit-sil demo02.swift | swift demangle | grep -A 30 'make()'
```

`make`의 SIL을 보면 다음과 같은 흐름이 나타납니다.

```
sil hidden @$s6demo024makeSiyF : $@convention(thin) () -> Int {
bb0:
  %0 = alloc_ref $Node                              // 힙에 Node 할당 (카운트 1)
  ...
  %fn = function_ref @$s6demo023useySiAA4NodeCF
  %r = apply %fn(%0) : $@convention(thin) (@guaranteed Node) -> Int
  strong_release %0 : $Node                         // 카운트 -1 → 0 → deinit
  return %r : $Int
}
```

`@guaranteed`로 `use`에 넘어가므로 호출 직전에 retain이 들어가지 않습니다. 호출이 끝난 뒤 지역 변수 `n`의 스코프가 종료되며 `strong_release`가 한 번 들어갑니다. ARC가 GC와 다르다는 말의 의미가 이 한 줄로 드러납니다 — **해제 시점이 컴파일 타임에 결정**되어 코드 안에 명령으로 박혀 있습니다.

### 실험 3: 프로토콜 디스패치를 SIL로 확인

```swift
// demo03.swift
protocol Drawable { func draw() }

struct Circle: Drawable { func draw() {} }

func render(_ d: any Drawable) {
    d.draw()
}

func renderGeneric<T: Drawable>(_ d: T) {
    d.draw()
}

render(Circle())
renderGeneric(Circle())
```

```bash
swiftc -emit-sil demo03.swift | swift demangle | grep -E 'witness_method|class_method|function_ref' | head -20
```

`render`(existential)의 본문에는 `witness_method $@opened ... Drawable, #Drawable.draw`가 나타나며, 그 결과를 `apply`합니다. 반면 `renderGeneric`은 단형화되지 않은 형태에서도 witness_method가 사용되지만, `-O`를 켜는 순간 `Circle`에 특수화되어 `function_ref`로 직접 호출되도록 바뀝니다. 두 디스패치의 차이가 인스트럭션 한 줄로 보입니다.

### 실험 4: -Onone과 -O의 SIL을 나란히 비교

```bash
swiftc -emit-sil -Onone demo03.swift | swift demangle > sil_debug.txt
swiftc -emit-sil -O     demo03.swift | swift demangle > sil_optimized.txt

# 라인 수 비교
wc -l sil_*.txt

# 디스패치 인스트럭션 개수 비교
grep -c witness_method sil_debug.txt
grep -c witness_method sil_optimized.txt
```

`-O` 쪽에서 witness_method가 사라지고 `function_ref`로 대체되는 함수가 보이면, 그 함수는 특수화로 정적 디스패치로 풀린 것입니다.

---

## 📊 측정

```
demo03.swift의 SIL 라인 수 (Swift 6.x 기준 대략적 값):

  -Onone : 약 480 라인
  -O     : 약 220 라인 (이후 인라인까지 끝나면 더 줄어듦)

retain/release 개수 (간단한 클래스 사용 예제):

  -Onone : strong_retain 4회, strong_release 6회
  -O     : 0~1회 (대부분 페어가 제거됨)

witness_method 횟수 (any vs some 비교):

  any Drawable        : witness_method 1회 + apply 1회 (디스패치 비용 있음)
  some Drawable       : -Onone에서는 witness_method, -O에서는 function_ref
  <T: Drawable>(T)    : -Onone에서는 witness_method, -O에서는 특수화로 function_ref

핵심 관찰:
  -Onone SIL은 "결정"을 보여준다 — 어떤 ARC와 디스패치가 의도되었는가
  -O SIL은 "현실"을 보여준다 — 무엇이 살아남고 무엇이 사라졌는가
  두 SIL의 diff가 곧 컴파일러 최적화의 효과
```

---

## 🤔 트레이드오프

SIL을 읽는 능력을 키우는 데에는 명확한 비용이 있습니다. SIL 자체가 복잡하고, 컴파일러 버전에 따라 표기가 미묘하게 바뀌며, 큰 프로젝트의 SIL은 수만 줄이라 사람이 직접 읽기 어렵습니다. 그래서 다음 같은 트레이드오프가 생깁니다.

```
SIL을 읽는 것 vs 다른 도구

  SIL을 읽는다:
    ✅ ARC와 디스패치가 어디서 일어났는지 정확하게 식별 가능
    ✅ 컴파일러의 결정을 가장 솔직하게 보여줌
    ✅ Linux Swift 환경에서도 동일하게 동작
    ❌ 학습 곡선이 가파름
    ❌ 큰 함수의 SIL은 수백 줄
    ❌ "왜 느린가"의 답이 SIL이 아니라 캐시·메모리에 있을 때는 도움이 안 됨

  Instruments를 본다:
    ✅ 실측 — 진짜 시간이 어디로 가는지 보임
    ✅ 메모리 추적과 누수 검출은 SIL로 불가능
    ❌ "왜" 라는 질문에는 답하지 못함 (어떤 디스패치인지 모름)

  어셈블리를 본다:
    ✅ 캐시·명령어 수준의 최종 모양 확인
    ❌ ARC와 디스패치 의미가 사라져 있어 추적 어려움

언제 무엇을 보는가:
  "왜 retain이 여기서 일어나는가" → SIL
  "왜 이 함수가 느린가"           → Instruments → 그다음 SIL로 원인 추적
  "왜 이 분기 예측이 실패하는가"   → 어셈블리 + PMU
```

SIL을 읽는 능력은 다른 도구가 답해주지 못하는 질문, 즉 "**컴파일러가 어떤 결정을 내렸는가**"에 정확하게 답하는 능력입니다. 그래서 Chapter 7의 다른 모든 도구와 결합되어야 진가가 나타납니다.

---

## 📌 핵심 정리

SIL은 LLVM IR의 다른 이름이 아니라, Swift 의미를 그대로 들고 있는 별도의 중간 언어입니다. Raw SIL은 진단 패스의 캔버스이고, 우리가 보통 마주치는 canonical SIL은 ARC가 이미 삽입된 상태이며, `-O`로 빌드한 SIL은 인라인과 ARC 제거 같은 선택적 최적화 패스를 통과한 결과입니다.

함수 본문은 SSA 기반의 베이직 블록으로 구성되며, 메모리, ARC, 디스패치 세 부류의 인스트럭션이 거의 모든 의미를 표현합니다. `apply` 한 줄만 보는 것이 아니라 그 직전의 `function_ref`/`class_method`/`witness_method`까지 함께 읽어야 디스패치 종류를 판별할 수 있고, ARC는 함수 진입 호출 규약(`@guaranteed`/`@owned`)과 스코프 종료 시점을 함께 봐야 위치를 이해할 수 있습니다.

`-Onone`과 `-O`의 SIL을 나란히 두고 비교하는 습관이 가장 강력한 학습법입니다. 한쪽은 "원래 의도된 결정"을, 다른 쪽은 "실제로 살아남은 명령"을 보여주며, 그 차이가 컴파일러 최적화의 본질이기 때문입니다. 다음 문서에서는 이 차이가 정확히 어떤 패스들에 의해 만들어지는지를 추적합니다.

---

## 🤔 생각해볼 문제

**Q1.** `let x = SomeClass()`라는 한 줄이 canonical SIL에서 정확히 어떤 인스트럭션 시퀀스로 나타나는가? `alloc_ref`와 `strong_release`가 각각 어디에 위치해야 하는가?

**Q2.** SIL에서 `apply` 직전에 `function_ref`가 보이지만, 원래 코드는 프로토콜 메서드를 호출하고 있었다. 이것은 컴파일러가 어떤 결정을 내렸음을 의미하는가? 어떤 조건이 충족되어야 이런 변환이 가능한가?

**Q3.** `swiftc -emit-sil`과 `swiftc -emit-sil -Onone`은 같은 결과를 주는가? 아니면 미묘하게 다른가? 왜인가?

> 💡 **해설**
>
> **Q1.** `let x = SomeClass()`는 canonical SIL에서 보통 `%x = alloc_ref $SomeClass` 한 줄로 시작합니다. `alloc_ref`는 힙에 인스턴스를 할당하면서 카운트를 1로 초기화한 상태로 결과를 돌려주므로, 별도의 `strong_retain`은 필요하지 않습니다. 이어서 `init` 호출이 `function_ref` + `apply` 형태로 들어가며, 이때도 새로 만들어진 인스턴스 자체에 대한 retain은 없습니다. 변수 `x`의 스코프가 끝나는 지점(보통 함수 종료 직전 또는 마지막 사용 이후)에 `strong_release %x : $SomeClass`가 한 번 들어가 카운트가 0이 되며 `deinit`가 실행됩니다. 만약 `x`를 도중에 다른 변수에 대입하거나 함수 인자로 넘기는 일이 있다면 그 사이에 retain이 추가로 끼어 들어가지만, 단순한 "할당만 하고 끝"의 경우에는 release 한 줄로 끝납니다.
>
> **Q2.** 원래 프로토콜 메서드 호출은 SIL 수준에서 `witness_method` 다음 `apply`로 표현되어야 합니다. 그런데 결과 SIL에 `function_ref` + `apply`만 보인다면, 컴파일러가 **호출 지점에서 구체 타입을 확정해 정적 디스패치로 풀었음**을 의미합니다. 이런 변환이 가능하려면 두 가지 조건 중 하나가 충족되어야 합니다. 첫째는 `some Protocol`처럼 컴파일러가 정적으로 타입을 알 수 있는 형태이거나, 제네릭 함수가 단형화된 경우입니다. 둘째는 `any Protocol`이라도 인라인 등으로 호출 지점에 구체 타입이 흘러들어와 컴파일러가 정확한 conformance를 알 수 있는 경우입니다. 즉, `function_ref`로 풀린 것은 컴파일러가 "이 호출은 동적 디스패치가 필요 없다"고 확신한 결과이며, 이는 zero-cost 추상화의 증거입니다.
>
> **Q3.** 정확히 같지 않습니다. `swiftc -emit-sil`은 기본 최적화 수준(보통 `-Onone`)을 적용하지만, `-emit-sil`이 출력하는 SIL의 단계가 컴파일러 버전에 따라 약간 다를 수 있습니다. 가장 안전한 비교 방법은 항상 명시적으로 `-Onone`을 지정하는 것입니다. 또 하나의 차이는 디버그 정보입니다. `-Onone`은 디버그 정보를 풍부하게 보존해 `debug_value`, `debug_value_addr` 같은 인스트럭션이 많이 나오는 반면, 일부 옵션 조합에서는 이런 정보가 줄어들 수 있습니다. 학습 목적으로 SIL을 읽을 때는 `-Onone`을 명시해서 "최적화가 정말로 꺼진 상태"의 SIL을 보고, 비교 대상으로 `-O`를 따로 빌드해 둘을 diff 하는 것이 가장 명확한 워크플로우입니다.

---

<div align="center">

**[다음: 최적화 ➡️](./02-optimization.md)**

</div>
