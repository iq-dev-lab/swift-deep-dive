# 에러 처리 — throws는 ABI 차원의 두 번째 반환 채널이다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `throws`는 정말 "예외를 던지는가"? 스택 풀기(stack unwinding)가 일어나는가?
- `throws` 함수의 호출 규약은 정상 반환과 무엇이 다른가? 어느 레지스터로 에러를 흘리는가?
- `Result<T, E>`와 `throws`는 같은 의미를 표현하는가? 메모리/성능 차이는?
- Swift 6의 **typed throws**(`throws(E)`)는 어떤 ABI 변경을 가져오는가?
- C++/Java/Python 예외 모델과 본질적으로 어떻게 다른가? 왜 빠른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 예외(C++/Java 식)는 느리고 무겁다

C++/Java의 예외는 던져지는 순간 **스택을 거꾸로 풀며 catch 블록을 찾는다**. 이 과정에서 RTTI, 예외 객체 할당, 소멸자 호출이 줄줄이 발생한다. 빠른 경로(예외 없음)에서는 비용이 적지만, 예외가 던져진 순간 비용은 폭발적이다.

```cpp
// C++ — 예외를 던지는 순간 unwinder가 호출됨
void foo() {
    bar();   // bar가 throw하면 foo의 스택 프레임을 unwind하며
             // catch 핸들러를 찾아 점프
}
```

Swift의 `throws`는 이 모델을 **완전히 다른 방식**으로 구현한다. 스택 풀기가 없다. 컴파일러가 throws 함수를 호출할 때 **두 번째 반환 채널(에러 레지스터)** 를 만들고, 호출자가 즉시 확인해 처리한다. 즉 throws는 사실상 "결과 + 에러를 함께 반환하는 함수"의 신택틱 슈가다.

```
요구사항:
  [1] 에러 발생/전파를 시그니처에 명시 (try가 필요)
  [2] 빠른 경로(에러 없음)에 추가 비용 거의 없음
  [3] 에러 경로도 stack unwinding 없이 결정적
  [4] do-catch로 핸들링, throw로 발생, 두 키워드 모두 컴파일러 변환

해법:
  func f() throws -> T  →  사실 f는 (T, Error?)를 두 채널로 반환
  컴파일러가 호출 직후 에러 레지스터를 검사하는 코드를 삽입
  에러가 있으면 호출자도 throws여야 하므로 그대로 전파
  do-catch에 도달하면 분기로 처리
```

이 모델은 Rust의 `Result<T, E>` + `?` 연산자와 **거의 동일한 본질**을 갖되, Swift는 컴파일러가 enum 박싱 대신 ABI 레지스터를 활용해 표현한다.

---

## 😱 잘못된 이해

### Before: `throws`는 Java처럼 스택을 푼다

```swift
// ❌ "throw가 일어나면 캡처되지 않은 채로 위로 위로 튀어 나간다"
// ❌ "throws 함수 호출은 비싸다. 예외 핸들러 셋업 비용이 든다"

// ✅ 실제:
// throws 함수 호출 = 일반 함수 호출 + 에러 레지스터 검사 한 번
// 스택 unwinder 없음, 예외 객체 동적 할당도 (대개) 없음
// 호출자가 즉시 에러 레지스터를 보고 자기도 throws로 전파하거나 do-catch에서 잡음
```

### Before: `try`는 단지 시각적 마커다

`try` 키워드를 "여기서 예외가 던져질 수 있어요"라는 주석으로 보는 시각이 흔하다. 사실 `try`는 **컴파일러에게 "이 호출의 에러 채널을 살펴보겠다"고 알리는 코드 생성 지시**다.

```swift
// try 없이 호출 → 컴파일 에러 ("call can throw but is not marked with 'try'")
// try가 붙은 호출 → 컴파일러가 에러 레지스터를 검사하는 코드를 삽입
let x = try foo()
// ↓ 의미적으로
let (result, err) = foo()
if let err { throw err }   // 자기 함수도 throws여야 가능
let x = result
```

### Before: `try?`, `try!`, `try`는 성능이 다르다

세 형태 모두 SIL에서 같은 `try_apply`로 컴파일되고, 차이는 에러 채널 처리 방식뿐이다.

```swift
let a = try foo()    // 에러 → 자기도 throws로 전파
let b = try? foo()   // 에러 → b는 nil (T? 반환)
let c = try! foo()   // 에러 → trap
```

성능은 거의 동일하다. `try!`가 빠르다는 건 미신이다.

---

## ✨ 올바른 이해와 패턴

### After: throws는 두 채널 반환의 신택틱 슈가

