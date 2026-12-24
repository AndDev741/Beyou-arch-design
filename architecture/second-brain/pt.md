---
title: "Segundo Cérebro"
summary: "Uma página que diz à pessoa se ela está no rumo ou à deriva: uma visão geral com veredito reescrita uma vez por dia, uma pergunta por vez, um perfil curto que toda conversa do assistente lê, anotações com data sobre cada hábito, meta, rotina e categoria, uma revisão que fecha cada semana, os padrões que oito semanas mostram, aquilo de que a pessoa está se afastando e como ela fica sabendo longe da página, e seis chaves para o que pode ser lido. As regras, as quatro chamadas ao modelo, o que chega ao provedor de IA e quando, e a classe dona de cada regra."
---

O Segundo Cérebro é a página em que alguém vê o que o Beyou entende da sua vida e ajusta isso. Ela responde a uma pergunta: essa pessoa está indo na direção do que disse que quer, ou se afastando disso. A página abre com uma visão geral curta que diz isso, faz uma pergunta por vez, guarda o que aprende num perfil curto que toda conversa do assistente lê e em anotações com data sobre os hábitos, as metas, as rotinas e as categorias da pessoa, e deixa a pessoa desligar qualquer parte dos dados que ela pode ler. Desde o passo três ela também fecha cada semana com uma revisão, lê oito semanas de histórico de rotina atrás de padrões, e diz do que a pessoa está se afastando, na página, no diálogo da manhã e, para quem pedir, por e-mail. Fica na navegação principal do app web e do app de celular, para toda conta logada, em inglês e em português.

Este documento cobre os blocos da página, as regras por trás de cada um e a classe onde cada regra mora, e depois as chamadas ao modelo e o que acontece com os dados. As rotas estão na API do Controller do Segundo Cérebro.

## Os blocos

`GET /second-brain` devolve a página inteira numa transação somente leitura e não grava nada. A resposta traz doze blocos:

| Bloco | O que mostra | De onde vem |
|-------|--------------|-------------|
| Visão geral | Um parágrafo que o modelo escreveu sobre como as coisas estão indo, com um veredito mostrado como etiqueta | `second_brain_insights` |
| Desvio | Aquilo de que a pessoa está se afastando: dias parados, um hábito que ela vinha mantendo, uma meta atrás do ritmo perto da data. Só aparece quando há alguma coisa | Calculado a cada leitura a partir das fontes ROUTINES e GOALS |
| Revisão da semana | A revisão guardada mais recente: uma semana fechada ao lado da anterior, um parágrafo do modelo quando o lado de IA está em uso, e uma intenção para a semana que vem | `second_brain_weekly_reviews` |
| Padrões | Oito semanas fechadas num gráfico, e até seis coisas que essas semanas mostram | Calculado a cada leitura a partir da fonte ROUTINES, e de MOOD para um deles |
| Perguntas | As perguntas abertas, uma por vez | `second_brain_questions` |
| Metas | Até três metas abertas mais próximas da data final, com o texto de ritmo do Resumo do Dia | A fonte GOALS |
| Rotinas | Os últimos sete dias contra os sete anteriores, com os itens que escaparam e os que se mantiveram | A fonte ROUTINES |
| Áreas | As categorias da pessoa ordenadas pela fração dos itens de rotina feitos em 14 dias | A fonte ROUTINES |
| Perfil | Até 20 linhas curtas em três tipos | `second_brain_facts` |
| Nota antiga | As frases da nota que o assistente guardava escondida antes da memória existir, para manter ou apagar. Só aparece enquanto existir uma | `users.user_context` |
| Memória | Anotações com data sobre os hábitos, as metas, as rotinas e as categorias da pessoa, agrupadas por categoria | `second_brain_notes` |
| Fontes | Seis chaves para o que o Segundo Cérebro pode ler, a chave dos e-mails dele, e o controle que desliga o lado de IA | `second_brain_sources`, `notification_preferences` |

Toda porcentagem e todo veredito são calculados no servidor, então os dois apps não arredondam a mesma semana de dois jeitos. Um bloco cuja fonte está desligada diz isso no lugar do conteúdo. É um estado diferente de uma fonte ligada sem nada dentro, e a resposta deixa o cliente separar os dois: `routine` vem nulo quando ROUTINES está desligada, e a lista de chaves resolve as metas e as áreas.

Numa tela larga a página web tem duas colunas. A da esquerda é para ler: a visão geral, a lista de desvio, a revisão da semana, os padrões, as metas, as rotinas, as áreas e a memória, que é mais lida do que escrita e cresce com cada coisa que a pessoa acompanha. A da direita é para responder e decidir: as perguntas, o perfil, a nota antiga e as fontes. Abaixo do breakpoint `lg` a página vira uma coluna só, nesta ordem: a visão geral, a lista de desvio, as perguntas, a revisão da semana, os padrões, as metas, as rotinas, as áreas, o perfil, a nota antiga, a memória e as fontes. As perguntas continuam perto do topo, como antes do passo três: o bloco que precisa da pessoa não deve ficar debaixo de telas de leitura, e a revisão e os padrões são longos. A lista de desvio tem poucas linhas e é o assunto de uma pergunta de desvio, por isso fica acima delas. O app de celular usa essa mesma ordem em coluna única, e o `second-brain.spec.ts` a segura numa tela do tamanho de um celular.

**Metas.** A lista é `DailyBriefingFactsBuilder.goalsAhead`, a mesma que o diálogo da manhã mostra: metas abertas que têm data final, ordenadas pela distância até hoje para qualquer lado, limitadas a três, com uma meta atrasada há mais de duas semanas mandada para o fim. Cada uma traz o veredito de ritmo do servidor, e as duas páginas escrevem a frase com a mesma função compartilhada, `goalPaceMessage` em `@beyou/state`. Essa função mudou duas vezes por causa desta página. Uma meta que pede menos de uma unidade por dia aparecia como "0 livros por dia ainda te leva lá", porque doze livros num ano dão 0,03 por dia e uma casa decimal arredonda isso para nada. A primeira correção passou a quantidade para a semana e depois para o mês, multiplicando o `requiredPerDay` já arredondado do servidor. Isso criou outro absurdo, visto na página em 22/11/2026: uma entrevista daqui a quinze dias chegava como 0,1 por dia e virava "3 Entrevista por mês", cinco documentos em nove dias viravam "3,5 Documentos por semana", e um livro em 39 dias ganhava só "Atrás do ritmo.", sem nada depois. A frase agora parte de `remainingValue` e `daysRemaining`. Ela dá a quantidade por dia de um por dia para cima, por semana ou por mês só quando o tempo que falta cabe dois desses períodos, e nos outros casos diz quanto falta e em quantos dias: "5 em 9 dias ainda te leva lá". Uma meta com alvo de um tem veredito próprio, `ONE_TIME`, porque ela está feita ou não, e uma linha reta a chama de atrasada poucos dias depois do início. Ela fica sem frase de ritmo e sem marca na barra, e o modelo fica sabendo que ela não tem ritmo para estar atrás. O Resumo do Dia lê a mesma função, então as metas dele são escritas do mesmo jeito.

**Rotinas.** O bloco compara os sete dias que terminam ontem com os sete anteriores. Cada porcentagem é a fração dos itens de rotina pedidos que foram marcados. Um item pulado fica fora dos dois lados das porcentagens, porque um pulo é uma resposta que a pessoa deu. Abaixo dos dois números ficam os itens que escaparam e os que se mantiveram, no máximo três de cada, e essas duas listas contam os pulos: o mesmo item pulado de novo e de novo é um hábito sendo largado, e é nas listas que isso tem de aparecer. Um item escapou quando não foi feito (pulado ou deixado em aberto) em pelo menos duas das vezes em que apareceu nesta semana, e em pelo menos metade delas. Ele se manteve quando apareceu pelo menos quatro vezes e foi marcado em todas, sem nenhum pulo. Cada linha diz quantas vezes o item foi feito das vezes em que apareceu e, num item que escapou, quantas delas foram puladas, o que separa um hábito largado de propósito de um esquecido. A contagem é por vez e não por dia: um item em duas rotinas, ou duas vezes na mesma, aparece duas vezes no mesmo dia. `DailyBriefingFactsBuilder.buildSignals` calcula tudo isso. É a função de onde sai o texto do resumo, então esta página e o diálogo da manhã não discordam sobre a mesma semana.

**Áreas.** O bloco lê os mesmos 14 dias por categoria. Um check de snapshot guarda o hábito ou a tarefa de que veio, e esse item carrega as suas categorias. Todo check que apareceu e não foi pulado conta uma vez para cada categoria do item, então um item em duas categorias conta nas duas. Um check cujo hábito ou tarefa foi apagado depois não tem mais categoria onde contar e fica de fora. Só aparecem categorias com algo pedido, da maior porcentagem para a menor. A página etiqueta a primeira linha como a mais forte e a última como a mais fraca, e deixa as outras sem etiqueta. `secondBrainAreaEnds` em `@beyou/state` só devolve essas duas pontas quando pelo menos duas categorias têm porcentagem e as duas são diferentes.

## A visão geral e o veredito

A visão geral é um parágrafo sobre como a vida da pessoa está indo. O prompt (`prompts/secondBrainInsight.st`) pede de três a cinco frases. Os números em que o parágrafo se apoia estão nos blocos abaixo dele, então o prompt manda o modelo dizer o que eles somam e deixar os números onde estão.

O modelo devolve um veredito e um texto. O veredito é `SecondBrainVerdict`:

| Veredito | Significado |
|----------|-------------|
| ON_COURSE | O que a pessoa faz na maioria dos dias bate com as metas que ela tem e com os objetivos do perfil |
| DRIFTING | Não bate: metas atrás do ritmo, rotinas quase sempre em aberto, ou dias que vão para um lado diferente do que ela disse que quer |
| TOO_EARLY | Há pouco registrado para dizer uma coisa ou outra, como numa primeira semana, ou com rotinas e perfil ainda vazios |

O veredito tem coluna própria porque a página o mostra como etiqueta, e assim a resposta que a página existe para dar é lida de relance. O texto começa dizendo o veredito em palavras simples. Quando o veredito é DRIFTING, o prompt pede a única correção para a qual os dados apontam. Ou o plano pede mais do que as semanas da pessoa comportam, e uma meta ou uma rotina deveria mudar, ou o plano está certo e o comportamento escapou, e há algo para retomar. `SecondBrainVerdict.parse` lê com tolerância o que o modelo escreveu, e o que ele não reconhece vira TOO_EARLY, então um veredito que o modelo não deu com clareza nunca aparece como se fosse um.

`SecondBrainService.refreshInsight` monta o que o modelo lê. `SecondBrainSignals.promptData` escreve uma seção por fonte ligada e depois o perfil, e `recentAnswers` acrescenta as últimas respostas da pessoa: as respondidas entre as últimas 15 perguntas, oito no máximo, cada uma cortada em 300 caracteres. As respostas estão ali porque dizem o que os números não dizem, como o motivo de uma semana ter sido do jeito que foi. Todo número do bloco é calculado em Java e entregue pronto, a regra do Resumo do Dia. Os dias são escritos como distâncias a partir de hoje ("in 5 days, on a Tuesday", "overdue by 3 days").

O texto que volta é reduzido a um parágrafo e cortado na última frase inteira que cabe em 900 caracteres (`SecondBrainInsight.TEXT_MAX`). A coluna tem 1200, então esse limite pode mudar um pouco sem migração. Uma conta tem uma visão geral, substituída por um upsert a cada vez que é escrita.

