---
title: "Componentes de UI e Estrutura de Páginas"
summary: "Como o web app se organiza dentro do monorepo: o shell compartilhado, o quarteto de componentes por entidade, o sistema de widgets, o tutorial em duas partes e o code-splitting que mantém o primeiro carregamento pequeno."
---

Este documento mapeia o frontend web: como páginas e componentes se organizam, os padrões que toda feature segue, como os widgets do dashboard e o tutorial funcionam e como o bundle é dividido. O web app vive em `apps/web` do monorepo e consome os pacotes compartilhados (state, theme, i18n, validation, icons, api) como código-fonte através de aliases do Vite.

## Rotas e o shell

```mermaid
flowchart TD
  APP["⚛️ App.tsx<br/>ThemeProvider + Router + ErrorBoundary"]
  APP --> PUB["Rotas públicas<br/>/ · /register · /forgot-password<br/>/reset-password · /auth/verify"]
  APP --> PROT["ProtectedRoute (rota de layout)"]
  PROT --> SHELL["Shell, montado uma vez:<br/>Sidebar · BottomNav · AgentWidget<br/>RunningTimerHub · PomodoroOwner · CalendarReminderHub<br/>QuickCaptureHub"]
  SHELL --> PAGES["/dashboard · /categories · /habits · /goals · /goals/view<br/>/tasks · /routines · /focus · /mood · /calendar · /ideas · /second-brain · /configuration · /feedback<br/>/notebook · /notebook/review · /notebook/:pageId<br/>/notebook/:pageId/board · /notebook/:pageId/study<br/>/notebook/cycles · /notebook/cycles/new<br/>/notebook/cycles/:cycleId/edit · /notebook/cycles/:cycleId/history"]
  PROT --> ADMIN["AdminRoute → /admin/feedback"]
```

Todo componente de rota é lazy, incluindo o próprio AdminRoute, então usuários comuns nunca baixam o portão de admin nem suas chamadas de API. Dois Suspense apanham esses chunks, e onde cada um fica importa. O do `App.tsx`, com spinner de tela cheia, serve as rotas públicas. O de dentro do `ProtectedRoute`, com um spinner do tamanho da página, envolve só o outlet, então uma página carregando pela primeira vez pode apagar a área da página e nada mais. Durante um tempo só existia o de fora, e a primeira visita a qualquer página escondia o shell inteiro enquanto o chunk descia. O React desmonta os layout effects quando um Suspense esconde conteúdo, e o framer-motion guarda o estado da animação num deles, então um painel do assistente fechado nesse mesmo tick (que é o que os links internos do agente fazem) perdia a animação de saída e voltava com opacidade total com o widget já achando que tinha fechado. A bolha desenhava por cima do chat e o Escape não fazia nada. No boot, o `useSilentRefresh` segura o app em um estado de "checando" até o cookie de refresh ser trocado por um token, e é isso que evita um flash de 401s ou um pulo para o login no reload.

O shell monta uma vez dentro da rota de layout protegida: a Sidebar colapsável do desktop (ordem: Dashboard, Segundo Cérebro, Categorias, Hábitos, Tarefas, Rotinas, Metas, Calendário, Caderno, Ideias, Diário, com Feedback e Config no rodapé), o BottomNav do celular (Dashboard, Rotinas, o Assistente no slot central, que abre o painel do assistente, Hábitos e uma folha de Mais com o resto, com o Segundo Cérebro em primeiro e Calendário, Caderno e Ideias incluídos) e o AgentWidget flutuante, a bolha que abre o painel do assistente como coluna lateral ou em tela cheia. O assistente não tem página nem item de navegação; `/assistant` é um endereço que cai no dashboard com o painel em tela cheia. Ao lado deles ficam o hub flutuante do timer de foco, o dono que termina um pomodoro em andamento esteja a pessoa onde estiver, o hub de lembretes do calendário, que não renderiza nada, e a captura rápida do Alt+N, que não renderiza nada até o atalho ser apertado. Páginas não renderizam header próprio; um PageHeader compartilhado é o bloco de título. Itens de navegação carregam âncoras `data-tutorial-id` para o spotlight do tutorial.

As páginas de autenticação evitam o registro de ícones de propósito, mantendo os chunks de ícones e emojis fora do primeiro carregamento sem login.

## Organização de componentes

```
src/
  pages/        uma pasta por rota, testes ao lado
  components/   pastas por domínio (agent, categories, dashboard, goals,
                habits, routines, tasks, tutorial, widgets, ...)
  ui/           primitivos do design system, sem conhecimento de domínio
  hooks/  context/  lib/  services/  redux/  utils/
```

A camada `ui/` guarda os primitivos: Card, Chip, Ring, XpBar, XpSparkline, StatTile, SegmentedControl, IconButton, IconTile, CheckStrip, GhostAdd, BeyouIcon, PageHeader. Componentes de domínio compõem esses. O Modal compartilhado é um portal com focus trap de verdade: ciclo de Tab, restauração de foco ao fechar, Escape e aria-labelledby, e todo diálogo do app renderiza por ele.

### O quarteto por entidade

Toda entidade de domínio (categoria, hábito, tarefa, meta, rotina) segue o mesmo padrão de quatro partes:

| Parte | Papel |
|-------|-------|
| createX / editX | Invólucros finos de modal que escolhem o modo do formulário |
| XForm | O formulário react-hook-form compartilhado, um por entidade |
| xBox | O card expansível de um item, com ações de editar e apagar |
| renderXs | A grade responsiva que mapeia a lista |

