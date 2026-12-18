# NVIDIA DLSS (Model E) on PlayStation 5

**Live neural reconstruction running in GTA VI on a base PS5 (native PS5 system software, firmware 11.40) via HelixSR, ViceFX and ps5vk.**

[Watch Demo on YouTube](https://youtu.be/miZkKLN0IvU) · [Full Write-up (EN)](ANNOUNCEMENT.md) · [Relato Completo (PT-BR)](ANUNCIO.md) · [Measurements](RESULTS.md) · [Full Credits](CREDITS.md)

---

[![NVIDIA DLSS Model E (HelixSR) running live in GTA VI on a base PS5 via ViceFX](https://img.youtube.com/vi/miZkKLN0IvU/maxresdefault.jpg)](https://youtu.be/miZkKLN0IvU)

*Continuous single-take proof on a base PS5 (firmware 11.40): cold login, firmware screen, WebKit autoloader & payload launch, GTA VI loading (4× sped up), and live switching between **`HELIXSR E` (DLSS Model E)**, **`GAME TAA`**, **`FSR4 (SOLIZ Lite)`**, and **`FSR4 FULL (FSR 4.1.2)`** at 1080p → 1440p — [Watch on YouTube](https://youtu.be/miZkKLN0IvU).*

> **Note on the demo video:** Many of the UI/transition glitches visible in the video (such as brief flash/dark transition frames when toggling upscalers live, the weapon wheel popping up on menu button combos, or minor HUD/overlay quirks) come from the experimental ViceFX hook and live-switching layer — **not** from the DLSS Model E reconstruction network itself.

---

## How DLSS Runs on PlayStation 5

This independent experiment executes **NVIDIA’s DLSS Model E** neural network directly on a **base PlayStation 5’s RDNA2 GPU** under the original PS5 system software (no Linux, no external PC streaming):

- **Compute shaders on PS5 (`HelixSR` + `ps5vk`)**: Reuses the Vulkan SPIR-V compute shaders and Model E weights prepared locally with [HelixSR 3.4.1](https://github.com/lonewolf0622/HelixSR) (from NVIDIA’s 310.7.0 DLSS DLL), compiled natively on the console through Mihawk-99’s Mesa/ACO-based [PS5 Vulkan (`ps5vk`)](https://github.com/mihawk-99/PS5_Vulkan) driver.
- **Zero-queue inline injection (`ViceFX F4`)**: Integrated into [ViceFX](https://github.com/windystrife/ps5-vicefx)’s inline compute-chain path (`ps5vk_ps5_build_inline`), recording Model E directly into GTA VI’s own graphics command buffer with per-frame jitter, temporal history tracking, and reset handling.
- **Live game inputs & native TAA replacement**: Reads GTA VI’s real-time HDR color, depth, and render-resolution motion vectors, writes the reconstructed 1440p output directly into the game’s upscaler target, and skips the game’s native TAA dispatches (`Game TAA: SKIP`).
- **Side-by-side in-game switching (modified ViceFX)**: I made light modifications to ViceFX for extra flexibility during testing — expanding the menu and pipeline/descriptor setup so **`HELIXSR E (DLSS Model E)`** sits alongside **`GAME TAA`**, **`FSR4 (SOLIZ Lite)`**, and **`FSR4 FULL (FSR 4.1.2)`** (`L1 + R1 + touchpad`), gating **`Game TAA: SKIP`** so it is only toggleable when a neural upscaler is active, and keeping **ViceFX MOTION** frame generation available alongside it.

---

## Base PS5 Live Measurements (`1080p → 1440p`)

**Live validation currently covers `1920 × 1080 → 2560 × 1440` only.** A live 4K build is planned next (earlier 4K tests ran off-screen).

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

## How It Was Built (Overview)

For developers curious about how this was put together — and what it takes to reproduce with your own local artifacts:

1. **Local Model E build (PC / BC-250 reference)**: Prepared the DLSS Model E network locally with HelixSR 3.4.1 (`--vulkan` build from NVIDIA’s 310.7.0 DLL) to get the Model E weights and `wave64` Vulkan SPIR-V kernels, verified against the identical weights from my AMD BC-250 installation (*Clair Obscur: Expedition 33*).
2. **Vulkan compute-graph capture & memory compaction**: Recorded a synthetic Vulkan evaluation using render-resolution motion vectors (`MVLowRes` / `mvlo`, matching GTA VI) to extract the exact 20 compute pipelines, descriptor layouts, weight upload offsets, and per-frame uniform buffer offsets (`jitter`, `previous jitter`, and `reset`). Pruning six internal images and staging buffers never bound by any shader cut internal 1440p VRAM from ~255 MiB down to **177.5 MiB**.
3. **`ps5vk` driver bring-up on base PS5**: Resolved console-specific bring-up hurdles — worked around missing `R16_SFLOAT` storage image support using `R16G16_SFLOAT` (keeping the scalar in R), compiled all 20 `wave64` pipelines inside ViceFX’s compiler arena scope (`lsfg_heap_scope`) with zero arena misses, and validated five-frame temporal history and reset off-screen before going live.
4. **Live ViceFX F4 inline integration**: Instead of using an isolated `vkQueueSubmit` (which stalls behind the game’s 30 FPS graphics queue), serialized the 18/23 compute dispatches via `ps5vk_ps5_build_inline()` directly into GTA VI’s own command buffer in `f4_apply_after`, bound live game color/depth/motion/output views via `ps5vk_ps5_set_raw_view`, rewrote in-stream PM4 barriers to ViceFX’s block fence, updated per-frame jitter/reset constants, and added `HELIXSR E` as an extra menu entry alongside `FSR4` and `FSR4 FULL` (with `Game TAA: SKIP` enabled only when a neural upscaler is active).

---

## Roadmap

- **Live 4K & visual tuning**: Bring up live `1080p / 720p → 4K` (already validated off-screen at 5.77 ms GPU on base PS5), run controlled same-scene comparisons across all four modes (`Capture comparison`), and investigate fine shadow/motion/alpha details.
- **External user-supplied DLL / model loader**: Design a clean ViceFX payload that ships with **zero** embedded proprietary weights or shaders and instead loads a user’s own locally built HelixSR DLL / Vulkan network pack directly from `/data/` on the PS5 — allowing anyone to reproduce it safely with their own local build.
- **Native on-console PS5 preparation (open to HelixSR collaboration)**: Right now, preparing the Model E kernels still requires a PC. If the [HelixSR](https://github.com/lonewolf0622/HelixSR) team collaborates on a PS5 target or opens more of the setup pipeline, the long-term goal is a PS5-native builder so the console can prepare Model E (and future presets) directly on the PS5 without a PC.

Read the complete story in [ANNOUNCEMENT.md](ANNOUNCEMENT.md) (English) or [ANUNCIO.md](ANUNCIO.md) (Português).

---

## Credits & Acknowledgments

This experiment only exists because of the foundation built by the PS5 homebrew, Linux/BC-250, and open graphics communities:

| Project / Author | Contribution |
| --- | --- |
| **[lonewolf0622 · HelixSR](https://github.com/lonewolf0622/HelixSR)** | Local Model E preparation and AMD compute shader implementation |
| **[windystrife · ViceFX](https://github.com/windystrife/ps5-vicefx)** | ViceFX F4 inline runtime, FSR4 on PS5, `SKIP TAA`, and SOLIZ Lite |
| **[Swordpdf · ps5-mvfg](https://github.com/Swordpdf/ps5-mvfg) & [PS5SX2](https://github.com/Swordpdf/PS5SX2)** | Payload foundation, in-game menu, presentation, MOTION frame generation, and build tooling |
| **[Mihawk-99 · PS5 Vulkan](https://github.com/mihawk-99/PS5_Vulkan) & [Mesa/RADV](https://mesa3d.org/)** | PS5 Vulkan driver (`ps5vk`) and Mesa/ACO shader compiler infrastructure |
| **[NVIDIA](https://github.com/NVIDIA/DLSS)** | Original DLSS Model E neural network and weights |
| **[AMD GPUOpen](https://gpuopen.com/)** | FidelityFX, FSR, and reference upscaling/frame-generation technologies |
| **[ps5-payload-dev](https://github.com/ps5-payload-dev/sdk)** | PS5 payload SDK and toolchain |
| **[OptiScaler](https://github.com/optiscaler/OptiScaler) & BC-250 Community** | Reference PC/Linux testing environment |
| **[dmorazasanchez · KytyPS5 Native](https://github.com/dmorazasanchez/KytyPS5-Native---BC-250-HelixSR-)** | Related independent Linux implementation running HelixSR on BC-250 |

See [CREDITS.md](CREDITS.md) for the complete list of PS5 scene contributors, researchers, patch authors, and third-party notices.

---

> **Disclaimer:** This repository contains documentation and timing measurements only. It does **not** distribute executables, payloads, model weights, proprietary shaders, or game files. Independent technical demonstration with no affiliation with or endorsement from NVIDIA, Sony, AMD, or Rockstar.
