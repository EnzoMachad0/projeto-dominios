# Casos de uso da reformulação

Casos de uso da aplicação web de feedback, derivados da [lista geral](../../reformulacao/lista-geral-reformulada.md) e da [especificação](../../reformulacao/especificacao-requisitos-reformulada.md) reformuladas e do [processo de feedback da #61](../../modelos/processo/definicao-processo-feedback.md). Situação: **proposta para validação com o stakeholder (#25)**.

Os [casos de uso da primeira etapa](../README.md) (CU-01 a CU-11) permanecem como foram entregues. Os desta pasta usam identificadores próprios (CU-FB) e seguem o mesmo formato: capítulo 6 de Larman (*Utilizando UML e padrões*), estilo essencial, com o diagrama apenas como resumo visual.

## Diagrama

![Diagrama de casos de uso da reformulação](exportacoes/diagrama-casos-de-uso.png)

Fonte editável: [diagrama-casos-de-uso.mmd](diagrama-casos-de-uso.mmd). O Mermaid não tem notação própria de casos de uso: atores aparecem com o ícone 👤, casos de uso como elipses e a fronteira do sistema como retângulo.

## Atores

| Ator | Tipo | Objetivos |
| --- | --- | --- |
| Usuário | Principal, abstrato | Autenticar-se, consultar os feedbacks em que participou, responder ao 360° quando convidado e acompanhar as ações atribuídas. Generaliza os três perfis. |
| Responsável pela organização | Principal | Administrar contas, cargos, vínculos, perguntas padrão e modelos; definir a autonomia dos gestores; registrar feedback direto da organização; conduzir o 360°. |
| Gestor | Principal | Preparar, agendar e registrar feedback direto para liderados imediatos, com autonomia ou aprovação; solicitar aprovação. |
| Colaborador | Principal | Participar de feedbacks diretos acrescentando fatos e autoavaliação, responder ao 360° e registrar progresso das ações. |
| Tempo | Secundário | Encerrar a coleta do 360° no prazo (RN-FB06). |

Executor, verificador, pessoa avaliada e observador são papéis circunstanciais, não atores separados.

## Índice

| ID | Caso de uso | Ator principal | Requisitos | Descrição |
| --- | --- | --- | --- | --- |
| CU-FB01 | Registrar feedback direto informal | Responsável, Gestor | RF-FB02, RF-FB10 · RN-FB01 a RN-FB03, RN-FB19 | [Completa](CU-FB01-registrar-feedback-informal.md) |
| CU-FB02 | Preparar e registrar feedback direto formal | Responsável, Gestor | RF-FB03, RF-FB04, RF-FB12, RF-FB16 · RN-FB03, RN-FB12, RN-FB19, RN-FB20 | [Completa](CU-FB02-preparar-e-registrar-feedback-formal.md) |
| CU-FB03 | Configurar e abrir ciclo 360° | Responsável | RF-FB05, RF-FB06, RF-FB13, RF-FB14 · RN-FB04, RN-FB05, RN-FB13 a RN-FB15 | [Completa](CU-FB03-configurar-e-abrir-ciclo-360.md) |
| CU-FB04 | Responder ao feedback 360° | Usuário | RF-FB06 · RN-FB05 a RN-FB07, RN-FB14 | [Completa](CU-FB04-responder-ao-360.md) |
| CU-FB05 | Revisar e compartilhar a síntese do 360° | Responsável | RF-FB07, RF-FB15 · RN-FB07, RN-FB08, RN-FB15 a RN-FB17 · RNF-FB09 | [Completa](CU-FB05-revisar-e-compartilhar-sintese-360.md) |
| CU-FB06 | Acompanhar ação do plano | Usuário | RF-FB10, RF-FB11 · RN-FB09, RN-FB11 | [Completa](CU-FB06-acompanhar-acao-do-plano.md) |
| CU-FB07 | Autenticar-se | Usuário | RF-FB01 · RN-FB01 · RNF-FB06 | Resumida, abaixo |
| CU-FB08 | Manter contas, cargos e vínculos de gestão | Responsável | RF-FB01 · RN-FB18 | Resumida, abaixo |
| CU-FB09 | Definir autonomia e decidir solicitações | Responsável, Gestor | RF-FB17 · RN-FB19 | Resumida, abaixo |
| CU-FB10 | Agendar conversa de feedback direto | Responsável, Gestor | RF-FB16 · RN-FB20 | Resumida, abaixo |
| CU-FB11 | Manter perguntas padrão por cargo | Responsável | RF-FB12 · RN-FB12 | Resumida, abaixo |
| CU-FB12 | Manter modelos de questionário 360° | Responsável | RF-FB13 · RN-FB13 | Resumida, abaixo |
| CU-FB13 | Encerrar ou cancelar ciclo 360° | Tempo, Responsável | RF-FB06 · RN-FB06 | Resumida, abaixo |
| CU-FB14 | Registrar devolutiva do 360° | Responsável | RF-FB08, RF-FB10 · RN-FB03 | Resumida, abaixo |
| CU-FB15 | Consultar histórico e complementar registro | Usuário, Responsável | RF-FB09, RF-FB18 · RN-FB01, RN-FB09, RN-FB10 | Resumida, abaixo |

## Relacionamentos

- **Generalização de atores:** Responsável, Gestor e Colaborador herdam os casos de uso do Usuário.
- **Inclusão e extensão:** não foram usadas, seguindo a recomendação de Larman. A autenticação (CU-FB07) é pré-condição dos demais.
- **Dependências:** CU-FB04 depende de CU-FB03; CU-FB05 depende do encerramento (CU-FB13); CU-FB14 sucede CU-FB05; CU-FB06 depende de um plano criado em CU-FB01, CU-FB02 ou CU-FB14. O gestor sem autonomia depende de CU-FB09 para CU-FB01, CU-FB02 e CU-FB10.

## Casos de uso resumidos

**CU-FB07 Autenticar-se.** O usuário informa suas credenciais. O sistema autentica apenas contas ativas, identifica a organização e o perfil e verifica a autorização no servidor em cada operação. O usuário pode sair e recuperar o acesso pelo e-mail cadastrado (RF-FB01, RN-FB01, RNF-FB06).

**CU-FB08 Manter contas, cargos e vínculos de gestão.** O responsável cadastra, ativa e desativa contas, atribui perfis e cargos e define a quem cada pessoa se reporta. O sistema impede ciclos na hierarquia e permite que um gestor seja liderado de outro. A desativação preserva a identificação da conta no histórico (RF-FB01, RN-FB10, RN-FB18).

**CU-FB09 Definir autonomia e decidir solicitações.** O responsável define se cada gestor cria feedback direto com autonomia ou com aprovação. Sem autonomia, o gestor envia uma solicitação com destinatário e modalidade; o responsável aprova ou recusa, e a decisão fica registrada com data e responsável. A aprovação vale para um feedback e seu agendamento; mudar destinatário ou modalidade exige nova aprovação (RF-FB17, RN-FB19, RNF-FB06).

**CU-FB10 Agendar conversa de feedback direto.** O responsável ou o gestor autorizado agenda, reagenda ou cancela a conversa, com participantes, data e hora. O sistema mostra a agenda aos envolvidos e mantém o agendamento cancelado no histórico, com autoria e data (RF-FB16, RN-FB20).

**CU-FB11 Manter perguntas padrão por cargo.** O responsável cria, altera e desativa perguntas padrão vinculadas a cargos. As alterações valem para novas preparações; as conversas já preparadas mantêm as perguntas vinculadas (RF-FB12, RN-FB12, RNF-FB08).

**CU-FB12 Manter modelos de questionário 360°.** O responsável cria e reutiliza modelos com perguntas por competência, cada uma sobre um comportamento observável, e define a quais perspectivas cada pergunta se aplica. Alterações valem para novos ciclos (RF-FB13, RN-FB13).

**CU-FB13 Encerrar ou cancelar ciclo 360°.** A coleta encerra no prazo ou assim que todos os participantes previstos enviam. Antes do compartilhamento da síntese, o responsável que administra o ciclo pode cancelá-lo, informando o motivo. Encerrar ou cancelar bloqueia novos envios e preserva o ciclo e as respostas recebidas (RF-FB06, RN-FB06).

**CU-FB14 Registrar devolutiva do 360°.** Após a conversa sobre a síntese, o responsável registra a devolutiva, os pontos fortes e as prioridades discutidas e vincula um plano de ação quando houver ações a executar ou verificar (RF-FB08, RF-FB10, RN-FB03).

**CU-FB15 Consultar histórico e complementar registro.** O usuário consulta o histórico autorizado por pessoa, modalidade e período, com as evidências e ações vinculadas. O responsável consulta os feedbacks diretos e os planos da organização e as sínteses agregadas dos ciclos. Correções e complementos ficam vinculados ao original, com autoria e data próprias (RF-FB09, RF-FB18, RN-FB01, RN-FB09, RN-FB10).