Os formulários validam por schemas zod que vivem no pacote compartilhado de validação, escritos como fábricas que recebem a função de tradução, então toda mensagem de validação é bilíngue por construção. Todo rótulo passa por um único `FormLabel` (`FieldLabel` no mobile) que desenha a situação do campo: um asterisco na cor de destaque onde o servidor recusa o formulário sem ele, um "opcional" discreto onde pode ficar vazio, um marcador por campo e nunca os dois. As flags seguem os DTOs de requisição, não o gosto; a importância e a dificuldade de uma tarefa foram o caso que criou a regra, já que os dois clientes as exigiram por meses enquanto o servidor nunca exigiu. As regras de rotina entre campos (seções com horários sobrepostos, faixas atravessando a meia-noite) moram ao lado como funções puras que o formulário e o builder de rotina chamam. Uma rotina em lista valida por um schema próprio, não por um desvio dentro do da diária: os dois formulários guardam estados de fato diferentes, um array de seções com horário contra um array plano de hábitos e tarefas escolhidos, e um schema que aceitasse os dois não checaria nenhum direito.

## Dashboard e widgets

O dashboard compõe um card de perfil, atalhos, a rotina de hoje com seu fluxo de check-in, um trilho de metas e a área configurável de widgets.

## O diálogo de novo dia

A primeira abertura do painel num dia pode levantar o Resumo do Dia: um `Modal` partilhado na web, um `BottomSheet` no telemóvel, duas colunas a partir de `lg` e empilhadas abaixo disso, com a metade acionável à frente nos dois eixos.

A metade esquerda é a única parte em que se pode agir: os itens de ontem que não estão marcados nem pulados, cada um com o check e o skip que os endpoints de snapshot já oferecem. Pular fica fora dessa lista porque é uma resposta que o usuário já deu; aparece antes na linha de resumo. Dois estados vazios diferentes partilham o espaço e não podem ser juntos num só, porque um dia que o usuário fechou e um dia em que nada estava marcado não são o mesmo resultado e só o primeiro merece o destaque. Dias mais antigos ainda recuperáveis ficam atrás de uma dobra, já que o painel é sobre ontem e sete dias de atraso todas as manhãs é como se ensina alguém a fechar um diálogo sem o ler.

A metade direita são duas páginas atrás de um paginador: o que hoje traz, depois como correu ontem. **Nada a mexe sozinha, e um temporizador aqui seria pior do que na maioria dos painéis.** O texto chega de um LLM quando chega, portanto quem acabou de começar a página é quem tem mais probabilidade de ser tirado dela. O paginador é por isso a única coisa que muda a página, e são dois separadores com nome e não bolinhas: o usuário precisa de saber que pode ir a outro lado, não só onde está, e duas palavras dizem-no onde duas circunferências não dizem.

A página de hoje termina em para onde o usuário está indo. Até três metas abertas, as mais perto da data de um lado ou do outro, cada uma com uma barra de progresso, uma marca onde uma linha reta do início ao fim diz que a meta devia estar hoje, e uma linha de ritmo escrita a partir do veredito do servidor: atrás, com a quantidade que ainda leva lá, no ritmo, uma meta batida que só precisa ser marcada como concluída para pagar o XP, ou uma data que chegou antes. A frase é escolhida no `@beyou/state` (`goalPaceMessage`), para as duas apps não descreverem a mesma meta de dois jeitos. A quantidade é por dia quando a meta pede pelo menos uma unidade por dia. Uma meta mais lenta recebe a quantidade por semana ou por mês quando o tempo que falta cabe dois desses períodos, e nos outros casos diz quanto falta e em quantos dias ("5 em 9 dias"). Doze livros num ano apareciam como "0 livros por dia", e uma entrevista em quinze dias como "3 Entrevista por mês". Uma meta com alvo de um (`ONE_TIME`) não mostra frase de ritmo nem marca na barra. A página do Segundo Cérebro escreve as metas dela com a mesma função. Logo abaixo fica o "Como você está hoje?", os mesmos cinco rostos do widget do painel, gravando pelo mesmo PATCH que não toca no diário; a nota só aparece depois de a entrada de hoje carregar, já com o que estiver escrito, para uma linha rápida aqui não substituir uma maior escrita no telemóvel. A página de ontem mostra o rosto e o diário de ontem, cortado atrás de "Ler tudo", com uma linha dizendo que o resumo escrito nunca o vê, o que é verdade porque o cliente lê a entrada na API de humor e a resposta do resumo nunca a carrega. Marcar itens no diálogo não recarrega o painel a cada vez: a recarga são seis leituras de lista, um ontem comprido esgotava o orçamento de leitura, e agora ela corre uma vez, ao fechar, se algo mudou.

Desde o passo três do Segundo Cérebro o diálogo tem mais uma seção compacta abaixo das duas metades dele, desenhada só quando o valor `secondBrain` do resumo vem preenchido e com alguma coisa dentro. O título dela é "Do seu Segundo Cérebro". Uma revisão da semana ainda não lida aparece como "Sua semana fechou. A revisão está pronta para ler.", cada coisa de que a pessoa está se afastando é dita em palavras logo abaixo, e um link só, "Abrir o Segundo Cérebro", leva à página. O link fecha o diálogo antes, e assim o resumo fica registrado como visto antes de a página abrir. O texto vem das funções compartilhadas que a página do Segundo Cérebro usa, então o diálogo e a página descrevem o mesmo desvio do mesmo jeito. Um campo preenchido também basta para o diálogo abrir numa manhã sem mais nada a dizer.

