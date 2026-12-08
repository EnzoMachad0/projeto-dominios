# CU-FB04 — Responder ao feedback 360°

| Campo | Informação |
| --- | --- |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposta para validação com o stakeholder (#25) |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: enviar a contribuição para um ciclo em uma sessão.

## Ator principal

**Participante convidado**, de qualquer perfil. Pode ser observador ou a própria pessoa avaliada, na autoavaliação.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Observador | Responder com segurança de que sua resposta individual é privada e poder indicar quando não observou um comportamento. |
| Pessoa avaliada | Receber observações de quem conhece seu trabalho, sem que notas sem base distorçam a síntese. |
| Responsável que administra o ciclo | Saber quem ainda falta responder, sem ver o conteúdo. |

## Pré-condições

1. O participante está autenticado (CU-FB07).
2. Existe um ciclo aberto em que o participante foi convidado, dentro do prazo (CU-FB03).
3. O participante ainda não fez o envio final naquele ciclo (RN-FB06).

## Garantias de sucesso

1. A resposta fica registrada com um envio final, com nota na escala ou indicação de observação insuficiente em cada pergunta aplicável e exemplos opcionais (RF-FB06, RN-FB14).
2. A resposta individual fica disponível apenas para quem a enviou (RN-FB05).
3. A pendência do participante deixa de aparecer para a coordenação.

## Garantias mínimas

Não há envio duplicado nem parcial (RNF-FB05). Nenhum outro participante, nem a coordenação, vê o conteúdo da resposta (RN-FB05).

## Gatilho

O participante recebe o convite para o ciclo.

## Fluxo principal de sucesso

1. O participante solicita ver os ciclos para os quais foi convidado.
2. O sistema lista os ciclos abertos com a pessoa avaliada, o prazo e se o envio está pendente.
3. O participante escolhe um ciclo.
4. O sistema apresenta as regras de acesso e de sigilo da autoria e as perguntas aplicáveis à perspectiva do participante, organizadas por competência, com a escala do ciclo (RF-FB06, RN-FB13).
5. Para cada pergunta, o participante informa uma nota ou indica que não teve oportunidade de observar, e pode acrescentar um exemplo (RN-FB14).
6. No modo atual e desejado, o participante informa as duas notas (RF-FB14).
7. O participante solicita o envio.
8. O sistema apresenta um resumo e avisa que o envio é final.
9. O participante confirma.
10. O sistema verifica que o ciclo está aberto e no prazo e que não houve envio anterior, e registra o envio de forma atômica (RN-FB06, RNF-FB05).
11. O sistema confirma o envio. Se todos os participantes previstos tiverem enviado, a coleta é encerrada (RN-FB06).

## Extensões

**2a. Não há ciclos pendentes.**

1. O sistema informa e o caso de uso termina.

**3a. O participante tenta abrir um ciclo para o qual não foi convidado, por exemplo por link direto.**

1. O sistema recusa o acesso (RNF-FB06, CA-FB06).

**5a. O participante deixa uma pergunta aplicável sem nota nem indicação de observação insuficiente.**

1. O sistema indica a pergunta pendente e preserva as demais respostas (RNF-FB04).

**10a. O prazo venceu ou o ciclo foi cancelado durante o preenchimento.**

1. O sistema rejeita o envio e informa o motivo (RN-FB06).

**10b. Falha ou repetição do envio.**

1. O sistema mantém o último estado confirmado e não duplica a resposta (RNF-FB05).

**\*a. A pessoa avaliada responde à autoavaliação.**

1. O fluxo é o mesmo. A autoavaliação aparece separada na consulta privada da pessoa avaliada e não entra nas médias de outras perspectivas (RN-FB07).

## Requisitos especiais

- A resposta individual, inclusive exemplos, só é consultada pelo autor (RN-FB05, RNF-FB06).
- Operável por teclado (RNF-FB04).

## Questões em aberto

- Os requisitos não preveem salvar a resposta como rascunho antes do envio final. A validação deve confirmar se o participante pode interromper e retomar.
- O participante pode consultar a própria resposta depois do envio? A RN-FB05 permite. No protótipo, só a tela T23b, da primeira etapa, mostra algo semelhante.

## Rastreabilidade

RF-FB06, RF-FB14 · RN-FB05, RN-FB06, RN-FB07, RN-FB13, RN-FB14 · RNF-FB04, RNF-FB05, RNF-FB06 · Processo #61, seção 6, passo 3 · [BPMN do 360°](../../modelos/processo/reformulado/README.md#feedback-360) · CA-FB06
