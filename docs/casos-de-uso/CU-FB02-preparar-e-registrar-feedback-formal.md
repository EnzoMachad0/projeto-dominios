# CU-FB02 — Preparar e registrar feedback direto formal

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: o condutor prepara uma conversa formal e, depois dela, registra a devolutiva e o plano de ação. A preparação e o registro podem ocorrer em sessões diferentes.

## Ator principal

**Condutor**: o responsável pela organização ou um gestor autorizado (RN-FB19).

## Atores de suporte

**Participantes** (quem dá e quem recebe o feedback), que podem acrescentar fatos à preparação. Quem recebe pode apresentar a autoavaliação.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Quem recebe | Conhecer antes o objetivo, o período e os critérios, levar fatos e autoavaliação e sair com um plano claro. |
| Quem dá | Preparar a conversa com evidências e o histórico autorizado. |
| Responsável pela organização | Ter conversas formais com critérios comuns por cargo e planos verificáveis. |
| Organização | Preservar o roteiro usado em cada conversa, mesmo que o catálogo mude depois. |

## Pré-condições

1. O condutor está autenticado (CU-FB13).
2. Se o condutor for gestor, quem recebe é seu liderado imediato, e o gestor tem autonomia ou uma autorização aprovada para um feedback formal a essa pessoa (CU-FB03).

## Garantias de sucesso (pós-condições)

1. Existe um feedback direto **formal** em situação **REGISTRADO**, com os elementos da RN-FB02, o objetivo, o período, os critérios e as perguntas usadas na preparação.
2. As perguntas padrão sugeridas foram copiadas para a preparação. Mudanças posteriores no catálogo não as alteram (RN-FB12).
3. Existe um plano vinculado com **ao menos uma ação**, inclusive quando o objetivo é manter uma prática (RN-FB03).
4. As ações aparecem nas pendências do executor e do verificador (RF-FB11).
5. Se o registro usou uma autorização aprovada, a solicitação passa a **UTILIZADA**.

## Garantias mínimas

O sistema não finaliza o registro formal sem plano. Contribuições dos participantes já gravadas na preparação são preservadas mesmo que a conversa seja cancelada.

## Gatilho

Gestor ou liderado propõe uma conversa formal, por exemplo a conversa trimestral relatada na [entrevista com a gestora](../levantamento/entrevista-feedback/sintese.md).

## Fluxo principal de sucesso

**Preparação**

1. O condutor solicita iniciar a preparação de um feedback formal e indica quem dá e quem recebe.
2. O sistema verifica a permissão do condutor para essa dupla (RN-FB19).
3. O condutor informa o objetivo, o período observado e os critérios (comportamentos ou resultados esperados).
4. O sistema sugere as perguntas padrão vinculadas ao cargo de quem recebe (RF-FB12, RN-FB12).
5. O condutor mantém, exclui ou reordena as sugestões e acrescenta perguntas específicas para a conversa.
6. O condutor agenda a conversa com data e hora (CU-FB11).
7. O sistema grava a preparação em situação **EM_PREPARACAO**, copia as perguntas escolhidas e disponibiliza à dupla o objetivo, o período, os critérios, as perguntas, o histórico autorizado e as evidências (RF-FB03).
8. Os participantes acrescentam fatos e evidências do período. Quem recebe registra a autoavaliação.
9. O sistema grava cada contribuição com autoria e data.

**Conversa** (fora do sistema)

10. A dupla conversa, compara a atuação com os critérios e decide o que manter, desenvolver ou mudar.

**Registro**

11. O condutor solicita registrar a conversa.
12. O sistema apresenta a preparação e as contribuições.
13. O condutor registra a data da devolutiva, o fato e o contexto, o impacto, a mensagem, a natureza (positivo, construtivo ou ambos) e o que manter ou mudar (RN-FB02).
14. O condutor registra ao menos uma ação com o que fazer, o resultado esperado, o executor, o verificador, o prazo de execução, a data de verificação e a evidência esperada (RF-FB04, RF-FB10).
15. O sistema valida o registro e o plano, grava ambos em uma única operação e muda o feedback para **REGISTRADO** (RNF-FB05).
16. O sistema informa a conclusão e mostra as ações nas pendências dos responsáveis.

## Extensões (fluxos alternativos)

- **2a. O gestor não tem autonomia nem autorização aprovada para essa dupla.** O sistema oferece abrir a solicitação (CU-FB03) e não cria a preparação.
- **2b. A autorização foi dada para outro destinatário ou para a modalidade informal.** O sistema exige nova aprovação (RN-FB19).
- **4a. O cargo de quem recebe não tem perguntas padrão ativas.** O sistema informa isso, e o condutor monta o roteiro só com perguntas específicas.
- **6a. A conversa é reagendada ou cancelada.** Tratado no CU-FB11. Se for cancelada, a preparação fica em situação **CANCELADO**, com autoria e data, e as contribuições são preservadas (RN-FB20).
- **8a. Um participante tenta editar a contribuição de outra pessoa.** O sistema recusa. Cada contribuição pertence ao seu autor.
- **14a. O condutor tenta finalizar sem ação.** O sistema informa que o formal exige ao menos uma ação e mantém o preenchimento (RN-FB03).
- **15a. Falta um campo obrigatório no registro ou em uma ação.** O sistema indica o campo e o que corrigir, preservando o restante (RNF-FB04).
- **15b. Falha na gravação.** Nada é gravado parcialmente. O sistema preserva o preenchimento para nova tentativa (RNF-FB05).

## Requisitos especiais

- A permissão é verificada no servidor em cada passo, inclusive para participantes que acessam a preparação por link direto (RNF-FB06).
- A preparação mostra apenas o histórico que cada participante já pode consultar (RN-FB01, RN-FB09).

## Lista de variantes tecnológicas e de dados

- Evidências podem ser descritas no próprio registro ou referenciar documentos existentes (RF-FB09).

## Frequência de ocorrência

Periódica por liderado. A gestora entrevistada relata conversas trimestrais.

## Questões em aberto

- O responsável pode iniciar o formal sem passar pelo fluxo de aprovação, como mostra o segundo evento de início do BPMN? Pelos requisitos atuais, sim, pois a RN-FB19 só exige aprovação do gestor. Ponto PV-02 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF-FB03, RF-FB04, RF-FB09, RF-FB10, RF-FB12, RF-FB16 |
| Regras de negócio | RN-FB01, RN-FB02, RN-FB03, RN-FB09, RN-FB12, RN-FB19, RN-FB20 |
| Requisitos não funcionais | RNF-FB04, RNF-FB05, RNF-FB06, RNF-FB08 |
| Critérios de aceitação | CA-FB03, CA-FB04 |
| Processo | [Feedback direto formal](../modelos/processo/README.md#feedback-direto-formal) |
| Entidades | FEEDBACK_DIRETO, PERGUNTA_PREPARACAO, CONTRIBUICAO, EVIDENCIA, AGENDAMENTO, PLANO_ACAO, ACAO |
