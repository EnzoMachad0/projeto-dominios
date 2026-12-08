# CU-FB03 — Solicitar e decidir autorização de feedback direto

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: um gestor sem autonomia obtém, ou não, permissão para criar um feedback direto específico.

## Ator principal

**Gestor** sem autonomia para criar feedback direto.

## Atores de suporte

**Responsável pela organização**, que decide a solicitação.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Gestor | Obter a decisão rápido e saber o que ela permite. |
| Responsável pela organização | Controlar quais gestores registram feedback direto e sobre quem. |
| Liderado (destinatário) | Ter feedbacks registrados apenas por quem tem vínculo de gestão e permissão. |

## Pré-condições

1. O gestor está autenticado (CU-FB13).
2. O responsável definiu que esse gestor não tem autonomia (CU-FB09).
3. O destinatário é liderado imediato do gestor (RN-FB18).

## Garantias de sucesso (pós-condições)

1. Existe uma solicitação com gestor, destinatário, modalidade (informal ou formal), situação, responsável que decidiu e data da decisão (RN-FB19).
2. Se aprovada, ela permite criar **um** feedback daquela modalidade para aquele destinatário e agendar a conversa correspondente (RN-FB19, RN-FB20).
3. A decisão fica visível ao gestor e ao responsável e gera um evento de auditoria (RNF-FB06).

## Garantias mínimas

Uma solicitação recusada não libera nenhuma criação. A decisão não pode ser alterada depois de registrada.

## Gatilho

O gestor tenta registrar ou preparar um feedback direto (CU-FB01, CU-FB02) ou agendar uma conversa (CU-FB11) sem ter autonomia.

## Fluxo principal de sucesso

1. O gestor solicita autorização para criar um feedback direto.
2. O sistema apresenta os liderados imediatos do gestor e as modalidades.
3. O gestor escolhe o destinatário e a modalidade e, se quiser, escreve uma justificativa.
4. O sistema verifica que o destinatário é liderado imediato e que não há solicitação pendente igual. Grava a solicitação como **PENDENTE** e a mostra nas pendências dos responsáveis da organização.
5. O responsável consulta as solicitações pendentes.
6. O sistema apresenta gestor, destinatário, modalidade, justificativa e data.
7. O responsável aprova a solicitação.
8. O sistema registra a decisão com o responsável e a data, muda a solicitação para **APROVADA** e grava o evento de auditoria.
9. O gestor consulta a decisão e segue para o CU-FB01 ou o CU-FB02.
10. Quando o feedback é criado, o sistema marca a solicitação como **UTILIZADA**.

## Extensões (fluxos alternativos)

- **4a. Já existe solicitação pendente ou aprovada e não utilizada para o mesmo destinatário e modalidade.** O sistema informa a solicitação existente e não cria outra.
- **4b. O destinatário deixou de ser liderado imediato.** O sistema recusa a solicitação.
- **7a. O responsável recusa.** O sistema registra a decisão, o responsável e a data e muda a solicitação para **RECUSADA**. O gestor não pode criar o feedback (especificação, seção 3.2).
- **9a. O gestor quer outro destinatário ou outra modalidade.** A aprovação não se aplica. É preciso nova solicitação (RN-FB19).
- **\*a. O responsável muda a autonomia do gestor para "com autonomia" enquanto há solicitações pendentes.** As solicitações continuam registradas e podem ser decididas. A criação passa a não depender delas.

## Requisitos especiais

- Somente responsáveis da mesma organização decidem (RN-FB01, RNF-FB06).
- A decisão registra o autor e a data, sem expor conteúdo de feedbacks (RNF-FB06).

## Frequência de ocorrência

Depende da política de autonomia adotada por cada organização.

## Questões em aberto

- A aprovação expira se não for utilizada? Os requisitos não definem prazo. Ponto PV-01 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF-FB17 |
| Regras de negócio | RN-FB18, RN-FB19, RN-FB20 |
| Requisitos não funcionais | RNF-FB06 |
| Critérios de aceitação | CA-FB04 |
| Processo | Etapa "Verificar autonomia, solicitar e decidir a aprovação" nos [BPMN do feedback direto](../modelos/processo/README.md) |
| Entidades | CONTA, VINCULO_GESTAO, SOLICITACAO_AUTORIZACAO, EVENTO_AUDITORIA |