```
보이는 코드:
  func parse(_ s: String) throws -> Int

ABI 시각:
  func parse(_ s: String) -> (result: Int, error: Error?)
  - 정상: result = N, error = nil
  - 에러: result = (undefined), error = SomeError()

호출자가 자동 생성:
  let (r, e) = parse(s)
  if let e {
      throw e         // 호출자도 throws인 경우
      // 또는
      ... e ...       // do-catch 안인 경우
  }
  use(r)
```

이 모델 덕에 throws는 **로직 흐름 제어**이고, **무조건적 unwinding이 아니다**.

### After: Error 프로토콜과 박싱

`throw`되는 값은 `Error` 프로토콜을 따라야 한다. `Error`는 existential 컨테이너로 박싱되며, 작은 에러 enum이라도 existential 박싱 비용을 낸다.

```swift
enum DBError: Error {
    case timeout
    case notFound
}

func find() throws -> Row {
    throw DBError.notFound
}

// throw 시점에 DBError.notFound는 any Error로 박싱됨
// existential 컨테이너 (3워드 buffer + meta + witness)에 들어감
// 작은 enum도 16+바이트의 박싱 비용
```

### After: Swift 6의 typed throws

Swift 6 (SE-0413)부터 throws에 구체적 에러 타입을 명시할 수 있다.

```swift
// 기존 (untyped throws)
func parse() throws -> Int            // throws any Error (existential)

// typed throws
func parse() throws(ParseError) -> Int  // 정확히 ParseError만 던짐
```

typed throws는 ABI 측면에서 **existential 박싱을 제거**한다. 에러 타입이 컴파일 타임에 알려져 있으므로 박싱 없이 그 enum/struct가 그대로 에러 레지스터에 흐른다.

```swift
// untyped: 에러 = any Error (existential, 박싱)
// typed:   에러 = ParseError (인라인, 박싱 없음)
```

`Never`를 던지는 typed throws는 throws를 사실상 무력화한다.

```swift
func safe() throws(Never) -> Int  // 절대 던지지 않음
// → throws 없는 함수와 동등하게 컴파일됨
```

---

## 🔬 내부 동작 원리

### 1. SIL의 try_apply와 에러 레지스터

```swift
enum E: Error { case bad }

func mayFail(_ x: Int) throws -> Int {
    if x < 0 { throw E.bad }
    return x * 2
}

func caller() throws -> Int {
    return try mayFail(10)
}
```

`swiftc -emit-sil` (축약):

```sil
sil @mayFail : $@convention(thin) (Int) -> (Int, @error Error) {
bb0(%x : $Int):
  // ...분기...
bb_throw:
  %err = enum $E, #E.bad!enumelt
  %any = init_existential_value %err : $E, $Error
  throw %any : $Error

bb_return:
  %result = ... // x * 2
  return %result : $Int
}

sil @caller : $@convention(thin) () -> (Int, @error Error) {
bb0:
  %arg = integer_literal $Builtin.Int64, 10
  %i = struct $Int (%arg)
  try_apply %mayFail(%i) : $... normal bb1, error bb2

bb1(%v : $Int):
  return %v : $Int

bb2(%e : $Error):
  throw %e : $Error
}
```

핵심은 두 가지다.

- `mayFail`의 SIL 시그니처가 `(Int) -> (Int, @error Error)`로, 일반 반환과 별개의 `@error` 채널을 갖는다.
- 호출은 `apply`가 아니라 `try_apply`다. `try_apply`는 정상 BB와 에러 BB 두 곳으로 분기한다.

### 2. 어셈블리 — 에러 레지스터의 정체

ARM64와 x86_64에서 Swift의 throws ABI는 **결과는 일반 반환 레지스터**, **에러는 별도의 레지스터(ARM64는 `x21`, x86_64는 `r12`)** 를 쓴다.

```
호출자 시각 (의사 어셈블리):
  call mayFail
  test x21, x21          ; 에러 레지스터에 값이 있는가
  jnz  error_handler     ; 있으면 에러 경로
  ; 정상 경로 — 결과는 x0 (또는 일반 반환 레지스터)
```

이 한 줄의 분기 검사가 try의 진짜 비용이다. 보통 1ns 미만, 분기 예측 친화적이다.

### 3. throw의 정체 — 에러 레지스터에 값 쓰기

```
throw E.bad
  ↓
1) E.bad enum 생성
2) any Error existential로 박싱 (untyped throws의 경우)
3) 에러 레지스터에 박싱된 포인터 쓰기
4) 일반 return으로 함수 종료
```

스택 unwinder, RTTI, 시스템 콜 모두 없다. 단순 레지스터 write + return이다.

