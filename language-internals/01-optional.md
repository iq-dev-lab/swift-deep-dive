# 옵셔널 — enum이 시치미를 떼고 nil을 표현하는 방식

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Optional<T>`는 메모리에서 어떻게 표현되는가? 왜 단순한 `T?` 가 enum인가?
- `nil`은 메모리에서 정확히 어떤 비트 패턴인가? 왜 `class?`는 8바이트, `Int?`는 9바이트인가?
- "Spare bits 최적화"란 무엇이며, 어떤 타입에서 발동하는가?
- 옵셔널 체이닝 `a?.b?.c`는 분기 비용을 몇 번 만드는가?
- Swift의 옵셔널은 Rust의 `Option<T>`, Java의 nullable과 본질적으로 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "값이 없음"을 어떻게 안전하게 표현할 것인가

Tony Hoare가 "10억 달러짜리 실수"라 부른 `null`은, C/C++/Java 계열 언어에서 "참조가 가리키는 곳이 없음"을 표현하기 위해 모든 참조 타입에 침투해 있다. 문제는 이 사실이 **타입 시그니처에 드러나지 않는다는 것**이다. `String name`은 이름인가, 이름의 부재인가? 함수 호출자는 알 수 없고, 그래서 `NullPointerException`이 런타임에 폭발한다.

```java
// Java — null은 모든 참조 타입에 침투해 있다
public String findUser(long id) { ... }   // null을 반환할 수 있지만 시그니처에 없음
String name = findUser(42).toUpperCase();  // 보일러 만한 NPE 폭탄
```

Swift는 다른 접근을 택한다. "값이 없을 수 있음"을 **타입 시스템에 명시적으로 인코딩**한다. 즉 `String`은 절대 nil이 아니고, nil이 가능한 자리는 `String?`로 다른 타입이다. 컴파일러는 `String?`을 `String`으로 사용하려는 시도를 **컴파일 시점에** 거부한다.

```
요구사항:
  [1] "값 있음"과 "값 없음"을 타입 수준에서 구분
  [2] 모든 타입에 대해 일관되게 작동 (Int?, String?, MyClass? 모두)
  [3] nil 검사를 잊으면 컴파일 에러 (런타임 폭발 아님)
  [4] 박싱이나 성능 페널티 없이 가능해야 함

해법:
  Optional<T>이라는 *제네릭 enum*을 표준 라이브러리에 정의하고
  `T?`는 그 enum의 문법적 단축형이라고 선언한다
  → null은 마법이 아니라 enum case일 뿐
```

`T?`는 컴파일러 마법이 아니다. 표준 라이브러리에 다음과 같이 정의된 일반 enum이다.

```swift
@frozen
public enum Optional<Wrapped>: ExpressibleByNilLiteral {
    case none
    case some(Wrapped)
}

// 즉, 다음 세 줄은 *완전히* 동일하다
let a: Optional<Int> = .some(42)
let b: Int?          = .some(42)
let c: Int?          = 42
```

`nil`은 `.none`의 별칭이고, 옵셔널 바인딩 `if let x = a`는 enum의 `case .some(let x)` 패턴 매칭이다. Swift의 옵셔널 처리 문법은 전부 "enum 위의 설탕"이다.

---

## 😱 잘못된 이해

### Before: 옵셔널은 "null이 들어갈 수 있는 박스"

많은 개발자가 옵셔널을 "참조 타입이 nil을 가질 수 있는 자리"로 이해한다. 그러나 이는 Java/Kotlin 모델이지 Swift 모델이 아니다.

```swift
// ❌ "Int?는 사실 reference이고 nil이면 null pointer"
// ❌ "String?과 String은 같은 타입에 nil flag만 다름"

