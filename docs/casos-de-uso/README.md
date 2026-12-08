# Casos de uso

Modelo de casos de uso da aplicação web de feedback, conforme o capítulo 6 de Larman (*Utilizando UML e padrões*). Os casos de uso derivam da [lista geral](../requisitos/lista-geral.md), da [especificação](../requisitos/especificacao-requisitos.md) e do [processo de feedback](../modelos/processo/definicao-processo-feedback.md). O diagrama é apenas um resumo visual. O conteúdo principal está nas descrições textuais.

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para validação com o stakeholder**. Os identificadores usam o prefixo `CU-FB`, como os requisitos, para não serem confundidos com os casos de uso CU-01 a CU-11 da [primeira etapa](../../primeira-etapa/docs/casos-de-uso/README.md).

## Diagrama

![Diagrama de casos de uso](exportacoes/diagrama-casos-de-uso.png)

| Arquivo | Tipo |
| --- | --- |
| [diagrama-casos-de-uso.mmd](diagrama-casos-de-uso.mmd) | Fonte editável em Mermaid, usada na exportação |
| [diagrama-casos-de-uso.puml](diagrama-casos-de-uso.puml) | Fonte editável em PlantUML, com a notação UML de atores e elipses |
| [exportacoes/diagrama-casos-de-uso.png](exportacoes/diagrama-casos-de-uso.png) | Exportação |

