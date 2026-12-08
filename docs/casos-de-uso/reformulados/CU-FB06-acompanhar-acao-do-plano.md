# CU-FB06 — Acompanhar ação do plano

| Campo | Informação |
| --- | --- |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposta para validação com o stakeholder (#25) |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário.

## Ator principal

**Executor** da ação, que registra progresso e evidências, e **Verificador**, que registra o resultado da verificação (RF-FB11). São papéis atribuídos na ação; podem ser exercidos por qualquer perfil.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Executor | Saber o que fazer e até quando, e mostrar o que fez. |
| Verificador | Verificar o resultado com evidência na data combinada e ajustar a ação quando faltar oportunidade ou apoio. |
| Quem recebeu o feedback | Ver os combinados retomados e a própria evolução registrada. |
| Responsável pela organização | Consultar os planos da organização e as pendências vencidas. |

## Pré-condições

1. Existe um plano vinculado a um feedback, com a ação atribuída ao ator (CU-FB01, CU-FB02 ou CU-FB14).
2. O ator está autenticado (CU-FB07).

## Garantias de sucesso

1. Progresso, evidências e o resultado da verificação ficam registrados na ação, com autoria e data (RF-FB11, RN-FB10).
2. A ação termina concluída com evidência compatível, ajustada com nova verificação ou encerrada com motivo (RN-FB11).
3. O plano termina quando todas as ações estão concluídas ou encerradas (RN-FB11).

## Garantias mínimas

Uma ação não é concluída sem evidência registrada pelo verificador (RN-FB11). O executor só consulta os dados necessários à ação (RN-FB09).

## Gatilho

A ação aparece entre as pendências do executor ou chega a data de verificação.

## Fluxo principal de sucesso

1. O ator solicita ver suas ações e verificações pendentes.
2. O sistema lista as ações atribuídas ao ator, com prazo de execução e data de verificação, destacando as vencidas (RF-FB11).
3. O executor escolhe uma ação.
4. O sistema apresenta o que fazer, o resultado esperado, a evidência esperada e os dados do feedback de origem que o executor pode consultar (RN-FB09).
5. O executor registra o progresso e anexa ou descreve evidências (RF-FB09, RF-FB11).
6. Na data de verificação, o verificador abre a ação.
7. O sistema apresenta o resultado esperado e as evidências registradas.
8. O verificador compara a evidência com o resultado esperado e registra a conclusão (RN-FB11).
9. O sistema marca a ação como concluída e, se todas as ações do plano estiverem concluídas ou encerradas, marca o plano como terminado (RN-FB11).

## Extensões

**8a. Falta evidência ou resultado.**

1. O verificador registra se houve oportunidade e apoio para executar a ação.
2. O verificador ajusta a ação, o apoio ou o prazo e marca nova data de verificação (RN-FB11).
3. A ação volta às pendências do executor e do verificador.

**8b. A ação deixou de ser pertinente.**

1. O verificador registra o motivo e encerra a ação (RN-FB11).

**8c. O executor tenta registrar a conclusão da própria ação sem ser o verificador.**

1. O sistema recusa: a conclusão cabe ao verificador (RN-FB11).

**4a. O executor tenta consultar partes do feedback de origem que não lhe foram autorizadas.**

1. O sistema mostra apenas os dados necessários à ação (RN-FB09).

## Requisitos especiais

- Registros não são apagados; correções viram complementos (RN-FB10).
- O responsável pela organização consulta os planos da organização e pode registrar verificações (lista geral, seção 4).

## Questões em aberto

- Se executor e verificador forem a mesma pessoa, a conclusão é aceita? Os requisitos não proíbem.
- Há avisos fora da aplicação (por exemplo, e-mail) para ações vencidas? A lacuna A01 da arquitetura segue aberta.

## Rastreabilidade

RF-FB09, RF-FB10, RF-FB11 · RN-FB09, RN-FB10, RN-FB11 · RNF-FB06, RNF-FB07 · Processo #61, seção 7 · [BPMN do plano de ação](../../modelos/processo/reformulado/README.md#plano-de-ação) · CA-FB09
