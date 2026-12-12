# Wiki Log

> Registro cronológico, só acrescenta. Formato: `## [YYYY-MM-DD] ação | assunto`
> Ações: ingest, update, query, lint, create, archive. Rotacionar acima de 500 entradas.

## [2026-11-23] create | Wiki inicializada
- Domínio: pilha de IA + Alligare. Estrutura: SCHEMA.md, index.md, log.md, raw/, entities/, concepts/, comparisons/, queries/, ops/.

## [2026-11-23] ingest | 8 vídeos + dossiê
- Transcritos (STT): Tina Huang (Obsidian em 24 min), Cole Medin (memória com hooks; modelos de decisão x2; skill de edição de vídeo), NetworkChuck (Paperclip), plugin de agentes no Obsidian. Vídeo dos 4 Cs: só metadados.
- Snapshot do dossiê em raw/articles/dossie-alligare-2026-11.md.
- Páginas criadas: 23 (ver index.md).

## [2026-11-24] create | Conversa Claude (Cowork): Cristiano, plano 2027, frentes, Smart Life
- Páginas criadas: cliente-cristiano-ayres, business-plan-2027, novas-frentes-alligare, propostas-smart-life.
- Página atualizada: precificacao-alligare (condições gerais, garantia, desconto, monitoramento).
- Finanças pessoais (carro, financiamento) não entraram: pela regra do SCHEMA, ficam só no dossiê.
- Números de custo/lucro marcados [A VALIDAR]. Lint não rodado (sem Python no PC nesta sessão).

## [2026-11-24] create | Guia rápido: como gravar na memória central
- Cria ops/guia-como-gravar-na-memoria.md com os 3 níveis de gravação e o que não funciona.

## [2026-11-24] create | Pendências da obra da Karine
- Página criada: cliente-karine (a partir de áudio do Adleniel; trechos do STT marcados "a confirmar").
- Lint não rodado.

## [2026-11-28] ingest | Vídeo NetworkChuck sobre o Nod (n8n)
- Fonte: raw/transcripts/networkchuck-nod.md (STT). Página criada: nod-n8n-hermes.

## [2026-11-28] create | Conversa Claude (Cowork): Energia Contínua, YouTube, n8n + Hermes, memória
- Páginas criadas: energia-continua, youtube-energia-continua, cronograma-n8n-hermes, memoria-claude-para-hermes.
- Snapshot da memória do Claude em raw/articles/memoria-claude-2026-11-28.md (sem finanças pessoais, jurídico pessoal e saúde).
- Lint não rodado (sem Python/terminal no PC nesta sessão).

## [2026-11-28] create | Conversa Claude: Asana, template de projeto, Karine
- Páginas criadas: padrao-projeto-asana, plano-atualizacao-asana-2026-11, audio-tv-wiim-arc.
- Página atualizada: cliente-karine (situação em 28/11 e decisão do áudio).
- Lint não rodado.

## [2026-11-29] ingest | Vídeo do Factual sobre Agent Skills (6 níveis)
- Fonte: raw/transcripts/factual-agent-skills-6-niveis.md (STT, vídeo enviado pelo Adleniel).
- Página criada: agent-skills-6-niveis. Página atualizada: alligare-skills-planejadas (decisão de um agente + biblioteca de skills; skills proposta-alligare e followup-cliente-alligare propostas no Claude).
- Lint não rodado (sem terminal no PC nesta sessão).

## [2026-11-29] update | Nível 2 do vídeo de Agent Skills aplicado
- O vídeo já estava ingerido (raw/transcripts/factual-agent-skills-6-niveis.md, agent-skills-6-niveis); não foi duplicado.
- Página atualizada: alligare-skills-planejadas (skills ajuste-materiais-alligare e ajustar-orcamento-pdf propostas no Claude).
- Lint não rodado (sem terminal no PC nesta sessão).

## [2026-11-29] update | Cronograma n8n + Hermes ligado às skills
- Página atualizada: cronograma-n8n-hermes (ideia central = um agente + biblioteca de skills; semana 1 com a skill alligare-vault).
- As notas um-agente-muitas-skills e plano-de-skills não foram gravadas: duplicariam agent-skills-6-niveis e alligare-skills-planejadas, criadas em outra conversa.

## [2026-11-29] create | Skill grilling (Matt Pocock) na pasta skills/
- Fonte: github.com/mattpocock/skills, commit 255351f, licença MIT. Revisada antes: só texto (SKILL.md), sem scripts.
- Gravada em skills/grilling/ para o Hermes usar quando `skills.external_dirs` apontar para a pasta skills do vault. No Claude, instalada pelo cartão de skill (versão com descrição em português).

## [2026-11-30] create | Reunião com nova contabilidade
- Página criada: ops/reuniao-contabilidade-2026-11-30 (contexto da troca, Tactus, estudo tributário, perguntas). Resultado e decisão a preencher após a reunião.