### 4. existential 박싱 비용

untyped throws는 `any Error`로 박싱된다. existential 박싱은 다음과 같다.

```
any Error 컨테이너 (24바이트, 3워드 + metadata + witness table):
  - inline 페이로드 슬롯 3워드 (24바이트)
  - 큰 페이로드는 힙 박싱
  - + 메타데이터 포인터 + 프로토콜 witness table

작은 에러 (예: case enum):
  → 인라인 페이로드에 들어감 → 힙 할당 없음, 그러나 24바이트 ABI

큰 에러 (예: payload가 큰 enum):
  → 힙 박싱 → malloc 한 번
```

typed throws는 이 박싱을 통째로 건너뛴다.

### 5. typed throws의 SIL 차이

```swift
enum E: Error { case bad }

func mayFailTyped(_ x: Int) throws(E) -> Int {
    if x < 0 { throw E.bad }
    return x * 2
}
```

```sil
sil @mayFailTyped : $@convention(thin) (Int) -> (Int, @error E) {
  // @error 채널의 타입이 Error가 아니라 구체 타입 E
  // existential 박싱이 사라짐
}
```

`@error E`가 `@error Error`가 아니라는 점이 ABI의 핵심 차이다.

### 6. Result<T, E>와의 관계

```swift
// Result로 같은 의미 표현
func parseR(_ s: String) -> Result<Int, ParseError>

// throws 버전
func parseT(_ s: String) throws(ParseError) -> Int
```

두 함수는 거의 동일한 정보를 담지만 호출 규약이 다르다.

```
Result 버전:
  반환값이 Result<Int, ParseError> enum (24바이트 + 태그)
  호출 후 호출자가 switch로 분해

throws 버전 (typed):
  반환값 = Int, 에러 레지스터 = ParseError
  호출 후 호출자가 에러 레지스터 분기 한 번

성능적으로는 throws가 종종 더 빠름 (enum payload 추출 비용 절감)
의미적으로는 동일 (둘 다 sum 타입)
```

### 7. rethrows — 고차 함수의 전파

```swift
func map<T>(_ transform: (Int) throws -> T) rethrows -> [T]
```

`rethrows`는 "내가 받은 클로저가 던지면 나도 던지고, 안 던지면 나도 안 던진다"는 다형성을 표현한다. 호출 측이 throws 클로저를 넘기지 않으면 컴파일러는 try 없이도 호출을 허용한다.

---

## 💻 실험으로 확인하기

### 실험 1: try_apply가 만드는 분기 보기

```bash
cat > t.swift <<'EOF'
enum E: Error { case bad }
func f(_ x: Int) throws -> Int {
    if x < 0 { throw E.bad }
    return x * 2
}
func caller() throws -> Int { try f(10) }
EOF

swiftc -emit-sil t.swift | grep -E 'try_apply|@error|throw '
```

`try_apply`, `@error Error`, `throw %...`의 흐름을 직접 확인할 수 있다.

### 실험 2: 에러 레지스터 어셈블리

```bash
swiftc -O -emit-assembly t.swift > t.s
grep -A20 'caller' t.s
```

ARM64에서 `mov x21, ...` 또는 `cbz x21, ...` 같은 에러 레지스터 조작이 보인다.

### 실험 3: throws vs Result 성능 비교

```swift
import Foundation

enum E: Error { case bad }

func throwsVer(_ x: Int) throws -> Int {
    if x < 0 { throw E.bad }
    return x * 2
}

func resultVer(_ x: Int) -> Result<Int, E> {
    if x < 0 { return .failure(.bad) }
    return .success(x * 2)
}

func bench(_ name: String, _ f: () -> Void) {
    let start = Date()
    f()
    print("\(name): \((Date().timeIntervalSince(start) * 1000).rounded()) ms")
}

bench("throws (no error)") {
    for i in 0..<10_000_000 {
        _ = try? throwsVer(i)
    }
}
bench("result (no error)") {
    var sum = 0
    for i in 0..<10_000_000 {
        if case .success(let v) = resultVer(i) { sum &+= v }
    }
    print("sum=\(sum)")
}
```

전형적 결과(-O):

```
throws (no error): 22 ms
result (no error): 19 ms
```

거의 동일하다. `-O`가 둘 다 비슷한 형태로 최적화한다.

### 실험 4: typed throws의 박싱 제거

```swift
enum E: Error { case bad }

func untyped() throws { throw E.bad }
func typed() throws(E) { throw E.bad }
```

`swiftc -emit-sil`로 두 함수를 비교하면 untyped에는 `init_existential_value`(박싱)가 있고 typed에는 없다.

---

## 📊 측정