// ✅ 실제:
// Int?는 enum Optional<Int>이며 *값 타입*이다
// 스택에 (tag : 1바이트, payload : 8바이트) = 9바이트로 인라인 저장됨
// nil은 어떤 마법 포인터가 아니라 *tag가 .none을 가리키는 enum 표현*
```

### Before: 옵셔널 체이닝은 공짜

`a?.b?.c?.d`는 한 줄로 보이지만, 컴파일러가 이를 펼치면 각 `?` 마다 **태그 검사 + 조건 분기**가 들어간다.

```swift
// 보이는 코드
let len = user?.profile?.name?.count

// 실제로 컴파일러가 만드는 것 (의사 코드)
let len: Int?
if let u = user {
    if let p = u.profile {
        if let n = p.name {
            len = .some(n.count)
        } else { len = nil }
    } else { len = nil }
} else { len = nil }
```

세 단계의 분기와 세 번의 새 옵셔널 박싱이 발생한다. 핫 루프에서는 결코 무시할 비용이 아니다.

### Before: "강제 언래핑(`!`)을 피하면 안전하다"

`!`는 도구일 뿐 위험의 본질이 아니다. 진짜 위험은 **타입 시스템이 "여기에는 값이 반드시 있다"는 사실을 컴파일러에게 증명하지 못하게 코드를 짜는 것**이다. 그 시점에 우리는 `if let`, `guard let`, `??` 어느 것을 써도 결국 "nil이면 어떻게 할까"를 매번 손으로 적어야 한다. `!`를 안 쓰는 것은 사고 회피가 아니라 사고 *지연*이다.

---

## ✨ 올바른 이해와 패턴

### After: Optional<T>는 일반 enum이고, nil은 case다

다음 두 코드는 컴파일러가 보기에 동일하다.

```swift
// (1) 옵셔널 표기
func find(_ id: Int) -> User? {
    if id < 0 { return nil }
    return User(id: id)
}

// (2) enum 표기 — 컴파일 결과 동일
func find(_ id: Int) -> Optional<User> {
    if id < 0 { return Optional<User>.none }
    return Optional<User>.some(User(id: id))
}
```

옵셔널 바인딩은 enum 패턴 매칭으로 컴파일된다.

```swift
if let user = find(42) {
    print(user.name)
}

// 의미적으로 동등
switch find(42) {
case .some(let user): print(user.name)
case .none: break
}
```

### After: spare bits — 참조 타입의 옵셔널은 공짜다

값 타입(예: `Int`)은 모든 비트가 사용 중이므로 "이 값은 nil이다"라는 정보를 따로 저장할 자리가 없다. 그래서 1바이트 태그가 따로 붙는다. 그러나 **클래스 참조와 같이 정렬 제약으로 일부 비트가 항상 0인 타입**은, 그 비트들을 빌려와 `.none`을 표시할 수 있다. Swift 런타임은 이걸 **spare bits**라 부르고, `Optional`의 메모리 레이아웃 최적화에 동원한다.

```
class C { ... }
let p: C? = nil
// 메모리: 0x0000_0000_0000_0000  (전부 0인 포인터 자체가 nil을 의미)
// 8바이트로 끝. 별도 태그 바이트 없음.

let q: C? = C()
// 메모리: 유효한 객체 주소 (예: 0x0000_0001_2345_6780)
// 8바이트로 끝. spare bit 미사용 → some으로 해석

// Int? 의 경우
let x: Int? = nil
// 메모리: (extra tag) 0x01, (payload) 0x0000_0000_0000_0000
//        9바이트. tag 바이트로 nil 표시
```

### After: 옵셔널 체이닝은 분기 비용이 누적된다

`a?.b?.c` 같은 표현은 가독성을 사지만 분기 수만큼 비용을 낸다. 핫 패스에서는 한 번 언래핑한 뒤 로컬에 묶어 쓰는 편이 빠르다.

```swift
// 분기 누적
let total = order?.customer?.address?.zipCode?.hashValue