A lista de dias anteriores é agrupada por dia, com a data como cabeçalho e o dia a expirar assinalado. Uma linha ali traz o nome da secção e quanto vale marcá-la agora, e nenhum dos dois responde à pergunta para a qual o painel existe. "Fiz isto?" é uma pergunta sobre um DIA: as pessoas lembram-se da segunda-feira passada, não de um hábito solto de uma. Agrupado em vez de carimbar a data em todas, porque uma semana de rotina cheia são dezenas de itens e as mesmas seis datas repetidas pela lista abaixo são ruído a ler por cima em vez de estrutura a percorrer. A lista do próprio ontem não precisa de nada disso, já que todas as linhas dela são de ontem e o cabeçalho já o diz.

Fechar é um clique, e um clique perto da borda de um modal é fácil de dar antes de o ter lido. Por isso o ecrã de configuração traz um botão "Ver o resumo de hoje", que leva o usuário ao painel com o diálogo aberto à força. Esse pedido ganha ao "já foi visto" e ao "fechado nesta sessão", porque esses existem para impedir que o diálogo apareça sem ser pedido e isto é o contrário. Não ganha ao "não há nada para dizer": a resposta a pedir um resumo vazio é o painel, não um modal vazio. Reabrir deixa de propósito o `seenAt` do servidor em paz. O dia FOI reconhecido, e limpar a coluna reabriria o diálogo nos outros aparelhos da pessoa, o que ninguém pediu.

Se o diálogo abre sequer é decidido no `@beyou/state`, não em cada app. Fica fechado quando o servidor diz que o dia já foi reconhecido, quando não há nada que valha a pena dizer, enquanto qualquer fase do tutorial é dona do ecrã, e depois de o usuário o ter fechado nesta sessão. Também só é montado enquanto deve estar visível, para que um formato de resposta que ninguém esperava não possa chegar a um render no ecrã inicial da app.

## Metas: a árvore e a vitrine

A página de metas agrupa as submetas debaixo da meta principal por defeito, com a lista plana a um toque de distância. Um card com submetas traz um chip "n/m submetas", uma segunda barra fina com a média do progresso das filhas e uma dobra que as lista como linhas compactas com o seu próprio stepper, cujo contador abre o mesmo diálogo de quantidade da meta principal (somar ou tirar qualquer valor, não só um); quando todas as filhas estão concluídas o card oferece completar o pai, porque isso continua a ser a única coisa que paga o XP dele. A pesquisa e o deep link olham através da hierarquia: um acerto numa submeta mantém a meta principal na página, esbatida quando só passou por causa da filha. O seletor "Meta principal" do formulário é pré-filtrado com a mesma regra que o servidor impõe (não ela própria, não uma descendente, três níveis), e "Adicionar submeta" num card abre-o já com o pai, as categorias e o prazo dele preenchidos. Apagar um pai avisa que as filhas passam a metas principais. Arquivar é a saída mais suave: a ação Arquivar de um card guarda a meta com as submetas, um aviso diz quantas foram junto, e o filtro de status ganha a visão Arquivadas (com a contagem), onde cada card mostra o progresso congelado e um botão Restaurar no lugar do stepper. O visualizador, a linha do tempo do dashboard e os seletores de pai só enxergam metas ativas.

`/goals/view` é a mesma meta, uma de cada vez: uma camada `fixed inset-0` por cima do shell, como o Modo Foco, com Escape como saída. Cada slide dá à motivação o espaço que o card nunca teve, um anel de progresso grande, o prazo em dias restantes, as categorias, o mesmo stepper e botão Completar do card, e as submetas como uma lista. O baralho tem duas disposições, escolhidas ao lado da ordenação e guardadas por dispositivo em `viewFilters.goalsViewerLayout`. Agrupada, a predefinida, percorre só as metas principais: uma submeta nunca é um slide próprio, tocar nela abre-a inteira por cima do slide da meta pai (com o seu anel, stepper, Completar e submetas), e um controlo de voltar, ou o back do browser, devolve à meta pai; o contador de posição continua a contar metas principais. Lista é a disposição antiga, cada meta como slide próprio, submetas incluídas. A ordenação é por status por defeito (em progresso, depois não iniciadas, depois concluídas), ou por categoria, prazo, progresso ou nome, guardada por dispositivo em `viewFilters.goalsViewer`; as setas e o teclado percorrem o mesmo baralho, e `?goal=` abre num slide dado, ou no slide da meta pai com a submeta aberta quando o baralho está agrupado. A app mobile tem o mesmo ecrã na raiz do router, fora do grupo de abas, pela mesma razão que o ecrã de foco vive lá: a barra inferior é irmã dos ecrãs, não uma sobreposição, e um ecrã dentro do grupo não a consegue esconder.

Os ecrãs do Modo Foco (`/focus`, e a rota `focus` na raiz do router no mobile) seguem duas regras que o dashboard já guarda. Um check paga à vista: o passo do Ultra Foco mostra o XP que a conclusão rendeu, lido da própria resposta do check e não da store, porque o slice de rotina não traz um `xpGenerated` novo para um item desmarcado e marcado outra vez, e nunca actualiza os itens de uma rotina em lista. Pulado tem o seu próprio aspecto: o botão Concluir de um item pulado perde a cor de destaque, e um olhar distingue pulado de pendente. O fim do pomodoro é anunciado, nas duas plataformas, pelos dois interruptores guardados nos ajustes do foco: um apito curto sintetizado (web) ou o som da própria notificação (mobile), e uma notificação do sistema cuja permissão é pedida no primeiro arranque de um ciclo, nunca no boot, e cuja recusa só deixa o timer mais silencioso. Na web o apito é armado no relógio de parede no momento em que o ciclo arranca, porque uma aba em segundo plano reduz o tick a cerca de uma vez por minuto, e o contexto de áudio é criado dentro do clique de arrancar para a política de autoplay do browser deixar o primeiro ciclo soar.

