# strong / weak / unowned — 세 참조의 카운트 영향과 메모리 모델

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `strong`, `weak`, `unowned`는 각각 어떤 카운트를 건드리는가? 객체 헤더의 어느 비트를 만지는가?
- `weak` 변수는 왜 반드시 옵셔널이어야 하는가? 컴파일러는 이를 어떻게 강제하는가?
- `unowned`가 가리키는 객체가 풀린 뒤에 접근하면 정확히 무슨 일이 일어나는가?
- `weak`와 `unowned`의 성능 비용은 얼마나 차이 나는가?
- side table은 언제 만들어지고, 메모리 레이아웃에 어떻게 끼어드는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모든 참조가 strong이면 순환을 끊을 수 없다

ARC는 강한 참조가 0이 될 때만 객체를 해제한다. 그런데 두 객체가 서로를 강하게 가리키면 영원히 카운트가 0이 되지 않는다 — Chapter 04에서 자세히 다룰 순환 참조 문제다. 해결책은 "참조하되 카운트를 올리지 않는" 두 번째 종류의 참조를 도입하는 것이다.

```swift
// 문제 상황: 모든 참조가 strong이면 순환은 죽지 않는다
class Person {
    var apartment: Apartment?
}
class Apartment {
    var tenant: Person?
}
let p = Person()
let a = Apartment()
p.apartment = a   // p strong→ a
a.tenant = p      // a strong→ p
// p.deinit, a.deinit 누구도 호출 안됨 — 카운트가 서로 1씩 잡고 있음
```

```
Swift가 도입한 세 종류:

  strong   — 일반 참조, 카운트 +1
             "이 객체가 살아있어야 한다"

  weak     — 카운트 안 올림, 옵셔널, 객체가 풀리면 자동으로 nil
             "있으면 좋고 없으면 그만, 안전하게"

  unowned  — 카운트 안 올림, 옵셔널 아님, 객체가 풀려도 포인터 그대로
             "이 객체가 나보다 먼저 죽지 않는다고 약속"
             dangling일 때 접근 시 → 즉시 트랩(crash)

언제 어느 것:
  강한 참조: 보통의 소유 관계 (parent → child)
  weak:    수명이 서로 독립적이거나 child → parent
  unowned: child → parent, 그러나 parent가 child보다 절대 먼저 안 죽음이 명백할 때
           (예: 클로저가 가진 self에 대해 self 수명이 클로저 수명을 포함)
```

---

## 😱 잘못된 이해

### Before: weak도 강한 참조처럼 쓰면 된다

```swift
// ❌ 잘못된 이해
class Owner {
    weak var pet: Animal?
}
let o = Owner()
o.pet = Animal()        // 새 Animal을 만들어 weak로 잡음
print(o.pet?.name ?? "nil")
// "Animal이 들어있을 거야"

// ✅ 실제:
// Animal() 표현식의 결과는 임시 객체 — strong 참조가 어디에도 없음
// 대입 직후 strong count = 0 → 즉시 deinit
// o.pet은 즉시 nil
// → print는 "nil" 출력
```

### Before: unowned는 더 안전한 weak

```swift
// ❌ 잘못된 이해
// "unowned는 옵셔널이 아니라 편하고, weak보다 빠르다고 하니 더 좋다"

class Wallet {
    unowned let owner: Person
    init(owner: Person) { self.owner = owner }
}

func leak() -> Wallet {
    let p = Person("A")
    let w = Wallet(owner: p)
    return w    // ← p는 함수 끝에 release되어 deinit
}
let w = leak()
print(w.owner.name)   // 💥 EXC_BAD_ACCESS — dangling unowned 접근

// ✅ 실제:
// unowned는 "이 객체가 나보다 먼저 죽지 않는다"는 *프로그래머의 약속*
// 약속이 깨지면 즉시 크래시 (단, 어떻게 크래시할지는 종류에 따라 다름)
//   unowned(safe)   — 기본, runtime check로 트랩 (안전한 크래시)
//   unowned(unsafe) — 명시 옵션, 그냥 dangling pointer (use-after-free)
```

