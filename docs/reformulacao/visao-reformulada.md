# Documento de visão

Sistema de gestão de competências e feedback — versão 0.4, 7 de dezembro de 2026. Proposta de escopo.

## 1. Objetivo

Definir o escopo da aplicação web de feedback com base no [levantamento da #58](https://github.com/EnzoMachad0/projeto-dominios/issues/58) e no [processo de feedback definido na #61](../modelos/processo/definicao-processo-feedback.md).

## 2. Posicionamento

### 2.1. Problema

A gerente entrevistada relatou dificuldade para encontrar feedbacks anteriores, reunir evidências sobre o trabalho da equipe e verificar se as ações acordadas deram resultado. Ela também sente falta de receber feedback de quem trabalha sob sua liderança. [Questionário](../levantamento/questionario-feedback/sintese.md) · [Entrevistas](../levantamento/entrevista-feedback/sintese.md)

### 2.2. Declaração de posição do produto

A aplicação web organiza o processo de feedback nas empresas. Ela apoia o registro de conversas informais, a preparação de feedbacks formais com evidências, a coleta de diferentes perspectivas no 360° e o acompanhamento de planos de ação. O histórico permite recuperar o que foi discutido, identificar ações em aberto e verificar a evolução.

## 3. Stakeholders e usuários

### 3.1. Organização usuária

Define os responsáveis pelo processo de feedback e as regras de acesso aos registros.

### 3.2. Papéis de usuário

| Perfil | Participação no sistema |
| --- | --- |
| **Responsável pela organização** | Administra usuários, perfis, cargos e vínculos. Mantém perguntas padrão por cargo, agenda e consulta feedbacks diretos da organização e define a autonomia dos gestores. Cria e configura o 360°, revisa a síntese e compartilha resultados agregados. |
| **Gestor** | Cria, agenda e registra feedbacks diretos e planos de ação para seus liderados diretos quando tem autonomia ou aprovação. Consulta o histórico dos feedbacks em que participou e responde ao 360° quando convidado. |
| **Colaborador** | Consulta os feedbacks em que participou. Em registros já criados, pode acrescentar fatos, fazer autoavaliação e informar o progresso das ações atribuídas. Responde ao 360° quando convidado. |

O vínculo de gestão admite vários níveis. Um gestor pode ter liderados diretos e também receber feedback do gestor acima. As permissões por operação estão na [lista de requisitos](lista-geral-reformulada.md#4-perfis-de-acesso).

### 3.3. Principais necessidades

- Registrar feedbacks do dia a dia com pouco esforço e consultar o histórico antes de uma nova conversa.
- Discutir o trabalho com critérios claros e fatos do período, considerando as responsabilidades e os objetivos profissionais da pessoa.
- Ouvir colegas e liderados, além do gestor, e proteger a autoria das respostas do 360°.
- Saber o que foi acordado, quem ficou responsável e se a ação gerou o resultado esperado.

## 4. Papel do sistema

O sistema apoia o registro, a consulta e o acompanhamento do feedback. No 360°, também organiza a coleta e a revisão das contribuições. As pessoas discutem o feedback, decidem o que fazer e verificam os resultados com evidências do trabalho.

## 5. Funcionalidades

### 5.1. Escopo proposto para a primeira versão

1. **Feedback direto informal.** Registrar de forma breve o fato, o impacto e o que vale manter ou ajustar. Nas conversas entre colegas ou de colaborador para chefe, o responsável registra em nome dos envolvidos.
2. **Feedback direto formal.** Agendar e preparar a conversa com objetivo, período, critérios e evidências. Os participantes podem trazer fatos sobre o trabalho, e quem recebe pode apresentar sua autoavaliação. O responsável ou o gestor autorizado registra o feedback e o plano de ação.
3. **Feedback 360°.** O responsável define critérios, participantes e prazo e revisa a síntese antes de liberar os resultados agregados. Gestores e colaboradores contribuem quando convidados.
4. **Histórico e plano de ação.** Consultar feedbacks anteriores e acompanhar as ações ligadas a eles. Registrar o resultado esperado, quem executa, quem verifica, o prazo, a data de verificação e a evidência esperada.

## 6. Confidencialidade e histórico

O responsável consulta o feedback direto da organização, e gestor e colaborador consultam os registros em que participaram. No 360°, cada resposta individual fica disponível a quem a enviou, e o responsável consulta somente os resultados agregados de outras pessoas. Correções e complementos entram no histórico com data e autoria, preservando o registro original.

## 7. Base do levantamento

A proposta usa as [duas entrevistas recentes](../levantamento/entrevista-feedback/sintese.md), o [questionário](../levantamento/questionario-feedback/sintese.md), a [pesquisa bibliográfica](../levantamento/pesquisa-literatura/sintese.md) e a [análise do Spidergap](../levantamento/sistemas-analogos/spidergap/analise.md). O questionário e a entrevista com a gerente descrevem uma mesma experiência de trabalho.