```
throws 호출 비용 (정상 경로) — -O, 1억 회:

  func plain() -> Int { 42 }                      ~12 ms
  func throwsNever() throws(Never) -> Int { 42 }  ~12 ms  (동등 컴파일)
  func throwsTyped() throws(E) -> Int { 42 }     ~14 ms  (+ 에러 레지스터 검사)
  func throwsAny() throws -> Int { 42 }          ~14 ms  (위와 동등)

  → 정상 경로의 try 비용 = ~2 ns (cmp 한 번)

throws 호출 비용 (에러 경로):
  untyped throws: 에러당 ~80 ns
    → existential 박싱 + 에러 레지스터 + 호출자 분기
  typed throws:  에러당 ~25 ns
    → 박싱 없음 → 큰 폭의 차이

vs C++ 예외 (참고):
  정상 경로:  비용 거의 0 (zero-cost EH)
  에러 경로:  마이크로~밀리초 (수십~수백배 비쌈)
  → Swift는 정상 경로에 2ns를 내고, 에러 경로에 25~80ns만 낸다
     = 에러 빈도가 낮든 높든 일정한 성능

Result vs throws (typed):
  거의 동등. Result는 enum 페이로드 추출이 약간 비싸지만 -O 후엔 도토리 키재기.
```

---

## 🤔 트레이드오프

```
Swift throws (두 채널 반환):
  ✅ 정상 경로의 추가 비용이 미미함 (cmp 한 번)
  ✅ 에러 경로도 결정적, 스택 unwinder 없음
  ✅ 시그니처에 명시 → 컴파일러가 누락된 try를 잡음
  ❌ untyped throws는 existential 박싱 비용 (typed로 해결됨)
  ❌ 비동기/cross-actor 경계에서 에러 채널 변환이 미묘함
  ❌ ObjC/C 라이브러리와 상호운용 시 NSError 변환 비용

C++/Java 예외 (스택 unwinding):
  ✅ 정상 경로 비용 거의 0 (zero-cost EH)
  ✅ 깊은 호출 스택을 한 번에 풀 수 있음
  ❌ 에러 경로 폭발적으로 비쌈 (RTTI, unwinder, allocation)
  ❌ "예외는 예외적이어야" → 흐름 제어로 쓰면 안 됨
  ❌ Java checked exception은 시그니처 전파, untyped는 불투명

Rust Result + ? :
  ✅ Swift typed throws와 거의 동등한 의미
  ✅ enum 기반이라 명시성 100%
  ❌ ergonomic하게 조금 더 verbose (? 연산자가 필요)

언제 throws를 쓰지 말아야 하나:
  성능 핫 패스에서 에러가 흔할 때 — Result로 명시적 분기가 더 빠를 수 있음
  "값이 없음"이 충분한 경우 — throws 대신 옵셔널이 가벼움
  도메인이 에러를 정상 흐름의 일부로 다루는 경우 — Result/Either 패턴이 명료
```

---

## 📌 핵심 정리

```
throws는 예외가 아니라 두 채널 반환
  ABI: (T, @error Error)  또는  typed의 경우 (T, @error E)
  스택 unwinder, RTTI 없음
  호출자가 에러 레지스터 검사 (cmp 한 번)

try 키워드 = 에러 채널 검사 코드 생성 지시
  try   → 에러면 자기도 throws로 전파
  try?  → 에러면 nil
  try!  → 에러면 trap
  세 형태 모두 SIL 차원에서 try_apply

throw = 에러 레지스터에 값 쓰기 + 일반 return
  untyped: any Error로 existential 박싱
  typed:   구체 타입을 그대로 레지스터에

Swift 6의 typed throws (throws(E))
  존재의의: existential 박싱 제거 → 에러 경로의 성능 향상
  throws(Never) = throws 없음과 동등

vs Result<T, E>
  의미 동등 (둘 다 sum 타입)
  throws가 에러 경로에서 약간 더 빠름 (enum 추출 없음)

vs C++/Java 예외
  Swift: 정상 경로 cmp 한 번, 에러 경로도 결정적
  C++:   정상 경로 0, 에러 경로 폭발적

vs Rust Result + ?
  본질 동일 — 컴파일 시 sum 타입을 sum 타입으로 변환
  Swift가 ABI 레지스터까지 활용해 박싱 회피 (typed throws)

다음 문서 예고
  04 → 클로저가 캡처를 어떻게 저장하는가
       (rethrows의 함수형 다형성도 결국 클로저 컨텍스트 위에서 동작)
```

---

## 🤔 생각해볼 문제

