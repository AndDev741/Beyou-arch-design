---
title: "Visão Geral da Arquitetura"
summary: "Como o Beyou roda em produção: quatro superfícies de cliente, uma API Spring Boot, PostgreSQL, um pipeline de imagens saindo do GitHub e o monitoramento que vigia tudo isso."
---

Este é o mapa do sistema como ele roda em produção: cada superfície de cliente, a API por trás delas, o banco de dados, como código novo chega à produção e como descobrimos quando algo quebra. O diagrama acima mostra o quadro completo; as seções abaixo percorrem cada peça.

## Stack tecnológica

| Camada | Tecnologias |
|--------|-------------|
| **Web app** | React 18, TypeScript, Vite, Redux Toolkit, Axios, react-hook-form + Zod, i18next (en/pt), Tailwind CSS 3. O caderno de estudos acrescenta o BlockNote sobre o Mantine 8 para o editor e o React Flow para o quadro de roadmap. O quadro de Ideias também é React Flow |
| **App mobile** | React Native + Expo (Android primeiro), NativeWind, TypeScript. Divide os pacotes de estado, cliente de API e i18n com o web app pelo monorepo |
| **Backend** | Spring Boot 4.1, Java 25 (virtual threads), Spring Security, JWT (auth0 java-jwt), Spring AOP, Spring AI para o chat do agente, as sugestões de onboarding, o texto do resumo do dia, a IA do caderno de estudos, o Segundo Cérebro e a checagem própria do assistente em e-mail e agenda (um único endpoint de LLM compatível com OpenAI), PDFBox e jsoup para as fontes do caderno |
| **Banco de dados** | PostgreSQL 17 em produção (um cluster CloudNativePG; os testes e as stacks locais rodam o 15), schema controlado pelo Flyway (o Hibernate valida, nunca escreve), chaves primárias UUID, cache Caffeine na frente das leituras quentes |
| **Entrega** | GitHub Actions constrói a imagem do backend para o GHCR; o Flux (GitOps) faz o rollout dela num cluster k3s de um nó; o CI faz o deploy dos builds do web e da documentação no Cloudflare Workers Static Assets com o wrangler; Docker Compose para desenvolvimento local e e2e |
| **Monitoramento** | kube-prometheus-stack (Prometheus, Grafana), Loki + Alloy, GlitchTip (compatível com Sentry) |

## Topologia de produção

A produção roda num cluster k3s de um nó cujo estado inteiro vive no Git e é aplicado pelo Flux, com a Cloudflare servindo os dois sites estáticos. O lado da aplicação são três peças, todas construídas pelo CI:

- **beyou-backend**: a API Spring Boot na porta 8099, tudo sob `/api/v1`, rodando no namespace `beyou` a partir de uma imagem no GitHub Container Registry. Pública em **api.beyouweb.com**, que o web app e as páginas da documentação chamam direto do navegador. Uma réplica, com os uploads num volume persistente.
- **beyou-web**: o build estático do web app, servido pelo Cloudflare Workers Static Assets por um Worker que não roda script nenhum. Público em **app.beyouweb.com**.
- **beyou-docs**: este site de documentação, pré-renderizado em HTML estático e servido pela Cloudflare do mesmo jeito. Público em **docs.beyouweb.com**.

O banco é o `beyou`, num cluster PostgreSQL 17 compartilhado, operado pelo CloudNativePG no namespace `data`. Fazer merge na main é o deploy. No backend, o CI publica uma imagem `:latest` nova, a automação de imagens do Flux registra o digest dela no Git e faz o rollout, e voltar atrás é um `git revert`. Os dois sites estáticos vão do próprio CI para a Cloudflare com `wrangler deploy`, e é lá também que voltam atrás. Nada no servidor escuta numa porta pública. Um Cloudflare Tunnel disca para fora a partir do servidor e entrega os hostnames públicos do cluster ao Traefik, o único ingress, que roteia por host para cada Ingress; todo namespace fica atrás de uma network policy default-deny. O [tópico de infraestrutura](/architecture/infrastructure) cobre a máquina, o cluster e os backups. Mais duas peças vivem fora do cluster: o site de marketing em **beyouweb.com** (HTML estático no Cloudflare Pages) e o app mobile, que é instalado no celular e fala com a mesma API do web app.

