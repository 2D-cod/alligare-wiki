---
title: UniFi — G6 PTZ e UNVR G2 (hardware da versão acima)
created: 2026-12-11
updated: 2026-12-11
type: concept
tags: [alligare, processo, seguranca]
sources: [YT InsideWire "G6 PTZ Review", "UNVR G2 New Edge AI NVR"]
confidence: medium
---

# UniFi — G6 PTZ e UNVR G2

Hardware da "versão acima" (reconhecimento, zoom longo, edge AI). Reconhecimento/AI Key: [[unifi-ai-reconhecimento]]. Base geral: [[unifi-protect]].

## G6 PTZ (câmera de varredura com zoom)

- **Dupla lente 4K** (8 MP, sensor 1/1.8"): uma **grande-angular** + uma **telefoto**. Primeira câmera UniFi com esse estilo.
- **Zoom híbrido 10× (5× óptico + 2× digital).** No teste, leu **placa a ~45 m** com nitidez. Imagem boa a 40 m de dia e razoável no escuro com color night vision.
- **IA embarcada (G6):** faz **rosto, placa**, pessoa/veículo/animal — ao contrário da **G5 PTZ**, que NÃO faz rosto/placa.
- **Auto tracking:** segue pessoa (volta ao preset "home" após ~10 s; precisa reencontrar para seguir de novo). **Smart Zoom** ajusta o óptico para melhor nitidez.
- **Patrol mode:** ronda entre presets. **Presets + Alarm Manager:** pessoa numa zona → PTZ vira para o preset daquele lado (ex.: entrada esquerda/direita do jardim) e depois volta.
- Áudio **bidirecional** (talkback) — a G5 PTZ não tem. SD card para gravação na borda.
- **PoE++**, consumo máx. **24,5 W** (a G5 PTZ é 14 W) — contar no orçamento de PoE. Porta 100 Mbit, 30 FPS. IP66, IK04. Quad-core A53.
- Montagens: parede, superfície, poste, teto, pendente, canto, conduíte. Dica: **passar o cabo antes** de fixar.
- Posição: ~US$ 100 acima da G5 PTZ; é a câmera **mais cara da linha G6**. Bom para **ver obra/jardim do alto** e cobrir muita área com uma câmera.
- **Cristiano:** o speed dome do jardim ficou como **upgrade futuro** — deixar só o cabo no ponto.

## UNVR G2 e UNVR G2 Pro (gravador com Edge AI)

- Upgrade do UNVR/UNVR Pro. **Edge AI embutido** no gravador: **~1000 detecções de IA/hora**, **busca por linguagem natural**, **busca por imagem** (subir foto e achar a pessoa), **ReID** (mesma pessoa em várias câmeras), **atributos** (sexo, roupa, cor, tipo de veículo) — **sem precisar de AI Key**.
- **O que o G2 NÃO faz sozinho (ainda precisa AI Key ou AI Port):** **reconhecimento facial e de placa nas câmeras legadas G4/G5**, speech-to-text, e volume maior (**AI Key chega a ~1800 eventos/hora** vs 1000 do G2). **Dá para usar G2 + AI Key juntos.**
- **Viewport embutido:** o G2 já manda **16 streams** para um monitor HDMI direto do gravador (sem Viewport avulso). Reduz a capacidade de câmeras (como qualquer viewport).
- Hardware: baias clicáveis, **2,5 GbE RJ45** (era 1 GbE) + **10G SFP+**, RAM maior (8/16 GB), conector RPS. Trilhos de rack **não** encaixam (usar braços). Cabo da caixa é curto — levar extensão C13–C14.
- Preço: pulo grande (ex.: UNVR US$ 299 → G2 US$ 699; Pro US$ 499 → US$ 999). 2U ganhou **8ª baia**.
- **Quando vale:** projeto novo que quer Edge AI → já comprar o **G2**. Projeto rodando bem → às vezes **só um AI Key** resolve e sai mais barato.

## Para a Bienal

- G6 PTZ cobre pátio/obras com zoom; UNVR G2 dá busca e ReID sem AI Key. Ver [[plano-bienal-unifi]].
