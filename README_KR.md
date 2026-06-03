# Sovereign Metal — `metal-llama3-3b-q4km` v0.0.1

> English: [README.md](README.md)

Llama 3.2 3B (Q4_K_M) inference engine, hand-written for Apple **Metal**.
Talks straight to the Metal runtime — no PyTorch, no llama.cpp, no managed stack.

> 🍎 **macOS / Apple Silicon 전용.** Metal 빌드라 Apple Silicon Mac(MacBook / Mac mini /
> Studio, M1 이상)에서만 동작합니다. Intel Mac, Windows, Linux 에서는 **실행되지 않습니다.**

벤치마크(M4 Pro, llama.cpp 헤드투헤드)는 [`metal-llama3-3b-q4km-v0.0.1.md`](metal-llama3-3b-q4km-v0.0.1.md) 참고.

> 🌐 **언어 안내:** Llama-3.2-3B-Instruct-Q4_K_M 모델은 **영어를 제외한 모든 언어가
> 약합니다** — 영어 외 언어로는 답변이 어색하거나 틀릴 수 있습니다.
> **영어로 질문하면 가장 좋은 결과**를 얻습니다.

---

## 1. 모델 다운로드

```bash
curl -L -o Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q4_K_M.gguf
```

> 이 바이너리는 **Llama-3.2-3B-Instruct-Q4_K_M** 전용입니다 (1 binary = 1 model × 1 quant).
> 다른 아키텍처 GGUF 를 주면 fail-fast 합니다.

---

## 2. 실행

```bash
# ⚠️ 반드시 이 폴더 안에서 실행하세요 (아래 "알려진 제약" 참고)
cd <이 폴더>

./sovereign-metal-llama3 Llama-3.2-3B-Instruct-Q4_K_M.gguf
```

뜨고 나면 `> ` 프롬프트가 나오는 대화형 REPL 입니다. 질문을 입력하면 됩니다:

```
> What is 47 times 23?
```

---

## ⚠️ 알려진 제약 (v0.0.1) — metallib 경로 하드코딩

이건 **공개용 v0.0.1 데모 빌드**라 Metal 셰이더 라이브러리(`.metallib`) 경로가
바이너리에 **상대경로로 하드코딩**되어 있습니다:

```
out/sovereign-metal-llama3.metallib   ← CWD(현재 작업 디렉토리) 기준
```

따라서:

- **반드시 이 폴더를 현재 디렉토리(CWD)로 두고 실행해야 합니다.** 다른 곳에서
  `path/to/sovereign-metal-llama3 ...` 처럼 절대/상대 경로로 호출하면
  `out/sovereign-metal-llama3.metallib` 를 못 찾아 아래 에러가 납니다:

  ```
  [metal] ERROR: Failed to load metallib: library not found
  Backend init failed: error.LoadLibraryFailed
  ```

- 이 릴리스 폴더는 그 경로에 metallib 이 이미 배치돼 있습니다
  (`out/sovereign-metal-llama3.metallib`). 폴더를 옮기거나 복사할 때는
  **`out/` 하위 디렉토리째** 같이 옮기세요. metallib 하나만 떼어 옮기면 깨집니다.

- 만약 metallib 만 루트에 있고 `out/` 가 없다면, 한 번 만들어주면 됩니다:

  ```bash
  mkdir -p out
  cp sovereign-metal-llama3.metallib out/sovereign-metal-llama3.metallib
  ```

> 경로를 CWD 무관하게(실행파일 기준 / CLI 인자) 해석하는 건 다음 버전에서
> 정리할 예정입니다. v0.0.1 은 그냥 공개 데모라 위 규칙만 지키면 됩니다.