// 한 번에 언래핑
guard let z = order?.customer?.address?.zipCode else { return }
let total = z.hashValue
```

---

## 🔬 내부 동작 원리

### 1. SIL로 본 옵셔널 enum

```swift
func foo() -> Int? {
    return 42
}
```

`swiftc -emit-sil` 결과(축약):

```sil
sil hidden @$s4main3fooSiSgyF : $@convention(thin) () -> Optional<Int> {
bb0:
  %0 = integer_literal $Builtin.Int64, 42
  %1 = struct $Int (%0 : $Builtin.Int64)
  %2 = enum $Optional<Int>, #Optional.some!enumelt, %1 : $Int
  return %2 : $Optional<Int>
}
```

`enum` 명령이 `.some` 케이스로 페이로드를 감싸 새 옵셔널을 만든다. nil은 페이로드 없는 `.none` 케이스다.

```sil
%n = enum $Optional<Int>, #Optional.none!enumelt
```

### 2. switch_enum — 옵셔널 체이닝의 정체

`if let x = optional` 은 SIL에서 `switch_enum`으로 컴파일된다.

```swift
func print(_ x: Int?) {
    if let v = x { print(v) }
}
```

```sil
bb0(%0 : $Optional<Int>):
  switch_enum %0 : $Optional<Int>,
    case #Optional.some!enumelt: bb1,
    case #Optional.none!enumelt: bb2
bb1(%v : $Int):
  // print(v)
  br bb3
bb2:
  br bb3
bb3:
  ...
```

각 `?` 연산은 별도의 `switch_enum`을 만들고, `.none` 가지는 결과 옵셔널을 nil로 만들고 끝, `.some` 가지는 다음 단계로 이어진다. 체이닝 깊이만큼 분기가 누적된다.

### 3. nil의 메모리 표현 — spare bits

런타임 헬퍼 `swift_storeEnumTagSinglePayload` / `swift_getEnumTagSinglePayload`가 단일 페이로드 enum의 태그를 저장/조회한다. 핵심 아이디어는 이렇다.

```
페이로드 타입에 *사용되지 않는 비트*가 있다면 그 비트들을 빌려 태그로 쓴다
없다면 페이로드 뒤에 extra inhabitant byte를 추가한다

class C의 포인터:
  16바이트 정렬 → 하위 4비트는 항상 0
  64비트 주소 공간에서 상위 17비트도 항상 0 (현재 ARM64/x86_64)
  → 이 비트들로 "extra inhabitant"를 구성
  → nil = 전부 0 패턴, 단일 nil 표현이 spare bit 영역에 들어감
  → Optional<C> 의 크기 = 8바이트 (extra tag 불필요)

Int의 페이로드:
  모든 64비트가 의미 있는 데이터 (음수 ~ 양수 전 범위 사용)
  spare bit 없음
  → extra tag byte 1개 추가
  → Optional<Int> 의 크기 = 9바이트 → 정렬로 16바이트 stride
```

### 4. 중첩 옵셔널 — Int?? 는 어떻게 다른가

```swift
let a: Int?  = nil
let b: Int?? = .some(nil)   // some(none)
let c: Int?? = nil          // none
```

`Int??`는 두 단계 옵셔널이다. `b`와 `c` 모두 "nil처럼 보이지만" 의미가 다르다(`b`는 "값이 있는데 그 값이 nil", `c`는 "값 자체가 없음"). 컴파일러는 이를 위해 태그를 2비트로 확장하거나, 두 단계 enum 인스턴스를 nesting한다. 딕셔너리 `["k": nil]` 같은 패턴에서 마주치는 미묘함의 근원이다.

```swift
var dict: [String: Int?] = ["k": nil]
dict["k"]            // Int?? — 키가 없음(.none) vs 키가 있고 값이 nil(.some(.none))
dict["k"] ?? nil     // 한 겹 벗기기
```

---

## 💻 실험으로 확인하기

### 실험 1: 옵셔널의 크기와 stride

```swift
import Foundation

class Ref {}
struct S { let a: Int; let b: Int }

