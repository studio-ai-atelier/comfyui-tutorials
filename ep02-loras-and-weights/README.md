# Episode 2: LoRAs and how their weights work

[Watch Episode 2 on YouTube](https://youtu.be/osvnkpsEICs): ComfyUI for Beginners: LoRAs and How Their Weights Work (Krea 2 Turbo) | Ep 2

This episode starts from the Krea 2 Turbo workflow in [Episode 1](../ep01-your-first-image/). We add a LoRA, a small file that gives the model a new style, character or object, and change its weight to see how strong the effect becomes. Then we chain two LoRAs together and look at an optional node that renders several weights in one run.

## Strength comparison

All of these use the same prompt and seed 1234. Only the weight of the darkbrush LoRA changes.

| Strength 0 | Strength 0.25 | Strength 0.5 |
|---|---|---|
| ![Darkbrush strength 0](images/cat_darkbrush_0.00.png) | ![Darkbrush strength 0.25](images/cat_darkbrush_0.25.png) | ![Darkbrush strength 0.5](images/cat_darkbrush_0.50.png) |

| Strength 0.75 | Strength 1.0 | Strength 1.5 |
|---|---|---|
| ![Darkbrush strength 0.75](images/cat_darkbrush_0.75.png) | ![Darkbrush strength 1.0](images/cat_darkbrush_1.00.png) | ![Darkbrush strength 1.5](images/cat_darkbrush_1.50.png) |

Even at 0, the trigger words `monochrome ink wash style` already give the picture a drawn look, but the cat is still orange. By 0.5 the image is black and white. At 1.5 the ink starts to bleed into the windowsill.

## Two LoRAs together

Darkbrush at 0.7 and rainy window at 0.3:

<img src="images/cat_two_0.7_0.3.png" alt="Cat with darkbrush LoRA at 0.7 and rainy window LoRA at 0.3" width="512">

## Workflows

- [`HA_tutorial2_Krea2Turbo_LoRA.json`](HA_tutorial2_Krea2Turbo_LoRA.json): one LoRA between Load Diffusion Model and KSampler.
- [`HA_tutorial2b_Krea2Turbo_two_LoRAs.json`](HA_tutorial2b_Krea2Turbo_two_LoRAs.json): two LoRAs chained together.
- [`HA_tutorial2c_Krea2Turbo_LoRA_weight_sweep.json`](HA_tutorial2c_Krea2Turbo_LoRA_weight_sweep.json): optional workflow that renders several weights in one run. It needs the custom node described below.

The first two use only built-in ComfyUI nodes.

## Download the models

Krea 2 Turbo files are from the [Comfy-Org Krea 2 repository](https://huggingface.co/Comfy-Org/Krea-2).

| File | Folder |
|---|---|
| [krea2_turbo_bf16.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_bf16.safetensors) (26.3 GB) | `ComfyUI/models/diffusion_models` |
| [qwen3vl_4b_bf16.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_bf16.safetensors) (8.9 GB) | `ComfyUI/models/text_encoders` |
| [qwen_image_vae.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors) | `ComfyUI/models/vae` |

The text encoder type is `krea2`. For a graphics card with less memory, you can use [krea2_turbo_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_fp8_scaled.safetensors) (13.1 GB) and [qwen3vl_4b_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors) (5.2 GB) instead, and select them in the same loader nodes.

## Download the LoRAs

Both of these are official Krea 2 LoRAs. Put them in `ComfyUI/models/loras`, then restart or refresh ComfyUI so they appear in the list.

| File | Krea's model page | Trigger words | Recommended strength |
|---|---|---|---|
| [krea2_darkbrush.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/loras/krea2_darkbrush.safetensors) | [Krea-2-LoRA-darkbrush](https://huggingface.co/krea/Krea-2-LoRA-darkbrush) | `monochrome ink wash style` | 1.0 |
| [krea2_rainywindow.safetensors](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/loras/krea2_rainywindow.safetensors) | [Krea-2-LoRA-rainywindow](https://huggingface.co/krea/Krea-2-LoRA-rainywindow) | `rainy window style` | 1.0 |

Always check that a LoRA was made for the model you're using. A Krea 2 LoRA won't work properly with Anima.

## How to run it

1. Download a workflow JSON file and drag it into [ComfyUI](https://github.com/comfy-org/comfyui).
2. Check the three model files and select your LoRA.
3. Add the LoRA's trigger words to the prompt.
4. Press **Run** or Ctrl + Enter.

The LoRA node goes between Load Diffusion Model and the model input of KSampler. We use **Load LoRA (Model Only)**, which changes only the diffusion model. The other Load LoRA node also changes the text encoder.

`strength_model` is the weight. At 0 the LoRA is off, at 1 it's at full strength, and values in between give a weaker effect. You can go above 1, but the picture can start to look strange. If you use two LoRAs, start each one a little lower.

## Prompts and settings

One LoRA and the weight sweep:

> a fluffy orange cat sitting on a windowsill in soft morning light, monochrome ink wash style

Two LoRAs:

> a fluffy orange cat sitting on a windowsill in soft morning light, monochrome ink wash style, rainy window style

All three workflows make one 1024 x 1024 image with seed 1234 (fixed), 8 steps, cfg 1, euler sampler, simple scheduler and denoise 1. Keep the seed fixed when comparing weights so the weight is the only thing that changes.

## Optional: LoRA Weight Sweep node

Our [comfyui-lora-weight-sweep](https://github.com/studio-ai-atelier/comfyui-lora-weight-sweep) node makes one image for each weight you list, using a single press of Run. Follow the installation instructions in that repository and restart ComfyUI.

In the sweep workflow, set `sweep_enabled` to Y and enter the weights in `sweep_weights`. The saved workflow uses `0.00, 0.25, 0.50, 0.75, 1.00`. Each saved file name includes its weight. Set `sweep_enabled` to N and the node works like a normal LoRA loader, making one image with `strength_model`.

## If a LoRA seems to do nothing

- Check that it's made for the model you're using.
- Check that its weight is above zero.
- Check that the trigger words are in your prompt.
- If the file isn't in the list at all, check that it's in `ComfyUI/models/loras` and refresh ComfyUI.

## Model licenses

The [MIT License](../LICENSE) of this repository covers our workflows and documentation. The models and LoRAs are not included here and have their own licenses. Check the license of any other LoRA you download, because it can be different from the license of the main model.

Krea 2 Turbo is under the [Krea 2 Community License Agreement](https://github.com/krea-ai/krea-2/blob/main/docs/KREA-2-COMMUNITY-LICENSE) ([Krea's licensing page](https://www.krea.ai/krea-2-licensing), [model card](https://huggingface.co/krea/Krea-2-Turbo)). Both [Krea 2 LoRA darkbrush](https://huggingface.co/krea/Krea-2-LoRA-darkbrush) and [Krea 2 LoRA rainywindow](https://huggingface.co/krea/Krea-2-LoRA-rainywindow) list the same Krea 2 Community License.

Under this license, commercial use is allowed, including commercial use of generated images, if you and your affiliated companies have less than $1,000,000 USD in total annual revenue over the past twelve months. At $1,000,000 or more, you need a separate enterprise license from Krea before any commercial use. The license also requires reasonable content filtering and compliance with Krea's Acceptable Use Policy. Read the full license before using the model or the LoRAs for paid work.

The Qwen models behind the text encoder and VAE are released under Apache-2.0: [Qwen3-VL-4B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct) and [Qwen-Image](https://huggingface.co/Qwen/Qwen-Image).