A identidade dos widgets é estado compartilhado: a lista de ids vive no pacote de state (worstArea, constance, constanceHeatmap, betterArea, dailyProgress, fastTips, levelProgress, categoryBalance, moodWeek, studyToday, calendarToday), e os dois apps a leem. Quatro renderizam em largura cheia. Um componente fábrica mapeia id para componente, então adicionar um widget é uma entrada no mapa mais uma na lista compartilhada. O mapa do mobile é um `Record<WidgetId, …>` exaustivo, então um id novo quebra o build do mobile até o mobile o implementar. Isso é de propósito: a alternativa é um widget sobre o qual as duas plataformas discordam.

A maioria dos widgets recebe os dados do dashboard. Quatro buscam os próprios. O heatmap de constância, a semana de humor e o hoje no calendário leem, cada um, um intervalo de datas que mais nada na página precisa, e o `studyToday` lê o dia dos ciclos de estudo do mesmo slice da store que o card de Hoje do caderno, então um bloco fechado num está fechado no outro. Os quatro são opcionais, então quem não os usa não deve pagar o pedido. Um widget que busca sozinho deve à coluna uma altura estável enquanto carrega: o `moodWeek` desenha a forma da semana com círculos de espera e um atributo `data-loading` em vez de escolher entre as suas duas vistas, porque escolher cedo pintava uma semana inteira de dias vazios e depois saltava, duas vezes, para quem ainda não tinha marcado o dia. Os seus dois estados são as cinco carinhas quando o dia ainda não está marcado e, depois de estar, sete dias desenhados com a carinha de cada um. São os mesmos ícones da escala e da grelha do mês, para os três sítios onde um humor aparece o dizerem da mesma maneira. Um dia que ninguém registou não tem carinha, por isso mantém um círculo apagado, que é também o que segura a altura da linha numa semana com falhas.

A seleção mora na Configuração: uma lista com arrastar-para-reordenar que salva sozinha a cada mudança, empurrando a nova ordem para o backend e o Redux juntos, e sem gravar nada no Redux quando o servidor recusa. No celular, o dashboard renderiza os widgets em um carrossel de snap-scroll, um por tela, para widgets novos nunca empurrarem a rotina de hoje para baixo da dobra.

## O diário

A `/mood` é uma página comum dentro do shell, e a única cujo conteúdo é algo que a pessoa
escreveu em vez de algo que o app registou. Quatro blocos de cima para baixo: o dia com as suas
cinco carinhas, a caixa do diário com um botão Salvar, um calendário do mês com uma carinha por
dia registado, e os registos recentes.

A partir do `lg` são duas colunas: o dia e o seu mês à esquerda, o texto e o que foi escrito à
direita. O diário fecha, porque quem está a comparar um mês de carinhas não quer nove linhas de
caixa de texto entre ele e o calendário, e a escolha fica guardada. A grelha do mês desenha cada
dia registado com as mesmas cinco carinhas da escala em vez de um ponto colorido, para o mês se
ler na linguagem que o resto da página já fala. A lista de registos é paginada e diz onde acaba,
com um chip de filtro por nível a carregar a sua contagem, reaproveitando o padrão de chips dos
horizontes de metas do dashboard.

Um toque na carinha já escolhida deixa o dia sem registo. A escala é um conjunto de toggles e o
`aria-pressed` já diz isso, por isso des-premir tem de significar algo. Sem isso um dia podia ser
mudado mas nunca retirado, e a única saída era o ícone do lixo na lista de registos. Pergunta
primeiro quando o dia tem texto, porque remover o registo remove a nota com ele e essa é a única
coisa aqui que ninguém recupera. Um dia só com nível está a um toque de ser registado outra vez,
por isso esse passa direto em vez de abrir um diálogo sobre nada.

Quatro detalhes seguram isto, e os quatro são sobre não perder texto.

As carinhas e o botão Salvar enviam pedidos DIFERENTES. Uma carinha envia só o nível. O Salvar
envia o registo inteiro. É por isso que tocar numa carinha no widget do dashboard não apaga o
diário da manhã, já que o pedido não tem campo para ele, e o servidor impõe a mesma separação.

A caixa de texto é semeada a partir do registo guardado, com chave no dia E no próprio registo.
Com chave só no dia, semeava vazia antes de o registo do dia chegar e nunca voltava a semear, por
isso um dia com diário aparecia em branco e o Salvar apagava-o a seguir: a mesma perda de dados
que a separação em dois verbos existe para evitar, reintroduzida uma camada acima. Também recusa
substituir texto já escrito por nada, para que um registo vazio a chegar tarde não engula o que
alguém está a escrever.

