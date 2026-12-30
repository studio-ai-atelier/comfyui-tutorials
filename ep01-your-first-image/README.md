# Episode 1: Your first image

In this episode we start with an empty ComfyUI canvas and build a workflow that turns a sentence into a picture. The example is a fluffy orange cat on a windowsill. We load the model files, write a prompt, set the image size, go through every KSampler setting, and then preview and save the result. After that we make the same picture with Anima. Krea 2 Turbo gives something closer to a photo, while Anima looks more like an illustration.

Both workflows use only the nodes that come with ComfyUI. You don't need custom nodes or LoRAs. Use an up-to-date version of ComfyUI if either workflow complains about a missing node or model type.

| Krea 2 Turbo | Anima Base v1.0 |
|---|---|
| ![Cat made with Krea 2 Turbo](images/krea2turbo_cat_seed1234.png) | ![Cat made with Anima Base](images/anima_cat_seed1234.png) |

## Workflows

- [`HA_tutorial1_Krea2Turbo_text_to_image.json`](HA_tutorial1_Krea2Turbo_text_to_image.json)
- [`HA_tutorial1b_Anima_text_to_image.json`](HA_tutorial1b_Anima_text_to_image.json)

## Download the models

Put each file in the folder shown below. Restart ComfyUI or refresh the page afterwards so the files show up in the loader nodes.

### Krea 2 Turbo

Models are from the [Comfy-Org Krea 2 repository](https://huggingface.co/Comfy-Org/Krea-2). See also the [official ComfyUI Krea 2 guide](https://docs.comfy.org/tutorials/image/krea/krea-2).

| File | Folder |
|---|---|
| [krea2_turbo_bf16.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_bf16.safetensors) (26.3 GB) | `ComfyUI/models/diffusion_models` |
| [qwen3vl_4b_bf16.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_bf16.safetensors) (8.9 GB) | `ComfyUI/models/text_encoders` |
| [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors) | `ComfyUI/models/vae` |

The text encoder type is `krea2`.

If your graphics card has less memory, download these smaller files instead of the two bf16 files above and select them in the same loader nodes:

| File | Folder |
|---|---|
| [krea2_turbo_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_fp8_scaled.safetensors) (13.1 GB) | `ComfyUI/models/diffusion_models` |
| [qwen3vl_4b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors) (5.2 GB) | `ComfyUI/models/text_encoders` |

### Anima Base v1.0

Models are from [CircleStone Labs' Anima repository](https://huggingface.co/circlestone-labs/Anima).

| File | Folder |
|---|---|
| [anima-base-v1.0.safetensors](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/diffusion_models/anima-base-v1.0.safetensors) (4.2 GB) | `ComfyUI/models/diffusion_models` |
| [qwen_3_06b_base.safetensors](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/text_encoders/qwen_3_06b_base.safetensors) (1.2 GB) | `ComfyUI/models/text_encoders` |
| [qwen_image_vae.safetensors](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/vae/qwen_image_vae.safetensors) | `ComfyUI/models/vae` |

The text encoder type is `stable_diffusion`. Both workflows use the same VAE, so you only need to download it once.

## How to run it

1. Download one of the workflow JSON files and drag it into [ComfyUI](https://github.com/comfy-org/comfyui).
2. Check that the three loaders have the right model files selected.
3. Keep the sample prompt or write your own.
4. Press **Run** or Ctrl + Enter. Preview Image shows the picture, and Save Image writes it to `ComfyUI/output`.

## Settings

Both workflows use this prompt:

> a fluffy orange cat sitting on a windowsill in soft morning light, photo

Both make one 1024 x 1024 image.

| KSampler setting | Krea 2 Turbo | Anima Base v1.0 |
|---|---|---|
| seed | 1234 | 1234 |
| control_after_generate | fixed | fixed |
| steps | 8 | 30 |
| cfg | 1 | 4 |
| sampler_name | euler | euler |
| scheduler | simple | simple |
| denoise | 1.0 | 1.0 |

- **seed**: where the starting noise comes from. The same seed and the same settings give the same picture.
- **control_after_generate**: `fixed` keeps the seed, `increment` adds one, `decrement` subtracts one, and `randomize` picks a new seed after each run. Use `fixed` when comparing settings.
- **steps**: how many passes the sampler makes. In the video, Krea 2 Turbo at 4 steps gives a softer, slightly unfinished picture.
- **cfg** (Classifier-Free Guidance): how closely the image follows your prompt.
- **sampler_name**: the method used to clean up the noise. Other common ones are `euler_ancestral` and `dpmpp_2m`. Ancestral samplers add some randomness at each step.
- **scheduler**: how the noise is reduced over those steps. Common choices are `simple`, `normal`, `karras`, and `beta`.
- **denoise**: keep it at 1.0 for text-to-image. Lower values are for changing an existing image (image-to-image).

Krea 2 Turbo runs at cfg 1, which ignores the negative input. The workflow uses ConditioningZeroOut to give it an empty negative. Anima uses this negative prompt:

> worst quality, low quality, score_1, score_2, score_3, blurry, jpeg artifacts, sepia

## Model licenses

The [MIT License](../LICENSE) of this repository covers our workflows and documentation. It does not cover the model files, which keep their own licenses. The notes below are a short summary; read the linked licenses before using a model for paid work.

### Krea 2 Turbo

Krea 2 is under the [Krea 2 Community License Agreement](https://github.com/krea-ai/krea-2/blob/main/docs/KREA-2-COMMUNITY-LICENSE) ([Krea's licensing page](https://www.krea.ai/krea-2-licensing), [model card](https://huggingface.co/krea/Krea-2-Turbo)).

Commercial use is allowed, including commercial use of the images you generate, if you and your affiliated companies have less than $1,000,000 USD in total annual revenue over the past twelve months. At $1,000,000 or more, you need a separate enterprise license from Krea before any commercial use. The license also requires reasonable content filtering and compliance with Krea's Acceptable Use Policy. If you redistribute the model or a modified version, you have to include the license and the required attribution.

### Anima Base v1.0

Anima is under the [CircleStone Labs Non-Commercial License v1.2](https://huggingface.co/circlestone-labs/Anima/blob/main/LICENSE.md) ([model card](https://huggingface.co/circlestone-labs/Anima)). It is based on NVIDIA Cosmos, so the [NVIDIA Open Model License Agreement](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) also applies.

The model itself, and fine-tunes and LoRAs made from it, are generally for non-commercial use. For example, hosting Anima as a paid service or putting the model into a monetized product needs a separate commercial license from CircleStone Labs. The license makes an exception for individuals selling their own derivative model weights (section 2.c).

The images you generate with Anima can be used commercially, including selling them or making paid commissions.

### Text encoders and VAE

The Qwen models behind the text encoders and the VAE are released by their original authors under Apache-2.0: [Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct), [Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base), and [Qwen-Image](https://huggingface.co/Qwen/Qwen-Image). The Krea 2 and Anima diffusion models remain under the licenses described above.
