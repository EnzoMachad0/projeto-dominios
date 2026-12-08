# Documento de visão

Sistema de gestão de competências e feedback — versão 0.4, 7 de dezembro de 2026. Proposta de escopo.

## 1. Objetivo

Definir o escopo da aplicação web de feedback com base no [levantamento da #58](https://github.com/EnzoMachad0/projeto-dominios/issues/58) e no [processo de feedback definido na #61](modelos/processo/definicao-processo-feedback.md).

## 2. Posicionamento

### 2.1. Problema

Nas empresas, o feedback se perde entre conversas e documentos soltos. Sem histórico, preparar uma conversa leva tempo, os critérios ficam vagos e a evolução da pessoa não é acompanhada. Os combinados raramente são retomados e verificados, embora a literatura mostre que o feedback só produz efeito quando a informação é usada. A equipe tem pouco espaço para dar feedback à liderança. No 360°, a autoria das respostas precisa ser protegida, e avaliações são dados pessoais sujeitos à LGPD. [Entrevistas](levantamento/entrevistas/sintese.md) · [Questionário](levantamento/questionario/sintese.md) · [Literatura](levantamento/pesquisa-literatura/sintese.md) · [Sistemas análogos](levantamento/sistemas-analogos/sintese.md) · [Pesquisa documental](levantamento/pesquisa-documental.md)

### 2.2. Declaração de posição do produto

A aplicação web organiza o processo de feedback nas empresas. Ela apoia o registro de conversas informais, a preparação de feedbacks formais com evidências, a coleta de diferentes perspectivas no 360° e o acompanhamento de planos de ação. O histórico permite recuperar o que foi discutido, identificar ações em aberto e verificar a evolução.

## 3. Stakeholders e usuários

### 3.1. Organização usuária

Define os responsáveis pelo processo de feedback e as regras de acesso aos registros.

### 3.2. Papéis de usuário

| Perfil | Participação no sistema |
| --- | --- |
| **Responsável pela organização** (perfil) | Administra usuários, perfis, cargos e vínculos. Mantém perguntas padrão por cargo e modelos de questionário. Cria feedback direto para qualquer pessoa da organização e consulta todo o histórico. É o único que cria e conduz o 360°, revisa a síntese e compartilha resultados agregados. |
| **Colaborador** (perfil) | Consulta os feedbacks em que participou. Em registros já criados, pode acrescentar fatos, fazer autoavaliação e informar o progresso das ações atribuídas. Responde ao 360° quando convidado. Sem liderados, não cria feedback direto. |
| **Gestor** (papel) | Qualquer pessoa com liderados diretos, inclusive o responsável. Cria, agenda e registra feedbacks diretos e planos de ação para seus liderados diretos, sem pedir autorização. |

O vínculo de gestão admite vários níveis. O responsável pode ser o único gestor da organização ou liderar outros gestores, e um gestor pode receber feedback do gestor acima. O feedback direto sempre vai de cima para baixo. As permissões por operação estão na [lista de requisitos](requisitos/lista-geral.md#4-perfis-de-acesso).

### 3.3. Principais necessidades

- Registrar feedbacks do dia a dia com pouco esforço e consultar o histórico antes de uma nova conversa.
- Discutir o trabalho com critérios claros e fatos do período, considerando as responsabilidades e os objetivos profissionais da pessoa.
- Ouvir colegas e liderados, além do gestor, e proteger a autoria das respostas do 360°.
- Saber o que foi acordado, quem ficou responsável e se a ação gerou o resultado esperado.

## 4. Papel do sistema

O sistema apoia o registro, a consulta e o acompanhamento do feedback. No 360°, também organiza a coleta e a revisão das contribuições. As pessoas discutem o feedback, decidem o que fazer e verificam os resultados com evidências do trabalho.

## 5. Funcionalidades

### 5.1. Escopo proposto para a primeira versão

1. **Feedback direto informal.** Registrar de forma breve o fato, o impacto e o que vale manter ou ajustar. Quem dá e registra é o gestor, para um liderado direto, ou o responsável, para qualquer pessoa da organização.
2. **Feedback direto formal.** Agendar e preparar a conversa com objetivo, período, critérios e evidências. Os participantes podem trazer fatos sobre o trabalho, e quem recebe pode apresentar sua autoavaliação. Quem deu o feedback o registra com o plano de ação.
3. **Feedback 360°.** O responsável define critérios, participantes e prazo e revisa a síntese antes de liberar os resultados agregados. Gestores e colaboradores contribuem quando convidados.
4. **Histórico e plano de ação.** Consultar feedbacks anteriores e acompanhar as ações ligadas a eles. Registrar o resultado esperado, quem executa, quem verifica, o prazo, a data de verificação e a evidência esperada.

## 6. Confidencialidade e histórico

O responsável consulta o feedback direto da organização, e gestor e colaborador consultam os registros em que participaram. O gestor também consulta o histórico de feedback direto dos liderados diretos atuais e recebe a síntese do 360° deles. No 360°, cada resposta individual fica disponível a quem a enviou, e o responsável consulta somente os resultados agregados de outras pessoas. Correções e complementos entram no histórico com data e autoria, preservando o registro original.

## 7. Base do levantamento

A proposta usa as [duas entrevistas](levantamento/entrevistas/sintese.md), o [questionário](levantamento/questionario/sintese.md), a [pesquisa bibliográfica](levantamento/pesquisa-literatura/sintese.md), a [análise de sistemas análogos](levantamento/sistemas-analogos/sintese.md) e a [pesquisa documental](levantamento/pesquisa-documental.md).