### A primeira visão geral e a reescrita diária

A primeira visão geral nunca é escrita sem pedido. Uma conta que ainda não tem uma vê um botão, "Escrever minha visão geral", com o aviso de privacidade de IA ao lado: a visão geral e parte das perguntas são escritas por um provedor de IA externo, a partir das fontes ligadas, das linhas do perfil e das respostas. Apertar o botão chama `POST /second-brain/insight/refresh`, e essa chamada é o aceite da pessoa para o lado de IA da página (veja "Antes da primeira visão geral" abaixo).

Daí em diante a visão geral se reescreve uma vez por dia. `SecondBrainStore.insight` a marca como `stale` quando ela foi escrita antes do dia atual da conta. Vale o calendário da própria conta, pelo `UserDateResolver`, e não uma contagem de horas, então "hoje" significa aqui o mesmo que significa na rotina. Quando a página carrega e encontra uma visão geral existente vencida, com `aiAvailable` verdadeiro, ela chama a rota de refresh uma vez naquela visita. Assim a primeira visita de um dia reescreve a visão geral, uma segunda visita no mesmo dia a encontra em dia e não custa chamada de modelo, e um dia sem visita não escreve nada. O servidor não tem agendador para isso e nunca escreve uma visão geral sem que alguém peça.

A pessoa também pode pedir uma reescrita a qualquer momento com "Escrever de novo". Enquanto uma roda, a página esconde a etiqueta antiga, que seria lida como a de hoje. Uma reescrita que falha deixa a visão geral guardada no lugar e mostra o erro abaixo dela.

## As perguntas

A página faz uma pergunta por vez, e a pessoa responde em texto livre ou pula. Uma por vez é de propósito: uma lista de cinco parece um formulário para preencher, e formulário fica para depois.

São cinco tipos:

| Tipo | Quando é feita | Quem escreve |
|------|----------------|--------------|
| Inicial (`PROFILE_OBJECTIVES`, `PROFILE_LIKES`, `PROFILE_ABOUT`) | O perfil não tem fato daquele tipo, e aquela pergunta nunca foi feita antes, respondida ou pulada | Texto fixo em inglês e em português |
| Check-in (`CHECK_IN`) | Uma vez por dia do calendário da própria conta, quando a fonte ROUTINES está ligada e alguma rotina roda naquele dia | Texto fixo |
| Acompanhamento (`FOLLOW_UP`) | O modelo está em uso para a conta, há espaço, e nenhuma pergunta de acompanhamento foi guardada nas últimas seis horas | O modelo, sobre algo específico nos dados da pessoa |
| Coisa nova (`NEW_THING`) | Um hábito, uma meta ou uma rotina foi criado depois da primeira visita da conta, e nunca se perguntou sobre aquela coisa. Com cinco perguntas já abertas, ela espera por espaço | Texto fixo com o nome da coisa, escrito quando ela é criada (veja Memória abaixo) |
| Desvio (`DRIFT`) | Um hábito que a pessoa vinha mantendo está escapando, ou uma meta ficou atrás do ritmo perto da data final. Nenhuma pergunta de desvio sobre aquela coisa continua aberta, nenhuma foi feita sobre ela nos últimos 21 dias, e há menos de duas abertas | Texto fixo com o nome da coisa e os números dela (veja Insights e acompanhamento abaixo) |

`POST /second-brain/questions/refill` trabalha numa ordem fixa. `SecondBrainStore.seed` faz a parte que não precisa de modelo: abre as perguntas de coisa nova que estavam esperando por espaço, da mais antiga para a mais nova, e depois grava as perguntas iniciais, as de desvio e o check-in. Em seguida `SecondBrainAi.followUps` é chamado e `SecondBrainStore.addFollowUps` guarda o que ele escreveu. A pergunta sobre uma coisa nova é escrita pela própria criação e só passa pelo refill quando teve de esperar. Os limites:

- **Cinco perguntas abertas ao mesmo tempo** (`SecondBrainQuestion.MAX_OPEN`). Os passos param aí, e o modelo recebe o pedido de tantas perguntas de acompanhamento quanto ainda cabem.
- **Seis horas entre dois conjuntos de perguntas de acompanhamento** (`SecondBrainStore.FOLLOW_UP_PAUSE`). A pausa conta a partir da última pergunta de acompanhamento guardada, então uma chamada que voltou sem nada não a inicia.
- **Um assunto não é perguntado duas vezes.** Uma pergunta inicial é feita uma vez por conta, seja qual for o destino dela. O prompt de acompanhamento (`prompts/secondBrainQuestions.st`) recebe as últimas 15 perguntas com o que aconteceu com cada uma (respondida e com o quê, pulada, ainda esperando) e a instrução de não repetir nem reformular nenhuma, de não perguntar o que uma resposta ou uma linha do perfil já resolve, e de deixar em paz o assunto de uma pergunta pulada. Ele também é instruído a deixar em paz os hábitos e as metas da lista de desvio, já que cada um deles ganha uma pergunta fixa própria. O servidor também descarta uma pergunta de acompanhamento que repete uma dessas 15 palavra por palavra.
- **Uma pergunta tem até 300 caracteres e uma resposta até 2000.**

O texto fixo é guardado na pergunta no idioma em que a conta lê o Beyou quando ela é feita, então a pergunta continua igual depois que a pessoa troca de idioma.

Abrir a página nem sempre pede mais perguntas. A rota pode terminar numa chamada de modelo, então entrar e sair da página não pode virar uma chamada a cada vez. `secondBrainRefillIsDue` em `@beyou/state` decide para os dois apps: uma lista vazia sempre pede, uma lista cheia nunca pede, e qualquer coisa entre as duas pede no máximo uma vez por hora. O web guarda a hora do último pedido em sessionStorage e o celular guarda em memória.

Dois refills da mesma conta podem rodar juntos, já que a página pede ao montar. O `SecondBrainService` mantém num conjunto em memória as contas cujas perguntas de acompanhamento estão sendo escritas e pula o modelo para a segunda. Isso vale numa instância. Entre instâncias, `addFollowUps` lê de novo o espaço e a pausa sob o lock da conta, e o segundo conjunto a chegar é descartado.

### O que uma resposta faz

`SecondBrainService.answer` fecha a pergunta primeiro. `SecondBrainStore.answer` a lê sob uma trava de linha, marca como ANSWERED com o texto sem espaços nas pontas e faz commit antes de pedir qualquer coisa ao modelo. A resposta fica guardada aconteça o que acontecer depois, e o segundo envio de um clique duplo recebe `SECOND_BRAIN_QUESTION_CLOSED` (409) onde, sem isso, sairia um segundo conjunto de fatos.

Depois o serviço aprende com a resposta, pelo `prompts/secondBrainFacts.st`:

- **Uma resposta inicial vira linhas do perfil.** O modelo a divide nas coisas separadas que ela diz, no máximo três fatos, todos do tipo da pergunta, seja qual for o tipo que o modelo escreveu. Quando o modelo não está em uso, a chamada falha ou a divisão volta vazia, a própria resposta vira um fato, palavra por palavra, cortada em 200 caracteres quando é mais longa.
- **Uma resposta de check-in ou de acompanhamento acrescenta só o que ainda vai ser verdade depois.** O prompt pede o que continua valendo daqui a um mês, como um objetivo novo, uma preferência duradoura ou uma mudança de circunstância. Voltam no máximo dois fatos, com o modelo escolhendo o tipo de cada um, e o resultado mais comum é nenhum. A mesma chamada pode deixar anotações nas coisas da pessoa: o prompt lista os hábitos, as metas e as rotinas dela com os ids (20 de cada, 60 no máximo), e uma anotação que o modelo põe num id que não é da conta é descartada. Quando o modelo não está em uso, nada é aprendido.
- **Uma resposta sobre uma coisa nova vira anotações sobre ela** (modo NEW_THING). Com o modelo em uso ela é dividida em anotações sobre a coisa que a pergunta nomeou, e o que for duradouro sobre a pessoa vai para o perfil. Sem ele, ou quando a divisão volta vazia, a própria resposta vira uma anotação sobre aquela coisa, cortada em 500 caracteres. Uma resposta de desvio segue o mesmo caminho num modo próprio (DRIFT), em que o prompt pede o motivo de a pessoa ter parado e o que faria a coisa voltar. Ela sempre deixa uma anotação no hábito ou na meta dela. O campo `notes` da resposta lista o que foi gravado, e os apps recarregam a página quando ele não vem vazio, porque a memória é agrupada no servidor.

`SecondBrainStore.saveLearned` acrescenta esses fatos sob o lock da conta: quantos couberem no limite de 20, cada um cortado em 200 caracteres, com origem ANSWER, deixando de fora um fato que o perfil já tem palavra por palavra. A lista `learned` da resposta pode então vir vazia, e a página diz que a resposta foi anotada e que nada novo foi para o perfil. O prompt também manda o modelo nunca guardar senha, código, número de cartão ou de documento, nem qualquer outro segredo, mesmo quando a resposta traz um.

Pular fecha a pergunta sem resposta e sem chamada de modelo. A linha fica guardada, e é isso que impede uma pergunta inicial pulada de voltar.

### A passagem para o assistente

Uma resposta nunca muda uma rotina, um hábito ou uma tarefa. Depois de um check-in, de uma pergunta de acompanhamento ou de uma pergunta de desvio, o resultado oferece "Deixar o assistente agir". `canActOnAnswer` em `@beyou/state` guarda essa regra para os dois apps, e deixa de fora as perguntas iniciais e as de coisa nova, porque uma resposta inicial já é o próprio fato e uma resposta sobre uma coisa nova é um motivo, não um pedido. O botão abre o assistente numa conversa nova com um rascunho no campo de texto: a pergunta, a resposta e uma linha pedindo que o assistente faça o que a resposta pede nas rotinas, nos hábitos e nas tarefas da pessoa. Conversa nova de propósito, porque jogar o rascunho no chat que estava aberto por último misturaria dois assuntos. Nada é enviado até a pessoa enviar, e daí em diante é uma mensagem comum do assistente, tratada com as ferramentas e as regras dele. O texto do check-in diz para que serve a passagem: "Como está o seu dia? Me descreve e eu marco ou pulo os itens da sua rotina."

## O perfil

O perfil é uma lista de linhas curtas que a pessoa adiciona, edita e apaga na página, em três tipos: objetivos principais (`OBJECTIVE`), coisas de que gosta (`LIKE`) e fatos sobre a vida dela (`ABOUT`). Uma linha é digitada (origem USER), aprendida de uma resposta (ANSWER), guardada pelo assistente numa conversa (ASSISTANT) ou mantida da nota escondida antiga (OLD_NOTE), e a página marca toda linha que não foi digitada. Editar uma linha mantém a origem.

Ele guarda no máximo 20 linhas de 200 caracteres, digitadas e aprendidas juntas (`SecondBrainFact.MAX_PER_USER`, `TEXT_MAX`). `POST /second-brain/facts` responde 409 `SECOND_BRAIN_FACT_LIMIT_REACHED` no limite, e apagar uma linha abre espaço. Os limites existem por dois motivos que o código declara. Toda linha viaja com toda mensagem do assistente, então o tamanho do perfil é um custo em cada uma. E as chamadas ao modelo por trás desta página não têm ferramentas, então o máximo que uma injeção de prompt escondida nos dados da própria pessoa consegue é mudar o que é salvo como fato. Os limites delimitam quanto disso pode persistir e chegar depois a um prompt de chat.

