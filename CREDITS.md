# Credits & Acknowledgments

## Project Repositories

| Repository | Role |
| --- | --- |
| **[mateusgiordani/ps5-helixfx](https://github.com/mateusgiordani/ps5-helixfx)** | Unified strict-BYOF PS5 payload (`helixfx-external.elf`, `NODLL=1`): built-in `nullfs` sandbox self-mount (no ShadowMount+ dependency), HelixSR Model E + Model K, external FSR4 Lite/Full, MOTION/FSR3/LSFG, `HELIXFX` in-game menu with the `MENU BY WINDYSTRIFE` footer. GPL-3.0 fork of [ViceFX](https://github.com/windystrife/ps5-vicefx). |
| **[mateusgiordani/ps5-helixfx-packer](https://github.com/mateusgiordani/ps5-helixfx-packer)** | Standalone BYOF pack generator & verifier for `.hxbin` / `.f4bin`. |

Both repositories are currently private while the owner finishes pre-release review.

## Core Projects & Contributions

| Project / Author | Contribution |
| --- | --- |
| **This port ([ps5-helixfx](https://github.com/mateusgiordani/ps5-helixfx) / [ps5-helixfx-packer](https://github.com/mateusgiordani/ps5-helixfx-packer))** | Integration of DLSS Model E and Model K (`HXPS5K01`) into ViceFX F4, Wave32 kernels, temporal history handling, strict-BYOF loader and pack tooling, `nullfs` self-mount, menu integration, and base PS5 validation |
| **[NVIDIA](https://github.com/NVIDIA/DLSS)** | Original DLSS Model E (CNN) and Model K (Transformer) neural network architectures and weights |
| **[lonewolf0622 · HelixSR](https://github.com/lonewolf0622/HelixSR)** | Local model preparation and AMD compute shader implementation |
| **[windystrife · ViceFX](https://github.com/windystrife/ps5-vicefx)** | ViceFX F4 inline runtime, FSR4 on PS5, `SKIP TAA`, SOLIZ Lite training, and the in-game menu (`MENU BY WINDYSTRIFE`) that `ps5-helixfx` forks |
| **[Swordpdf · ps5-mvfg](https://github.com/Swordpdf/ps5-mvfg)** | Payload foundation, in-game menu, presentation layer, and MOTION frame generation |
| **[Mihawk-99 · PS5 Vulkan](https://github.com/mihawk-99/PS5_Vulkan) & [Mesa/RADV](https://mesa3d.org/)** | PS5 Vulkan driver (`ps5vk`) and Mesa/ACO compiler infrastructure |
| **[AMD GPUOpen](https://gpuopen.com/)** | FidelityFX, FSR, and reference upscaling/frame-generation technologies |
| **[ps5-payload-dev](https://github.com/ps5-payload-dev/sdk) & [Swordpdf · PS5SX2](https://github.com/Swordpdf/PS5SX2)** | PS5 payload SDK and cross-compilation tooling |
| **[OptiScaler](https://github.com/optiscaler/OptiScaler) & BC-250 Community** | Reference PC/Linux testing environment |

## PS5 Scene & Upstream Community

The following contributors are credited in upstream [ViceFX](https://github.com/windystrife/ps5-vicefx#contributors) and [ps5-mvfg](https://github.com/Swordpdf/ps5-mvfg). Please refer to those upstream repositories for detailed attribution. These acknowledgments recognize prior code, research, reports, and testing — they do not imply direct participation in or endorsement of this port.

- **Firmware, video, tools & testing** — bsk193, hadobedo, dr00tb, thenayr, dilalej, illusionyy, matteobakalli, syedshaazam6-dev, XarquiZ, artjsalina5, unsuns06, iliyanpetevpetrov, JMUtechnologies, Alez36, Dreh42, emrankha97, Aznracer.
- **Rendering, HUD, resolution & motion** — arctco, ljk1291, VibePorter, emoose, idarius, holdmysocks, newHeath.
- **Patches, research & diagnostics** — Lilpez ([LPZ Framegen](https://github.com/Lilpez/LPZ-Framegen)), ZiZc3 ([VI-Patch](https://github.com/ZiZc3/VI-Patch)), Roospi22, OverkillLabs3, Kemerd ([Broadside-RT](https://github.com/Kemerd/Broadside-RT)), HSgod, Eizovoid, leomars32012-cyber, TaPiOn-, Tombons.
- **Game graphics settings** — larp / kittygasm for the graphics settings format and keys referenced by ViceFX.
- **Telemetry & UI** — X1NONs ([PrefBar](https://github.com/X1NONs/PrefBar)), [OnionHEN Mod](https://github.com/windystrife/onionhen-mod), and DejaVu Fonts.
- **Console infrastructure** — Teams and contributors behind `kstuff`, ELF Loader, ShadowMountPlus, and the PS5 logging/FTP services used during hardware testing.

## Related Work

- **[dmorazasanchez · KytyPS5 Native](https://github.com/dmorazasanchez/KytyPS5-Native---BC-250-HelixSR-)** documents a related Linux implementation on BC-250 building on Superkeka, MastaG, HelixSR, and Kyty. That is an independent line of work; this demonstration focuses specifically on GTA VI running on the original base PS5 system software via ViceFX.

## Upstream Notices

- [HelixSR source availability](https://github.com/lonewolf0622/HelixSR/blob/main/SOURCE.md)
- [HelixSR third-party notices](https://github.com/lonewolf0622/HelixSR/blob/main/THIRD_PARTY_NOTICES.md)

## License & Disclaimer

`ps5-helixfx` and `ps5-helixfx-packer` are GPL-3.0 and follow a **strict BYOF** model: they distribute **zero** proprietary weights, shaders, or DLLs. Users build their own packs locally from software they legitimately own. This is an independent community project with no affiliation with, or endorsement from, NVIDIA, AMD, Sony, or Rockstar.

---

[Back to README](README.md) · [Full Write-up (EN)](ANNOUNCEMENT.md) · [Relato Completo (PT-BR)](ANUNCIO.md) · [Measurements](RESULTS.md)
