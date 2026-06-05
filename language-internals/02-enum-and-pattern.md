# enum과 패턴 매칭 — 태그 한 바이트와 페이로드 공용체의 진실

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Swift enum은 메모리에서 어떻게 "태그 + 페이로드"로 표현되는가?
- 케이스마다 페이로드 크기가 다른데 enum 전체의 크기는 어떻게 정해지는가?
- `switch`는 컴파일러가 어떤 SIL/기계어로 만드는가? jump table인가, if-else 체인인가?
- 케이스가 페이로드를 갖지 않으면 어떤 최적화가 일어나는가?
- Swift enum과 Rust enum, C union, Java sealed class는 메모리 모델상 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "여러 종류 중 하나"를 안전하게 표현하기

C의 union은 같은 메모리 자리를 여러 타입이 공유한다. 단, "지금 어느 타입인지"는 프로그래머가 외부에서 손으로 관리해야 한다. tag와 union을 함께 묶은 "tagged union" 패턴이 등장하지만, 컴파일러가 안전성을 검증해 주지 않는다.

```c
// C — 직접 관리하는 tagged union
struct Shape {
    int kind;  // 0=circle, 1=rect — 누가 보장?
    union {
        double radius;
        struct { double w, h; } rect;
    };
};

// kind가 0인데 rect.w를 읽으면? undefined behavior
// 새 케이스 추가 시 모든 switch 갱신을 잊으면? undefined behavior
```

Java의 sealed class와 Swift/Rust의 enum은 이 패턴을 **언어 차원에서 안전하게** 제공한다. 컴파일러가 태그를 자동 관리하고, 모든 케이스를 다루지 않은 switch에 컴파일 에러를 낸다.

```
Swift enum이 해결하는 것:
  [1] 케이스마다 다른 페이로드 모양 가능 (Sum 타입)
  [2] 케이스의 *완전성*을 컴파일러가 검증 (exhaustiveness)
  [3] 같은 enum 변수가 여러 모양 페이로드를 안전하게 담음 (tagged union)
  [4] 메모리는 최대 페이로드 + 태그로 단일 슬롯 (박싱 없음)
```

핵심은 마지막 줄이다. **C 클래스 계층(Shape ← Circle, Rect)은 힙 박싱이 필요하지만, Swift enum은 인라인이다**. `MemoryLayout<Shape>.size`는 가장 큰 케이스 페이로드 + 태그 바이트로 고정된다. 모든 인스턴스가 같은 슬롯에 들어가므로 배열로 빽빽이 묶을 수 있다.

---

## 😱 잘못된 이해

### Before: enum은 그냥 정수 상수의 집합이다

C/Java에서 온 개발자가 자주 빠지는 모델이다. Swift enum은 정수 상수의 집합 + 페이로드를 가진다.

```swift
// ❌ "Shape는 사실 0, 1, 2 같은 정수일 뿐"
enum Shape {
    case circle(radius: Double)
    case rectangle(width: Double, height: Double)
    case triangle(a: Double, b: Double, c: Double)
}

// ✅ 실제:
// 메모리는 [tag : 1 byte][padding][payload : max(8, 16, 24) bytes]
// 인스턴스는 어떤 케이스인지에 따라 8~24바이트 페이로드를 채움
// 케이스만 있고 페이로드 없는 경우만 "정수 상수 집합"에 가까워짐
```

### Before: 케이스 수가 적으면 enum은 작다

페이로드 없는 케이스 N개는 ⌈log₂N⌉ 비트로 표현 가능하지만, 페이로드 있는 케이스가 하나라도 끼면 enum 크기는 그 페이로드 크기로 점프한다.

```swift
enum A { case a, b, c }                      // 1바이트
enum B { case a, b, c(Int) }                 // 9바이트 (Int 페이로드 + 태그)
enum C { case a, b, c(String) }              // 17바이트 (String 페이로드 + 태그)
enum D { case a, b, c(UInt64), d(UInt32) }   // 9바이트 (가장 큰 UInt64 + 태그)
```

### Before: switch는 if-else 체인이다

작은 케이스 수에서는 그렇기도 하지만, 컴파일러는 가능한 한 **jump table** 또는 **이진 트리**로 변환한다. 또 페이로드 검사가 들어가는 케이스(`case .some(let x) where x > 0`)는 조건 체인이 된다.

---

## ✨ 올바른 이해와 패턴

