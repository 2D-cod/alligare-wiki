---
title: Memória do Claude para o Hermes
created: 2026-11-28
updated: 2026-11-28
type: summary
tags: [memoria, hermes, obsidian, processo, second-brain]
sources: [conversa-claude-cowork-2026-11-28]
confidence: medium
---
# Memória do Claude para o Hermes

**Como funciona:** o Claude (Cowork/chat) não grava direto na memória do Hermes. A ponte é este vault, que o Hermes já lê ([[hermes-no-vault]], [[opcoes-de-memoria-compartilhada]]).

```
Claude (conversa) -> escreve no vault C:\Obsidian\AlligareWiki -> Obsidian Git: commit + push
-> GitHub 2D-cod/alligare-wiki -> Hermes: git pull em /opt/data/wiki -> Hermes lê
```

## Rotina no fim de cada conversa importante com o Claude
1. Pedir: "salva isso no vault". O Claude cria/atualiza as páginas seguindo `SCHEMA.md` e registra em `log.md`.
2. Arquivos entregues (PDF, HTML, imagens) vão para `Claude outputs/`.
3. No Obsidian: `Ctrl+P` → **Obsidian Git: Commit and push** (ou deixar o auto-push ligado no plugin).
4. No Hermes: `git pull` no vault (ou tarefa agendada fazendo pull a cada hora, ver [[cadencia-semanal]]).

## O que já foi salvo
- Snapshot da memória do Claude (2026-11-28): `raw/articles/memoria-claude-2026-11-28.md`.
- Energia Contínua: [[energia-continua]] e [[youtube-energia-continua]].
- Automação: [[cronograma-n8n-hermes]] e [[nod-n8n-hermes]].

## Limites
- A memória nativa do Claude continua existindo separada; o snapshot é uma foto do dia. Repetir a exportação quando houver mudança grande.
- Finanças pessoais e dados sensíveis ficam fora do vault (regra do `CLAUDE.md`).
