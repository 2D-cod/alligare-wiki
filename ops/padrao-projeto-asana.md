---
title: Padrão de projeto no Asana (template Alligare)
created: 2026-11-28
updated: 2026-12-01
type: summary
tags: [processo, alligare, clientes, cadencia, recorrencia]
sources: [conversa-claude-2026-11-28-asana]
confidence: high
---
# Padrão de projeto no Asana

Versão melhorada do template numerado já usado em Bianca e Eduardo (2026-11-28). Mudam três coisas: dados viram campos, todo registro é fechado e a entrega ganha seção própria. Plano de implantação em [[plano-atualizacao-asana-2026-11]]; regras comerciais em [[precificacao-alligare]].

**Financeiro fica fora do projeto do cliente (decisão de 2026-12-01).** Valores, parcelas e recebimentos ficam só no projeto **Financeiro ALLIGARE** (time Financial ALLIGARE, privado, seções "Serviços Fechados a Receber" e "Serviços Fechados Recebidos", campos Valor Produto, Valor Serviço e Valor Total). O projeto do cliente não leva valor nem parcela, porque a equipe de campo tem acesso a ele.

## Seções do template
1. **00 – Cliente e dados:** endereço, contatos, síndico/portaria, link da proposta. Senhas e IPs só no projeto Credenciais Clientes do Asana, nunca aqui nem neste vault.
2. **01 – Serviços fechados:** um item por linha da proposta (Premium / Inteligente / Funcional escolhida), concluído quando entregue e testado.
3. **02 – Projetos e revisões:** R00, R01… com arquivo e data (Jéssica).
4. **03 – Compras:** status (a cotar / comprado / entregue na obra), data e fornecedor. Alimenta a Lista de Compras geral.
5. **04 – Execução por pavimento:** responsável e data; subtarefas por ambiente.
6. **05 – Pendências:** só entra com responsável e data.
7. **06 – Diário de obra:** uma tarefa por visita (modelo abaixo), com fotos, concluída no mesmo dia.
8. **07 – Equipamentos instalados:** modelo, quantidade, local. Credenciais só no projeto Credenciais.
9. **08 – Entrega e aceite:** detalhado abaixo.
10. **09 – Fora do Escopo e Aditivos:** detalhado abaixo.

Sai do template: a seção "(Notificação)", a tarefa "Responsável" (vira campo) e a tarefa "Valor do projeto" (vai para o Financeiro ALLIGARE).

## Campos personalizados
| Campo | Tipo |
|---|---|
| Etapa | lista: Projeto, Infra, Instalação, Configuração, Entrega, Care |
| Responsável da execução | pessoa |
| Ambiente / pavimento | lista |

Sem campo de valor ou parcela no projeto do cliente.

## Seção 08 – Entrega e aceite
O **termo de aceite é assinado no dia da entrega**. Os 3 meses seguintes são de consultoria e suporte gratuitos, não prazo para aceitar.

No dia da entrega:
- Testes finais por sistema com registro: Wi-Fi (cobertura e velocidade), câmeras gravando e retenção do NVR, cadastros do controle de acesso, cenas da automação, som e cinema calibrados
- Pendências zeradas ou aceitas pelo cliente com data
- Fotos finais do rack, quadros e ambientes antes de fechar forros e móveis
- As-built: plantas, diagrama de rede, mapa de portas do patch panel, identificação de cabos
- Backup das configurações (UniFi, NVR, automação), registrado no projeto Credenciais
- Entrega segura das senhas ao cliente, registrando que a Alligare mantém acesso de suporte
- Garantias: notas, números de série, prazos por equipamento
- Treinamento do cliente e de quem opera a casa (governanta, segurança), com nomes
- Guia rápido por ambiente + vídeos curtos
- Recolher material e ferramentas da obra
- Termo de aceite assinado e financeiro avisado para cobrar a última parcela e os aditivos (a cobrança é lançada no Financeiro ALLIGARE)

Nos 3 meses de suporte gratuito:
- Revisões em 30, 60 e 90 dias
- Pesquisa de satisfação, pedido de indicação/depoimento; fotos para portfólio só com autorização
- Proposta do Alligare Care enviada até o dia 75, resposta registrada
- Início do Alligare Care no 4º mês, ou encerramento formal e arquivamento

## Seção 09 – Fora do Escopo e Aditivos
**Regra do Adleniel:** na obra só se executa o que está fechado no projeto. Qualquer coisa a mais, mesmo pequena e mesmo gratuita, é registrada aqui e passada para Adleniel ou Anderson antes de ser comunicada ao cliente. Ninguém da equipe combina serviço extra direto com o cliente.

| Classificação | O que fazer |
|---|---|
| Cortesia (custo zero) | Executar só com aprovação interna e informar o cliente por escrito: "feito X, resolvido Y, custo zero" |
| Pedido extra do cliente | Não executar; nova proposta e aguardar aprovação |
| Problema de terceiros (elétrica, marcenaria, outro fornecedor) | Registrar com fotos, avisar o cliente, proposta se a correção couber à Alligare |

Aditivo aprovado: aqui fica só a descrição e a aprovação do cliente; valor e parcela são lançados no Financeiro ALLIGARE.

## Regras de uso
- Uma ação = uma tarefa; vários técnicos = colaboradores, não tarefas copiadas.
- Sem responsável e data, não entra em Compras, Execução e Pendências.
- Vencida há mais de 7 dias: responsável comenta o motivo e dá data nova.
- Pergunta em comentário: resposta em até 24 h.
- **Todo sábado todos os projetos atualizados no Asana**, conforme a evolução real da obra (regra definida em 2026-11-28). Revisão com a equipe na segunda.
- Projeto entregue: pendências restantes vão para Alligare Care ou Manutenções; projeto arquivado.

## Modelos de texto
Status semanal:
```
Etapa: Instalação — 75%
Feito na semana: ...
Travado: ... (o quê, por quê, quem destrava)
Próxima semana: ... (com data e responsável)
```
Diário de obra (título "DDO dd/mm – Cliente"):
```
Equipe / chegada e saída:
Executado:
Pendências criadas (links):
Material usado / deixado na obra:
Ocorrências com cliente ou outras equipes:
Fotos antes / depois
```
Relacionado: [[cadencia-semanal]], [[alligare]].
