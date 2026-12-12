---
title: Plano de configuração UniFi — Projeto Cristiano
created: 2026-12-11
updated: 2026-12-11
type: summary
tags: [alligare, clientes, seguranca, processo]
sources: [proposta V5 Cristiano, vídeos técnicos UniFi (dez/2026), vídeo de venda Alligare, help.ui.com]
confidence: medium
---

Base técnica: [[unifi-protect]]. Energia/nobreak do rack: [[energia]].

# Plano de configuração UniFi — Projeto Cristiano (Jardim Botânico)

Baseado na proposta V5, nos vídeos técnicos que você mandou e no vídeo de venda (as 2 barreiras). Validado contra a documentação oficial da Ubiquiti. **Isto não foi "testado 50 vezes" num simulador — isso não existe para hardware real. Cada passo foi conferido contra o help.ui.com e deixado coerente com a interface atual. O teste de verdade é na obra, com você.**

Hardware do Cristiano (21 câmeras): 18× G5 Turret Ultra (2K), 2× G6 Bullet 4K (placa), 1× G6 Entry (Face ID), Access Door Hub Mini, 2× SuperLink Gateway, 18× sensor abertura, 5× quebra-vidro, 2× movimento, 2× sirene, 1× AI Horn Speaker, 2× relay, **UNVR** (gravação), **UCG-Ultra** (roteador), Switch 48 PoE, **4× Viewport**, HD 16 TB único.

---

## ⚠️ Antes de começar — 3 decisões que travam a obra se ficarem para depois

1. **Versão do firmware (Passo 0 abaixo).** Atualizar UCG-Ultra, UNVR e todas as câmeras **antes** de configurar. Recursos como Super Encoding e Teleport só existem no Protect 7.3+. **Não dependa do Protect 8.0** (fusão Access+Protect) — não estava lançado nos vídeos; o G6 Entry vai usar o app **UniFi Access separado**.

2. **Buraco de escopo: AI Key.** As 18 G5 Turret Ultra fazem **pessoa/veículo/animal**, mas **não fazem reconhecimento facial sozinhas**. Face ID no portão (G6 Entry) e leitura de placa (G6 Bullet) funcionam nativos. Mas se o Cristiano espera **reconhecer rosto nas câmeras do perímetro** ou **buscar por rosto/atributo** no Find Anything, precisa de **AI Key** (ou AI Port), que **não está na lista**. **Decida antes de ir:** o que foi vendido precisa disso? Se for só perímetro com detecção de pessoa + Face ID no portão, está tudo certo sem AI Key.

3. **16 TB em disco único para 21 câmeras (2 em 4K), sem espelhamento.** Vai guardar poucos dias e não tem redundância. É a escolha da proposta — só confirme com ele que é consciente, e no Passo 6 ajuste a retenção (adaptive + balanced) para render mais.

**Capacidade do UNVR:** recomendação oficial é ~30 câmeras 2K **ou** 18 em 4K. O Cristiano usa ~19 em 2K + 2 em 4K ≈ **75% da capacidade**, e os **4 Viewports contam contra isso**. Passa, mas sem folga — se engasgar, o primeiro suspeito é a soma câmeras + Viewports.

---

## Passo 0 — Atualizar e preparar (antes de sair de casa / começo da obra)

- [ ] Montar rack: UNVR + HD 16 TB, UCG-Ultra, Switch 48 PoE, injetor PoE++ (Door Hub Mini), tudo no **nobreak senoidal**.
- [ ] Subir o UCG-Ultra primeiro (gateway/roteador). Atualizar UniFi OS + Network.
- [ ] Adotar o UNVR e **atualizar o Protect para a última versão**. Anotar a versão (define o que você consegue fazer).
- [ ] Confirmar que **UCG-Ultra = roteador** e **UNVR = console do Protect** (gravação). Câmeras vão adotar no UNVR.

## Passo 1 — Rede: VLAN de segurança (a "rede dedicada" vendida)

- [ ] Criar a VLAN **"Segurança"** (ex.: 20) no UCG-Ultra.
- [ ] Colocar na mesma VLAN Segurança: **UNVR, todas as câmeras, os 4 Viewports, AI Horn Speaker, sensores/gateways, Door Hub Mini**. (Mesma VLAN = adoção L2 simples, sem dor de cabeça.)
- [ ] Portas do Switch 48 PoE: nativo na VLAN Segurança para os pontos de câmera.
- [ ] Firewall:
  - [ ] **Bloquear** VLAN Segurança → rede da família (LAN) e vice-versa.
  - [ ] **Liberar** o UNVR para a internet (updates, push, acesso remoto).
  - [ ] **Liberar** os celulares/PC de admin (e o tablet do Access) → UNVR, para ver as câmeras e atender o interfone.
  - [ ] Permitir established/related de volta.
- [ ] Testar: celular do Cristiano na rede da família **não** acha as câmeras; no app com login, acha.

## Passo 2 — Adotar e nomear as 21 câmeras

- [ ] Energizar por PoE e **adotar cada câmera no UNVR** (aparecem em Devices → Adopt).
- [ ] **Nomear por local** (ex.: "Portão social", "Garagem", "Divisa fundos", "Piscina"...). Nome ruim aqui vira caos no Alarm Manager depois.
- [ ] Definir **recovery code** de cada câmera (readoção futura sem factory reset). **Anotar fora da wiki** (senha não vai para o Obsidian).
- [ ] Marcar **tags**: `externa`, `perimetro`, `acesso`, `4k` — facilita filtrar.

