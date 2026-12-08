# CU-FB03 — Configurar e abrir ciclo 360°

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

**Responsável pela organização** que administra o ciclo. Se a pessoa avaliada for um responsável, outro responsável da organização administra o ciclo (RN-FB04).

## Atores de apoio

**Pessoa avaliada**, que pode indicar nomes de observadores (RF-FB05).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Pessoa avaliada | Ser observada por quem conhece seu trabalho, sob mais de uma perspectiva, e saber antes como a síntese será apresentada. |
| Observadores | Saber antes de responder quem verá o quê e que sua resposta individual é privada. |
| Responsável pela organização | Montar um questionário adequado, com escala comum, e acompanhar o ciclo sem acesso às respostas. |

## Pré-condições

1. O ator está autenticado como responsável pela organização (CU-FB07).
2. Pessoa avaliada e observadores têm contas ativas na organização (CU-FB08).

## Garantias de sucesso

1. O ciclo fica aberto com pessoa avaliada, objetivo, período observado, data e hora de encerramento, questionário, escala, modo de comparação, participantes por perspectiva e regras de acesso (RF-FB05).
2. A versão do questionário, a escala, as referências, os participantes e o prazo ficam fixos (RN-FB05, RN-FB13).
3. Cada participante recebe o convite, o questionário e as regras de acesso e de sigilo da autoria (RF-FB06).

## Garantias mínimas

Enquanto não é aberto, o ciclo não aceita respostas. Mudanças no modelo de questionário depois da abertura não afetam o ciclo (RN-FB13).

## Gatilho

A organização decide reunir perspectivas sobre o trabalho de uma pessoa.

## Fluxo principal de sucesso

1. O ator solicita preparar um ciclo 360° e indica a pessoa avaliada.
2. O sistema verifica que o ator pode administrar o ciclo daquela pessoa (RN-FB04).
3. O ator informa objetivo, período observado e data e hora de encerramento.
4. O ator copia um modelo de questionário ou monta um novo, com perguntas organizadas por competência, e define a quais perspectivas cada pergunta se aplica (RF-FB13, RN-FB13).
5. O ator escolhe a escala, comum a todas as perspectivas, e o modo de comparação: só o desempenho atual, atual comparado a uma referência única ou notas atual e desejada (RF-FB14, RN-FB14).
6. O ator seleciona os participantes por relação de trabalho (gestor, pares, liderados e outros) e decide se haverá autoavaliação.
7. O sistema mostra as pessoas indicadas pela pessoa avaliada, se houver, e verifica as regras de composição: cada observador em um único grupo, ao menos duas perspectivas de outras pessoas e, se a pessoa avaliada exerce liderança, os liderados que puderam observá-la (RN-FB04).
8. O ator confirma os participantes.
9. O sistema apresenta a revisão do ciclo, com as regras de acesso e sigilo que serão informadas aos participantes.
10. O ator solicita a abertura.
11. O sistema fixa a configuração, abre a coleta e envia a cada participante o questionário e as regras (RF-FB06, RN-FB05).

## Extensões

**2a. A pessoa avaliada é o próprio ator, ou outro responsável que só o ator poderia administrar.**

1. O sistema impede que o ator administre o próprio ciclo e indica que outro responsável deve fazê-lo (RN-FB04).

**4a. O ator altera um modelo de questionário.**

1. A alteração vale para novos ciclos; ciclos abertos mantêm sua versão (RN-FB13, RNF-FB08).

**5a. O modo escolhido é a referência única.**

1. O ator define a nota esperada para cada pergunta antes da abertura (RN-FB15).

**7a. A composição não cumpre as regras.**

1. O sistema indica o que falta, por exemplo uma segunda perspectiva ou os liderados de quem exerce liderança, e não permite a abertura (RN-FB04).

**7b. A pessoa avaliada ainda não indicou nomes.**

1. O ator pode aguardar a indicação ou seguir sem ela; a indicação é opcional (RF-FB05).

**10a. O ator desiste antes de abrir.**

1. A preparação fica salva, sem convites, e pode ser retomada.

## Requisitos especiais

- A partir da abertura, a coordenação acompanha pendências sem acessar o conteúdo das respostas (RN-FB05).
- Critérios, escala e prazo de um novo ciclo são ajustados na aplicação, sem alteração de código (RNF-FB08).

## Questões em aberto

- Quais grupos de relação, além de gestor, pares e liderados, a organização pode usar (por exemplo, clientes internos)?
- Quem pode indicar nomes, e até quando, antes da confirmação dos participantes?

## Rastreabilidade

RF-FB05, RF-FB06, RF-FB13, RF-FB14 · RN-FB04, RN-FB05, RN-FB13, RN-FB14, RN-FB15 · RNF-FB08 · Processo #61, seção 6 · [BPMN do 360°](../../modelos/processo/reformulado/README.md#feedback-360) · CA-FB06, CA-FB07
