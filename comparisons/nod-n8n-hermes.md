---
title: Nod x n8n x Hermes
created: 2026-11-28
updated: 2026-11-28
type: comparison
tags: [agentes, automacao, hermes, ferramenta, custos]
sources: [raw/transcripts/networkchuck-nod.md, https://blog.n8n.io/meet-nod/, https://github.com/n8n-io/nod, https://docs.n8n.io/n8n-community-license/community-license/license-faq]
confidence: medium
---
# Nod x n8n x Hermes

**Decisão (2026-11-28):** o Nod **não** entra agora. Ele não substitui o n8n: concorre com o Hermes. O caminho é n8n para os fluxos fixos + Hermes como cérebro, ver [[cronograma-n8n-hermes]].

| | Nod (n8n Labs) | n8n | Hermes |
|---|---|---|---|
| O que é | Agente pessoal com computador próprio (navegador, e-mail, cofre de senhas) | Motor de workflows: cada passo visível, repetível, com histórico | Agente pessoal já em uso, com skills e tarefas agendadas |
| Licença / custo | Apache 2.0, grátis; paga só o modelo de IA | Community grátis para uso interno da empresa (Sustainable Use License); não pode revender como serviço | Já instalado ([[hermes-no-vault]]) |
| Estado | "Research preview" desde 10/11/2026 | Maduro | Ativo |
| Usuários | 1 dono por instalação | Equipe | 1 dono |
| Agenda | Só roda com o computador hospedeiro ligado | Servidor 24/7 | Servidor/PC |
| Controle de cada ponta | Baixo: o agente decide como fazer | Alto: o fluxo é fixo e auditável | Médio |

## Pontos fortes do Nod (do vídeo)
- Segurança por padrão: o agente nunca vê senha, código 2FA nem cartão (o servidor preenche); um "checker" isolado confere se o pedido saiu mesmo do usuário antes de enviar e-mail ou agir; memória só grava o que o usuário disse (anti-envenenamento). Ver [[guardrails-para-agentes]].
- Pode usar modelo de decisão (Jev) no checker, ver [[modelos-de-decisao]].
- Pode chamar workflows do n8n.

## Por que não agora
1. Fase de teste; não é base para processo de empresa.
2. Um dono por instalação; os fluxos da Alligare envolvem equipe e grupos.
3. O gargalo real é a conexão com o WhatsApp (número dedicado, API), não o agente.
4. Dois agentes para a mesma coisa = retrabalho.

## Teste opcional (depois da semana 5 do cronograma)
Uma semana, só pessoal, sem cartão nem senha da empresa: resumo da manhã (e-mail + agenda), cobrar uma fatura por e-mail, verificar algo num site. Comparar com o Hermes nas mesmas 3 tarefas e ficar com um só agente.

Observação: o vídeo é patrocinado pela Hostinger; não contratar VPS por causa da promoção.