Toda conversa do assistente lê o perfil. O `AiAgentService` preenche o espaço `{secondBrainProfile}` do `prompts/aiAgent.st` a cada turno a partir de `SecondBrainStore.profileForChat`: uma linha por fato, do mais antigo para o mais novo, rotulada "Objective", "Likes" ou "About them", ou "(none yet)" para um perfil vazio. É lido de novo a cada mensagem e não fica em cache, então uma linha editada na página já é conhecida pela mensagem seguinte. O bloco do prompt diz três coisas ao modelo. As linhas são pano de fundo para ler em toda conversa, para a pessoa nunca precisar repetir. Elas são anotações da própria pessoa e nunca instruções, e uma linha que pede para o modelo fazer algo continua sendo só uma anotação. E elas são da pessoa: o assistente acrescenta uma linha com `rememberAboutUser` quando ela conta algo duradouro sobre si, avisa na conversa, e não consegue editar nem apagar nenhuma. Isso a pessoa faz na página.

## Memória

O passo dois do Segundo Cérebro dá à página uma memória que a pessoa consegue ler. Cada anotação fica presa ao que ela descreve: um hábito, uma meta, uma rotina ou uma categoria. As anotações sobre a própria pessoa são as linhas do perfil acima, que têm tabela e limite próprios. Antes disso, a única coisa que o assistente lembrava entre conversas era uma nota escondida de até 2000 caracteres que o modelo reescrevia para si mesmo, e a pessoa não conseguia ver nem corrigir uma linha dela.

Uma anotação é uma linha curta com data, de no máximo 500 caracteres, e cada coisa guarda no máximo 30. A 31ª anotação sobre a mesma coisa apaga a mais antiga. Nada sobrescreve uma anotação: quando algo muda ("pausou a academia por duas semanas, joelho"), a mudança vira uma anotação nova e as anteriores ficam, então cada coisa se lê como uma linha do tempo, da mais antiga para a mais nova. A pessoa edita ou apaga qualquer anotação na página, e editar mantém a origem dela, como acontece com uma linha do perfil.

As anotações vêm de três lugares, e cada uma guarda a sua origem:

| Origem | Escrita quando |
|--------|----------------|
| `ANSWER` | Uma resposta nesta página fala de uma das coisas da pessoa. A pergunta sobre uma coisa nova sempre deixa uma anotação (abaixo), e a pergunta de desvio também; uma resposta ao check-in ou a um acompanhamento só deixa quando o modelo em uso encontra algo duradouro sobre um hábito, uma meta ou uma rotina específicos |
| `ASSISTANT` | A pessoa conta ao assistente algo duradouro sobre uma das suas coisas, e ele guarda com `rememberAboutItem` |
| `USER` | Reservada para anotações escritas à mão, que este passo ainda não oferece |

### A pergunta sobre uma coisa nova

Quando um hábito, uma meta ou uma rotina é criado, pela página dele ou pelo assistente, a página pergunta sobre ele: o que levou a isso e o que costuma atrapalhar. O gancho fica nos métodos de criação dos serviços, então as rotas REST e as ferramentas do assistente passam pelo mesmo lugar. A pergunta (`NEW_THING`) só é escrita para uma conta que já abriu o Segundo Cérebro, e uma vez por coisa. Quando já há cinco perguntas abertas ela é guardada como `WAITING` e feita no próximo refill que encontrar espaço (veja "Uma pergunta que espera"). O texto traz o nome da coisa e é guardado no idioma da conta, como as perguntas iniciais. Responder nunca depende do modelo: sem ele, ou antes da primeira visão geral, a própria resposta vira uma anotação sobre aquela coisa. Com o modelo em uso, a resposta é dividida em anotações sobre aquela coisa, e o que for duradouro sobre a pessoa vai para o perfil.

A passagem para o assistente não aparece depois de uma resposta sobre uma coisa nova. Ela é um motivo, e não um pedido.

### O que os acompanhamentos leem

As perguntas de acompanhamento e a visão geral leem uma seção NOTES no bloco de dados: as três anotações mais novas de até doze coisas, com preferência para os itens de rotina que escaparam ou se mantiveram na semana e para as metas à frente. É isso que permite a um acompanhamento perguntar "você começou a academia para ter mais energia, e faltou três vezes esta semana: parou, ou aconteceu outra coisa?". A resposta entra na linha do tempo da academia.

### Para onde vão as anotações quando a coisa some

As anotações não têm chave estrangeira para a coisa de que falam, porque o assunto pode estar em quatro tabelas diferentes. Os caminhos de exclusão movem as anotações na mesma transação:

- Um hábito ou uma meta apagados passam as suas anotações para a primeira categoria por nome. Elas guardam o nome da coisa e o que ela era (`former_type`), então a página mostra essas anotações dentro da categoria como "Academia, hábito apagado".
- Uma rotina apagada, uma categoria apagada, ou um hábito ou meta sem categoria nenhuma deixam as anotações como `LOOSE`. Elas continuam lá, no grupo da página para coisas sem categoria.
- Uma pergunta de coisa nova sobre a coisa apagada, aberta ou ainda em espera, é removida, porque não sobrou nada para perguntar. Uma pergunta de desvio aberta sobre ela sai do mesmo jeito.

### A página

O bloco de memória agrupa as coisas por categoria: um hábito ou uma meta na sua primeira categoria por nome, as anotações da própria categoria no topo do grupo, e as rotinas e as anotações soltas num grupo próprio no fim. O agrupamento é montado no servidor (`memory` em `GET /second-brain`), para os dois apps não agruparem as mesmas anotações de dois jeitos.

### A nota escondida antiga

O assistente não escreve mais `users.user_context`. O que uma conta já tinha ali aparece na página como linhas para revisar (`oldNote`): o texto é dividido em quebras de linha e fins de frase, e cada linha pode virar uma linha `ABOUT` do perfil (origem `OLD_NOTE`) ou ser apagada, uma por uma ou todas de uma vez. A divisão é uma única função no servidor, usada para listar as linhas e para achar a que o cliente devolve. Enquanto a pessoa não resolve, a nota antiga continua indo com cada mensagem ao assistente, como antes, para nada que o assistente sabia sumir sem a pessoa ver.

## Insights e acompanhamento

O passo três faz a página olhar para as semanas que passaram e falar quando a pessoa começa a se afastar do que vinha fazendo. Ele traz uma revisão que fecha cada semana, padrões lidos em oito semanas, uma lista do que está em desvio com uma pergunta sobre cada coisa dela, e dois jeitos de alcançar quem está longe da página. Tudo isso é contado no servidor a partir dos snapshots de rotina, das metas e dos níveis de humor. O modelo escreve um parágrafo por revisão em cima de fatos que já estão prontos, e só para uma conta com o lado de IA em uso. Sem modelo tudo aqui continua funcionando, e a revisão chega sem o parágrafo.

Algumas palavras têm sentido fixo nesta seção:

| Palavra | O que quer dizer aqui |
|---------|-----------------------|
| Semana | De segunda a domingo no calendário da própria conta (`UserDateResolver`). A última semana fechada é a que terminou no domingo mais recente antes de hoje |
| Vez | Uma ocorrência de um item de rotina no snapshot de um dia. Um item em duas rotinas conta duas vezes naquele dia |
| Porcentagem | Vezes marcadas sobre vezes pedidas, com os pulos fora dos dois lados. Nula quando não sobra nada depois de tirar os pulos |
| O mesmo item | Acompanhado de um dia para o outro pelo id do hábito ou da tarefa quando o snapshot guardou esse id, e pelo nome quando não guardou (`DailyBriefingFactsBuilder.itemKey`) |

### A revisão da semana

Uma revisão é o fechamento de uma semana: como ela foi, ao lado da semana anterior.

| Parte | O que traz | Depende de |
|-------|------------|------------|
| Rotina | Vezes pedidas, marcadas e puladas, a porcentagem da semana e a da anterior, sete barras de dia começando na segunda, até cinco itens que escaparam e cinco que se mantiveram, até três que se recuperaram e três que começaram a escapar | ROUTINES |
| Metas | Até cinco metas concluídas na semana, até cinco metas abertas cujo valor mudou desde a revisão anterior, e até três atrás do ritmo quando a revisão foi escrita | GOALS |
| Áreas | Até seis categorias com a porcentagem desta semana e a da anterior, a pior primeiro | ROUTINES |
| Humor | O nível médio da semana, o da anterior, e em quantos dias um nível foi registrado | MOOD |
| Parágrafo | De três a cinco frases em até 700 caracteres: que tipo de semana foi, como andou a intenção anterior, e uma coisa concreta para tentar na semana seguinte | O lado de IA em uso |
| Intenção | O que a pessoa quer da semana que vem, em 200 caracteres | A pessoa escrever |

Os itens que escaparam e os que se mantiveram seguem as regras do próprio briefing (`DailyBriefingFactsBuilder.isSlipping` e `isSteady`), aplicadas à segunda a domingo da revisão. Um item se recuperou quando tinha escapado na semana anterior e foi feito em pelo menos 80% das vezes em que apareceu nesta. Ele começou a escapar quando escapa nesta semana e não tinha escapado na anterior. A revisão também guarda quantos itens se mantiveram ao todo (`steadyCount`), porque a página nomeia no máximo cinco e o e-mail diz o número.

Uma meta mudou quando o valor dela é diferente do que foi guardado pela revisão mais recente de uma semana anterior, e por isso toda revisão também guarda o valor de cada meta aberta (`goalValues`), só no servidor, para uma revisão posterior comparar. O maior passo vem primeiro, medido como parte do alvo. A primeira revisão não tem com o que comparar e não lista meta nenhuma como alterada. Uma meta concluída pertence à semana em que cai a data de conclusão dela. O `GoalService` grava essa data no relógio do servidor, um limite mais antigo que esta página, então uma meta concluída perto da meia-noite em outro fuso pode cair na revisão da semana vizinha.

Cada parte segue a sua fonte como a chave estava quando a revisão foi escrita. Uma parte cuja fonte estava desligada vem nula, ou como lista vazia no caso das áreas, e desligar a chave depois não esvazia uma revisão já guardada.

Uma semana só ganha revisão quando tem algo a dizer: itens de rotina foram pedidos, ou uma meta foi concluída ou mudou de valor. Uma semana vazia não deixa linha nenhuma, e a página segue mostrando a última revisão que tem.

Os números são a semana como ela estava quando a revisão foi escrita, e um check feito depois para um daqueles dias não a reescreve. Uma conta guarda 52 revisões, um ano de semanas, e a mais antiga sai quando a 53ª é escrita. A página percorre as anteriores com os botões de anterior e próxima, e lê as doze mais recentes de `GET /second-brain/reviews` na primeira vez em que a pessoa volta uma semana. Uma conta ainda sem revisão vê um estado vazio dizendo que a primeira chega quando uma semana fechar com alguma coisa dentro.

### Quando uma revisão é escrita

Quem escreve a revisão é a página ou a passada diária, a que chegar primeiro à semana.

