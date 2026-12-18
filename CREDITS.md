# Credits & Acknowledgments

## Core Projects & Contributions

| Project / Author | Contribution |
| --- | --- |
| **This port** | Integration of DLSS Model E into ViceFX F4, temporal history handling, menu integration, and base PS5 validation |
| **[NVIDIA](https://github.com/NVIDIA/DLSS)** | Original DLSS Model E neural network architecture and weights |
| **[lonewolf0622 · HelixSR](https://github.com/lonewolf0622/HelixSR)** | Local model preparation and AMD compute shader implementation |
| **[windystrife · ViceFX](https://github.com/windystrife/ps5-vicefx)** | ViceFX F4 inline runtime, FSR4 on PS5, `SKIP TAA`, and SOLIZ Lite training |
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

---

[Back to README](README.md) · [Full Write-up (EN)](ANNOUNCEMENT.md) · [Relato Completo (PT-BR)](ANUNCIO.md) · [Measurements](RESULTS.md)