**A comparação que decide tudo isso corre no corpo do efeito, nunca dentro do updater do
`setState`.** O React pode invocar um updater mais de uma vez para o mesmo estado. Enquanto a ref
do "que dia está no ecrã" era escrita lá dentro, a segunda invocação via a mutação da primeira,
concluía "mesmo dia" e devolvia o texto do dia ANTERIOR, por isso mudar de dia mantinha o registo
antigo no ecrã, pronto a ser gravado na data errada. A regra que fica é a geral: um updater tem de
ser puro, e uma ref de que uma decisão depende escreve-se uma vez, fora dele. O sintoma parecia um
render antigo e a causa não era, e foi essa parte que custou tempo. Os dois clientes tinham isto,
os dois estão corrigidos, e um teste em `StrictMode` tranca-o, por ser a única condição em que a
versão com o bug falhava.

## O calendário

`/calendar` coloca as tarefas avulsas com data ao lado do que mais cada dia tem: a rotina, as metas que terminam nele e o humor, com uma marca quando o diário tem texto naquele dia. Duas visualizações dividem a página, escolhidas num controle segmentado e lembradas por aparelho. Mês é uma grade com marcas por dia e um painel listando o dia selecionado. Semana são sete colunas com uma faixa de dia inteiro em cima e uma grade de horas onde as tarefas com horário ficam na sua hora. O dia na tela mora na URL como `?date=`, e é assim que uma notificação ou um e-mail de lembrete abre a página no dia da tarefa. Uma data que não existe, como `2026-02-31`, é recusada pelo `isIsoDay` em vez de escorregar para março.

A página pede uma visão geral por intervalo visível e guarda em estado local, e criar, editar, concluir ou apagar uma tarefa atualiza essa visão ali mesmo. A exceção é uma escrita do assistente: o chat informa o domínio `calendar`, e a página, o widget e a tela do celular leem o intervalo de novo pelo `onCalendarChange` do `@beyou/state`, um conjunto simples de ouvintes que funciona igual nas duas plataformas, já que o celular não tem `window` para disparar eventos. Uma tarefa passada que ninguém fez fica no seu dia, marcada como não feita. A rotina de um dia passado mostra como ele foi ("Manhã, 7 de 9"), e um dia futuro mostra a rotina que a agenda daquele dia da semana atribui, sem contagem. O diálogo da tarefa usa o `Modal` compartilhado: título, data, horário opcional, a antecedência (na hora, 15 ou 30 minutos, 1 ou 2 horas, ou 1 dia antes) e uma nota opcional. Nada na página calcula horário de lembrete. Toda tarefa volta com o `notifyAt` já resolvido pelo servidor.

**Os lembretes no navegador** vêm do `CalendarReminderHub`, montado uma vez no shell autenticado ao lado dos componentes do timer de foco e sem renderizar nada. Ele só trabalha quando duas travas estão abertas: o navegador concedeu notificações, e a chave `reminderWeb` da conta está ligada. Aí ele consulta `/calendar/tasks/upcoming` ao montar, a cada dez minutos, quando a aba volta a ficar visível e sempre que uma escrita no calendário é anunciada, nesta aba ou em outra. Arma um timer por lembrete do próximo dia e mostra na hora um que foi perdido há menos de uma hora. O localStorage lembra quais lembretes já apareceram, pela chave id da tarefa mais instante, então uma segunda aba ou um reload não mostra o mesmo duas vezes, e uma tarefa movida ganha um novo. Um clique abre o calendário no dia da tarefa e manda a confirmação que segura o e-mail. Uma notificação pode ficar parada na bandeja do sistema enquanto a tarefa é movida, concluída ou apagada, então cada consulta derruba as que o servidor já não lista, e um clique só confirma quando uma olhada nova na lista ainda tem aquele lembrete exato. Senão um cartão velho cancelaria o lembrete novo da tarefa movida. Não há service worker: com todas as abas do Beyou fechadas nada aparece, e o e-mail cobre esse caso.

**As configurações** ficam num cartão de Lembretes na página de configuração, ao lado da chave do e-mail de engajamento e independente dela: notificações do navegador, e-mails de lembrete e o horário padrão para tarefas sem horário. O pedido de permissão sai de um clique, o único lugar em que os navegadores deixam, e o cartão diz em que pé está a permissão neste navegador.

**O widget do dashboard**, "Hoje no calendário", lista as tarefas do dia com uma caixa de marcar cada e leva à página. Fica desligado até alguém adicioná-lo nas configurações de widgets, já que as tarefas do calendário ficam na página do Calendário a menos que alguém peça. Ele lê o dia que o servidor chama de hoje, então um fuso de perfil diferente do aparelho ainda cai no dia certo. A caixa dele e a da página dividem o mesmo hook de conclusão, então os dois não têm como pagar XP diferente.

O celular tem a mesma tela, como grade do mês ou faixa da semana com o dia selecionado embaixo, mais o widget e uma seção de Lembretes com a chave do e-mail e o horário padrão. Ele ainda não mostra notificação nenhuma, e a tela diz isso. A mesma entrega consertou o mês do humor no celular, cujas células agora crescem até a largura que recebem em vez de ficarem pequenas dentro de um cartão grande.

## O caderno de estudos