### After: enum은 tag + union이다

Swift enum의 ABI 표현(단일 페이로드의 경우)은 다음과 같다.

```
enum E {
    case a(Int64)
    case b(Int64)
    case c
}

메모리 레이아웃:
  ┌──────────────────┬─────┐
  │ payload (8 byte) │ tag │
  └──────────────────┴─────┘
       ↑                ↑
       case에 따라 의미가 다름
       (a/b는 Int64, c는 미사용)
                        0=a, 1=b, 2=c
```

여러 페이로드 케이스가 있으면 그중 **가장 큰 페이로드**를 union 자리로 쓰고, 태그가 분기를 구분한다. 작은 페이로드 케이스는 큰 슬롯의 일부만 사용한다.

### After: 케이스 페이로드는 곧 튜플이다

```swift
enum Result<T, E: Error> {
    case success(T)
    case failure(E)
}

// 의미적으로 success는 T 타입의 페이로드 1개를 가진 케이스
// 페이로드가 여러 개면 튜플로 보관
case failure(code: Int, message: String)
// → 페이로드는 (Int, String) 튜플
```

페이로드 추출은 패턴 매칭에서 튜플 분해와 동일하게 동작한다.

```swift
switch result {
case .success(let value):
    use(value)
case .failure(let code, let message):
    handle(code, message)
}
```

### After: switch의 완전성(exhaustiveness)은 컴파일러가 검증한다

```swift
enum Direction { case north, south, east, west }

func describe(_ d: Direction) -> String {
    switch d {
    case .north: return "N"
    case .south: return "S"
    case .east:  return "E"
    // ❌ Compile error: Switch must be exhaustive (.west 누락)
    }
}
```

이게 sum type의 핵심 안전성이다. 새 케이스를 추가하면 모든 switch가 컴파일 에러가 나서 빠짐없이 갱신된다.

---

## 🔬 내부 동작 원리

### 1. SIL에서 본 enum 생성과 매칭

```swift
enum Shape {
    case circle(Double)
    case rectangle(Double, Double)
}

func area(_ s: Shape) -> Double {
    switch s {
    case .circle(let r):       return 3.14 * r * r
    case .rectangle(let w, let h): return w * h
    }
}
```

`swiftc -emit-sil` 결과 (축약):

```sil
sil hidden @area : $@convention(thin) (Shape) -> Double {
bb0(%s : $Shape):
  switch_enum %s : $Shape,
    case #Shape.circle!enumelt:    bb1,
    case #Shape.rectangle!enumelt: bb2

bb1(%r : $Double):
  // r * r * 3.14
  ...
  return %circle_area : $Double

bb2(%payload : $(Double, Double)):
  %w = tuple_extract %payload : $(Double, Double), 0
  %h = tuple_extract %payload : $(Double, Double), 1
  // w * h
  ...
  return %rect_area : $Double
}
```

`switch_enum`이 enum의 태그를 검사해 해당 case의 basic block으로 분기하며, 페이로드가 있으면 basic block 인자로 전달된다. exhaustiveness가 보장되면 default가 필요 없다.

### 2. 메모리 레이아웃 결정 규칙

페이로드가 있는 enum의 ABI 규칙(단순화):

```
size(E) = max(size(payload_i)) + tag_bytes

tag_bytes:
  케이스 수가 2^N ≤ payload 영역의 spare bits 수 → 0 (페이로드 안에 태그 숨김)
  아니면 ⌈log2(num_payload_cases) / 8⌉ 바이트 추가

stride(E) = align_up(size(E), alignment(E))
```

예시:

```swift
enum E1 { case a, b }                        // 1 byte (단순 enum)
enum E2 { case a(UInt8), b(UInt8) }          // 2 bytes (1 payload + 1 tag)
enum E3 { case a(Bool) }                     // 1 byte (Bool spare bits로 태그 흡수)
enum E4 { case a(UInt64) }                   // 8 bytes (단일 페이로드는 태그 불필요)
enum E5 { case a(UInt64), b(UInt64) }        // 16 bytes (8 + tag, 정렬로 16)
```

### 3. 단일 페이로드 enum의 spare bit 최적화

페이로드 케이스가 하나뿐이면 다른 케이스(태그 ≠ 0)는 페이로드의 "사용 안 하는 비트 패턴"에 쑤셔 넣는다. `Optional<T>`가 정확히 이 케이스다.