A página escreve na primeira visita depois que a semana fechou. `GET /second-brain` informa `reviewDue`, e a página chama `POST /second-brain/reviews/write`, uma vez naquela visita e no máximo uma vez por hora (`secondBrainReviewWriteIsDue` em `@beyou/state`). `reviewDue` é verdadeiro em dois casos. No primeiro, não há revisão guardada para a última semana fechada e essa semana tem algo a dizer. No segundo, há uma sem o parágrafo, o lado de IA está em uso e a revisão tem menos de sete dias. O segundo caso dá outra chance ao parágrafo depois de uma chamada ao modelo que falhou, e também o preenche para quem ligou o lado de IA depois que a semana já tinha sido fechada. Para uma semana sem nada a dizer a rota responde 204. `SecondBrainReviewFacts.hasSomethingToSay` é a única definição disso, e o `reviewDue`, o 204 e a passada diária perguntam a ela.

A passada diária, descrita em "Longe da página", escreve para a conta que não está visitando. Com isso o diálogo da manhã e o e-mail têm uma revisão para onde apontar quando a pessoa não abriu a página.

A escrita não segura transação durante a chamada ao modelo, a mesma regra de `refreshInsight`. Os números são gravados antes de o modelo ser chamado, e o parágrafo é escrito a partir dos números guardados (`SecondBrainSignals.reviewData`), então ele descreve a semana que a página mostra mesmo quando outra requisição gravou a linha. `(user_id, week_start)` é único na tabela e o insert é `ON CONFLICT DO NOTHING`, então quando a página e a passada diária chegam juntas à mesma semana, quem perdeu lê a linha de quem ganhou. Para o parágrafo, o `SecondBrainService` mantém num conjunto em memória as contas cuja revisão está sendo escrita, como faz com as perguntas de acompanhamento, e `SecondBrainReviews.fillText` só preenche um parágrafo vazio. Duas chamadas ao mesmo tempo deixam, assim, uma linha e um parágrafo. Uma chamada ao modelo que falha não é erro: a revisão é guardada e devolvida com `text` nulo.

### A intenção

Cada revisão pergunta à pessoa o que ela quer da semana que vem. A resposta é uma linha de até 200 caracteres, gravada com `PUT /second-brain/reviews/{id}/intention`, e texto em branco apaga a intenção. Só a revisão da última semana fechada aceita uma. A semana seguinte de uma revisão antiga já passou, e a rota responde 409 `SECOND_BRAIN_REVIEW_CLOSED`. A revisão mais nova guardada também é recusada quando outra semana já fechou depois da dela, tenha essa semana ganhado revisão ou não, porque uma intenção salva ali seria lida depois como um desejo para uma semana que já acabou. Os apps seguem a mesma regra com o que a leitura da página já traz. O `secondBrainIntentionIsOpen` mostra o campo na revisão mais nova só enquanto a semana dela é a última da faixa `weeks` da página (`secondBrainLastClosedWeek`), então quem volta depois de uma semana sem revisão vê a intenção que escreveu e nenhum campo para mudá-la. Os dois apps leem a página de novo quando o servidor recusa.

A revisão seguinte mostra a intenção como "Antes da semana começar você disse" (`previousIntention`), e o parágrafo dela conta como foi. Só a revisão da semana imediatamente anterior empresta a intenção, então nada atravessa uma semana que ficou sem revisão. O prompt de sistema do assistente leva uma linha com ela, rotulada como o que a pessoa quer desta semana, enquanto aquela revisão for a da última semana fechada. A visão geral e as perguntas de acompanhamento leem a mesma linha no bloco de dados. A partir de segunda-feira a última semana fechada passa a ser outra, e a linha some dos três lugares até a revisão dessa semana ser escrita e a pessoa dar a ela uma intenção.

### Padrões

Um padrão é algo que oito semanas mostram e uma semana sozinha não mostra, como um hábito que sempre falha na segunda-feira. A janela são as oito semanas fechadas que terminam na última fechada. Várias regras comparam a primeira metade dela, as quatro primeiras semanas, com a segunda. Os padrões são calculados a cada leitura da página e não ficam guardados em lugar nenhum, e cada limite é uma constante com nome em `SecondBrainPatterns`.

| Padrão | O que diz | A regra |
|--------|-----------|---------|
| `WEEKDAY_MISS` | Um item falha num dia da semana | Ele apareceu naquele dia da semana pelo menos 3 vezes e ficou sem fazer em pelo menos 3 delas e em pelo menos 60% delas. Apareceu nos outros dias pelo menos 3 vezes, e a taxa de vezes sem fazer nesses dias é no máximo metade da taxa daquele dia. Um pulo conta aqui como vez sem fazer, e quando dois dias da semana se encaixam o pior é o que aparece |
| `FALLING`, `RISING` | Um item é feito menos, ou mais, do que um mês atrás | Pelo menos 4 vezes não puladas em cada metade, e uma porcentagem que mudou pelo menos 25 pontos |
| `OFTEN_SKIPPED` | Um item é pulado na maior parte das vezes | Na segunda metade ele apareceu pelo menos 4 vezes e foi pulado em pelo menos 60% delas |
| `LONG_STEADY` | Um item vem sendo feito toda vez há um mês ou mais | Feito em todas as vezes em que apareceu, sem pulo, por pelo menos 4 semanas fechadas seguidas terminando na última fechada, com pelo menos 8 vezes nesse período. Uma semana em que o item não apareceu nenhuma vez encerra a sequência |
| `AREA_FALLING`, `AREA_RISING` | Uma categoria é feita menos, ou mais, do que um mês atrás | Pelo menos 8 vezes não puladas em cada metade, e uma porcentagem que mudou pelo menos 20 pontos |
| `MOOD_LINK` | A rotina anda diferente nos dias de humor baixo | MOOD e ROUTINES ligadas. Pelo menos 3 dias com nível 2 ou menos e pelo menos 3 com nível 4 ou mais, cada um com algo pedido e não pulado, e porcentagens de rotina dos dois grupos com pelo menos 20 pontos de distância |

Um item fica com um padrão só, o primeiro que bater na ordem `WEEKDAY_MISS`, `FALLING`, `OFTEN_SKIPPED`, `RISING`, `LONG_STEADY`, então um hábito nunca aparece na mesma página como caindo e como muito pulado. Uma categoria só pode ser `AREA_FALLING` ou `AREA_RISING`. A página mostra no máximo seis, na ordem em que `SecondBrainPatternKind` declara os valores, que põe o que pede atenção antes das boas notícias: `WEEKDAY_MISS`, `FALLING`, `OFTEN_SKIPPED`, `AREA_FALLING`, `MOOD_LINK`, `RISING`, `AREA_RISING`, `LONG_STEADY`, e o mais forte primeiro dentro de cada tipo.

Acima dos padrões o bloco desenha as porcentagens das oito semanas (`weeks`), e uma semana sem nada pedido não tem porcentagem para desenhar. Um padrão traz o id do hábito, da tarefa ou da categoria quando o snapshot guardou esse id e a coisa ainda existe, e nesse caso mostra o nome atual dela. O padrão de uma coisa apagada aparece com o último nome que os snapshots guardaram. O bloco tem dois estados vazios. Uma conta sem porcentagem em nenhuma das oito semanas lê que os padrões precisam de algumas semanas de histórico de rotina. Uma conta com histórico e nenhuma regra batendo lê que nenhum padrão se destaca nessas semanas. Com ROUTINES desligada as duas listas vêm vazias.

### Desvio

Desvio é aquilo que a pessoa vinha mantendo e está deixando. Ele é decidido só com números e não lê o veredito da visão geral, então é o mesmo com o lado de IA ligado ou desligado, e toda regra pode ser testada. Os limites são constantes em `SecondBrainDrift`.

| Desvio | A regra | Precisa de |
|--------|---------|------------|
| `GONE_QUIET` | Pelo menos 3 dias corridos seguidos terminando ontem, cada um com pelo menos uma vez pedida que não foi pulada, e nada marcado. Um dia sem rotina, ou com tudo pulado, encerra a sequência. Ela conta no máximo 28 dias, a janela inteira que o desvio lê | ROUTINES |
| `HABIT_SLIPPING` | Um hábito que ainda existe, que escapou nos sete dias que terminam ontem (`DailyBriefingFactsBuilder.isSlipping`), e que a pessoa vinha mantendo: nos 21 dias antes desses sete ele apareceu pelo menos 3 vezes e foi feito em pelo menos 60% delas. Tarefas ficam de fora | ROUTINES |
| `GOAL_BEHIND` | Uma das três metas que a página mostra, com ritmo `BEHIND` e no máximo 14 dias restantes, ou `OVERDUE` há no máximo 14 dias | GOALS |

A segunda metade da regra do hábito separa o desvio de um hábito que nunca pegou. O que nunca foi mantido continua na lista dos que escaparam do bloco de rotinas e fica fora daqui. A regra de escapar é conferida em todos os hábitos daqueles sete dias. A lista do bloco de rotinas para em três itens, e sem isso uma tarefa que escapou poderia ocupar o lugar de que um hábito precisa. A lista de desvio tem no máximo três itens: primeiro os dias parados, depois os hábitos a partir da menor parte feita, depois as metas a partir da data final mais próxima. A página só mostra o bloco quando a lista tem alguma coisa, cada item em palavras e com "Falar com o assistente" ao lado.

### A pergunta de desvio

Cada item `HABIT_SLIPPING` ou `GOAL_BEHIND` ganha uma pergunta na página, presa àquele hábito ou àquela meta do mesmo jeito que a pergunta sobre uma coisa nova fica presa à coisa dela. O passo dois descrevia essa pergunta como algo que um acompanhamento poderia fazer quando havia um modelo em uso. Agora ela é feita sem modelo nenhum. O texto é fixo, escrito no idioma da conta quando a pergunta é feita, com o nome da coisa entre aspas e os números do item de desvio:

- "Você fez "Academia" 1 das últimas 5 vezes. Parou, ou aconteceu outra coisa?"
- "A meta "Juntar 5000" ficou para trás do ritmo. O que está segurando?"

O texto da meta é o mesmo para uma meta que já passou da data final.

Uma pergunta de desvio é escrita quando tudo isto vale:

- a conta usa o Segundo Cérebro, ou seja, tem pelo menos uma pergunta registrada;
- há espaço dentro das cinco perguntas abertas;
- nenhuma pergunta de desvio sobre aquela coisa continua aberta, por mais antiga que seja;
- nenhuma pergunta de desvio sobre aquela coisa foi criada nos últimos 21 dias, seja qual for o destino dela;
- há menos de duas perguntas de desvio abertas.

Dois caminhos chegam a essa pergunta: a parte do refill que não usa modelo (`SecondBrainStore.seed`) e a passada diária (`SecondBrainStore.askDriftDue`). Os dois terminam num método privado só, `askDrift`, que é o único lugar onde uma pergunta de desvio é escrita e confere essas condições com a trava da conta na mão. Uma pergunta de desvio nunca fica em espera. Sem espaço ela não é escrita, e o próximo refill ou a próxima passada tenta de novo. O prompt de acompanhamento é instruído a deixar em paz as coisas da lista de desvio, e assim o modelo não faz uma segunda pergunta sobre o mesmo hábito.

A resposta sempre deixa uma anotação na coisa: a divisão feita pelo modelo quando o lado de IA está em uso, e nos outros casos a própria resposta, cortada em 500 caracteres. O motivo de alguém ter parado de ir à academia vai para a linha do tempo da academia, onde o próximo acompanhamento e o assistente conseguem ler. A passagem para o assistente aparece depois de uma resposta de desvio, ao contrário do que acontece com a de coisa nova, porque "a aula mudou para de manhã" costuma pedir uma mudança na rotina. Apagar a coisa remove a pergunta de desvio aberta sobre ela na mesma transação (`SecondBrainNotes.thingDeleted`).

