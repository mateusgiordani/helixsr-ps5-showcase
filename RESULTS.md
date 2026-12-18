# Base PS5 Measurements

**December 18, 2026 · GTA VI (`PPSA38500`, `01.002.001`) · Base PS5 Firmware 11.40 · ViceFX F4 · HelixSR 3.4.1**

## Live `1080p → 1440p` Summary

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

## Observed APU Power (Spot Readings)

| ViceFX Overlay · APU | Power (W) |
| --- | ---: |
| `FSR4 FULL` | 220 W |
| `HELIXSR E` (DLSS Model E) | 200 W |
| Observed difference | **−20 W (−9.1%)** |

Both values were read directly from the ViceFX in-game overlay during gameplay. The APU reading covers combined CPU + GPU power. Wall power and session-wide energy averages were not measured. The CSV below records rendering timings and counters only; the two power readings were separate spot observations without a locked camera or matched measurement interval.

## Methodology & How to Read the CSV

The [timing CSV](ps5-1440p-skip.csv) preserves 40 roughly 15-second ViceFX reporting windows labeled `SKIP`:

- **Window 1** captures the live transition from `RUN` to `SKIP` and still reports `0.93 ms` of native TAA.
- **Windows 2–40** report `0.00 ms` of native TAA. Weighting each window’s rounded GPU mean by its sample count across all **305 samples** yields **2.97 ms** average GPU reconstruction time for Model E.
- The **18,370 TAA skips** come from the session-wide cumulative TAA counter, while **18,172 / 18,172 insertions** come from the per-window upscaler counter across windows 2–40. Their collection boundaries differ slightly because they are separate counters.
- GPU time covers the upscaler reconstruction block only; base game rendering and ViceFX MOTION frame generation have separate GPU costs.

## In-Session Context & Limitations

- Short 8-block samples recorded during the same session measured **2.28 ms** for `FSR4 SOLIZ Lite` and **4.06 ms** for `FSR4 FULL`. Because camera angle and scene content varied between those brief samples, they provide rough context only and are not a controlled same-scene benchmark.
- **Live validation here covers `1080p → 1440p` only.** Earlier 4K tests (`1080p → 4K` and `720p → 4K`) were executed off-screen; live 4K integration is planned as a next step.
- Texture streaming on this console returned to normal after switching `kstuff` versions.

---

[Back to README](README.md) · [Full Write-up (EN)](ANNOUNCEMENT.md) · [Relato Completo (PT-BR)](ANUNCIO.md) · [Credits](CREDITS.md)
