---
title: Skills planejadas para a Alligare
created: 2026-11-23
updated: 2026-11-29
type: summary
tags: [skills, alligare, processo, agentes]
sources: [raw/transcripts/cole-skill-edicao-de-video.md, raw/articles/dossie-alligare-2026-11.md, raw/transcripts/factual-agent-skills-6-niveis.md]
confidence: medium
---
# Skills planejadas

Desenho segundo [[skills-como-licoes-codificadas]]: SKILL.md curto + scripts + `lessons.md`.
1. **alligare-proposta:** gera as 3 linhas em PDF (modelo "Rodrigo V3"), 40/30/30 ou 50/50, validade 30 dias, regras de [[precificacao-alligare]]; checa linguagem proibida ("garantia de 3 meses").
2. **alligare-relatorio-obra:** transforma o relatório diário (texto, fotos, vídeos) em registro no Asana e resumo semanal por obra.
3. **alligare-video-projeto:** vídeo explicativo para o cliente (transcrever, cortar, legendar) com ffmpeg e STT já disponíveis.
4. **alligare-funil:** CRM no Asana com motivo de perda e follow-up em 48 h, 7 d e 15 d.
Prioridade sugerida: 1, 4, 2, 3. Ver [[roteiro-de-implantacao]] e [[equipe-de-agentes-alligare]].

## Atualização 2026-11-29 (vídeo Agent Skills)
Decisão: um agente só com biblioteca de skills, ver [[agent-skills-6-niveis]].
- **Criadas no Claude (Cowork) como proposta de skill, a salvar pelo Adleniel:** `proposta-alligare` (item 1, já com as correções das propostas Nathalia, Rodrigo, Jully, Pedro, Alexsandro e Bia: telefone (21) 96510-4624, "3 meses de consultoria e suporte", composição sem nota fiscal, sem "tubulação", alerta de margem abaixo de R$ 2–3 mil por dia) e `followup-cliente-alligare` (mensagens de WhatsApp de envio, cobrança e dúvidas — parte do item 4).
- **Nova:** `tabela-de-precos` — skill do tipo banco de dados com custo e preço de cada item e serviço, consultada pela skill de proposta.
- **Nova:** `financeiro` — contas a pagar e resumo do grupo Financial, junto com o Hermes.
- **Depois:** `identidade-alligare` — cores, logo e fontes aplicadas em qualquer documento.
- Como criar: fazer a tarefa uma vez com o Claude, corrigir e pedir "transforme isso numa skill".
- Regras: não instalar skills de lojas públicas sem ler; a cada modelo novo, testar com a skill desligada e apagar o que virou peso.
- Meta até fev/2027: proposta e follow-up em uso, tabela de preços criada, Irlan montando orçamentos com as skills. Indicador: propostas por semana que saem sem o Adleniel montar do zero.

## Atualização 2026-11-29 (tarde) — nível 2 aplicado
Seguindo o nível 2 de [[agent-skills-6-niveis]] ("faça a tarefa uma vez e transforme em skill"), duas tarefas repetidas nesta semana viraram proposta de skill no Claude (Cowork), a salvar pelo Adleniel:
- **`ajuste-materiais-alligare`:** relatório de devolução + pedido adicional + saldo a cobrar (caso Fe Bachi, projeto 2215, v1 a v3) e mensagem curta de WhatsApp. Armadilhas registradas: devolução maior que a quantidade vendida, mesmo item com dois preços, pedido do fornecedor ainda em "Orçamento".
- **`ajustar-orcamento-pdf`:** mudar valores num orçamento PDF pronto mantendo o layout (caso Francois Pierre: +R$ 1.500 no serviço das fechaduras e +R$ 1.000 nas TVs), recalculando o imposto de 12%. Armadilha: fonte Rubik embutida sem todos os dígitos.
- Próximo candidato pelo mesmo critério: **relatório diário de obra** (item 2 acima).