O caderno acrescenta nove rotas. `/notebook` é a home: o card de Hoje dos ciclos de estudo no topo, cards de tópico com uma miniatura de cada quadro, "Continuar", as revisões do dia e os tópicos arquivados recolhidos no fim. `/notebook/:pageId` é uma página com a árvore, as anotações e o quadro desenhado ali onde está o bloco "Quadro de roteiro". `/notebook/:pageId/board` e `/notebook/:pageId/study` cobrem o shell como o `/focus` faz, uma para navegar num quadro e outra para a sala de estudo. `/notebook/review` é uma sessão de revisão, com atalhos: Espaço mostra a resposta e de 1 a 4 avalia. `?topic=` a restringe aos cartões de um tópico. As outras quatro são dos ciclos de estudo e ficam dentro do shell: `/notebook/cycles` para os ciclos e os blocos deles, `/notebook/cycles/new` e `/notebook/cycles/:cycleId/edit` para o editor, e `/notebook/cycles/:cycleId/history`. São segmentos estáticos, então ganham de `/notebook/:pageId`.

O editor é o BlockNote sobre o Mantine 8 (o Mantine 9 quer React 19), com tema pelas mesmas variáveis CSS de todo o resto, e salva sozinho 900 ms depois da última mudança. O quadro é React Flow, e o "Organizar" põe os nós de volta numa grade de três por linha. Um hook só, `useBoard`, atende o quadro embutido e o de tela cheia, e toda escrita chega ao store pela resposta do servidor, menos o arrasto, que é desenhado antes e salvo depois. O [tópico do caderno de estudos](/architecture/study-notebook) cobre o modelo por baixo de tudo isso.

## O quadro de Ideias

`/ideas` é uma caixa de entrada para ideias cruas, desenhada como post-its num quadro livre. Fica dentro do shell mas desliga o espaçador inferior do desktop, então o quadro ocupa a página toda. Um campo de captura fica fixo em cima dele: Enter salva a ideia e Shift+Enter começa uma linha nova, como numa caixa de chat, e o servidor acha um lugar livre para a nota. Um clique duplo num pedaço vazio do quadro escreve a nota ali mesmo. O cabeçalho conta as notas contra o limite de 200 e tem "Organizar", "Ver tudo" e as arquivadas.

O quadro é React Flow (`@xyflow/react`, que já era dependência por causa do quadro do caderno) com um tipo de nó próprio, o post-it, desenhado no tamanho fixo de 200 por 160 com que o servidor posiciona as notas, então a nota aparece e cabe na tela antes de o React Flow medi-la. O store é a verdade, e o quadro guarda uma cópia local só para o arrasto andar suave antes de ser salvo. Uma soltura vai primeiro para o store e é salva depois por `PUT /quick-notes/layout`, com o `z` do `dropPosition` compartilhado, então a nota solta vem para a frente do mesmo jeito em todo cliente. As setas do teclado empurram uma nota focada pelo teclado, e uma sequência de toques é salva uma vez só, 400 ms depois do último. Clique duplo numa nota, ou Enter nela, edita o texto no lugar; Escape desfaz, e Ctrl+Enter ou sair do campo guarda. As amostras de cor, "Virar tarefa" e "Arquivar" ficam na nota. Um movimento ou uma edição que o servidor recusa faz o quadro ser lido de novo, porque depois de uma recusa ninguém sabe ao certo o que o servidor tem. As cores das notas vêm do `noteColors` do `@beyou/state`, com um jogo claro e um escuro, nunca de hex num componente.

"Virar tarefa" abre o `TaskForm` de sempre dentro do `Modal` compartilhado, preenchido pelo `quickNoteTaskPrefill`, com o envio apontado para `POST /quick-notes/{id}/task`. Um pedido só cria a tarefa e arquiva a nota, então uma tarefa que falha deixa a nota no quadro e uma tarefa que salva tira a nota dele. As arquivadas ficam num painel sobre o quadro (uma coluna à direita no desktop), lido toda vez que abre, já que o assistente ou outra aba pode ter arquivado algo nesse meio-tempo, com restaurar e um apagar que pede confirmação.

**Alt+N** captura uma ideia de qualquer página logada. O `QuickCaptureHub`, montado uma vez no shell e sem renderizar nada até lá, abre um diálogo pequeno de "Nova ideia" com o mesmo campo de captura, e um toast diz para onde a nota foi. Em `/ideas` o atalho só foca o campo que já está ali. Ele confere a tecla física (`code`), porque num Mac o Option+N é uma tecla morta e uma checagem pelo caractere nunca dispara. Fica fora dos campos de texto de propósito, já que o Option+N também é como um Mac com layout americano digita o til de "não", e não faz nada enquanto outro diálogo está aberto.

O celular tem o mesmo quadro sem nenhum módulo nativo novo. O `react-native-gesture-handler` não é dependência direta, então o quadro roda no `PanResponder` do próprio React Native com shared values do reanimated. Os gestos moram numa pequena máquina de estados sem React dentro (`boardGestures.ts`), que os testes conduzem com pontos simples: um toque rápido abre a folha da nota, um dedo andando move o quadro, um dedo parado numa nota por 250 ms levanta a nota e a arrasta, e dois dedos dão zoom de pinça entre 0,4 e 1,6. O campo de captura mantém o teclado aberto depois do Enter, então três ideias seguidas são três Enters. A folha edita o texto e a cor, arquiva e passa para o formulário de tarefa do mobile preenchido do mesmo jeito.

## O Segundo Cérebro

`/second-brain` é a página que diz se a pessoa está no rumo ou à deriva. Um pedido, `GET /second-brain`, desenha os doze blocos, e um esqueleto com o formato da própria página segura o layout enquanto carrega. De `lg` para cima são duas colunas: a visão geral, a lista de desvio, a revisão da semana, os padrões, as metas, as rotinas, as áreas e a memória à esquerda, para ler, e as perguntas, o perfil, a nota antiga e as fontes à direita, para responder e decidir. Abaixo de `lg` os invólucros das colunas se dissolvem e os blocos são posicionados por `order` numa coluna só: a visão geral, a lista de desvio, a revisão da semana, os padrões, as perguntas, as metas, as rotinas, as áreas, o perfil, a nota antiga, a memória e as fontes. As perguntas ficam em quinto lugar, atrás dos blocos que contam como as semanas foram.

