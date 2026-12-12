---
title: Proposta — UniFi Protect 7.4 vira central de alarme (perfis, walk-through, SIA DC-09)
created: 2026-12-12
updated: 2026-12-12
type: summary
tags: [alligare, seguranca, recorrencia, vendas]
sources: [https://blog.ui.com/article/introducing-protect-7-4 (02/12/2026), https://ui.com/whats-new]
confidence: medium
status: aguardando ok do Adleniel
---

# Protect 7.4: alarme completo dentro do UniFi

## O que mudou (fonte oficial, 02/12/2026)
- Perfis de alarme **Away** e **Night** prontos (Night = só portas e janelas do perímetro); vários perfis independentes (ex.: por andar).
- **Walk-through:** testar cada sensor pelo app e ajustar atrasos de entrada, saída e disparo.
- **Detecção de pessoa da câmera dispara o alarme** em zonas definidas, com sirene, speaker, som e webhook.
- Armar e desarmar pelos **Intercom Viewers** existentes.
- **Monitoramento por terceiros via SIA DC-09** (protocolo padrão de central de monitoramento).
- Monitoramento profissional próprio pela **Noonlight** — o post não diz países; a Noonlight atua nos EUA, então **não contar com ela no Brasil** [A VALIDAR].
- Novos SuperLink Gateway HA e Keypad (~10 h de bateria, eSIM LTE). Venda no Brasil [A VALIDAR na loja UniFi BR].
- Protect 8.0 (Access dentro do Protect, sem licença) segue anunciado **sem data**.

## Impacto na Alligare
- **Venda/recorrência:** SIA DC-09 permite ligar o Protect direto a uma empresa brasileira de monitoramento, sem relé. É a base técnica para o "monitoramento 24h terceirizado" como recorrente (Alligare revende/gerencia, a parceira monitora). Falta achar parceira que receba SIA DC-09 por IP [A VALIDAR].
- **Risco:** atualizar o console de clientes no meio de obra muda telas e comportamentos; regra: atualizar só com teste em bancada.
- **Custo:** zero de licença no Protect; custo é a mensalidade da monitoradora.
- **Obra Cristiano:** o relé reservado para uma 24h pode ser trocado por SIA DC-09 se ele contratar monitoramento.

## Onde entra
[[rascunho-cftv-alarme]] (padrão e checklist de execução) e [[unifi-protect]] (mapa de versões: incluir 7.4).
