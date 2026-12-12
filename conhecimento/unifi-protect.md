---
title: UniFi Protect — configuração, Alarm Manager, câmeras, AI Key e Viewport
created: 2026-12-11
updated: 2026-12-11
type: concept
tags: [alligare, processo, seguranca, automacao]
sources: [YT InsideWire "Complete Setup Guide 2026", "Alarm Manager", "G6 Entry Hands-On", "AI Speaker", "Protect 7.2", "Protect 7.3", "Protect 8.0 Access merge"; help.ui.com (limites de câmera 360063280653, AI Recognitions 29221435686039); vídeo de venda Alligare Cristiano]
confidence: medium
---

# UniFi Protect — base técnica

Conhecimento de configuração do UniFi Protect para as obras da Alligare. Primeiro uso prático: [[plano-cristiano-unifi]]. Energia/nobreak do rack: [[energia]].

**Ver também:** reconhecimento e AI Key/AI Port → [[unifi-ai-reconhecimento]]; G6 PTZ e UNVR G2 → [[unifi-ptz-e-nvr-g2]]; projeto Bienal (versão acima) → [[plano-bienal-unifi]].

## Mapa de versões (conferir a versão do console antes de prometer recurso)

- **7.2** — Evidence System (hash de autenticidade + evidence.ui.com), marca d'água visível, chain of custody no Case Manager, ONVIF Profile S, detecção de EPI (PPE), **second-stage verification** (reanalisa detecção <80%, precisa AI Key).
- **7.3** — **Super Encoding** (até 50% menos armazenamento; opção AV1 **pode derrubar o feed no Viewport** — ver abaixo), **Teleport** (adoção remota de câmera por outro gateway/NVR), Time Machine na dashboard, Sensor Manager redesenhado, **buzzer** nas câmeras como ação de alarme, Find Anything com gestão de identidades.
- **8.0** — fusão do **Access dentro do Protect** ("Unified Physical Security"). **Ainda não lançado / especulação** quando os vídeos foram gravados. **Não planejar obra em cima do 8.0.** Até lá, G6 Entry + fechadura = app **UniFi Access separado** do Protect.

## O que precisa de AI Key (ou AI Port) — conferido no help.ui.com

- **Nativo na própria câmera (G6 e série AI, sem AI Key):** reconhecimento facial e de placa embarcados. G6 Entry faz Face ID; G6 Bullet lê placa.
- **G4/G5 NÃO fazem rosto/placa sozinhas.** Precisa **AI Key** (processa em fila, com atraso) ou **AI Port** (tempo real) para rosto/placa nessas câmeras.
- **Só com AI Key:** busca por linguagem natural, Find Anything por atributo (cor/roupa/tipo de veículo), speech-to-text, AI summaries, Face Enhancement, alarmes "AI enhanced", second-stage verification.
- **Regra para orçar:** se o cliente quer reconhecer rosto/placa nas câmeras **de perímetro** (que normalmente são G5), ou busca inteligente, tem que entrar AI Key/AI Port no orçamento. Perímetro só com pessoa/veículo/animal não precisa.

## Configuração de câmera (Settings de cada câmera)

- **Gravação:** contínua / só eventos / **adaptive** (baixa qualidade parado, sobe na detecção — economiza disco) / agendada / nunca. Pré e pós-evento de 2 a 10 s.
- **Smart detections:** criar AI events e escolher os tipos (pessoa, veículo, animal, rosto, placa). Para perímetro de segurança, **marcar só "pessoa"** evita disparo com gato/carro na rua (é o comportamento vendido na Barreira 1).
- **Zonas:** motion zone, **smart detection zone**, exclusion zone, **privacy/blackout zone** (apaga área do vizinho), line crossing (contagem/entrada-saída). **Enhanced bitrate zone** foca qualidade numa área e reduz no resto (economiza banda).
- **Qualidade:** resolução, FPS, compressão (bitrate), encoding. **Super Encoding**: deixar **Auto**, **não AV1** quando houver Viewport. Shutter: "frame clarity" (objeto nítido, imagem mais escura) x "low light" (mais claro, cai p/ 20 FPS).
- **Overlay:** logo + nome da câmera + data/hora no canto. Night vision: limiar de lux custom, color night vision liga/desliga por câmera.
- **Recovery code:** definir um código de recuperação por câmera — permite readotar em outro console/NVR sem factory reset. **Anotar fora da wiki (nunca gravar senha/código na wiki).**
- **Tags:** marcar câmeras (ex.: outdoor, driveway) para filtrar depois.

## Console / Settings gerais

- **On-site retention:** mostra estimativa de dias. Barra "smart allocation" equilibra HQ x LQ (balanced/max retention/custom). Mais HQ = menos dias.
- **Offsite archiving:** Google Drive / Dropbox / NAS por câmera e por tipo de detecção.
- **Control Plane:** updates, backup semanal, storage, IP do console, SSH/remote access, transfer ownership (útil ao entregar p/ cliente), factory reset.
- Heat maps, low-latency, time scrubbing, 3rd-party ONVIF (marcar p/ adotar câmera ONVIF) — cada um gasta mais CPU.

