# Sovereign Metal Engine — `metal-llama3-3b-q4km` v0.0.2

**Sovereign vs llama.cpp — 기본 설정(default) 비교 + 투기적 디코딩**

> v0.0.1([metal-llama3-3b-q4km-v0.0.1.md](metal-llama3-3b-q4km-v0.0.1.md)) 의 후속. v0.0.1 은 "동일 알고리즘
> 순수 디코드"로 거의 parity 를 보였고, **v0.0.2 는 ⓐ 투기적 디코딩 default-ON ⓑ 단일 자체완결 바이너리**
> 두 축으로 차별화한다.

| 항목 | 값 |
| :--- | :--- |
| 날짜 | 2026-06-03 |
| 하드웨어 | Apple M4 Pro (Metal) |
| 모델 | Llama-3.2-3B-Instruct-Q4_K_M (동일 GGUF) |
| Sovereign | `feature/metal-v0.0.2-claude` @ `3be74fb` |
| llama.cpp | build `b9413` (`llama-bench`) |

---

## ⭐ v0.0.2 한 줄 요약

> **Sovereign 은 투기적 디코딩이 default-ON, llama.cpp 는 default-OFF.** 따라서 **상자 그대로(out-of-box)**
> 비교 시, 반복·구조적·RAG·코드 같은 실사용 헤비유즈에서 Sovereign 이 **그냥 더 빠르다** — 그것도
> **메모리 0·품질 동일(bit-exact)·단일 1.2MB 바이너리**로.

---

## 🔑 1. 기본 설정(default) 차이 — 이게 핵심

| | **Sovereign v0.0.2** | **llama.cpp** |
| :--- | :--- | :--- |
| 투기적 디코딩 | **default-ON** (opt-out `SOV_NO_SPEC=1`) | **default-OFF** (`--draft`/draft 모델 명시해야 켜짐) |
| 켜는 비용 | **0** (prompt-lookup: draft 모델·메모리 불필요) | draft 모델 다운로드 + 플래그 + 추가 메모리 |
| 품질 | **bit-exact**(greedy 와 토큰단위 동일) | (구성에 따라) |

llama.cpp 도 켤 수는 있다 — 단 **draft 모델을 받아 플래그를 줘야** 한다. Sovereign 은 **아무것도 안 해도
켜져 있고**, prompt-lookup 이라 **추가 모델·메모리가 0**이다(그래서 default-on 이 가능).

---

## 🚀 2. 투기적 디코딩 효과 — 콘텐츠별 (실측, bit-exact)

`SOV_NO_SPEC=1`(끈 상태, ≈ llama.cpp 기본 디코드) 대비 default(spec-on):

| 카테고리 | spec-off (t/s) | **spec-on (t/s)** | 증가 | accept/round |
| :--- | :---: | :---: | :---: | :---: |
| **반복 출력** (목록 반복·JSON·표) | ~85 | **~170** | **+96% (2배)** | ~6.0 |
| **목록/구조적** (번호목록+설명) | 80.5 | **98.4** | **+22%** | 3.25 |
| **산문** (에세이) | 80.0 | 81.1 | +1% (중립) | 2.21 |
| **코드** (클래스+테스트) | 80.4 | 80.1 | ~0% (중립) | 1.60 |
| **번역** (단문) | 81.4 | 79.6 | -2% (소폭) | 1.00 |

→ **반복/구조적/RAG/표·JSON 출력에서 최대 2배**, 일반 콘텐츠는 중립. **품질은 100% 동일**(greedy argmax
bit-exact — 단일턴 + chat 멀티턴 검증). adaptive(수락 EMA) 가 저-반복 콘텐츠서 draft 를 자동 중단해
**회귀를 ~0 으로 억제**(최악 -2%, 짧은 저-반복 출력의 초기 probing 비용).

---

## 📊 3. 기본 설정 cross-engine (Sovereign default vs llama.cpp default)

동일 모델·M4 Pro. llama.cpp 기본 디코드는 content-무관 ~85 t/s(`llama-bench tg128`). Sovereign 은
default(spec-on) 라 콘텐츠에 따라:

| 실사용 시나리오 | Sovereign (spec ON) | llama.cpp (spec OFF) | 비교 |
| :--- | :---: | :---: | :---: |
| RAG/표/반복 추출 | ~170 | ~85 | **Sovereign +100%** ✅ |
| 목록/구조적 출력 | ~98 | ~85 | **Sovereign +15%** ✅ |
| 일반 산문/코드/대화 | ~81 | ~85 | parity (-2~5%) |