### Before: weak는 그냥 포인터를 nil로 바꾸는 거다

```swift
// ❌ 잘못된 이해
// "weak 변수는 단순히 객체가 풀리면 nil이 되는 포인터일 거야"

// ✅ 실제:
// weak 변수는 *간접 참조* 자료구조다.
// 객체 헤더가 side table을 갖고, 모든 weak 참조는 그 side table을 통한다.
// 객체가 deinit되면 side table의 deinitialized 플래그가 켜지고
// 모든 weak 변수 읽기가 nil을 반환한다.
// → "weak 변수 자체를 zero-out"이 아니라 "객체 측에서 알림"
// → 원자 연산 + 추가 인디렉션 비용
```

---

## ✨ 올바른 이해와 패턴

### After: 세 참조의 메모리 모델

```
┌─────────────────────────────────────────────────────────────┐
│ strong 참조                                                  │
│   변수는 객체 주소를 직접 가짐                                  │
│   ┌──────┐         ┌──────────────┐                         │
│   │ strong│────────▶│   객체        │                         │
│   │  var  │         │ strong=1     │                         │
│   └──────┘         └──────────────┘                         │
│   대입 시: strong_retain → 카운트 +1                          │
│   해제 시: strong_release → 카운트 -1                         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ unowned 참조 (safe, 기본)                                    │
│   변수는 객체 주소를 직접 가짐 (strong과 같은 포인터)            │
│   객체는 unownedCount를 가짐 — strong=0이어도 unowned≠0이면    │
│   메모리는 유지되지만 좀비 상태                                  │
│   ┌────────┐        ┌─────────────────────┐                 │
│   │ unowned│────────▶│   객체              │                 │
│   │  var   │        │ strong=0 (deinit됨)  │                 │
│   └────────┘        │ unowned=1           │                 │
│                     └─────────────────────┘                 │
│   해제: strong 0 → deinit 실행, 메모리는 살림                  │
│         unowned도 0 → 메모리 dealloc                          │
│   읽기: 좀비 객체면 트랩(crash) — runtime check               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ weak 참조                                                    │
│   변수는 *side table*을 가리킴                                │
│   객체가 살아있을 때                                           │
│   ┌──────┐       ┌────────────┐        ┌──────────────┐    │
│   │ weak │──────▶│  side table │───────▶│   객체        │    │
│   │ var  │       │  weakCount │        │ strong=1     │    │
│   └──────┘       └────────────┘        └──────────────┘    │
│   객체 deinit 후                                              │
│   ┌──────┐       ┌────────────────────┐                    │
│   │ weak │──────▶│  side table        │  객체 메모리 해제됨    │
│   │ var  │       │  isDeinitialized=1 │                    │
│   └──────┘       └────────────────────┘                    │
│   읽기 시: side table의 flag를 보고 nil 반환                   │
└─────────────────────────────────────────────────────────────┘
```

### After: weak가 반드시 옵셔널인 이유

```swift
// weak 변수는 언제든 nil이 될 수 있다 (참조 대상이 풀리면)
// → 타입 시스템이 이를 강제: weak var는 반드시 Optional

weak var x: Person?   // ✅ OK
weak var x: Person    // ❌ Compile error

// 컴파일러: "weak 참조 대상이 풀린 후 접근하면 nil이어야 하는데,
//             non-optional 타입은 nil을 표현할 수 없으므로 불가"
```

### After: 카운트 별도 추적