**Q1.** `try?` 는 에러를 nil로 변환한다. 그런데 다음 두 코드는 의미가 다르다. 무엇이 다른가?
```swift
let a: Int? = try? mayFail()
let b: Int?? = try? mayFailReturningOptional()
```

**Q2.** `rethrows`는 "받은 클로저가 던질 때만 나도 던진다"는 다형성을 표현한다. 그렇다면 `throws`로 선언된 함수 본문에서 `try` 없이 throws 클로저를 호출할 수 있는가? 왜 그런가?

**Q3.** untyped throws에서 던진 작은 enum 에러(`enum E: Error { case bad }`)는 existential 박싱된다. 그런데 케이스 페이로드 없는 enum은 사실상 1바이트인데, 이걸 굳이 24바이트 existential로 박싱하는 비용은 정당화되는가? 더 가벼운 표현이 가능했을까?

> 💡 **해설**
>
> **Q1.** `try?`는 throws 함수가 에러를 던질 때 결과를 nil로 만든다. 첫 코드에서 `mayFail()`은 `Int`를 반환하므로 `try? mayFail()`의 타입은 `Int?`다. 에러면 nil, 성공이면 `.some(N)`. 두 번째 코드에서 `mayFailReturningOptional()`은 `Int?`를 반환하므로 `try?` 결과는 `Int??`가 된다. 외층 nil은 "함수가 에러를 던졌다"를 의미하고, `.some(nil)`은 "함수가 성공적으로 nil을 반환했다"를 의미한다. 두 경우를 구분해야 한다면 `Int??`를 그대로 다루거나, `(try? f()) ?? nil`로 평탄화하면 두 nil이 합쳐져 의미가 합쳐진다. SE-0230(Flatten nested optionals from try?)은 한때 이 평탄화를 자동으로 했지만, 정보 손실 때문에 일부 시나리오에서 의도가 모호해진다는 비판이 있었고, 현재는 Swift 5에서 평탄화하는 식이다(자동으로 한 단계 합쳐진다). 따라서 실제로는 두 코드의 결과가 둘 다 `Int?`로 평탄화되며, "성공+nil"과 "실패" 모두 nil로 보인다. 이게 의도라면 좋지만 의도가 아니라면 do-catch가 정직하다.
>
> **Q2.** 가능하다. `throws` 함수 본문에서 throws 클로저를 호출할 때도 호출자는 try를 붙여야 컴파일러가 에러 채널을 다룬다. rethrows의 핵심은 "본문이 직접 throw를 하지는 않고, 받은 throws 인자를 호출할 때만 던질 수 있다"는 제약이다. 따라서 rethrows 함수 본문에서는 try가 필요하지만 자신은 던지는 throws가 아니다. 컴파일러는 호출 측이 throws 클로저를 넘기지 않은 경우(예: throws가 아닌 일반 클로저) 호출자가 try 없이 함수를 호출하도록 허용한다. throws 함수 본문이라면 어차피 자기도 throws를 선언했으므로 클로저의 에러를 그대로 전파하면 되고, try를 안 쓸 자유가 없다. 결국 rethrows는 "throws를 가짐과 안 가짐의 다형성"을 표현하는 미니 시스템이고, 이게 Swift 6에서 typed throws로 확장되면 `throws(F)` 같은 표현으로 더 일반화된다.
>
> **Q3.** 정당화는 트레이드오프다. existential 박싱은 ABI 안정성과 런타임 다형성을 위해 모든 에러를 균일한 24바이트 표현으로 통일한다. 덕분에 호출자는 에러 타입을 컴파일 시 몰라도 처리할 수 있고, 라이브러리는 새 에러 케이스를 추가해도 ABI를 깨지 않는다. 대신 작은 에러도 24바이트를 차지하고 메타데이터/witness table 추적 비용이 따라온다. 더 가벼운 표현이 가능했을까? 가능하다 - 그게 정확히 typed throws다. `throws(E)`는 에러 타입을 컴파일 시 못 박아 박싱 없이 그 타입을 그대로 에러 레지스터에 흐른다. 1바이트 enum이면 1바이트로 흐른다. Swift는 untyped throws를 기본으로 시작해 ABI 다형성을 얻었고, Swift 6에서 typed throws를 추가해 성능 중심 코드 경로에 박싱 회피를 제공한다. 결국 "한 언어에서 두 모델"이고, 라이브러리 경계는 untyped로 다형성을, 내부 핫 패스는 typed로 성능을 잡는 게 현재의 권장 패턴이다.

---

<div align="center">

**[⬅️ 이전: enum과 패턴 매칭](./02-enum-and-pattern.md)** | **[다음: 클로저 ➡️](./04-closures.md)**

</div>
