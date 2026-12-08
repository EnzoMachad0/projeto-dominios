# CU-01 — Registrar feedback direto informal

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: quem deu o feedback grava, em uma sessão, uma conversa informal que já aconteceu.

## Ator principal

**Registrador**: quem deu o feedback. É o gestor imediato de quem recebeu ou o responsável pela organização (RN19).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Quem deu o feedback | Ter a devolutiva registrada com fidelidade e identificada como sua. |
| Quem recebeu o feedback | Consultar depois o fato, o impacto e o que vale manter ou ajustar. Não ver o registro exposto a terceiros. |
| Responsável pela organização | Manter um histórico consultável dos feedbacks da organização. |
| Gestor | Registrar com pouco esforço o feedback que deu a um liderado. |
| Organização | Tratar os registros com acesso restrito a quem participou e ao responsável. |

## Pré-condições

1. O registrador está autenticado (CU-13).
2. A conversa informal já aconteceu entre as pessoas, fora do sistema (processo, seção 4).
3. Quem recebeu o feedback é liderado direto do registrador ou, se o registrador é responsável, uma pessoa da sua organização.

## Garantias de sucesso (pós-condições)

1. Existe um feedback direto **informal** em situação **REGISTRADO**, com data da devolutiva, origem (o registrador), destinatário, fato e contexto, impacto, mensagem, natureza (positivo, construtivo ou ambos) e o que manter ou mudar (RN02).
2. O registro fica disponível aos participantes e ao responsável pela organização, e a ninguém mais (RN01).
3. Se o registrador vinculou um plano, ele existe com ao menos uma ação completa (RF10).

## Garantias mínimas

Nenhum registro fica parcialmente gravado. Uma tentativa sem permissão não grava nada e não revela dados das pessoas envolvidas.

## Gatilho

Depois de uma conversa pontual, o gestor ou o responsável decide registrar o feedback que deu.

## Fluxo principal de sucesso

1. O registrador solicita registrar um feedback informal.
2. O sistema apresenta as pessoas que o registrador pode indicar como destinatário. Para o gestor, são seus liderados diretos. Para o responsável, são as pessoas da organização (RN18, RN19).
3. O registrador indica quem recebeu o feedback e a data da devolutiva. O sistema registra o próprio registrador como quem deu o feedback (RN19.5).
4. O sistema confirma que o registrador é o gestor imediato de quem recebeu ou o responsável (RF02.3).
5. O registrador descreve o fato e o contexto, o impacto e a mensagem. Indica se a mensagem contém pontos positivos, construtivos ou ambos e o que vale manter ou mudar.
6. O sistema informa quem poderá consultar o registro (RN01).
7. O registrador confirma a gravação.
8. O sistema valida os campos obrigatórios e grava o feedback como **REGISTRADO**, identificando quem deu e quem recebeu (RF02).
9. O sistema informa que o feedback foi registrado e oferece vincular um plano de ação.
10. O registrador informa que não há ação posterior. O caso termina.

## Extensões (fluxos alternativos)

- **3a. Origem e destinatário são a mesma pessoa.** O sistema rejeita a combinação e pede outra.
- **4a. O destinatário não é liderado direto do registrador, que não é responsável.** O sistema rejeita a operação e explica que o feedback direto só vai de cima para baixo na hierarquia (RF02.3, RN19.3).
- **4b. O registrador é um colaborador sem liderados diretos.** O sistema não oferece o registro (RN19.4).
- **8a. Falta um campo obrigatório.** O sistema indica o campo e o que corrigir, preservando o restante do preenchimento (RNF04).
- **8b. Ocorre falha na gravação.** O sistema informa que o registro não foi confirmado e preserva o preenchimento para nova tentativa, sem criar duplicata (RNF05).
- **10a. Há ação a executar ou verificar depois.** O registrador vincula um plano ao feedback e registra cada ação com o que fazer, o resultado esperado, o executor, o verificador, o prazo de execução, a data de verificação e a evidência esperada (RF02, RF10). O sistema grava o plano e mostra as ações nas pendências do executor e do verificador (RF11).
- **\*a. A conta de um dos envolvidos é desativada durante o preenchimento.** O sistema mantém a identificação da pessoa no registro (RN10) e permite concluir a gravação.

## Requisitos especiais

- A autorização é verificada no servidor, inclusive por link direto (RNF06).
- Formulário operável por teclado, com rótulos e mensagens de erro que indicam o que corrigir (RNF04).
- Gravação em até 2 segundos no percentil 95, nas condições de homologação (RNF02).

## Lista de variantes tecnológicas e de dados

- A data da devolutiva pode ser anterior à data do registro.
- A natureza da mensagem é um valor entre positivo, construtivo ou ambos.

## Frequência de ocorrência

Algumas vezes por mês por gestor, segundo a [entrevista com a gestora](../levantamento/entrevistas/sintese.md).

## Questões em aberto

- O modelo de permissões pela hierarquia (gestor para liderado direto, responsável para qualquer pessoa) aguarda validação no ponto PV-12 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF02, RF10, RF11 |
| Regras de negócio | RN01, RN02, RN03, RN10, RN18, RN19 |
| Requisitos não funcionais | RNF02, RNF04, RNF05, RNF06 |
| Critérios de aceitação | CA02, CA05 |
| Processo | [Feedback direto informal](../modelos/processo/README.md#feedback-direto-informal) |
| Entidades | FEEDBACK_DIRETO, VINCULO_GESTAO, PLANO_ACAO, ACAO |