```
객체 헤더의 refCounts 비트필드 (개념적):

  ┌────────────────────────────────────────────────┐
  │ flags(4b)│ unownedCount(31b) │ strongCount(29b)│
  └────────────────────────────────────────────────┘

  weakCount는 어디?
    inline refcounts 모드 — weak가 없으면 위 필드만으로 끝
    weak가 처음 생기는 순간 → side table 할당 (lazy)
    refCounts 필드가 "side table 포인터"로 변신
    side table에 strong / unowned / weak count + isDeinitialized 플래그

생명 주기 단계:
  Stage 1: strong>0          → 정상 살아있음
  Stage 2: strong==0, unowned>0 또는 weak>0 → deinit 실행, 메모리는 좀비로 유지
  Stage 3: strong==0, unowned==0, weak==0   → 메모리 해제(dealloc)
```

---

## 🔬 내부 동작 원리

### 1. strong 참조 — 일반 카운트

```swift
class C { var x = 0 }

func strongDemo() {
    let a = C()
    let b = a
    _ = b
}
```

```
SIL:
  %0 = alloc_ref $C
  strong_retain %0
  // ... 사용
  strong_release %0
  strong_release %0
```

가장 단순한 형태. `strong_retain` / `strong_release`만 발동된다.

### 2. unowned 참조 — unowned 카운트와 좀비

```swift
class C { var x = 0 }

func unownedDemo() {
    let a = C()
    unowned let b = a
    print(b.x)
}
```

```
SIL (단순화):
  %0 = alloc_ref $C
  %1 = ref_to_unowned %0 : $C to $@sil_unowned C   // strong→unowned 변환
  unowned_retain %0 : $C                            // unownedCount += 1
  // print(b.x) → load 시 다시 strong 참조로 변환
  %2 = unowned_to_ref %1                            // 좀비 체크 → 트랩 가능
  // ... b.x 사용
  unowned_release %0                                // unownedCount -= 1
  strong_release %0                                 // strong count → 0 → deinit
```

핵심 명령어:
- `ref_to_unowned`, `unowned_to_ref` — strong 참조와 unowned 참조의 상호 변환
- `unowned_retain`, `unowned_release` — unowned 카운트 조작
- `unowned_to_ref` 는 좀비 체크 — `isDeinitialized` 플래그가 켜져 있으면 즉시 `swift_abortRetainUnowned` 호출 → 트랩

### 3. weak 참조 — side table과 lazy 할당

```swift
class C { var x = 0 }

func weakDemo() {
    let a = C()
    weak var b = a
    print(b?.x as Any)
}
```

```
SIL (개념적):
  %0 = alloc_ref $C
  // weak var b = a
  %1 = alloc_stack $Weak<C>           // weak 변수용 스택 슬롯
  store_weak %0 to [initialization] %1
                  // → 내부적으로 swift_weakInit 호출
                  // → 객체에 side table 없으면 lazily 할당
                  // → side table의 weakCount += 1
                  // → 변수는 side table 포인터를 보관

  // print(b?.x)
  %2 = load_weak %1                   // swift_weakLoadStrong 호출
                  // → side table의 isDeinitialized 확인
                  // → 살아있으면 strong_retain 후 strong 참조 반환
                  // → 죽었으면 nil 반환
  // ...
  destroy_addr %1                      // swift_weakDestroy → weakCount 감소
  strong_release %0                    // a의 release
```

`load_weak`는 단순 메모리 로드가 아니다 — runtime 함수 호출, 원자 연산, side table 인디렉션이 모두 들어간다. 그래서 weak 읽기는 strong 읽기보다 한 차수 비싸다.

### 4. 좀비 객체와 단계적 해제

```
일반 객체 수명:
  alloc → strong_retain → ... → strong_release → deinit → dealloc

unowned가 있을 때:
  alloc → strong_retain → unowned_retain → ... → strong_release
                                            → deinit (메모리 유지!)
                                            → unowned_release → dealloc

weak이 있을 때:
  alloc → strong_retain → (lazily) side table 생성, weakCount++
        → ... → strong_release → deinit → side table.isDeinit = true
        → 모든 weak 변수가 nil 반환 시작
        → weak 변수들이 풀리며 weakCount 감소
        → weakCount == 0 → side table 해제 + 객체 메모리 해제
```

---

## 💻 실험으로 확인하기