## Passo 3 — Configurar cada câmera (foco no comportamento vendido)

Para as **18 G5 Turret (perímetro)**:
- [ ] Gravação: **contínua** ou **adaptive** (baixa parado, sobe na detecção — economiza os 16 TB).
- [ ] Smart detections: **marcar só "Pessoa"** (Barreira 1: gato/carro na rua não dispara).
- [ ] Desenhar **smart detection zone** cobrindo muro/divisa; usar **exclusion zone** na rua/calçada.
- [ ] **Privacy blackout** em cima da área do vizinho, onde houver.
- [ ] Night vision: deixar ligar mais cedo (limiar de lux) nos pontos escuros; color night vision onde há refletor.
- [ ] Encoding: **Super Encoding em Auto** (NÃO AV1 — essas câmeras aparecem no Viewport).

Para as **2 G6 Bullet 4K (placa)**:
- [ ] Apontar para a faixa onde o carro passa; focar a zona na entrada.
- [ ] Smart detection: **veículo + placa**. Shutter: considerar "frame clarity" para pegar placa de carro em movimento.

## Passo 4 — Viewport (4 unidades: cozinha, garagem, central ×2)

- [ ] Criar **Live Views** no console e atribuir a cada Viewport.
- [ ] **Lembrar: máximo 16 câmeras por Viewport.** Para as 21, dividir — ex.: central tem 2 Viewports, então **externas num, internas/acessos no outro**; cozinha e garagem com as views que importam ali.
- [ ] Monitor 43" na cozinha, 21" na garagem e 2× 21" na central.
- [ ] Conferir que o feed aparece (se sumir, suspeitar de **AV1** no Super Encoding — trocar para Auto/H.265).

## Passo 5 — Alarm Manager: as 2 barreiras (o que foi vendido)

**Barreira 1 — Perímetro (modo armado/noite):**
- [ ] Trigger: **Pessoa** nas câmeras de perímetro (G5). Scope: incluir as externas, excluir acessos internos.
- [ ] Actions: **AI Horn Speaker** (mensagem de voz de dissuasão) + **refletores via USL-Relay** (light) + **USL-Siren** + **push** para você/Cristiano.
- [ ] Usar "ignore repeated actions" (ex.: 1 min) para não metralhar notificação.

**Barreira 2 — Casa fechada:**
- [ ] Trigger: **sensor de abertura (USL-Entry)** ou **quebra de vidro (USL-GlassBreak)**. Usar **Alarm Profiles** dos SuperLink.
- [ ] Actions: **todos os refletores** + **todas as sirenes** + **AI Horn** + **push crítico** (fura o silencioso). (Acionar polícia = decisão/serviço à parte; configurar como webhook/alerta se houver central.)

**Cuidados:**
- [ ] Modo **ausente/presente**: no modo ausente, Face ID/placa de acesso **desativam** (regra vendida). Montar via agenda/perfil de alarme.
- [ ] Evitar alertas duplicados: nos triggers, não marque motion + pessoa + veículo juntos onde só interessa pessoa.
- [ ] Offsite: se quiser notificação só quando ninguém está em casa, usar **offsite** (>200 m dos admins).

## Passo 6 — Armazenamento e retenção

- [ ] Smart allocation em **Balanced**; se faltar dia, usar **adaptive** nas câmeras de menos movimento.
- [ ] Mostrar ao Cristiano a estimativa de dias com 16 TB. Se ele quiser mais, é adicionar disco (há baias livres no UNVR) — registrar como upsell.
- [ ] (Opcional) Offsite archiving das câmeras de acesso (placa/rosto) para Google Drive — só os eventos, não contínuo.

## Passo 7 — G6 Entry + Access + Face ID (portão social)

- [ ] Ligar o **Door Hub Mini** por **injetor PoE++**; G6 Entry na porta 1 do Hub.
- [ ] Adotar no **Protect** (vídeo/campainha) e no **UniFi Access** (Face ID, abertura).
- [ ] No **Interface Designer** do Access: adicionar o **tablet de parede (UA Intercom/Access)** como viewer para atender e liberar visitante sem celular.
- [ ] Cadastrar **rostos dos moradores** e **placas dos veículos** (G6 Bullet) — só cadastrados abrem.
- [ ] Ligar a fechadura do portão ao Hub (cabo 2×1,0 mm²); testar abertura por Face ID, app e aproximação.
- [ ] Automação: placa reconhecida → **unlock** do portão da garagem (action no Alarm Manager).

## Passo 8 — Fechamento e entrega

- [ ] Teste ponto a ponto de cada câmera, sensor, sirene, refletor e do Face ID.
- [ ] Simular as 2 barreiras com o Cristiano assistindo.
- [ ] Deixar o app no celular dele configurado; treinar modo armar/desarmar.
- [ ] Transfer ownership do console quando fizer sentido (Control Plane).
- [ ] Registrar senhas/recovery codes **fora da wiki**, no cofre do cliente.

---

### Pontos que preciso que você confirme antes de amanhã
1. A versão do Protect que o UNVR vai rodar (ou se vamos atualizar na hora).
2. O escopo vendido inclui **reconhecer rosto nas câmeras de perímetro**? Se sim, falta AI Key na lista.
3. Confirmar o número de refletores por circuito (os 2 USL-Relay são 10 A cada; acima disso entra contator).
