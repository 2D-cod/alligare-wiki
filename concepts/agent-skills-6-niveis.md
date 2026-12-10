---
title: Agent Skills — um agente, uma biblioteca de skills
created: 2026-11-29
updated: 2026-11-29
type: concept
tags: [agentes, skills, seguranca, processo]
sources: [raw/transcripts/factual-agent-skills-6-niveis.md]
confidence: medium
---
# Agent Skills: um agente, uma biblioteca de skills

Decisão (2026-11-29): a Alligare usa um agente geral ([[hermes-no-vault]] / Claude) com uma biblioteca de skills, em vez de um agente por área. Cada agente a mais é um sistema a mais para manter, e o que um aprende o outro não sabe.

## O que é uma skill
- Uma pasta com `SKILL.md` (instruções) e, se preciso, scripts, modelos e dados.
- Só nome (até 64 caracteres) e descrição (até 1024) ficam sempre carregados; o resto abre quando a tarefa pede. Descrição vaga = skill nunca chamada.
- Padrão aberto, adotado por várias plataformas (ChatGPT, Cursor, Copilot, VS Code), segundo o vídeo.

## Os 6 níveis (resumo do vídeo)
0. Escrever à mão: lento e frágil.
1. Skill Creator: entrevista, escreve e testa com e sem a skill.
2. **Fazer a tarefa uma vez com o Claude, corrigir como a um estagiário e pedir "transforme isso numa skill"** — o caminho que mais rende. Sinal: repetir o mesmo pedido em conversas diferentes.
3. Gravar a tela narrando a tarefa (Record as skill, só Cowork no Mac).
4. Skill não é só checklist: pode ser banco de dados (tabela de preços, catálogo), identidade visual ou uma linha de comportamento (ex.: "grill me" — me entreviste sem piedade sobre este plano).
5. Lojas públicas: auditorias acharam centenas de skills maliciosas (ladrão de senhas via comando no terminal). Só usar as próprias ou da Anthropic; ler antes; reescrever a própria versão. Ver [[guardrails-para-agentes]].
6. A cada modelo novo, testar com a skill desligada; se o resultado ficar igual ou melhor, a skill virou peso. Regras escritas para modelos antigos ("nunca", maiúsculas) podem piorar o modelo novo.

## Boas práticas
- Concisão: escrever só o que só a Alligare sabe; `SKILL.md` com menos de 500 linhas; detalhes em arquivos separados.
- A parte mais valiosa é a seção de armadilhas (o que já deu errado) — igual ao `lessons.md` de [[skills-como-licoes-codificadas]].

Aplicação: [[alligare-skills-planejadas]].
