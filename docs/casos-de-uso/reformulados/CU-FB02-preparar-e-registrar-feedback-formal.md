# CU-FB02 — Preparar e registrar feedback direto formal

| Campo | Informação |
| --- | --- |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposta para validação com o stakeholder (#25) |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário. A preparação e o registro podem ocorrer em sessões diferentes, separadas pela conversa, que acontece fora do sistema.

## Ator principal

**Responsável pela organização** ou **Gestor autorizado**, para seus liderados imediatos (RN-FB19).

## Atores de apoio

**Participantes** da conversa (quem dá e quem recebe), que acrescentam fatos; quem recebe pode apresentar autoavaliação (RF-FB03).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Quem dá o feedback | Chegar à conversa com fatos do período, critérios claros e perguntas adequadas ao cargo. |
| Quem recebe o feedback | Trazer contexto e entregas que o outro pode desconhecer, e sair com combinados claros. |
| Responsável pela organização | Padronizar critérios pelas perguntas do cargo e manter o histórico com plano de ação. |

## Pré-condições

1. O ator está autenticado com conta ativa na organização (CU-FB07).
2. Se o ator for gestor, quem recebe é seu liderado imediato e o gestor tem autonomia ou aprovação para aquela conversa (RN-FB18, RN-FB19).

## Garantias de sucesso

1. A preparação reúne objetivo, período, critérios, perguntas, histórico autorizado, evidências, fatos dos participantes e, se houver, a autoavaliação (RF-FB03).
2. O feedback formal fica registrado com os elementos da RN-FB02 e um plano com ao menos uma ação (RF-FB04, RN-FB03).
3. As perguntas usadas ficam fixas no registro, mesmo que o catálogo mude depois (RN-FB12).

## Garantias mínimas

O registro formal não é finalizado sem plano de ação. Recusa de aprovação impede a criação (RN-FB19).

## Gatilho

O ator decide preparar uma conversa formal com alguém, por iniciativa própria ou a pedido da pessoa.

## Fluxo principal de sucesso

**Preparação**

1. O ator solicita iniciar um feedback formal e indica quem dá e quem recebe.
2. O sistema verifica a autorização do ator para aquela dupla (RN-FB19).
3. O ator informa objetivo, período e critérios e agenda a conversa com data e hora (RF-FB16, RN-FB20).
4. O sistema sugere as perguntas padrão do cargo de quem recebe (RF-FB12, RN-FB12).
5. O ator mantém ou retira perguntas sugeridas e acrescenta perguntas específicas para a conversa.
6. O sistema grava a preparação, mostra a agenda aos participantes e lhes dá acesso ao objetivo, ao período, aos critérios, às perguntas, ao histórico autorizado e às evidências (RF-FB03, RF-FB09).
7. Os participantes acrescentam fatos e evidências do período; quem recebe apresenta sua autoavaliação.

**Registro após a conversa**

8. O ator solicita registrar o feedback daquela preparação.
9. O sistema apresenta a preparação e pede os elementos da devolutiva: data, fato e contexto, impacto, mensagem, o que manter ou mudar e a classificação positiva, construtiva ou ambas (RN-FB02).
10. O ator preenche a devolutiva e registra ao menos uma ação, com o que fazer, o resultado esperado, quem executa, quem verifica, o prazo de execução, a data de verificação e a evidência esperada (RF-FB10).
11. O sistema valida que há ao menos uma ação completa e grava o feedback formal com o plano, preservando as perguntas usadas (RF-FB04, RN-FB03, RN-FB12).
12. O sistema confirma a gravação e mostra as ações e verificações aos responsáveis (RF-FB11).

## Extensões

**2a. O gestor não tem autonomia para aquela conversa.**

1. O sistema oferece enviar uma solicitação de aprovação ao responsável, com gestor, destinatário e modalidade (CU-FB09).
2. O caso de uso fica suspenso. Se aprovado, o gestor retoma no passo 3; a aprovação vale para aquele feedback e seu agendamento (RN-FB19). Se recusado, a criação não ocorre.

**2b. O feedback é ascendente (do liderado para o gestor).**

1. Apenas o responsável da organização pode criar e registrar (RN-FB19).

**3a. A conversa precisa ser reagendada ou cancelada.**

1. O ator altera data e hora ou cancela. O sistema avisa os participantes e mantém o agendamento cancelado no histórico, com autoria e data (RF-FB16, RN-FB20).

**3b. O ator altera quem recebe ou a modalidade depois de uma aprovação.**

1. O sistema exige nova aprovação (RN-FB19).

**4a. Não há perguntas padrão para o cargo.**

1. O sistema informa e o ator cria as perguntas da conversa.

**10a. O objetivo é manter uma prática que já funciona.**

1. A ação registra a prática a manter e como será verificada. O plano continua obrigatório (RN-FB03).

**11a. Nenhuma ação foi registrada.**

1. O sistema não finaliza o registro e indica a falta do plano, preservando o preenchimento (RN-FB03, RNF-FB04).

## Requisitos especiais

- Alterações no catálogo de perguntas valem só para novas preparações (RN-FB12, RNF-FB08).
- Autorização verificada no servidor em cada operação (RNF-FB06).

## Questões em aberto

- O responsável pode iniciar o formal sem passar pelo fluxo de aprovação? O BPMN reformulado registra a mesma dúvida.
- Os participantes podem editar fatos acrescentados por outro participante antes da conversa?

## Rastreabilidade

RF-FB03, RF-FB04, RF-FB09, RF-FB10, RF-FB11, RF-FB12, RF-FB16, RF-FB17 · RN-FB02, RN-FB03, RN-FB12, RN-FB18, RN-FB19, RN-FB20 · RNF-FB04, RNF-FB06, RNF-FB08 · Processo #61, seção 5 · [BPMN do feedback formal](../../modelos/processo/reformulado/README.md#feedback-direto-formal) · CA-FB03, CA-FB04