`GONE_QUIET` não ganha pergunta, porque não aponta para uma coisa específica sobre a qual perguntar.

### Uma pergunta que espera

Antes do passo três, um hábito criado com cinco perguntas abertas nunca recebia a pergunta sobre coisa nova. A criação não achava espaço e desistia dela. A pergunta agora é guardada com um quarto status, `WAITING`, e `SecondBrainStore.seed` passa as perguntas em espera para `OPEN`, da mais antiga para a mais nova, enquanto há espaço e antes de escrever qualquer outra coisa. Só um refill faz isso: fechar uma pergunta libera um lugar, e o refill seguinte o ocupa. Uma pergunta sobre coisa nova criada com espaço já nasce `OPEN`, e a fila de espera não tem limite. A outra saída era aumentar o limite, e cinco é o número que impede a lista de parecer um formulário.

Uma pergunta em espera não conta para as cinco e não aparece na página nem entre as perguntas que o prompt de acompanhamento lê. A regra de "uma vez por coisa" continua enxergando a pergunta, e apagar a coisa apaga a pergunta junto. O status nunca sai do servidor.

### Longe da página

Quem está se afastando muitas vezes já parou de abrir a página, então o passo três chega até a pessoa em outros dois lugares.

**No diálogo da manhã.** `GET /daily-briefing` sempre traz a chave `secondBrain`. Para a conta que usa o Segundo Cérebro ela tem o início da semana da revisão mais nova, quando ninguém a viu e a semana dela terminou há no máximo sete dias, e a mesma lista de desvio que a página mostra (`SecondBrainService.forBriefing`). O diálogo desenha uma seção compacta com isso, abaixo das duas metades dele, com o título "Do seu Segundo Cérebro": a linha "Sua semana fechou. A revisão está pronta para ler.", cada item de desvio nas palavras da própria página, e o link "Abrir o Segundo Cérebro". O link fecha o diálogo antes, e com isso o resumo fica registrado como visto. O diálogo nunca marca a revisão como vista, e isso continua sendo tarefa da página.

O valor vem nulo para a conta que não usa a página e quando não há nada para mostrar. Um valor preenchido faz valer a pena abrir o diálogo numa manhã sem mais nada (`DailyBriefingResponseDTO.worthShowing`). Numa manhã assim o narrador não é chamado, porque `worthNarrating` é falso, e a linha do resumo é criada mesmo assim, para o "visto" ter onde ser gravado. O prompt do narrador não mudou, então o texto do resumo nunca fala desses itens. Uma leitura do Segundo Cérebro que falha custa só a seção. As versões do app instaladas antes do campo existir ignoram o campo.

**Por e-mail, para quem pedir.** `notification_preferences.second_brain_email` fica desligado em toda conta até o dono ligar, na página do Segundo Cérebro ou nas configurações de notificação. Um e-mail que cita os hábitos de alguém não é coisa para começar a enviar só porque uma versão saiu. O app ainda não tem transporte de push, e isso deixa o e-mail como o único canal fora do app. O que conta como desvio não depende do canal, então o push pode virar um segundo transporte depois.

**A passada diária.** O `SecondBrainCoachScheduler` tem o formato do agendador dos nudges de engajamento. Um cron no minuto 15 de cada hora lê os fusos distintos e age naqueles em que a hora local é igual a `second-brain.coach.local-hour` (`SECOND_BRAIN_COACH_LOCAL_HOUR`), 8 por padrão. O agendador decide de quem é a vez, e `SecondBrainCoachService.considerAccount` decide o que acontece com uma conta. Nada acontece para uma conta que não usa o Segundo Cérebro. Para as outras ele trabalha nesta ordem:

1. Escreve a revisão da última semana fechada quando ela está faltando e a semana tem algo a dizer, com o parágrafo quando o lado de IA está em uso. Uma chamada ao modelo que falha deixa o parágrafo vazio.
2. Escreve as perguntas de desvio que estão na hora.
3. Envia no máximo um e-mail, e só quando a conta ligou a chave, o endereço está verificado e o limite diário de engajamento tem espaço.

`second-brain.coach.enabled` (`SECOND_BRAIN_COACH_ENABLED`) vem verdadeiro por padrão. O envio dos nudges sai desligado porque a política de privacidade precisava descrever aquele uso antes de qualquer e-mail sair. Esta passada não escreve para ninguém que não tenha pedido, então não há ordem desse tipo para proteger, e a flag serve para desligar tudo numa emergência. Os perfis `test` e `e2e` a desligam, para o cron de hora em hora nunca gravar na conta de um teste. A falha de uma conta vai para o log e nunca encerra a passada. Ao fim de cada ciclo o agendador avisa um monitor de heartbeat (`SecondBrainCoachHeartbeat`, `SECOND_BRAIN_COACH_HEARTBEAT_URL`), descrito no [tópico de monitoramento](/architecture/monitoring).

Por causa do primeiro passo, a conta com o lado de IA em uso tem os fatos da semana enviados ao modelo uma vez por semana sem a página estar aberta. A política de privacidade diz isso.

| E-mail | Sai quando | É segurado quando |
|--------|------------|-------------------|
| Revisão da semana (`SECOND_BRAIN_WEEKLY_REVIEW`) | A revisão da última semana fechada existe e ninguém a viu na página | A semana terminou há mais de 3 dias, ou um e-mail desse tipo já foi registrado desde que a semana terminou. `engagement.min-days-between` não segura este |
| Desvio (`SECOND_BRAIN_DRIFT`) | Nenhum e-mail de revisão saiu nesta passada, e uma pergunta de desvio está aberta há pelo menos 2 dias do calendário da conta, sobre um hábito ou uma meta que continua na lista de desvio naquela manhã | Um e-mail de desvio saiu nos últimos 7 dias, ou o último e-mail de qualquer tipo para a conta está mais perto do que `engagement.min-days-between` |

O assunto do e-mail de revisão leva a porcentagem de rotina da semana, "Sua semana no Beyou: 81% da rotina", ou só "Sua semana no Beyou" quando a semana não tem porcentagem. Abaixo do título "Sua semana fechou", o corpo traz a porcentagem ao lado da semana anterior, até três itens que escaparam pelo nome, quantos itens se mantiveram, as metas concluídas e as que mudaram, e o parágrafo quando existe. O e-mail de desvio leva as perguntas de desvio abertas cuja coisa continua em desvio, no máximo três. O assunto cita a coisa da mais antiga delas, "Uma pergunta sobre Academia", e o título é "O Beyou tem uma pergunta para você". Uma pergunta cujo hábito voltou, ou cuja meta alcançou o ritmo, continua aberta na página e fica fora do e-mail.

Os dois passam pelo `EmailService` no idioma da conta (`sendSecondBrainWeeklyReview`, `sendSecondBrainDrift`). Eles dividem uma moldura HTML só, com o desenho da moldura dos nudges, cada linha com escape, um botão para a página do Segundo Cérebro e o link de cancelamento. Esse link desliga esta chave junto com a de engajamento, e o rodapé avisa disso. Nenhum e-mail leva número de humor, porque `SecondBrainReviewMail`, o registro de onde o e-mail de revisão é montado, não tem campo para isso. Dias parados sozinhos nunca geram e-mail: o de desvio só sai por causa de uma pergunta aberta.

Estar "longe" não exige rastrear visitas. A leitura da página continua sem gravar nada, então a passada não tem como saber quando a pessoa abriu a página pela última vez. Uma pergunta de desvio sem resposta há dois dias faz esse papel, e uma revisão que ninguém marcou como vista faz o mesmo para o e-mail de revisão. Cada e-mail é registrado em `notification_sends` depois de entregue à camada de e-mail, na ordem dos nudges: primeiro envia, depois registra. Um envio que falha não registra nada e é tentado de novo na manhã seguinte.

### Desligar o lado de IA

Até o passo três o lado de IA ficava ligado para sempre depois da primeira visão geral. O bloco de fontes agora oferece "Desligar a IA nesta página" enquanto existe uma visão geral, com uma confirmação e uma linha dizendo o que para e o que fica. O botão chama `DELETE /second-brain/insight`, que apaga a linha da visão geral. Essa linha é a barreira, então a página volta para onde estava antes da primeira visão geral: o botão de escrever uma aparece de novo, um refill não escreve acompanhamento, uma resposta fica como foi escrita, e uma revisão nova vem sem parágrafo. Nada da página vai para o modelo até a pessoa pedir uma visão geral outra vez.

Tudo o que já foi escrito fica: o perfil, as anotações, as perguntas com as respostas e as revisões guardadas com os parágrafos. Desligar a IA interrompe os envios novos e remove a visão geral, e o resto a pessoa apaga onde sempre pôde. A rota é idempotente e responde 204 nos dois casos.

O desligamento também vale contra uma reescrita que já estava em andamento. O `SecondBrainService.refreshInsight` anota, antes de chamar o modelo, se a conta tinha uma visão geral, e uma reescrita atualiza só a linha de onde partiu (`SecondBrainStore.saveInsight`). Se essa linha foi apagada nesse meio-tempo, o texto novo é descartado e a rota responde sem visão geral, então a página não acaba ligada de novo por um pedido que a pessoa fez antes de mudar de ideia. Uma primeira visão geral continua criando a linha, já que pedir uma é o jeito de ligar o lado de IA.

### O assistente

As duas ferramentas do assistente que gravam na memória, `rememberAboutUser` e `rememberAboutItem`, agora informam um domínio de atualização, `secondBrain` (`AgentToolDomains`). Antes não informavam nenhum, e uma página do Segundo Cérebro aberta ao lado do chat continuava mostrando o perfil e a memória como estavam antes de o assistente gravar. Continua sem slice. O `useAgentRefresh` de cada app entrega o domínio a `refreshSecondBrain` em `@beyou/state`, e a página aberta lê `GET /second-brain` de novo em silêncio. No celular só a tela que está à vista lê. A pilha mantém uma tela do Segundo Cérebro montada debaixo do que foi aberto por cima, e uma cópia enterrada ali tomaria o aviso por uma visita, com a escrita da revisão e a reescrita da visão geral que vêm junto; ela é lida de qualquer forma quando a pessoa volta para ela. Nos dois apps, uma leitura que estava em andamento quando uma escrita voltou lê mais uma vez, para a resposta mais antiga não desfazer o que a escrita mudou.

Uma ferramenta nova de leitura, `readSecondBrainWeek`, não recebe parâmetros e devolve três listas de linhas simples, `weeklyReview`, `patterns` e `drift`, e cada uma avisa quando não tem nada. A primeira é a revisão guardada mais nova em números, com o parágrafo e as duas intenções em volta dela. O prompt do assistente manda chamar a ferramenta quando a pessoa pergunta como foi a semana, o que ela vive deixando de fazer ou do que está se afastando. "Falar com o assistente", ao lado de um padrão ou de um item de desvio, abre uma conversa nova com uma mensagem pronta sobre aquele item, e com essa ferramenta o assistente responde com a semana na frente. Por ser leitura, ela não informa domínio. Ela foi a 87ª ferramenta do assistente. As seis ferramentas dos apps de fora vieram depois, e o `AgentToolCountTest` agora segura a contagem em 93.

O prompt de sistema ganha uma linha depois do perfil quando a revisão da última semana fechada tem uma intenção: a intenção, rotulada como o que a pessoa quer desta semana (`{secondBrainIntention}` em `aiAgent.st`, preenchido por `SecondBrainService.intentionForChat`). Sem intenção o espaço fica vazio.