```
Optional<Bool>:
  Bool은 0/1만 사용. 2~255가 spare.
  → .none을 spare 패턴 하나(예: 0x02)에 인코딩
  → 전체 크기: 1바이트, 별도 태그 없음

Optional<UInt8>:
  UInt8은 0~255 전부 사용. spare 없음.
  → 1 byte payload + 1 byte tag = 2 bytes
```

### 4. switch의 컴파일 — jump table vs 분기 트리

LLVM은 case 수와 분포에 따라 다음을 선택한다.

```
- 케이스가 적고 페이로드 검사 없음 → 비교 분기 체인 (cmp/je)
- 케이스가 많고 태그가 조밀 → jump table (indirectbr)
- 페이로드에 조건 (`where`) → 매칭 + 가드 체인
```

```swift
// jump table이 만들어지는 경우
enum Code { case a, b, c, d, e, f, g, h }
func handle(_ c: Code) {
    switch c {
    case .a: print(1)
    case .b: print(2)
    // ...
    case .h: print(8)
    }
}
```

어셈블리(`swiftc -emit-assembly -O`)에서 `jmpq *table(,%rax,8)` 같은 간접 분기를 볼 수 있다. 5~6개 이상이면 jump table 후보다.

### 5. 재귀적 enum — indirect 키워드

```swift
enum Tree {
    case leaf(Int)
    indirect case node(Tree, Tree)  // ← 자기 자신을 포함
}
```

`Tree`가 자기 자신을 페이로드로 가지면 크기 결정이 불가능한 재귀가 된다. `indirect`는 해당 케이스의 페이로드를 **힙으로 박싱**해 포인터 한 워드(8바이트)로 보관한다.

```sil
// indirect 케이스는 페이로드가 사실상 힙 포인터
%box = alloc_box ${ var Tree }
// payload = box (8바이트)
```

---

## 💻 실험으로 확인하기

### 실험 1: enum 크기와 태그 위치 직접 보기

```swift
import Foundation

enum E1 { case a, b, c }
enum E2 { case a(Int8), b(Int8) }
enum E3 { case a, b, c(Int64) }
enum E4 { case ok(Int64), err(Int64, Int64) }

func sizes<T>(_ name: String, _: T.Type) {
    print("\(name)  size=\(MemoryLayout<T>.size)  stride=\(MemoryLayout<T>.stride)  align=\(MemoryLayout<T>.alignment)")
}

sizes("E1", E1.self)   // size=1  stride=1
sizes("E2", E2.self)   // size=2  stride=2   (payload 1 + tag 1)
sizes("E3", E3.self)   // size=9  stride=16  (가장 큰 페이로드 8 + tag 1)
sizes("E4", E4.self)   // size=24 stride=24  (가장 큰 페이로드 16 + tag, 정렬)
```

### 실험 2: 태그 바이트 직접 확인

```swift
import Foundation

enum Code { case a(Int32), b(Int32) }

func bytes<T>(_ v: T) -> [UInt8] {
    var x = v
    return withUnsafeBytes(of: &x) { Array($0) }
}

print(bytes(Code.a(0)))   // [0,0,0,0,  0]  ← 마지막이 태그 0 (case a)
print(bytes(Code.b(0)))   // [0,0,0,0,  1]  ← 태그 1 (case b)
print(bytes(Code.a(42)))  // [42,0,0,0, 0]
```

태그가 페이로드 *뒤에* 붙는 모습을 볼 수 있다(Itanium ABI의 일반 규칙).

### 실험 3: switch가 jump table로 컴파일되는 모습

```bash
cat > sw.swift <<'EOF'
public enum Code { case a, b, c, d, e, f, g, h }
public func go(_ c: Code) -> Int {
    switch c {
    case .a: return 1
    case .b: return 2
    case .c: return 3
    case .d: return 4
    case .e: return 5
    case .f: return 6
    case .g: return 7
    case .h: return 8
    }
}
EOF

swiftc -O -emit-assembly sw.swift | grep -A2 'go(_'
```

8개 케이스에서는 보통 `cmp` + `je` 체인 또는 작은 분기 트리. 16개 이상으로 늘리면 `jmpq *...(%rip,...)` 같은 간접 분기가 등장한다.

### 실험 4: indirect로 박싱되는 모습

```swift
indirect enum Tree {
    case leaf(Int)
    case node(Tree, Tree)
}

print(MemoryLayout<Tree>.size)  // 8 (전부 indirect — 포인터 한 워드)
```