O `useSecondBrain` guarda em estado de componente tudo o que a página lê e escreve. Ele pede mais perguntas por conta própria no máximo uma vez por visita, e só quando o `secondBrainRefillIsDue` compartilhado diz que está na hora. Reescreve uma visão geral que existe e está vencida uma vez por visita, e é assim que o veredito que a pessoa lê nunca é o de ontem. Uma primeira visão geral nunca é pedida automaticamente: o bloco mostra "Escrever minha visão geral" com o aviso de privacidade de IA ao lado, já que é nesse botão que a pessoa aceita que os dados dela vão para o provedor. As duas guardas são refs, então a montagem dupla do React em desenvolvimento não dispara nenhum dos dois pedidos duas vezes. O passo três trouxe um terceiro pedido do mesmo tipo: quando a leitura da página informa `reviewDue`, o hook pede a escrita da revisão da semana, uma vez na visita e no máximo uma vez por hora, e põe o resultado na tela. A hora fica em sessionStorage, então sair da página e voltar não pede de novo. Ele também marca uma revisão como vista uma vez, na primeira vez em que mostra uma com `seenAt` nulo, e faz o mesmo com uma semana anterior à qual a pessoa volta. Quando a escrita de uma visão geral falha, o hook lê a página de novo em silêncio e deixa `secondBrainOverviewLanded` julgar o que voltou: uma visão geral em dia, escrita em outro momento que a que estava na tela, é mostrada, e o erro é descartado. Isso cobre o pedido que estourou o tempo no cliente depois de o servidor já ter terminado de escrever.

O bloco de perguntas mostra uma pergunta por vez com uma caixa de texto embaixo. Depois de uma resposta ele mostra o que foi salvo no perfil, e num check-in, numa pergunta de acompanhamento ou numa pergunta de desvio oferece "Deixar o assistente agir", que abre o painel do assistente numa conversa nova com a pergunta e a resposta como rascunho no campo de texto (`openAgentPanelWithDraft`). O rascunho fica guardado no módulo do bus porque o painel é um chunk lazy: na primeira abertura ele ainda não existe para ouvir um evento, então pega o rascunho quando monta. Nada é enviado até a pessoa enviar. Quando uma resposta deixou anotações nas coisas da pessoa, o bloco as lista e a página recarrega, porque a memória é agrupada no servidor.

O bloco de memória (`MemoryBlock`) mostra as coisas de cada categoria como cartões, cada um com as suas anotações da mais antiga para a mais nova, as datas e de onde vieram, e uma etiqueta numa coisa que foi apagada. Uma anotação é editada no lugar pelo mesmo `LineForm` das linhas do perfil, e apagada na hora, como uma linha do perfil. O bloco da nota antiga (`OldNoteBlock`) só aparece enquanto a conta ainda tem algo da nota que o assistente guardava escondida: cada linha pode ir para o perfil ou ser apagada, e apagar o resto pede confirmação. O [tópico do Segundo Cérebro](/architecture/second-brain) cobre as regras por baixo da página.

Três blocos vieram com o passo três. Numa tela larga eles ficam na coluna de leitura, logo depois da visão geral. Em coluna única, numa tela estreita e no app de celular, o bloco de desvio continua abaixo da visão geral, as perguntas vêm em seguida, e a revisão da semana e os padrões vêm depois delas. O bloco de desvio só aparece quando há algo em desvio, e diz cada item em palavras com "Falar com o assistente" ao lado. O bloco da revisão da semana mostra o intervalo de datas da semana, a porcentagem de rotina ao lado da semana anterior, e sete barras de dia. Abaixo delas vêm os itens que escaparam, os que se mantiveram e os que se recuperaram, as metas, as áreas que mudaram, o humor quando a semana tem, o parágrafo do modelo quando existe, e "Antes da semana começar você disse" com a intenção anterior. O bloco termina num campo de 200 caracteres para a intenção da semana seguinte. Os botões de anterior e próxima percorrem as semanas passadas, as doze mais recentes, buscadas na primeira vez em que são usados. O bloco de padrões desenha as porcentagens das oito semanas e depois cada padrão em palavras, de novo com "Falar com o assistente". As barras e o gráfico são SVG simples coloridos pelas variáveis do tema, sem biblioteca de gráficos. A revisão tem um estado vazio para a conta cuja primeira semana ainda não fechou. Os padrões têm dois, um para a conta sem histórico de rotina nas oito semanas e outro para semanas com histórico em que nenhum padrão se destaca.

"Falar com o assistente" usa o mesmo mecanismo de rascunho das perguntas (`openAgentPanelWithDraft`): uma conversa nova com uma mensagem pronta sobre aquele padrão ou item de desvio, e nada enviado até a pessoa enviar. O caminho inverso também existe. Quando o assistente grava algo na memória, o chat informa o domínio `secondBrain` e o `useAgentRefresh` manda a página aberta se ler de novo, então a linha nova do perfil ou a anotação nova aparece sem recarregar.

