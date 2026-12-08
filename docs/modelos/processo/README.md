# Processo de feedback (BPMN)

O processo de feedback está definido em [definicao-processo-feedback.md](definicao-processo-feedback.md), com o resumo dos conceitos em [conceitos-feedback.md](conceitos-feedback.md). Este documento apresenta os modelos BPMN desse processo e liga cada etapa aos requisitos.

Os modelos mostram o processo como será com o sistema. Eles são derivados da [definição do processo de feedback (#61)](definicao-processo-feedback.md) e dos requisitos reformulados ([lista geral](../../requisitos/lista-geral.md) e [especificação](../../requisitos/especificacao-requisitos.md)). Situação: **proposta para validação com o stakeholder**.

Os diagramas seguem a notação BPMN 2.0. Os arquivos `.bpmn` abrem em [bpmn.io](https://demo.bpmn.io) ou no Camunda Modeler. Os `.svg` e `.png` mostram os mesmos modelos.

| Diagrama | Processo #61 | Arquivos |
| --- | --- | --- |
| Feedback direto informal | Seção 4 | [bpmn](feedback-direto-informal.bpmn) · [svg](feedback-direto-informal.svg) · [png](feedback-direto-informal.png) |
| Feedback direto formal | Seção 5 | [bpmn](feedback-direto-formal.bpmn) · [svg](feedback-direto-formal.svg) · [png](feedback-direto-formal.png) |
| Feedback 360° | Seção 6 | [bpmn](feedback-360.bpmn) · [svg](feedback-360.svg) · [png](feedback-360.png) |
| Registro e acompanhamento do plano de ação | Seção 7 | [bpmn](plano-de-acao.bpmn) · [svg](plano-de-acao.svg) · [png](plano-de-acao.png) |

**Convenções.** As tarefas manuais (ícone de mão) são conversas entre as pessoas, fora do sistema. As tarefas de usuário são feitas na aplicação. As tarefas de serviço são executadas pelo sistema. A atividade de chamada "Acompanhar plano de ação" (borda grossa e marcador +) remete ao diagrama do plano de ação.

## Feedback direto informal

![Feedback direto informal](feedback-direto-informal.svg)

| Etapa | Responsável | Requisitos |
| --- | --- | --- |
| Conversar perto da ocorrência | Participantes | P §4 |
| Registrar em nome dos envolvidos (entre colegas ou ascendente) | Responsável pela organização | RF-FB02 · RN-FB19 |
| Verificar autonomia, solicitar e decidir a aprovação | Gestor e responsável | RF-FB17 · RN-FB19 |
| Registrar o feedback dado ao liderado imediato | Gestor autorizado | RF-FB02 · RN-FB18, RN-FB19 |
| Gravar o registro e disponibilizá-lo aos participantes | Sistema | RN-FB01, RN-FB02, RN-FB10 |
| Vincular o plano quando houver ação posterior | Responsável ou gestor autorizado | RF-FB02 · RN-FB03 |

## Feedback direto formal

![Feedback direto formal](feedback-direto-formal.svg)

| Etapa | Responsável | Requisitos |
| --- | --- | --- |
| Verificar autonomia, solicitar e decidir a aprovação | Gestor e responsável | RF-FB17 · RN-FB19 |
| Agendar a conversa e definir objetivo, período e critérios | Responsável ou gestor autorizado | RF-FB03, RF-FB16 · RN-FB20 |
| Sugerir as perguntas padrão do cargo | Sistema | RF-FB12 · RN-FB12 |
| Acrescentar fatos, evidências e autoavaliação | Participantes | RF-FB03 |
| Conversar e decidir o que manter ou mudar | Participantes | P §5 |
| Registrar o feedback e ao menos uma ação | Responsável ou gestor autorizado | RF-FB04 · RN-FB03 |

## Feedback 360°

![Feedback 360°](feedback-360.svg)

| Etapa | Responsável | Requisitos |
| --- | --- | --- |
| Preparar o ciclo e o questionário | Responsável que administra o ciclo | RF-FB05, RF-FB13, RF-FB14 · RN-FB13, RN-FB14 |
| Indicar observadores e confirmar participantes | Pessoa avaliada e responsável | RF-FB05 · RN-FB04 |
| Abrir a coleta e fixar as regras | Sistema | RF-FB06 · RN-FB05 |
| Responder e acompanhar pendências | Participantes e responsável | RF-FB06 · RN-FB05, RN-FB14 |
| Encerrar a coleta e gerar a síntese | Sistema | RF-FB07, RF-FB15 · RN-FB06, RN-FB07, RN-FB15 a RN-FB17 |
| Revisar e compartilhar a síntese, ou bloquear o compartilhamento | Responsável e sistema | RF-FB07 · RN-FB08 · RNF-FB09 |
| Consultar a síntese e conversar sobre prioridades | Pessoa avaliada | P §6 |
| Registrar a devolutiva e vincular o plano | Responsável | RF-FB08 · RN-FB03 |

## Plano de ação

![Plano de ação](plano-de-acao.svg)

| Etapa | Responsável | Requisitos |
| --- | --- | --- |
| Registrar as ações do plano | Quem registrou o feedback | RF-FB10 |
| Mostrar pendências e vencimentos | Sistema | RF-FB11 |
| Executar e registrar progresso e evidências | Executor | RF-FB11 · RN-FB09 |
| Verificar e concluir, ajustar ou encerrar com motivo | Verificador | RF-FB11 · RN-FB11 |

O controle de acesso por organização, perfil, vínculo de gestão e participação (RN-FB01, RN-FB09, RNF-FB06) se aplica a todas as etapas.

## Pontos para a validação

- O gestor também precisa de autonomia ou aprovação para registrar um feedback informal dado ao liderado?
- O responsável pode iniciar o formal sem passar pelo fluxo de aprovação, como mostra o segundo evento de início?
- No 360°, a conversa de devolutiva deve ter uma etapa própria do condutor, além do registro?