## Alarm Manager (coração do sistema) — 3 passos

1. **Trigger:** Face ID (desconhecido/conhecido/pessoa de interesse/rosto específico) · placa (mesma lógica) · objeto (pessoa, veículo, pacote, animal, AI enhanced) · atividade (line crossing, loitering, NFC, digital, ring, som, motion) · **sensor** (aberto/fechado, movimento, valores extremos, vazamento, bateria baixa) · system. Pode combinar **múltiplos triggers** dentro de ≤60 s.
2. **Scope:** incluir/excluir câmeras ou sensores (excluir 2 é melhor que marcar 38). Com câmera, dá p/ escolher a **zona**.
3. **Action:** notificar (push/email, contexto custom) · **webhook** (Home Assistant, Slack, n8n) · **unlock** (porta/portão ao reconhecer placa) · **sound** (AI Horn/Speaker: mensagem custom, áudio, sirene) · **light** (refletor/PTZ) · **buzzer** (7.3) · preset de PTZ.
- **Offsite** = notifica só quando você/todos os admins estão a **>200 m** do console (geofencing).
- **Alarm Profiles**: para os sensores SuperLink dispararem conjunto de ações.
- **Armadilha dos alertas duplicados:** marcar motion + pessoa + veículo gera 3 notificações no mesmo evento. Para porta/perímetro, deixar só o trigger que importa; usar "ignore repeated actions" (ex.: 1 min). Depurar por "last triggered".
- **Critical alert** fura o silencioso do celular. **Reset** volta todos os alarmes de fábrica sem restaurar o Protect.

## Sensores SuperLink / USL (linha de alarme)

- **USL-Gateway** liga os sensores sem fio ao Protect. **USL-Entry** (abertura porta/janela), **USL-GlassBreak** (quebra de vidro), **USL-Motion** (presença), **USL-Siren** (sirene sem fio), **USL-Relay** (2 contatos secos 10 A: aciona refletor, portão, módulo; precisa fonte 12 V DC e, acima de 10 A, contator).
- Sensores entram como **trigger** no Alarm Manager / Alarm Profiles.

## G6 Entry (campainha com Face ID)

- Dois modos: **só Protect** (liga na rede, adota como câmera) **ou Protect + Access** via **Door Hub Mini** (libera Face unlock, Apple Wallet, mobile unlock, intercomunicador, abrir fechadura).
- **PoE+** (PoE simples não liga — precisa injetor PoE+ ou switch que entregue). Sensor 2K, package cam, IR, **aquecedor interno** (liga 6 h no 1º boot p/ tirar condensação — esquentar é normal).
- **Intercom/tablet de parede:** no Interface Designer do Access, adicionar **receiver/viewer** (UA Intercom / tablet com app Access) para atender e liberar visitante sem o celular.
- Face ID e placa valem **só para moradores/veículos cadastrados** e devem **desativar no modo ausente** (regra vendida).

## AI Horn Speaker / AI Speaker (áudio de dissuasão)

- **PoE++** (até 33 W), sem Wi-Fi/bateria. Até ~100 dB. Talkback quase instantâneo pelo app.
- Usado como **action "sound"** no Alarm Manager: mensagem custom, áudio enviado, saudação, sirene, ou chime de campainha. Pode disparar por objeto/AI/sensor/webhook.
- Não dá p/ ajustar volume por gatilho ainda (limitação atual).

## Viewport (câmeras na TV/monitor)

- Mostra uma **Live View** criada no console. **Máximo 16 streams** por Viewport, mesmo que a grade aceite mais. Para 21 câmeras: 16 nas principais, ou **2 Viewports em 2 telas**.
- PoE, saída HDMI 4K@30, **até 2 displays**. **Cada Viewport pesa na capacidade do NVR** (a UniFi lista Viewport como fator que reduz o limite de câmeras).
- **Não usar Super Encoding AV1** nas câmeras que aparecem no Viewport (pode ficar sem imagem).

## Limites de gravador (help.ui.com 360063280653)

- **UNVR (4 baias):** recomendado **60 câmeras HD, 30 em 2K, ou 18 em 4K** (é guia, não trava). **UNVR Pro:** 70/35/24. **UNVR-Instant/G2** tem viewport embutido que reduz a capacidade.
- Reduzem a capacidade: muitos **usuários ativos**, muitos **Viewports**, **saúde do disco**.

## VLAN de câmeras (rede dedicada — comportamento vendido)

- Boas práticas: **UNVR + câmeras + Viewports na MESMA VLAN de segurança** (adoção L2 simples). Isolar essa VLAN da rede da família; **liberar só** os dispositivos de admin (celular/PC) e o tablet do Access para alcançar o console. Gateway (UCG-Ultra) faz o roteamento e as regras de firewall.
- UCG-Ultra = **roteador/gateway** da rede; UNVR = **console do Protect** (gravação). São papéis diferentes — não é duplicidade.