### 실험 1: weak가 nil이 되는 시점

```swift
class Pet {
    let name: String
    init(_ n: String) { name = n }
    deinit { print("\(name) deinit") }
}

func weakLifetime() {
    var strong: Pet? = Pet("Cat")
    weak var w: Pet? = strong
    print("w = \(w?.name ?? "nil")")    // "Cat"
    strong = nil                          // 마지막 strong 사라짐
    print("w = \(w?.name ?? "nil")")    // "nil" — deinit 직후
}

weakLifetime()
// 출력:
// w = Cat
// Cat deinit
// w = nil
```

`strong = nil`이 카운트를 0으로 만들고, deinit이 동기 호출되며, side table의 `isDeinitialized`가 즉시 켜진다. 그 다음 줄의 `w` 읽기는 nil을 본다.

### 실험 2: unowned dangling 접근

```swift
class Owner {
    let name: String
    init(_ n: String) { name = n }
}

class Pet {
    unowned let owner: Owner
    init(owner: Owner) { self.owner = owner }
}

func unownedCrash() {
    var owner: Owner? = Owner("A")
    let pet = Pet(owner: owner!)
    owner = nil
    print(pet.owner.name)   // 💥 트랩
}

// unownedCrash()
// 출력:
// Fatal error: Attempted to read an unowned reference but the object was already deallocated
```

기본 `unowned`는 safe 모드 — 안전한 트랩으로 죽는다. `unowned(unsafe)`는 그냥 dangling을 그대로 읽어 use-after-free.

### 실험 3: MemoryLayout로 인스턴스 크기 비교

```swift
class A { let x = 1 }

class B {
    let x = 1
    unowned let other: A
    init(_ a: A) { other = a }
}

class C {
    let x = 1
    weak var other: A?
}

print(MemoryLayout.size(ofValue: A() as AnyObject))
// 인스턴스 크기는 isa(8) + refCounts(8) + 멤버
// A: 16 + 8 = 24
// B: 16 + 8 + 8(unowned 포인터) = 32
// C: 16 + 8 + 8(weak 포인터, side table 가리킴) = 32

// 그러나 C는 side table 자체가 별도로 할당됨 (객체당 ~수십 바이트 추가)
// → weak가 있는 객체는 평균 메모리 사용량이 더 큼
```

### 실험 4: SIL로 세 참조의 명령어 비교

```bash
cat > refs.swift <<EOF
class C { var x = 0 }
func s(_ a: C) { let b = a; _ = b }
func u(_ a: C) { unowned let b = a; _ = b.x }
func w(_ a: C) { weak var b: C? = a; _ = b?.x }
EOF

swiftc -emit-sil -Onone refs.swift | swift demangle | grep -E "retain|release|weak|unowned|ref_to_unowned"
```

`s`는 `strong_retain/release`만, `u`는 추가로 `unowned_retain/release`와 `ref_to_unowned/unowned_to_ref`, `w`는 `store_weak/load_weak/destroy_addr`가 보인다.

---

## 📊 측정

```
참조 종류별 read 비용 (1억 회, M1 Pro, -O):

  strong read (let b = a)         : ~0.05 sec
                                    (alloc/release만, retain은 옵티마이저가 제거)

  unowned read (b.x 한 번 접근)   : ~0.08 sec
                                    (unowned_to_ref 변환 + 좀비 체크)

  weak read (b?.x 한 번 접근)     : ~0.40 sec
                                    (swift_weakLoadStrong runtime 호출
                                     + side table 인디렉션
                                     + 원자적 strong_retain + release)
                                    = 약 5~8배 느림

객체 메모리 풋프린트:
  strong만 가진 객체:       isa(8) + refCounts(8) = 16바이트 헤더
  unowned가 가리키는 객체:   동일 헤더 (unowned count는 같은 비트필드 안)
  weak이 가리키는 객체:      헤더 16 + side table(~48바이트 별도) ≈ 64바이트

언제 weak이 비싼가:
  핫 루프 안에서 weak 변수를 매번 읽는 경우 (예: SwiftUI의 weak self 클로저 캡처)
  → guard let strong = self else { return } 패턴으로 한 번만 변환해 재사용
```

