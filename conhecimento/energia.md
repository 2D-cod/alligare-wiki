---
title: Energia — bateria, Deye, solar e nobreak
created: 2026-12-10
updated: 2026-12-10
type: concept
tags: [alligare, processo]
sources: [projeto Carlos Augusto (dez/2026), datasheets Deye, Pratyc e Proauto, Canal Solar, NBR 16690]
confidence: medium
---

# Energia — bateria, Deye, solar e nobreak

Área de conhecimento técnico da Alligare. Serviço comercial: [[energia-continua]]. Preços e margens: [[precificacao-alligare]].

## Padrão Alligare

- **Inversor híbrido:** Deye low voltage, versão Brasil (sufixo SM2). Ex.: SUN-7.5K-SG05LP2-US-SM2 — 127/220 V, 2 MPPT de 32 A, até 12,8 kWp de FV, bateria 40–60 V / 190 A. Trifásico = unidades em paralelo (até 16), uma por fase.
- **Bateria:** 48 V (lítio). Conferir compatibilidade de comunicação com o Deye antes de fechar.
- **Estrutura solar em telha metálica:** Pratyc trilho baixo 2,40 m (ETMMTB 2,4).
- **Circuitos essenciais:** iluminação e tomadas, geladeira/adega, internet e Wi-Fi, câmeras e portões, bombas; clima só em parte dos ambientes.

## Regras técnicas

- **Telha metálica:** fixar na **terça** (parafuso brocante 4" ou prisioneiro), não só na chapa. Minitrilho com parafuso de 1" só em telha nova e firme.
- **Inclinação:** instalar na inclinação do telhado. Não adaptar triângulo de laje em telha metálica (vento). Triângulo só se for próprio para telha metálica, com cálculo do fabricante e ART.
- **Região de praia (Angra, Costa Verde):** parafusos e brocantes em inox (ideal 316; 304 aceitável). Nunca aço galvanizado comum nos fixadores.
- **Cabo CC:** queda de tensão até ~3%. Com strings de 7 × 630 W (~294 V, 15–18 A): 4 mm² até ~40 m do telhado ao inversor; 6 mm² acima de ~50 m.
- **Metragem de cabo CC por cor:** nº de strings × (distância + ~10 m no telhado) + sobra.
- **String box:** corrente por via ≥ 1,25 × Isc do módulo (NBR 16690). Módulo 630 W bifacial tem Isc de 16–18 A → via de 16 A não serve; pedir 25/32 A. O Deye já tem chave CC interna: alternativa é caixa só com DPS CC.
- **Distribuidor:** "kit telhado metálico" pode vir sem trilho (trilho avulso, 1 por módulo). Conferir com o vendedor antes de achar que está duplicado. Trilho de 2,40 m é cortado na obra para fechar as fileiras.

## Erros que já aconteceram

- Orçamento de fornecedor veio com minitrilho para telha degradada e com cabo de 25 m por cor para 3 inversores (dez/2026, projeto Carlos Augusto; ficha do cliente a criar).
- String box ofertada com 16 A por via para módulo de 630 W bifacial (dez/2026).

## Checklist de pedido ao fornecedor

- [ ] Modelo do inversor com sufixo da versão Brasil e registro INMETRO (inversor e módulo)
- [ ] O que vem na caixa: dongle Wi-Fi, CTs (1 por fase), cabos de paralelismo
- [ ] Datasheet do módulo (Isc, altura da moldura para os grampos)
- [ ] Estrutura própria para o telhado medido (tipo de telha, terça, inclinação)
- [ ] Cabo CC na bitola e metragem calculadas; MC4 com reserva; alicate MC4
- [ ] String box ou DPS com corrente correta
- [ ] Aterramento: cabo 10 mm², clips módulo–trilho, terminais de trilho
- [ ] Fixadores em inox quando for perto do mar
- [ ] Entrega CIF na obra

## Checklist de vistoria (engenheiro)

- [ ] Tipo de telha e estado (oxidação, remendos)
- [ ] Terças: material (metálica ou madeira), bitola e espaçamento
- [ ] Espessura total da telha (dupla/sanduíche) para o comprimento do parafuso
- [ ] Inclinação (inclinômetro do celular)
- [ ] Distância do telhado ao local dos inversores
