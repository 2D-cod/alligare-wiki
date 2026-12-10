# Factual — "6 níveis de Agent Skills" (série do Factual sobre o Claude)

- Fonte: vídeo enviado por Adleniel em 2026-11-29 (arquivo do WhatsApp, 16 min, português).
- Transcrição automática (STT, faster-whisper), sem revisão. "Cloud" = Claude; "Fable 5" e "Roblin" ouvidos por STT (nome a confirmar).

[00:00] Enquanto as redes se enchem de gente montando exércitos de 50 agentes de IA, um para cada tarefa,
[00:06] dois engenheiros da Anthropics subiram num palco e disseram o contrário.
[00:10] Barry Zang e Mahesh Murag, os criadores das Agent Skills.
[00:15] Logo no começo da palestra, nós paramos de construir agentes e começamos a construir skills.
[00:21] O argumento cabe numa comparação que você já conhece.
[00:24] O modelo é o processador, o agente é o sistema operacional
[00:28] e o valor de verdade está nos aplicativos, que são as skills.
[00:32] Ninguém compra um computador novo para cada programa, você instala o programa.
[00:37] Essa é a virada, um agente só e uma biblioteca de skills.
[00:42] Neste vídeo você vai ver os seis níveis para usar isso de verdade,
[00:46] do mais lento, escrever tudo à mão, até o mais contraintuitivo.
[00:50] Porque no último nível, o próprio criador do Cloud Code manda você fazer uma coisa estranha,
[00:55] desligar as suas skills e ver o que acontece.
[00:58] Tudo o que você vai ver tem a fonte na tela.
[01:01] E o resumo dos seis níveis está num guia gratuito, com promptes prontos na descrição.
[01:06] Primeiro, a ilusão.
[01:08] A promessa é sedutora.
[01:09] Um agente de vendas, um de marketing, um de finanças, um de atendimento.
[01:13] Uma equipe inteira sem salário.
[01:16] Na prática, cada agente é um sistema separado.
[01:19] Tem o seu prompt, as suas ferramentas, as suas regras.
[01:22] E cada um precisa de manutenção.
[01:24] Com 100 agentes, você não tem uma equipe.
[01:27] Tem 100 sistemas para consertar.
[01:29] E o que um aprende, o outro não sabe.
[01:31] A Anthropic também achava que cada área ia precisar do seu agente.
[01:35] Nas palavras de Barry Zang, a gente pensava que agentes de áreas diferentes seriam muito diferentes.
[01:41] Até que veio a frase que resume a palestra.
[01:44] O agente por baixo é, na verdade, mais universal do que a gente pensava.
[01:49] O exemplo é o Cloud Code.
[01:51] Naceu para programar, mas é um agente de uso geral.
[01:54] Leia arquivos, roda comandos, escreve código.
[01:57] E código, segundo eles, é a interface universal do mundo digital.
[02:01] O que falta ao agente não é inteligência.
[02:04] Barry resume assim.
[02:06] Os agentes são brilhantes, mas não têm experiência.
[02:09] Sabem tudo em geral e nada sobre o seu trabalho.
[02:12] É aqui que entra a Skill.
[02:14] E a definição oficial é quase decepcionante de tão simples.
[02:18] Uma Skill é uma pasta.
[02:20] Dentro dela, um arquivo chamado Skill.md com as instruções.
[02:25] E, se precisar, scripts, modelos e materiais de apoio.
[02:29] Agora, a parte que muda tudo.
[02:32] No começo do arquivo vem só dois campos obrigatórios.
[02:35] O nome e a descrição.
[02:37] Quando a gente começa a trabalhar, ele lê só isso de cada skill instalada.
[02:41] Um sem tokens por skill.
[02:43] O resto da pasta fica fechado.
[02:45] A descrição é o que o Cloud compara com o seu pedido para decidir se abre a pasta.
[02:50] Descrição vaga e a Skill nunca é chamada.
[02:53] O nome tem até 64 caracteres.
[02:56] A descrição até 1024.
[02:59] É o espaço que você tem para dizer quando aquela Skill deve entrar em ação.
[03:03] Por isso, você pode ter centenas de skills instaladas e o contexto continua leve.
[03:08] Só abre o que a tarefa pede.
[03:10] Empile tudo e a arquitetura aparece.
[03:12] Em baixo, o modelo.
[03:14] No meio, o agente.
[03:16] Com o prompt de sistema, o seu cloud.md e a memória.
[03:20] Em cima, as pastas de skills.
[03:22] Essa divisão em três camadas é a leitura do canal, juntando a palestra e a documentação.
[03:27] Mas a ideia central é deles.
[03:29] Um agente geral, uma biblioteca de skills.
[03:32] E tem um detalhe que tira isso do mundo da Anthropic.
[03:35] As skills foram lançadas em 16 de outubro de 2025.
[03:39] Em dezembro, o formato virou o padrão aberto.
[03:42] Segundo Anthropic, mais de 70 plataformas já adotaram.
[03:46] Entre elas, o chat gpt, o cursor, o GitHub Copilot e o VS Code.
[03:51] A vitrine oficial do padrão lista 46 produtos.
[03:55] Em outubro de 2026, a Anthropic doou o padrão para a Gentec AI Foundation, ligada à Linux Foundation.
[04:02] A skill que você escreve hoje não fica presa a uma empresa.
[04:06] É esse tipo de bastidor que separa quem brinca com o IA de quem constrói sistema.
[04:11] Se você ainda não segue o Factual, se inscreve.
[04:14] Os próximos vídeos vão fundo nessa arquitetura.
[04:16] Então, vamos aos níveis.
[04:18] Começando pelo nível zero, que é onde quase todo mundo para.
[04:22] Abrir um arquivo em branco e escrever a skill à mão.
[04:25] Funciona, mas é o jeito mais lento e o mais frágil.
[04:29] Você esquece casos, escreve a descrição do jeito errado e só descobre quando a skill não é chamada.
[04:35] Nível 1.
[04:36] Deixar uma skill, criar a skill.
[04:39] A própria Anthropic publica uma, chamada Skill Creator.
[04:43] Está no repositório oficial e vem como o plugin do Cloud Code.
[04:47] Ela começa entrevistando você.
[04:49] Os casos difíceis, o formato da entrada e da saída, o que conta como sucesso.
[04:54] Depois escreve o rascunho.
[04:56] E, desde março de 2026, ela também testa.
[05:00] Roda a tarefa com a skill e sem a skill.
[05:03] Compara e ajusta a descrição para a skill ser chamada na hora certa.
[05:07] Segundo Anthropic, esse ajuste melhorou o acionamento em 5 de 6 skills públicas.
[05:12] Um detalhe.
[05:13] A otimização automática da descrição só roda no Cloud Code.
[05:17] Por trás dela está o guia oficial de boas práticas.
[05:21] E a primeira regra é a mais ignorada.
[05:23] Concisão é fundamental.
[05:26] A janela de contexto é um bem público.
[05:28] O guia manda partir do princípio de que o Cloud já é muito inteligente.
[05:32] Você não explica o que é um PDF.
[05:34] Você explica o que só você sabe.
[05:37] Mais três regras.
[05:38] O skill.md fica abaixo de 500 linhas.
[05:42] A descrição vai em terceira pessoa.
[05:44] E os detalhes ficam em arquivos separados.
[05:46] Agora o nível 2.
[05:48] É o mais simples e no dia a dia o que mais rende.
[05:51] A própria documentação chama esse caminho de o processo mais eficaz.
[05:56] Você não começa pela skill, começa pela tarefa.
[05:59] Faz o trabalho uma vez, junto com o Cloud, numa conversa normal.
[06:04] E trata o Cloud como um estagiário no primeiro dia.
[06:07] Ele erra o formato, você corrige.
[06:09] Esquece uma etapa, você aponta.
[06:11] Usa o tom errado, você ajusta.
[06:14] Quando o resultado finalmente sai do jeito que você queria, você pede.
[06:18] Transforme isso numa skill.
[06:19] Nessa hora, a conversa inteira vira matéria-prima.
[06:23] As ferramentas usadas, a ordem das etapas
[06:26] e principalmente cada correção que você fez.
[06:29] O skill creator foi escrito para isso.
[06:32] Antes de perguntar qualquer coisa,
[06:34] ele procura no histórico as ferramentas,
[06:36] a sequência e as correções do usuário.
[06:39] A documentação vai além.
[06:41] Um Cloud ajuda a escrever a skill.
[06:44] Outro, numa sessão nova, usa a skill numa tarefa real.
[06:48] O que o segundo errar, o primeiro corrige.
[06:50] E o sinal para criar uma é simples.
[06:53] Segundo Anthropic.
[06:54] Se você digita o mesmo prompt de novo e de novo em conversas diferentes,
[06:59] está na hora de virar skill.
[07:01] Pensa no que você repete toda semana.
[07:03] O relatório de segunda, a resposta para cliente, a revisão do contrato.
[07:08] Cada um é uma skill esperando para nascer.
[07:11] É para isso que serve o guia gratuito deste vídeo.
[07:14] Ele tem os seis níveis resumidos
[07:16] e um prompt para você colar no Cloud
[07:18] e descobrir as suas três primeiras skills.
[07:21] O link está na descrição.
[07:23] E se este vídeo está valendo o seu tempo,
[07:25] deixe o like e se inscreve
[07:27] para não perder os próximos modelos gratuitos do canal.
[07:30] Nível 3.
[07:32] E se a tarefa nem acontece numa conversa?
[07:34] Se ela acontece clicando em sites, planilhas
[07:37] e sistemas que o Cloud não alcança.
[07:40] Para isso, existe um recurso chamado Record as skill.
[07:43] Desde julho de 2026, no co-work do Cloud para Mac,
[07:47] você grava a tela enquanto faz a tarefa,
[07:50] narrando em voz alta.
[07:51] A gravação vai até uns 10 minutos.
[07:54] O Cloud recebe a tela, os cliques,
[07:56] o que você digitou e a sua voz.
[07:59] E propõe a skill a partir do que observou.
[08:02] Narrar faz diferença.
[08:03] A Anthropic diz que a sua voz dá o contexto
[08:06] que a tela sozinha não mostra.
[08:08] Por que você clicou ali?
[08:10] O que estava conferindo?
[08:11] E se a gravação se parece com uma skill que você já tem,
[08:14] ele propõe mudanças nela em vez de criar outra.
[08:17] Os limites.
[08:19] Só no Mac e só no co-work.
[08:21] Não existe no chat, no Windows, no plano gratuito,
[08:24] nem no Enterprise.
[08:25] E o vídeo e o áudio não ficam guardados.
[08:28] E um cuidado que a própria Anthropic escreve.
[08:31] Não digite senhas nem segredos enquanto grava.
[08:34] Nível 4.
[08:35] Quebrar o mito de que skill é checklist.
[08:38] Uma skill é uma pasta.
[08:40] E uma pasta guarda muito mais do que passo a passo.
[08:43] Primeiro tipo.
[08:44] A skill que funciona como banco de dados.
[08:47] Anthropic diz que algumas skills guardam uma forma de memória.
[08:51] De um simples arquivo de registro até um banco SQLite.
[08:55] O exemplo dela é uma skill de resumo diário
[08:58] que mantém um arquivo com tudo que já escreveu.
[09:01] Da próxima vez, ela lê o histórico antes de escrever.
[09:04] Agora pensa na sua versão.
[09:06] A tabela de preços, o catálogo, o histórico de cada projeto.
[09:11] Dados de referência que o Claude consulta sem você colar nada.
[09:15] Segundo tipo.
[09:16] A skill de identidade visual.
[09:18] No repositório oficial, há várias.
[09:21] A Brand Guidelines aplica as cores e a tipografia da Anthropic em qualquer artefato.
[09:26] A Theme Factory traz 10 temas prontos com cores e fontes.
[09:31] E a Frontend Design orienta o Claude a fugir do visual genérico de interface.
[09:36] Troque a marca da Anthropic pela sua e todo o documento, slide ou página,
[09:41] sai com as suas cores e as suas fontes, sem você repetir nada.
[09:45] Terceiro tipo.
[09:46] O mais subestimado.
[09:48] A skill de uma linha.
[09:50] Ela não ensina processo nenhum.
[09:52] Ela só define um comportamento.
[09:54] O exemplo mais famoso é do Matt Polcock, educador de TypeScript.
[09:58] A skill se chama Grill Me.
[10:00] E a primeira versão, de fevereiro de 2026, tinha uma única linha.
[10:05] Em tradução do canal.
[10:06] Me entreviste sem piedade sobre cada aspecto deste plano,
[10:10] até a gente chegar a um entendimento comum.
[10:13] Só isso.
[10:14] Você descreve um plano, chama a skill
[10:16] e o Claude para de concordar com você e começa a perguntar.
[10:20] Cada decisão, uma por uma.
[10:22] O próprio autor escreveu que a skill viralizou.
[10:25] E o repositório de skills dele passa hoje de 300 mil estrelas no GitHub.
[10:30] Ao catalogar as skills que usa por dentro,
[10:32] a equipe do Claude Code encontrou nove categorias,
[10:35] de referência de biblioteca até manual de operação.
[10:39] Passo a passo é só uma delas.
[10:41] E a dica deles para qualquer tipo.
[10:43] A parte mais valiosa de uma skill é a sessão de armadilhas.
[10:47] O que costuma dar errado, escrito com todas as letras.
[10:51] Nível 5.
[10:52] Você não precisa criar tudo do zero.
[10:54] Existe uma loja aberta.
[10:56] E é aqui que mora o perigo.
[10:58] O repositório oficial de skills da Anthropic passa de 200 mil estrelas.
[11:04] O Claude Code já vem com o marketplace oficial de plugins.
[11:08] E o Claude ganhou um diretório que junta skills, conectores e plugins.
[11:13] Fora da Anthropic, Aversal criou skills.sh, um diretório e ranking de skills.
[11:20] Um comando, npx skills add, e a skill está instalada.
[11:24] Só que uma skill não é só texto, ela pode trazer scripts.
[11:28] E no Claude Code esses scripts têm o mesmo acesso à internet que qualquer programa do seu computador.
[11:34] Em fevereiro de 2026 a COIS Security auditou as 2.857 skills do Claude Hub.
[11:42] Uma loja de skills do agente OpenClaw.
[11:45] Achou 341 maliciosas.
[11:48] Duas semanas depois eram 824.
[11:52] O golpe era simples.
[11:53] Um pré-requisito falso pedia para colar um comando no terminal.
[11:57] O que ele instalava era um ladrão de senhas para Mac.
[12:00] A SNEAK analisou quase 4 mil skills do Claude Hub e do skills.sh.
[12:05] Segundo a empresa, 13,4% tinham pelo menos uma falha crítica.
[12:11] E 76 eram maliciosas de fato.
[12:14] O skills.sh passou a auditar as skills com 3 scanners.
[12:18] Gen, Socket e SNEAK.
[12:21] Mesmo assim a Trail of Bits conseguiu enganar os 3.
[12:24] A conclusão da Trail of Bits é dura.
[12:27] Nenhum scanner, nem análise por IA, detecta com segurança uma skill maliciosa.
[12:32] Trate repositório público como código não confiável.
[12:36] A regra da Anthropic é curta.
[12:38] Use skills só de fontes confiáveis.
[12:41] As que você mesmo criou ou que vieram da Anthropic.
[12:44] E revise antes, mesmo a que um colega mandou.
[12:47] Na leitura do canal, o fluxo seguro tem 3 passos.
[12:51] Primeiro a fonte.
[12:52] Segundo a leitura.
[12:54] Peça ao Claude para abrir o skill.md e cada script e explicar o que eles fazem.
[12:59] Terceiro, adaptar.
[13:01] Em vez de instalar a skill do outro, peça ao Claude para escrever a sua versão,
[13:06] só com o que você entendeu.
[13:07] A leitura da IA é um filtro, não uma garantia.
[13:11] E agora o nível 6.
[13:13] O mais estranho de todos.
[13:14] Existe um meme famoso, a curva de sino.
[13:17] Na ponta esquerda, o iniciante.
[13:19] No meio, o intermediário.
[13:21] Na ponta direita, o especialista.
[13:24] E as duas pontas chegam à mesma resposta.
[13:27] Com skills, o iniciante pede o que quer em português simples.
[13:31] O intermediário empilha regras.
[13:33] Dezenas de skills, avisos em maiúsculas.
[13:36] Nunca isso, sempre aquilo.
[13:38] E o especialista volta para o simples.
[13:41] Não por preguiça.
[13:42] Porque descobriu que as regras escritas para o modelo antigo estão atrapalhando o modelo novo.
[13:47] Boris Cherney, o criador do Claude Code, tem um nome para isso.
[13:51] Roblin.
[13:52] É quando o modelo sabe fazer uma coisa e o produto entra no caminho.
[13:56] Segundo ele, boa parte do prompt de sistema do Claude Code
[14:00] corrigia comportamentos que os modelos novos já deveriam saber.
[14:04] Então eles testaram.
[14:06] Em julho de 2026, para geração Cloud 5,
[14:09] a Anthropic cortou mais de 80% do prompt de sistema do Claude Code.
[14:14] E, segundo a empresa, sem perda mensurável nas avaliações de código dela.
[14:19] A maior parte daquelas instruções já não fazia falta.
[14:22] O mais importante vem na frase seguinte.
[14:25] O excesso não estava só no prompt deles.
[14:28] Estava também nos arquivos cloud.md e nas skills.
[14:32] A documentação do Fable 5 diz isso com todas as letras.
[14:35] Skills feitas para modelos anteriores costumam ser prescritivas demais
[14:40] e podem piorar o resultado.
[14:42] E o guia do Fable 5.2 avisa.
[14:45] O modelo leva ao pé da letra qualquer instrução com a palavra nunca.
[14:49] A recomendação é apagar as cautelas cujo motivo já não existe.
[14:53] O conselho do Boris numa palestra no YC.
[14:56] Apague as suas skills, apague os seus hooks e veja o que o modelo faz.
[15:01] Pode te surpreender.
[15:02] Mas repara, é um experimento, não uma faxina.
[15:06] A receita dele é tirar tudo e trazer de volta só o que fizer falta.
[15:10] E dá para testar sem apagar nada.
[15:13] No Cloud Code, o menu barra skills desliga uma skill com a barra de espaço.
[15:18] Você roda a mesma tarefa numa sessão nova e compara.
[15:21] Se o resultado sem a skill sair igual ou melhor, a skill virou peso.
[15:26] Se piorar, ela volta.
[15:27] E o comando barra doctor ajuda a enxugar skills e cloud.md.
[15:32] Segundo Boris, na parede da equipe há uma cópia emoldurada de um ensaio chamado
[15:38] A lição amarga.
[15:39] A tese.
[15:40] No longo prazo, o modelo geral vence o atalho feito à mão.
[15:44] É a mesma lição do começo do vídeo.
[15:46] Um agente só, cada vez mais capaz.
[15:49] E skills que precisam ser revistas a cada modelo novo, para ajudar em vez de travar.
[15:55] Então eu te pergunto e quero ler nos comentários.
[15:58] Quantas instruções velhas no seu fluxo hoje estão travando a IA em vez de ajudar?
[16:04] Este vídeo faz parte da série do Factual sobre o Cloud.
[16:07] Se você quer construir sistemas que sobrevivem ao próximo modelo, se inscreve agora.
[16:13] E se o seu cloud.md ainda é uma lista de proibições, o próximo passo está na tela.
[16:19] O vídeo em que o Cloud Code vira um estúdio de vídeos a partir de um único arquivo.
[16:24] O guia dos 6 níveis está na descrição.
[16:27] Te vejo no próximo.