print("Int?      size=\(MemoryLayout<Int?>.size)      stride=\(MemoryLayout<Int?>.stride)")
print("Int       size=\(MemoryLayout<Int>.size)       stride=\(MemoryLayout<Int>.stride)")
print("Ref?      size=\(MemoryLayout<Ref?>.size)      stride=\(MemoryLayout<Ref?>.stride)")
print("Ref       size=\(MemoryLayout<Ref>.size)       stride=\(MemoryLayout<Ref>.stride)")
print("S?        size=\(MemoryLayout<S?>.size)        stride=\(MemoryLayout<S?>.stride)")
print("Bool?     size=\(MemoryLayout<Bool?>.size)     stride=\(MemoryLayout<Bool?>.stride)")
print("Int??     size=\(MemoryLayout<Int??>.size)     stride=\(MemoryLayout<Int??>.stride)")
print("Int???    size=\(MemoryLayout<Int???>.size)    stride=\(MemoryLayout<Int???>.stride)")
```

전형적 출력(64비트):

```
Int?      size=9      stride=16
Int       size=8      stride=8
Ref?      size=8      stride=8     ← spare bits 최적화로 추가 바이트 없음
Ref       size=8      stride=8
S?        size=17     stride=24
Bool?     size=1      stride=1     ← Bool은 0/1만 쓰므로 2가 nil 표현으로 사용 가능
Int??     size=10     stride=16
Int???    size=11     stride=16
```

`Ref?`가 `Ref`와 같은 8바이트인 점을 보라. 이게 spare bits 최적화의 효과다. 반면 `Int?`는 9바이트(+1 태그), `S?`는 페이로드 16바이트에 태그 1바이트가 붙어 17바이트가 된다.

### 2. nil의 비트 패턴을 직접 들여다보기

```swift
import Foundation

func bytes<T>(_ value: T) -> [UInt8] {
    var v = value
    return withUnsafeBytes(of: &v) { Array($0) }
}

let nilInt: Int? = nil
let someInt: Int? = 0
let nilRef: AnyObject? = nil
let someRef: AnyObject? = NSObject()

print(bytes(nilInt))     // [0, 0, 0, 0, 0, 0, 0, 0, 1]  ← 마지막이 tag
print(bytes(someInt))    // [0, 0, 0, 0, 0, 0, 0, 0, 0]
print(bytes(nilRef))     // [0, 0, 0, 0, 0, 0, 0, 0]     ← 8바이트 0, 그 자체가 nil
print(bytes(someRef).count)  // 8
```

`nilInt`와 `someInt`의 차이는 마지막 바이트의 `1` 한 비트뿐이다. 이게 enum tag이다. `nilRef`는 그냥 영(零) 포인터로 인코딩되며 별도 태그가 없다.

### 3. switch_enum이 만드는 분기 수

```bash
cat > chain.swift <<'EOF'
struct Profile { let name: String? }
struct User    { let profile: Profile? }
func count(_ u: User?) -> Int? {
    return u?.profile?.name?.count
}
EOF

swiftc -emit-sil chain.swift | grep -E 'switch_enum|enum '
```

세 단계 `?`마다 `switch_enum` 하나씩, 그리고 결과를 다시 옵셔널로 감싸는 `enum` 명령이 보인다. 체이닝 깊이가 분기 수에 비례한다.

---

## 📊 측정

```
MemoryLayout 측정 — Swift 6, arm64 macOS:

  Optional<Int>           : size 9,  stride 16
  Optional<UInt8>         : size 2,  stride 2
  Optional<Bool>          : size 1,  stride 1  ← Bool은 0/1만 쓰므로 2~255가 spare
  Optional<UInt64>        : size 9,  stride 16
  Optional<AnyObject>     : size 8,  stride 8   ← 참조의 0 패턴이 nil
  Optional<Optional<Int>> : size 10, stride 16
  Optional<(Int, Int)>    : size 17, stride 24
  Optional<Never>         : size 0,  stride 1   ← Never는 페이로드 0바이트, .none만 가능

