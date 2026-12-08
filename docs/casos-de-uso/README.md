# Casos de uso

Modelo de casos de uso da aplicação web de feedback, conforme o capítulo 6 de Larman (*Utilizando UML e padrões*). Os casos de uso derivam da [lista geral](../requisitos/lista-geral.md), da [especificação](../requisitos/especificacao-requisitos.md) e do [processo de feedback](../modelos/processo/definicao-processo-feedback.md). O diagrama é apenas um resumo visual. O conteúdo principal está nas descrições textuais.

Versão 0.2 — 8 de dezembro de 2026. Situação: **proposta para validação com o stakeholder**.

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
| Usuário | Principal, abstrato | Entrar na aplicação, consultar o histórico autorizado, responder ao 360° quando convidado e executar ou verificar as ações atribuídas. Generaliza os dois perfis e o papel de gestor. |
| Responsável pela organização | Principal | Administrar contas, cargos e hierarquia; manter perguntas padrão e modelos de questionário; registrar feedback direto para qualquer pessoa da organização; conduzir o 360°; definir o prazo de retenção. |
| Gestor | Principal, papel | Papel de qualquer conta com liderados diretos, inclusive o responsável. Registrar feedback direto e planos para seus liderados diretos, sem autorização, e consultar o histórico deles. |
| Colaborador | Principal | Participar dos feedbacks em que está envolvido. Não tem casos de uso exclusivos além dos do Usuário. |

Os papéis abaixo são circunstanciais e não são perfis de acesso:

| Papel | Quem assume | Onde aparece |
| --- | --- | --- |
| Registrador ou condutor | Quem dá o feedback: gestor imediato de quem recebe ou responsável | CU-01, CU-02, CU-11 |
| Participante do feedback direto | Quem dá e quem recebe | CU-02 (contribuições), CU-08 |
| Administrador do ciclo e condutor da devolutiva | Responsável que não é a pessoa avaliada | CU-04, CU-06, CU-12 |
| Convidado do 360° | Qualquer usuário incluído no ciclo, inclusive a pessoa avaliada | CU-05 |
| Executor e verificador | Qualquer usuário indicado na ação | CU-07 |

## Índice

Os casos de uso são **essenciais**: descrevem a intenção do ator e a responsabilidade do sistema, sem depender da tecnologia da interface. Seis casos de uso têm descrição completa (CU-01, CU-02 e CU-04 a CU-07) e cobrem os fluxos principais da especificação. A disciplina pede ao menos uma descrição completa por integrante. A atribuição dos responsáveis pela revisão ainda está em aberto.

| ID | Caso de uso | Ator principal | Requisitos | Nível de descrição | Arquivo |
| --- | --- | --- | --- | --- | --- |
| CU-01 | Registrar feedback direto informal | Responsável, Gestor | RF02, RF10 · RN01 a RN03, RN19 | Completo | [CU-01](CU-01-registrar-feedback-informal.md) |
| CU-02 | Preparar e registrar feedback direto formal | Responsável, Gestor | RF03, RF04, RF12, RF16 · RN03, RN12, RN19 | Completo | [CU-02](CU-02-preparar-e-registrar-feedback-formal.md) |
| CU-03 | *Removido na versão 0.2: o fluxo de aprovação deixou de existir (PV-12). O identificador não é reutilizado.* | — | — | — | — |
| CU-04 | Configurar e abrir ciclo 360° | Responsável | RF05, RF13, RF14 · RN04, RN05, RN13 a RN15 | Completo | [CU-04](CU-04-configurar-e-abrir-ciclo-360.md) |
| CU-05 | Responder ao 360° | Usuário (convidado) | RF06 · RN05, RN06, RN14 | Completo | [CU-05](CU-05-responder-ao-360.md) |
| CU-06 | Revisar e compartilhar a síntese e registrar a devolutiva do 360° | Responsável | RF07, RF08, RF15 · RN07, RN08, RN15 a RN17 | Completo | [CU-06](CU-06-revisar-compartilhar-sintese-e-registrar-devolutiva.md) |
| CU-07 | Acompanhar ações do plano | Usuário (executor, verificador) | RF10, RF11 · RN09, RN11 | Completo | [CU-07](CU-07-acompanhar-acoes-do-plano.md) |
| CU-08 | Consultar histórico e complementar registros | Usuário | RF09, RF18 · RN01, RN09, RN10 | Resumido | Abaixo |
| CU-09 | Administrar a organização | Responsável | RF01 · RN01, RN18 | Resumido | Abaixo |
| CU-10 | Manter perguntas padrão e modelos de questionário | Responsável | RF12, RF13 · RN12, RN13 | Resumido | Abaixo |
| CU-11 | Agendar conversa de feedback direto | Responsável, Gestor | RF16 · RN19, RN20 | Resumido | Abaixo |
| CU-12 | Prorrogar, encerrar ou cancelar ciclo 360° | Responsável | RF06 · RN06 | Resumido | Abaixo |
| CU-13 | Autenticar-se | Usuário | RF01 · RNF06 | Resumido | Abaixo |
| CU-14 | Gerenciar dados pessoais e retenção | Usuário, Responsável | RF19 · RN21 | Resumido | Abaixo |

