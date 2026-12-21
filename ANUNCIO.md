# Da BC-250 ao PS5 base — DLSS Model E rodando em GTA VI via HelixSR e ViceFX

**18 de dezembro de 2026 · Demonstração experimental em hardware real**

> **Atualização (21 de dezembro de 2026):** Este texto fica como o relato original da estreia do Model E. O projeto agora segue no payload strict-BYOF [**ps5-helixfx**](https://github.com/mateusgiordani/ps5-helixfx) e na ferramenta de pacotes [**ps5-helixfx-packer**](https://github.com/mateusgiordani/ps5-helixfx-packer) (ambos privados durante a revisão pré-lançamento), agora também com o DLSS **Model K** (`HXPS5K01`). Veja a comparação lossless na mesma cena em [README.md](README.md) e [RESULTS.md](RESULTS.md).

[![Assistir demonstração ao vivo no YouTube](https://img.youtube.com/vi/miZkKLN0IvU/maxresdefault.jpg)](https://youtu.be/miZkKLN0IvU)

*Demonstração em take contínuo num PS5 base (firmware 11.40) alternando ao vivo entre `HELIXSR E`, `GAME TAA`, `FSR4` e `FSR4 FULL` — [Assistir no YouTube](https://youtu.be/miZkKLN0IvU).*

Tudo começou quando compilei o [HelixSR](https://github.com/lonewolf0622/HelixSR) na minha AMD BC-250 para jogar *Clair Obscur: Expedition 33*. Depois de ver o Model E rodando ali, fiquei com uma pergunta. Se o HelixSR consegue executar essa rede como shaders de computação numa GPU AMD, será que eu conseguiria aproveitar o trabalho do ViceFX para fazer o mesmo no PS5?

Hoje consegui rodar **a rede DLSS Model E da NVIDIA em GTA VI, num PS5 base com firmware 11.40**, usando os dados de cada frame do próprio jogo. Até onde consegui verificar, esta é a primeira demonstração pública dessa combinação no sistema original do PS5 via ViceFX. Se alguém tiver um registro anterior, quero conhecer e dar o devido crédito.

### O que adaptei

Usei os pesos do Model E da minha instalação na BC-250. O pacote da BC-250 continha apenas shaders DirectX (DXIL). A versão da DLL da NVIDIA usada no preparo do Model E foi a 310.7.0. Para o PS5, usei os shaders Vulkan de um segundo build do HelixSR 3.4.1 que fiz no Windows. Conferi que os pesos das duas instalações eram idênticos.

Minha contribuição foi adaptar a execução da rede ao caminho de renderização do [ViceFX](https://github.com/windystrife/ps5-vicefx). O Model E recebe cor, profundidade e vetores de movimento do jogo, usa o histórico dos frames e escreve na imagem de saída. No menu, consigo alternar entre GAME TAA, FSR4, FSR4 FULL e HELIXSR E.

O próprio PS5 executa a reconstrução. O PC preparou o modelo antes do teste. A geração de frames ficou por conta do **MOTION do ViceFX**. É uma adaptação independente, sem suporte oficial da NVIDIA, Sony, AMD ou Rockstar.

### O que validei no jogo

**Testei o HelixSR ao vivo apenas de 1080p para 1440p.** A versão para jogar em 4K fica para uma próxima etapa. O teste anterior em 4K rodou fora da tela.

Com o jogo renderizando em **1920 × 1080** e saída em **2560 × 1440**, o Model E levou **2,97 ms de GPU** em média com o TAA nativo em SKIP. Os recursos exclusivos da rede ocuparam **177,5 MiB** segundo o ViceFX. A sessão registrou **18.370 frames** em que o jogo deixou de executar os passes do TAA nativo.

No overlay do ViceFX, a potência da APU marcou **220 W com FSR4 FULL e 200 W com HelixSR E**. A leitura ficou 20 W abaixo, cerca de 9,1%. Quero repetir a comparação na mesma cena antes de tirar conclusões sobre a economia média.

No meu PS5, as texturas voltaram a carregar normalmente depois que troquei a versão do kstuff. Ainda não isolei a causa do atraso.

Na prática, gostei da nitidez e do resultado em movimento. Notei um pequeno detalhe estranho na sombra do short da Lucia. Ainda quero comparar a mesma cena com os outros modos para descobrir de onde vem.

A próxima etapa que quero investigar é preparar o modelo diretamente no PS5. Hoje essa etapa ainda depende do PC. Se o projeto HelixSR publicar mais componentes do código no futuro, isso pode abrir outras possibilidades.

### Quem tornou isso possível

Obrigado a **[lonewolf0622](https://github.com/lonewolf0622/HelixSR)** pelo HelixSR, **[windystrife](https://github.com/windystrife/ps5-vicefx)** pelo ViceFX e pelo caminho F4, **[Swordpdf](https://github.com/Swordpdf/ps5-mvfg)** pelo ps5-mvfg, pelo menu e pela geração de frames, e **[Mihawk-99](https://github.com/mihawk-99/PS5_Vulkan)** pelo driver Vulkan do PS5. A rede Model E é da NVIDIA. Obrigado também a todos os desenvolvedores e testadores da cena que construíram essa base.

Já existe trabalho relacionado no [KytyPS5 Native para Linux](https://github.com/dmorazasanchez/KytyPS5-Native---BC-250-HelixSR-). Vale conhecer o que essa equipe fez com o HelixSR na BC-250.

[Créditos e projetos](CREDITS.md) · [Medições e limites](RESULTS.md) · [Dados das 40 janelas](ps5-1440p-skip.csv)

Esta publicação documenta o experimento. Não inclui executáveis, pesos, shaders proprietários ou arquivos do jogo.