O Mermaid não tem notação própria de casos de uso. Na exportação, atores aparecem com o ícone 👤, casos de uso como elipses e a fronteira do sistema como retângulo. A fonte PlantUML abre em [plantuml.com](https://www.plantuml.com/plantuml) ou em extensão do VS Code.

## Atores

| Ator | Tipo | Objetivos |
| --- | --- | --- |
| Usuário | Principal, abstrato | Entrar na aplicação, consultar o histórico autorizado, responder ao 360° quando convidado e executar ou verificar as ações atribuídas. Generaliza os três perfis. |
| Responsável pela organização | Principal | Administrar contas, cargos, hierarquia e autonomia dos gestores; manter perguntas padrão e modelos de questionário; registrar feedback direto; decidir solicitações; conduzir o 360°. |
| Gestor | Principal | Registrar feedback direto e planos para seus liderados imediatos, com autonomia ou aprovação, e solicitar autorização quando não tiver autonomia. |
| Colaborador | Principal | Participar dos feedbacks em que está envolvido. Não tem casos de uso exclusivos além dos do Usuário. |

Os papéis abaixo são circunstanciais e não são perfis de acesso:

| Papel | Quem assume | Onde aparece |
| --- | --- | --- |
| Registrador ou condutor | Responsável ou gestor autorizado | CU-FB01, CU-FB02, CU-FB11 |
| Participante do feedback direto | Quem dá e quem recebe | CU-FB02 (contribuições), CU-FB08 |
| Administrador do ciclo e condutor da devolutiva | Responsável que não é a pessoa avaliada | CU-FB04, CU-FB06, CU-FB12 |
| Convidado do 360° | Qualquer usuário incluído no ciclo, inclusive a pessoa avaliada | CU-FB05 |
| Executor e verificador | Qualquer usuário indicado na ação | CU-FB07 |

## Índice

Os casos de uso são **essenciais**: descrevem a intenção do ator e a responsabilidade do sistema, sem depender da tecnologia da interface. Os sete primeiros têm descrição completa e cobrem os fluxos principais da especificação. A disciplina pede ao menos uma descrição completa por integrante. A atribuição dos responsáveis pela revisão ainda está em aberto.

| ID | Caso de uso | Ator principal | Requisitos | Nível de descrição | Arquivo |
| --- | --- | --- | --- | --- | --- |
| CU-FB01 | Registrar feedback direto informal | Responsável, Gestor | RF-FB02, RF-FB10 · RN-FB01 a RN-FB03, RN-FB19 | Completo | [CU-FB01](CU-FB01-registrar-feedback-informal.md) |
| CU-FB02 | Preparar e registrar feedback direto formal | Responsável, Gestor | RF-FB03, RF-FB04, RF-FB12, RF-FB16 · RN-FB03, RN-FB12, RN-FB19 | Completo | [CU-FB02](CU-FB02-preparar-e-registrar-feedback-formal.md) |
| CU-FB03 | Solicitar e decidir autorização de feedback direto | Gestor, Responsável | RF-FB17 · RN-FB18, RN-FB19 | Completo | [CU-FB03](CU-FB03-solicitar-e-decidir-autorizacao.md) |
| CU-FB04 | Configurar e abrir ciclo 360° | Responsável | RF-FB05, RF-FB13, RF-FB14 · RN-FB04, RN-FB05, RN-FB13 a RN-FB15 | Completo | [CU-FB04](CU-FB04-configurar-e-abrir-ciclo-360.md) |
| CU-FB05 | Responder ao 360° | Usuário (convidado) | RF-FB06 · RN-FB05, RN-FB06, RN-FB14 | Completo | [CU-FB05](CU-FB05-responder-ao-360.md) |
| CU-FB06 | Revisar e compartilhar a síntese e registrar a devolutiva do 360° | Responsável | RF-FB07, RF-FB08, RF-FB15 · RN-FB07, RN-FB08, RN-FB15 a RN-FB17 | Completo | [CU-FB06](CU-FB06-revisar-compartilhar-sintese-e-registrar-devolutiva.md) |
| CU-FB07 | Acompanhar ações do plano | Usuário (executor, verificador) | RF-FB10, RF-FB11 · RN-FB09, RN-FB11 | Completo | [CU-FB07](CU-FB07-acompanhar-acoes-do-plano.md) |
| CU-FB08 | Consultar histórico e complementar registros | Usuário | RF-FB09, RF-FB18 · RN-FB01, RN-FB09, RN-FB10 | Resumido | Abaixo |
| CU-FB09 | Administrar a organização | Responsável | RF-FB01, RF-FB17 · RN-FB01, RN-FB18 | Resumido | Abaixo |
| CU-FB10 | Manter perguntas padrão e modelos de questionário | Responsável | RF-FB12, RF-FB13 · RN-FB12, RN-FB13 | Resumido | Abaixo |
| CU-FB11 | Agendar conversa de feedback direto | Responsável, Gestor | RF-FB16 · RN-FB19, RN-FB20 | Resumido | Abaixo |
| CU-FB12 | Encerrar ou cancelar ciclo 360° | Responsável | RF-FB06 · RN-FB06 | Resumido | Abaixo |
| CU-FB13 | Autenticar-se | Usuário | RF-FB01 · RNF-FB06 | Resumido | Abaixo |

## Relacionamentos

- **Generalização de atores:** Responsável, Gestor e Colaborador herdam os casos de uso do Usuário.
- **Inclusão e extensão:** não foram usadas. Larman recomenda evitar `<<include>>` e `<<extend>>` sem reuso real. A autenticação (CU-FB13) é pré-condição dos demais.
- **Dependências de dados:**
  - CU-FB03 antecede CU-FB01, CU-FB02 e CU-FB11 quando o gestor não tem autonomia.
  - CU-FB05 depende do CU-FB04, que abre o ciclo. O CU-FB06 depende do encerramento (CU-FB05 ou CU-FB12).
  - CU-FB07 parte de um plano criado em CU-FB01, CU-FB02 ou CU-FB06.
  - CU-FB02 usa as perguntas padrão mantidas no CU-FB10, e o CU-FB04 usa os modelos de questionário.

## Casos de uso resumidos

**CU-FB08 Consultar histórico e complementar registros.** O usuário consulta o histórico por pessoa, modalidade e período, com as evidências e ações vinculadas. O responsável consulta os feedbacks diretos, os planos e as sínteses agregadas da organização. Gestor e colaborador consultam os feedbacks diretos em que participaram, mesmo depois de mudanças de vínculo (RN-FB01, RF-FB18). Um participante pode acrescentar uma correção ou um complemento. O sistema o vincula ao registro original, com autoria e data próprias, sem alterar o original (RN-FB10). Respostas individuais do 360° aparecem apenas ao autor (RN-FB05).

**CU-FB09 Administrar a organização.** O responsável cadastra, ativa e desativa contas, atribui os perfis Responsável pela organização, Gestor e Colaborador, cadastra e atribui cargos e mantém a hierarquia de gestão (RF-FB01). O sistema impede ciclos na hierarquia e vínculos entre organizações (RN-FB18). O responsável também define se cada gestor tem autonomia para criar feedback direto (RF-FB17). A desativação de uma conta preserva sua identificação no histórico (RN-FB10). Cada alteração de perfil, vínculo ou autonomia gera evento de auditoria (RNF-FB06).

**CU-FB10 Manter perguntas padrão e modelos de questionário.** O responsável cria, altera e desativa perguntas padrão por cargo, usadas na preparação do formal (RF-FB12). Também cria e reutiliza modelos de questionário 360°, com perguntas organizadas por competência e as perspectivas que respondem a cada uma (RF-FB13). As alterações valem para novas preparações e novos ciclos e preservam as versões já em uso (RN-FB12, RN-FB13, RNF-FB08).

**CU-FB11 Agendar conversa de feedback direto.** O responsável ou o gestor autorizado agenda, reagenda ou cancela uma conversa, informando participantes, data e hora (RF-FB16). A autorização para criar o feedback também permite agendar (RN-FB20). O sistema mostra a agenda aos envolvidos. Alterações e cancelamentos ficam visíveis aos participantes, e um agendamento cancelado permanece registrado com autoria e data (RN-FB20).

**CU-FB12 Encerrar ou cancelar ciclo 360°.** O sistema encerra o ciclo no prazo ou quando todos os participantes previstos enviam a resposta (RN-FB06). Antes do compartilhamento da síntese, o responsável que administra o ciclo pode cancelá-lo, informando o motivo. Encerrar ou cancelar bloqueia novos envios e preserva o ciclo e as respostas recebidas (RN-FB06).

**CU-FB13 Autenticar-se.** O usuário entra, sai e recupera o acesso à conta (RF-FB01). Somente contas ativas entram. O sistema aplica a autorização por organização, perfil, vínculo de gestão e participação em cada operação (RNF-FB06).