O conteúdo deste site de documentação tem seu próprio pipeline: o markdown e as specs OpenAPI vivem no repositório beyou-arch-design, o backend os importa para o PostgreSQL, e uma mudança de conteúdo reconstrói o site de documentação pré-renderizado e faz o deploy dele na Cloudflare.

## Monitoramento

Em produção a stack de observabilidade roda dentro do cluster como kube-prometheus-stack mais Loki, Alloy e GlitchTip; localmente um overlay do Compose responde as mesmas perguntas. Cada componente responde uma pergunta diferente:

- O **Prometheus** responde "como está o desempenho?". Ele coleta o actuator do backend na porta de management mais o host (node-exporter), cada pod e container (o cAdvisor do kubelet), o estado do próprio cluster e o banco, então internos da JVM, recursos por pod, o host e o banco ficam no mesmo painel.
- **Loki + Alloy** respondem "o que aconteceu?". O Alloy roda no nó, acompanha os logs de cada pod e os envia ao Loki. Os apps não precisam de nenhuma configuração de log, e os logs ficam guardados por 30 dias.
- O **GlitchTip** responde "o que quebrou?". O backend, o web app e o app mobile entregam erros a ele por SDKs do Sentry. Ele é público em **mnt.beyouweb.com** porque navegadores e celulares de verdade precisam alcançá-lo. Também roda os monitores de uptime e heartbeat, já que é a peça capaz de avisar um humano.

O Grafana fica em cima dos três, com dashboards carregados do Git: saúde do serviço do backend, o agente de IA, uso do produto, logs, o host e o ingress. Ele também manda por e-mail os alertas sobre a máquina e o cluster (memória, disco, pods reiniciando ou travados, alvos fora do ar), enquanto o GlitchTip fica com os da aplicação. Ele vive em **obs.beyouweb.com**, atrás do próprio login. Esses dois são as únicas superfícies públicas de monitoramento; Prometheus, Loki e os exporters não têm hostname e só são alcançáveis pelo Grafana.

## Modelo de domínio

```mermaid
erDiagram
  USER ||--o{ CATEGORY : possui
  USER ||--o{ HABIT : possui
  USER ||--o{ TASK : possui
  USER ||--o{ GOAL : possui
  USER ||--o{ ROUTINE : possui
  USER ||--o{ NOTEBOOK_PAGE : possui
  USER ||--o{ CALENDAR_TASK : possui
  USER ||--o{ QUICK_NOTE : possui
  USER ||--o{ SECOND_BRAIN_FACT : possui
  USER ||--o{ SECOND_BRAIN_QUESTION : possui

  CATEGORY }o--o{ HABIT : marcado
  CATEGORY }o--o{ TASK : marcado
  CATEGORY }o--o{ GOAL : marcado

  ROUTINE ||--o{ ROUTINE_SECTION : contem
  ROUTINE ||--|| SCHEDULE : "agendada por"

  ROUTINE_SECTION ||--o{ HABIT_GROUP : agrupa
  ROUTINE_SECTION ||--o{ TASK_GROUP : agrupa

  HABIT_GROUP }o--|| HABIT : referencia
  TASK_GROUP }o--|| TASK : referencia

  HABIT_GROUP ||--o{ HABIT_GROUP_CHECK : registra
  TASK_GROUP ||--o{ TASK_GROUP_CHECK : registra

  NOTEBOOK_PAGE ||--o{ NOTEBOOK_PAGE : "pai de"
  NOTEBOOK_PAGE ||--o{ BOARD_NODE : "quadro de"
  BOARD_NODE }o--|| NOTEBOOK_PAGE : abre
  NOTEBOOK_PAGE ||--o{ FLASHCARD : guarda
  NOTEBOOK_PAGE ||--o{ SOURCE : lê

  QUICK_NOTE |o--o| TASK : "virou"
```

