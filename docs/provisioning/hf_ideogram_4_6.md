# Manual provisioning Ideogram 4.6

## Websites

- [ComfyUI tutorial](https://docs.comfy.org/tutorials/image/ideogram/ideogram-4-6)
- [ComfyUI model files and licence](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
- [Text encoder](https://huggingface.co/Comfy-Org/Qwen3-VL)
- [VAE](https://huggingface.co/Comfy-Org/flux2-dev)
- [Text-to-image workflow](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_ideogram_4_6_text_to_image.json)
- [Image-edit workflow](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_ideogram_4_6_image_edit.json)

## Requirements

Use ComfyUI 0.48.0 or newer. Accept the non-commercial licence in the gated Ideogram repository, then authenticate with an authorised Hugging Face account (`hf auth login` or an existing `HF_TOKEN`).

Both standard workflows need the diffusion model, text encoder, Magic Prompt LoRA and VAE below. INT8 ConvRot is the default for 24 GB VRAM. The optional DeepNeuralNerd encoder below already includes the Magic Prompt adapters and replaces the separate encoder and LoRA.

## Diffusion model: INT8 ConvRot

```bash
hf download ideogram-ai/Ideogram-4.6-dev-Comfy diffusion_models/ideogram_4.6_int8_convrot.safetensors \
--local-dir /workspace/ComfyUI/models/
```

## Text encoder: Qwen3-VL 8B INT8 ConvRot

```bash
hf download Comfy-Org/Qwen3-VL text_encoders/qwen3vl_8b_int8_convrot.safetensors \
--local-dir /workspace/ComfyUI/models/
```

## Magic Prompt LoRA

```bash
hf download ideogram-ai/Ideogram-4.6-dev-Comfy loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors \
--local-dir /workspace/ComfyUI/models/
```

## VAE

Use the VAE included in the official Ideogram Comfy repository, which has the matching `vae/` directory layout.

```bash
hf download ideogram-ai/Ideogram-4.6-dev-Comfy vae/flux2-vae.safetensors \
--local-dir /workspace/ComfyUI/models/
```

## Optional BF16 pair (80 GB VRAM)

Use these two files instead of the INT8 diffusion model and text encoder, and select both BF16 filenames in the workflow. Keep the same LoRA and VAE.

```bash
hf download ideogram-ai/Ideogram-4.6-dev-Comfy diffusion_models/ideogram_4.6_bf16.safetensors \
--local-dir /workspace/ComfyUI/models/
hf download ideogram-ai/Ideogram-4.6-dev-Comfy text_encoders/qwen3vl_8b_bf16.safetensors \
--local-dir /workspace/ComfyUI/models/
```

## Optional DeepNeuralNerd Heretic BF16 text encoder

[Model card](https://huggingface.co/DeepNeuralNerd/qwen3-vl-8b-uncensored-v2-ideogram-4.6-magic-prompt-heretic-ara-bf16).

Download this encoder instead of the standard Qwen3-VL encoder. Keep the Ideogram diffusion model and VAE; this option can be paired with the INT8 ConvRot diffusion model used in the private RunPod template.

```bash
hf download DeepNeuralNerd/qwen3-vl-8b-uncensored-v2-ideogram-4.6-magic-prompt-heretic-ara-bf16 \
  "qwen3_vl_8b_instruct_uncensored_v2-Magic Prompter-Heretic-bf16.safetensors" \
  --local-dir /workspace/ComfyUI/models/text_encoders/
```

In both workflows, select this filename in `CLIPLoader` and set its type to `ideogram4`. Bypass the Magic Prompt LoRA loader and connect the encoder directly to its consumers. Magic Prompt and Keep-Words adapters are already merged into these weights: do not download or apply the separate Magic Prompt LoRA for this option.

The encoder is BF16, approximately 17.5 GB, so the standard all-INT8 24 GB VRAM guidance does not apply to this combination. The publisher has not independently validated end-to-end generation with this checkpoint.

## Image-edit input

Use your own image or download the sample, then select it in the workflow's Load Image node:

```bash
mkdir -p /workspace/ComfyUI/input
curl -fL --retry 3 \
  https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/studio_portrait_young.png \
  -o /workspace/ComfyUI/input/studio_portrait_young.png
```
