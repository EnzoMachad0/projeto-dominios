# CU-FB04 — Configurar e abrir ciclo 360°

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: o administrador do ciclo deixa um ciclo 360° aberto para respostas.

## Ator principal

**Administrador do ciclo**: um responsável pela organização que não é a pessoa avaliada (RN-FB04).

## Atores de suporte

**Pessoa avaliada**, que pode indicar observadores.

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Pessoa avaliada | Receber perspectivas de quem de fato observou seu trabalho, inclusive dos liderados quando exerce liderança. |
| Convidados | Saber antes de responder quem verá o quê e como a autoria será protegida. |
| Responsável pela organização | Reutilizar modelos de questionário e comparar resultados com critérios e escala comuns. |
| Organização | Garantir que as regras do ciclo não mudem depois da abertura. |

## Pré-condições

1. O administrador está autenticado (CU-FB13).
2. A pessoa avaliada tem conta ativa na organização.

## Garantias de sucesso (pós-condições)

1. Existe um ciclo **ABERTO** com pessoa avaliada, objetivo, período observado, data e hora de encerramento, questionário, escala, modo de avaliação, participantes por perspectiva e regras de acesso (RF-FB05).
2. O questionário, a escala, as referências e os participantes ficam fixos (RN-FB05, RN-FB13).
3. Cada participante recebe acesso à sua resposta pendente, com as regras de acesso e de sigilo da autoria (RF-FB06).

## Garantias mínimas

Enquanto não aberto, o ciclo pode ser alterado sem efeito para ninguém. Um ciclo que não cumpre as regras de participação não é aberto.

## Gatilho

A organização decide fazer um 360° para uma pessoa, por exemplo para avaliar sua liderança.

## Fluxo principal de sucesso

1. O administrador solicita criar um ciclo 360° e escolhe a pessoa avaliada.
2. O sistema verifica que o administrador não é a pessoa avaliada e cria o ciclo **EM_PREPARACAO**.
3. O administrador informa o objetivo, o período observado e a data e hora de encerramento.
4. O administrador copia um modelo de questionário ou monta um do zero, organizando as perguntas por competência. Ajusta a redação, a ordem e as perspectivas que respondem a cada pergunta (RF-FB13, RN-FB13).
5. O administrador escolhe o modo de avaliação: apenas desempenho atual, comparação com uma referência única ou notas atual e desejada (RF-FB14). No modo de referência única, informa a nota esperada de cada pergunta (RN-FB15).
6. O sistema apresenta a escala padrão de 1 a 5 e a opção "não tive oportunidade de observar" (RN-FB14).
7. O administrador seleciona os participantes e a perspectiva de cada um (gestor, par, liderado ou outra relação de trabalho) e indica se haverá autoavaliação.
8. O sistema sugere, a partir dos vínculos de gestão, o gestor e os liderados da pessoa avaliada. Se ela exerce liderança, sinaliza os liderados que ainda não foram incluídos (RN-FB04).
9. O administrador registra as regras de acesso: quem recebe a síntese e quem conduz a devolutiva.
10. O administrador confirma os participantes e solicita a abertura.
11. O sistema valida que cada observador está em uma única perspectiva, que há ao menos duas perspectivas de outras pessoas e que o encerramento está no futuro (RN-FB04).
12. O sistema copia o questionário, fixa participantes, escala, referências, prazo e regras e muda o ciclo para **ABERTO** (RN-FB05). Registra o evento de auditoria.
13. O sistema disponibiliza a cada participante sua resposta pendente (CU-FB05) e mostra ao administrador a lista de pendências, sem conteúdo.

## Extensões (fluxos alternativos)

- **2a. O administrador é a pessoa avaliada.** O sistema recusa. Outro responsável pela organização deve administrar o ciclo (RN-FB04).
- **7a. A pessoa avaliada indica observadores.** O sistema registra as indicações como sugestões. O administrador aceita ou recusa cada uma, e a decisão final é dele (RN-FB04).
- **7b. O mesmo observador é colocado em duas perspectivas.** O sistema recusa e pede uma única perspectiva (RN-FB04).
- **11a. Há menos de duas perspectivas de outras pessoas.** O sistema impede a abertura e explica a regra.
- **11b. A pessoa avaliada exerce liderança e nenhum liderado foi incluído.** O sistema alerta e pede confirmação de que os liderados não tiveram oportunidade de observar a atuação (RN-FB04).
- **11c. O modo de referência única tem pergunta sem nota esperada.** O sistema indica as perguntas incompletas.
- **12a. O modelo de origem é alterado depois da abertura.** A alteração vale apenas para novos ciclos (RN-FB13, AD08).
- **\*a. O administrador cancela o ciclo antes de abrir.** O ciclo vai para **CANCELADO** com o motivo (CU-FB12).

## Requisitos especiais

- A lista de pendências mostra apenas quem ainda não enviou. Nunca mostra o conteúdo das respostas (RN-FB05).
- A abertura acontece em uma única operação: ou tudo é fixado, ou nada muda (RNF-FB05).

## Frequência de ocorrência

Por pessoa avaliada, em ciclos definidos pela organização.

## Questões em aberto

- Os convidados recebem convite por e-mail? Os requisitos só pedem que a resposta pendente apareça na aplicação. Ponto PV-05 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF-FB05, RF-FB06, RF-FB13, RF-FB14 |
| Regras de negócio | RN-FB04, RN-FB05, RN-FB13, RN-FB14, RN-FB15 |
| Requisitos não funcionais | RNF-FB05, RNF-FB06, RNF-FB08 |
| Critérios de aceitação | CA-FB06, CA-FB07 |
| Processo | [Feedback 360°](../modelos/processo/README.md#feedback-360) |
| Entidades | CICLO_360, MODELO_QUESTIONARIO, PERGUNTA_CICLO, PARTICIPANTE_360, EVENTO_AUDITORIA |