---

## 🤔 트레이드오프

```
strong:
  ✅ 가장 빠름 (단순 retain/release)
  ✅ 안전 (옵셔널 처리 불필요)
  ❌ 순환 참조 가능
  쓰는 곳: 일반적인 소유 관계

weak:
  ✅ 안전 (dangling 불가능, 자동 nil)
  ✅ 객체 수명이 서로 독립적인 관계 표현 (delegate, parent ← → child)
  ❌ 옵셔널 처리 비용 (코드 복잡)
  ❌ 읽기 비용 (side table 인디렉션 + 원자 연산)
  ❌ 객체에 side table 강제 (메모리 풋프린트 증가)
  쓰는 곳: delegate, NotificationCenter observer, 양방향 관계의 한쪽

unowned:
  ✅ 빠름 (strong에 가까운 비용)
  ✅ 옵셔널 아님 (코드 깔끔)
  ❌ dangling 접근 시 크래시 (안전한 크래시지만 크래시는 크래시)
  ❌ 수명 보장이 컴파일러가 아닌 프로그래머의 약속
  쓰는 곳: child→parent에서 parent가 자기보다 먼저 죽지 않음이 *명백*할 때
           (closure에서 self 캡처가 self의 lifetime 안에 항상 포함될 때)

언제 unowned 대신 weak를 골라야 할까:
  부모 수명에 확신이 없을 때 → 무조건 weak (살짝 느려도 안전)
  delegate 패턴 (상대가 임의 시점에 deinit 가능) → weak
  엄밀한 수명 계약이 코드 구조에 박혀 있을 때 → unowned (예: 부모 init에서 받아 deinit까지 동일)

unowned(unsafe) — 거의 쓰지 말 것:
  좀비 체크 자체를 제거 → use-after-free 위험
  성능이 너무 절박할 때만, 그리고 수명 보장이 절대적일 때만
```

---

## 📌 핵심 정리

