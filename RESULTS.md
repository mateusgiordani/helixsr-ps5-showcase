# Base PS5 Measurements

[Showcase](README.md#helixfx-v150-and-v149) · [Live timings](#base-ps5-measurements-v15) · [Prism5 FSR 3.1.6](#prism5-fsr-316) · [Guard](#optional-f4w-guard) · [Open checks](#open-checks) · [Finish shootout](#bc-250-finish-shootout) · [v1.4.8 results](#helixfx-v148)

## HelixFX v1.5.0 and v1.4.9

Live results come from the Slim test build, v1.5-rc1, from which both releases are made. The Full build has not had its own console run, and the final files add new version labels.

All four sessions used a Base PS5 (CFI-1014A, FW 11.40) running GTA VI (PPSA38500) in SDR with stock game graphics. Every completed sample recorded zero block build failures.

<a id="base-ps5-measurements-v15"></a>
### Base PS5 finishes and MOTION

MOTION was on. The first six rows render at 1080p, rebuild at 1440p and finish at 4K. Upscaler and MOTION times are separate. Real FPS excludes generated frames.

| Mode | Finish | Upscaler ms | MOTION ms | Real FPS |
|---|---|---:|---:|---:|
| K HYBRID | **CR-SHARP (default)** | **5.25** | 3.01 | 32.98 |
| K HYBRID | Lanczos2-AR | 5.66 | 3.04 | 32.56 |
| K HYBRID | CR-SHARP, set by switch | 5.40 | 3.05 | 33.46 |
| E FAST | **Catmull-Rom (default)** | **3.24** | 2.98 | 36.67 |
| E FAST | CR-SHARP | 3.16 | 2.98 | 37.00 |
| E FAST | Bilinear | 3.16 | 2.98 | 37.27 |
| Native 1440p AA with E | None | 2.79 | 4.81 | 27.94 |

- **K HYBRID:** the new default saved 0.41 ms. Two samples of the same CR-SHARP finish differed by 0.15 ms, so expect some variation.
- **E FAST:** the three finishes are within 0.08 ms, which is too close to rank. An earlier session put Catmull-Rom ahead of CR-SHARP by 0.12 ms.

[Open the lossless live crops](images/v15-base-ps5-live.png)

### Prism5 FSR 3.1.6

An optional upscaler that uses the FSR 3.1.6 shaders from [Prism5](https://github.com/HSgod/Prism5) by HSgod and contributors, with our FP32 speed changes. It ran at 1080p to 4K with frame generation off.

| Mode | Upscaler ms | Real FPS | Pool MiB |
|---|---:|---:|---:|
| Without RCAS | **2.35** | 41.37 | 144 |
| With RCAS | **3.01** (RCAS 0.67) | 40.19 | 144 |

Switching to E FAST returned all 144 MiB of the pool, and free memory rose from 602.6 to 746.7 MiB. That is still 2.0 MiB below the 748.7 MiB free before it started. See [open checks](#open-checks).

### Optional F4W Guard

Off by default. LSFG 3.1 with E FAST at 1080p to 4K.

| Session | LSFG ms | Real FPS | Guarded blocks | Rejected at 1080p |
|---|---:|---:|---:|---:|
| Guard off | 1.71 | 38.38 | – | – |
| Guard on, same session | 3.05 (**+1.34**) | 36.61 | 2,121 | 0 |
| Guard on, separate launch | 3.14 | 36.90 | 1,991 | 0 |

| Guard pass | Same session ms | Separate launch ms |
|---|---:|---:|
| 7 | 0.22 | 0.23 |
| 9 | 1.09 | 1.12 |
| 11 | 0.05 | 0.05 |

- **Memory:** building the guard took 64.0 MiB. Free memory after the 4K upscaler loaded was 248.6 MiB with it and 376.8 MiB without, about 128 MiB lower.
- **Rejections:** all 94 and 176 rejected blocks came from the 1440p start of each session. The guard only handles renders up to 1080p.
- **Phone and HUD:** exact UI masks stayed off (`uimask=0`), so these sessions do not prove phone repair. Translucent text is not restored. Work on it is planned for v1.5.1.

On BC-250, synthetic paired masks let the guard repair all 57,524 damaged opaque phone pixels and all 12,768 damaged stationary bezel pixels around a scrolling screen. The synthetic clean night frame was unchanged. [Back to the showcase](README.md#helixfx-v150-and-v149)

### Open checks

Both Guard sessions passed every check. The other two did not finish:

- **FSR3 at native 1440p AA:** the faster path did not activate, so the session with the finish timings ended incomplete.
- **Memory after Prism5 FSR 3.1.6:** the session failed its strict memory check because of the 2.0 MiB difference above. We have not found the cause. The later steps in that session did not run.
- **Not tested on the console:** HDR frame generation, LSFG 4.0 with the guard, and the Full build.

### BC-250 finish shootout

RADV GFX1013, Wave32, sampled 1850 MHz. Each full-pipeline median uses 68 matched frame pairs from a tiled night capture replay. The text and fence scores use a moving analytic chart. Higher text correlation and lower fence error are better.

| Mode | Finish | Full ms | Text NCC | Fence MAE | Night delta RMS |
|---|---|---:|---:|---:|---:|
| K HYBRID | Lanczos2-AR | 5.502 | 0.9550 | 0.1200 | 0.00378 |
| K HYBRID | CR-SHARP | 5.036 | 0.9589 | 0.1088 | 0.00432 |
| E FAST | Bilinear | 2.739 | 0.9399 | 0.0837 | 0.00232 |
| E FAST | Catmull-Rom | 2.764 | 0.9482 | 0.0758 | 0.00280 |
| E FAST | CR-SHARP | 2.804 | 0.9509 | 0.0706 | 0.00327 |

K saved 0.466 ms in replay. CR-SHARP and Bilinear stayed inside the four surrounding source texels’ RGB bounds on every tested crop. K Lanczos2-AR exceeded those bounds on 866,851 of 25,559,040 channels (3.39%). Even tiny departures count. Temporal variation includes real motion and detail changes, so a higher value alone cannot establish visible flicker.

[![3× nearest-neighbor crops of moving text, fence edges and night detail across HelixFX finishes](images/v15-bc250-finishes.png)](images/v15-bc250-finishes.png)

### Earlier v1.5-rc0 samples

These add K HYBRID with Catmull-Rom and Bilinear, plus the frame-generator comparisons. SDR, MOTION on, 1080p render, 1440p intermediate and 4K output.

| Mode | Finish | GPU ms | Pool MiB | Real FPS |
|---|---|---:|---:|---:|
| K HYBRID | Lanczos2-AR | 5.80 | 236 | 33.78 |
| K HYBRID | CR-SHARP | 5.27 | 236 | 33.31 |
| K HYBRID | Catmull-Rom | 5.29 | 236 | 33.09 |
| K HYBRID | Bilinear | 5.30 | 236 | 33.19 |
| E FAST | Catmull-Rom | 3.17 | 274 | 36.54 |
| E FAST | CR-SHARP | 3.29 | 274 | 36.48 |

Separate E FAST frame-generation comparisons recorded −0.082 ms for MOTION PASS 6 and −0.116 ms for FSR3 SDR at 1080p to 4K. These are single-run samples, and two native AA runs on the same general FSR3 resolve differed by 0.047 ms. [Open the earlier crops](images/v15-rc0-base-ps5.png)

## HelixFX v1.4.8

If you use Trainer, World or Extras, move to [v1.4.9](README.md#helixfx-v150-and-v149). It replaces v1.4.8 as the last Full release.

On Base PS5 (CFI-1014A, 12,438 MiB, FW 11.40), three GTA VI v1.4.8 RC1 sessions with stock game graphics recorded zero crashes and zero block build failures. At 1080p to 4K with frame generation off and the dark-spot fix on MED, **HELIXSR E FAST** with Catmull-Rom averaged **3.14 ms** and **40.62 real FPS**. Unchanged direct HELIXSR E averaged **4.53 ms** and **38.32 real FPS**. These are sampled upscaler times and real frame rates in the tested scene.

With frame generation off, Catmull-Rom E FAST to 4K averaged 2.60 ms at 720p (MED), 3.14 ms at 1080p (MED) and 3.04 ms at 1440p (filter bypass). With MOTION at 1080p to 4K, Catmull-Rom, Lanczos2-AR and LS1 averaged 3.21, 3.75 and 3.85 ms respectively. K Hybrid averaged 5.71 ms with default Lanczos2-AR and 5.98 ms with LS1.

- **Dark-spot fix (hx_df v2.1)** switched live through OFF, LOW, MED and HIGH at 720p. At 1080p with FG off, MED minus OFF was +0.02 ms on FAST and +0.11 ms on direct E. These differences include sampling variation.
- **1440p native AA with E** averaged 2.69 ms and 30.63 real FPS with MOTION (0 MiB added to the 178 MiB pool). FSR3 on its own boot averaged 2.71 ms and 32.51 real FPS. Live pass 11 reported 0.0000% NaN/Inf motion vectors over 300 frames.
- **v15a banded menu overlay** uses 17.25 MiB of scratch memory, down 6.75 MiB. The host compared 424 SDR/HDR pictures with zero differences.
- **v146-zero-vip-overlap** uses `HXREG-LAYOUT/2`. The host compared 7 ranges against all 75 VI-Patch 1.9.5 reservations, including three Custom radio BSS ranges, and found 0 B of overlap. This checks addresses only.

### Base PS5 RC1 measurements

GPU columns show upscaler block times. Real FPS comes from the 15-second pacing samples and excludes generated frames. CR means Catmull-Rom, LZ means Lanczos2-AR and DF means dark-spot fix. The finish column records the requested configuration. Rows stay in capture order.

| Boot | Active FG | Render to output | Mode and finish | DF | GPU min (ms) | GPU avg (ms) | Real FPS |
|---|---|---|---|---|---:|---:|---:|
| 1 | MOTION | 1080 to 4K | E | MED | 4.40 | 4.66 | 35.09 |
| 1 | MOTION | 1080 to 4K | E FAST CR | MED | 3.11 | 3.21 | 37.21 |
| 1 | MOTION | 1080 to 4K | E FAST LZ | MED | 3.54 | 3.75 | 36.54 |
| 1 | MOTION | 1080 to 4K | E FAST LS1 | MED | 3.80 | 3.85 | 35.97 |
| 1 | MOTION | 1080 to 4K | E FAST CR | MED | 3.12 | 3.26 | 37.25 |
| 1 | MOTION | 1080 to 4K | E FAST LS1 | MED | 3.80 | 4.03 | 36.11 |
| 1 | MOTION | 1080 to 4K | K HYBRID LZ | N/A | 5.57 | 5.71 | 32.96 |
| 1 | MOTION | 1080 to 4K | K HYBRID LS1 | N/A | 5.85 | 5.98 | 32.65 |
| 1 | MOTION | 1440 to 1440 | E | N/A | 2.61 | 2.69 | 30.63 |
| 1 | MOTION | 1440 to 1440 | E | N/A | 2.62 | 2.84 | 30.65 |
| 1 | Off | 1080 to 4K | E | OFF | 4.27 | 4.42 | 38.59 |
| 1 | Off | 1080 to 4K | E | MED | 4.38 | 4.53 | 38.32 |
| 1 | Off | 1080 to 4K | E FAST CR | OFF | 2.96 | 3.12 | 40.85 |
| 1 | Off | 1080 to 4K | E FAST CR | MED | 3.08 | 3.14 | 40.62 |
| 1 | Off | 1080 to 4K | E FAST LS1 | MED | 3.89 | 3.96 | 39.52 |
| 1 | Off | 720 to 4K | E | MED | 4.23 | 4.37 | 46.67 |
| 1 | Off | 720 to 4K | E FAST CR | OFF | 2.41 | 2.50 | 51.10 |
| 1 | Off | 720 to 4K | E FAST CR | LOW | 2.53 | 2.67 | 50.81 |
| 1 | Off | 720 to 4K | E FAST CR | MED | 2.49 | 2.60 | 50.63 |
| 1 | Off | 720 to 4K | E FAST CR | HIGH | 2.49 | 2.60 | 50.14 |
| 1 | Off | 720 to 4K | E FAST LS1 | MED | 3.25 | 3.37 | 49.20 |
| 1 | Off | 1440 to 4K | E FAST CR | N/A | 2.92 | 3.04 | 32.47 |
| 1 | Off | 1440 to 4K | E | N/A | 4.46 | 4.61 | 30.81 |
| 2 | LSFG 3.1 | 1080 to 4K | E FAST CR | MED | 3.10 | 3.26 | 38.85 |
| 2 | LSFG 3.1 | 1080 to 4K | E FAST LS1* | MED | 3.11 | 3.20 | 38.79 |
| 2 | LSFG 3.1 | 1080 to 4K | E | MED | 4.42 | 4.59 | 36.74 |
| 2 | LSFG 3.1 | 1080 to 4K | K HYBRID LZ | N/A | 5.58 | 5.86 | 28.76 |
| 2 | LSFG 3.1 | 720 to 4K | E FAST CR | MED | 2.50 | 2.58 | 45.80 |
| 3 | FSR3 | 1440 to 1440 | E | N/A | 2.61 | 2.71 | 32.51 |
| 3 | FSR3 | 1080 to 4K | E FAST CR | MED | 3.08 | 3.26 | 34.68 |

Boot 1 stayed on MOTION for all ten FG samples, including requests for LSFG and FSR3. Boots 2 and 3 confirmed those generators separately. The two 1440p MOTION rows are distinct samples.

\* The LSFG boot recorded an LS1 request without a new chain build. Its 3.20 ms sample cannot establish LS1 performance. The 3.85 ms MOTION sample and the 3.96 ms FG-off sample at 1080p confirmed the LS1 finish. The final FSR3 sample includes a render switch and 13 history resets.

## Earlier measurements

Payload: [**ps5-helixfx**](https://github.com/mateusgiordani/ps5-helixfx) (strict-BYOF, GPL-3.0) · Pack tool: [**ps5-helixfx-packer**](https://github.com/mateusgiordani/ps5-helixfx-packer)

1. [Capture 01 — lossless same-scene comparison, `720p → 1440p` (Dec 21, 2026)](#capture-01--lossless-same-scene-comparison-720p--1440p)
2. [Original bring-up — Model E live, `1080p → 1440p` (Dec 18, 2026)](#original-bring-up--model-e-live-1080p--1440p)

---

## Capture 01 — Lossless Same-Scene Comparison (`720p → 1440p`)

**December 21, 2026 · GTA VI (`PPSA38500`) · Base PS5 Firmware 11.40 · `helixfx-external.elf` build `s8.105`**

### Summary

- **HELIXSR E (Model E, `NT16`)** costs **1.98–2.03 ms** of GPU time and runs at **46.96 fps**, close to the game’s own TAA (47.27 fps). It measures sharper than FSR4 Full in every region, at about half of FSR4 Full’s GPU cost.
- **HELIXSR K (Model K, `HXPS5K01`)** is the sharpest mode in all four regions. It costs 5.04–5.20 ms and runs at 43.66 fps (FG OFF). With `MOTION x2` frame generation it locks at **29.98 → 59.96 fps**.
- **FSR4 Full** improves clearly on TAA, but its micro-detail is softer than E and K.
- No mode had errors, build failures, or skipped frames.

![2x2 overview: Game TAA, HELIXSR E (NT16), FSR4 Full, HELIXSR K at 720p to 1440p](images/panel_overview_2x2.png)

*2×2 full-scene overview (`3840 × 2160`): top-left `GAME TAA`, top-right `HELIXSR E (NT16)`, bottom-left `FSR4 Full (P5h_33)`, bottom-right `HELIXSR K (HXPS5K01)`.*

### Method

| Item | Value |
| --- | --- |
| Console / game | Base PS5, firmware 11.40, GTA VI (`PPSA38500`), `nullfs` sandbox self-mount OK |
| Payload | `helixfx-external.elf` (`NODLL=1`), build `s8.105` |
| Resolution | render `1280 × 720` → upscaler output `2560 × 1440` |
| Capture | real display scanout, `3840 × 2160` SDR 8-bit, converted losslessly to RGB PNG |
| Scene | same session, same frozen scene (daylight pier), fixed camera, time of day stopped, no game restart; all 4 modes captured in ~1 min 48 s |
| Frame generation | OFF |
| RCAS sharpening / color grade | OFF / OFF |
| Game TAA under the upscaler | skipped (`fsr4-skip-taa`, TAA `0.00 ms`) |
| Overlays | in-game menu hidden; the stats bar stays visible at the top of the full frames |
| Measurement | settled 15 s status window per mode |

The character plays a minor idle animation (most visible in `03_fsr4_full`), so his pose differs between frames. Camera, time of day, all **4 zoom ROIs**, and the “static world” region (right half, `1650 × 1940`) are **100% static**.

### BYOF packs used

Built locally by the user with [`ps5-helixfx-packer`](https://github.com/mateusgiordani/ps5-helixfx-packer). These user-built packs are not distributed here.

| Mode | Pack | Kernels | Warm-cache load |
| --- | --- | ---: | ---: |
| HELIXSR E (`NT16`, Wave32) | Model E, 720p → 1440p | 16 | 221 ms |
| FSR4 Full (`P5h_33`) | FSR4 Full | 14 | 214 ms |
| HELIXSR K (`HXPS5K01`, Wave32, no D2) | Model K, 720p → 1440p | 34 (`33+1`, `21 × s_bfe` wave-id fix, `0 LEFT`) | 512 ms |

### Performance

| | Game TAA | HELIXSR E | FSR4 Full | HELIXSR K |
| --- | ---: | ---: | ---: | ---: |
| Upscaler GPU, min / avg | — | **1.98 / 2.03 ms** | 4.00 / 4.12 ms | 5.04 / 5.20 ms |
| Whole-frame GPU, avg | 21.10 ms | 21.22 ms | 21.42 ms | 22.83 ms |
| FPS, 15 s avg (FG OFF) | **47.27** | 46.96 | 46.53 | 43.66 |
| Chain VRAM (320 MiB pool) | 0 MiB | **142.5 MiB** | 149.7 MiB | 263.68 MiB |
| Errors / build fails / skipped | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |

**HELIXSR K + `MOTION x2` FG ON (separate FG-ON validation, 1440p):** `4.72–4.80 ms` HXK + `4.79–4.89 ms` FG, locking **`29.98 → 59.96 fps`**, `263.7 MiB` chain + `178 MiB` FG pool, `118+ MiB` free kernel RAM. This comes from a separate FG-ON session, not from the FG-OFF battery above.

### Sharpness (Laplacian variance)

Laplacian variance measures **high-frequency energy**: higher means sharper, but it is **not a standalone perceptual fidelity score** — aliasing and noise also raise it. Read it together with the zoom panel.

| Region | Game TAA | HELIXSR E | FSR4 Full | HELIXSR K |
| --- | ---: | ---: | ---: | ---: |
| Global (whole frame, HUD excluded) | 39.23 | 93.91 | 72.70 | **120.70** (`3.08×` TAA) |
| Static world (right half) | 52.34 | 140.73 | 107.13 | **164.26** (`3.14×` TAA) |
| ROI 1 — distant bridge, towers & cables (3×) | 39.31 | 102.19 | 100.50 | **186.31** (`4.74×` TAA, `+85%` vs FSR4 Full) |
| ROI 2 — foliage & boathouse siding (2×) | 33.08 | 90.69 | 58.72 | **117.58** (`3.55×` TAA, `+100%` vs FSR4 Full) |
| ROI 3 — ice cooler cans & wood deck (2×) | 220.12 | 404.13 | 338.87 | **419.24** |
| ROI 4 — propane tank `"amigas"` text & shadow (3×) | 78.11 | 218.79 | 161.91 | **225.83** |

![Pixel-exact 2x/3x nearest-neighbor zoom of 4 static ROIs across all 4 modes](images/panel_crops_2x_3x.png)

*Four static ROIs at pixel-exact `2×` / `3×` nearest-neighbor zoom (no filtering), `3840 × 3048`.*

### What the zoom panel shows

- **Bridge (ROI 1):** TAA blurs the bridge and almost erases the power cables. E and FSR4 Full give defined towers and pillars but the cables break into dots and dashes (the two are nearly tied). K keeps the cables most continuous and the pillars and road sign firmest.
- **Boathouse (ROI 2):** TAA washes out the horizontal siding; FSR4 Full is darker and softer; E and K separate the siding boards, thin branches, the AC unit, and the window.
- **Cooler (ROI 3):** E, FSR4 Full, and K all rebuild the ice, caps, and can labels; FSR4 Full is a bit softer and K slightly crisper than E. A circular in-game marker sits in the middle of the cooler in all four frames.
- **Propane tank (ROI 4):** E and K draw the `"amigas"` lettering most clearly, FSR4 Full sits between them and TAA, and TAA is soft. At 3×, all three neural upscalers show stair-stepping along the diagonal light/shadow edge.

---

## Original Bring-Up — Model E Live (`1080p → 1440p`)

**December 18, 2026 · GTA VI (`PPSA38500`, `01.002.001`) · Base PS5 Firmware 11.40 · ViceFX F4 · HelixSR 3.4.1**

### Live `1080p → 1440p` Summary

| Metric | Result |
| --- | --- |
| Render → Output | 1920 × 1080 → 2560 × 1440 |
| Upscaler | NVIDIA DLSS Model E (via HelixSR 3.4.1 Vulkan) |
| Frame generation | ViceFX MOTION, `30 → 60` mode, 59.94 Hz output |
| Native Game TAA | `SKIP` |
| Model E GPU time (weighted average) | **~2.97 ms** |
| Chain-specific VRAM allocations | **177.5 MiB** |
| Post-transition reporting windows | **39** |
| Calls with block inserted (windows 2–40) | **18,172 / 18,172** |
| GPU timing samples (windows 2–40) | **305** |
| Cumulative session TAA skips | **18,370 frames** |

### Observed APU Power (Spot Readings)

| ViceFX Overlay · APU | Power (W) |
| --- | ---: |
| `FSR4 FULL` | 220 W |
| `HELIXSR E` (DLSS Model E) | 200 W |
| Observed difference | **−20 W (−9.1%)** |

Both values were read directly from the ViceFX in-game overlay during gameplay. The APU reading covers combined CPU + GPU power. Wall power and session-wide energy averages were not measured. The CSV below records rendering timings and counters only; the two power readings were separate spot observations without a locked camera or matched measurement interval.

### Methodology & How to Read the CSV

The [timing CSV](ps5-1440p-skip.csv) preserves 40 roughly 15-second ViceFX reporting windows labeled `SKIP`:

- **Window 1** captures the live transition from `RUN` to `SKIP` and still reports `0.93 ms` of native TAA.
- **Windows 2–40** report `0.00 ms` of native TAA. Weighting each window’s rounded GPU mean by its sample count across all **305 samples** yields **2.97 ms** average GPU reconstruction time for Model E.
- The **18,370 TAA skips** come from the session-wide cumulative TAA counter, while **18,172 / 18,172 insertions** come from the per-window upscaler counter across windows 2–40. Their collection boundaries differ slightly because they are separate counters.
- GPU time covers the upscaler reconstruction block only; base game rendering and ViceFX MOTION frame generation have separate GPU costs.

### In-Session Context & Limitations

- Short 8-block samples recorded during the same session measured **2.28 ms** for `FSR4 SOLIZ Lite` and **4.06 ms** for `FSR4 FULL`. Because camera angle and scene content varied between those brief samples, they provide rough context only and are not a controlled same-scene benchmark.
- **At the time of this session, live validation covered `1080p → 1440p` only.** Earlier 4K tests (`1080p → 4K` and `720p → 4K`) were executed off-screen; live 4K integration is planned as a next step.
- Texture streaming on this console returned to normal after switching `kstuff` versions.

---

## Session 3: Base PS5 `4K60` Live Validation & Native `1440p → 4K` Upscaler Audit (`v1.4.1`, Dec 27, 2026)

Hardware-verified on the same **Base PS5 (`CFI-1014A`, Oberon GFX1013, firmware 11.40)** with **`helixfx-external.elf` `v1.4.1`** (`6d5b4d57...`, `7,040 KiB` free in the 32 MiB early region, `NODLL=1`, zero game graphics settings modified, SDR, `59.94 Hz`, `Game TAA = SKIP` `0.00 ms` under neural upscalers, `LOCK 60 FG` + `MOTION-X`).

### Native GTA VI `1440p → 4K` Upscaler Identification
A live GPU command-buffer capture (`dcbdump-deep`, `11.24 MiB`, analyzed locally with `tools/helixsr/scale_trace.py`) during native `1440P QUALITY` (`2560×1440` render/post, Game TAA, FG OFF) isolated the exact pass scaling `2560×1440` (post-tonemap) into the `3840×2160` display scanout buffer immediately before 4K HUD composition:
- **Filter:** **5-tap Catmull-Rom Bicubic** (classic cross pattern of 5 bilinear `image_sample_lz` taps — top, left, center, right, bottom — omitting the 4 diagonal corners; 125 instructions total).
- **Characteristics:** Purely isotropic (no directional edge adaptation, no `min3/max3` anti-ringing clamp), post-tonemap (`1440p` post-FX stretched `1.5×` before 4K UI), very low estimated GPU cost (`~0.2–0.3 ms`).

### Base PS5 Live `4K` Measurements (Dec 27, 2026)

| Mode | Render → Output | Upscaler Chain GPU | Total GPU + FG (`rstat` 1 min) | FPS (Real → Total) | Pool / Free Direct Mem | Build / Insert / Errors |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| **Native `1440P QUALITY`** *(FG OFF)* | `2560×1440 → 3840×2160` | Game TAA + 5-tap Catmull-Rom | `28.52 ms` *(FG OFF)* | `35.05 fps` | `0 MiB` | — |
| **Native Model K `4K`** *(`--ro-weights`, `R16F`, `linear`)* | `1280×720 → 3840×2160` | **`9.52 ms min / 9.59 ms avg`** | **`27.38 + 2.83 ms`** | **`34.16 → 59.54 fps`** | **`410 MiB` / `157.3 MiB` free** | `2,349` inserted, `0` refused / fails |
| **Native Model K `4K`** *(`hxk-tiled` `64KB_R_X` A/B)* | `1280×720 → 3840×2160` | `9.51 ms min / 9.78 ms avg` | `27.70 + 2.71 ms` | `33.18 → 59.52 fps` | `418 MiB` / `145.3 MiB` free | `linear` wins (`-0.16 ms`, `-8 MiB`) |
| **`HELIXSR K HYBRID`** *(`--ro-weights`, `R16F`, 12-tap EASU)* | `1280×720 → 1440p → 3840×2160` | **`5.48 ms min / 5.51–5.72 ms avg`** | **`23.15 + 2.71 ms`** | **`41.00 → 60.52 fps`** | **`236 MiB` / `327.3 MiB` free** | `4,018` inserted, `0` refused / fails |
| **Model E `1080p → 4K`** *(`v1.4.0`)* | `1920×1080 → 3840×2160` | `4.27 ms min / 4.50 ms avg` | `26.64 + 3.42 ms` | `34.10 → 60.41 fps` | `320 MiB` / `177.3 MiB` free | `1,616` inserted, `0` refused / fails |

### BC-250 Oberon Silicon (`AMD BC-250 RADV GFX1013`) Cross-Validation
- **`--ro-weights` (Binding 14 `NonWritable`+`Restrict`):** `11.816 ms → 11.157 ms` (**`-0.659 ms`, `-5.58%`** at matched `1,500 MHz`, `-5.53%` at `1,400 MHz`; all 8 encoder/decoder stages faster, **`7,680/7,680` CRC32C bit-exact**).
- **`easu_4k_fp32` (`1440p → 4K` 12-tap edge-adaptive Lanczos2 with anti-ringing):** **`0.8070 ms`** median (`200` dispatches, `2,884 B` GFX1013 Wave32 ISA, `0` LDS, `0` scratch, `0` invalid pixels across `8,294,400` pixels).

---

[Back to README](README.md) · [Full Write-up (EN)](ANNOUNCEMENT.md) · [Relato Completo (PT-BR)](ANUNCIO.md) · [Credits](CREDITS.md)