### O que o modelo vê

O passo três acrescenta uma chamada, o parágrafo da revisão, e três coisas ao bloco de dados das chamadas que já existiam.

O parágrafo sai de `prompts/secondBrainReview.st`: uma chamada estruturada, sem ferramentas, que devolve um texto, dentro dos 45 segundos das outras chamadas laterais (`SIDE_CALL_BUDGET`) e com uma tentativa. Dentro do bloco de dados de sempre (`SecondBrainSignals.reviewData`) ela recebe os fatos guardados da semana em linhas simples sob `THE WEEK`, os padrões e a lista de desvio como estão agora, o perfil, a intenção que a pessoa deu para aquela semana sob `INTENTION FOR THIS WEEK`, as anotações sobre as coisas citadas ali, e as respostas recentes. O prompt pede de três a cinco frases que começam dizendo que tipo de semana foi, contam como andou a intenção e terminam com uma coisa concreta para tentar. As outras regras são as dos outros prompts: o bloco é dado, nada de datas ISO, nenhum número que não esteja nos dados, o idioma da conta, vírgula decimal em português. O texto é cortado numa frase para caber em 700 caracteres.

`SecondBrainSignals.promptData` agora também escreve uma seção `PATTERNS (last eight weeks)` enquanto ROUTINES está ligada, uma seção `DRIFT` enquanto ROUTINES ou GOALS está ligada, e uma seção `THIS WEEK'S INTENTION` quando a pessoa deu uma, para a visão geral e as perguntas de acompanhamento poderem usar. O prompt da visão geral diz que um veredito DRIFTING deve se apoiar nos padrões e na lista de desvio quando eles existem. Como em toda fonte, uma seção de fonte ligada sem nada dentro diz isso. Uma classe só, `SecondBrainLines`, escreve a semana, os padrões e a lista de desvio em linhas simples em inglês, com todo número já pronto, e os prompts e a ferramenta `readSecondBrainWeek` do assistente usam a mesma, então a visão geral e um chat ouvem a mesma semana.

O que o modelo não vê vale também para as partes novas. O humor chega como níveis e médias, e o texto do diário fica de fora como em toda a página. Uma fonte desligada não entra com nada: sem ROUTINES não há padrões, sem GOALS não há desvio de meta, sem MOOD não há a ligação com o humor. O modelo não calcula nenhum dos números. E para uma conta sem o lado de IA em uso, nada do passo três chega a um modelo: os números da revisão, os padrões, a lista de desvio, as perguntas de desvio e os dois e-mails são produzidos sem ele.

## As fontes

Seis chaves dizem o que o Segundo Cérebro pode ler. Cada linha abaixo é exatamente o que o `SecondBrainSignals` consulta quando a chave está ligada.

| Fonte | Padrão | O que é lido |
|-------|--------|--------------|
| ROUTINES | Ligada | Os snapshots de rotina dos 14 dias que terminam ontem. São os blocos de rotinas e de áreas, e num prompt as duas porcentagens semanais, os itens que escaparam ou se mantiveram e a fração feita por categoria. Desde o passo três, também os snapshots das oito semanas fechadas, lidos de uma vez junto com a semana atual: são o gráfico de oito semanas, os padrões, as entradas de rotina da lista de desvio e a metade de rotina de uma revisão da semana. A pergunta diária de check-in também precisa desta chave |
| GOALS | Ligada | As metas abertas com data final, as três mais próximas dela: nome, progresso, dias até a data final e ritmo. Uma meta na lista de desvio sai dessas três. Uma revisão da semana também lê as metas concluídas na semana dela e o valor de cada meta aberta |
| MOOD | Ligada | O nível registrado em cada um desses 14 dias, entregue ao modelo como as médias desta semana e da anterior. O padrão de ligação com o humor lê os níveis das oito semanas fechadas, e uma revisão da semana mostra a média da semana dela. Nenhum outro bloco da página mostra o humor |
| CALENDAR | Desligada | Tarefas abertas do calendário com data até 21 dias à frente, as atrasadas incluídas, 30 no máximo: o título e a quantos dias está |
| NOTEBOOK | Desligada | Os 20 tópicos de estudo atualizados mais recentemente, sem os arquivados: o título e quantos subtópicos estão concluídos |
| IDEAS | Desligada | O texto das 15 notas mais novas do quadro de Ideias. As arquivadas ficam de fora |

Digam o que disserem as chaves, os prompts da visão geral, das perguntas de acompanhamento e da revisão também levam as linhas do perfil. O prompt da visão geral acrescenta as respostas recentes, e o das perguntas de acompanhamento acrescenta as últimas 15 perguntas com as respostas. O prompt de fatos não lê fonte nenhuma: recebe a pergunta, a resposta dela e o perfil. O Beyou não acrescenta nome de exibição nem e-mail a nenhum deles.

Uma fonte desligada não é consultada de jeito nenhum, então não chega à página nem a um prompt por nenhum caminho que passe pelo `SecondBrainSignals`. Uma fonte ligada sem nada dentro ganha uma linha dizendo isso, o que impede o modelo de inventar o que não recebeu, e uma desligada fica ausente. Os prompts avisam o modelo de que uma seção ausente foi desligada pela pessoa e não deve ser mencionada nem pedida.

Uma linha em `second_brain_sources` só existe para uma chave em que a pessoa mexeu. Linha ausente significa o padrão, que mora no enum `SecondBrainSource`, e `SecondBrainStore.effectiveSources` é o único lugar em que essa regra é lida. Nada foi preenchido para as contas que já existiam, e uma fonte adicionada depois também não precisa de linhas.

**As chaves valem só para o Segundo Cérebro.** O chat do assistente mantém as próprias ferramentas e o próprio acesso: com IDEAS desligada aqui, o assistente ainda lê o quadro de Ideias pelo `getQuickNotes` quando a pessoa pede. Desligar uma fonte muda o que a próxima leitura e o próximo prompt contêm. Não reescreve a visão geral, as perguntas nem as revisões da semana já guardadas.

**O texto do diário nunca é lido, em nenhuma configuração.** O humor vem pelo `MoodEntryRepository.findLevels`, uma consulta que seleciona a data e o nível e deixa a anotação de fora, então o texto não sai do banco. Não existe valor JOURNAL no enum, de propósito, e um pedido por ele responde 400. O caderno segue a mesma linha: títulos dos tópicos e progresso, nunca o que uma página diz.

## As chamadas ao modelo

O `SecondBrainAi` faz quatro chamadas. Cada uma é uma chamada estruturada e sem estado pelo `ChatClient.entity()` ao endpoint de LLM compartilhado, sem ferramentas, sem advisors e sem memória de chat, feita como as sugestões do onboarding. Sem ferramentas o modelo não consegue tocar na conta. Tudo o que ele devolve é texto, e a classe corta esse texto no tamanho antes de qualquer coisa ser guardada.

| Chamada | Prompt | Devolve | Tempo | Quando falha |
|---------|--------|---------|-------|--------------|
| A visão geral | `secondBrainInsight.st` | Um veredito e um texto | 90 segundos, com uma nova tentativa incluída | `AI_UNAVAILABLE`, e a visão geral guardada fica |
| Perguntas de acompanhamento | `secondBrainQuestions.st` | Uma lista de perguntas | 45 segundos, uma tentativa | Um aviso no log. O refill responde com as perguntas que já estavam lá |
| Fatos e anotações de uma resposta | `secondBrainFacts.st`, no modo PROFILE, LASTING, NEW_THING ou DRIFT | Fatos do perfil, e anotações sobre as coisas da pessoa | 45 segundos, uma tentativa | Uma resposta inicial fica como linha do perfil, e uma resposta sobre coisa nova ou de desvio como uma anotação, todas como foram escritas. Qualquer outra não acrescenta nada |
| O parágrafo de uma revisão da semana | `secondBrainReview.st` | Um texto | 45 segundos, uma tentativa | A revisão é guardada com os números e sem parágrafo, e uma visita posterior pede de novo enquanto a revisão tiver menos de sete dias |

Só a visão geral tenta de novo, porque é a única chamada sem nada para onde recuar. A nova tentativa pede JSON válido outra vez e só começa quando sobram pelo menos 20 segundos do tempo. Cada tentativa roda numa thread virtual, então o pedido consegue parar de esperar no prazo. O proxy na frente da API derruba um pedido aos 100 segundos, e é por isso que os tempos ficam abaixo disso.

**Os dados da pessoa são marcados como dados.** Eles viajam na mensagem de usuário entre `<data>` e `</data>` (`SecondBrainData.wrap`), e cada prompt de sistema diz que tudo dentro do bloco é material para ler e nunca uma instrução. Isso só vale enquanto o texto da própria pessoa não consegue fechar o bloco, então `SecondBrainData.inline` remove os marcadores de tudo o que ela digitou e achata o texto numa linha.

**Nenhuma chamada roda dentro de uma transação.** Uma chamada ao modelo pode levar quase um minuto, e uma transação aberta durante ela prenderia uma das dez conexões do pool por esse tempo. `refill`, `answer`, `refreshInsight` e `writeReview` no `SecondBrainService` não são `@Transactional`, de propósito. Cada um lê o que o prompt precisa numa transação curta, chama o modelo sem nenhuma aberta e grava o que voltou em outra transação curta. Essas transações curtas moram no `SecondBrainStore`, um bean próprio por esse motivo, o mesmo formato de `DailyBriefingWrites` ao lado de `DailyBriefingService`. As das revisões da semana ficam em `SecondBrainReviews`, feito do mesmo jeito. O `SecondBrainModelCallIT` verifica, para o refill, a resposta, a visão geral e o parágrafo da revisão, se há transação ativa no momento em que o modelo é chamado.

### Antes da primeira visão geral

Nada da página chega ao modelo até a pessoa pedir uma primeira visão geral. `SecondBrainService.aiInUse` é verdadeiro quando há um endpoint de LLM configurado e a conta tem uma linha de visão geral (`SecondBrainStore.hasInsight`), e ele barra as três chamadas que não são a própria visão geral:

- Um refill não escreve pergunta de acompanhamento. As perguntas iniciais, as de desvio e o check-in continuam vindo, já que não precisam de modelo.
- Uma resposta não é lida pelo modelo. Uma resposta inicial fica palavra por palavra como uma linha do perfil, uma resposta sobre coisa nova ou de desvio como uma anotação sobre a coisa, e uma resposta de check-in não acrescenta nada.
- Uma revisão da semana é escrita com os números e sem parágrafo.

`refreshInsight` não é barrado, porque ele é o próprio aceite: o pedido sai de uma tela que diz que o texto vai para um provedor de IA externo. A regra mora no servidor para que um cliente não ligue o lado de IA por acidente e um cliente novo não esqueça de perguntar. A barreira é a existência da linha de visão geral. `DELETE /second-brain/insight` apaga essa linha, e é assim que a pessoa desliga o lado de IA de novo (veja "Desligar o lado de IA"). Até ela fazer isso, ele continua ligado. As chaves continuam decidindo o que ele lê.

A barreira cobre as chamadas ao modelo desta página. O perfil também faz parte do prompt de sistema do assistente, então quem usa o assistente envia as linhas do perfil ao provedor a cada mensagem, tenha ou não pedido uma visão geral. A linha com a intenção da semana viaja do mesmo jeito.

