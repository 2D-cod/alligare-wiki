---
title: Cronograma n8n + Hermes (Telegram e WhatsApp)
created: 2026-11-28
updated: 2026-11-30
type: summary
tags: [automacao, hermes, plano, processo, cadencia]
sources: [conversa-claude-cowork-2026-11-28]
confidence: medium
---
# Cronograma n8n + Hermes (5 semanas, de 30/11/2026 a 04/01/2027)

**Ideia central:** um agente (Hermes) + biblioteca de skills ([[agent-skills-6-niveis]], [[alligare-skills-planejadas]]); o n8n só dispara e integra. O n8n faz os fluxos fixos (receber, organizar, lançar, lembrar) e guarda o histórico de cada passo; o Hermes entra só onde precisa de julgamento (resumir, redigir, responder). Tudo conversa com o Adleniel pelo Telegram e com a equipe pelo WhatsApp. Base: [[estado-das-ferramentas]], [[equipe-de-agentes-alligare]], decisão em [[nod-n8n-hermes]].

**Regra de ouro:** nenhum fluxo envia mensagem a cliente sozinho; Adleniel aprova ([[guardrails-para-agentes]]).

| Semana | Entregas | Pronto quando |
|---|---|---|
| 1 · 30/11–06/12 **Base** | 1) Confirmar onde o Hermes roda 24/7 (servidor x PC). 2) Teste de envio no Telegram e definir o canal "home". 3) Chip novo só para automação. 4) Decidir conexão do WhatsApp: API oficial da Meta (estável, paga por conversa) ou conexão não oficial (grátis, risco de bloqueio do número). 5) Rotina Claude → vault ([[memoria-claude-para-hermes]]), já com a skill `alligare-vault`. | Telegram recebe mensagem do Hermes; chip ativo; decisão do WhatsApp anotada aqui |
| 2 · 07/12–13/12 **n8n no ar** | 1) Instalar n8n (Docker) no mesmo servidor do Hermes, com HTTPS e senha. 2) Credenciais: Asana, Telegram, Gmail. 3) Fluxo 1: todo dia 7h, tarefas vencidas e da semana no Asana → resumo no Telegram. | Resumo das 7h chegando 5 dias seguidos |
| 3 · 14/12–20/12 **Obras** | 1) Conectar o número do WhatsApp ao n8n. 2) Colocar o número nos grupos Evolução e Timeline. 3) Fluxo 2: mensagens/fotos do grupo Evolução → Hermes resume por obra → tarefa/comentário no projeto "Relatório Diário de Obra" do Asana → resumo às 19h no Telegram. | Relatório do dia gerado sem o Irlan digitar; obra sem relatório aparece como alerta |
| 4 · 21/12–27/12 **Financeiro** | Fluxo 3: grupo Financial → contas a pagar com vencimento → lembrete 3 dias antes e no dia → resumo semanal de sexta (a pagar x recebido) no Telegram. Valores reais só no dossiê, nunca no vault. | Nenhuma conta vencida sem aviso na semana |
| 5 · 28/12–04/01 **Revisão** | Medir: horas economizadas, erros, custo do modelo de IA e do servidor. Escolher o próximo fluxo (Orçamentista com Irlan, ou resumo de áudios de cliente). Opcional: teste do Nod. | Decisão registrada no log |

## Custos esperados [A VALIDAR]
- n8n Community: grátis no próprio servidor (uso interno).
- Servidor: o que já roda o Hermes, se aguentar; senão um VPS pequeno.
- Modelo de IA: por uso (resumos curtos). Definir limite mensal no provedor.
- WhatsApp: API oficial cobra por conversa iniciada pela empresa; conexão não oficial é grátis mas arriscada.

## Riscos
- WhatsApp é o ponto mais frágil: sem número dedicado e conexão estável, as semanas 3 e 4 atrasam.
- Grupos têm dados de clientes: o número de automação só entra nos grupos internos.
- Em 2026-11-28 o PC do Adleniel estava com a virtualização (hipervisor) desligada; se o Hermes ou o n8n rodarem em Docker/WSL nesse PC, precisam dela ligada na BIOS. [A VALIDAR]

## Instalação e hacks (atualizado em 2026-11-30)
Plano completo no documento "Plano n8n + Hermes + Claude: instalação e uso diário": https://claude.ai/artifact/2R7Tr9AzWyUUcX5oytXD5D
- **Arquitetura:** uma VPS (Hostinger KVM2) com n8n + Postgres, Hermes e uma cópia do vault (git pull a cada 15 min). O n8n guarda as senhas; Hermes e Claude acionam o n8n pelo MCP oficial (`/mcp-server/http`, OAuth).
- **Instalação em 12 passos, 2 fins de semana:**
  - modelo n8n da Hostinger ou Docker Compose com Postgres;
  - domínio `n8n.alligare.co`;
  - `N8N_ENCRYPTION_KEY` guardada fora do servidor;
  - versão fixa, nunca `:latest`;
  - 2FA;
  - firewall com UFW, SSH só por chave e fail2ban;
  - backup diário com pg_dump e rclone, com teste de restauro;
  - `hermes mcp install n8n-official`;
  - conector personalizado no Claude.
- **MCP:** só fluxos de leitura e relatório. Todo cliente vê todos os fluxos liberados. Nunca usar `--dangerously-skip-permissions`.
- **Hacks, nesta ordem:**
  1. briefing das 7h;
  2. relatório de obra das 19h;
  3. nota de voz vira tarefa;
  4. prazos fiscais (DAS dia 20, notas para a Agilize até o dia 3);
  5. lead vira rascunho de proposta, com aprovação manual;
  6. revisão de sábado comparando com o Business Plan;
  7. Claude roda fluxos pelo conector;
  8. aviso do Alligare Care no 80º dia.
- **Fase 2:** n8n chamando o Claude Code na VPS por SSH (`claude -p`, `--session-id`), como no vídeo do NetworkChuck.
- **Fontes:** vídeos do NetworkChuck ("n8n + Claude Code" e "You need to learn n8n"); docs.n8n.io (Docker Compose e MCP); documentação do Hermes Agent.
