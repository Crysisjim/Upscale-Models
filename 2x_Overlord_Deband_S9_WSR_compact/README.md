# 2x_Overlord_Deband_S9_WSR_compact

2x upscaler for modern anime Blu-rays: debanding, dedither, deposterize, anti-aliasing and light line sharpening.
Architecture: [WSR Compact](https://github.com/Rift73/WSR) by Rift73. License of the weights: CC0-1.0 (public domain). The architecture code keeps its own MIT license.

## Files

Download: [release page](https://github.com/Crysisjim/Upscale-Models/releases/tag/2x_Overlord_Deband_S9_WSR_compact)

| File | Use |
|---|---|
| `2x_Overlord_Deband_S9_WSR_compact.safetensors` | PyTorch apps, fine-tuning |
| `2x_Overlord_Deband_S9_WSR_compact.pth` | same weights, `params_ema` key |
| `2x_Overlord_Deband_S9_WSR_compact_fp32.onnx` | ONNX, any input size |
| `2x_Overlord_Deband_S9_WSR_compact_fp16.onnx` | ONNX half precision, float16 input and output |

## Compatibility

| App | Status |
|---|---|
| [Universal SR Studio](https://github.com/Crysisjim/Universal-SR-Studio) | **Tested.** safetensors / pth: inference and training. ONNX fp32 / fp16: inference (full frame, about 8.5 / 6.6 GB of VRAM for 1080p) |
| [chaiNNer-C](https://github.com/Rift73/chaiNNer-C) and [spandrel fork](https://github.com/Rift73/spandrel) by Rift73 | include the WSR architecture. Not tested with this file |
| [VapourKit](https://github.com/Kim2091/vapourkit) 2.2.0 | **Tested** with DirectML. ONNX only. Use the **fp16** file for 1080p: the fp32 file overflows 11 GB of VRAM and gets very slow. TensorRT mode not tested in the app |
| VapourSynth + vs-mlrt (TensorRT 8.6) | **Tested**, fp32 and fp16 ONNX build without change |
| [traiNNer-redux](https://github.com/the-database/traiNNer-redux) (official) | not supported as is: add `wsr_arch.py` to `traiNNer/archs` |
| [chaiNNer](https://github.com/chaiNNer-org/chaiNNer) (official, nightly 2026-11-03) | **Tested.** ONNX fp32 and fp16 only, with a tile size of 512. safetensors and pth are not supported, WSR is missing from the official spandrel |

## Speed and precision

GTX 1080 Ti (11 GB), 1920x1080 to 3840x2160:

| Runtime | fp32 | fp16 |
|---|---|---|
| TensorRT 8.6 (VapourSynth, 1024x608 tiles) | 3.75 fps | 4.04 fps |
| DirectML (VapourKit engine, full frame) | 0.30 fps (VRAM overflow) | 2.26 fps |
| ONNX Runtime CUDA (1024x608 tiles) | 2.01 fps | 1.85 fps |
| PyTorch (1024x608 tiles) | 1.83 fps | - |

This GPU has no fast fp16: newer cards should gain more from the fp16 file.

Difference with the original weights, on four 1080p Overlord frames (levels out of 255):

| File | Mean | Max |
|---|---|---|
| pth | 0 | 0 |
| ONNX fp32 | 0.00001 | 0.0002 |
| ONNX fp16 | 0.022 | 0.36 |

## Comparisons

Full-size pairs: [slow.pics](https://slow.pics/c/0aUwuO87).

Crops are in [comparisons](comparisons). The full-size 4K pairs are in `2x_Overlord_Deband_S9_WSR_compact_comparisons.zip`, in the [release](https://github.com/Crysisjim/Upscale-Models/releases/tag/2x_Overlord_Deband_S9_WSR_compact). 8-bit PNG, dithered from the float output.

![Crop](comparisons/crop_01_overlord_58.png)

Flat areas with the contrast raised 6 times:

![Banding](comparisons/banding_1_overlord_870_contrast_x6.png)

## Usage

Keep the output in 10-bit or more, then add a light grain. On video, a light `vs_temporalfix` (strength 300, tr 3) reduces line shimmer.

## Training

Trained from scratch with traiNNer-redux and Universal SR Studio: 90,000 iterations over 7 stages.

| Stage | Iterations | Pairs | GT size | Batch |
|---|---|---|---|---|
| 1. L1 pretrain, clean downscales | 15k | about 36,500 | 384 | 12 |
| 2. Degradations: banding, dither, posterize, aliasing, JPEG, chroma | 40k | 72,084 | 256 | 24 |
| 3. GAN (UNet-SN) | 15k | 72,084 | 256 | 24 |
| 4. Fine-tune, 16-bit smoothed GT | 5k | 8,000 | 256 | 24 |
| 5. Fine-tune, dark texture protection | 5k | 9,000 | 256 | 24 |
| 6. Fine-tune, Blu-ray chain (8-bit YUV 4:2:0 + H.264 clip) | 4k | 6,411 | 256 | 24 |
| 7. Fine-tune, Blu-ray softness | 6k | 6,411 | 256 | 24 |

Batch 24 is 6 with 4 accumulation steps, batch 12 is 6 with 2. Final weights: 30 % stage 6 + 70 % stage 7.
Overlord frames are 7 to 23 % of the fine-tune pairs (stages 4 to 7).

## Limits

- Lines can look slightly thicker and darker. In VapourSynth, a light `AWarpSharp2(depth=8, blur=3, thresh=140, type=0)` makes them thinner.
- Very faint textures can be softened.
- Very wide steps are reduced, not always removed.
- Single-image model: lines can shimmer slightly on static shots.
