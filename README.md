# NVIDIA DLSS Model E & Model K on PlayStation 5

## HelixFX v1.5.0 and v1.4.9

**K HYBRID now defaults to CR-SHARP: 5.25 ms on Base PS5, against 5.66 ms with Lanczos2-AR.** E FAST keeps Catmull-Rom at 3.24 ms. The extra sharpness in CR-SHARP can make motion shimmer more noticeable.

- **[v1.5.0 (Slim)](https://github.com/mateusgiordani/ps5-helixfx/releases/tag/v1.5.0)** has upscaling and frame generation only.
- **[v1.4.9 (Full)](https://github.com/mateusgiordani/ps5-helixfx/releases/tag/v1.4.9)** has the same improvements and is the last release with Trainer, Look & World and Extras.

[Base PS5 measurements](RESULTS.md#base-ps5-measurements-v15) · [BC-250 finish shootout](RESULTS.md#bc-250-finish-shootout) · [Optional F4W Guard](RESULTS.md#optional-f4w-guard) · [Prism5 FSR 3.1.6](RESULTS.md#prism5-fsr-316)

[![Live Base PS5 4K detail crops for K HYBRID CR-SHARP, K HYBRID Lanczos2-AR, E FAST Catmull-Rom, E FAST CR-SHARP and Prism5 FSR 3.1.6](images/v15-base-ps5-live.png)](images/v15-base-ps5-live.png)

These are 3× crops from separate live 4K captures. Small camera and lighting changes can affect the comparison.

### Earlier v1.4.8 results

On Base PS5 (CFI-1014A, 12,438 MiB, FW 11.40), three GTA VI v1.4.8 RC1 sessions with stock game graphics recorded zero crashes and zero block build failures. At 1080p to 4K with frame generation off and the dark-spot fix on MED, **HELIXSR E FAST** with Catmull-Rom averaged **3.14 ms** and **40.62 real FPS**. Unchanged direct HELIXSR E averaged **4.53 ms** and **38.32 real FPS**. These are sampled upscaler times and real frame rates in the tested scene.

[See all 30 v1.4.8 samples and generator checks](RESULTS.md#base-ps5-rc1-measurements).

**Live neural reconstruction in GTA VI (`PPSA38500`) specialized for the Base PS5 (`CFI-1014A`, AMD Oberon GFX1013 — 36 CUs, 4 MiB L2, 12,438 MiB direct memory, firmware 11.40), engineered and profiled across both a real Base PS5 and an AMD BC-250 (RADV GFX1013), running DLSS Model E (Preset E, CNN, `NT16`) and Model K (Preset K, Transformer, `HXPS5K01`) via [`ps5-helixfx`](https://github.com/mateusgiordani/ps5-helixfx) with zero game graphics settings lowered.**

[**ps5-helixfx** (payload)](https://github.com/mateusgiordani/ps5-helixfx) · [**ps5-helixfx-packer** (BYOF pack tool)](https://github.com/mateusgiordani/ps5-helixfx-packer) · [Base PS5 `4K60` & Native Upscaler Analysis](#base-ps5-4k60-live-validation--native-1440p--4k-upscaler-analysis-v141v145) · [Lossless Comparison](#lossless-same-scene-comparison-720p--1440p) · [Measurements](RESULTS.md) · [Watch Demo on YouTube](https://youtu.be/miZkKLN0IvU) · [Full Write-up (EN)](ANNOUNCEMENT.md) · [Relato Completo (PT-BR)](ANUNCIO.md) · [Full Credits](CREDITS.md)

---

## Project Repositories

| Repository | What it is |
| --- | --- |
| **[mateusgiordani/ps5-helixfx](https://github.com/mateusgiordani/ps5-helixfx)** | Unified **strict-BYOF** PS5 payload (`helixfx-external.elf`, built with `NODLL=1`). Built-in `nullfs` sandbox self-mount (**no ShadowMount+ dependency**), HelixSR **Model E** + **Model K**, external **FSR4 Lite / Full**, **MOTION / FSR3 / LSFG** frame generation, and the `HELIXFX` in-game menu (with the `MENU BY WINDYSTRIFE` footer). |
| **[mateusgiordani/ps5-helixfx-packer](https://github.com/mateusgiordani/ps5-helixfx-packer)** | Standalone **BYOF pack generator & verifier** that turns your own local HelixSR / FSR4 builds into `.hxbin` / `.f4bin` packs for the payload. |

> **Strict BYOF (Bring Your Own Files) & GPL-3.0:** `ps5-helixfx` is a GPL-3.0 fork of [ViceFX](https://github.com/windystrife/ps5-vicefx). It ships with **zero** proprietary weights, shaders, or DLLs. You build your own packs locally from software you legitimately own, using `ps5-helixfx-packer`. This is an **independent community project** with **no affiliation with, or endorsement from, NVIDIA, AMD, Sony, or Rockstar**.

---

## Base PS5 `4K60` Live Validation & Native `1440p → 4K` Upscaler Analysis (`v1.4.1`–`v1.4.5`)

**December 27–28, 2026 · Base PS5 (`CFI-1014A`, Oberon GFX1013) + AMD BC-250 Oberon microbenchmark bench · firmware 11.40 · GTA VI (`PPSA38500`) · `helixfx-external.elf` `v1.4.1`–`v1.4.5` · zero game graphics settings lowered**

### `v1.4.5` Stability & Oberon Text-Legibility Highlights (Base PS5 + BC-250)
- **Live Base PS5 qualification (`v1.4.5`, `CFI-1014A`, `2160p` SDR):** **Zero crashes, zero panics, `0.0 MiB` memory leak** across 11 consecutive `FG OFF` resets (`766.4 / 761.7 MiB`), 5 consecutive `FG ON` (`LSFG 3.1`) resets with two-phase FG reset quiescence (`655.2 / 650.5 MiB`), `6/6` live `R1` `ROCKSTAR NATIVE` round-trips, full live generator switching (`LSFG 3.1 → LSFG 4.0 [1.3 s] → MOTION [8.7 s] → FSR3 → LSFG 3.1 → FG OFF [left=0]`), `F4k` FG-OFF `6/6`, **`18/18` lossless 4K upscaler captures**, and **`Native K 720p → 4K`**.
- **BC-250 Oberon static & panning-motion fine-text shootout (exact runtime SPIR-V, 84 characters across 5 pan speeds `1.0–4.5 px/frame` + occluder disocclusion):**
  - **`HELIXSR K HYBRID 1080p + LS1` (anti-ringing):** **`9.35 ms`**, `53/84` static / **`49.2/84` motion** (**#1 text legibility in motion**, **`5.9×` more legible** than `720p + EASU`'s `9/84`, `0` cloth halo).
  - **`HELIXSR E 1080p → 4K` (`W32 NT16`):** **`4.08 ms`**, **`57/84` static** / `45.7/84` motion, **cleanest disocclusion** (`4.5` vs `10.7` levels at `2.5 px/f`, zero dark trail).
  - **`HELIXSR K HYBRID 1080p + Lanczos2-AR`:** **`9.12 ms`**, `43/84` static & motion, **lowest shimmer** (`1.35` RMS vs **`4.23–4.35` (`3×` worse)** on `EASU`).

### What Rockstar natively uses to upscale `1440p → 4K`
To benchmark our 4K reconstruction modes honestly against the game's own default `1440P QUALITY` mode, we captured a live GPU command-buffer trace (`dcbdump-deep` + `scale_trace.py`) of native `2560×1440` gameplay (Game TAA, FG OFF) outputting to the `3840×2160` display surface:
- **Exact scaling method:** Single-pass **5-tap Catmull-Rom Bicubic** pixel shader (`5` bilinear `image_sample_lz` taps in a cross pattern — top, left, center, right, bottom — dropping the 4 corner taps of a 9-tap bicubic grid; **125 instructions** total).
- **Pipeline position & trade-off:** Runs **after tonemapping** (`2560×1440` → directly into the `3840×2160` display scanout buffer, immediately before 4K HUD/UI composition). It is ultra-fast (`~0.2–0.3 ms` estimated), but **purely isotropic** (no edge-direction steering and no `min/max` anti-ringing clamp), and leaves the entire game post-FX chain at `1440p`.

### Base PS5 Live `4K` Comparison (Same Parked Scene, Zero Game Graphics Lowered)

| Mode on Base PS5 (`CFI-1014A`) | Render → Output | Upscaler GPU | Total Frame GPU + FG | FPS (Real → Total) | Pool / Free VRAM | Scaling & Quality Profile |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| **Native Game `1440P QUALITY`** *(baseline, FG OFF)* | `2560×1440 → 3840×2160` | Game TAA + 5-tap Catmull-Rom | `28.52 ms` *(no FG)* | `35.05 fps` | `0 MiB` | `1440p` post-FX + isotropic 5-tap Catmull-Rom (`125` insns, no edge steering / anti-ringing); 4K HUD. |
| **`HELIXSR K HYBRID` (`1080p`, `EASU` / `Catmull` / `LS1-AR`) + `LSFG 3.1`** *(`v1.4.4`, live-verified)* | `1920×1080 → 1440p → 3840×2160` | **`5.37` / `5.76` / `6.02 ms`** | **`26.78–27.81 + 1.69 ms`** | **`34.0–36.2 → 59.8–60.0 fps`** | **`236–280 + 110 MiB` / `358–402 MiB` free** | **Higher `1080p` source (`+0.12 ms` K GPU, `0 MiB` extra VRAM)** — doubles small-glyph readability (`30.6% → 58.8%` on BC-250) while locking `4K60` with `LSFG 3.1`! |
| **Direct DLSS Model K (`1080p → 1440p`) + `LSFG 3.1`** *(`v1.4.4`, live-verified)* | `1920×1080 → 2560×1440` | **`4.84 / 4.95 ms`** *(vs `4.68 / 4.83` @ `720p`)* | **`25.27 + 1.67 ms`** | **`37.0 → 59.9 fps`** *(`38.2–39.1` FG OFF)* | **`208 + 110 MiB` / `377.9 MiB` free** | Same-scene Base PS5 A/B: **`+0.12 ms`** extra Model K cost over `720p → 1440p`, sharp `1080p` input detail, `0` build fails / `0` leaks. |
| **Native DLSS Model K `4K` + `LSFG 3.1`** *(`--ro-weights`, LSFG 3.1 pack, `v1.4.2`)* | `1280×720 → 3840×2160` | **`9.57–9.74 ms`** | **`27.49 + 1.71 ms`** | **`34.32 → 59.71 fps`** | **`410 + 110 MiB` / `248.6 MiB` free** | Full Transformer 4K reconstruction + **`1.71 ms` LSFG 3.1** (`-1.12 ms` FG & **`+91.3 MiB` more free VRAM** than `MOTION-X`!). |
| **`HELIXSR K HYBRID` (`LS1`) + `LSFG 3.1`** *(LS1 pack + LSFG 3.1 pack, `v1.4.2`)* | `1280×720 → 1440p → 3840×2160` | **`5.74–5.84 ms`** | **`23.28 + 1.74 ms`** | **`40.08 → 59.3–60 fps`** | **`280 + 110 MiB` / `378.5 MiB` free** | Model K `1440p` + **`LS1` Performance + GPL linear-HDR wrapper** (`+3.45 dB` PSNR-Y over EASU for only **`+0.22 ms`** on Base PS5!). |
| **`HELIXSR K HYBRID` (`EASU`) + `LSFG 3.1`** *(LSFG 3.1 pack, `v1.4.2`)* | `1280×720 → 1440p → 3840×2160` | **`5.54–5.62 ms`** | **`23.14 + 1.74 ms`** | **`40.48 → 59.3–60 fps`** | **`236 + 110 MiB` / `422.6 MiB` free** | Highest Base PS5 VRAM headroom (`358.0 MiB` largest contiguous block) + `1.74 ms` 4K frame gen. |
| **`HELIXSR K HYBRID` (`EASU`) + `LSFG 4.0`** *(LSFG 4.0 pack, `4K 25%`, `72` drains, `v1.4.3`)* | `1280×720 → 1440p → 3840×2160` | **`5.42–5.65 ms`** | **`23.47 + 3.61 ms`** | **`37.3–37.5 → 60.2 fps`** | **`236 + 82 MiB` / `386.0 MiB` free** | **`301 → 72` barrier compaction (`-2.7 ms`, `-4,351` PM4 words)**; `8.1 MiB` aliased network; `4K 33%` runs at **`4.16–4.22 ms`** (`381.7 MiB` free). |
| **`HELIXSR K HYBRID` (`Catmull-Rom` / `Lanczos2-AR` / `Jinc2-AR`) + `LSFG 4.0`** *(`v1.4.3`, live-switched)* | `1280×720 → 1440p → 3840×2160` | **`5.12` / `5.63` / `5.90 ms`** | **`+ 3.55–3.64 ms`** | **`37.2–38.0 → 60 fps`** | **`236 + 82 MiB` / `386.0 MiB` free** | Live 1-frame finish switching (`0 B` extra VRAM): Catmull-Rom (`-0.50 ms`), Lanczos2-AR (`+0.77 dB` vs EASU), Jinc2-AR (`3.1%` min overshoot). |
| **Native DLSS Model K `4K` + `MOTION-X`** *(`--ro-weights`, `R16F`, `v1.4.1`)* | `1280×720 → 3840×2160` | **`9.52–9.59 ms`** | **`27.38 + 2.83 ms`** | **`34.16 → 59.54 fps`** | **`410 + 178 MiB` / `157.3 MiB` free** | Full Transformer reconstruction natively at `4K` + native `4K` post-FX & HUD — **faster GPU frame than native `1440P QUALITY` while locking `~60 fps` with FG!** |
| **`HELIXSR K HYBRID` (`EASU`) + `MOTION-X`** *(`--ro-weights`, `R16F`, `v1.4.1`)* | `1280×720 → 1440p → 3840×2160` | **`5.48–5.72 ms`** | **`23.15 + 2.71 ms`** | **`41.00 → 60.52 fps`** | **`236 + 178 MiB` / `327.3 MiB` free** | Model K `1440p` + 12-tap edge-adaptive Lanczos2 EASU (`min/max` anti-ringing, 16-bit linear HDR before `4K` post-FX & HUD). |
| **DLSS Model E `1080p → 4K`** *(`v1.4.0` + `MOTION-X`)* | `1920×1080 → 3840×2160` | `4.27–4.50 ms` | `26.64 + 3.42 ms` | `34.10 → 60.41 fps` | `320 MiB` / `177.3 MiB` free | Higher `1080p` input with CNN 4K reconstruction; lighter than native K 4K, softer micro-detail than Model K. |

Key engineering enablers behind **Native Model K `720p → 4K` + FG** fitting and hitting `~60 fps` on Base PS5 (`v1.3.2`–`v1.4.1`):
- **Model K VRAM cut by `-144 MiB` (`554 → 410 MiB`):** Enabled `VK_FORMAT_R16_SFLOAT` storage in `ps5vk` for the 8K (`7680×4320`) history pair (`-126.6 MiB`) and shrunk the two over-allocated `8.29 MB` exposure buffers to `64 KiB` (`-16 MiB`).
- **Read-only weights binding (`--ro-weights`, binding 14):** Separates static weights from the writable arena SSBO so the compiler emits scalar `s_buffer_load` instead of vector loads (`-41%` to `-78%` VMEM loads; **`-5.58%` bit-exact** across `7,680/7,680` CRC32C checks on AMD BC-250 Oberon silicon), paired with `ACQUIRE_MEM` (`GLK_INV`) at block start.
- **Oberon GFX1013 Frame Gen optimization (`v1.3.3`–`v1.4.0`):** `PASS 6` specialization + static fast path, `PASS 12` batched reads (`9.5×` faster on BC-250), `PASS 8` `2×2` Guard (`-40%`), and `PASS 11` `32×8` `uimask` (`-45%`) cut Base PS5 FG cost from `~5.49 ms` → **`2.71–3.42 ms`**. Full details in [RESULTS.md](RESULTS.md).

---

## Lossless Base PS5 `"DECLASSE BURRITO"` Shootout (`v1.4.5`, All 25 Modes, FG OFF)

**December 28, 2026 · Base PS5 (`CFI-1014A`, Oberon GFX1013) · firmware 11.40 · GTA VI (`PPSA38500`) · `helixfx-external.elf` `v1.4.5` · `2160p` SDR · zero game graphics settings lowered**

Real display scanout captured losslessly (`3840 × 2160`, `64KB_R_X`, `33,423,360 B` raw → RGB PNG, `menu=0 stats=0 banner=0` via `/data/ps5-fg-shot-clean`, game clock frozen via `/data/ps5-fg-tr-freeze`, **FG OFF**, zero errors) across two back-to-back sets on the exact **Declasse Burrito** van emblem, `"AIR CON Artists"` windshield decal, and high-contrast shirt/concrete rim edge.

> **Why DLSS Model K (Transformer) exists over Model E (CNN) in GTA VI:**
> GTA VI's raw raster carries heavy sub-pixel flicker on foliage, thin geometry, and specular edges that Rockstar hides with heavy TAA. While **`HELIXSR E 1080p → 4K`** delivers the sharpest **static** frame and fastest 4K GPU time (`4.23 ms`, `39.65 fps`), its CNN architecture cannot deliver the **temporal stability** GTA VI demands in motion (exhibiting visible sub-pixel shimmer/flicker compared to Rockstar's TAA). **DLSS Model K (Transformer)** eliminates that temporal flicker — and moving Model K from `720p` to **`1080p`** (`K HYBRID 1080p + LS1` or `Lanczos2-AR`, or `Direct Model K 1080p → 1440p`) restores full fine-text legibility on `"DECLASSE BURRITO"` with **zero clothing halo** (after the `v1.4.3b` linear anti-ringing clamp).

### Batch 1 — Model K (`720p` & `1080p`, All 5 Hybrid Finishes) vs `ROCKSTAR NATIVE`, Model E `720p`, FSR4 `720p` & `GAME TAA` (`18` Shots)

| Mode (Base PS5, FG OFF) | Real FPS | Upscaler GPU | Badge Sharpness (`LapVar`) | Visual Reading (`5×`) |
| --- | ---: | ---: | ---: | --- |
| **`ROCKSTAR NATIVE` (`1440p → 4K`)** | `36.69 fps` | Native | `112.7` | Clean reference |
| **`K HYBRID 1080p + LS1`** *(anti-ringing)* | `36.96 fps` | `6.14 ms` | **`235.7`** | **Sharper/higher contrast than Native, zero clothing halo, Transformer temporal stability** |
| **`K HYBRID 1080p + Lanczos2-AR`** | `37.09 fps` | `5.84 ms` | `141.2` | Cleanest zero-pack finish (lowest shimmer) |
| **`K HYBRID 1080p + Catmull-Rom`** | `38.06 fps` | `5.34 ms` | `130.3` | Fastest `1080p` Hybrid (`+1.4 fps` vs Native), crisp text |
| **`K HYBRID 1080p + Jinc2-AR`** | `36.85 fps` | `6.04 ms` | `153.3` | Very close to Lanczos2-AR |
| **`K HYBRID 1080p + EASU`** | `37.17 fps` | `5.84 ms` | `232.8` | Sharp, slightly more stair-stepped / higher motion shimmer |
| **`Direct Model K 1080p → 1440p`** | **`40.11 fps`** | **`5.01 ms`** | `106.4` | **`+3.4 fps` faster than Native**, nearly identical badge legibility |
| **`K HYBRID 720p + LS1`** | `44.61 fps` | `5.91 ms` | `122.7` | Best `720p` mode (`+8 fps` over Native, still readable) |
| `K HYBRID 720p` (`Lanczos2-AR` / `Jinc2-AR` / `CR` / `EASU`) | `44.7–45.3 fps` | `5.24–5.95 ms` | `78–139` | `"R-R-I"` begins merging at `720p` |
| `Direct Model K 720p → 1440p` | `45.56 fps` | `4.82 ms` | `95.4` | Clean geometry, small text softer than `1080p` |
| `HELIXSR E 720p → 1440p` | `46.25 fps` | `2.15 ms` | `85.1` | Beats FSR4 Full/Lite & Game TAA at `720p` |
| `FSR4 Full / Lite / GAME TAA 720p` | `45.7–47.9 fps` | `2.30–3.97 ms` | `38.9–60.9` | `FSR4 Lite` & `GAME TAA 720p` blur small lettering |

![Pixel-exact 5x nearest-neighbor zoom of the DECLASSE BURRITO emblem across 18 upscaler modes on Base PS5](images/sheet_declasse_burrito_x5.png)

*Pixel-exact `5×` nearest-neighbor zoom of the `"DECLASSE BURRITO"` fender emblem across all 18 modes (Base PS5, FG OFF, zero graphics lowered).*

![Pixel-exact 3x zoom of AIR CON Artists decal across 18 modes on Base PS5](images/sheet_aircon_x3.png)

*Pixel-exact `3×` zoom of the `"AIR CON Artists"` decal across all 18 modes.*

![Pixel-exact 4x zoom of shirt and concrete wall edge checking anti-ringing halo across 18 modes](images/sheet_shirt_halo_x4.png)

*Pixel-exact `4×` zoom of the blue palm-shirt / concrete edge confirming **zero clothing halo** on `K HYBRID 1080p + LS1` and `720p + LS1`.*

### Batch 2 — `1080p → 1440p` & `1080p / 720p → 4K` (`HELIXSR E`, `FSR4 Full`, `FSR4 Lite` vs `K HYBRID 1080p + LS1` & `ROCKSTAR NATIVE`)

| Mode (Base PS5, FG OFF) | Real FPS | Upscaler GPU | Full-Frame PSNR-Y / SSIM-Y | Badge `Lap` | `"AIR CON"` `Lap` | Notes |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| **`HELIXSR E 1080p → 4K`** *(native 4K CNN)* | **`39.65 fps`** | **`4.23 ms`** | `31.83 dB` / `0.926` | **`232.5`** | **`192.6`** | Sharpest **static** frame & `+2.8 fps` faster than Native, but lacks Model K's Transformer temporal flicker suppression in motion. |
| **`K HYBRID 1080p + LS1`** *(Transformer)* | `36.84 fps` | `6.06 ms` | `32.51 dB` / `0.930` | `181.0` | `153.4` | Best all-around **temporal stability + crisp text** (locks `4K60` with `1.67 ms` `LSFG 3.1`). |
| **`ROCKSTAR NATIVE` (`1440p → 4K`)** | `36.84 fps` | Native | Reference | `111.4` | `46.1` | Stable TAA, visibly softer than E 4K and K Hybrid LS1 on decals. |
| **`HELIXSR E 1080p → 1440p`** | **`43.42 fps`** | **`2.80 ms`** | **`33.03 dB` / `0.951`** | `85.2` | `66.0` | Outperforms FSR4 Full/Lite `1080p→1440p` by `+6 dB` PSNR-Y. |
| **`HELIXSR E 720p → 4K`** | **`45.14 fps`** | **`4.18 ms`** | `31.92 dB` / `0.909` | `106.4` | `104.7` | `+8.3 fps` faster than Native with native 4K neural output. |
| `FSR4 Full 1080p → 4K` | `33.41 fps` | `8.92 ms` | `26.61 dB` / `0.921` | `135.1` | `122.1` | Slower than Native (`-3.4 fps`, `2.1×` Model E 4K GPU cost) and softer on text. |
| `FSR4 Lite 1080p → 4K` | `39.12 fps` | `4.68 ms` | `25.47 dB` / `0.914` | `107.0` | `100.1` | Slower and softer than `HELIXSR E 1080p → 4K`. |
| `FSR4 Full 1080p → 1440p` | `41.44 fps` | `4.22 ms` | `26.88 dB` / `0.937` | `62.7` | `42.8` | Softer than `HELIXSR E 1080p → 1440p` at `+1.42 ms` higher GPU cost. |
| `FSR4 Lite 1080p → 1440p` | `43.99 fps` | `2.40 ms` | `26.95 dB` / `0.945` | `58.8` | `39.9` | Fastest `1080p` mode, softest text. |

![Pixel-exact 5x zoom of DECLASSE BURRITO across 1080p and 4K Model E, FSR4 Full, FSR4 Lite, K Hybrid LS1 and Rockstar Native](images/sheet_declasse_e_fsr4_4k_x5.png)

*Pixel-exact `5×` zoom of `"DECLASSE BURRITO"` comparing `1080p → 4K`, `720p → 4K`, and `1080p → 1440p` Model E and FSR4 against `K HYBRID 1080p + LS1` and `ROCKSTAR NATIVE`.*

![Pixel-exact 3x zoom of AIR CON Artists across 1080p and 4K Model E, FSR4 and K Hybrid LS1](images/sheet_aircon_e_fsr4_4k_x3.png)

*Pixel-exact `3×` zoom of `"AIR CON Artists"` across the same `1080p` / `4K` set.*

![Pixel-exact 4x zoom of shirt and wall edge across 1080p and 4K Model E, FSR4 and K Hybrid LS1](images/sheet_shirt_e_fsr4_4k_x4.png)

*Pixel-exact `4×` zoom of the shirt / wall edge across the `1080p` / `4K` set.*

---

## Cross-Game Validation Outside PS5 — Clair Obscur: Expedition 33 on AMD BC-250 (Oberon GFX1013)

**December 29, 2026 · AMD BC-250 · Oberon GFX1013 (12 CUs) · Bazzite 45 · Mesa 26.2.7 RADV**

HelixFX Vulkan shaders ran on real UE5 frames outside GTA VI and PS5. We measured **live gameplay with stock upscalers** and then ran **HelixFX offline** on eight consecutive frames from the game. Only the live runs produced gameplay FPS.

### Live Stock — `2560×1440` Output

Proton Experimental ran the DX12 game through VKD3D-Proton in headless gamescope. We selected TSR in the game or used OptiScaler with HelixSR 3.4.1. The camera stayed on the continent while the party and the transparent effect moved.

| Live mode | Input | GPU ms mean / p95 | Sampled FPS |
|---|---|---:|---:|
| TSR Low | 50% | — | 52.50 |
| E32 Performance default | 1280×720 | 1.811 / 1.849 | 51.36 |
| E64 Performance exact | 1280×720 | 1.890 / 1.927 | 50.47 |
| E32 Performance DeepReuse 1:2 | 1280×720 | 1.548 / 1.813 | 51.68 |
| K32 Performance | 1280×720 | 4.645 / 4.679 | 43.88 |
| E32 Balanced 1:2 | 1506×847 | — | 45.74 |
| E32 Quality 1:2 | 1705×960 | — | 41.09 |
| E32 DLAA 1:2 configured | 2560×1440 | — | 26.63 |
| TSR Epic | 100% | — | 25.82 |

GPU times cover 128 evaluations per instrumented Performance run. A dash means no isolated timing. FPS comes from 100 MangoHud samples per mode. Small differences are inconclusive. **DeepReuse 1:2 saved 0.263 ms (14.5%)** per E32 evaluation, a candidate for further testing under matched motion.

![Live TSR and HelixSR crops of foliage, party, distant structures and HUD](images/sheet_e33_bc250_stock_1440p.png)

*Separate live runs at the same viewpoint. The moving effect crosses different parts of the scene in each row.*

### Matched Real-Frame Vulkan Replay — `720p → 1440p` and LS1 `4K`

Each HelixFX path received the same eight NGX captures with `1280×720` HDR color and inverted depth, `2560×1440` motion vectors, recorded jitter and **no reactive mask**. Stock E supplies a live reference with existing history. Replay resets history on frame 0.

| Path | Single GPU ms | Repeated GPU ms | Lap | RMS | Tree Lap / RMS | Moving effect RMS |
|---|---:|---:|---:|---:|---:|---:|
| Stock E live output | 1.811 live | — | 8.58 | 19.94 | 11.28 / 3.83 | 29.64 |
| E Wave32 | 3.384 | 2.041 | 7.83 | 19.96 | 9.75 / 3.97 | 29.66 |
| E + HX-TS LOW | 4.096 | 2.594 | 8.27 | 18.73 | 9.54 / 3.40 | 27.90 |
| E + HX-TS MED | 4.095 | 2.584 | 8.78 | 18.60 | 9.61 / 3.34 | 27.70 |
| E + HX-TS HIGH | 4.095 | 2.585 | 9.30 | 18.57 | 9.76 / 3.35 | 27.67 |
| K RO Wave32 | 8.142 | 4.577 | 9.82 | 19.99 | 11.06 / 3.57 | 29.76 |
| K RO + LS1 4K | 9.861 | 5.583 | 9.26 | 19.94 | 10.44 / 3.60 | 29.67 |

Single timings cover frames 1–7 with transfers between submissions. Repeated timings measure throughput on repeated inputs with evolving history. Clocks were uncontrolled. Combined timings sum stages and exclude copies between them. **Neither replay column measures gameplay FPS.**

Lap measures local edge contrast. RMS measures frame-to-frame luma change, including real motion. We measured frames 2–7 at `1440p`, downsampling LS1 with Lanczos. Eight frames cannot establish long-term stability or rule out trails.

![Frame 7 comparison of stock E, Wave32 E, three HX-TS levels, read-only K and K with LS1](images/sheet_e33_bc250_helixfx_replay.png)

*Compare the red trees in column three with the moving transparent effect in column four.*

- **HX-TS MED** reduced tree RMS from `3.97` to `3.34` (−15.9%) versus replay E, with 1.4% lower tree Lap. HIGH gave no further tree improvement.
- **K RO Wave32** took `4.577 ms` in repeated replay, close to live K32 at `4.645 ms`. The two methods have different timing boundaries.
- **K RO + LS1** added `1.005 ms` for `3840×2160` in the separately timed LS1 stage. Totals round independently. No obvious halos appear in this frame. Assessing ringing or recovered detail requires a 4K reference.

![Full 3840×2160 K RO plus LS1 output with foreground grass and translucent effect](images/sheet_e33_bc250_k_ls1_4k.png)

*Frame 7 at 4K. Open the PNG at full size to inspect the grass and character outlines.*

The supplied UE5 views show no visible black ground holes of the kind seen at `720p` in GTA VI (RAGE). The engines supply different inputs and use different frame schedules. This validates the Vulkan paths on RADV, without establishing a RAGE fix or predicting PS5 timings.

**Strict BYOF (bring your own files).** This study shares only measurements and PNGs. No proprietary model files, binaries or raw captures are included.

---

## Lossless Same-Scene Comparison (`720p → 1440p`)

**December 21, 2026 · base PS5 · firmware 11.40 · GTA VI (`PPSA38500`) · `helixfx-external.elf` build `s8.105`**

Real display scanout captured losslessly (`3840 × 2160`, SDR 8-bit → RGB PNG) in **one session, same frozen scene** (fixed camera, time of day stopped, no game restart). All 4 modes: **FG OFF, RCAS OFF, color grade OFF, `fsr4-skip-taa` ON, `0` errors / build fails / skipped frames.**

![2x2 overview: Game TAA, HELIXSR E (NT16), FSR4 Full, HELIXSR K at 720p to 1440p on a base PS5](images/panel_overview_2x2.png)

*Full-scene 2×2 overview — top-left `GAME TAA`, top-right `HELIXSR E (NT16)`, bottom-left `FSR4 Full (P5h_33)`, bottom-right `HELIXSR K (HXPS5K01)`. Click for the full-resolution `3840 × 2160` image.*

![Pixel-exact 2x/3x nearest-neighbor zoom of 4 static ROIs across all 4 modes](images/panel_crops_2x_3x.png)

*Four static regions at pixel-exact `2×` / `3×` nearest-neighbor zoom (no filtering): distant bridge & cables, foliage & boathouse siding, ice cooler cans & wood deck, propane tank `"amigas"` text & shadow. Click for the full-resolution `3840 × 3048` panel.*

| Base PS5 · `1280×720 → 2560×1440` | **Game TAA** (native) | **HELIXSR E** (`NT16`, `fc3b446c`) | **FSR4 Full** (`P5h_33`, `283689c9`) | **HELIXSR K** (`HXPS5K01`, `a2915641`, no D2) |
| --- | ---: | ---: | ---: | ---: |
| Upscaler GPU (min–avg) | — | **1.98–2.03 ms** | 4.00–4.12 ms | 5.04–5.20 ms |
| FPS (15 s avg, FG OFF) | **47.27** | 46.96 | 46.53 | 43.66 |
| Chain VRAM | 0 MiB | **142.5 MiB** | 149.7 MiB | 263.68 MiB |
| Kernels / warm cache load | — | 16 Wave32 / 221 ms | 14 / **214 ms** | 34 Wave32 (`33+1`) / 512 ms |
| Laplacian — global (HUD excluded) | 39.23 | 93.91 | 72.70 | **120.70** (`3.08×` TAA) |
| Laplacian — ROI 1 bridge & cables | 39.31 | 102.19 | 100.50 | **186.31** (`4.74×` TAA, `+85%` vs FSR4 Full) |
| Laplacian — ROI 2 foliage & siding | 33.08 | 90.69 | 58.72 | **117.58** (`3.55×` TAA, `+100%` vs FSR4 Full) |
| Laplacian — ROI 3 cooler & deck | 220.12 | 404.13 | 338.87 | **419.24** |
| Laplacian — ROI 4 propane `"amigas"` | 78.11 | 218.79 | 161.91 | **225.83** |
| Errors / build fails / skipped | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |

**HELIXSR K + `MOTION x2` frame generation (separate FG-ON validation, 1440p):** `4.72–4.80 ms` HXK + `4.79–4.89 ms` FG, locking **`29.98 → 59.96 fps`**, `263.7 MiB` chain + `178 MiB` FG pool, `118+ MiB` free kernel RAM.

- **HELIXSR E (`NT16`)** costs about **half** the GPU time of FSR4 Full and runs at practically native-TAA frame rate (`46.96` vs `47.27 fps`), while measuring sharper than FSR4 Full in every region.
- **HELIXSR K** is the sharpest mode in all four regions and keeps the thin bridge cables most continuous, at `5.04–5.20 ms`.
- **FSR4 Full** is a clear step up from TAA, but softer than E and K on micro-detail.

> **How to read the numbers:** Laplacian variance measures **high-frequency energy** — higher means sharper, but it is **not** a standalone perceptual fidelity score (aliasing and noise also raise it). Camera, time of day and all 4 cropped ROIs are **100% static**; the character plays a minor idle animation (most visible in `03_fsr4_full`), which is why the ROIs avoid him. Full method and per-mode details are in [RESULTS.md](RESULTS.md).

---

## Original Bring-Up Proof (December 18, 2026 · Model E · `1080p → 1440p`)

The first live demonstration, recorded before the BYOF loader existed. Kept here as the original bring-up proof.

[Watch the original demo on YouTube](https://youtu.be/miZkKLN0IvU)

*Continuous single-take proof on a base PS5 (firmware 11.40): cold login, firmware screen, WebKit autoloader & payload launch, GTA VI loading (4× sped up), and live switching between **`HELIXSR E` (DLSS Model E)**, **`GAME TAA`**, **`FSR4 (SOLIZ Lite)`**, and **`FSR4 FULL (FSR 4.1.2)`** at 1080p → 1440p — [Watch on YouTube](https://youtu.be/miZkKLN0IvU).*

> **Note on the demo video:** Many of the UI/transition glitches visible in the video (such as brief flash/dark transition frames when toggling upscalers live, the weapon wheel popping up on menu button combos, or minor HUD/overlay quirks) come from the experimental ViceFX hook and live-switching layer — **not** from the DLSS Model E reconstruction network itself.

### Base PS5 Live Measurements (`1080p → 1440p`, Dec 18)

| Base PS5 · Firmware 11.40 · GTA VI (`PPSA38500`) | Live Observation |
| --- | --- |
| **Resolution (render → output)** | 1920 × 1080 → 2560 × 1440 |
| **Upscaler** | NVIDIA DLSS Model E (via HelixSR 3.4.1 Vulkan) |
| **Model E GPU reconstruction time** | **2.97 ms** average (305 samples across 39 post-transition windows) |
| **Chain-specific VRAM allocations** | **177.5 MiB** |
| **Block insertions (post-transition)** | **18,172 / 18,172** |
| **Native Game TAA skips** | **18,370 frames** (`0.00 ms` TAA after switching to `SKIP`) |
| **Frame generation** | **ViceFX MOTION** active (`30 → 60`, 59.94 Hz) |
| **APU power (ViceFX overlay, spot readings)** | **200 W** (`HELIXSR E`) vs **220 W** (`FSR4 FULL`) — 20 W / 9.1% lower |

> **Measurement notes:** In the same session, short 8-block samples recorded **2.28 ms** for `FSR4 SOLIZ Lite` and **4.06 ms** for `FSR4 FULL` (different camera/scene; provided as context only). The APU power figures are spot gameplay readings from the ViceFX overlay and still need a controlled same-scene comparison. Texture streaming returned to normal on this console after switching `kstuff` versions. See [RESULTS.md](RESULTS.md) and the raw [40-window timing CSV](ps5-1440p-skip.csv) for full methodology and caveats.

---

## How DLSS Runs on PlayStation 5

This independent experiment executes **NVIDIA’s DLSS Model E and Model K** neural networks directly on a **base PlayStation 5’s RDNA2 GPU** under the original PS5 system software (no Linux, no external PC streaming):

- **Compute shaders on PS5 (`HelixSR` + `ps5vk`)**: Reuses Vulkan SPIR-V compute shaders and weights prepared locally with [HelixSR](https://github.com/lonewolf0622/HelixSR) from the user’s own DLSS DLL, compiled natively on the console through Mihawk-99’s Mesa/ACO-based [PS5 Vulkan (`ps5vk`)](https://github.com/mihawk-99/PS5_Vulkan) driver — now as Wave32 kernels (16 for Model E `NT16`, 33+1 for Model K).
- **Strict BYOF packs**: Nothing proprietary is embedded in the payload. Users build `.hxbin` (HelixSR) and `.f4bin` (FSR4) packs locally with [`ps5-helixfx-packer`](https://github.com/mateusgiordani/ps5-helixfx-packer); [`ps5-helixfx`](https://github.com/mateusgiordani/ps5-helixfx) loads and verifies them from the console at runtime.
- **Zero-queue inline injection (`ViceFX F4`)**: Integrated into [ViceFX](https://github.com/windystrife/ps5-vicefx)’s inline compute-chain path (`ps5vk_ps5_build_inline`), recording the network directly into GTA VI’s own graphics command buffer with per-frame jitter, temporal history tracking, and reset handling.
- **Live game inputs & native TAA replacement**: Reads GTA VI’s real-time HDR color, depth, and render-resolution motion vectors, writes the reconstructed output directly into the game’s upscaler target, and skips the game’s native TAA dispatches (`Game TAA: SKIP` / `fsr4-skip-taa`).
- **Side-by-side in-game switching**: The `HELIXFX` menu switches live between **`HELIXSR E`**, **`HELIXSR K`**, **`GAME TAA`**, **`FSR4` Lite / Full**, with **MOTION / FSR3 / LSFG** frame generation available alongside.

---

## How It Was Built (Overview)

1. **Local Model E build (PC / BC-250 reference)**: Prepared the DLSS Model E network locally with HelixSR 3.4.1 (`--vulkan` build from NVIDIA’s 310.7.0 DLL) to get the weights and Vulkan SPIR-V kernels, verified against the identical weights from my AMD BC-250 installation (*Clair Obscur: Expedition 33*).
2. **Vulkan compute-graph capture & memory compaction**: Recorded a synthetic Vulkan evaluation using render-resolution motion vectors (`MVLowRes` / `mvlo`, matching GTA VI) to extract the compute pipelines, descriptor layouts, weight upload offsets, and per-frame uniform buffer offsets (`jitter`, `previous jitter`, and `reset`). Pruning internal images and staging buffers never bound by any shader cut internal 1440p VRAM from ~255 MiB to 177.5 MiB at bring-up (now **142.5 MiB** for Model E `NT16`).
3. **`ps5vk` driver bring-up on base PS5**: Worked around missing `R16_SFLOAT` storage image support using `R16G16_SFLOAT`, compiled all pipelines inside ViceFX’s compiler arena scope (`lsfg_heap_scope`) with zero arena misses, and validated temporal history and reset off-screen before going live.
4. **Live ViceFX F4 inline integration**: Serialized the compute dispatches via `ps5vk_ps5_build_inline()` directly into GTA VI’s own command buffer, bound live game color/depth/motion/output views, rewrote in-stream PM4 barriers to ViceFX’s block fence, and updated per-frame jitter/reset constants.
5. **Model K (`HXPS5K01`) & Wave32**: Ported the Preset K Transformer network as 33+1 Wave32 kernels, including a `21 × s_bfe` wave-id fix (`0 LEFT`), running at `5.04–5.20 ms` at `720p → 1440p`.
6. **BYOF payload (`ps5-helixfx`)**: Moved all model data out of the payload into user-built `.hxbin` / `.f4bin` packs, and added a built-in `nullfs` sandbox self-mount so no ShadowMount+ setup is needed.

---

## Roadmap

**Shipped:**

- ✅ **External BYOF loader** — `helixfx-external.elf` (`NODLL=1`) with zero embedded proprietary weights/shaders, loading user-built `.hxbin` / `.f4bin` packs ([`ps5-helixfx`](https://github.com/mateusgiordani/ps5-helixfx) + [`ps5-helixfx-packer`](https://github.com/mateusgiordani/ps5-helixfx-packer)).
- ✅ **6 resolution pairs** supported by the BYOF packs.
- ✅ **DLSS Model K (Preset K Transformer, `HXPS5K01`)** live on base PS5, including `MOTION x2` frame generation (`29.98 → 59.96 fps`).
- ✅ **Zero ShadowMount+ dependency** — built-in `nullfs` sandbox self-mount.
- ✅ **Controlled same-scene comparison** across all four modes (lossless capture above).
- ✅ **Public release** of `ps5-helixfx` (`v1.0.0`) and `ps5-helixfx-packer`.

**Next:**

- **Controlled same-scene power comparison** (the Dec 18 APU figures are still spot readings) and further fine shadow/motion/alpha investigation.
- **Native on-console PS5 preparation (open to HelixSR collaboration)**: Preparing the kernels still requires a PC. If the [HelixSR](https://github.com/lonewolf0622/HelixSR) team collaborates on a PS5 target or opens more of the setup pipeline, the long-term goal is a PS5-native builder.

Read the original story in [ANNOUNCEMENT.md](ANNOUNCEMENT.md) (English) or [ANUNCIO.md](ANUNCIO.md) (Português).

---

## Credits & Acknowledgments

This experiment only exists because of the foundation built by the PS5 homebrew, Linux/BC-250, and open graphics communities:

| Project / Author | Contribution |
| --- | --- |
| **[lonewolf0622 · HelixSR](https://github.com/lonewolf0622/HelixSR)** | Local Model E / Model K preparation and AMD compute shader implementation |
| **[windystrife · ViceFX](https://github.com/windystrife/ps5-vicefx)** | ViceFX F4 inline runtime, FSR4 on PS5, `SKIP TAA`, SOLIZ Lite, and the in-game menu (`MENU BY WINDYSTRIFE`) that `ps5-helixfx` forks |
| **[Swordpdf · ps5-mvfg](https://github.com/Swordpdf/ps5-mvfg) & [PS5SX2](https://github.com/Swordpdf/PS5SX2)** | Payload foundation, in-game menu, presentation, MOTION frame generation, and build tooling |
| **[Mihawk-99 · PS5 Vulkan](https://github.com/mihawk-99/PS5_Vulkan) & [Mesa/RADV](https://mesa3d.org/)** | PS5 Vulkan driver (`ps5vk`) and Mesa/ACO shader compiler infrastructure |
| **[NVIDIA](https://github.com/NVIDIA/DLSS)** | Original DLSS Model E / Model K neural networks and weights |
| **[AMD GPUOpen](https://gpuopen.com/)** | FidelityFX, FSR, and reference upscaling/frame-generation technologies |
| **[ps5-payload-dev](https://github.com/ps5-payload-dev/sdk)** | PS5 payload SDK and toolchain |
| **[OptiScaler](https://github.com/optiscaler/OptiScaler) & BC-250 Community** | Reference PC/Linux testing environment |
| **[dmorazasanchez · KytyPS5 Native](https://github.com/dmorazasanchez/KytyPS5-Native---BC-250-HelixSR-)** | Related independent Linux implementation running HelixSR on BC-250 |

See [CREDITS.md](CREDITS.md) for the complete list of PS5 scene contributors, researchers, patch authors, and third-party notices.

---

> **Disclaimer:** This repository contains documentation, screenshots, and timing measurements only. It does **not** distribute executables, payloads, model weights, proprietary shaders, DLLs, `.hxbin` / `.f4bin` packs, or game files. The code lives in [`ps5-helixfx`](https://github.com/mateusgiordani/ps5-helixfx) and [`ps5-helixfx-packer`](https://github.com/mateusgiordani/ps5-helixfx-packer) (GPL-3.0, strict BYOF). Independent community project with no affiliation with or endorsement from NVIDIA, AMD, Sony, or Rockstar.
