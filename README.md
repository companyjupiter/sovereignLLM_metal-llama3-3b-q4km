# Sovereign Metal — `metal-llama3-3b-q4km` v0.0.1

> 한국어 안내: [README_KR.md](README_KR.md)

Llama 3.2 3B (Q4_K_M) inference engine, hand-written for Apple **Metal**.
It talks straight to the Metal runtime — no PyTorch, no llama.cpp, no managed stack.

> 🍎 **macOS / Apple Silicon only.** This is a Metal build — it runs on Apple Silicon
> Macs (MacBook / Mac mini / Studio, M1 or later). It does **not** run on Intel Macs, MAC OS 26 > 
> xcode-select --install
> Windows, or Linux.

For the benchmark (M4 Pro, head-to-head vs llama.cpp), see
[`metal-llama3-3b-q4km-v0.0.1.md`](metal-llama3-3b-q4km-v0.0.1.md).

> 🌐 **Language note:** Llama-3.2-3B-Instruct-Q4_K_M is weak in every language
> except English — replies in other languages can be awkward or wrong.
> **Prompt it in English for the best results.**

---

## 1. Download the model

```bash
curl -L -o Llama-3.2-3B-Instruct-Q4_K_M.gguf \
  https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q4_K_M.gguf
```

> This binary is **Llama-3.2-3B-Instruct-Q4_K_M only** (1 binary = 1 model × 1 quant).
> Feeding it a GGUF of a different architecture fails fast.

---

## 2. Run

```bash
# ⚠️ Must be run from inside this folder (see "Known limitation" below)
cd <this folder>

./sovereign-metal-llama3 Llama-3.2-3B-Instruct-Q4_K_M.gguf
```

Once it's up you get an interactive `> ` REPL. Just type a prompt:

```
> What is 47 times 23?
```



