---
title: Rede e Wi-Fi — rascunho da página de área
created: 2026-12-12
updated: 2026-12-12
type: concept
tags: [alligare, processo]
sources: [IEEE 802.3af/at/bt, ABNT NBR 14565, ui.com/whats-new (Network 11 e 11.1), Asana projetos Gilson, Cristiano, Karine e Duvivier]
confidence: low
status: rascunho para revisão do Adleniel
---

# Rede e Wi-Fi (rascunho)

> Rascunho. Vai para `conhecimento/rede.md` depois do ok do Adleniel. Itens sem fonte verificada estão marcados [A VALIDAR].

Área técnica da Alligare. Câmeras e alarme: [[rascunho-cftv-alarme]] e [[unifi-protect]]. Energia do rack: [[energia]]. Preços: [[precificacao-alligare]].

## Padrão Alligare

- **UniFi** em toda a rede: gateway (Cloud Gateway Ultra / Dream Machine), switches PoE, APs Wi-Fi 7 (U7) e console único com Protect e Access. Porquê: tudo em um app, gestão remota, base para o Alligare Care.
- **Compra pela loja UniFi BR** quando o cliente quer 2 anos de garantia coberta pelo fabricante; por distribuidor, o 2º ano é risco da Alligare (ver [[precificacao-alligare]]).
- **CAT6** em toda a casa; 2 cabos só em pontos estratégicos (decisão do projeto Cristiano, dez/2026).
- Rack/gabinete com nobreak ou ligado ao banco de baterias da casa quando houver solar (caso Gilson).

## Regras técnicas

- **Distância máxima do enlace de par trançado: 100 m** (90 m de cabo fixo + 10 m de patch cords). Fonte: ABNT NBR 14565 / TIA-568. Acima disso: switch intermediário, fibra ou a linha UniFi Long-Range PoE (até 800 m segundo a Ubiquiti, out/2026; disponibilidade no Brasil [A VALIDAR]).
- **Orçamento de PoE:** somar o consumo de todos os aparelhos e comparar com o PoE total do switch, não só por porta. Classes IEEE: 802.3af ≈15,4 W, 802.3at (PoE+) ≈30 W, 802.3bt (PoE++) 60–90 W por porta. Câmera PTZ, G6 Entry com tela e AP Wi-Fi 7 podem pedir PoE+ ou PoE++ — conferir datasheet.
- **VLANs:** separar no mínimo dados da casa, câmeras/segurança, IoT (automação, Tuya) e convidados. Detalhe da VLAN de segurança em [[plano-cristiano-unifi]].
- **Wi-Fi:** planejar AP por ambiente com parede de alvenaria; não usar repetidor Mesh sem fio onde dá para passar cabo. Fazer mapa de calor (UniFi Design Center ou medição no celular) antes da entrega [A VALIDAR: ferramenta padrão da equipe].
- **Documentação de entrega:** nome de cada aparelho, mapa de portas do switch, backup do console exportado, transferência de propriedade para o cliente ou conta Alligare (definir no contrato do Care). Nunca anotar senhas nesta wiki.

## Erros que já aconteceram

- **Switch de 48 portas comprado sem PoE** para obra de câmeras (dez/2026, [[cliente-cristiano-ayres]]). Regra: o pedido de switch sempre diz "PoE" e o orçamento de watts.
- **Wi-Fi fraco no corredor e no quarto 4** exigiu reposicionar APs e redimensionar o Wi-Fi da casa inteira (dez/2026, obra Gilson). Regra: medir sinal em todos os cômodos antes de liberar a equipe.
- **Rede sem documentação na entrega** (nov/2026, [[cliente-karine]]): testar, nomear e fazer backup virou pendência de finalização.
- **Testador de cabo quebrado** travou testes no subsolo (dez/2026, obra Gilson). Ter um reserva na van.

## Checklists

**Pedido ao fornecedor**
- [ ] Switch com PoE e orçamento total em watts ≥ soma dos aparelhos + 20%
- [ ] Classe PoE de cada aparelho (af/at/bt) conferida
- [ ] Cabo CAT6 (metragem por ponto + 10%), conectores, patch panel, patch cords
- [ ] Nobreak ou ligação ao banco de baterias do rack
- [ ] Origem da compra (loja UniFi BR x distribuidor) e garantia

**Vistoria**
- [ ] Planta com posição do rack e dos APs; distâncias até cada ponto (< 90 m)
- [ ] Paredes, lajes e áreas externas que exigem AP próprio
- [ ] Internet contratada (operadora, velocidade, IP fixo?) e onde chega a fibra

**Execução**
- [ ] Certificar/testar cada cabo e etiquetar nas duas pontas
- [ ] Criar VLANs e redes Wi-Fi conforme padrão
- [ ] Firmware atualizado no console e em cada aparelho

**Entrega**
- [ ] Mapa de calor do Wi-Fi em todos os cômodos
- [ ] Mapa de portas, nomes e backup do console
- [ ] Acesso remoto do cliente e da Alligare (para o Care) configurado
- [ ] Treinamento rápido do app

## Soluções aprovadas

(vazio — entra o que chegar em `conhecimento/aprovados/`)
