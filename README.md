<div align="center">

# 🟧 Swift Deep Dive

**"ARC는 가비지 컬렉터가 아니다 — 컴파일러가 retain/release를 코드에 끼워 넣을 뿐이다"**

<br/>

> *"Swift를 쓰는 것과, ARC가 언제 retain/release를 넣고 프로토콜이 어떻게 디스패치되는지 알고 설계하는 것은 다르다"*

ARC가 GC 없이 메모리를 결정적으로 관리하는 원리부터 값 타입의 COW, 프로토콜 지향 디스패치, 제네릭 특수화까지
**왜 이렇게 동작하는가** 라는 질문으로 Swift의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Swift](https://img.shields.io/badge/Swift-6.x-F05138?style=flat-square&logo=swift&logoColor=white)](https://swift.org)
[![Xcode](https://img.shields.io/badge/Xcode-16-1575F9?style=flat-square&logo=xcode&logoColor=white)](https://developer.apple.com/xcode/)
[![SIL](https://img.shields.io/badge/SIL-Inspector-FF9500?style=flat-square)](https://github.com/apple/swift/blob/main/docs/SIL.rst)
[![Docs](https://img.shields.io/badge/Docs-38개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

Swift 자료는 넘쳐납니다. 하지만 대부분은 **"어떻게 쓰나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "ARC가 메모리를 자동으로 관리합니다" | 컴파일러가 `retain`/`release`를 어디에 삽입하는지 *SIL 덤프*로 직접 보고, 최적화 시 어떻게 제거되는지 추적 |
| "순환 참조는 `weak`로 막으세요" | 강한 참조 카운트가 0이 되지 못하는 그래프를 *Instruments Leaks*로 보고, `weak`/`unowned`가 카운트 규칙을 어떻게 바꾸는지 |
| "struct는 값 타입, class는 참조 타입" | struct가 스택에 사는 조건, 박싱이 일어나는 경계, `Array`/`String`이 COW로 *복사를 미루는* 메커니즘을 직접 구현 |
| "프로토콜 지향 프로그래밍을 쓰세요" | 메서드 디스패치 4종(static·vtable·witness·objc_msgSend), `some` vs `any`의 SIL 차이를 *어셈블리로 비교* |
| "제네릭은 추상화 비용이 없습니다" | 단형화(specialization)가 *언제 발동하지 않는지*, `@inlinable`과 모듈 경계가 만드는 함정 |
| "Existential은 느립니다" | `any Protocol`이 *3워드 버퍼 + 메타데이터 + witness table*로 박싱되는 레이아웃, 큰 타입의 힙 박싱 비용 |
| 이론 나열 | 실행 가능한 코드 + SIL/어셈블리 덤프 + Instruments(Allocations·Leaks) + **retain/release 트래픽 실측** |

> **선행 학습 권장**: [Computer Architecture Deep Dive](https://github.com/dev-book-lab/computer-architecture-deep-dive) — 스택/힙·메모리 레이아웃·캐시. [Compiler Deep Dive](https://github.com/dev-book-lab/compiler-deep-dive) — 제네릭 특수화와 디스패치의 토대.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Memory Model](https://img.shields.io/badge/🔹_Ch1-Swift_메모리_모델-F05138?style=for-the-badge&logo=swift&logoColor=white)](./swift-memory-model/01-value-vs-reference.md)
[![ARC](https://img.shields.io/badge/🔹_Ch2-ARC_원리-F05138?style=for-the-badge&logo=swift&logoColor=white)](./arc-deep-dive/01-arc-principle.md)
[![COW](https://img.shields.io/badge/🔹_Ch3-값_타입과_COW-FF9500?style=for-the-badge)](./value-type-and-cow/01-value-semantics.md)
[![Dispatch](https://img.shields.io/badge/🔹_Ch4-디스패치_4종-007AFF?style=for-the-badge)](./protocol-and-dispatch/01-protocol-oriented.md)
[![Generics](https://img.shields.io/badge/🔹_Ch5-제네릭_특수화-5856D6?style=for-the-badge)](./generics-specialization/01-generics-basic.md)
[![Language](https://img.shields.io/badge/🔹_Ch6-언어_기능_내부-AF52DE?style=for-the-badge)](./language-internals/01-optional.md)
[![Performance](https://img.shields.io/badge/🔹_Ch7-SIL과_도구-34C759?style=for-the-badge)](./performance-and-tools/01-reading-sil.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: Swift 메모리 모델

> **핵심 질문:** struct는 정말 항상 스택에 사는가? 박싱은 언제 일어나는가?

<details>
<summary><b>값/참조 타입, 메모리 레이아웃, 인라인 vs 박싱, mutating, 메모리 안전까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 값 vs 참조 타입](./swift-memory-model/01-value-vs-reference.md) | struct/enum(값)과 class(참조)의 복사 의미론, *대입과 인자 전달*에서 일어나는 일, 정체성(identity)의 유무 |
| [02. 메모리 레이아웃](./swift-memory-model/02-memory-layout.md) | `MemoryLayout<T>`로 크기·정렬·stride 확인, struct가 *스택에 사는 조건*과 힙으로 escape하는 시나리오 |
| [03. 인라인 vs 박싱](./swift-memory-model/03-inline-vs-boxing.md) | 작은 값의 인라인 저장, 큰 값/프로토콜의 *3워드 existential container* 또는 힙 박싱, 박싱 임계점 |
| [04. mutating과 in-out](./swift-memory-model/04-mutating-and-inout.md) | 값 타입이 자신을 변경하는 메커니즘(`mutating`), `inout` 파라미터의 *copy-in/copy-out 의미론*과 보장 |
| [05. 메모리 안전](./swift-memory-model/05-memory-safety.md) | *exclusive access* 규칙, 같은 메모리에 대한 동시 접근 검사가 컴파일·런타임에서 동작하는 방식 |

</details>

<br/>

### 🔹 Chapter 2: ARC 완전 분해

> **핵심 질문:** GC 없이 컴파일러가 어떻게 메모리를 결정적으로 해제하는가?

<details>
<summary><b>ARC 원리부터 retain/release 삽입, 순환 참조, 클로저 캡처, 성능 최적화까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. ARC 원리](./arc-deep-dive/01-arc-principle.md) | 컴파일러가 `retain`/`release`를 *코드에 삽입*해 GC 없이 결정적으로 해제하는 원리, GC와의 본질적 차이 |
| [02. retain/release 삽입 시점](./arc-deep-dive/02-insertion-points.md) | 어떤 지점에 어떤 카운트 조작이 들어가는지 *SIL 덤프*로 직접 확인, 함수 진입/탈출·대입·인자 전달 규칙 |
| [03. strong / weak / unowned](./arc-deep-dive/03-strong-weak-unowned.md) | 세 가지 참조 종류가 *카운트에 미치는 영향*, weak가 옵셔널이 되는 이유, unowned가 dangling일 때의 동작 |
| [04. 순환 참조](./arc-deep-dive/04-retain-cycles.md) | 강한 참조 그래프가 *카운트 0이 되지 못하는 구조*, weak/unowned로 끊는 방법, Instruments Leaks로 검출 |
| [05. 클로저 캡처](./arc-deep-dive/05-closure-capture.md) | 클로저가 `self`를 *강하게 잡는 함정*, `[weak self]` capture list, escape 여부에 따른 캡처 차이 |
| [06. ARC 성능](./arc-deep-dive/06-arc-performance.md) | retain/release의 *원자적 연산 비용*, 컴파일러가 redundant ARC 트래픽을 제거하는 최적화(`-O`) |

</details>

<br/>

### 🔹 Chapter 3: 값 타입과 COW

> **핵심 질문:** Array를 복사해도 빠른 이유는 무엇인가? COW는 어떻게 안전과 성능을 동시에 잡는가?

<details>
<summary><b>값 의미론, Copy-on-Write, 직접 구현, struct vs class 결정까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 값 의미론](./value-type-and-cow/01-value-semantics.md) | 복사 시 *독립성*이 보장하는 안전, 공유 상태가 없을 때 사라지는 동시성 문제, 함수형 사고와의 연결 |
| [02. Copy-on-Write](./value-type-and-cow/02-copy-on-write.md) | `Array`/`String`/`Dictionary`가 대입 시 *버퍼를 공유*하다가 쓰기 시점에만 복사하는 구조, retain 카운트 기반 판정 |
| [03. COW 직접 구현](./value-type-and-cow/03-implementing-cow.md) | `isKnownUniquelyReferenced(&ref)`로 *커스텀 COW 타입*을 만드는 패턴, 내부 클래스 래핑 기법 |
| [04. 값 타입 성능](./value-type-and-cow/04-value-type-performance.md) | 복사 비용 vs 참조 비용의 분기점, *언제 struct가 class보다 빠른가*, 캐시 친화성과의 관계 |
| [05. struct vs class 결정](./value-type-and-cow/05-struct-vs-class.md) | 정체성·공유·상속·관찰성 기준으로 *선택의 의사결정 트리*, Apple 공식 가이드라인과 실전 적용 |

</details>

<br/>

### 🔹 Chapter 4: 프로토콜과 디스패치

> **핵심 질문:** `some`과 `any`는 SIL에서 정확히 무엇이 다른가? Witness Table은 어떻게 동작하는가?

<details>
<summary><b>POP, 디스패치 4종, Witness Table, Existential, some vs any, 측정까지 (7개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 프로토콜 지향](./protocol-and-dispatch/01-protocol-oriented.md) | 상속 대신 *프로토콜 + 익스텐션*으로 조합하는 POP 철학, 다이아몬드 상속 문제가 사라지는 이유 |
| [02. 메서드 디스패치 4종](./protocol-and-dispatch/02-dispatch-types.md) | static·vtable·witness table·`objc_msgSend`의 *성능과 동작 비교*, 각 디스패치가 발생하는 조건 |
| [03. Witness Table](./protocol-and-dispatch/03-witness-table.md) | 프로토콜 메서드 호출이 *witness table을 통한 간접 분기*가 되는 메커니즘, conformance마다 만들어지는 테이블 |
| [04. Existential Container](./protocol-and-dispatch/04-existential-container.md) | `any Protocol`의 *3워드 buffer + value witness + protocol witness* 레이아웃, 큰 타입의 힙 박싱 비용 |
| [05. some vs any](./protocol-and-dispatch/05-some-vs-any.md) | 불투명 반환 타입(`some`)이 *정적 디스패치*로 풀리고, `any`가 *동적 박싱*되는 SIL 차이를 직접 비교 |
| [06. 프로토콜 익스텐션 디스패치](./protocol-and-dispatch/06-extension-dispatch.md) | 프로토콜 요구사항과 익스텐션 기본 구현의 *디스패치 분기점*, 기본 구현이 정적 디스패치라 *오버라이드되지 않는* 함정 |
| [07. 디스패치 측정](./protocol-and-dispatch/07-measuring-dispatch.md) | SIL/어셈블리에서 *어떤 디스패치가 발동되었는지* 식별하는 방법, JMH식 마이크로벤치로 비용 정량화 |

</details>

<br/>

### 🔹 Chapter 5: 제네릭과 특수화

> **핵심 질문:** 제네릭이 zero-cost가 되는 조건은 무엇인가? 언제 특수화가 깨지는가?

<details>
<summary><b>제네릭 기본, 단형화, vs Existential, associatedtype, 성능까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 제네릭 기본](./generics-specialization/01-generics-basic.md) | 타입 파라미터와 프로토콜 제약, *where 절*, 제네릭이 컴파일 타임에 타입을 검사하는 메커니즘 |
| [02. 단형화(Specialization)](./generics-specialization/02-monomorphization.md) | 컴파일러가 타입별로 *특수화된 함수를 생성*해 zero-cost를 달성하는 방식, SIL `[specialized]` 어트리뷰트 |
| [03. 제네릭 vs Existential](./generics-specialization/03-generic-vs-existential.md) | 정적 특수화(`<T: P>`)와 동적 박싱(`any P`)의 *트레이드오프*, 컬렉션·반환 타입에서의 선택 기준 |
| [04. associatedtype](./generics-specialization/04-associatedtype.md) | 프로토콜의 *연관 타입*(PAT)이 만드는 제약, "Self or associated type" 사용 시 existential 불가의 역사적 이유 |
| [05. 제네릭 성능](./generics-specialization/05-generic-performance.md) | 모듈 경계에서 *특수화가 발생하지 않는* 시나리오, `@inlinable`/`@usableFromInline`/`@_specialize`로 강제하는 방법 |

</details>

<br/>

### 🔹 Chapter 6: 언어 기능 내부

> **핵심 질문:** 옵셔널·enum·에러는 메모리에서 정확히 무엇인가?

<details>
<summary><b>옵셔널, enum, 에러 처리, 클로저, property wrapper, 메타타입까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 옵셔널](./language-internals/01-optional.md) | `Optional<T>`가 *enum 기반*이라는 사실, 옵셔널 체이닝의 박싱 비용, 옵셔널 nil의 메모리 표현(*spare bits*) |
| [02. enum과 패턴 매칭](./language-internals/02-enum-and-pattern.md) | 연관 값(payload)의 메모리 레이아웃, 태그 + 페이로드의 *공용체 표현*, 패턴 매칭이 컴파일되는 결과 |
| [03. 에러 처리](./language-internals/03-error-handling.md) | `throws`가 ABI 차원에서 *오류 레지스터*를 통과시키는 방식, `Result`와의 비교, typed throws (Swift 6) |
| [04. 클로저](./language-internals/04-closures.md) | 클로저의 *컨텍스트 할당*, escape vs non-escape, 캡처된 변수가 힙으로 옮겨가는 시점 |
| [05. property wrapper / result builder](./language-internals/05-wrapper-and-builder.md) | `@propertyWrapper`가 *컴파일 시 변환*되는 결과, SwiftUI의 `@State`/`@Binding` 내부, `@resultBuilder` DSL |
| [06. 메타타입과 미러](./language-internals/06-metatype-and-mirror.md) | `T.self`·`type(of:)`가 만드는 *메타타입 객체*, `Mirror`를 통한 리플렉션의 성능 비용 |

</details>

<br/>

### 🔹 Chapter 7: 성능과 도구

> **핵심 질문:** 느린/누수 코드를 SIL과 Instruments로 어떻게 진단하는가?

<details>
<summary><b>SIL 읽기, 최적화, Instruments, 종합 진단까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. SIL 읽기](./performance-and-tools/01-reading-sil.md) | Swift Intermediate Language의 구조, `swiftc -emit-sil`로 *retain/release·디스패치·특수화*를 눈으로 확인하는 방법 |
| [02. 최적화](./performance-and-tools/02-optimization.md) | `-O`/`-Osize`의 효과, 인라인·특수화·ARC 제거·SROA가 *최적화 SIL에서 어떻게 나타나는지* 직접 비교 |
| [03. Instruments](./performance-and-tools/03-instruments.md) | *Allocations*로 힙 할당 추적, *Leaks*로 순환 참조 검출, *Time Profiler*로 핫스팟·ARC 트래픽 측정 |
| [04. 종합 — 진단부터 수정까지](./performance-and-tools/04-diagnose-and-fix.md) | 느린/누수 코드를 *SIL + Instruments*로 진단한 뒤 값 타입 전환·existential 제거·캡처 정리로 수정하는 워크플로우 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "ARC가 언제 메모리를 푸는지" 정확히 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 값/참조와 ARC 삽입**
```
Ch1-01  값 vs 참조 타입
Ch1-02  메모리 레이아웃
Ch2-01  ARC 원리
Ch2-02  retain/release 삽입 시점  (SIL로 직접 확인)
```

**Week 2 — 순환 참조와 클로저**
```
Ch2-03  strong / weak / unowned
Ch2-04  순환 참조  (Instruments Leaks)
Ch2-05  클로저 캡처  ([weak self] 패턴)
Ch2-06  ARC 성능
```

</details>

<details>
<summary><b>🔵 Swift 내부를 원리로 이해하고 싶은 개발자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — Swift 메모리 모델
Week 2  Chapter 2 전체 — ARC 완전 분해
Week 3  Chapter 3 전체 — 값 타입과 COW
Week 4  Chapter 4 전체 — 프로토콜과 디스패치
Week 5  Chapter 5 전체 — 제네릭과 특수화
Week 6  Chapter 6 전체 — 언어 기능 내부
Week 7  Chapter 7 전체 — 성능과 도구
```

</details>

<details>
<summary><b>🔴 프로토콜·제네릭 디스패치를 마스터하려는 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (SIL/어셈블리를 손으로 비교하며 진행)

Step 1  Ch1-03     인라인 vs 박싱 — existential의 토대
Step 2  Ch4-01     프로토콜 지향 철학
Step 3  Ch4-02~03  디스패치 4종과 Witness Table
Step 4  Ch4-04     Existential Container 레이아웃
Step 5  Ch4-05     some vs any  (SIL 차이를 직접 비교)
Step 6  Ch4-06~07  익스텐션 함정과 측정
Step 7  Ch5-02~03  단형화와 제네릭 vs Existential
Step 8  Ch5-05     특수화가 깨지는 시나리오와 회피

각 문서의 "📊 측정" 섹션에서 디스패치별 호출 비용과 메모리 비교를 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | SIL 덤프 + 어셈블리 + Swift 컴파일러 소스 추적 |
| 💻 **실전 실험** | 실행 가능한 코드 + `swiftc -emit-sil` + Instruments 화면 |
| 📊 **측정** | retain/release 트래픽 비교 / 디스패치별 벤치마크 / 메모리 footprint |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker(Linux Swift)도 가능하지만, 핵심은 **SIL 덤프 + Instruments**입니다. macOS + Xcode 권장.

```dockerfile
# 선택 — Linux에서도 SIL·어셈블리 관찰 가능
FROM swift:6-jammy
```

```bash
# 핵심 검증 도구 1 — retain/release를 눈으로 보기
swiftc -emit-sil demo.swift | swift demangle
# → strong_retain, strong_release 인스트럭션이 *어디에* 삽입되는지 확인

# 핵심 검증 도구 2 — 최적화 후의 SIL
swiftc -emit-sil -O demo.swift | swift demangle
# → 컴파일러가 redundant ARC를 제거한 결과

# 핵심 검증 도구 3 — 어셈블리 (디스패치 비교)
swiftc -emit-assembly -O demo.swift
# → some/generic = 직접 호출(call), any = witness_method(간접 분기)

# 핵심 검증 도구 4 — Instruments (macOS + Xcode)
#   Allocations: 힙 할당과 COW 복사 추적
#   Leaks: 순환 참조 검출
#   Time Profiler: 핫스팟과 ARC 트래픽 비율

# 핵심 검증 도구 5 — MemoryLayout
print(MemoryLayout<MyStruct>.size, .stride, .alignment)
# → 인라인 vs 박싱 임계점 직접 측정
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  computer-architecture-deep-dive   → 스택/힙·메모리 레이아웃·캐시 (ARC가 무엇을 다루는지의 토대)
  compiler-deep-dive                → 제네릭 특수화·디스패치·SIL의 토대

🤝 시너지
  rust-deep-dive                    → 소유권(컴파일타임)과 ARC(런타임 카운트)의 대조
  objc-runtime-deep-dive            → ARC의 뿌리 — message dispatch와 NSObject
  swift-concurrency-deep-dive       → Actor·Sendable·structured concurrency
  ios-lifecycle-deep-dive           → Instruments 실측·UIKit/SwiftUI 메모리 패턴

🧬 수렴 (메모리 관리 모델의 비교)
  memory-management-compared        → ARC ↔ GC ↔ Rust 소유권
                                      (이 레포가 ARC를 대표하는 자리)
```

---

## 🙏 Reference

- [The Swift Programming Language (공식)](https://docs.swift.org/swift-book/)
- [Swift Standard Library — apple/swift](https://github.com/apple/swift)
- [SIL Reference](https://github.com/apple/swift/blob/main/docs/SIL.rst)
- ["Understanding Swift Performance" — WWDC16](https://developer.apple.com/videos/play/wwdc2016/416/) (값/참조·디스패치 핵심)
- ["Embrace Swift Generics" — WWDC22](https://developer.apple.com/videos/play/wwdc2022/110352/)
- ["Visualize and optimize Swift concurrency" — WWDC22](https://developer.apple.com/videos/play/wwdc2022/110350/)
- *Advanced Swift* — Chris Eidhof, Ole Begemann, Florian Kugler (objc.io)
- [Swift Evolution Proposals](https://github.com/apple/swift-evolution)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"Swift를 쓰는 것과, ARC·디스패치가 코드에 무엇을 끼워 넣는지 아는 것은 다르다"**

</div>