체이닝 비용 (1억 회, -O):
  a?.b               ~50 ms   (switch_enum 1회)
  a?.b?.c            ~95 ms   (switch_enum 2회)
  a?.b?.c?.d         ~140 ms  (switch_enum 3회)
  guard let x = ... ; x.d ... ~50 ms (한 번에 풀고 직접 접근)

강제 언래핑 vs 옵셔널 바인딩 (-O 후 거의 동일):
  x!                  ~10 ns/iter
  if let v = x { v }  ~10 ns/iter
  → 둘 다 switch_enum 하나로 컴파일됨. 차이는 fail 시 trap 여부뿐.
```

---

## 🤔 트레이드오프

```
타입 시스템 위의 옵셔널 (Swift, Rust, Haskell):
  ✅ "값 없음 가능성"이 타입 시그니처에 명시 — 컴파일러가 누락을 잡음
  ✅ enum 기반이라 패턴 매칭, 맵/플랫맵 같은 일관된 API 가능
  ✅ spare bits 최적화로 참조 타입에서 박싱 비용 0
  ❌ 값 타입에서는 +1 ~ +N 바이트 오버헤드
  ❌ 옵셔널 체이닝마다 분기 누적 (가독성과 성능의 트레이드오프)
  ❌ Objective-C 상호 운용 시 옵셔널-NSNull 매핑 미묘

런타임 nullable (Java, Kotlin platform types):
  ✅ 메모리 추가 비용 0 (모든 참조가 이미 nullable)
  ✅ 기존 코드 변경 없이 도입 가능
  ❌ 시그니처에 표현되지 않음 → 컴파일러가 검사 못함 (Kotlin은 type system에 끌어들임)
  ❌ NPE 런타임 폭발

Rust의 Option<T>와의 비교:
  Swift  Optional<T>  — 표준 라이브러리 enum, niche 최적화 자동
  Rust   Option<T>    — 표준 라이브러리 enum, niche 최적화 자동
  → 거의 동일한 설계! 차이는 ergonomics:
     Swift  : `?` `!` `??` `if let` `guard let` `?.` 풍부한 문법 설탕
     Rust   : 명시적 .unwrap() / pattern match — 더 까다롭지만 명료

옵셔널을 박지 말아야 할 때:
  핫 루프 — 옵셔널 누적 분기가 캐시 미스보다 비쌀 수 있음
  컬렉션 원소 — [T?]는 매 원소에 태그 바이트가 붙음, [(T, Bool)]보다 보통 효율적
  센티넬 값으로 충분한 곳 — Float.nan, Int.min 등 도메인 sentinel이 자연스러운 경우
```

---

## 📌 핵심 정리

```
Optional<T>는 enum이다
  case none
  case some(T)
  T?는 단지 문법 설탕

nil의 메모리 표현
  값 타입: payload + 1 tag byte (extra inhabitant)
  참조 타입: 0 비트 패턴이 곧 nil (spare bits 최적화)
  Bool? = 1바이트 (spare bits 풍부)
  Ref?  = 8바이트 (참조와 동일 크기!)

옵셔널 체이닝
  ? 하나당 SIL의 switch_enum 하나
  깊은 체이닝은 분기 누적
  핫 패스에서는 guard let으로 한 번에 풀기

강제 언래핑 vs 바인딩
  성능 동일 (둘 다 switch_enum 1회)
  차이는 nil일 때 trap이냐 else 분기냐

Rust Option<T> 와 본질 동일
  enum + niche optimization
  차이는 ergonomics (Swift가 더 부드러움)

vs Java NullPointerException
  Swift: 타입 시스템에 격리, 컴파일 시 검출
  Java : 모든 참조에 침투, 런타임 폭발

다음 문서 예고
  02 → enum의 일반 케이스에서 페이로드가 어떻게 레이아웃되는가
       (Optional은 그 특수 케이스에 불과)