### Destaques das entidades

- **User**: perfil, preferências (tema, idioma, widgets) e progressão de XP embutida (level, xp, constância).
- **Category**: agrupa hábitos, tarefas e metas via ManyToMany. Tem XP/level próprios.
- **Habit**: comportamento rastreável com importância, dificuldade, frase motivacional e progressão de XP/level.
- **Task**: como um hábito, mas pode ser única (oneTimeTask) com soft-delete via markedToDelete.
- **Goal**: baseada em alvo com currentValue / targetValue, um status (NOT_STARTED / IN_PROGRESS / COMPLETED) derivado do progresso e da conclusão, um prazo (SHORT / MEDIUM / LONG) e uma meta-pai opcional para aninhar até três níveis.
- **Routine**: base abstrata com DiaryRoutine como tipo concreto, e uma coluna routineType que escolhe a forma. Uma rotina DAILY tem seções com grupos de hábitos/tarefas no relógio; uma LIST é uma lista plana e ordenada, sem seções e sem horários.
- **Schedule**: dias da semana ligados a uma rotina.
- **Checks**: registros diários de check/skip para os grupos de hábitos e tarefas dentro das rotinas, com rastreio do XP gerado.
- **Snapshots de rotina**: uma cópia diária imutável de cada rotina, tirada por timezone por um scheduler, para que o histórico sobreviva a edições futuras da rotina.
- **Histórico de checks e XP**: registros por dia que sustentam os widgets de histórico e progresso do dashboard.
- **Tarefa do calendário**: uma tarefa avulsa numa data, com horário opcional e um lembrete. Fica fora das rotinas, paga 10 XP fixos quando concluída e continua no próprio dia, feita ou não.
- **Nota rápida**: um post-it no quadro de Ideias, uma caixa de entrada para ideias cruas. Até 500 caracteres, uma de seis cores, um lugar num quadro livre e uma ordem de empilhamento. O servidor posiciona a nota que chega sem lugar, cabem no máximo 200 no quadro ao mesmo tempo, e uma nota pode ser arquivada, e virar tarefa uma vez. Sem XP.
- **Segundo Cérebro**: o que o Beyou entende de uma pessoa, numa página. Um perfil de até 20 linhas curtas que toda conversa do assistente lê, anotações com data sobre cada hábito, meta, rotina e categoria que a pessoa pode corrigir ou apagar, as perguntas que a página fez com as respostas, uma visão geral gerada com um veredito (no rumo, à deriva ou cedo para dizer) e seis chaves para os dados que ela pode ler. Cada semana fechada ganha uma revisão com os números dela ao lado da semana anterior e uma intenção para a semana seguinte. A página também lê oito semanas de histórico de rotina atrás de padrões e diz do que a pessoa está se afastando, as duas coisas calculadas a cada leitura e sem modelo. O desvio chega à pessoa também no diálogo da manhã, e por e-mail na conta que ligou essa opção. Nada da página chega ao provedor de IA até a pessoa pedir uma primeira visão geral, e a página consegue desligar o lado de IA de novo. Sem XP.
- **Apps de fora**: uma conta do Google que a pessoa conecta ao assistente, com um nível para o Google Agenda e um nível para o Gmail (desligado, ler, ler e agir). O assistente lê eventos e e-mails a pedido. O que ele quer fazer fora do Beyou, um evento novo na agenda ou um e-mail, espera numa fila de aprovação pelo Aprovar ou Rejeitar da pessoa. Uma checagem diária opcional lê o e-mail novo e três dias de agenda e escreve um recado só quando alguma coisa merece. E-mails e eventos nunca são guardados.
- **Feedback**: relatos de feedback dentro do app, entregues com screenshots opcionais e navegáveis por um admin.
- **Caderno de estudos**: tudo é uma página, e o tópico é a página raiz. Uma página pode ter um quadro de roadmap cujos nós abrem outras páginas, flashcards num cronograma espaçado e fontes (PDF, link, texto) a partir das quais uma IA de estudo responde com citações. Um PDF enviado pelo app fica com o arquivo guardado e abre num leitor com marcações, busca e perguntas sobre um trecho. Os ciclos de estudo põem os tópicos numa fila de blocos de tempo e de objetivo, estudada volta após volta, alimentada pelos pomodoros nas páginas do tópico e pelas sessões lançadas à mão.

