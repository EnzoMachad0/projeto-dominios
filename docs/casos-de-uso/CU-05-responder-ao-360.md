# CU-FB05 — Responder ao 360°

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: o convidado envia sua resposta ao ciclo em uma sessão.

## Ator principal

**Convidado**: qualquer usuário incluído como participante de um ciclo aberto, inclusive a pessoa avaliada na autoavaliação.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Convidado | Saber quem verá a resposta, responder só o que observou e ter a autoria protegida. |
| Pessoa avaliada | Receber observações honestas e baseadas em comportamentos. |
| Administrador do ciclo | Acompanhar quem falta responder sem ver o conteúdo. |

## Pré-condições

1. O convidado está autenticado (CU-FB13).
2. Existe um ciclo **ABERTO**, antes do encerramento, em que o convidado é participante e ainda não enviou resposta.

## Garantias de sucesso (pós-condições)

1. Existe uma única resposta do participante, com uma nota ou a indicação de observação insuficiente para cada pergunta aplicável à sua perspectiva (RF-FB06, RN-FB06).
2. A resposta fica visível apenas ao autor (RN-FB05).
3. O participante deixa de aparecer nas pendências do administrador.
4. Se foi o último participante previsto, o ciclo é encerrado (RN-FB06).

## Garantias mínimas

Nenhuma resposta parcial é registrada como enviada. O envio repetido não cria uma segunda resposta.

## Gatilho

O convidado vê a resposta pendente na aplicação.

## Fluxo principal de sucesso

1. O convidado consulta suas respostas pendentes.
2. O sistema apresenta os ciclos abertos em que ele participa, com pessoa avaliada, objetivo, período observado e prazo.
3. O convidado escolhe um ciclo.
4. O sistema apresenta as regras de acesso e de sigilo: a resposta individual é visível só ao autor, a pessoa avaliada não vê quem respondeu e os resultados aparecem apenas agregados (RF-FB06, RN-FB05).
5. O sistema apresenta as perguntas aplicáveis à perspectiva do convidado, agrupadas por competência, com a escala do ciclo. No modo atual × desejado, pede as duas notas (RF-FB14).
6. Para cada pergunta, o convidado escolhe uma nota ou "não tive oportunidade de observar" e, se quiser, escreve um exemplo (RN-FB14).
7. O convidado solicita o envio.
8. O sistema apresenta um resumo e avisa que a resposta não poderá ser alterada depois do envio.
9. O convidado confirma.
10. O sistema verifica que o ciclo continua aberto e antes do prazo, que o convidado ainda não enviou e que todas as perguntas foram respondidas. Grava a resposta em uma única operação (RN-FB06, RNF-FB05).
11. O sistema informa o envio e retira a pendência.

## Extensões (fluxos alternativos)

- **3a. O usuário não é participante do ciclo.** O sistema recusa o acesso, inclusive por link direto (CA-FB06, RNF-FB06).
- **6a. No modo atual × desejado, o convidado informa só uma das notas.** O sistema pede a nota que falta ou a indicação de observação insuficiente. Pares incompletos não entram no cálculo da diferença (RN-FB15).
- **10a. Uma pergunta ficou sem resposta.** O sistema indica a pergunta e mantém as demais respostas na tela (RNF-FB04).
- **10b. O prazo venceu ou o ciclo foi encerrado ou cancelado durante o preenchimento.** O sistema rejeita o envio e explica o motivo (RN-FB06).
- **10c. O envio é repetido por falha de conexão.** O sistema reconhece o envio já registrado e não cria duplicata (RNF-FB05).
- **10d. Era o último participante previsto.** O sistema encerra o ciclo e inicia o CU-FB06 (RN-FB06).
- **\*a. A pessoa avaliada responde a autoavaliação.** O fluxo é o mesmo. A autoavaliação aparece separada na consulta privada da pessoa avaliada (RN-FB07).

## Requisitos especiais

- O vínculo entre a resposta e o autor existe para impedir um segundo envio e permitir ao autor consultar a própria resposta. Ele nunca é exposto a outros perfis (AD06, lacuna A04 da arquitetura).
- O exemplo escrito não aparece em logs técnicos (AD04).
- Envio em até 2 segundos no percentil 95, nas condições de homologação (RNF-FB02).

## Frequência de ocorrência

Uma vez por participante e ciclo, geralmente perto do prazo.

## Questões em aberto

- A resposta pode ser salva como rascunho antes do envio final? Os requisitos não preveem rascunho. Ponto PV-09 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF-FB06, RF-FB14 |
| Regras de negócio | RN-FB05, RN-FB06, RN-FB07, RN-FB14, RN-FB15 |
| Requisitos não funcionais | RNF-FB02, RNF-FB04, RNF-FB05, RNF-FB06 |
| Critérios de aceitação | CA-FB06, CA-FB07, CA-FB08 |
| Processo | Etapa "Responder e acompanhar pendências" do [Feedback 360°](../modelos/processo/README.md#feedback-360) |
| Entidades | CICLO_360, PARTICIPANTE_360, RESPOSTA_360, ITEM_RESPOSTA |