## Relacionamentos

- **Generalização de atores:** Responsável, Gestor e Colaborador herdam os casos de uso do Usuário. Gestor é um papel: a mesma conta pode ser Responsável e Gestor, ou Colaborador e Gestor.
- **Inclusão e extensão:** não foram usadas. Larman recomenda evitar `<<include>>` e `<<extend>>` sem reuso real. A autenticação (CU-13) é pré-condição dos demais.
- **Dependências de dados:**
  - CU-05 depende do CU-04, que abre o ciclo. O CU-06 depende do encerramento (CU-05 ou CU-12).
  - CU-07 parte de um plano criado em CU-01, CU-02 ou CU-06.
  - CU-02 usa as perguntas padrão mantidas no CU-10, e o CU-04 usa os modelos de questionário.

## Casos de uso resumidos

**CU-08 Consultar histórico e complementar registros.** O usuário consulta o histórico por pessoa, modalidade e período, com as evidências e ações vinculadas. O responsável consulta os feedbacks diretos, os planos e as sínteses agregadas da organização. Gestor e colaborador consultam os feedbacks diretos em que participaram, mesmo depois de mudanças de vínculo (RN01, RF18). O gestor também consulta os feedbacks diretos recebidos pelos liderados diretos atuais, inclusive os anteriores ao vínculo, mas não os de liderados indiretos (RN01.8, RN01.9). Um participante pode acrescentar uma correção ou um complemento. O sistema o vincula ao registro original, com autoria e data próprias, sem alterar o original (RN10). Respostas individuais do 360° aparecem apenas ao autor (RN05).

**CU-09 Administrar a organização.** O responsável cadastra, ativa e desativa contas, atribui os perfis Responsável pela organização e Colaborador, cadastra e atribui cargos e mantém a hierarquia de gestão (RF01). O papel de gestor resulta dos vínculos: quem passa a ter liderados diretos passa a atuar como gestor deles (RN18). O sistema impede ciclos na hierarquia e vínculos entre organizações (RN18). A desativação de uma conta preserva sua identificação no histórico (RN10). Cada alteração de perfil ou de vínculo gera evento de auditoria (RNF06).

**CU-10 Manter perguntas padrão e modelos de questionário.** O responsável cria, altera e desativa perguntas padrão por cargo, usadas na preparação do formal (RF12). Também cria e reutiliza modelos de questionário 360°, com perguntas organizadas por competência e as perspectivas que respondem a cada uma (RF13). As alterações valem para novas preparações e novos ciclos e preservam as versões já em uso (RN12, RN13, RNF08).

**CU-11 Agendar conversa de feedback direto.** O gestor, com um liderado direto, ou o responsável, com qualquer pessoa da organização, agenda uma conversa informando data e hora. Só quem agendou reagenda ou cancela (RF16). Quem pode criar o feedback também pode agendá-lo (RN20). O sistema mostra a agenda aos envolvidos. Alterações e cancelamentos ficam visíveis aos participantes, e um agendamento cancelado permanece registrado com autoria e data (RN20).

**CU-12 Prorrogar, encerrar ou cancelar ciclo 360°.** Enquanto a coleta está aberta, o responsável que administra o ciclo pode prorrogar o prazo para uma data posterior, mais de uma vez (RN06.6). O sistema encerra o ciclo no prazo ou quando todos os participantes previstos enviam a resposta (RN06). Antes do compartilhamento da síntese, o responsável que administra o ciclo pode cancelá-lo, informando o motivo. Encerrar ou cancelar bloqueia novos envios e preserva o ciclo e as respostas recebidas (RN06).

**CU-13 Autenticar-se.** O usuário entra, sai e recupera o acesso à conta (RF01). Somente contas ativas entram. O sistema aplica a autorização por organização, perfil, vínculo de gestão e participação em cada operação (RNF06).

**CU-14 Gerenciar dados pessoais e retenção.** Antes do primeiro uso, o sistema apresenta o aviso de privacidade, que depois fica acessível em todas as telas (RF19.1, RF19.2). O usuário consulta e exporta os próprios dados, sem respostas 360° de outras pessoas nem a identidade de quem respondeu (RF19.3, RF19.4, RN21.1). Quem recebeu um feedback direto pode registrar uma contestação, que fica vinculada ao original como complemento (RF19.5, RN10). O responsável define o prazo de retenção da organização (RF19.6). Quando o prazo de um registro vence, contado do registro do feedback ou do encerramento do ciclo, o sistema o anonimiza, remove os textos livres e preserva os resultados agregados (RF19.7, RN21.2 a RN21.4).
