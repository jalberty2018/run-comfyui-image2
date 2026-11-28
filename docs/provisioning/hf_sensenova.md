# Manual provisioning SenseNova U1.6

## Websites

- [Native ComfyUI implementation: PR #15922](https://github.com/Comfy-Org/ComfyUI/pull/15922)
- [Official SenseNova U1.6 model](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT)
- [Official SenseNova U1.6 LoRAs](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT-LoRAs)
- [Official ComfyUI checkpoint and LoRA](https://huggingface.co/Comfy-Org/SenseNova-U1)
- [Official text-to-image workflow](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_sensenova_u16_t2i.json)
- [Official image-editing workflow](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_sensenova_u16_image_edit.json)

SenseNova U1.6 requires ComfyUI v0.46.0 or newer.

## Checkpoint: BF16

```bash
hf download Comfy-Org/SenseNova-U1 checkpoints/sensenova_u1.6_8b_mot_bf16.safetensors \
--local-dir /workspace/ComfyUI/models/
```

## Optional distilled LoRA

```bash
hf download Comfy-Org/SenseNova-U1 loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors \
--local-dir /workspace/ComfyUI/models/
```
