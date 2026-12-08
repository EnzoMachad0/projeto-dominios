# CU-FB01 — Registrar feedback direto informal

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: o registrador grava, em uma sessão, uma conversa informal que já aconteceu.

## Ator principal

**Registrador**: o responsável pela organização ou um gestor autorizado (RN-FB19).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Quem deu o feedback | Ter a devolutiva registrada com fidelidade e identificada como sua. |
| Quem recebeu o feedback | Consultar depois o fato, o impacto e o que vale manter ou ajustar. Não ver o registro exposto a terceiros. |
| Responsável pela organização | Manter um histórico consultável dos feedbacks da organização. |
| Gestor | Registrar com pouco esforço o feedback que deu a um liderado. |
| Organização | Tratar os registros com acesso restrito a quem participou e ao responsável. |

## Pré-condições

1. O registrador está autenticado (CU-FB13).
2. A conversa informal já aconteceu entre as pessoas, fora do sistema (processo, seção 4).
3. Quem deu e quem recebeu o feedback têm contas na mesma organização do registrador.

## Garantias de sucesso (pós-condições)

1. Existe um feedback direto **informal** em situação **REGISTRADO**, com data da devolutiva, origem, destinatário, registrador, fato e contexto, impacto, mensagem, natureza (positivo, construtivo ou ambos) e o que manter ou mudar (RN-FB02).
2. O registro fica disponível aos participantes e ao responsável pela organização, e a ninguém mais (RN-FB01).
3. Se o registrador vinculou um plano, ele existe com ao menos uma ação completa (RF-FB10).
4. Se o registro usou uma autorização aprovada, a solicitação passa a **UTILIZADA** (RN-FB19).

## Garantias mínimas

Nenhum registro fica parcialmente gravado. Uma tentativa sem permissão não grava nada e não revela dados das pessoas envolvidas.

## Gatilho

Depois de uma conversa pontual, alguém pede o registro ou o próprio gestor decide registrar o feedback que deu.

## Fluxo principal de sucesso

1. O registrador solicita registrar um feedback informal.
2. O sistema apresenta as pessoas que o registrador pode indicar como destinatário. Para o responsável, são as pessoas da organização. Para o gestor, são seus liderados imediatos, desde que ele tenha autonomia ou uma autorização aprovada para aquele destinatário (RN-FB18, RN-FB19).
3. O registrador indica quem deu e quem recebeu o feedback e a data da devolutiva.
4. O sistema verifica a combinação. O responsável pode registrar entre colegas e de forma ascendente, em nome dos envolvidos. O gestor só registra o feedback que ele próprio deu a um liderado imediato (RN-FB19).
5. O registrador descreve o fato e o contexto, o impacto e a mensagem. Indica se a mensagem contém pontos positivos, construtivos ou ambos e o que vale manter ou mudar.
6. O sistema informa quem poderá consultar o registro (RN-FB01).
7. O registrador confirma a gravação.
8. O sistema valida os campos obrigatórios e grava o feedback como **REGISTRADO**, identificando quem deu, quem recebeu e quem registrou (RF-FB02).
9. O sistema informa que o feedback foi registrado e oferece vincular um plano de ação.
10. O registrador informa que não há ação posterior. O caso termina.

## Extensões (fluxos alternativos)

- **2a. O gestor não tem autonomia nem autorização aprovada.** O sistema informa que a criação depende de aprovação e oferece abrir a solicitação (CU-FB03). O caso termina sem registro.
- **3a. Origem e destinatário são a mesma pessoa.** O sistema rejeita a combinação e pede outra.
- **4a. O gestor indica outra pessoa como origem, ou um destinatário que não é seu liderado imediato.** O sistema rejeita a operação e explica a regra (RN-FB19).
- **4b. A autorização aprovada foi dada para outro destinatário ou para a modalidade formal.** O sistema informa que é preciso uma nova aprovação (RN-FB19).
- **8a. Falta um campo obrigatório.** O sistema indica o campo e o que corrigir, preservando o restante do preenchimento (RNF-FB04).
- **8b. Ocorre falha na gravação.** O sistema informa que o registro não foi confirmado e preserva o preenchimento para nova tentativa, sem criar duplicata (RNF-FB05).
- **10a. Há ação a executar ou verificar depois.** O registrador vincula um plano ao feedback e registra cada ação com o que fazer, o resultado esperado, o executor, o verificador, o prazo de execução, a data de verificação e a evidência esperada (RF-FB02, RF-FB10). O sistema grava o plano e mostra as ações nas pendências do executor e do verificador (RF-FB11).
- **\*a. A conta de um dos envolvidos é desativada durante o preenchimento.** O sistema mantém a identificação da pessoa no registro (RN-FB10) e permite concluir a gravação.

## Requisitos especiais

- A autorização é verificada no servidor, inclusive por link direto (RNF-FB06).
- Formulário operável por teclado, com rótulos e mensagens de erro que indicam o que corrigir (RNF-FB04).
- Gravação em até 2 segundos no percentil 95, nas condições de homologação (RNF-FB02).

## Lista de variantes tecnológicas e de dados

- A data da devolutiva pode ser anterior à data do registro.
- A natureza da mensagem é um valor entre positivo, construtivo ou ambos.

## Frequência de ocorrência

Algumas vezes por mês por gestor, segundo a [entrevista com a gestora](../levantamento/entrevista-feedback/sintese.md).

## Questões em aberto

- O colaborador pode registrar sozinho um feedback informal que recebeu ou deu? Pelos requisitos atuais, não: o registro depende do responsável ou do gestor autorizado. Ponto PV-03 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF-FB02, RF-FB10, RF-FB11 |
| Regras de negócio | RN-FB01, RN-FB02, RN-FB03, RN-FB10, RN-FB18, RN-FB19 |
| Requisitos não funcionais | RNF-FB02, RNF-FB04, RNF-FB05, RNF-FB06 |
| Critérios de aceitação | CA-FB02, CA-FB05 |
| Processo | [Feedback direto informal](../modelos/processo/README.md#feedback-direto-informal) |
| Entidades | FEEDBACK_DIRETO, SOLICITACAO_AUTORIZACAO, PLANO_ACAO, ACAO |