## Fluxo de autenticação

```mermaid
sequenceDiagram
  participant U as Usuário
  participant FE as Frontend
  participant BE as Backend
  participant GO as Google

  rect rgba(59, 130, 246, 0.25)
  U->>FE: 🔑 Login com email + senha
  FE->>BE: POST /auth/login
  BE-->>FE: JWT (header) + Refresh Token (cookie HttpOnly)
  FE->>FE: Guarda o JWT em memória
  end

  rect rgba(234, 88, 12, 0.25)
  U->>FE: 🔐 Login com Google OAuth
  FE->>GO: Redirecionamento de autorização
  GO-->>FE: Código de autorização
  FE->>BE: GET /auth/google?code=...
  BE->>GO: Troca o código por access token
  GO-->>BE: Perfil do usuário
  BE-->>FE: JWT + Refresh Token
  end

  rect rgba(16, 185, 129, 0.25)
  FE->>BE: 🔄 Refresh: requisição com JWT expirado
  BE-->>FE: 401 Unauthorized
  FE->>BE: POST /auth/refresh (cookie)
  BE-->>FE: Novo JWT + novo Refresh Token
  FE->>BE: Repete a requisição original
  end
```

### Detalhes dos tokens

- **Access token (JWT)**: 15 minutos, HMAC256. As requisições o carregam em `Authorization: Bearer`; o backend entrega um novo no header de resposta `X-Access-Token`.
- **Refresh token**: 15 dias, token opaco com hash em cookie HttpOnly. O token antigo é revogado a cada refresh.
- **Verificação de e-mail**: contas novas confirmam o endereço por e-mail antes do primeiro login, e podem pedir outro link se o primeiro não chegar.
- **Redefinição de senha**: token seguro por e-mail, TTL de 15 minutos, 5 minutos de espera entre pedidos. Todos os refresh tokens são revogados na redefinição.
- **Exclusão de conta**: confirmada com um código de vida curta (TTL de 15 minutos) antes de qualquer remoção.
- **Login federado (OIDC)**: todo provedor configurado em `beyou.oidc.providers` ganha um botão no login web. O cliente envia o ID token que verificou pelo PKCE, e a conta é achada pelo emissor e pelo subject do token, nunca pelo e-mail, então um provedor novo só chega a uma conta existente por um vínculo feito de dentro dela. Desligado quando nada está configurado. O [tópico de segurança](/architecture/security) tem as regras.

## Camada de API

42 controllers REST organizados por domínio, todos sob `/api/v1`:

