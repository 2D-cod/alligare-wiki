# Copie o alinhamento, ignore a fábrica

O fluxo do Matt Pocock é real e atual. As skills que ele usa no vídeo existem no repositório `mattpocock/skills`, versão 1.3.2, commit de 29/11/2026, e a ordem que ele segue bate com o roteiro que o próprio repo documenta. Mesmo assim, uns sete detalhes não fecham, e alguns mudam decisões. O tamanho da feature aparece no próprio vídeo como 21 mil e como 25 mil linhas. O arquivo de glossário mudou de nome. Os "260K" são o contexto de um subagente, não o limite da "dumb zone". Os defeitos que o retro achou ainda não estavam corrigidos no repo. E o plugin instalado no seu ambiente é anterior à versão atual. Para você, **o que muda o jogo não é a fábrica de 21 mil linhas, é a fase que o Matt diz ser onde ele mais agrega: alinhar antes de delegar.** Quatro peças baratas passam quase intactas para uma empresa de serviços. A primeira é a **entrevista ("grilling") antes de trabalho caro, gravando o resultado no vault**, e é a única com evidência experimental. A segunda é um **glossário curto** que o Claude e o Hermes leem. A terceira é um **registro de poucas decisões** com o porquê. A quarta é o **handoff entre sessões**. Em seguida, e mais fraca em evidência, vem uma **revisão mensal** que transforma as suas correções em regra ou em checagem automática. O resto (to-spec, to-tickets, implement-spec, TDD, code-review, PRs empilhados, wayfinder) é maquinário de programador e fica de fora. Tudo cabe no plano de 5 semanas (30/11/2026–04/01/2027) sem atrasar o n8n: na prática, uma sessão de 30 minutos na semana 1 e uma revisão na semana 5. A ressalva honesta é que **nenhuma dessas práticas tem estudo independente aplicado a negócio**. A base é um projeto pessoal do Matt, com um único usuário e sem custo de tokens declarado, mais pesquisa de engenharia de software extrapolada.

## O vídeo confere com o repo, mas os números escorregam

A sequência mostrada é esta. Primeiro, uma árvore de decisão: mudança pequena vai em uma tacada, grande vai para `/grill-with-docs`, enorme vai para `/wayfinder` ([vídeo, 3:07–4:09]). Depois vem o grilling com glossário e ADRs. Um protótipo com variantes A/B/C roda num subagente em paralelo. Seguem `/to-spec`, `/to-tickets`, `/compact` e `/implement-spec`, com subagentes trabalhando sozinhos ("AFK") por uns 45 minutos. Por fim, a divisão em PRs, o review humano e um `/retro` sobre cerca de 30 transcrições de sessão. Isso segue a "main flow" que o roteador `ask-matt` descreve ([repo ask-matt](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/ask-matt/SKILL.md)). O `grill-with-docs` é literalmente uma linha que chama duas skills, `grilling` e `domain-modeling` ([repo grill-with-docs](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/grill-with-docs/SKILL.md)). A ideia-mestra aparece no fim do vídeo: **"grilling and retro are really the two main points of which I interact with the system"**, e o meio fica no automático ([vídeo, 1:08:35]).

As discrepâncias importam porque você vai montar skills a partir disso:

| O que o vídeo diz ou sugere | O que a verificação mostra | Por que importa para você |
|---|---|---|
| "21,000 line feature" | Na abertura ele fala em "25,000 line PR" ([vídeo, 1:14] vs [48:21]) | O número é de efeito, não uma métrica |
| Arquivo "glossary md" / `CONTEXT.md` | A v1.3.0 renomeou para `GLOSSARY.md`, e as skills só procuram esse nome ([CHANGELOG](https://github.com/mattpocock/skills/blob/255351f/CHANGELOG.md)). O README ainda aponta para um exemplo antigo com o nome velho ([README](https://github.com/mattpocock/skills/blob/255351f/README.md)) | Tutoriais antigos vão te mandar criar `CONTEXT.md` |
| "260K" e dumb zone | 260K é o contexto de um subagente reaproveitado. O limite que ele cita é ~150K, atribuído a Dex Horthy ([vídeo, 39:48 e 40:27]). O AI Hero diz "125K–150K… debated" ([aihero.dev](https://www.aihero.dev/ai-coding-dictionary/smart-zone)). Horthy fala em 300–400K para modelos de 1M ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)) | Não existe número mágico. Hoje o próprio Matt trata o tema como custo e qualidade, não como alucinação ([vídeo, 41:25–42:29]) |
| "Chesterton's fence" e a divisão em PRs pequenos | Nenhuma das duas é skill. A primeira é só uma analogia. A divisão em PRs foi feita com prompt livre: "I don't have a skill for this yet" ([vídeo, 48:45]) | Não procure essas skills para instalar |
| Protótipo como subagente em background | O `ask-matt` recomenda um desvio via `/handoff` ([repo ask-matt](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/ask-matt/SKILL.md)) | O autor não segue o próprio roteiro à risca |
| O retro pede para corrigir o code-review (limite de 400 palavras) e o merger agent | No commit 255351f os dois ainda estão iguais ([repo code-review](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/code-review/SKILL.md), [repo implement-spec](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/implement-spec/SKILL.md)) | O ciclo retro → melhoria é mais lento do que o vídeo dá a entender. Não consegui ler as issues no GitHub |
| Skills instaladas no seu ambiente | A lista ainda inclui `resolving-merge-conflicts`, removida na v1.3.0 ([CHANGELOG](https://github.com/mattpocock/skills/blob/255351f/CHANGELOG.md)) | O seu plugin está desatualizado. Atualize ou não dependa dele |

Há ainda duas afirmações sem confirmação: que o `implement-spec` "came out in V1.3" e que Horthy está "now at Factory". Em jul/2026 o Pragmatic Engineer ainda o apresentava como CEO da HumanLayer ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/context-engineering-with-dex-horthy)). Mais relevante que qualquer número: **é um projeto pessoal com um único usuário**, e o próprio Matt diz que está "cosplaying as if this is a production system" ([vídeo, 50:04]). Ele não mostra quanto custou em tokens. Admite que o retro é "throwing a bunch of tokens at this" e que usa o plano mais caro do Claude ([vídeo, 58:33]). A base técnica do "contexto longo piora o modelo" é sólida: a Chroma testou 18 modelos e viu a confiabilidade cair com o tamanho da entrada, até em tarefas simples ([Chroma](https://trychroma.com/research/context-rot)), e a Anthropic chama isso de "context rot" ([Anthropic](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)). Já a promessa de produtividade não foi medida. O único RCT conhecido, da METR (início de 2025, ferramentas mais antigas, sem relação com este fluxo), encontrou desenvolvedores experientes **19% mais lentos** com IA, embora eles acreditassem estar 20% mais rápidos ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)). Esse estudo não condena o método. Serve de alerta de que "parece produtivo" não é medida.

## Metade do método é engenharia que não serve a você

O próprio repo separa as skills em duas pastas. "Productivity" são "general workflow tools, not code-specific". "Engineering" são as que ele usa "daily for code work" ([README](https://github.com/mattpocock/skills/blob/255351f/README.md)). O que passa para a Alligare são os conceitos de alinhamento e memória: grilling, glossário, registro de decisões, variantes, handoff e retro. O que não passa é tudo que pressupõe código, testes e repositório com issues: `to-spec` (com "seams de teste"), `to-tickets` (fatias verticais de schema, API e UI), `implement-spec` (worktrees, merger agent), `tdd`, `code-review` (12 code smells de Fowler), a skill `pr` e o `wayfinder`. Este último só faz sentido para esforços "too big for one session" ([repo wayfinder](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/wayfinder/SKILL.md)). O equivalente de "spec → tickets" para você já existe. Quando a proposta é aceita, o Claude cria o projeto da obra a partir do template do Asana pelo MCP oficial, que tem `create_project_from_template` e `create_tasks` com até 50 tarefas por chamada ([Asana MCP](https://developers.asana.com/docs/mcp-tools-reference)). Isso dispensa o aparato do Matt.

Uma ideia de engenharia, porém, passa de forma inesperada: o **"ratchet"**. Quando um erro do agente é mecânico, o Matt não escreve mais uma instrução em prosa. Ele cria uma checagem determinística, "lint it out of existence" ([vídeo, 52:46–56:18]), e o `retro` manda "default to building the check over writing the rule" ([repo retro](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/retro/SKILL.md)). Na Alligare, o equivalente é um nó do n8n ou um passo final de skill que **recusa o rascunho** quando falta uma das três linhas, quando o imposto não é 12%, quando aparece a palavra "garantia" ou quando o relatório de obra vem sem "pendências". A transposição é inferência minha, mas segue a orientação da Anthropic de manter o contexto enxuto em vez de empilhar regras ([Anthropic](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)).

Quanto às skills do Matt instaladas no seu ambiente, use poucas:

| Skill instalada | Veredito | Uso concreto |
|---|---|---|
| `grilling` | **Usar, mas a sua versão em português** (`grilling` das suas skills, "em rodadas de perguntas com recomendação") | Antes de proposta de mansão, serviço novo, contratação e parceria |
| `domain-modeling` | **Usar adaptada** | Os critérios de ADR são ótimos ("hard to reverse", "surprising without context", "a real trade-off") ([repo](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/domain-modeling/SKILL.md)). O texto, porém, mira código. Coloque as regras dentro da `alligare-vault` |
| `writing-for-agents` | **Usar** | Ao escrever ou revisar as suas 7 skills. Ensina a pôr ponteiros em vez de texto longo ([repo](https://github.com/mattpocock/skills/blob/255351f/skills/productivity/writing-for-agents/SKILL.md)) |
| `research` | Ocasional | Pesquisa com fontes primárias gravada em Markdown (fornecedores, normas) |
| `prototype` | Raro | Só para testar uma landing page em HTML. Nunca para proposta |
| `wizard` | Talvez na semana 2 | Roteiro passo a passo para o que só você pode fazer no painel da Hostinger ou nas credenciais |
| `tdd`, `diagnosing-bugs`, `codebase-design`, `code-review`, `resolving-merge-conflicts` | **Ignorar** | Programação. A última já foi removida pelo próprio autor |

Das skills que não estão instaladas, `handoff` e `retro` têm boas ideias, mas não vale instalar. Escreva essas duas rotinas dentro da `alligare-vault`, como o README incentiva ("Make them your own") ([README](https://github.com/mattpocock/skills/blob/255351f/README.md)).

## Cinco práticas mudam o jogo, e só uma tem experimento

| # | Prática | Evidência | O que mede ou sustenta |
|---|---|---|---|
| 1 | Grilling que grava no vault, antes de trabalho caro | **Moderada** (experimental, mas em software) | Ambig-SWE: interagir com o usuário elevou a resolução em **até 74%**. Os modelos não perguntam se não forem instruídos ([arXiv 2502.13069](https://arxiv.org/html/2502.13069v2)) |
| 2 | Glossário curto (`GLOSSARIO.md`) | **Fraca a moderada** (prática de especialistas) | Fowler: o vocabulário interno "é estranho a um LLM" e deve ser revisado por humano e versionado ([Fowler](https://martinfowler.com/bliki/GeneratedGlossary.html)). Não há estudo controlado |
| 3 | Sessões curtas + handoff em arquivo | **Forte no princípio, fraca no número** | Context rot comprovado ([Chroma](https://trychroma.com/research/context-rot)). Anthropic recomenda notas fora do contexto ([Anthropic](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)). O limite de "150K" é heurística |
| 4 | Registro de decisões (5 a 30 por ano) | **Fraca** (só prática) | Nygard: evita "blind acceptance or blind reversal" ([Cognitect](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)). Nenhum estudo fora do software |
| 5 | Retro mensal sobre correções humanas, com "ratchet" | **Fraca** (anedota do Matt) | No vídeo, 12 comentários de review tinham "one root cause" ([vídeo, 59:47]). O Hermes guarda as sessões com busca e exportação ([Hermes Sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions)) |

O grilling vem em primeiro lugar porque é o único item com experimento e porque ataca o seu gargalo mais caro, que é a proposta de mansão com escopo mal definido. O número de 74% precisa ser lido com cuidado. É o teto, medido em issues de software com um usuário simulado (GPT-4o) mais cooperativo que um cliente real, e nem com os melhores prompts a lacuna em relação à especificação completa fechou ([arXiv 2502.13069](https://arxiv.org/html/2502.13069v2)). A lição mais útil do estudo é outra: **o modelo não pergunta por conta própria**, então a entrevista precisa estar escrita na skill. O Matt também mostra o que faz a diferença entre uma entrevista e um papo: a "grill-with-docs" grava termos e decisões durante a conversa ("Don't batch these up") ([repo domain-modeling](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/domain-modeling/SKILL.md)). E ele mostra quando parar: "you should be driving this conversation" ([vídeo, 14:06]), com o sinal de que o agente já decide como você quando a resposta vira "yes, yes, yes" ([vídeo, 38:38]).

O glossário é o item com melhor relação custo-benefício, mesmo sem experimento. Ele custa uma sessão e resolve erros que viram problema comercial, como chamar de "garantia" o que é "consultoria e suporte gratuitos" ou chamar de "opção A" a linha Inteligente. O handoff entra em terceiro porque o problema que ele resolve está documentado. No Hermes isso pesa: **as conversas do gateway não reiniciam sozinhas**, nem por inatividade nem na virada do dia ([Hermes Sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions)), e a memória nativa é minúscula, com cerca de 1.300 tokens somando `MEMORY.md` e `USER.md` ([Hermes Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)). O registro de decisões e o retro têm evidência fraca, mas em sociedade de dois sócios com decisão 50/50 o registro protege contra exatamente o que Nygard descreve: alguém, humano ou agente, desfazer uma regra sem saber por quê. As variantes ficaram fora da lista de propósito. A evidência clássica é razoável (Dow et al., 2010: protótipos em paralelo superaram os seriais em anúncios web, [HFI](https://www.humanfactors.com/newsletters/parallel_prototyping.html)), mas as suas 3 linhas já são variantes, e o ganho restante fica em anúncios e mensagens delicadas.

## O encaixe nas cinco semanas custa uma sessão e uma revisão

O plano de segurança, servidor, n8n e WhatsApp continua como estava. O que entra do Matt usa a fonte única que você já escolheu: o AlligareWiki no Git, com a skill `alligare-vault` como dona da estrutura. Ficam quatro pastas ou arquivos novos: `GLOSSARIO.md` na raiz, `decisoes/`, `handoffs/` e `retro/correcoes.md`. As memórias do Cowork e do Hermes guardam **só ponteiros** para eles. A memória do projeto no Cowork é local e some ao arquivar o projeto ([Cowork Projects](https://claude.com/docs/cowork/guide/projects)), e a do Hermes é pequena por desenho.

| Semana | O que entra do Matt | Skills afetadas |
|---|---|---|
| S1 (30/11–06/12) | Uma sessão de 30 min de grilling no Cowork para gerar o `GLOSSARIO.md` (~30 termos) e os 5 primeiros registros em `decisoes/`. A `alligare-vault` passa a apontar para eles | `alligare-vault` |
| S2 (07–13/12) | `tabela-precos` vira a única fonte dos números (o registro 002 aponta para ela). `alligare-proposta` ganha um roteiro fixo de 8 a 12 perguntas e uma checagem final. Skills compartilhadas travadas com `hermes curator lock` ([Hermes Curator](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)) | `tabela-precos`, `alligare-proposta`, `alligare-marca` |
| S3 (14–20/12) | `relatorio-obra` usa os termos do contexto de execução. `/new` por obra no Hermes. Convenção de handoff. Checagem de campos obrigatórios no n8n | `relatorio-obra` |
| S4 (21–27/12) | `contas-a-pagar` com o contexto financeiro do glossário ("etapa de pagamento" ≠ "etapa da obra"). Registro 006 sobre isolar o financeiro num profile separado. `parceiro-critico` passa a ler `decisoes/` antes de criticar | `contas-a-pagar`, `parceiro-critico` |
| S5 (28/12–04/01) | Retro nº 1: sessões exportadas com `--redact` + `correcoes.md` → no máximo 5 mudanças em skills e no glossário. Revisão das datas "Revisar em" | todas |

Cada skill tem um papel definido. A **`alligare-vault`** é dona do formato do glossário e dos registros. Ela aplica o critério de três condições do Matt para propor um registro novo e **pergunta antes**, porque no vídeo o Matt reclama do agente que criou ADR "eagerly… without asking me" ([vídeo, 21:12]). A **`alligare-proposta`** conduz a entrevista fixa (ambientes, sistemas existentes, orçamento-alvo, prazo, arquiteto parceiro, o que fica fora do escopo, quem dá o aceite), usa o glossário e termina com a checagem mecânica. Com isso, o Irlan pode conduzir a entrevista com o agente e você revisa, o que avança o seu objetivo de passar os orçamentos para ele. A **`tabela-precos`** guarda os números com data, e o resto das skills só aponta para ela. A **`alligare-marca`** herda a coluna "evitar" do glossário e é onde entram as variantes: três títulos para a Ember testar em A/B e três tons para mensagens delicadas. A **`parceiro-critico`** é, na prática, o grilling com a cerca de Chesterton. Antes de contestar uma ideia sua, ela verifica se a ideia contradiz um registro em `decisoes/` e diz qual. A **`relatorio-obra`** e a **`contas-a-pagar`** recebem o glossário do seu contexto e checagens de campo. Grilling e variantes não entram nelas.

### Arquivo de glossário inicial

Siga Fowler: um glossário por contexto delimitado, termos a evitar e termos descontinuados, revisão humana periódica ([Fowler](https://martinfowler.com/bliki/GeneratedGlossary.html)). Mire em 30 a 60 termos em uma ou duas páginas, sem detalhes de implementação.

```markdown
# GLOSSARIO.md — Alligare (revisar em 2027-03-01 · dono: Adleniel)
Regra: o agente usa estes termos exatamente assim. "Evitar" = nunca escrever para cliente.

## Comercial
**Lead** — contato interessado, sem visita técnica. ≠ cliente.
**Visita técnica** — ida ao local para levantar escopo. Gera proposta, não obra.
**Proposta** — documento com as 3 linhas, preços e etapas de pagamento. Ver decisoes/001.
**Linha Premium / Inteligente / Funcional** — os três níveis de toda proposta; Inteligente = recomendada (custo-benefício). Evitar: "básica", "top", "opção A/B/C".
**Orçamento simples** — serviço pequeno: material e serviço separados, sem apresentação ao vivo.
**Escopo** — o que está na proposta aceita. Ver decisoes/004.
**Fora do escopo** — tudo que não está no escopo. Nunca prometer; vira aditivo ou nova proposta.
**Aditivo** — orçamento complementar para item fora do escopo.
**Aceite** — aprovação formal (proposta, etapa ou entrega). Entrega final = termo de aceite. [DEFINIR: WhatsApp vale como aceite de proposta?]
**Parceiro** — arquiteto ou fornecedor que indica ou recebe indicação (ex.: Regenera, portas blindadas).

## Execução
**Obra** — projeto em execução física na casa do cliente.
**Etapa da obra** — fase física do cronograma. ≠ etapa de pagamento.
**Dia de execução** — 8 h de equipe; referência em tabela-precos.
**Relatório diário de obra** — obra, nome, o que foi feito, etapa concluída, pendências, problemas/material, fotos. Dia sem relatório não conta.
**Pendência** — item aberto com responsável e data.
**Ajuste de materiais** — itens devolvidos + pedido adicional + saldo a cobrar.
**Compatibilização** — conciliação do projeto de tecnologia com a arquitetura (Jéssica).
**Entrega** — marco com checklist, treinamento, as-built e termo de aceite; inicia o suporte gratuito.

## Pós-venda
**Consultoria e suporte gratuitos (3 meses)** — período após a entrega. Evitar: "garantia de 3 meses". Ver decisoes/003.
**Alligare Care** — recorrência a partir do 4º mês: consultoria, feedback, visitas emergenciais. Não é garantia nem seguro.
**Visita emergencial** — atendimento fora do agendado, coberto pelo Care.
**Comodato** — equipamento cedido com mensalidade (contrato de câmeras em condomínio).

## Financeiro
**Etapa de pagamento** — parcela vinculada a um marco da obra.
**Imposto da nota** — ~12% sobre o total; valor vigente em tabela-precos.
**Contas a pagar** — obrigações com fornecedor/equipe; só o profile financeiro mexe.

## Nomes (grafia)
Jonatas (não "Jonathas") · Irlan · Patrícia · Contato: (21) 96510-4624.
```

### Modelo de registro de decisão e os cinco primeiros

Siga o formato de Nygard: frases completas, numeração sequencial que nunca se reutiliza, decisões revertidas marcadas como "substituída" e nunca apagadas ([Cognitect](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)). Use a regra do Matt de que um registro "can be a single paragraph" ([repo ADR-FORMAT](https://github.com/mattpocock/skills/blob/255351f/skills/engineering/domain-modeling/ADR-FORMAT.md)).

```markdown
# NNN — <decisão em frase curta>
Data: AAAA-MM-DD · Status: proposta | aceita | substituída por NNN · Decidiram: Adleniel e Anderson
Contexto: <o problema e as forças, 3–5 linhas>
Decisão: Nós vamos <...>.
Consequências: <o que melhora, o que piora>
O agente NÃO deve: <regra operacional que as skills aplicam>
Revisar em: <data ou gatilho>
```

**001 — Toda proposta de projeto tem três linhas.** A decisão é apresentar sempre Premium, Inteligente e Funcional, recomendar a Inteligente e cobrar por etapas da obra. Serviços pequenos recebem orçamento simples. O agente NÃO deve gerar proposta de projeto com uma linha só nem chamar as linhas de A/B/C. Revisar quando a taxa de fechamento por linha mostrar algo inesperado.

**002 — Precificação de referência.** Cerca de 20% sobre o custo do produto, serviço de R$ 2 a 3 mil por dia de execução (R$ 3 mil em configuração e instalação) e ~12% de imposto da nota. Os números vivem só na `tabela-precos`. O agente NÃO deve copiar preço para outra skill nem dar desconto sem um sócio aprovar. Revisar a cada trimestre ou quando o custo fixo mudar.

**003 — Pós-entrega se chama consultoria e suporte, não garantia.** São 3 meses de consultoria e suporte gratuitos após a entrega. O Alligare Care começa no 4º mês e já vem previsto na proposta. O agente NÃO deve escrever "garantia" em texto para cliente. Revisar se o jurídico ou a contabilidade pedirem outro enquadramento.

**004 — Regra estrita de escopo.** Na obra só se executa o que está fechado no projeto. Qualquer extra, mesmo gratuito, passa por um sócio e é comunicado ao cliente ("feito X, custo zero"). Pedido fora do escopo ou problema de terceiros vira aditivo ou nova proposta. O agente NÃO deve criar subtarefa silenciosa no Asana para item fora do escopo. Ele cria tarefa marcada "Aditivo".

**005 — Um agente, uma biblioteca de skills, uma fonte de verdade.** O Hermes é o único agente sempre ligado. O Claude (Cowork) é a mesa de trabalho. As regras vivem no AlligareWiki (Git), e as memórias guardam só ponteiros. O agente NÃO deve gravar regra de negócio só na `MEMORY.md` ou na memória do Cowork. Revisar na semana 5.

Depois disso, os candidatos naturais são o 006 (profile financeiro isolado) e um registro sobre a governança 50/50 entre os sócios. A meta é de 5 a 30 registros por ano, não um por reunião.

### Quando usar cada ferramenta

| Ferramenta | Use quando | Não use quando |
|---|---|---|
| Grilling | Proposta de mansão, serviço novo (energia contínua, Alli Lab), contratação ou remuneração, parceria, mudança em decisão registrada | Orçamento simples, mensagem rotineira, relatório de obra. O próprio Matt pula o grilling quando "the diff is really small" ([vídeo, 1:08:03]) |
| Variantes | Títulos de anúncio (A/B com a Ember), mensagem delicada (cobrança de aditivo, atraso, recusa de extra), forma de apresentar a proposta ao vivo | Conteúdo técnico ou preço da proposta, que já tem as 3 linhas. Variar isso viola a regra de escopo |
| Handoff | Ao fechar uma sessão longa ou trocar de ferramenta (Cowork → Hermes): `handoffs/AAAA-MM-DD-tema.md` com o que foi decidido, o que falta, os arquivos e as 3 próximas ações | Tarefas que cabem numa sessão. No Hermes, prefira `/new` por obra ou assunto |
| Retro | Uma vez por mês, a partir da semana 5, sobre `correcoes.md` e as sessões exportadas | Toda semana. O custo em tokens não compensa nesse volume |

## Os riscos estão no custo, na desatualização e no hype

O primeiro risco é o **custo**. A Anthropic mediu que agentes gastam cerca de 4 vezes mais tokens que chat, e sistemas multiagente, cerca de 15 vezes. Também observou que "most coding tasks involve fewer truly parallelizable tasks than research" ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)). Para você, subagentes só se justificam em pesquisa paralela, como comparar três fornecedores de baterias. Conversas de semanas no WhatsApp sem `/new` encarecem e pioram as respostas, e o Matt diz que o histórico grande é "billed again" quando o cache expira ([vídeo, 42:17]). O segundo risco é a **documentação que envelhece e passa a enganar o agente**. Se o preço do dia ou o texto do Care mudar e o glossário não, o agente vai errar com confiança. Por isso cada arquivo leva um "Revisar em", e a revisão faz parte do retro. O terceiro risco são **duas fontes de verdade**: regra no Cowork, na `MEMORY.md` e no vault ao mesmo tempo. O registro 005 existe para isso. O quarto é o **seu tempo**. A documentação precisa nascer como subproduto do grilling: o agente escreve e você aprova. Se você for escrever do zero, não compensa. O quinto é a **privacidade**. Transcrições e handoffs têm endereço de mansão, sistema de alarme e finanças. Exporte com `hermes sessions export --redact` para uma pasta fora do Git sincronizado ([Hermes Sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions)). O sexto é o **conector do Asana**. O token do MCP não funciona na API REST, então o n8n precisa de credencial própria, e um usuário relatou histórico de alterações voltando como "unknown" ([Asana MCP](https://developers.asana.com/docs/mcp-tools-reference), [Fórum Asana](https://forum.asana.com/t/mcp-four-issues-found-while-integrating-asanas-v2-mcp-server/1155953)). O resumo das 7h deve ler tarefas e prazos, não o histórico.

Fica de fora: `wayfinder`, `to-spec`/`to-tickets` como sistema de tickets (o template do Asana já faz esse papel), `implement-spec` e subagentes AFK, TDD, code-review, divisão em PRs, a revisão por LLM do curador do Hermes (`consolidate`, de 50 a 100 chamadas por varredura, [Hermes Curator](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)), retro semanal, registro de decisão para toda decisão e qualquer obsessão com o número "150K". Fica de fora também a parte de hype do vídeo: 21 ou 25 mil linhas como prova de método, quando não há medida de retrabalho, defeitos nem custo, e o próprio Matt admite que a cerimônia "feels really off to a lot of people" e às vezes "onerous" ([vídeo, 25:44 e 37:05]).

## Conclusão

A leitura útil do vídeo é o inverso da manchete. O Matt não mostra que um agente escreve 21 mil linhas. Mostra que um agente só consegue isso quando quase não sobra decisão para ele tomar: "the more decisions you give it… the more likely it is to choose a bad one" ([vídeo, 45:30]). Na Alligare, as decisões que o agente não deveria tomar sozinho já existem, só que estão na sua cabeça e na do Anderson: três linhas, escopo estrito, "consultoria e suporte" em vez de "garantia". Escrever essas decisões uma vez, num lugar que o Claude e o Hermes leem, vale mais que qualquer skill de engenharia. É também o que permite tirar os orçamentos da sua mão sem perder o padrão.

O segundo ponto é que o retro só funciona com matéria-prima. O Matt tinha 12 comentários de review para analisar. Você terá as correções que faz nas propostas e nos relatórios, e só se elas forem anotadas em `correcoes.md` desde a semana 2. Sem esse hábito, o retro da semana 5 não tem o que revisar, e o ciclo que transforma erro repetido em checagem automática nunca começa.
