---
title: Bienal de São Paulo — abordagem CFTV IA/UniFi (versão acima)
created: 2026-12-11
updated: 2026-12-11
type: summary
tags: [alligare, clientes, seguranca, vendas]
sources: [memória Alligare (bienal-sp), vídeos técnicos UniFi (dez/2026)]
confidence: low
---

# Bienal de São Paulo — abordagem CFTV IA/UniFi

Lead do **Ricardo Bellucci**: CFTV com gestão UniFi e IA para **monitorar as obras durante o evento** e o **CFTV da área administrativa**. É a "**versão acima**" do Cristiano — aqui entra **reconhecimento**. Base: [[unifi-protect]] · IA: [[unifi-ai-reconhecimento]] · PTZ/NVR: [[unifi-ptz-e-nvr-g2]].

> **Confiança baixa:** ainda não tenho o escopo real (nº de câmeras, plantas, áreas, se precisa reconhecer pessoas/placas, quem monitora, retenção, rede/internet do local). Isto é o **como seria feito** para discutir e virar proposta — não um roteiro de obra ainda.

## O que muda em relação ao Cristiano

| | Cristiano | Bienal (versão acima) |
|---|---|---|
| Objetivo | proteger residência (perímetro + alarme) | monitorar **obras em andamento** + área administrativa |
| IA | só **detecta pessoa** e dispara | **reconhece** (rosto/placa), busca inteligente, ReID |
| Ambiente | 1 casa, pontos fixos | evento grande, muita área, fluxo de gente/veículos |
| Operação | dono arma/desarma | provável **sala de monitoramento** com operador |

## Blocos técnicos propostos

1. **Reconhecimento (o coração da versão acima).** Escolher o motor:
   - **UNVR G2 / G2 Pro** — Edge AI embutido: busca por linguagem natural, **busca por imagem**, **ReID** (seguir a mesma pessoa por várias câmeras), atributos. Resolve monitoramento de evento **sem AI Key**. **Não** faz rosto/placa em câmera G4/G5.
   - **+ AI Key** se precisar **rosto/placa nas câmeras legadas**, lista de vigilância (subir foto → alerta), ou volume maior (~1800/h).
   - **+ AI Port** em pontos críticos (catraca/acesso/portão) que exijam rosto/placa **em tempo real**.
2. **Câmeras.**
   - **G6 PTZ** para **ver as obras do alto** com zoom 10× (lê placa a ~45 m, auto-tracking de pessoa, patrol entre presets) — poucas cobrem muita área.
   - **G6 Bullet / Turret** nos acessos e corredores (rosto/placa nativo).
   - Câmeras fixas G6 no perímetro e na administração.
3. **Gravação e retenção.** Dimensionar NVR pelo nº de câmeras e dias (evento tem janela definida). UNVR G2 Pro (8 baias) se o volume pedir. Evidence Trust ligado (hash de autenticidade) para valor probatório.
4. **Alarme/automação (Alarm Manager).** Linha cruzada em áreas restritas da obra, loitering, pessoa fora de horário → **AI Horn/sirene + notificação à sala**. PTZ vira para o preset do evento.
5. **Operação.** Sala de monitoramento com **Viewport(s)** (16 câmeras cada) ou o **viewport embutido do G2**; perfis de usuário por função (operador vê, não mexe). Case Manager com **link sem login** para enviar evidência à organização/segurança.
6. **Rede.** VLAN dedicada de segurança isolada da rede do evento; internet só para o NVR; gestão remota UniFi.

## Para a apresentação (marketing)

- Ricardo pediu **vídeo antes dos slides**, **sem citar a marca UniFi**, roteiro de **16 cenas**, padrão realista/premium como o filme Energia Contínua (o vídeo do Cristiano ficou amador demais). Tratar o vídeo como peça à parte.

## O que preciso para virar proposta de verdade

- [ ] Plantas / áreas a cobrir (obras + administração) e **nº estimado de câmeras**.
- [ ] **Precisa reconhecer pessoas/placas?** (define AI Key / AI Port / G2).
- [ ] Quantos pontos de **PTZ** (visão geral do alto).
- [ ] **Retenção** desejada (dias) e se há exigência probatória.
- [ ] Quem **monitora** (sala, nº de operadores, turnos).
- [ ] **Rede e internet** do local; é temporário (evento) ou fica instalado?
- [ ] Prazo do evento e janela de instalação.
