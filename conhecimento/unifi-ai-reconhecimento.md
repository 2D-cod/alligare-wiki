---
title: UniFi — AI Key, AI Port e reconhecimento (rosto, placa, busca)
created: 2026-12-11
updated: 2026-12-11
type: concept
tags: [alligare, processo, seguranca, automacao]
sources: [YT InsideWire "AI Key vs AI Port", YT Tyler "Protect 7.2 AI Key Features", help.ui.com AI Recognitions 29221435686039]
confidence: medium
---

# UniFi — AI Key, AI Port e reconhecimento

Quando a obra precisa **reconhecer rosto/placa** ou **busca inteligente**. Base geral: [[unifi-protect]]. Hardware avançado: [[unifi-ptz-e-nvr-g2]].

## Regra de ouro (o que precisa de quê)

- **G6 e série AI:** reconhecimento de rosto e placa **embarcado na câmera** — não precisa de nada. (G6 Entry faz Face ID; G6 Bullet lê placa; G6 PTZ reconhece rosto/placa.)
- **G3/G4/G5:** fazem só pessoa/veículo/animal. Para **rosto/placa** nessas câmeras, precisa **AI Key** (fila, com atraso) **ou AI Port** (tempo real).
- **Câmera ONVIF (terceiros):** só entra na IA do Protect **com um AI Port**. Sem AI Port, o AI Key não lê as detecções da ONVIF.

## AI Port (US$ 199) — turbina câmera por câmera

- Appliance com **PoE in e PoE out** (PoE++ in → PoE+ out; PoE+ in → PoE out) — pode alimentar a própria câmera. Acessório de rack disponível.
- Adiciona a **G3/G4/G5 e ONVIF**: tipo/classificação de veículo, **reconhecimento de rosto e placa — em tempo real**.
- **Mapeamento 1 câmera por AI Port** hoje. "1 para muitos" prometido em update futuro: ONVIF 2K até 2, ONVIF HD até 3, câmera UniFi até 5.
- Uso típico: **1 ponto crítico** (portão, entrada) onde você quer rosto/placa em tempo real numa câmera G4/G5 ou ONVIF.

## AI Key (US$ 679) — turbina o sistema todo (Edge AI)

- Appliance Edge AI, **PoE++**. Analisa **até ~1000 detecções/hora** (fila de 200 imagens).
- Adiciona ao deployment inteiro: **rosto e placa nas G4/G5** (em fila, com atraso), **busca por linguagem natural**, **ReID** (achar a mesma pessoa em várias câmeras/horários), **atributos** no Find Anything (sexo, roupa, cor, tipo de veículo), **speech-to-text** (só câmeras AI), **AI summaries**, **Face Enhancement**, **PPE** (capacete/colete), **gatilho "AI enhanced" no Alarm Manager**.
- **Subir foto de alguém** → o AI Key avisa pelo Alarm Manager quando detectar essa pessoa (lista de vigilância).
- Se a fila encher (detecções acumulando), precisa de **mais um AI Key**.

## AI Port x AI Key — como decidir

- Precisa de rosto/placa **em 1 câmera específica, em tempo real** → **AI Port**.
- Precisa de **busca inteligente, ReID, rosto em várias câmeras G4/G5, atributos** → **AI Key**.
- Dá para usar **os dois juntos** (AI Port em tempo real num ponto + AI Key no resto).
- Alternativa sem nenhum dos dois: **UNVR G2** já traz Edge AI embutido (ver [[unifi-ptz-e-nvr-g2]]).

## Novidades de IA no Protect 7.2 (contexto)

- **PPE / spatial intelligence (precisa AI Key):** zona industrial detecta falta de **capacete/colete** após ~30 s na área; vira detecção no Find Anything. (No vídeo ainda **sem gatilho direto no Alarm Manager** — pode ter mudado em versões novas.)
- **Second-stage verification (precisa AI Key):** reanalisa detecção com confiança <80% para reduzir falso positivo (pessoa x animal, cor de veículo). **Não cobre rosto/placa.**
- **Evidence Trust:** liga hash de autenticidade invisível na exportação; confere integridade em evidence.ui.com (passar por IA/edição quebra a validação). Marca d'água visível opcional.
- **Case Manager + chain of custody:** monta caso com clipes, registra quem/IP/hora, exporta PDF e gera **link sem login** para enviar a terceiros/polícia (abre em baixa qualidade).

## Para a Alligare

- **Cristiano:** escopo fechado **não** usa reconhecimento no perímetro (G5 só detecta pessoa e dispara). G6 fazem placa/rosto nativo. **Não precisa AI Key/AI Port.**
- **Bienal (versão acima):** aí sim entra reconhecimento — decidir entre **AI Key** (sistema todo), **AI Port** (pontos críticos) ou **UNVR G2** (edge AI embutido). Ver [[plano-bienal-unifi]].