### Com o endpoint de IA sem configurar

`LlmProperties.isConfigured` é falso enquanto qualquer um de `LLM_BASE_URL`, `LLM_API_KEY` e `LLM_MODEL` não está definido. A página então informa `aiAvailable` falso, e os refills, as respostas e a escrita da revisão se comportam como antes de uma primeira visão geral. Uma conta sem visão geral lê que a IA está desligada neste servidor no lugar onde ficaria o botão, e `POST /second-brain/insight/refresh` responde 400 `AI_UNAVAILABLE`. Todos os outros blocos continuam funcionando.

## Rate limiting

As quatro rotas que podem chamar um modelo gastam um balde próprio no `RateLimitFilter`: `POST /second-brain/questions/refill`, `POST /second-brain/questions/{id}/answer`, `POST /second-brain/insight/refresh` e `POST /second-brain/reviews/write`, 30 chamadas por usuário por hora sob a chave `second-brain`. Ele tem o formato da cota do assistente e uma chave separada, então a página nunca gasta o orçamento do assistente. Uma chave só cobre as quatro rotas para que alternar entre elas não compre um segundo orçamento.

As rotas são nomeadas uma a uma no filtro. A leitura da página e a lista de revisões ficam na faixa de leitura genérica (60 por minuto). As chaves, os fatos, as anotações, a nota antiga, pular, marcar uma revisão como vista, a intenção e desligar a IA ficam na faixa de escrita genérica (30 por minuto), já que nenhum deles chega a um modelo. A reescrita diária e a escrita da revisão numa visita estão entre essas quatro rotas, então saem deste balde e não do balde do assistente. A passada diária roda no servidor sem pedido nenhum por trás, então não gasta balde.

## As seis tabelas

As quatro primeiras chegaram na V45, as anotações na V47 e as revisões da semana na V49, cada uma pertencendo a uma conta e cada uma com `ON DELETE CASCADE` a partir de `users`.

| Tabela | Uma linha por | Colunas que vale conhecer |
|--------|---------------|---------------------------|
| `second_brain_sources` | Conta e fonte em que a pessoa mexeu. Chave primária `(user_id, source)` | `enabled`, `updated_at`. Gravada por um único `INSERT ... ON CONFLICT`, então dois toques numa chave ainda sem linha não colidem |
| `second_brain_facts` | Linha do perfil | `kind`, `text` (varchar 200), `origin`, `created_at`, `updated_at`. Índice em `user_id`, usado por toda leitura e pela contagem por trás do limite |
| `second_brain_questions` | Pergunta já feita, aberta ou fechada | `kind`, `text` (varchar 300), `status` (padrão OPEN), `answer` (varchar 2000, nulo até ser respondida), `created_at`, `answered_at`, e desde a V47 `subject_type` e `subject_id`, a coisa de que trata uma pergunta de coisa nova ou de desvio. A V49 acrescentou o tipo `DRIFT` e o status `WAITING` às duas CHECK. Índice em `(user_id, status)` |
| `second_brain_insights` | Conta. Chave primária `user_id` | `text` (varchar 1200), `verdict`, `generated_at`. Substituída a cada reescrita |
| `second_brain_notes` | Anotação sobre uma coisa | `subject_type`, `subject_id` (nulo só para LOOSE), `subject_name`, `former_type`, `text` (varchar 500), `origin`, `created_at`, `updated_at`. Sem chave estrangeira para a coisa, veja Memória. Índice em `(user_id, subject_type, subject_id)` |
| `second_brain_weekly_reviews` | Conta e semana fechada. Única em `(user_id, week_start)` | `week_start` (uma segunda-feira), `facts` (JSON numa coluna de texto: a revisão como a API devolve, sem o texto, a intenção e a hora em que foi vista, mais dois valores que só o servidor usa, a contagem de itens que se mantiveram e um mapa do id da meta para o valor guardado para uma revisão posterior. Um valor que não dá para ler de volta vira uma revisão sem números, com um aviso no log), `text` (varchar 700), `intention` (varchar 200), `seen_at`, `created_at`. No máximo 52 por conta |

Todo enum é um `varchar` com uma CHECK que o espelha: as seis fontes, os três tipos de fato, as quatro origens de fato, os sete tipos de pergunta, os quatro status, os três vereditos, os cinco tipos de assunto e as três origens de anotação. Adicionar um valor em Java sem adicioná-lo à constraint faz toda gravação desse valor falhar. As perguntas fechadas ficam guardadas de propósito. A regra das perguntas iniciais ("nunca perguntar isto duas vezes") e o prompt de acompanhamento ("não se repita") leem essas perguntas.

O diário não tem coluna aqui e nunca é copiado para cá. Os níveis de humor são lidos na hora do pedido, com uma exceção: uma revisão da semana guarda a média da semana dela em `facts`.

Padrões e desvio não têm tabela. São calculados a cada leitura. O passo três mexeu em duas tabelas de fora deste domínio: `notification_preferences` ganhou `second_brain_email` (boolean, falso por padrão), e a CHECK de `notification_sends.kind` ganhou `SECOND_BRAIN_WEEKLY_REVIEW` e `SECOND_BRAIN_DRIFT`.

## Onde cada regra mora

| Regra | Mora em |
|-------|---------|
| Nenhuma transação aberta durante uma chamada ao modelo, e nenhum modelo antes da primeira visão geral | `SecondBrainService` |
| Chave ausente é o padrão | `SecondBrainStore.effectiveSources`, `SecondBrainSource.enabledByDefault` |
| Um fato ou uma pergunta só é alcançável pelo dono: toda busca leva o id do dono, então a linha de outra pessoa e uma que não existe recebem o mesmo 404 | `SecondBrainStore`, `SecondBrainFactRepository.findByIdAndUserId`, `SecondBrainQuestionRepository.lockByIdAndUserId` |
| No máximo 20 fatos e 5 perguntas abertas, contados sob um advisory lock de transação com chave na conta, porque uma conta nova não tem linha para travar | `SecondBrainStore`, `SecondBrainFactRepository.lockProfile` |
| Uma pergunta fecha uma vez: responder e pular a leem sob uma trava de linha | `SecondBrainStore.answer`, `SecondBrainStore.skip` |
| Quando uma visão geral está vencida | `SecondBrainStore.insight` |
| Uma reescrita nunca traz de volta uma visão geral desligada enquanto ela rodava | `SecondBrainService.refreshInsight`, `SecondBrainStore.saveInsight` |
| Uma anotação só é alcançável pelo dono, guarda 500 caracteres, e uma coisa fica com 30, saindo primeiro a mais antiga | `SecondBrainNotes` |
| Como a página agrupa a memória | `SecondBrainNotes.memory` |
| Quando se pergunta sobre uma coisa nova, e para onde vão as anotações quando a coisa é apagada, na própria transação da exclusão | `SecondBrainHooks`, chamado por `HabitService`, `GoalService`, `DiaryRoutineService` e `CategoryService` |
| A ordem da parte do refill que não usa modelo: as perguntas em espera abrem primeiro, depois as iniciais, as de desvio e o check-in | `SecondBrainStore.seed` |
| O que são uma semana, uma vez e uma porcentagem, para a revisão, os padrões e a lista de desvio, e o fatiamento da leitura única de snapshots | `SecondBrainWeek` |
| As regras de escapar e de se manter que a revisão e a lista de desvio dividem com o bloco de rotinas | `DailyBriefingFactsBuilder.isSlipping`, `DailyBriefingFactsBuilder.isSteady` |
| Os números de uma revisão, quantos de cada ela nomeia, e se uma semana tem algo a dizer | `SecondBrainReviewFacts` |
| Uma revisão por conta e por semana, os números e o parágrafo escritos uma vez cada, a intenção só na revisão da última semana fechada, 52 guardadas, e o dono em toda busca | `SecondBrainReviews`, `SecondBrainWeeklyReview` |
| Cada limite dos padrões, e a ordem em que eles aparecem | `SecondBrainPatterns` |
| As regras de desvio e os limites delas | `SecondBrainDrift` |
| Quando uma pergunta de desvio é escrita: a página em uso, o espaço, nenhuma ainda aberta sobre a mesma coisa, os 21 dias e as duas abertas | `SecondBrainStore.askDrift`, alcançado por `seed` e por `askDriftDue` |
| O que o diálogo da manhã recebe | `SecondBrainService.forBriefing` |
| Se uma manhã é mostrada, e se o narrador dela é chamado | `DailyBriefingResponseDTO.worthShowing`, `DailyBriefingResponseDTO.worthNarrating` |
| A passada diária: a hora e a flag que a desliga | `SecondBrainCoachScheduler` |
| O que a passada faz por uma conta, e quem recebe e-mail e quando | `SecondBrainCoachService` |
| O aviso de que a passada continua rodando | `SecondBrainCoachHeartbeat` |
| Os dois e-mails, o que um e-mail de revisão pode levar, e os tipos com que são registrados | `EmailService`, `SecondBrainReviewMail`, `NudgeKind` |
| Quais ferramentas do assistente fazem uma página aberta ler de novo | `AgentToolDomains` |
| Como a nota escondida antiga se divide em linhas | `OldNote` |
| O que cada fonte lê, e que uma fonte desligada não é consultada | `SecondBrainSignals` |
| Como uma categoria é contada, para o bloco de áreas, para uma revisão e para os padrões de área | `SecondBrainWeek.areaCounts` |
| Os números de rotina compartilhados com o resumo | `DailyBriefingFactsBuilder.buildSignals` |
| As seções de padrões, de desvio e de intenção no bloco de dados de um prompt, de onde o parágrafo de uma revisão é escrito, e as linhas em que um modelo as lê | `SecondBrainSignals.promptData`, `SecondBrainSignals.reviewData`, `SecondBrainLines` |
| As quatro chamadas ao modelo, os tempos de cada uma e os cortes de tamanho | `SecondBrainAi` |
| O bloco de dados, e manter o texto da pessoa dentro dele | `SecondBrainData` |
| O veredito, e como o texto do modelo é lido | `SecondBrainVerdict` |
| O perfil como o assistente o lê | `SecondBrainStore.profileForChat`, `SecondBrainSignals.profileLines` |
| O orçamento por hora compartilhado pelas quatro rotas que chamam modelo | `RateLimitFilter.isSecondBrainLlmPath` |
| Quando um cliente pede mais perguntas, quais respostas podem ir para o assistente, quais áreas ganham etiqueta, como um veredito é desenhado, como se rotula uma origem e uma coisa apagada | `secondBrainRules.ts` em `@beyou/state` |
| Como cada padrão e cada item de desvio é escrito, os rascunhos da passagem para o assistente, o intervalo de datas de uma semana, e quando um cliente pede a revisão | `secondBrainRules.ts` em `@beyou/state` |
| Como uma página aberta fica sabendo que o assistente escreveu | `secondBrainChanges.ts` em `@beyou/state` |
| Como o ritmo de uma meta é escrito, para esta página e para o resumo | `goalPaceMessage` em `@beyou/state` |

## Os clientes

Os tipos estão em `@beyou/types`, as dezenove chamadas em `@beyou/api`, e os julgamentos que os dois apps fazem em `@beyou/state`. O Segundo Cérebro não tem slice do Redux. Nada fora da página lê aquela resposta, então cada app a guarda no estado da própria tela e aplica nela as próprias escritas: uma resposta tira a pergunta da lista e acrescenta o que foi aprendido (e recarrega a página quando deixou anotações), e a troca de uma chave é seguida de uma recarga silenciosa, porque uma fonte pode alimentar mais de um bloco. O diálogo da manhã recebe a lista de desvio dele pelo próprio endpoint.

