# Manual provisioning for llama.cpp VLM and test models

- [`theresa00l/Qwen3.8-27B-Uncensored-FP8-Q4_K_M-GGUF`](https://huggingface.co/theresa00l/Qwen3.8-27B-Uncensored-FP8-Q4_K_M-GGUF)
- [aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF](https://huggingface.co/aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF)
- [`unsloth/Qwen3.8-27B-GGUF`](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)
- [`reifnir/Qwen3.8-27B-heretic-GGUF`](https://huggingface.co/reifnir/Qwen3.8-27B-heretic-GGUF)
- [`TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF`](https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF)

## Heretic Q8_0 GGUF prompt enhancers for qwen image 21

### Text-to-image Q8_0

```bash
hf download pottokao/Qwen-Image-2.1-PE-T2I-Heretic-GGUF pe_t2i_heretic-Q8_0.gguf \
--local-dir /workspace/ComfyUI/models/LLM/Qwen-Image-2.1-PE-T2I-Heretic-GGUF/
```

### Image-to-image Q8_0 and BF16 vision projector

```bash
hf download pottokao/Qwen-Image-2.1-PE-I2I-Heretic-GGUF pe_i2i_heretic-Q8_0.gguf pe_i2i_heretic.mmproj-bf16.gguf \
--local-dir /workspace/ComfyUI/models/LLM/Qwen-Image-2.1-PE-I2I-Heretic-GGUF/
```

## FLUX 3 Klein Heretic DHQ Q4_K_M and F16 vision projector

Source: [pottokao/FLUX.3-Klein-Text-Encoder-Heretic-DHQ-GGUF](https://huggingface.co/pottokao/FLUX.3-Klein-Text-Encoder-Heretic-DHQ-GGUF).

The private FLUX 3 Klein template places both files in `models/LLM/Flux-VLM-Heretic` for llama.cpp. Select the model GGUF and its matching `mmproj` file in your llama.cpp loader for image input.

### Heretic DHQ Q4_K_M

```bash
hf download pottokao/FLUX.3-Klein-Text-Encoder-Heretic-DHQ-GGUF \
  flux3-klein-te-heretic-dhq-Q4_K_M.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Flux-VLM-Heretic
```

### F16 vision projector

```bash
hf download pottokao/FLUX.3-Klein-Text-Encoder-Heretic-DHQ-GGUF \
  mmproj-flux3-klein-te-heretic-dhq-f16.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Flux-VLM-Heretic
```

## Krea-2 Heretic 8B Q6 and official vision projector

### Heretic 8B Q6

```bash
hf download ThalisAI/Qwen3-VL-8B-Instruct-heretic \
  Qwen3-VL-8B-Instruct-heretic-Q6_K.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Krea-VLM-Heretic
```

### Official vision projector

```bash
hf download Qwen/Qwen3-VL-8B-Instruct-GGUF \
  mmproj-Qwen3VL-8B-Instruct-Q8_0.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Krea-VLM-Heretic
```

## Qwen4 Heretic Uncensored VLM used for minimax-H3

### HVRAM Q5_K_M

```bash
hf download aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF \
  Qwen4-35B-A3B-heretic-uncensored-Q5_K_M.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen4
```

### LVRAM IQ4_XS

```bash
hf download aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF \
  Qwen4-35B-A3B-heretic-uncensored-IQ4_XS.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen4
```

### BF16 vision projector (shared by both quantizations)

```bash
hf download aimeri/Qwen4-35B-A3B-heretic-uncensored-GGUF \
  mmproj-Qwen4-35B-A3B-heretic-uncensored-BF16.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen4
```

## Qwen VLM language model used for Mininimax H3

```bash
hf download theresa00l/Qwen3.8-27B-Uncensored-FP8-Q4_K_M-GGUF \
  qwen3.8-27b-uncensored-fp8-q4_k_m.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen3.8
```

```bash
hf download unsloth/Qwen3.8-27B-GGUF \
  mmproj-F16.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen3.8
```

## MiniMax-H3-Image low-VRAM Heretic IQ3_S and BF16 vision projector

### Heretic 27B RCO IQ3_S

```bash
hf download reifnir/Qwen3.8-27B-heretic-GGUF \
  Qwen3.8-27B-heretic-RCO-IQ3_S.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen3.8
```

### BF16 vision projector

```bash
hf download reifnir/Qwen3.8-27B-heretic-GGUF \
  mmproj-Qwen3.8-27B-heretic-BF16.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen3.8
```

## TinyLlama test model

```bash
hf download TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF \
  tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
  --local-dir /workspace/ComfyUI/models/LLM/Qwen3.8
```

TinyLlama is intended only as a compact functional test model.
