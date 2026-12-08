# OrangeHRM Starter: como o sistema apoia o processo de feedback

Análise feita em 06/12/2026 para a [issue #60](https://github.com/EnzoMachad0/projeto-dominios/issues/60), com o mesmo roteiro da [análise do Culture Amp](../culture-amp/processo.md): o que dá início a cada fluxo, quem participa, o que fica registrado, como chega a devolutiva, quais encaminhamentos surgem e como o fluxo termina.

## Fontes e limites

A análise se baseia no [teste feito no demo público](teste.md) (versão 5.9.1), citado pelos passos (por exemplo, T-B4), e na central de ajuda oficial (O1 a O8, listadas no registro do teste). Diferentemente do Culture Amp, aqui o comportamento foi observado em uso, com dados fictícios e três perfis: RH, supervisor e colaboradora.

O teste cobre o que o sistema permite fazer, não como as organizações que o usam conduzem o feedback. O envio de e-mails não pôde ser verificado no demo.

## Visão geral dos fluxos

O OrangeHRM tem dois fluxos de desempenho, independentes entre si:

| Fluxo | Gatilho | Quem participa | Devolutiva | Término | Evidência |
| --- | --- | --- | --- | --- | --- |
| Avaliação de desempenho | RH cria e ativa a avaliação | RH, colaborador, supervisor direto | Automática quando o supervisor conclui | Supervisor conclui; a avaliação fica somente leitura | T-B1 a T-B11 |
| Registro contínuo (*tracker*) | RH cria o *tracker* de um colaborador | RH, colaborador, revisores escolhidos pelo RH | Imediata: todos os participantes veem os registros | Não há término definido | T-A5, T-C1 a T-C5 |

## 1. Avaliação de desempenho (formal)

**Início.** O RH cria a avaliação de um colaborador, informando período, prazo e o avaliador, que só pode ser o supervisor direto (T-B1). Os critérios são os indicadores (KPIs) cadastrados para o cargo, com uma escala numérica; não há critérios por pessoa (T-A4). Enquanto não é ativada, a avaliação é um rascunho invisível para o colaborador e para o supervisor (T-B2).

**Participantes e etapas** (T-B2 a T-B9):

1. Ativada a avaliação, colaborador e supervisor veem uma pendência no painel inicial.
2. O colaborador faz a autoavaliação: nota e comentário por KPI e um comentário geral. Pode salvar e voltar depois; ao concluir, não edita mais.
3. O supervisor vê a autoavaliação assim que ela é concluída, nunca antes, e escreve a própria avaliação no mesmo formato.
4. O supervisor finaliza com data, nota final e comentário final.

Não há outros avaliadores, calibração nem etapa de aprovação.

**Devolutiva.** Não existe uma ação de liberar o resultado: quando o supervisor conclui, o colaborador passa a ver tudo — as duas avaliações, a nota final e o comentário final (T-B10). Antes disso, vê só o status da avaliação do supervisor (T-B8). O sistema não registra se houve conversa, e o colaborador não tem como responder, contestar ou confirmar a leitura (T-B10).

**Encaminhamentos.** Nenhum. O sistema não oferece meta, plano de ação ou nova avaliação a partir do resultado (T-D).

**Término.** A conclusão pelo supervisor encerra a avaliação de forma irreversível: o sistema avisa que a ação não pode ser desfeita, e nem o RH consegue editar ou reabrir — só excluir (T-B9, T-B11). O prazo não tem efeito: o sistema aceita avaliações com prazo vencido e não sinaliza atraso (T-B12).

## 2. Registro contínuo (*trackers*)

**Início.** Só o RH cria um *tracker*, para um colaborador, e escolhe um ou mais revisores; o colaborador não escolhe (T-A5).

**Registro.** Revisores e o próprio colaborador registram fatos com título, classificação positiva ou negativa e comentário; a data é automática (T-C1, T-C3).

**Visibilidade e devolutiva.** Todos os participantes veem todos os registros, com autor e data, assim que são feitos. Não há aviso no painel, nem anonimato (T-C2, T-C3). Cada pessoa só edita ou exclui os próprios registros; segundo a central, o RH edita os de todos (O4, T-C4).

**Ligação com a avaliação.** Nenhuma: os registros não aparecem na tela da avaliação, e o supervisor precisa abrir o *tracker* à parte para consultá-los (T-C5).

**Término.** Não há encerramento previsto; o *tracker* acumula registros indefinidamente.

## 3. Contribuições para o projeto

Cada contribuição é uma possibilidade para a definição do processo na [#61](https://github.com/EnzoMachad0/projeto-dominios/issues/61), não uma decisão.

| Observado no OrangeHRM | Necessidade do projeto | Fonte da necessidade |
| --- | --- | --- |
| Registro de fatos positivos e negativos ao longo do período, pelo supervisor e pelo colaborador | Lembrar fatos concretos do período na preparação da devolutiva | [Questionário](../../questionario/sintese.md), P03, P04, P12; dor "histórico perdido ou disperso" ([registro da primeira etapa](../../../../primeira-etapa/docs/modelos/processo/README.md)) |
| Registros separados da avaliação (T-C5) | Mostra o que evitar: o fato registrado precisa estar à mão na hora de avaliar | [Questionário](../../questionario/sintese.md), P12 |
| Critérios fixos por cargo | Critérios comuns, mas sem espaço para perguntas individuais | [Questionário](../../questionario/sintese.md), P04, P11 |
| Supervisor vê a autoavaliação antes de avaliar; o colaborador só vê o resultado no fim | Confrontar com a regra de independência, segundo a qual cada avaliação é respondida sem acesso às demais | Regra de independência das avaliações ([registro da primeira etapa](../../../../primeira-etapa/docs/requisitos/lista-geral.md)) |
| Resultado liberado automaticamente na conclusão, sem resposta do colaborador | Definir quem libera o resultado e se o colaborador pode responder ou confirmar a conversa | Regra de liberação de resultados por gestor ou RH ([registro da primeira etapa](../../../../primeira-etapa/docs/requisitos/lista-geral.md)) |
| Avaliação termina na nota final, sem plano nem acompanhamento | Mostra o que evitar: os combinados precisam ser registrados e retomados | [Questionário](../../questionario/sintese.md), P05, P06; dor "ações combinadas sem registro nem acompanhamento" ([registro da primeira etapa](../../../../primeira-etapa/docs/modelos/processo/README.md)) |
| Prazo sem efeito (T-B12) | Definir o que acontece quando uma avaliação passa do prazo | Requisito de acompanhamento e encerramento de coletas ([registro da primeira etapa](../../../../primeira-etapa/docs/requisitos/lista-geral.md)) |

## 4. Dúvidas para a definição do processo (#61)

- O registro contínuo do projeto deve ser um *tracker* aberto por colaborador, como aqui, ou registros soltos ligados a cada feedback?
- O gestor deve ver a autoavaliação antes de escrever a própria avaliação, como aqui e no Culture Amp, ou só depois, como determinava a regra de independência das avaliações?
- O colaborador deve poder responder ou contestar o resultado?
- Uma avaliação concluída pode ser corrigida? Por quem, e com que registro?
