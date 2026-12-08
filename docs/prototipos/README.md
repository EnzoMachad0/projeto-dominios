# Protótipo PulsarRH

Registro das telas do protótipo de alta fidelidade produzido na issue #22. O protótipo navegável está no [Figma](https://www.figma.com/design/pD7rcKYlK7cQ0M5KidV1kL/PulsarRH?node-id=1-3&t=DMEMqjiEkqlY5LWK-1) (no modo de apresentação, o fluxo se chama "Configuração de Coletas de Feedback"). As capturas em [`telas/`](telas/) foram feitas em 02/12/2026 a partir desse arquivo, em largura de computador.

O seletor "Visualizar como" (RH, Gestor, Profissional), no topo das telas, existe apenas no protótipo, para alternar o perfil durante a demonstração. Os nomes e números que aparecem nas telas são dados fictícios.

As seções 1 a 3 relacionam as telas aos requisitos da primeira etapa. A correspondência com os [requisitos reformulados](../reformulacao/lista-geral-reformulada.md) e a lista do que não tem tela estão na [seção 4](#4-correspondência-com-os-requisitos-reformulados). O protótipo não foi ampliado: ele se limita às telas do índice.

## 1. Índice de telas

Perfis: `RH`, `GESTOR` e `PROF` (profissional), conforme a seção 2.3 da [especificação de requisitos](../requisitos/especificacao-requisitos.md).

| ID | Tela | Perfil | Caso de uso | Requisitos |
| --- | --- | --- | --- | --- |
| [T01](telas/T01-login.png) | Login | Todos | Pré-condição de CU-01 a CU-05 | RF01 |
| [T03a](telas/T03a-inicio-gestor.png) | Início do gestor (Minhas avaliações) | GESTOR | CU-02 | RF11 |
| [T03b](telas/T03b-inicio-profissional.png) | Início do profissional (Minhas avaliações) | PROF | CU-02 | RF11 |
| [T04](telas/T04-usuarios-lista.png) | Usuários e times — aba Usuários | RH | — | RF02 |
| [T05](telas/T05-usuario-formulario.png) | Novo usuário | RH | — | RF02 |
| [T06a](telas/T06a-times-lista.png) | Usuários e times — aba Times | RH | — | RF03 |
| [T06b](telas/T06b-time-formulario.png) | Novo time | RH | — | RF03 |
| [T08](telas/T08-catalogo.png) | Catálogo de grupos e perguntas | RH | CU-05 | RF05, RF06, RF07 |
| [T09](telas/T09-pergunta-formulario.png) | Nova pergunta | RH | CU-05 | RF05 |
| [T10](telas/T10-coletas-lista.png) | Coletas (também é a tela inicial do RH) | RH | CU-01, CU-03 | RF08, RF13 |
| [T11](telas/T11-coleta-dados-gerais.png) | Nova coleta — etapa 1, Dados gerais | RH | CU-01 | RF08 |
| [T12](telas/T12-coleta-participantes.png) | Nova coleta — etapa 3, Participantes por times | RH | CU-01 | RF08, RF10 |
| [T13a](telas/T13a-coleta-revisao.png) | Nova coleta — etapa 4, Revisão antes de abrir | RH | CU-01 | RF08, RF09, RF10 |
| [T13b](telas/T13b-coleta-aberta.png) | Coleta aberta (confirmação) | RH | CU-01 | RF09, RF10 |
| [T14](telas/T14-coleta-acompanhar.png) | Acompanhamento da coleta | RH | CU-03 | RF13 |
| [T15](telas/T15-coleta-cancelar.png) | Cancelar coleta (diálogo) | RH | CU-03 | RF13 |
| [T16a](telas/T16a-minhas-avaliacoes-pendentes.png) | Minhas avaliações — aba Pendentes | Todos | CU-02 | RF11 |
| [T16b](telas/T16b-minhas-avaliacoes-enviadas.png) | Minhas avaliações — aba Enviadas | Todos | CU-02 | RF12 |
| [T23a](telas/T23a-meus-resultados-recebidos.png) | Meus resultados — Resultados recebidos | Todos | CU-04 | RF14, RF15 |
| [T23b](telas/T23b-meus-resultados-avaliacoes-enviadas.png) | Meus resultados — Avaliações que enviei | Todos | CU-04 | RF12, RF14 |

O protótipo cobre apenas as telas deste índice. Os IDs seguem a numeração usada na captura, por isso há saltos na sequência.

## 2. Descrição das telas

### Acesso

**T01 — Login.** E-mail, senha e botão "Entrar". Não há link para o aviso de privacidade nem para o canal do encarregado.

**Navegação por perfil.** O menu lateral muda conforme o perfil:

- `RH`: Coletas, Catálogo, Usuários e times, Minhas avaliações e Meus resultados. A tela inicial é a lista de coletas (T10).
- `GESTOR`: Minhas avaliações, Meus resultados e Resultados dos times. A tela inicial é Minhas avaliações (T03a).
- `PROF`: Minhas avaliações e Meus resultados. A tela inicial é Minhas avaliações (T03b).

### Estrutura organizacional (RH)

**T04 — Usuários.** Lista com nome, cargo, time, perfil e estado (Ativo ou Inativo), busca por nome e filtro por time. O estado Inativo, em vez de exclusão, é coerente com o RF02.

**T05 — Novo usuário.** Painel lateral com nome, cargo, e-mail, time e perfil (RH, Gestor ou Profissional). A captura não mostra os botões de salvar.

**T06a — Times.** Lista com nome, setor, gestor, número de integrantes ativos e estado.

**T06b — Novo time.** Painel lateral com nome, setor e gestor; botões "Cancelar" e "Criar time".

### Catálogo (RH)

**T08 — Catálogo.** Perguntas agrupadas (Comunicação, Trabalho em equipe, Entrega), cada uma com tipo de resposta (Escala 0 a 10, Escala 0 a 5 ou Sim/Não) e as ações "Editar", "Mover para outro grupo" e "Desativar". Há a opção "Mostrar inativos" e os botões "Novo grupo" e "Nova pergunta".

**T09 — Nova pergunta.** Grupo, texto da pergunta (até 1.000 caracteres, com o aviso "Não faça perguntas sobre dados pessoais sensíveis") e tipo de resposta.

### Coletas (RH)

**T10 — Coletas.** Lista com título, período, modo de seleção (Por times ou Por pares) e estado (Aberta, Encerrada ou Cancelada), busca por título e botão "Nova coleta".

**T11 — Etapa 1, Dados gerais.** Assistente em quatro etapas (Dados gerais, Questionário, Participantes e Revisão). Nesta etapa: título, data e hora de início e de fim e modo de seleção (Por times: todos do time se avaliam entre si; Por pares: duplas escolhidas). A coleta aparece como "Em preparação".

**T12 — Etapa 3, Participantes por times.** Seleção dos times com o número de integrantes ativos. Um time com só um integrante fica bloqueado ("Precisa de ao menos 2 integrantes ativos"). Um resumo calcula pares e avaliações, informando que cada par gera duas avaliações, uma em cada direção.

**T13a — Etapa 4, Revisão.** Resumo dos dados gerais e do questionário, com links "Editar", total previsto de avaliações e o aviso de que, depois da abertura, algumas informações ficam bloqueadas.

**T13b — Coleta aberta.** Confirmação com o número de avaliações geradas e a data em que os participantes recebem acesso.

**T14 — Acompanhamento.** Indicadores de pendentes, enviadas, canceladas, pares completos e percentual de conclusão; lista de avaliações (avaliador, avaliado, time e estado), com filtros por time e estado. A tela informa que o conteúdo das respostas nunca é exibido nela. Botões "Encerrar coleta" e "Cancelar coleta".

**T15 — Cancelar coleta.** Diálogo que exige justificativa (até 500 caracteres) e informa que a coleta inteira fica fora das análises, que os dados são preservados e que ela não poderá ser reaberta. Coerente com o fluxo alternativo de cancelamento do CU-03.

### Avaliações e resultados (todos os perfis)

**T16a — Pendentes.** Um cartão por avaliado, com coleta, prazo, progresso (perguntas respondidas) e a ação correspondente: "Responder", "Continuar" (rascunho) ou "Ver respostas" (prazo encerrado).

**T16b — Enviadas.** Cartões das avaliações já enviadas, com a ação "Ver avaliação".

**T23a — Resultados recebidos.** Filtros por coleta, período de encerramento, grupo e pergunta; indicadores de avaliações válidas recebidas, média numérica normalizada (escalas 0–5 e 0–10) e distribuição Sim/Não; tabela de resultados por competência. A tela avisa que só entram pares em que as duas pessoas enviaram, em coletas encerradas.

**T23b — Avaliações que enviei.** Avaliações enviadas, em modo somente leitura, com data de envio e o botão "Ver respostas".

## 3. Observações

### 3.1 Divergências com a especificação

1. **Modalidades.** O protótipo só representa a coleta recíproca (por times ou por pares). A especificação também prevê 360°, autoavaliação e feedback informal (RF17, RF20, RF22, RN15).
2. **Coletas do gestor.** O menu do gestor não tem "Coletas", mas o RF08, o RF13 e a RN14 dão ao gestor a configuração e o acompanhamento das coletas dos seus times.
3. **Liberação dos resultados.** A RN09 exige que o resultado só fique visível ao avaliado depois de liberado pelo gestor ou pelo RH. O protótipo não tem essa ação, e T23a sugere que o resultado aparece assim que a coleta é encerrada. Além disso, T13a diz "As respostas serão liberadas a partir de 1 de fevereiro", quando se refere ao início do preenchimento; o termo "liberadas" pode ser confundido com a liberação da RN09.
4. **Aviso de privacidade.** Não aparece no login nem no primeiro acesso (RF-DOC-01, RF-DOC-02).
5. **Prazo encerrado na aba Pendentes.** Em T16a, um cartão aparece com "Prazo encerrado" e 7 de 7 respondidas, mas a coleta é a mesma dos outros cartões, com prazo em 28/02/2027. Uma avaliação completa e com prazo encerrado não deveria estar em Pendentes.

### 3.2 Inconsistências nos dados fictícios

Não afetam os requisitos, mas podem confundir numa apresentação ao stakeholder:

- T13b informa 26 avaliações geradas (13 pares), enquanto T14, da mesma coleta, mostra 34 avaliações e 17 pares.
- T23b mostra uma avaliação do "Ciclo de feedback 2026/2", que não consta na lista de coletas (T10).
- T03a, T03b e T16a mostram os mesmos cartões para pessoas diferentes (gestor, profissional e RH).

### 3.3 Pendências da issue #22

O vínculo de cada tela com os requisitos está na coluna "Protótipo" da [matriz de rastreabilidade](../rastreabilidade/matriz-rastreabilidade.md) (lacuna L03, resolvida). Seguem pendentes:

- Avaliar o protótipo com usuários de fora da equipe (achado AC21 da [auditoria](../auditoria/auditoria-conformidade-iso.md)).
- Capturar as telas em largura de celular, para verificar o RNF03 (360 a 1.440 px).

## 4. Correspondência com os requisitos reformulados

O protótipo foi desenhado para a coleta recíproca da primeira etapa e se limita às telas do índice. Com a [reformulação](../reformulacao/lista-geral-reformulada.md), parte das telas continua útil como referência visual, mas nenhuma cobre por completo um requisito novo. Os casos de uso citados estão em [casos-de-uso/reformulados](../casos-de-uso/reformulados/README.md).

Legenda: **Parcial**, a tela atende parte do requisito e pode ser adaptada; **Diverge**, a tela contradiz uma regra reformulada; **Coerente**, a tela já segue a regra.

### 4.1 Telas existentes

| Tela | Requisitos reformulados | Caso de uso | Situação | Observação |
| --- | --- | --- | --- | --- |
| T01 | RF-FB01 | CU-FB07 | Parcial | Entrar existe. Não há recuperação de acesso. |
| T03a, T03b | RF-FB06, RF-FB11 | CU-FB04, CU-FB06 | Parcial | Mostra respostas pendentes. Faltam ações e verificações pendentes e vencidas (RF-FB11). |
| T04, T05 | RF-FB01 · RN-FB18 | CU-FB08 | Parcial | Contas, cargo, perfil e estado existem. Os perfis da reformulação são Responsável pela organização, Gestor e Colaborador, e falta o campo do gestor direto. |
| T06a, T06b | RF-FB01 · RN-FB18 | CU-FB08 | Diverge | A hierarquia reformulada é um vínculo de gestão por pessoa, sem ciclos. Times não fazem parte dos requisitos reformulados. |
| T08, T09 | RF-FB13 · RN-FB13, RN-FB14 | CU-FB12 | Parcial | Os grupos equivalem a competências. Faltam modelos reutilizáveis e as perspectivas que respondem cada pergunta. Os três tipos de resposta divergem da escala comum de 1 a 5. |
| T10 | RF-FB05 · RN-FB06 | CU-FB03, CU-FB13 | Parcial | Lista de ciclos. Faltam a pessoa avaliada e as situações Em preparação e Compartilhado. |
| T11 | RF-FB05, RF-FB14 | CU-FB03 | Parcial | Título e prazo existem. Faltam pessoa avaliada, objetivo, período observado e modo de comparação. O modo de seleção "Por times ou por pares" não se aplica ao 360°. |
| T12 | RF-FB05 · RN-FB04 | CU-FB03 | Diverge | Seleciona times inteiros. No 360°, os participantes são escolhidos por perspectiva para uma pessoa avaliada, com indicação da própria pessoa e confirmação do responsável. |
| T13a, T13b | RF-FB05 · RN-FB05 | CU-FB03 | Coerente | Revisão antes de abrir e aviso de que os dados ficam fixos. |
| T14 | RF-FB06 · RN-FB05, RN-FB06 | CU-FB13 | Parcial | Mostra pendências sem o conteúdo das respostas. O botão "Encerrar coleta" diverge da RN-FB06, que encerra no prazo ou quando todos enviam. |
| T15 | RN-FB06 | CU-FB13 | Coerente | Cancelamento com motivo, dados preservados e sem reabertura. |
| T16a, T16b | RF-FB06 · RN-FB06, RN-FB14 | CU-FB04 | Parcial | Lista de pendentes e enviadas. A tela de resposta não foi capturada, por isso não se sabe se há a opção "não tive oportunidade de observar". |
| T23a | RF-FB07, RF-FB15 · RN-FB07, RN-FB08 | CU-FB05 | Diverge | Mostra médias por competência logo após o encerramento. Faltam separação por perspectiva, mínimo de três notas, diferença em relação ao esperado e revisão antes do compartilhamento. |
| T23b | RN-FB05 | CU-FB04 | Coerente | O participante consulta só as próprias respostas. |

### 4.2 Requisitos reformulados sem tela no protótipo

| Requisito | Funcionalidade | Caso de uso |
| --- | --- | --- |
| RF-FB01 (parte) | Recuperar acesso; cadastrar e atribuir cargos; manter o gestor de cada pessoa | CU-FB07, CU-FB08 |
| RF-FB02 | Registrar feedback informal | CU-FB01 |
| RF-FB03, RF-FB04 | Preparar a conversa formal, com perguntas do cargo, fatos e autoavaliação, e registrá-la com plano | CU-FB02 |
| RF-FB07 (parte) | Revisar a síntese, indicar limites, selecionar comentários e compartilhar | CU-FB05 |
| RF-FB08 | Registrar a devolutiva do 360° | CU-FB14 |
| RF-FB09 | Consultar histórico, evidências, correções e complementos | CU-FB15 |
| RF-FB10, RF-FB11 | Criar plano de ação, acompanhar e verificar ações | CU-FB02, CU-FB06 |
| RF-FB12 | Manter perguntas padrão por cargo | CU-FB11 |
| RF-FB14 | Escolher o modo de comparação e definir notas esperadas | CU-FB03 |
| RF-FB15 | Relatório por pergunta, competência e perspectiva, com diferenças e destaques | CU-FB05 |
| RF-FB16 | Agendar, reagendar e cancelar conversas | CU-FB10 |
| RF-FB17 | Definir autonomia dos gestores e decidir solicitações | CU-FB09 |
| RF-FB18 | Consultar o histórico da organização | CU-FB15 |

Os requisitos não funcionais de interação (RNF-FB04) não podem ser verificados em capturas estáticas.
