# From the BC-250 to a base PS5 — running DLSS Model E in GTA VI with HelixSR and ViceFX

**December 18, 2026 · Experimental demonstration on real hardware**

> **Update (December 21, 2026):** This post is kept as the original Model E bring-up story. The project has since moved to the strict-BYOF payload [**ps5-helixfx**](https://github.com/mateusgiordani/ps5-helixfx) and the pack tool [**ps5-helixfx-packer**](https://github.com/mateusgiordani/ps5-helixfx-packer) (both private during pre-release review), now with DLSS **Model K** (`HXPS5K01`) as well. See the lossless same-scene comparison in [README.md](README.md) and [RESULTS.md](RESULTS.md).

[![Watch live demonstration on YouTube](https://img.youtube.com/vi/miZkKLN0IvU/maxresdefault.jpg)](https://youtu.be/miZkKLN0IvU)

*Live single-take demonstration on a base PS5 (firmware 11.40) switching between `HELIXSR E`, `GAME TAA`, `FSR4`, and `FSR4 FULL` — [Watch on YouTube](https://youtu.be/miZkKLN0IvU).*

I built [HelixSR](https://github.com/lonewolf0622/HelixSR) on my AMD BC-250 to play *Clair Obscur: Expedition 33*. Seeing Model E work there made me wonder whether I could use the compute path in ViceFX to run the same network on my PS5.

I now have **NVIDIA’s DLSS Model E running live in GTA VI on a base PS5 with firmware 11.40**. To the best of my knowledge, this is the first public demonstration of that combination through ViceFX on the original PS5 system software. If you know of an earlier demonstration, please send it my way so I can credit it.

### What I ported

I used Model E weights from my BC-250 installation. The local setup used NVIDIA’s 310.7.0 DLL. The BC-250 build only had DirectX shaders (DXIL), so I used the Vulkan shaders from a second HelixSR 3.4.1 build on Windows. I verified that both builds had identical weights.

My contribution was integrating the network into the [ViceFX](https://github.com/windystrife/ps5-vicefx) rendering path. It uses the game's color, depth and motion vectors, tracks frame history and writes the reconstructed output. I can switch between GAME TAA, FSR4, FSR4 FULL and HELIXSR E in the game menu.

The PS5 runs the reconstruction locally. I prepared the model on PC before the test. **ViceFX MOTION** handled frame generation. This is an independent experiment with no official support from NVIDIA, Sony, AMD or Rockstar.

### What I verified in the game

**I tested HelixSR live only at 1080p input and 1440p output.** A live 4K build is planned for later. The earlier 4K test ran off-screen.

At **1920 × 1080 input and 2560 × 1440 output**, Model E averaged **2.97 ms of GPU time** with native TAA set to SKIP. ViceFX reported **177.5 MiB** of chain-specific allocations. The session recorded **18,370 frames** on which the native TAA dispatches were skipped.

The ViceFX overlay showed **220 W of APU power with FSR4 FULL and 200 W with HelixSR E**. The reading was 20 W lower, about 9.1%. I want to repeat the comparison in the same scene before drawing conclusions about average power savings.

On my PS5, texture streaming returned to normal after I switched kstuff versions. I haven’t isolated the cause of the earlier delay.

I liked the sharpness and how the image held up in motion. I did notice a small shadow detail on Lucia’s shorts that looked off. I want to compare the same scene across modes before attributing it to the upscaler.

Next I want to explore preparing the model directly on the PS5. That step still depends on a PC. More source availability from HelixSR could help if the team decides to release it.

### Credits

Thank you to **[lonewolf0622](https://github.com/lonewolf0622/HelixSR)** for HelixSR, **[windystrife](https://github.com/windystrife/ps5-vicefx)** for ViceFX and its F4 path, **[Swordpdf](https://github.com/Swordpdf/ps5-mvfg)** for ps5-mvfg, the menu and frame generation, and **[Mihawk-99](https://github.com/mihawk-99/PS5_Vulkan)** for the PS5 Vulkan driver. NVIDIA created Model E. Thanks to the many developers and testers in the PS5 scene who made this work possible.

Also worth checking out is the related [KytyPS5 Native work on Linux](https://github.com/dmorazasanchez/KytyPS5-Native---BC-250-HelixSR-) with HelixSR on the BC-250.

[Full credits](CREDITS.md) · [Measurements and limitations](RESULTS.md) · [40 reporting windows](ps5-1440p-skip.csv)

This is a technical demonstration. No executables, weights, proprietary shaders or game files are included.