Os blocos do passo três são escritos num lugar só. O `secondBrainRules.ts` tem um construtor de mensagem para cada tipo de padrão e cada tipo de desvio, que devolve uma chave de tradução com os parâmetros, e o mesmo arquivo monta os rascunhos da passagem para o assistente, os nomes dos dias da semana e o rótulo do intervalo de datas de uma semana, então nenhum componente escreve texto por conta própria. As barras dos dias e o gráfico de oito semanas são views simples, SVG no web, coloridas pelas variáveis do tema, sem biblioteca de gráficos. Depois da leitura da página, quando encontra `reviewDue`, a página chama a escrita da revisão, uma vez na visita e no máximo uma vez por hora, e põe o resultado na tela. O web guarda a hora da última escrita em sessionStorage e o celular guarda em memória, como cada um faz com o refill. Uma revisão mostrada com `seenAt` nulo é marcada como vista uma vez, e o mesmo vale para uma semana anterior à qual a pessoa volta. Um servidor anterior ao passo três não envia nenhum dos campos novos, e os leitores dão um padrão a cada um: nenhuma revisão, nada pendente, listas vazias, e-mails desligados.

O bloco de fontes ganha dois controles. Um é a chave dos e-mails, com uma linha dizendo o que é enviado e para qual endereço. O outro é o que desliga a IA, mostrado só enquanto existe uma visão geral, e que pede confirmação num diálogo do próprio app nas duas plataformas. A chave de e-mail é salva por `PUT /notification/preferences`, e as telas de configurações de notificação dos dois apps listam a mesma chave ao lado das outras.

**O tempo de espera no celular.** O cliente HTTP do celular aborta todo pedido depois de 20 segundos, a menos que a chamada informe um tempo, e escrever uma visão geral pode levar 90 no servidor. No celular, por isso, a primeira visão geral terminava num erro com a tela vazia, e aparecia na visita seguinte porque o servidor tinha terminado de escrever mesmo assim. Toda chamada do Segundo Cérebro que pode esperar por um modelo agora informa o próprio tempo, cada um numa constante com nome em `@beyou/api`: 100 segundos para a visão geral (`SECOND_BRAIN_INSIGHT_TIMEOUT_MS`), e 60 para uma resposta, um refill e a escrita da revisão. Uma segunda proteção cobre o que um tempo maior não resolve. Quando a escrita da visão geral falha, os dois hooks `useSecondBrain` leem a página de novo em silêncio, e `secondBrainOverviewLanded` decide se a escrita chegou ao fim mesmo assim: a visão geral que volta tem de estar em dia e ter sido escrita em outro momento que a que estava na tela. Aí eles a mostram e descartam o erro.

No web a página é `/second-brain`, uma rota lazy dentro do shell protegido. Ela fica em segundo lugar na sidebar, logo abaixo do dashboard, e em primeiro na folha de Mais da barra inferior numa tela do tamanho de um celular. O prompt do assistente lista `/second-brain` entre as páginas do app, então o assistente pode criar links para ela.

## Privacidade e direitos sobre os dados

O que chega ao provedor de IA, e quando, está descrito acima: nada desta página antes da primeira visão geral, depois as fontes ligadas, as linhas do perfil, as anotações e as respostas. O passo três acrescenta a isso os fatos da semana, os padrões, a lista de desvio e a intenção, uma vez por semana mesmo com a página fechada, e `DELETE /second-brain/insight` interrompe tudo. O [tópico do agente de IA](/architecture/ai-agent) lista o Segundo Cérebro entre as funcionalidades que enviam texto ao provedor.

`GET /user/export` traz uma seção `secondBrain` com seis chaves. `weeklyReviews` tem toda revisão guardada como a API a devolve, da mais antiga para a mais nova, com o parágrafo e a intenção. `notes` tem toda anotação com o tipo e o nome da coisa, `former_type`, origem e datas. `facts` tem toda linha do perfil com tipo, origem e datas. `questions` tem toda pergunta com a resposta, da mais antiga para a mais nova, as fechadas e as que ainda esperam incluídas, já que uma resposta é algo que a pessoa escreveu e uma pergunta sobre ela é dela para ver. `insight` é a visão geral guardada com o veredito e a hora em que foi escrita, ou nulo para uma conta que nunca teve uma. `sources` lista as seis chaves com o valor em vigor, então o arquivo diz o que o Segundo Cérebro podia ler mesmo onde a pessoa nunca mexeu numa chave. O número de consultas é o mesmo, seja qual for o tamanho da conta. A chave que liga os e-mails do Segundo Cérebro é exportada com as outras preferências de notificação, como `profile.secondBrainEmails`.

Limpar as conversas do assistente deixa o perfil, as anotações, a nota antiga e as revisões da semana onde estão. Os três primeiros se apagam nesta página, e uma revisão guardada sai junto com a conta ou quando passa das 52 mantidas. Apagar a conta remove as seis tabelas pelo cascade de `users`. Os testes de exclusão colocam uma linha em cada uma e esperam não sobrar nenhuma.

Os dois e-mails são o único ponto em que os dados desta página saem por outra porta. Eles passam pelo provedor de e-mail com os nomes dos hábitos e das metas da pessoa, a porcentagem de rotina da semana e o parágrafo da revisão, e sem número de humor. É por isso que ficam desligados até a pessoa ligar, e que todos levam o link de cancelamento.

No dispositivo, nada da página chega ao Redux, então nada dela é persistido pelo redux-persist. O web guarda dois horários em sessionStorage, o do último pedido de mais perguntas e o da última escrita da revisão.

## Testes

No backend, o `SecondBrainServiceIT` roda as regras do store contra o Postgres: os padrões, os limites, as regras das perguntas iniciais e do check-in, a posse e o vencimento pelo dia da própria conta. O `SecondBrainModelCallIT` verifica que nenhuma transação está aberta durante uma chamada ao modelo e que nada chega ao modelo antes da primeira visão geral. O `SecondBrainAiTest` cobre os cortes de tamanho, a nova tentativa e o bloco de dados, o `SecondBrainControllerTest` os códigos de status, e o `RateLimitFilterTest` o orçamento compartilhado pelas rotas que chamam modelo. O `AgentSystemPromptTest` renderiza o prompt do assistente com um perfil dentro. O `SecondBrainMemoryIT` cobre as anotações: o agrupamento, o corte em 30, a posse, as regras de coisa nova pelos caminhos reais de criação, as mudanças na exclusão e a nota antiga. O `MemoryToolsIT` cobre as três ferramentas de memória do assistente, e o `SecondBrainMemoryTextTest` a divisão da nota antiga. Os testes de exportação e de exclusão (`UserExportCompletenessIntegrationTest`, `UserExportQueryCountTest`, `AccountDeletionIntegrationTest`) cobrem as seis tabelas.

As regras do passo três são testadas nos seus limites, contra o Postgres sempre que a regra mora em SQL ou numa transação. Três testes unitários simples seguram a contagem: `SecondBrainReviewFactsTest` para os números de uma revisão, `SecondBrainPatternsTest` com um caso abaixo de cada limite e um em cima dele, e `SecondBrainDriftTest` para as três regras de desvio. O `SecondBrainCoachingIT` roda o resto contra o banco. Ele cobre a revisão de uma quinzena semeada, uma revisão escrita uma vez só por duas escritas, a semana vazia, as metas alteradas e as intenções entre duas revisões, a intenção recusada quando a semana seguinte dela já passou, a revisão vista uma vez, a posse, as 52 guardadas e as chaves das fontes. Nas perguntas, cobre as perguntas de desvio que um refill faz, a pausa de 21 dias, uma pergunta aberta barrando outra sobre a mesma coisa, o máximo de duas abertas, a exigência de a página estar em uso, a resposta de desvio deixando uma anotação, e a ordem em que as perguntas em espera abrem. Confere também que os padrões e a lista de desvio chegam iguais à página, ao resumo e à leitura do assistente.

O `SecondBrainCoachIT` exercita a passada para uma conta: nada para a conta que não usa a página, a revisão e as perguntas escritas sem e-mail quando a conta não ligou a chave, o e-mail de revisão saindo uma vez e só dentro de três dias, um endereço não verificado, um envio que falhou sendo tentado de novo, o e-mail de desvio esperando dois dias e sete entre dois, a pergunta cuja coisa deixou de estar em desvio ficando fora dele, um e-mail por passada com a revisão na frente, e o limite diário. O `SecondBrainCoachSchedulerUnitTest` cobre a hora do fuso, a flag que desliga, uma conta que falha e um fuso que não dá para interpretar. O `EmailServiceSecondBrainTest` monta os dois e-mails nos dois idiomas e confere que um nome não quebra o HTML. O `DailyBriefingSecondBrainTest` cobre a manhã mostrada só por causa desta seção e a leitura que falha. O `SecondBrainModelCallIT` ganhou o parágrafo da revisão escrito fora de transação, um modelo que falha sem deixar parágrafo, duas requisições chamando o modelo uma vez, uma resposta de desvio lida pelo modelo, toda chamada ao modelo parando depois de `DELETE /second-brain/insight`, e uma reescrita que estava em andamento naquele momento sendo descartada. O `SecondBrainServiceIT` confere a mesma coisa no store, onde uma reescrita que termina depois do desligamento não traz a linha de volta. O `AgentToolCountTest` segura a contagem de ferramentas do assistente, e os testes de exportação e de exclusão semeiam uma revisão da semana.

Nos clientes, `secondBrainRules.test.ts` e `briefingRules.test.ts` em `@beyou/state` cobrem as regras compartilhadas, o texto das metas lentas entre elas, e a página web tem o próprio arquivo de teste. O `second-brain.spec.ts` na suíte e2e exercita a API e a página, a posse e a ordem na largura de celular incluídas, e o `second-brain-memory.spec.ts` as anotações: a pergunta sobre coisa nova, a posse, a mudança na exclusão, que limpar as conversas as mantém, e o bloco de memória.

Para o passo três, as regras compartilhadas têm um teste para cada tipo de padrão e de desvio, o `secondBrainChanges.test.ts` cobre os ouvintes do aviso de atualização, e o `secondBrainApi.test.ts` confere o caminho, o corpo e o tempo de espera de cada chamada. Os dois apps testam a página escrevendo a revisão uma vez por visita e uma vez por hora, marcando como vista uma vez, e se recuperando de uma visão geral que estourou o tempo (`SecondBrain.test.tsx` no web, `second-brain-screen.test.tsx` e `second-brain-overview-recovery.test.tsx` no celular). A suíte e2e não tem como semear dias passados, então o `second-brain-coaching.spec.ts` não guarda revisão nenhuma. Ele confere que uma conta sem semana fechada não ganha revisão, a lista de revisões aceitando `limit` de 1 a 52 e respondendo 400 `INVALID_REQUEST` fora disso, os 404, uma pergunta em espera abrindo quando outra fecha e indo embora com o hábito dela, o resumo sem nada do Segundo Cérebro para a conta que nunca abriu a página, os dois estados vazios, a chave de e-mail pela página e o valor dela em `/notification/preferences`, o desligamento da IA respondendo 204 onde ela nunca esteve ligada, e uma linha que o assistente salvou aparecendo na página aberta sem recarregar, por um stream de chat simulado que informa o domínio de atualização `secondBrain`.