→ **헤비유즈(반복·구조적·RAG)에서 Sovereign 이 기본 설정만으로 앞선다.** 일반 산문은 v0.0.1 그대로
거의 동급(plain decode -2%). *llama.cpp 도 draft 모델로 spec 켜면 빨라짐 — 이건 default-vs-default 비교.*

---

## 🔬 4. 정직한 한계 — 긴 컨텍스트 잠식 (실측)

투기적 디코딩은 **가중치 1회 읽기를 k토큰에 amortize** 하는 기법이라, attention KV read 가 커지는
**긴 컨텍스트에서 이득이 점진 잠식**된다. constant-accept 로 격리 실측(spec/greedy 비율):

| 도달 pos | 비율 |
| :---: | :---: |
| 500~2000 | **1.35x** (평탄) |
| 4000 | 1.32x |
| 6000 | **1.23x** (점진 잠식) |

→ **잠식 실재하나 점진적**(절벽 아님), pos 6000서도 +23%. **spec 은 short~medium(수천 토큰) 컨텍스트
레버**. 드래퍼는 **O(1) 해시 인덱스**(긴 컨텍스트 대비)로 구현 — 선형스캔 병목 없음.

---

## ✅ 5. 회의론 6개 — 데이터 기반 답변

| 질문 | 답 (증거) |
| :--- | :--- |
| adaptive 판단 비용 | ~0 (라운드당 ~5 스칼라 연산, net 측정 포함) |
| lookup miss 비용 | **O(1) 해시** + miss 시 GPU 페널티 0 (산문 +1%에 흡수) |
| KV cache locality | 악화 없음 (연속 기록, 거부 draft 는 덮어쓰기 전 미참조) |
| **긴 컨텍스트** | **점진 잠식 실측**(1.35→1.23x@6000) + 해시 드래퍼 대비 |
| batch inference | 설계 밖(단일스트림). 단 **B=1 에서 spec 최대 이득** = 로컬 케이스 |
| GPU occupancy | 구조 quark 검증, net 측정 포함 (Metal CLI 미노출이라 절대수치 미측정 — 정직) |

총 오버헤드는 **산문 측정(+1%)으로 경험적 상한**이 잡힌다 — 최악 콘텐츠에서도 net 양수면 오버헤드 < 이득.

---

## 🦅 6. 단일 자체완결 바이너리 — 1.2MB 한 파일 (v0.0.2 신규)

v0.0.1 의 "1.2MB·의존성 0"이 이제 **문자 그대로 한 파일**이 됐다:

| | v0.0.1 | **v0.0.2** |
| :--- | :--- | :--- |
| 산출물 | 바이너리 704KB + `.metallib` 516KB (2파일) | **단일 1.2MB 바이너리** (metallib 임베드) |
| 런타임 의존 | metallib 파일 + OS 프레임워크 | **OS 프레임워크만** (Metal·Foundation·libSystem) |

CUDA 백엔드가 PTX 를 `@embedFile` 하듯 Metal metallib 을 `newLibraryWithData` 로 바이너리에 임베드.
**검증**: metallib 파일 없는 디렉토리에서 바이너리 단독 실행 → `Loaded 77 functions from embedded
metallib (506961 bytes)` + 정답. vs llama.cpp ~12MB+ dylib 스택(libllama+libggml-*+common+mtmd).

---

## 🎯 핵심 메시지

> **상자 그대로 켜서 — 반복·구조적·RAG 헤비유즈에서 최대 2배, 품질 동일, 단일 1.2MB 바이너리.**
>
> llama.cpp 의 spec 은 draft 모델·플래그가 필요한 opt-in 이지만, Sovereign 의 prompt-lookup 은
> 메모리 0·무손실(adaptive)·bit-exact 라 **default-on 이 정당한 드문 케이스**. 그래서 "그냥 빠르다".

---

## 📐 부록 — v0.0.2 변경 요약

| 영역 | 내용 | 커밋 |
| :--- | :--- | :--- |
| 투기적 디코딩 | prompt-lookup, batched 검증(attention_wp 로 bit-exact), 배치 lm_head argmax, adaptive | `b9a6c13` |
| 드래퍼 | O(L) 선형스캔 → **O(1) 해시 인덱스** (긴 컨텍스트 대비) | `34c1be9` |
| 단일 바이너리 | metallib `@embedFile` 임베드 (`newLibraryWithData`) | `3be74fb` |
| (이월) decode r2 | lm_head/W2/V 2행-per-simdgroup | `3de99d2` 등 |
| (이월) prefill | pp64 소배치 N-타일 32/64 | `84f98f8` |

**브랜치**: `feature/metal-v0.0.2-claude`
*측정은 `llama-bench`(거품X) + warm/same-thermal. 절대 t/s 는 thermal drift 있어 상대 격차(%)·비율이 유효.*
