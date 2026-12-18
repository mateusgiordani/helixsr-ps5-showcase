# Medições no PS5 base · Base PS5 measurements

**18 Dec 2026 · GTA VI · PPSA38500 · 01002001 · PS5 11.40 · ViceFX F4 · HelixSR 3.4.1**

| Parâmetro / Metric | Resultado / Result |
| --- | --- |
| Render → output | 1920 × 1080 → 2560 × 1440 |
| Upscaler | NVIDIA DLSS Model E via HelixSR |
| Frame generation | ViceFX MOTION, mode 30 → 60, output 59.94 Hz |
| Game TAA | SKIP |
| GPU · Model E | ~2.97 ms |
| Alocações da cadeia / Chain allocations | 177.5 MiB |
| Janelas após a transição / Post-transition windows | 39 |
| Chamadas com bloco inserido / Calls with block inserted | 18,172 / 18,172 |
| Amostras de GPU / GPU samples | 305 |
| Contador acumulado de SKIP / Cumulative SKIP counter | 18,370 frames |

## Potência observada · Observed power

| ViceFX overlay · APU | W |
| --- | ---: |
| FSR4 FULL | 220 |
| HELIXSR E | 200 |

A leitura do HelixSR foi 20 W menor em relação aos 220 W do FSR4 FULL, uma diferença de 9,1%. Anotei essas leituras diretamente do overlay. O indicador cobre a APU, que inclui CPU e GPU. O consumo na tomada e a energia ao longo da sessão não foram medidos. O CSV registra tempos e contadores de renderização. As duas leituras de potência foram observações separadas, sem controle de cena ou duração.

The HelixSR reading was 20 W lower relative to the 220 W FSR4 FULL reading, a 9.1% difference. I read both values directly from the ViceFX overlay. The APU includes the CPU and GPU. I did not measure wall power or energy over time. The CSV records rendering timings and counters. The power observations were separate, with no matched scene or measurement interval.

## Como ler os resultados

O [CSV](ps5-1440p-skip.csv) preserva os 40 intervalos de aproximadamente 15 segundos em que o log indicou SKIP. A primeira janela inclui a troca de RUN para SKIP e ainda registra 0,93 ms de TAA. Nas outras 39, o TAA marcou 0,00 ms. Multiplicando a média de GPU de cada uma dessas janelas pelo número de amostras e dividindo a soma por 305, cheguei a 2,97 ms. O log arredonda cada média para duas casas decimais.

Os 18.370 skips vêm do contador de TAA acumulado da sessão inteira. Já as 18.172 inserções vêm das chamadas das 39 janelas selecionadas. Os contadores têm limites de coleta diferentes. Os dados medem o tempo da reconstrução na GPU. O custo do jogo e da geração de frames é separado. O modo 30 → 60 inclui frames gerados.

No mesmo teste, amostras de oito blocos registraram 2,28 ms no FSR4 SOLIZ Lite e 4,06 ms no FSR4 FULL. A câmera e a cena variaram. Esses números servem como contexto e não permitem concluir qual modelo entrega a melhor qualidade. O teste ao vivo publicado é em 1440p. A medição anterior em 4K foi feita fora da tela.

## How to read the results

The [CSV](ps5-1440p-skip.csv) covers 40 roughly 15-second reporting windows labeled SKIP. Window 1 includes the transition from RUN and still recorded 0.93 ms of TAA. Windows 2–40 reported 0.00 ms of TAA. Weighting their rounded GPU means by sample count gives 2.97 ms across 305 samples.

The session-wide TAA counter recorded 18,370 skips. The separate upscaler counter recorded 18,172 insertions across the 39 post-transition windows. Their reporting boundaries differ. GPU time covers reconstruction only. Game rendering and frame generation have separate costs. The 30 → 60 mode includes generated frames.

Short eight-block samples in the same session measured 2.28 ms for FSR4 SOLIZ Lite and 4.06 ms for FSR4 FULL. The camera and scene varied. These readings provide context only. Live results here cover 1440p. The earlier 4K test ran off-screen.