```
세 가지 참조의 카운트 영향
  strong   → strongCount += 1
  weak     → strongCount 안 건드림, side table의 weakCount += 1
  unowned  → strongCount 안 건드림, unownedCount += 1 (같은 헤더 비트필드)

weak이 옵셔널인 이유
  참조 대상이 풀리면 nil이 되어야 함 → 타입 시스템이 옵셔널 강제
  컴파일러는 weak var Type 형식을 거부

unowned dangling 동작
  unowned(safe, 기본): 좀비 객체 접근 시 즉시 트랩 (안전한 크래시)
  unowned(unsafe):    체크 없음, 그냥 use-after-free
  weak처럼 자동 nil이 되지 않음 — 약속 위반은 크래시로 응징

side table
  weak이 처음 등장할 때 lazily 할당
  객체 헤더 refCounts 비트필드가 side table 포인터로 전환
  weak 읽기는 항상 side table을 거침 → 인디렉션 + 원자 연산

성능 순서 (빠름→느림)
  strong (거의 0) ≈ unowned < weak (약 5~8배 비쌈)

다음 문서 예고
  04 → 순환 참조의 구조와 weak/unowned로 끊기
       Instruments Leaks로 누수 검출
       자기 자신 참조, 양방향, 다단계 사이클까지
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드에서 객체 `P`가 deinit되는 시점과 메모리가 dealloc되는 시점은 같은가, 다른가? 다르다면 그 사이에 무슨 상태인가?

```swift
class P { deinit { print("deinit P") } }
var strong: P? = P()
weak var w: P? = strong
strong = nil
print(w as Any)
```

**Q2.** `weak`와 `unowned`의 가장 본질적 차이는 "옵셔널이냐 아니냐"가 아니다. 그보다 더 근본적인 차이는 무엇인가? 메모리 레이아웃과 객체 수명 관리 관점에서 설명하라.

**Q3.** 100만 개 객체로 구성된 그래프에서 모든 child가 부모를 `weak`로 참조한다고 하자. 이를 `unowned`로 바꾸면 얻는 이득과 잃는 안전성은 각각 무엇인가? 어떤 상황에서 이 트레이드오프가 합리적인가?

> 💡 **해설**
>
> **Q1.** 시점이 *다르다*. `strong = nil`이 마지막 strong 참조를 풀고 strongCount가 0이 되면 deinit이 즉시 동기적으로 실행되어 "deinit P"가 출력된다. 그러나 이 시점에 weak 참조 `w`가 여전히 살아있으므로 객체 메모리 자체는 *아직 풀리지 않는다* — 객체는 "deinit은 끝났지만 메모리는 유지되는 좀비 상태"가 된다. side table의 `isDeinitialized` 플래그가 켜지고, `w`를 읽으면 nil이 반환된다. `w` 자체가 스코프를 벗어나거나 nil로 덮어쓰여 weakCount가 0이 되어야 비로소 객체 메모리가 dealloc된다. 좀비 상태의 메모리는 일반 멤버 변수 접근에는 사용할 수 없고(weak 변수가 nil 반환), 오직 side table만 살아있다. 이게 weak이 "안전한 자동 nil"을 제공할 수 있는 메커니즘이다.
>
> **Q2.** 본질적 차이는 "객체에 무엇을 강제하느냐"이다. unowned는 객체 헤더의 unowned 카운트 비트필드만 사용 — 객체 입장에서는 추가 메타데이터가 없고 좀비 상태로만 머무르며, 변수는 일반 포인터처럼 객체 주소를 직접 가진다. 반면 weak은 *객체 측에 side table 할당을 강제*한다. 객체 헤더의 refCounts 비트필드가 side table 포인터로 바뀌고, side table은 strong / unowned / weak 카운트와 isDeinitialized 플래그를 보관한다. 모든 weak 참조는 이 side table을 통한 간접 접근이고, 객체가 deinit되면 side table은 살려두면서 모든 weak에게 "이 객체는 죽었다"고 알리는 중앙 통보소 역할을 한다. 즉 unowned는 *변수 측 약속*(이 객체가 살아있을 거다)이고 weak은 *객체 측 추적*(나를 가리키는 weak들에게 알리겠다)이다. 그래서 weak이 안전한 대신 비싸다.
>
> **Q3.** 이득: weak 100만 개는 각 객체에 side table을 강제하므로 객체당 약 40~50바이트의 추가 메모리가 들고, 매번 읽기마다 swift_weakLoadStrong + 원자 retain/release가 발동된다. unowned로 바꾸면 (a) side table 할당이 사라져 메모리가 100만 × ~40바이트 ≈ 40MB 절약, (b) 부모 접근이 weak 대비 5~8배 빨라짐. 잃는 안전성: 부모가 자식보다 먼저 풀리면 자식이 부모를 만지는 순간 트랩 크래시. 따라서 이 트레이드오프가 합리적인 경우는 "부모와 자식의 수명이 구조적으로 결합되어 있어 부모가 먼저 죽을 가능성이 0"인 시나리오 — 예를 들어 게임 씬 그래프에서 부모 노드가 자식 노드의 lifetime을 완전히 포함하고, 자식이 트리에서 떨어져 나가는 경우 명시적으로 unowned 참조도 함께 정리하는 경우. 또는 immutable한 트리 구조 (한 번 만들어지면 통째로 같이 사라지는). 일반적인 GUI 위계나 동적 lifecycle이 있는 경우엔 weak가 정답이다 — 40MB 메모리보다 5~8배 비용보다 크래시가 훨씬 비싸다.

---

<div align="center">

**[⬅️ 이전: retain/release 삽입 시점](./02-insertion-points.md)** | **[다음: 순환 참조 ➡️](./04-retain-cycles.md)**

</div>
