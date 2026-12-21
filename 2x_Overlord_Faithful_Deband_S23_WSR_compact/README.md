# 2x_Overlord_Faithful_Deband_S23_WSR_compact

2x upscaler for modern anime Blu-rays: debanding, dedither and deposterize that stay close to the source.
It is the follow-up to [2x_Overlord_Deband_S9_WSR_compact](../2x_Overlord_Deband_S9_WSR_compact): it keeps more painted texture, leaves the lines closer to their original weight, and no longer erases very faint drawn lines.
Architecture: [WSR Compact](https://github.com/Rift73/WSR) by Rift73. License of the weights: CC0-1.0 (public domain). The architecture code keeps its own license.

## Which one to use

Model only, no filter, 8 test frames (6 Overlord, 2 Black Lagoon):

| | Source | Deband S9 | **Faithful Deband S23** |
|---|---|---|---|
| Fine banding and dither left in flat areas (lower = cleaner) | 0.142 | **0.031** | 0.040 |
| Fine texture kept (1 = source) | 1 | 0.69 | **0.79** |
| Dark painted ground, texture kept | 1 | 0.69 | **0.89** |
| Line darkness (1 = source) | 1 | 1.06 | **1.01** |
| Faint hair strand, 1 to 2 levels of contrast (1 = source) | 1 | 0.15 | **0.63** |

- **S23**: the default choice. Closer to the source.
- **S9**: the strongest cleaning. Better when the banding or dither is very heavy and texture matters less.

![Model only](comparisons/sheet_2_model_only_luma.png)

## Files

Download: [release page](https://github.com/Crysisjim/Upscale-Models/releases/tag/2x_Overlord_Faithful_Deband_S23_WSR_compact)

| File | Use |
|---|---|
| `2x_Overlord_Faithful_Deband_S23_WSR_compact.safetensors` | PyTorch apps, fine-tuning |
| `2x_Overlord_Faithful_Deband_S23_WSR_compact.pth` | same weights, `params_ema` key |
| `2x_Overlord_Faithful_Deband_S23_WSR_compact_fp32.onnx` | ONNX, any input size |
| `2x_Overlord_Faithful_Deband_S23_WSR_compact_fp16.onnx` | ONNX half precision, float16 input and output |

## Compatibility

| App | Status |
|---|---|
| [Universal SR Studio](https://github.com/Crysisjim/Universal-SR-Studio) | **Tested**, all four files. For 1080p on an 11 GB card, prefer safetensors or the fp16 ONNX |
| VapourSynth + vs-mlrt (TensorRT 8.6) | **Tested**. A full episode was encoded with it. fp32 and fp16 ONNX build without change |
| [VapourKit](https://github.com/Kim2091/vapourkit), [chaiNNer](https://github.com/chaiNNer-org/chaiNNer) (official) | ONNX only. Not retested with this file: the first release has the same network and worked in both (fp16 for 1080p in VapourKit, tile size 512 in chaiNNer) |
| [chaiNNer-C](https://github.com/Rift73/chaiNNer-C) and [spandrel fork](https://github.com/Rift73/spandrel) by Rift73 | include the WSR architecture. Not tested with this file |
| [traiNNer-redux](https://github.com/the-database/traiNNer-redux) (official) | not supported as is: add `wsr_arch.py` to `traiNNer/archs` |

## Speed and precision

GTX 1080 Ti (11 GB), 1920x1080 to 3840x2160, tiles of 1024x608:

| Runtime | fp32 | fp16 |
|---|---|---|
| TensorRT 8.6 (network only) | 4.1 fps | 4.3 fps |
| ONNX Runtime CUDA | 2.2 fps | 1.9 fps |
| PyTorch | 1.9 fps | - |

This GPU has no fast fp16: newer cards should gain more from the fp16 file.

Difference with the original weights, on four 1080p Overlord frames (levels out of 255):

| File | Mean | Max |
|---|---|---|
| pth | 0 | 0 |
| ONNX fp32 | 0.00001 | 0.0002 |
| ONNX fp16 | 0.023 | 0.41 |

## Going further with filters (optional)

The model alone still leaves a few faint traces in flat areas. A light filter chain removes most of them and costs almost no texture. Measured on 6 Overlord frames, last column from a finished encode:

| | Source | S9 | S23 | S23 + filters | S23 + filters + grain + x265 |
|---|---|---|---|---|---|
| Wider banding, 5 to 12 px (lower = cleaner) | 0.148 | 0.118 | 0.122 | **0.105** | 0.109 |
| Texture kept, 2 to 6 px detail (1 = source) | 1 | 0.89 | **0.96** | 0.95 | 0.95 |

![With filters and x265](comparisons/sheet_3_with_filters_and_x265_color.png)

VapourSynth chain, for a 1080p result:

1. `SMDegrain(tr=2, thSAD=150, thSADC=100)`
2. this model (2x)
3. back to 1080p in 16-bit (Spline36)
4. light anti-aliasing
5. `vs_temporalfix.classic(strength=300, tr=3)`: less line shimmer
6. `AWarpSharp2(depth=8, blur=1, thresh=0.55, type=0)`
7. `neo_f3kdb.Deband(range=20, y=64, cb=40, cr=40)`
8. grain: `neo_f3kdb.Deband(y=0, cb=0, cr=0, grainy=28, grainc=8)`, then 10-bit

The test encode used x265 `slow`, CRF 15.8, 10-bit: 3.9 Mb/s for 1080p.

Without this chain, still keep the output in 10-bit or more, and add a light grain: in 8-bit the banding comes back.

## Comparisons

Full-size interactive comparison, 9 scenes (source, S9, S23): [slow.pics](https://slow.pics/c/ZeTrtWD4).

Crops and sheets are in [comparisons](comparisons). The full-size 4K images (source, S9, S23) are in `2x_Overlord_Faithful_Deband_S23_WSR_compact_comparisons.zip`, in the [release](https://github.com/Crysisjim/Upscale-Models/releases/tag/2x_Overlord_Faithful_Deband_S23_WSR_compact). 8-bit PNG, dithered from the float output.

![Crop](comparisons/crop_02_overlord_69.png)

## Training

Fine-tuned with traiNNer-redux and Universal SR Studio from [2x_Overlord_Deband_S9_WSR_compact](../2x_Overlord_Deband_S9_WSR_compact) (90,000 iterations from scratch). 19,000 more iterations, batch 24 (6 with 4 accumulation steps), GT size 256, 6,411 pairs per stage, 16-bit GT.

| Step | Iterations | What it adds |
|---|---|---|
| 1. Side branch from S9 | 4k | faint drawn lines marked in the GT; clean Blu-ray banding without dither |
| 2. Blend | - | 60 % S9 + 40 % step 1 |
| 3. Combined set | 3k | half "Overlord" damage (dither, blocks), half clean wide banding |
| 4. Clean flats | 3k | loss on anything left in the flat areas of the GT |
| 5. Grey and very dark pairs | 2k | cleaning from luma only |
| 6. Straight lines and texture | 2k | GT lines smoothed along their direction, loss on missing fine texture |
| 7. More "Overlord" damage | 2k | 75 % of the pairs |
| 8. Flat areas learned from S9 | 1k | S9 output as target, in flat areas only |
| 9. Final | 2k | 90 % "Overlord" damage, cosine learning rate |

"Overlord damage" means the simulated Blu-ray defects of the LR images, not frames from the show.

## Limits

- In flat areas, faint traces of heavy dither can remain. They show with raised contrast; the deband step above hides most of them.
- Dither on bright skies is reduced, not removed.
- Single-image model: lines can shimmer slightly on static shots.
- Some very dark painted walls can look slightly smeared when the contrast is raised.
