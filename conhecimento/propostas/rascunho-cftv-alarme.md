---
title: CFTV com IA e alarme — rascunho da página de área
created: 2026-12-12
updated: 2026-12-12
type: concept
tags: [alligare, processo, seguranca]
sources: [help.ui.com (limites de câmera e AI Recognitions), blog.ui.com "Introducing Protect 7.4" (02/12/2026), Asana projetos Gilson e Cristiano]
confidence: low
status: rascunho para revisão do Adleniel
---

# CFTV com IA e alarme (rascunho)

> Rascunho. Vai para `conhecimento/cftv-alarme.md` depois do ok. Esta página é o índice da área; o detalhe de configuração já está em [[unifi-protect]], [[unifi-ai-reconhecimento]] e [[unifi-ptz-e-nvr-g2]].

Rede que sustenta as câmeras: [[rascunho-rede]]. Preços: [[precificacao-alligare]].

## Padrão Alligare

- **UniFi Protect** (câmeras G5/G6, NVR UNVR ou UNVR G2, sensores SuperLink, AI Horn/Speaker). Porquê: IA no próprio equipamento, app único, alarme integrado, gestão remota.
- **Perímetro:** G5 Turret/Dome Ultra detectando só **pessoa** com alarme armado. **Acessos:** G6 (Bullet/Entry) com rosto e placa nativos.
- **Alarme:** sensores sem fio SuperLink + sirene; câmeras como gatilho do alarme (pessoa na zona).
- **Monitoramento 24h:** a Alligare não monitora. Integra a uma empresa de monitoramento do cliente por relé (hoje) ou SIA DC-09 (Protect 7.4, a testar — ver proposta [[2026-12-12-unifi-protect-7-4-alarme]]).
- **Legado:** clientes antigos com Hikvision (ex.: Gilson) seguem na marca até um upgrade combinado.

## Regras técnicas

- Limites de câmeras por NVR e o que exige AI Key/AI Port: ver [[unifi-protect]] e [[unifi-ai-reconhecimento]] (validados no help.ui.com em 11/12/2026).
- **Retenção:** calcular dias de gravação antes de orçar o disco. Disco único sem espelhamento = perda total se o HD falhar; deixar por escrito com o cliente quando ele escolher assim (caso Cristiano, 1 HD de 16 TB).
- **Câmera em área externa provisória** (obra futura, pérgola etc.): deixar infraestrutura no ponto final e câmera provisória; registrar no Asana.
- **Promessas:** nunca "sem pontos cegos" ou "nunca dispara"; usar "reduz drasticamente os falsos alarmes" (regra comercial de [[precificacao-alligare]]).
- **Acionamento de polícia** por empresa de monitoramento exige autorização da Polícia Federal da empresa; a Alligare só integra [A VALIDAR: base legal exata — Lei 7.102/83 foi substituída pelo Estatuto da Segurança Privada, Lei 14.967/2024].

## Erros que já aconteceram

- **Câmeras compradas para um cliente usadas em outras obras sem registro** (dez/2026, obra Gilson). Regra: toda saída de estoque é registrada (checklist de saída por projeto).
- **NVR Hikvision de 16 canais lotado** antes de terminar a obra (dez/2026, Gilson: 30 câmeras no projeto). Regra: conferir canais do NVR contra o total de câmeras do projeto, não só as da etapa.
- **Câmera reinstalada antes de consertar infiltração no teto** teve que ser refeita (dez/2026, Gilson). Regra: não instalar em forro com infiltração aberta.
- **Alerta de PoE na câmera 360 externa** (nov/2026, [[cliente-karine]]). Conferir classe PoE da câmera x porta do switch.

## Checklists

**Pedido**
- [ ] Lista de câmeras por modelo x canais/limites do NVR
- [ ] Discos para a retenção combinada (dias por escrito)
- [ ] AI Key/AI Port se o cliente pediu rosto/placa em G4/G5 ou busca inteligente
- [ ] Postes, bases e caixas herméticas das câmeras externas
- [ ] Sensores, sirene, relé para a empresa de monitoramento

**Vistoria**
- [ ] Ponto de cada câmera com foto, altura e o que precisa (base/poste)
- [ ] Iluminação noturna de cada área (IR, refletor)
- [ ] Empresa de monitoramento atual e forma de integração (relé, SIA)

**Execução**
- [ ] Zonas de detecção, privacidade (vizinho) e só "pessoa" no perímetro
- [ ] Alarm Manager sem gatilhos duplicados
- [ ] Teste de cada sensor (walk-through) e de cada disparo

**Entrega**
- [ ] Teste noturno de todas as câmeras
- [ ] Viewports/telas configurados
- [ ] Treinamento armar/desarmar e notificações
- [ ] Termo com retenção, disco e o que ficou fora do escopo

## Soluções aprovadas

(vazio)