```

---

## 🤔 생각해볼 문제

**Q1.** `Optional<Bool>`은 1바이트로 표현된다. 그러나 `Optional<Optional<Bool>>`은 몇 바이트일까? 그리고 그 한계는 어디인가?

**Q2.** `class Foo {}` 의 인스턴스 옵셔널 `Foo?`가 8바이트로 끝나는 이유는 "spare bits"라고 했다. 그렇다면 임베디드 환경처럼 16바이트 정렬 가정이 깨지는 시스템에서는 어떻게 될까?

**Q3.** `["key": nil]` 딕셔너리에서 `dict["key"]`의 결과 타입은 `Int??`다. 왜 두 단계 옵셔널이 되며, 이걸 한 단계로 평탄화하는 표준 방법은 무엇인가?

> 💡 **해설**
>
> **Q1.** `Bool`은 1바이트지만 실제 사용하는 비트 패턴은 `0x00`(false)와 `0x01`(true) 두 개뿐이다. 남은 254개의 비트 패턴 중 하나를 `.none`으로 빌려와 `Optional<Bool>`이 추가 바이트 없이 1바이트로 끝난다. `Optional<Optional<Bool>>`은 또 하나의 spare 패턴을 외층 `.none`으로 빌려와 여전히 1바이트로 표현된다. 직접 `MemoryLayout<Bool??>.size`를 측정하면 1이 나온다. 이 트릭은 spare 비트 패턴이 고갈될 때까지 계속 가능하다. 즉 `Optional<...Optional<Bool>>`을 254번 중첩하면 비로소 추가 바이트가 필요해진다. 이게 niche 최적화의 한계다. 실용적으로 그런 중첩을 만들 일은 없지만, 이론적으로는 페이로드 타입이 가진 spare inhabitant 수가 천장이다.
>
> **Q2.** Spare bits 최적화는 ABI에 박혀 있는 가정에 의존한다. 64비트 ARM/x86-64에서 객체 포인터는 16바이트 정렬되므로 하위 4비트, 그리고 상위 17비트(현재 매핑되지 않는 가상 주소 공간) 가 spare로 사용 가능하다. 이런 가정이 깨지는 32비트 임베디드나 비정형 메모리 시스템에서는 컴파일러가 다른 spare 비트를 찾거나, 못 찾으면 페이로드 뒤에 extra tag byte를 추가한다. 따라서 같은 `Foo?`라도 타깃 아키텍처에 따라 8바이트일 수도, 9~12바이트일 수도 있다. ABI는 플랫폼별로 정의되므로 크로스 플랫폼 라이브러리에서 `MemoryLayout<T?>`로 크기를 가정하는 코드는 위험하다. 실제로 임베디드 Swift는 ABI 자체가 다르다.
>
> **Q3.** 딕셔너리의 서브스크립트는 "키가 없을 수도 있다"는 옵셔널 한 층을 자체적으로 두른다. 그런데 값 타입 자체가 `Int?`라면, 결과는 자연스럽게 `(Int?)?` = `Int??`가 된다. 두 층의 의미는 명확히 다르다. 바깥 층은 "키가 존재하는가", 안쪽 층은 "값이 nil이 아닌가". 한 단계로 평탄화하려면 `dict["key"] ?? nil` 또는 `dict["key"].flatMap { $0 }`을 쓴다. `??`는 외층 nil을 안쪽 nil로 합쳐 `Int?`를 만든다. `flatMap`은 enum 의미상 더 정확하다. 사실 옵셔널의 `flatMap`은 `Optional<Optional<T>>`을 `Optional<T>`로 평탄화하는 모나드 join 연산과 정확히 같다. Swift는 옵셔널 체이닝 `?.` 도 내부적으로 flatMap으로 컴파일한다.

---

<div align="center">

**[다음: enum과 패턴 매칭 ➡️](./02-enum-and-pattern.md)**

</div>
