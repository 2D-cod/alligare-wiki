---
title: Plano de configuração UniFi — Projeto Cristiano
created: 2026-12-11
updated: 2026-12-11
type: summary
tags: [alligare, clientes, seguranca, processo]
sources: [proposta V5 Cristiano, escopo confirmado (dez/2026), vídeos técnicos UniFi, vídeo de venda Alligare, help.ui.com]
confidence: medium
---

Base técnica: [[unifi-protect]] · reconhecimento: [[unifi-ai-reconhecimento]] · energia/nobreak: [[energia]].

# Plano de configuração UniFi — Projeto Cristiano (Jardim Botânico)

Baseado na proposta V5, no escopo confirmado por você e nos vídeos técnicos. Validado contra a documentação oficial da Ubiquiti. **Isto não foi "testado 50 vezes" num simulador — isso não existe para hardware real. Cada passo foi conferido contra o help.ui.com e deixado coerente com a interface atual. O teste de verdade é na obra, com você.**

## Escopo confirmado (o que o sistema faz)

- **Perímetro (18 G5 Turret Ultra, 2K):** detectam **só pessoa**. Com o **alarme armado em horário (noite)**, pessoa no perímetro → Protect manda o comando para a **central de alarme UniFi (SuperLink)** → **sirene + AI Horn + refletores**. Sem reconhecimento de rosto. **Não precisa AI Key.**
- **2 G6 Bullet 4K (acessos):** só **registram placa/rosto**, nativo na câmera, **sem acionar nada**.
- **G6 Entry (portão social):** Face ID e campainha, via Door Hub Mini + tablet de parede.
- **PTZ (speed dome do jardim):** **upgrade futuro** — nesta obra só deixar o **cabeamento pronto no ponto**.
- Gravação local no UNVR; rede dedicada separada da família; energia de reserva (nobreak).

Hardware (21 câmeras): 18× G5 Turret Ultra (2K), 2× G6 Bullet 4K, 1× G6 Entry, Access Door Hub Mini, 2× SuperLink Gateway, 18× sensor abertura, 5× quebra-vidro, 2× movimento, 2× sirene, 1× AI Horn Speaker, 2× relay, **UNVR** (gravação), **UCG-Ultra** (roteador), Switch 48 PoE, **4× Viewport**, HD 16 TB único.

---

## ⚠️ 2 pontos que ainda dependem de você

1. **Versão do firmware (Passo 0).** Atualizar UCG-Ultra, UNVR e câmeras **antes** de configurar. Não dependa do Protect 8.0 (fusão Access+Protect, ainda não lançado) — o G6 Entry usa o app **UniFi Access separado**.
2. **16 TB em disco único, sem espelhamento, 21 câmeras (2 em 4K).** Guarda poucos dias e sem redundância. Só confirme que o Cristiano topa; há baias livres no UNVR pra crescer (upsell). No Passo 6, retenção em adaptive + balanced pra render mais.

**Capacidade do UNVR:** recomendação é ~30 câmeras 2K **ou** 18 em 4K. O Cristiano usa ~19 em 2K + 2 em 4K ≈ **75%**, e os **4 Viewports contam contra isso**. Passa, mas sem folga.

---

## Passo 0 — Atualizar e preparar

- [ ] Montar rack: UNVR + HD 16 TB, UCG-Ultra, Switch 48 PoE, injetor PoE++ (Door Hub Mini), tudo no **nobreak senoidal**.
- [ ] Subir o UCG-Ultra (roteador), atualizar UniFi OS + Network.
- [ ] Adotar o UNVR, **atualizar o Protect para a última versão**, anotar a versão.
- [ ] Confirmar papéis: **UCG-Ultra = roteador**, **UNVR = console do Protect** (gravação).

## Passo 1 — Rede: VLAN de segurança (rede dedicada)

- [ ] Criar VLAN **"Segurança"** no UCG-Ultra.
- [ ] Nela: **UNVR, todas as câmeras, 4 Viewports, AI Horn, SuperLink Gateways, Door Hub Mini** (mesma VLAN = adoção L2 simples).
- [ ] Portas do Switch 48 PoE nativas na VLAN Segurança nos pontos de câmera.
- [ ] Firewall: **bloquear** Segurança ↔ rede da família; **liberar** UNVR → internet (updates/push); **liberar** admin (celular/PC) e tablet do Access → UNVR; permitir established/related.
- [ ] Testar: celular na rede da família **não** acha as câmeras.

