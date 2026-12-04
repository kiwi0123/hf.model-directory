# hf.model-directory
## AI Models Directory

A messy but useful collection of open-weight models I’ve been looking at. Grouped by what they’re actually good at (or at least claim to be). Some models show up in more than one place because they do more than one thing.

Most of these can be found on [Hugging Face](https://huggingface.co/models). If you want to run them locally, [llama.cpp](https://github.com/ggml-org/llama.cpp) is still the main way for GGUF files.

---

### 1. General Purpose

The “just talk to it” models. Decent at everyday questions, light coding, explaining stuff, summarizing, etc. Nothing spectacular, but useful.

| Model | Size | Notes |
|---|---:|---|
| [Qwen3.5-4B](https://huggingface.co/ggml-org/Qwen3.5-4B-GGUF) | 4B | Surprisingly capable for the size |
| [Qwen3-8B](https://huggingface.co/models?search=Qwen3-8B-GGUF) | 8B | Solid all-rounder |
| [Gemma 4 E4B](https://huggingface.co/ggml-org/gemma-4-E4B-it-GGUF) | E4B | Instruction-tuned, works fine |
| [Llama 3.2 3B](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | 3B | Lightweight and chatty |
| [Phi-4-mini](https://huggingface.co/microsoft/Phi-4-mini-instruct) | 3.8B | Stronger reasoning than you’d expect at this size |
| [Mistral Nemo](https://huggingface.co/mistralai/Mistral-Nemo-Instruct-2407) | 12B | Still one of the better general models |
| [SmolLM3](https://huggingface.co/HuggingFaceTB/SmolLM3-3B) | 3B | Tiny but usable |

If I had to pick two: **Qwen3.5-4B** or **Qwen3-8B**.

---

### 2. Coding

Models that are actually useful for writing and debugging code instead of just vaguely understanding it.

| Model | Size | Notes |
|---|---:|---|
| [Qwen3-Coder-30B-A3B](https://huggingface.co/ggml-org/Qwen3-Coder-30B-A3B-Instruct-GGUF) | 30B | MoE coding model, pretty strong |
| [Qwen2.5-Coder-7B](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct) | 7B | Good balance for most people |
| [Qwen2.5-Coder-1.5B](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct) | 1.5B | Runs on almost anything |
| [Qwen2.5-Coder-32B](https://huggingface.co/Qwen/Qwen2.5-Coder-32B-Instruct) | 32B | When you want more power |
| [DeepSeek Coder V2 Lite](https://huggingface.co/deepseek-ai/DeepSeek-Coder-V2-Lite-Instruct) | 16B | MoE, solid at coding |

For smaller machines, **Qwen2.5-Coder-7B** is usually the sweet spot.

---

### 3. Reasoning / Math

Models that try harder at multi-step thinking and math instead of just blurting something out.

| Model | Size | Notes |
|---|---:|---|
| [DeepSeek R1 Distill Qwen 1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) | 1.5B | Tiny reasoning model |
| [DeepSeek R1 Distill Qwen 7B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-7B) | 7B | Noticeably better than the 1.5B |
| [DeepSeek R1 Distill Qwen 14B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-14B) | 14B | More headroom |
| [QwQ-32B](https://huggingface.co/Qwen/QwQ-32B) | 32B | Qwen’s reasoning-focused model |
| [Phi-4](https://huggingface.co/microsoft/phi-4) | 14B | Strong at math and logic |

I’d start with the **7B DeepSeek R1 distill** unless you have the hardware for something bigger.

---

### 4. Creative Writing

Models that don’t sound completely sterile when you ask them to write stories or dialogue.

| Model | Size | Notes |
|---|---:|---|
| [Mistral Nemo](https://huggingface.co/mistralai/Mistral-Nemo-Instruct-2407) | 12B | Still one of the better ones for this |
| [Qwen3-8B](https://huggingface.co/models?search=Qwen3-8B) | 8B | Surprisingly decent at creative stuff |
| [Llama 3.1 8B](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 8B | Works, but nothing special |
| [Gemma 3 12B](https://huggingface.co/google/gemma-3-12b-it) | 12B | Pretty good for writing |

**Mistral Nemo** or **Gemma 3 12B** if you care about prose quality.

---

### 5. Vision (Image Understanding)

Models that can look at pictures and answer questions about them.

| Model | Size | Notes |
|---|---:|---|
| [Qwen2.5-VL-3B](https://huggingface.co/ggml-org/Qwen2.5-VL-3B-Instruct-GGUF) | 3B | Small but useful |
| [Qwen2.5-VL-7B](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct) | 7B | Noticeably better |
| [Gemma 3 4B](https://huggingface.co/google/gemma-3-4b-it) | 4B | Multimodal |
| [SmolVLM2 2.2B](https://huggingface.co/ggml-org/SmolVLM2-2.2B-Instruct-GGUF) | 2.2B | Very lightweight |
| [InternVL3 8B](https://huggingface.co/OpenGVLab/InternVL3-8B) | 8B | Stronger image understanding |

For lower-end hardware, **Qwen2.5-VL-3B** is the practical choice.

---

### 6. Multilingual

Models that don’t completely fall apart the moment you leave English.

| Model | Size | Notes |
|---|---:|---|
| [Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) | 4B | Broad language coverage |
| [Aya Expanse 8B](https://huggingface.co/CohereForAI/aya-expanse-8b) | 8B | Built for multilingual use |
| [Aya Expanse 32B](https://huggingface.co/CohereForAI/aya-expanse-32b) | 32B | Bigger version of the above |
| [Llama 3.1 8B](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 8B | Decent multilingual support |
| [Gemma 3 4B](https://huggingface.co/google/gemma-3-4b-it) | 4B | Handles multiple languages okay |

**Aya Expanse 8B** is usually the better pick if multilingual is the main goal.

---

### 7. Speech-to-Text (STT)

Turning audio into text.

| Model | Notes |
|---|---|
| [Whisper Tiny](https://huggingface.co/openai/whisper-tiny) | Extremely light |
| [Whisper Base](https://huggingface.co/openai/whisper-base) | Still small |
| [Whisper Small](https://huggingface.co/openai/whisper-small) | Good compromise |
| [Whisper Medium](https://huggingface.co/openai/whisper-medium) | More accurate |
| [Whisper Large V3 Turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | Faster large model |
| [Qwen3-ASR](https://huggingface.co/ggml-org/Qwen3-ASR-1.7B-GGUF) | Another option |

Most people end up with **Whisper Small** or **Large V3 Turbo**.

---

### 8. Text-to-Speech (TTS)

Turning text into speech.

| Model | Notes |
|---|---|
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | Fast and local |
| [Piper Voices](https://huggingface.co/rhasspy/piper-voices) | Voice models for Piper |
| [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) | Lightweight neural TTS |
| [Qwen3-TTS](https://huggingface.co/collections/Qwen/qwen3-tts) | Qwen’s TTS family |

**Piper** is still the easiest if you just want something that works without drama.

---

### 9. Embeddings

For semantic search, retrieval, memory systems, etc.

| Model | Notes |
|---|---|
| [Qwen3 Embedding 0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | Small and multilingual |
| [Qwen3 Embedding 4B](https://huggingface.co/Qwen/Qwen3-Embedding-4B) | Bigger version |
| [Nomic Embed Text v1.5](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) | Solid general embeddings |
| [BGE Small EN v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5) | Lightweight English |
| [Multilingual E5 Large](https://huggingface.co/intfloat/multilingual-e5-large) | Multilingual |

For most local memory/RAG setups, **Qwen3 Embedding 0.6B** is enough.

---

### 10. Image Generation

| Model | Notes |
|---|---|
| [Stable Diffusion 1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) | Old but still runs on weak hardware |
| [Stable Diffusion XL](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | Higher quality, needs more VRAM |
| [FLUX.1 Schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) | Fast and good quality |

If your GPU is ancient, stick with **SD 1.5**.

---

### 11. OCR / Reading Documents

| Model | Notes |
|---|---|
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Still one of the more practical options |
| [TrOCR](https://huggingface.co/microsoft/trocr-base-printed) | Printed text |
| [Qwen2.5-VL](https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct) | Can handle documents as images |

**PaddleOCR** for normal OCR work.

---

### Useful Links

| Site | What it’s for |
|---|---|
| [Hugging Face Models](https://huggingface.co/models) | Finding models |
| [Hugging Face GGUF Search](https://huggingface.co/models?other=GGUF) | GGUF files specifically |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Running GGUF models |
| [Ollama](https://github.com/ollama/ollama) | Easier local LLM runner |
| [LM Studio](https://lmstudio.ai/) | GUI for local models |
| [Civitai](https://civitai.com/) | Image generation models |

---

### Quick notes

- GGUF is a **file format**, not a model. (Still somehow need to say this.)
- Q4 / Q5 / Q8 are just different quantization levels. Lower bits = less memory, usually some quality loss.
- Not every model has a GGUF version. Some only work in their original format.
- A lot of the bigger models are completely impractical on smaller machines.
- Always check the license before you do anything commercial with them.
- Some repos make you accept terms or log in before you can download.

This isn’t a ranked leaderboard. It’s just a starting point. Actual performance depends heavily on hardware, quantization, and how you prompt the thing.
