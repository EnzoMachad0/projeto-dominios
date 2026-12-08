# CU-FB07 — Acompanhar ações do plano

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: o executor informa o progresso de uma ação e o verificador decide o desfecho na data combinada.

## Atores principais

- **Executor**: quem executa a ação. Geralmente é quem recebeu o feedback.
- **Verificador**: quem verifica o resultado. Geralmente é quem registrou o feedback.

Executor e verificador são papéis de cada ação, e não perfis. Qualquer perfil pode assumi-los.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Executor | Saber o que fazer e até quando, registrar o que fez e ter apoio quando algo impedir a ação. |
| Verificador | Concluir apenas com evidência compatível com o resultado esperado. |
| Responsável pela organização | Ver os planos da organização e se as ações geraram resultado. |
| Pessoa que deu o feedback | Saber se o que foi combinado aconteceu. |

## Pré-condições

1. O ator está autenticado (CU-FB13).
2. Existe uma ação **ABERTA** em um plano vinculado a um feedback (CU-FB01, CU-FB02 ou CU-FB06), atribuída ao ator como executor ou verificador.

## Garantias de sucesso (pós-condições)

1. O progresso e as evidências ficam registrados com autor e data.
2. A ação termina **CONCLUIDA** com evidência compatível, ou **ENCERRADA** com motivo, ou continua **ABERTA** com nova data de verificação após um ajuste (RN-FB11).
3. Quando todas as ações estão concluídas ou encerradas, o plano termina (RN-FB11).

## Garantias mínimas

Nenhum registro anterior de progresso ou verificação é apagado ou sobrescrito. O executor e o verificador veem apenas os dados necessários à ação (RN-FB09).

## Gatilho

A ação aparece nas pendências do ator, ou vence o prazo de execução ou a data de verificação.

## Fluxo principal de sucesso

1. O executor consulta suas pendências.
2. O sistema apresenta as ações atribuídas, destacando as vencidas, com o que fazer, o resultado esperado, o prazo e a evidência esperada (RF-FB11).
3. O executor escolhe uma ação e registra o progresso, com evidências descritas ou referências a documentos existentes (RF-FB09).
4. O sistema grava o registro com autor e data.
5. Na data de verificação, o verificador consulta suas verificações pendentes.
6. O sistema apresenta a ação, o resultado esperado, a evidência esperada e os registros do executor.
7. O verificador compara a evidência com o resultado esperado e registra a conclusão com a evidência verificada.
8. O sistema muda a ação para **CONCLUIDA**.
9. O sistema verifica se todas as ações do plano estão concluídas ou encerradas e, nesse caso, conclui o plano.

## Extensões (fluxos alternativos)

- **7a. Falta evidência ou o resultado não foi alcançado.** O verificador registra se o executor teve oportunidade e apoio. Ajusta a ação, o apoio ou o prazo e marca nova data de verificação. A ação continua **ABERTA**, e o ajuste fica no histórico (RN-FB11).
- **7b. A ação deixou de ser pertinente.** O verificador registra o motivo e a ação vai para **ENCERRADA** (RN-FB11).
- **7c. O verificador tenta concluir sem registrar evidência.** O sistema recusa (RN-FB11).
- **3a. O executor tenta registrar a conclusão.** O sistema recusa: só o verificador conclui.
- **\*a. O responsável pela organização consulta os planos da organização.** O sistema apresenta os planos, e o responsável pode registrar verificações (lista geral, seção 4).
- **\*b. Um terceiro tenta acessar a ação por link direto.** O sistema recusa (RNF-FB06).

## Requisitos especiais

- A lista de pendências separa ações a executar e verificações a fazer e mostra as vencidas (RF-FB11).
- As regras de conclusão e de término do plano são cobertas por testes automatizados (RNF-FB07).

## Frequência de ocorrência

Contínua: a cada progresso e em cada data de verificação.

## Questões em aberto

- O sistema avisa por e-mail sobre ações vencidas? Os requisitos só pedem mostrar as pendências na aplicação. Ponto PV-05 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF-FB09, RF-FB10, RF-FB11 |
| Regras de negócio | RN-FB09, RN-FB10, RN-FB11 |
| Requisitos não funcionais | RNF-FB06, RNF-FB07 |
| Critérios de aceitação | CA-FB09 |
| Processo | [Plano de ação](../modelos/processo/README.md#plano-de-ação) |
| Entidades | PLANO_ACAO, ACAO, REGISTRO_ACAO, EVIDENCIA |
