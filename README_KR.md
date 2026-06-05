# Sovereign Metal — `metal-llama3-3b-q4km` v0.0.1

> English: [README.md](README.md)

Llama 3.2 3B (Q4_K_M) inference engine, hand-written for Apple **Metal**.
Talks straight to the Metal runtime — no PyTorch, no llama.cpp, no managed stack.

> 🍎 **macOS / Apple Silicon 전용.** Metal 빌드라 Apple Silicon Mac(MacBook / Mac mini /
> Studio, M1 이상)에서만 동작합니다. Intel Mac, Windows, Linux 에서는 **실행되지 않습니다.**

벤치마크(M4 Pro, llama.cpp 헤드투헤드)는 [`metal-llama3-3b-q4km-v0.0.1.md`](metal-llama3-3b-q4km-v0.0.2.md) 참고.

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

./sovereign-metal-llama3-3b-q4km-3b-q4km Llama-3.2-3B-Instruct-Q4_K_M.gguf
```

뜨고 나면 `> ` 프롬프트가 나오는 대화형 REPL 입니다. 질문을 입력하면 됩니다:

```
> What is 47 times 23?
```

---

## ⚠️ 알려진 제약 (v0.0.1) — metallib 경로 하드코딩

MAC OS 26.0 이상(Metal4.0)