전체 케이스를 indirect로 만들면 enum이 사실상 포인터가 되어 균일하게 8바이트가 된다. 일부 케이스만 indirect라면 그 케이스만 박싱되고 다른 케이스는 인라인이다.

---

## 📊 측정

```
크기 (Swift 6, arm64 macOS, MemoryLayout):

  enum CompactDir { case n, s, e, w }                    size=1
  enum WithPayload { case x(Int8) }                       size=1
  enum WithPayload2 { case x(Int8), y(Int8) }             size=2
  enum Result_<T,E> {case ok(T),err(E) where T=E=Int64}   size=16   stride=16
  enum Big { case a, b(String), c(UUID) }                 size=33   stride=40
  indirect Tree                                           size=8

switch 분기 비용 (-O, 1억 회):

  switch 케이스 4개  (jump table 후보 아님)  ~70 ms  (cmp 체인)
  switch 케이스 16개 (jump table)            ~50 ms  (indirect jump)
  if-else 체인 16개 (수동)                   ~120 ms (branch prediction 어려움)

  결론: switch는 컴파일러가 만든 jump table 덕에 종종 if-else보다 빠름

페이로드 추출 비용:
  switch_enum의 페이로드 인자 전달 = 비용 0 (블록 인자로 직접)
  case let .x(a, b, c) 분해 = 비용 0 (튜플 추출)
  → "패턴 매칭이 비싸다"는 흔한 오해. 보통 manual cast보다 같거나 싸다.
```

---

## 🤔 트레이드오프

```
Swift enum (tagged union, 인라인):
  ✅ 박싱 없음 — 배열 원소로 캐시 친화적
  ✅ 컴파일러가 exhaustiveness 강제
  ✅ 패턴 매칭으로 페이로드 분해를 한 줄에
  ✅ Optional/Result 같은 라이브러리 타입의 기반
  ❌ 크기 = max(payload) + tag → 큰 페이로드 케이스 하나가 전체를 부풀림
  ❌ 새 케이스 추가가 ABI 호환을 깰 수 있음 (`@frozen` 결정)
  ❌ 매우 큰 enum은 indirect로 박싱하는 편이 캐시에 유리할 수도

C union + tag:
  ❌ 안전성 0 — 잘못된 케이스 접근 시 UB
  ❌ exhaustiveness 검사 없음
  ✅ ABI 자유도 100%

Java sealed class (Java 17+):
  ✅ 패턴 매칭 + exhaustiveness (preview/release)
  ❌ 클래스 계층 — 각 인스턴스가 힙에 박싱됨, 16바이트+ 오버헤드
  ❌ 배열로 packing 불가능
  ✅ 다형성과 자연스럽게 결합

Rust enum:
  Swift와 거의 동일 모델 — tagged union, niche optimization, exhaustiveness
  차이: Rust는 `#[repr(...)]` 어트리뷰트로 ABI를 명시적으로 제어 가능
  Swift는 ABI 결정을 컴파일러에 더 위임

언제 enum 대신 클래스를?
  - 행위가 다형적이고 오버라이드가 많을 때 (메서드 디스패치가 더 자연스러움)
  - 케이스마다 라이프사이클/identity가 달라야 할 때
  - 페이로드가 매우 크고 케이스마다 차이가 클 때 (인라인 enum이 메모리 낭비)
```

---

## 📌 핵심 정리

```
Swift enum의 메모리
  [최대 페이로드 크기][태그 바이트(들)]
  단일 페이로드: 페이로드의 spare bit으로 태그 흡수 시도
  여러 페이로드: 가장 큰 것 + 태그
  케이스에 따라 페이로드 자리의 의미가 바뀜 (union)

switch의 정체
  SIL: switch_enum (페이로드는 BB 인자)
  기계어: cmp 체인 / jump table / 이진 분기 트리 (LLVM이 선택)
  exhaustiveness가 보장되면 default 분기 불필요 → 더 빠름

페이로드 = 튜플
  case foo(Int, String) → 페이로드 (Int, String) 튜플
  case let .foo(a, b)로 분해

indirect 키워드
  재귀 enum의 무한 크기 문제를 박싱으로 해결
  해당 케이스만 힙 박싱 → 포인터 한 워드 사용
  나머지 케이스는 인라인 유지

vs C union: 안전성, exhaustiveness
vs Java sealed: 인라인 (no boxing)
vs Rust enum: 거의 동일 모델

