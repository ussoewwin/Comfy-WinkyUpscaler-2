# Comfy-WinkyUpscaler-2

<p align="center">
  <img src="image.png" width="300" alt="Comfy-WinkyUpscaler-2">
</p>

ComfyUI custom nodes for [WinkyUpscaler 2](https://github.com/zyromay/WinkyUpscaler-2) — fast 4× image super-resolution with the WinkyNet models.

## Nodes

| Node | Description |
| --- | --- |
| **WinkyUpscaler 2 Loader** | Loads one of the two bundled WinkyUpscaler 2 models (`Detailed` or `Fast`). |
| **WinkyUpscaler 2 Upscale (4x)** | Upscales an `IMAGE` 4× with the loaded model, in tiles to keep VRAM usage low. |

The two models ship in [`weights/`](weights/) (SHA-256 checksums in [`weights/SHA256SUMS.txt`](weights/SHA256SUMS.txt)):

| Model | Config | Parameters |
| --- | --- | ---: |
| Winky V2 Detailed (`g192fine`) | `dim=192, blocks=20, detail=64, fine=(32, 16)` | 10.21M |
| Winky V2 Fast (`f128x7fine`) | `dim=128, blocks=7, detail=32, pre=0, post=1, fine=(16, 8)` | 1.62M |

## Installation

```sh
cd ComfyUI/custom_nodes
git clone https://github.com/ussoewwin/Comfy-WinkyUpscaler-2
```

Then restart ComfyUI. `safetensors` is the only extra dependency and is already present in a standard ComfyUI install.

## Usage

1. Add **Load Image** and choose an input image.
2. Add **WinkyUpscaler 2 Loader** and choose `Detailed` or `Fast`.
3. Add **WinkyUpscaler 2 Upscale (4x)**, connect `IMAGE` from **Load Image** to `image`, and `winky_model` from the loader to `winky_model`.
4. Connect the `image` output to **Save Image** and run the prompt.

<img src="png/node.png" alt="WinkyUpscaler 2 example workflow in ComfyUI: Load Image to WinkyUpscaler 2 Loader and WinkyUpscaler 2 Upscale (4x) to Save Image" width="500">

In the screenshot above, a `768 x 768` input (`zimage_test_00001_.png`) goes through `WinkyUpscaler 2 Loader` (`model_name = Detailed`) and `WinkyUpscaler 2 Upscale (4x)` (`tile_size = 1024`, `tile_pad = 32`) into `Save Image`, producing a `3072 x 3072` output (`768 * 4`).

Here `tile_size` is set to `1024`, which is larger than the `768`-pixel input edge, so the image is processed as a single tile. For larger inputs, smaller tiles lower peak VRAM use and larger tiles reduce the number of tile passes. `tile_pad` pixels around each tile give the network context and are discarded from the output.

Input: RGB or RGBA `IMAGE` tensor, float in `[0, 1]` (standard ComfyUI image format). A 4th alpha channel is upscaled separately with bilinear interpolation and reattached.

Output: `IMAGE` tensor at 4× width and height, values clamped to `[0, 1]`.

### Options

| Option | Default | Description |
| --- | ---: | --- |
| `tile_size` | `384` | Tile edge in input pixels. `0` disables tiling and runs the whole image at once. |
| `tile_pad` | `32` | Extra input pixels around each tile to give the network context; discarded after each tile. |

## Attribution, license and acknowledgements

This repository is a ComfyUI integration of **WinkyUpscaler 2**, created by **Luca Castelli** (zyromay / [Winky](https://getwinky.me)) and published at [zyromay/WinkyUpscaler-2](https://github.com/zyromay/WinkyUpscaler-2).

- **Upstream code and weights:** Apache License 2.0, Copyright 2026 Luca Castelli (zyromay / Winky, https://getwinky.me).
- **Copied unmodified from upstream:** `winkynet.py`, `weights/WinkyUpscaler2-Detailed_x4.safetensors` and `weights/WinkyUpscaler2-Fast_x4.safetensors` (the two safetensors checksums in [`weights/SHA256SUMS.txt`](weights/SHA256SUMS.txt) match the upstream `weights/SHA256SUMS.txt`).
- **Added by this repository:** the ComfyUI node integration (`__init__.py`, `nodes.py`) and the packaging files (`pyproject.toml`, `requirements.txt`, `README.md`), also released under Apache-2.0, Copyright 2026 ussoewwin.
- [`LICENSE`](LICENSE) contains the Apache License 2.0 text with the copyright holders recorded in its appendix (`Copyright 2026 Luca Castelli (zyromay / Winky)` and `Copyright 2026 ussoewwin`). [`NOTICE`](NOTICE) keeps the upstream notice and records these additions.

The upstream README states the following under "Transparency & License":

- **Code & Weights:** Apache-2.0 (see its `LICENSE` and `NOTICE`). Attribution appreciated: *WinkyUpscaler 2 by Luca Castelli / [getwinky.me](https://getwinky.me)*.
- **Training-only networks:** Stage 2 used DINOv2 (Apache-2.0) and standard VGG/DISTS perceptual losses strictly during training; none ship inside the exported weights.
- **Data:** PD12M (CC0 1.0: 50,339 crops; Public Domain Mark 1.0: 15,589 crops) plus OFL-1.1 synthetic text (12,000 crops). The upstream repository's `DATASET.md` has the full breakdown and portrait-rights notes.

Thank you to Luca Castelli (zyromay / Winky) for WinkyUpscaler 2, for releasing the code and weights under Apache-2.0, and for publishing the architecture, training recipe and dataset documentation. This ComfyUI integration is based entirely on that work.

## License

Apache-2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).