| Grupo | Controllers | Caminhos base |
|-------|-------------|---------------|
| **Auth** | Authentication, AuthVerification | /auth/* |
| **Entidades principais** | Category, Habit, Task, Goal | /category, /habit, /task, /goal |
| **Rotinas** | Routine, Schedule, Snapshot | /routine, /schedule, /routine/snapshot |
| **Histórico** | CheckHistory, XpHistory | /check-history, /xp |
| **Modo Foco** | Focus | /focus/cycles, /focus/micro-tasks, /focus/day |
| **Diário** | Mood | /mood |
| **Calendário** | Calendar | /calendar, /calendar/tasks |
| **Quadro de Ideias** | QuickNote | /quick-notes |
| **Segundo Cérebro** | SecondBrain | /second-brain |
| **Caderno de estudos** | Notebook, NotebookBoard, NotebookCard, NotebookSource, NotebookBook, NotebookStudy, NotebookAi, StudyCycle | /notebook/* |
| **Resumo do Dia** | DailyBriefing | /daily-briefing |
| **Usuário** | User, UserPhoto, UserExport | /user, /user/photo |
| **IA** | AiAgent, Onboarding | /ai/agent, /onboarding |
| **Apps de fora** | Connections, AgentApprovals, AgentHome | /connections, /agent/approvals, /agent/home, /agent/proactive |
| **Agentes de fora** | Mcp, McpOAuth, McpAgents | /mcp, /oauth, /connections/agents |
| **Feedback** | Feedback, FeedbackAdmin | /feedback, /feedback/admin |
| **Notificações** | NotificationPreferences | /notification/preferences, /notification/unsubscribe |
| **Docs** | Architecture, Blog, Api, Project, Search, Import | /docs/* |

### Padrão de requisição/resposta

```mermaid
flowchart LR
  REQ["📥 Requisição"] --> FILT["🛡️ Filtro de segurança<br/>Validação do JWT"]
  FILT --> CTRL["🎯 Controller<br/>Validação de DTO"]
  CTRL --> SVC["⚙️ Service<br/>Lógica de negócio"]
  SVC --> REPO["💾 Repository<br/>Consultas JPA"]
  REPO --> DB[("🐘 PostgreSQL")]
  DB --> REPO
  REPO --> SVC
  SVC --> MAP["🔄 Mapper<br/>Entidade → DTO"]
  MAP --> CTRL
  CTRL --> RES["📤 Resposta"]
```

- Os DTOs de requisição são validados com Jakarta Bean Validation (@NotBlank, @Size, @Email).
- As respostas passam por classes Mapper dedicadas (entidade → DTO de resposta).
- Um handler global de exceções transforma erros em um ApiErrorResponse padronizado, com chaves de erro que os frontends traduzem via i18n.

## Gerenciamento de estado (frontend)

```mermaid
flowchart TD
  AX["Axios + Interceptor"]
  ST["Redux Store<br/>packages/state compartilhado"]
  PS["redux-persist<br/>localStorage (web)"]
  UI["Componentes<br/>React / React Native"]

  UI -->|"dispatch de actions"| ST
  ST -->|"selectors"| UI
  ST <-->|"hidrata / persiste"| PS
  UI -->|"chamadas de API"| AX
  AX -->|"dispatch no sucesso"| ST
  AX -->|"401 → refresh automático"| AX
```

Os slices do Redux vivem em um pacote compartilhado do workspace (`packages/state`, 22 slices), então o web e o mobile rodam a mesma lógica de estado. O web app o envolve com redux-persist e exclui de propósito os slices de perfil, snapshot, celebration, mood, notebook, studyCycles e quickNotes, para que nenhum dado pessoal, texto de diário, anotação de estudo ou ideia caia no localStorage. O app mobile guarda a store em memória e rebusca ao abrir.

## Sistema de gamificação

```mermaid
flowchart LR
  ACT["✅ Check de hábito/tarefa<br/>na rotina"] --> XP["🎮 Calculadora de XP"]
  XP --> UXP["👤 XP do usuário<br/>+ level up"]
  XP --> HXP["💪 XP do hábito<br/>+ level up"]
  XP --> CXP["📂 XP da categoria<br/>+ level up"]
  XP --> RXP["📋 XP da rotina<br/>+ level up"]
  ACT --> STR["🔥 Constância<br/>rastreio de streak"]
```

- **XpProgress** é um componente embutível compartilhado por User, Category, Habit e Routine.
- O XP é gerado quando um hábito ou tarefa é marcado dentro de uma rotina.
- Concluir uma tarefa do calendário paga 10 XP ao usuário, e desmarcar devolve esse valor.
- O caderno de estudos paga valores fixos, uma vez cada: 15 por uma página concluída pela primeira vez, 20 por um quiz aprovado pela primeira vez, 1 por flashcard revisado até 30 por dia.
- A progressão de level segue uma tabela semeada de XP por level (XpByLevelSeeder).
- A constância (streak) rastreia dias consecutivos completados na entidade User.
- Metas concedem um xpReward fixo ao serem concluídas.
