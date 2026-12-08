# CU-FB05 — Revisar e compartilhar a síntese do 360°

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

**Responsável pela organização** que conduz a devolutiva do ciclo (RN-FB08). Se a pessoa avaliada for um responsável, outro responsável conduz (RN-FB04).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Pessoa avaliada | Receber uma síntese que compare perspectivas de forma justa e indique o que manter e desenvolver. |
| Observadores | Ter a autoria protegida: nenhuma nota, comentário ou exemplo que permita identificá-los. |
| Responsável que conduz a devolutiva | Ajustar destaques e comentários antes de compartilhar, sem alterar as notas calculadas. |

## Pré-condições

1. A coleta do ciclo foi encerrada, no prazo ou após o último envio (RN-FB06).
2. O ator está autenticado e é quem conduz a devolutiva do ciclo.

## Garantias de sucesso

1. A síntese revisada fica disponível aos destinatários autorizados, sem respostas individuais nem nomes de respondentes (RN-FB08).
2. As notas calculadas são preservadas; os ajustes de destaques e comentários ficam registrados (RN-FB17).
3. A coleta permanece encerrada (RN-FB08).
4. A liberação fica registrada com data e responsável (RNF-FB06).

## Garantias mínimas

Sem revisão ou sem proteção de autoria possível, a síntese não é compartilhada e fica restrita, com a causa informada ao ator (RNF-FB09).

## Gatilho

O encerramento da coleta.

## Fluxo principal de sucesso

1. O sistema gera a síntese agregada por pergunta, competência e perspectiva, conforme o modo de comparação do ciclo (RF-FB07, RF-FB15, RN-FB15, RN-FB16).
2. O sistema exclui da média as indicações de observação insuficiente, omite resultados com menos de três observadores com notas válidas e sinaliza as limitações de comparação (RN-FB07, RN-FB16).
3. O sistema sugere pontos fortes e prioridades de desenvolvimento (RN-FB17).
4. O ator solicita revisar a síntese do ciclo.
5. O sistema apresenta a síntese, os resultados omitidos com o motivo e os comentários e exemplos que serão exibidos.
6. O ator indica limites da comparação, redige ou omite comentários e ajusta a seleção e a ordem dos destaques (RF-FB07, RN-FB17).
7. O ator solicita o compartilhamento.
8. O sistema verifica se a revisão foi feita e se as regras de proteção de autoria são atendidas (RN-FB07, RN-FB08).
9. O sistema libera a versão revisada aos destinatários autorizados e registra a publicação (RN-FB08, RNF-FB06).
10. A pessoa avaliada consulta a síntese liberada e, separadamente, a própria autoavaliação (RN-FB07).

## Extensões

**2a. Um grupo tem menos de três observadores com nota válida em um critério.**

1. O ator pode reunir perspectivas comparáveis, se o agrupamento proteger a autoria e as mesmas notas não aparecerem em outro grupo. Caso contrário, o resultado fica omitido com a indicação da limitação (RN-FB07).

**8a. Falta revisão ou há risco de identificação.**

1. O sistema bloqueia o compartilhamento, mantém a síntese restrita e informa a causa (RNF-FB09). O ator volta ao passo 6.

**8b. Um gestor tenta liberar a síntese.**

1. O sistema recusa: a liberação exige o responsável autorizado (CA-FB08).

**\*a. Antes do compartilhamento, o ciclo é cancelado.**

1. A síntese não é liberada; o registro do ciclo e as respostas recebidas são preservados (CU-FB13, RN-FB06).

**\*b. Após o compartilhamento, a síntese precisa de correção.**

1. A correção gera nova versão vinculada à anterior, com a mesma proteção de autoria (RN-FB08, RN-FB10).

## Requisitos especiais

- Nenhum perfil consulta respostas individuais de outra pessoa, nem o responsável (RN-FB05, CA-FB08).
- A liberação acontece em transação, sem publicação parcial (RNF-FB05).

## Questões em aberto

- Além da pessoa avaliada, quem são os destinatários autorizados da síntese (por exemplo, o gestor da pessoa)?
- No 360°, quem conduz a conversa de devolutiva? O BPMN reformulado registra a mesma dúvida.

## Rastreabilidade

RF-FB07, RF-FB15 · RN-FB04, RN-FB05, RN-FB06, RN-FB07, RN-FB08, RN-FB10, RN-FB15, RN-FB16, RN-FB17 · RNF-FB05, RNF-FB06, RNF-FB09 · Processo #61, seção 6, passo 4 · [BPMN do 360°](../../modelos/processo/reformulado/README.md#feedback-360) · CA-FB07, CA-FB08
