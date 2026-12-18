# HelixSR on PS5

[Português](ANUNCIO.md) · [English](ANNOUNCEMENT.md) · [Results](RESULTS.md) · [Credits](CREDITS.md) · [Video Demo](https://youtu.be/miZkKLN0IvU)

[![DLSS Model E (HelixSR) running live in GTA VI on a base PS5 via ViceFX](https://img.youtube.com/vi/miZkKLN0IvU/maxresdefault.jpg)](https://youtu.be/miZkKLN0IvU)

*Continuous single-take video on a base PS5 (firmware 11.40): boot, payload launch, and live switching between `HELIXSR E`, `GAME TAA`, `FSR4 (SOLIZ Lite)`, and `FSR4 FULL` at 1080p → 1440p — [Watch on YouTube](https://youtu.be/miZkKLN0IvU).*

I integrated NVIDIA’s DLSS Model E into GTA VI on a base PS5 using HelixSR and ViceFX. This repository documents my independent experiment and the measurements behind it.

**Live validation covers 1920 × 1080 → 2560 × 1440 only.** A live 4K build is planned. The earlier 4K run was off-screen.

| Base PS5 · firmware 11.40 | Observation |
| --- | --- |
| Model E reconstruction | 2.97 ms average GPU time across 305 samples |
| Native TAA | 18,370 skips recorded during the session |
| Frame generation | ViceFX MOTION |
| APU power in the ViceFX overlay | 220 W with FSR4 FULL, 200 W with HELIXSR E |

The APU figures are spot readings from gameplay. The 20 W difference (9.1%) needs a controlled comparison before it can be generalized. Texture streaming returned to normal on my console after switching kstuff versions.

The [timing CSV](ps5-1440p-skip.csv) covers 40 reporting windows. The [measurement notes](RESULTS.md) explain why the first window is excluded from the GPU average and why the power observations are separate.

This repository contains documentation and timing data only. It includes no payloads, model weights, shaders or game files.