## [2026-11-30] update | Contabilidade Agilize, contrato social e relatórios
- Atualizada: ops/reuniao-contabilidade-2026-11-30 (onboarding da Agilize Unique, alertas e prazos).
- Criadas: concepts/contrato-social-alligare (1ª alteração e blindagem v2) e concepts/alinhar-antes-de-delegar (fluxo do Matt Pocock).
- Fontes em raw/articles: relatórios de pesquisa Fluxo do Matt Pocock, Sete upgrades do Hermes, Cinco dicas NetworkChuck, Trilha de cursos de IA 2027, Nova contabilidade Agilize, Contrato social e riscos, Blindagem do contrato social.
- Claude outputs: Alligare_1a_Alteracao_Contratual_Consolidada_v2.docx. Contém CPFs; excluída do Git no .gitignore, fica só neste PC.

## [2026-11-30] update | Instalação n8n + Hermes + Claude
- cronograma-n8n-hermes recebeu a seção "Instalação e hacks" (arquitetura, 12 passos, regras de MCP, 8 hacks ligados ao Business Plan). Documento completo no Claude Docs.

## [2026-12-10] create | Base técnica Alligare: primeira página
- Criada a pasta conhecimento/ (uma página por área técnica: rede, CFTV/alarme, acesso, automação, som e cinema, energia, infraestrutura).
- Página criada: conhecimento/energia (a partir do projeto Carlos Augusto e de datasheets Deye, Pratyc e Proauto). Aguarda revisão do Adleniel.

## [2026-12-10] update | Sincronização reativada
- Obsidian Git configurado para commit-and-sync e pull a cada 10 min e pull ao abrir.
- O primeiro sync trouxe do GitHub a página ops/guia-como-gravar-na-memoria (de 24/11) e gerou conflito em index.md e log.md; resolvido mantendo as duas versões.

## [2026-12-11] ingest | Base técnica UniFi Protect + plano do Cristiano
- Transcritos (STT) 6 vídeos UniFi (InsideWire): Setup Guide 2026, Alarm Manager, G6 Entry, AI Speaker, Protect 7.2 e 7.3; vídeo de venda da Alligare (2 barreiras).
- Validado contra help.ui.com: limites do UNVR (30 em 2K / 18 em 4K), AI Key exigido p/ rosto-placa em G4/G5 e busca por atributo.
- Páginas criadas: unifi-protect (conhecimento), plano-cristiano-unifi (passo a passo da obra). Total 41.
- 3 pontos abertos p/ decidir: versão do firmware, AI Key p/ rosto no perímetro, retenção com 16 TB disco único.

## [2026-12-11] ingest | UniFi: AI Key/Port, G6 PTZ, UNVR G2 + abordagem Bienal
- Transcritos +4 vídeos (AI Key vs AI Port, Protect 7.2 AI Key Features, G6 PTZ, UNVR G2).
- Páginas novas: unifi-ai-reconhecimento, unifi-ptz-e-nvr-g2, plano-bienal-unifi. Links cruzados a partir de unifi-protect. Total 44.
- Corrigido plano-cristiano-unifi: escopo confirmado = G5 só detecta pessoa (armado) e dispara central UniFi; G6 só registram; sem AI Key. PTZ = upgrade futuro (só cabo).

## [2026-12-12] create | Rodada semanal da base técnica e radar
- Rascunhos de área criados em conhecimento/propostas/: rascunho-rede, rascunho-cftv-alarme, rascunho-som-cinema. Faltam: controle-de-acesso, automacao, infraestrutura.
- Propostas da pesquisa (5): unifi-protect-7-4-alarme, deye-12k-br-127-220, home-assistant-2026-12, aneel-armazenamento, denon-avr-2026.
- Fichas de cliente (rascunho, 5): henrique-blecher, karine, gilson, cristiano-ayres, carlos-augusto. Faltam: Colégio Santo Agostinho, Duvivier, Márcio (Porto Galo), Leonardo Martins, Elane.
- conhecimento/aprovados/ ainda não existe: nada a incorporar. Ajustes de site: só no primeiro domingo do mês.
- Radar da semana (aguardando ok):
  1. Cristiano Ayres — monitoramento 24h terceirizado (recorrente). Dor: saiu da ADT, casa com caseiro e prestadores circulando, relé já reservado. Solução: parceira de monitoramento recebendo o Protect por SIA DC-09 (7.4) ou relé + Alligare Care. Custo: mensalidade da monitoradora [A VALIDAR]; margem: gestão Alligare sobre o repasse [A DEFINIR]. Abordagem: "Seu alarme novo já sabe diferenciar gato de gente; falta alguém olhando quando você não está."
  2. Gilson — Alligare Care + manutenção preventiva do banco de baterias que alimenta quadros e rack (recorrente) e 2º NVR (pontual). Pré-condição: fechar as pendências da obra antes de oferecer. Custo/margem [A VALIDAR].
  3. Carlos Augusto — manutenção preventiva de energia semestral em área de maresia (recorrente). Custo: 1 visita técnica por semestre [A VALIDAR]; margem alta (serviço). Abordagem: "Projeto modelo também precisa de manutenção modelo: baterias e fixações perto do mar pedem inspeção a cada 6 meses."
- Lint não rodado (sem terminal no PC nesta sessão).
