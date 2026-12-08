# CU-FB01 — Registrar feedback direto informal

| Campo | Informação |
| --- | --- |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposta para validação com o stakeholder (#25) |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: registrar, em uma sessão, uma conversa informal que já aconteceu.

## Ator principal

**Responsável pela organização** ou **Gestor autorizado**. O responsável registra em nome dos envolvidos quando o feedback é entre colegas ou ascendente. O gestor registra o feedback que deu a um liderado imediato (RN-FB19).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Quem deu o feedback | Ter a devolutiva registrada como foi dada, com o fato e o impacto. |
| Quem recebeu o feedback | Consultar o que foi dito e o que vale manter ou ajustar, e saber quem registrou. |
| Responsável pela organização | Manter o histórico da organização e controlar quais gestores registram sem aprovação. |
| Organização | Ter registros que não se alteram depois de gravados e só são vistos por quem participou ou administra. |

## Pré-condições

1. O ator está autenticado com conta ativa na organização (CU-FB07, RN-FB01).
2. A conversa entre as pessoas já aconteceu, fora do sistema.
3. Se o ator for gestor, o destinatário é seu liderado imediato (RN-FB18).

## Garantias de sucesso

1. O feedback fica gravado como informal, com quem deu, quem recebeu, quem registrou, data, fato e contexto, impacto, mensagem e classificação (RF-FB02, RN-FB02).
2. Quem deu e quem recebeu passam a consultar o registro, assim como o responsável da organização (RN-FB01).
3. Se houver ação posterior, o plano fica vinculado ao feedback (RF-FB10, RN-FB03).

## Garantias mínimas

Nenhum registro é gravado pela metade. Um gestor sem autonomia nem aprovação não grava o registro (RN-FB19).

## Gatilho

Depois de uma conversa sobre um fato pontual, o ator decide registrá-la.

## Fluxo principal de sucesso

1. O ator solicita registrar um feedback informal.
2. O sistema pede quem deu e quem recebeu o feedback. Para o gestor, sugere ele mesmo como quem deu e lista apenas seus liderados imediatos.
3. O ator informa os participantes.
4. O sistema verifica se o ator pode registrar aquele feedback: o responsável pode registrar qualquer feedback direto da organização; o gestor, apenas o que deu a um liderado imediato e se tiver autonomia ou aprovação para aquele registro (RN-FB19).
5. O sistema pede a data da devolutiva, o fato e o contexto, o impacto, a mensagem, o que vale manter ou ajustar e se a mensagem contém pontos positivos, construtivos ou ambos (RN-FB02).
6. O ator preenche os campos e indica que não há ação posterior.
7. O sistema valida os campos obrigatórios e grava o registro com o ator como quem registrou e a data do registro (RN-FB10).
8. O sistema confirma a gravação e disponibiliza o registro aos participantes (RN-FB01).

## Extensões

**4a. O gestor não tem autonomia e não há aprovação para aquele feedback.**

1. O sistema informa que o registro depende de aprovação e oferece enviar a solicitação ao responsável (CU-FB09).
2. O caso de uso termina sem gravação. Após a aprovação, o gestor pode retomar a partir do passo 1.

**4b. O gestor tenta registrar um feedback ascendente, entre colegas ou para quem não é seu liderado imediato.**

1. O sistema recusa a operação e informa que esse registro cabe ao responsável da organização (RN-FB19).

**6a. Há ação que exige execução ou verificação posterior.**

1. O ator indica que haverá plano de ação.
2. Para cada ação, o ator informa o que fazer, o resultado esperado, quem executa, quem verifica, o prazo de execução, a data de verificação e a evidência esperada (RF-FB10).
3. O sistema grava o feedback e o plano juntos e mostra as ações aos responsáveis (RF-FB11). Segue o passo 8.

**7a. Falta um campo obrigatório.**

1. O sistema indica o campo e o que corrigir, preservando o restante do preenchimento (RNF-FB04).

**7b. Falha na gravação.**

1. O sistema informa que o registro não foi confirmado e mantém o último estado confirmado, sem duplicar o registro (RNF-FB05).

**\*a. Depois da gravação, alguém percebe um erro no registro.**

1. A correção é feita como complemento vinculado ao original, com autoria e data próprias (CU-FB15, RN-FB10).

## Requisitos especiais

- Autorização verificada no servidor, inclusive em acesso por link direto (RNF-FB06).
- Operável por teclado, com campos rotulados (RNF-FB04).

## Questões em aberto

- O gestor precisa de autonomia ou aprovação também para registrar o informal que deu ao liderado? O BPMN reformulado registra a mesma dúvida.
- O colaborador não registra feedback informal. Quando ele dá um feedback a um colega, depende do responsável para o registro (RN-FB19). A validação deve confirmar essa restrição.

## Rastreabilidade

RF-FB02, RF-FB10, RF-FB11 · RN-FB01, RN-FB02, RN-FB03, RN-FB10, RN-FB18, RN-FB19 · RNF-FB04, RNF-FB05, RNF-FB06 · Processo #61, seção 4 · [BPMN do feedback informal](../../modelos/processo/reformulado/README.md#feedback-direto-informal) · CA-FB02