O bloco de fontes ganhou dois controles. A chave dos e-mails diz numa linha o que é enviado, o fechamento da semana na segunda e uma pergunta quando a pessoa se afasta, e que vai para o endereço da conta. A mesma chave aparece na página de configuração, ao lado da chave dos e-mails de engajamento. "Desligar a IA nesta página" só aparece enquanto existe uma visão geral, pede confirmação no `Modal` compartilhado, e diz o que para e o que fica. O celular pergunta num modal próprio (`AiOffDialog`).

## O tutorial, em dois sistemas

O onboarding é uma máquina de fases persistida em localStorage, com valores validados por whitelist na leitura:

```
intro → ai-onboarding → dashboard → categories → habits-dashboard → habits
→ routines-dashboard → routines → routines-summary → config-dashboard → config → done
```

Dois sistemas distintos andam sobre essa máquina:

- **O modal de introdução**: sete cards de conceito (categorias, hábitos, tarefas, rotinas, metas, o diário e o caderno de estudos) e depois uma bifurcação: seguir o assistente de onboarding com IA ou o tour manual. O diário e o caderno ganham um card mas não um passo de destaque, porque o tour depois da bifurcação percorre as páginas que uma primeira rotina precisa.
- **O tour de spotlight**: cada passo nomeia um seletor CSS, uma posição e uma ação (clicar ou observar). O localizador pega o primeiro alvo visível, o que permite que a sidebar do desktop e a folha de Mais do celular dividam as mesmas definições de passos, e o tooltip se prende à viewport. Cada página tem um hook dono dos seus passos e transições de fase.

O assistente de IA percorre cinco passos (categorias, hábitos e tarefas, rotina, metas, resumo), buscando sugestões tipadas do backend e criando entidades reais passo a passo pelos endpoints REST comuns. O progresso persiste em localStorage só como passo-mais-referências-criadas; as sugestões em si deliberadamente não persistem, então um reload rebusca em vez de criar em dobro. As criações consultam a conta antes e pulam um nome que já esteja lá, o que evita que o Tentar novamente do banner de erro some uma segunda cópia de tudo o que a tentativa falha já tinha conseguido criar. Uma falha agora diz de que tipo é: uma chamada de sugestão que falhou mantém a tela de IA indisponível, enquanto uma escrita de entidade recusada nomeia o que quebrou, mostra o motivo do servidor e lista o que o assistente já salvou.

## Feedback de gamificação

Três peças transformam um check de rotina em progresso visível:

- **XpFloat**: um chip de "+N XP" que sobe sobre o item marcado por um segundo, guiado pelo xpGenerated real da resposta do check. Com movimento reduzido, ele só esmaece no lugar.
- **CelebrationOverlay**: um overlay global drenando uma fila FIFO de celebrações (level-ups e marcos de streak), fechando sozinho em quatro segundos, dispensável por clique ou Escape.
- **O fluxo RefreshUI**: respostas de check carregam um payload RefreshUI, e uma função compartilhada de aplicação atualiza os slices de perfil, categorias, hábito e rotina em uma passada, decidindo no caminho se uma celebração entra na fila. Os detalhes vivem no [tópico de Redux e dados](/architecture/redux-data).

A frescura dos dados fica com uma política compartilhada de auto-refresh com três gatilhos: voltar para a aba, o dia local virar e um intervalo de cinco minutos enquanto visível. Voo único, silenciosa em falha e totalmente pausada com a aba escondida ou uma animação de check no meio. Um refresh troca a lista no Redux por objetos novos para as mesmas linhas, então um formulário nunca deve se preencher de novo pela identidade de um objeto. O formulário de criar meta aberto por "Adicionar submeta" fazia isso, e cada volta para a aba apagava o que já tinha sido digitado. Agora os formulários pegam da lista uma vez por abertura, pelo id, e nunca por cima de um campo que a pessoa já preencheu.

## Code splitting

Laziness por rota mais cinco chunks manuais, em uma ordem que importa:

| Chunk | Conteúdo | Por quê |
|-------|----------|---------|
| icons-base | react-icons | O peso opcional mais pesado |
| telemetry | SDK do Sentry | Precisa casar antes da regra de forms: o SDK traz um arquivo com "zod" no caminho. Some por completo em builds sem DSN |
| motion | framer-motion | Só necessário depois do login |
| forms | react-hook-form, resolvers, zod | Só páginas cheias de formulário |
| vendor | react, router, família redux | A base estável |

O editor e o quadro do caderno de estudos (BlockNote, Mantine, ProseMirror, React Flow) ficam sem nome de propósito. Um chunk nomeado vira a casa do primeiro helper compartilhado que o Rollup encontra nele, e aí a entrada pré-carrega o editor inteiro no boot para pegar duas funções minúsculas; deixados soltos, eles se dividem junto com as rotas lazy do caderno, e o React Flow também com a rota lazy `/ideas`.

O servidor de dev pré-empacota as dependências das rotas lazy, o editor e o quadro do caderno entre elas, porque descobri-las no meio da sessão disparava uma re-otimização e um reload completo com o app em uso.

## Convenções que valem manter

- Todo elemento interativo é um botão ou link de verdade, tiles de ícone incluídos. Os tiles do seletor de ícones eram os últimos `<span onClick>` e hoje são botões com aria-label.
- Toasts têm teto de três, posição por classe de dispositivo, com componentes próprios de fechar e ícone.
- Convites de uma vez só (como o aceno de widgets vazios) são dispensados por um hook compartilhado de flag em localStorage, sem estado improvisado.
- Arrastar e soltar usa react-beautiful-dnd atrás de um shim para o StrictMode.