다음 문서 예고
  03 → throws가 ABI에서 어떻게 표현되는가
       (사실 throws도 일종의 Result<T, Error> enum + 별도 채널)
```

---

## 🤔 생각해볼 문제

**Q1.** 케이스가 100개인데 모두 페이로드가 없는 enum과, 케이스가 2개인데 하나가 `String` 페이로드를 갖는 enum 중 어느 쪽이 메모리를 더 차지하는가? 왜?

**Q2.** `@frozen`은 enum에 어떤 의미를 갖는가? 표준 라이브러리의 `Optional`이 `@frozen`인 이유는?

**Q3.** Swift enum의 케이스 페이로드는 같은 메모리 슬롯을 공유한다. 그런데 `enum E { case a(Int), b(Int) }` 의 두 케이스는 Int를 정확히 같은 오프셋에 저장하는가? 컴파일러가 다른 오프셋을 쓸 자유가 있는가?

> 💡 **해설**
>
> **Q1.** 페이로드 없는 케이스 100개는 ⌈log₂100⌉ = 7비트로 표현 가능하므로 1바이트면 충분하다. 반면 `String` 페이로드를 가진 케이스가 있는 enum은 String의 크기인 16바이트가 페이로드 영역으로 잡히고 거기에 태그 1바이트 + 정렬 패딩으로 보통 17~24바이트가 된다. 따라서 케이스 100개짜리가 압도적으로 작다. 직관과 반대로 "케이스 수가 적다 = enum이 작다"는 거짓이며, 진실은 "가장 큰 페이로드가 곧 크기"다. 결과적으로 enum 설계 시 한 케이스에만 무거운 페이로드를 두면 모든 인스턴스가 그 비용을 떠안는다. 무거운 페이로드는 indirect로 박싱하거나 별도 타입으로 분리하는 편이 캐시 효율에 좋다.
>
> **Q2.** `@frozen`은 "이 enum의 케이스 목록은 ABI 보장 차원에서 변하지 않는다"는 선언이다. 라이브러리가 외부 모듈에 enum을 노출할 때, 비-frozen이라면 외부 모듈은 미래에 케이스가 추가될 가능성을 고려해 `@unknown default`를 강제로 다뤄야 한다(resilience). frozen이면 그 강제가 사라지고, 컴파일러는 케이스 수가 영영 고정이라고 가정해 더 공격적으로 jump table을 만들거나 메모리 레이아웃을 고정한다. `Optional`이 frozen인 이유는 `.some`/`.none` 외에 새 케이스가 추가될 수 없다는 게 언어 정의 자체이기 때문이다. 또 모든 옵셔널 처리 코드(`if let`, `??`, `?.`)가 이 두 케이스 가정 위에 컴파일되므로 변경 자체가 불가능하다. ABI 안정성 도입(Swift 5)과 함께 표준 라이브러리의 핵심 enum들이 frozen으로 못 박혔다.
>
> **Q3.** 컴파일러는 같은 오프셋을 쓸 자유가 있지만, 그렇게 한다고 ABI가 보장하지는 않는다. `enum E { case a(Int), b(Int) }`에서 두 Int는 사실상 같은 union 슬롯에 저장되며, 현재 Swift 컴파일러는 둘을 동일 오프셋에 둔다. 그래야 union이 의미가 있다. 그러나 케이스마다 페이로드 타입의 정렬 요구가 다르면 오프셋이 달라질 수 있다. 예컨대 `case a(Int8), case b(Int64)`라면 Int64는 8바이트 정렬을 요구하지만 Int8은 1바이트만 요구한다. 컴파일러는 슬롯을 8바이트 정렬에 맞추고 두 페이로드를 모두 그 슬롯의 시작 부분에 둔다. 더 미묘한 경우는 페이로드가 self-referential하거나 generic일 때다. 그때 메모리 레이아웃은 런타임에 결정되며 컴파일러는 value witness table을 통해 간접적으로 페이로드를 다룬다. 결론: 같은 오프셋이 *현재 일반적*이지만 ABI가 보장하는 것은 아니고, raw byte 조작으로 페이로드를 직접 읽는 코드는 깨질 수 있다.

---

<div align="center">

**[⬅️ 이전: 옵셔널](./01-optional.md)** | **[다음: 에러 처리 ➡️](./03-error-handling.md)**

</div>