## Passo 2 — Adotar e nomear as 21 câmeras

- [ ] Adotar cada câmera **no UNVR**.
- [ ] **Nomear por local** (Portão social, Garagem, Divisa fundos, Piscina...).
- [ ] Definir **recovery code** por câmera (anotar **fora da wiki**).
- [ ] Tags: `externa`, `perimetro`, `acesso`, `4k`.

## Passo 3 — Câmeras

**18 G5 Turret (perímetro):**
- [ ] Gravação **contínua** ou **adaptive** (economiza os 16 TB).
- [ ] Smart detection: **só "Pessoa"** (gato/carro na rua não dispara).
- [ ] **Smart detection zone** no muro/divisa; **exclusion zone** na rua; **privacy blackout** no vizinho.
- [ ] Encoding **Super Encoding em Auto** (NÃO AV1 — aparecem no Viewport).

**2 G6 Bullet 4K (acessos):**
- [ ] Apontar p/ a faixa do carro; smart detection **veículo + placa** (nativo, só registra).

## Passo 4 — Viewport (4: cozinha, garagem, central ×2)

- [ ] Criar **Live Views** e atribuir a cada Viewport. **Máximo 16 câmeras por Viewport** → dividir (ex.: externas num, internas/acessos no outro).
- [ ] Monitores: 43" cozinha (ou 32" se a parede não comportar — ver memória), 21" garagem, 2× 21" central.
- [ ] Se o feed sumir, suspeitar de **AV1** no encoding.

## Passo 5 — Alarm Manager: perímetro armado (o coração)

- [ ] **Alarme por horário:** criar o gatilho com **schedule** (ex.: 22h–6h) — alarme "armado" à noite.
- [ ] **Trigger:** **Pessoa** nas câmeras de perímetro (G5). Scope: incluir externas, excluir acessos internos.
- [ ] **Action (a central de alarme UniFi):** **USL-Siren** (2 sirenes) + **AI Horn Speaker** (voz de dissuasão) + **refletores via USL-Relay** (light) + **push crítico** p/ você e o Cristiano.
- [ ] Usar "ignore repeated actions" (ex.: 1 min) p/ não metralhar notificação.
- [ ] **Barreira 2 (casa fechada):** sensores **USL-Entry / USL-GlassBreak** via **Alarm Profiles** → todos refletores + sirenes + AI Horn + push.
- [ ] **Modo armar/desarmar:** treinar o Cristiano a armar/desarmar; no desarmado o perímetro não dispara.
- [ ] Evitar duplicado: não marcar motion + pessoa juntos onde só interessa pessoa.

## Passo 6 — Armazenamento

- [ ] Smart allocation **Balanced**; **adaptive** nas câmeras de menos movimento.
- [ ] Mostrar ao Cristiano a estimativa de dias; baias livres = upsell de mais disco.

## Passo 7 — G6 Entry + Access + Face ID (portão social)

- [ ] Door Hub Mini por **injetor PoE++**; G6 Entry na porta 1 do Hub.
- [ ] Adotar no **Protect** (vídeo/campainha) e no **UniFi Access** (Face ID, abertura).
- [ ] **Interface Designer** do Access: adicionar o **tablet de parede** como viewer (atender/liberar sem celular).
- [ ] Cadastrar **rostos dos moradores**; só cadastrados abrem; **desativar no modo ausente**.
- [ ] Ligar fechadura do portão ao Hub (cabo 2×1,0 mm²); testar Face ID, app e aproximação.
- [ ] (Opcional vendido) placa reconhecida na G6 Bullet → **unlock** do portão da garagem via relé.

## Passo 8 — PTZ futura e fechamento

- [ ] **Deixar o cabo pronto no ponto do speed dome** (jardim do alto) — instalação é upgrade futuro.
- [ ] Teste ponto a ponto: câmeras, sensores, sirenes, refletores, Face ID.
- [ ] Simular o perímetro armado com o Cristiano assistindo.
- [ ] Configurar o app no celular dele; treinar armar/desarmar.
- [ ] Transfer ownership quando fizer sentido; senhas/recovery **fora da wiki**.

---

### Confirmar antes de amanhã
1. Versão do Protect no UNVR (ou atualizamos na hora).
2. Nº de refletores por circuito (USL-Relay é 10 A; acima disso, contator).
3. Monitor da cozinha: 43" ou 32" (parede)?
