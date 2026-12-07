# OrangeHRM Starter: teste do processo de feedback

Teste feito em 06/12/2026 para a [issue #60](https://github.com/EnzoMachad0/projeto-dominios/issues/60). O objetivo foi observar no OrangeHRM Starter os mesmos pontos analisados no [Culture Amp](culture-amp-processo.md): o que dá início ao fluxo, quem participa, o que fica registrado, como chega a devolutiva, quais encaminhamentos surgem e como o fluxo termina. A análise do processo a partir deste teste está em [orangehrm-processo.md](orangehrm-processo.md).

O OrangeHRM Starter é a versão de código aberto (GPL-3.0) do OrangeHRM (O8). Segundo a central de ajuda (O1 a O8), o módulo de desempenho tem dois recursos: avaliações por indicadores do cargo, feitas pelo colaborador e pelo supervisor, e *trackers*, em que se registram fatos positivos e negativos ao longo do tempo. O teste confirmou essas afirmações e esclareceu pontos que a central não cobre.

## Ambiente e método

- **Data:** 06/12/2026, à noite (horário de Brasília). O servidor registra as datas em UTC, já em 07/12/2026.
- **Ambiente:** demo público <https://opensource-demo.orangehrmlive.com>, OrangeHRM OS 5.9.1. O usuário de administrador (`Admin`) é exibido na tela de entrada.
- **Método:** navegador controlado por script (Playwright). Cada tela foi aberta com o usuário do personagem correspondente.
- **Preparação:** cargo, funcionários, usuários, KPIs, *tracker* e a segunda avaliação foram criados pela API REST do próprio OrangeHRM (`/api/v2`), com o usuário Admin. Os formulários correspondentes foram abertos e fotografados na interface. A avaliação principal foi respondida e concluída pela interface.
- **Dados:** todos fictícios. O demo é compartilhado com qualquer visitante e reiniciado periodicamente.
- **Incidente:** no meio do teste, a senha de Bruno deixou de funcionar, embora o usuário continuasse cadastrado; provavelmente outro visitante a alterou. O Admin redefiniu as senhas de Ana e Bruno e o teste continuou.
- **Datas na tela:** o demo exibe datas no formato ano-dia-mês (por exemplo, `2026-20-12` para 20/12/2026).
- **Capturas:** na pasta [orangehrm/](orangehrm/).

## Personagens

| Personagem | Papel | Perfil de acesso |
| --- | --- | --- |
| Admin | RH que configura e cria a avaliação | Admin (usuário do demo) |
| Bruno Teste60 | Supervisor | ESS, com Ana como subordinada |
| Ana Teste60 | Colaboradora avaliada | ESS |

Ana e Bruno receberam o cargo fictício "Analista Teste60". A avaliação principal cobriu o período de 01/07/2026 a 31/12/2026, com prazo em 20/12/2026.

## A. Preparação

| Passo | Ação | Observado | Captura |
| --- | --- | --- | --- |
| A1 | Cadastrar Ana e Bruno com login de perfil ESS (O5, O7) | Cadastro concluído | — |
| A2 | Atribuir o cargo a Ana | Cargo é pré-requisito da avaliação (O1) | — |
| A3 | Definir Bruno como supervisor de Ana em *Report-to* (O6) | Supervisor é pré-requisito da avaliação (O1). Como supervisor, Bruno passa a ver o menu PIM | — |
| A4 | Criar três KPIs para o cargo, com escala de 1 a 5 | KPIs são cadastrados por cargo, com escala mínima e máxima. Não há KPI por pessoa nem por avaliação | — |
| A5 | Criar um *tracker* para Ana, com Bruno como revisor | Só o Admin cria *trackers*: o menu *Configure* não aparece para Ana e Bruno. O formulário pede nome, funcionário e revisores, e aceita mais de um revisor, escolhidos pelo Admin. O funcionário não escolhe | [A5](orangehrm/A5-form-tracker.png) |

## B. Avaliação formal

| Passo | Quem | Ação | Observado | Captura |
| --- | --- | --- | --- | --- |
| B1 | Admin | Criar a avaliação sem ativar | O formulário tem funcionário, supervisor revisor, início e fim do período, prazo e os botões *Save* e *Activate*. Ao informar um revisor que não é supervisor de Ana, o sistema recusou (erro 400). Salva sem ativar, fica *Inactive* | [B1](orangehrm/B1-form-avaliacao.png) |
| B2 | Admin | Ativar a avaliação | O rascunho não aparecia para Ana nem para Bruno. Ativada, passa a *Activated* e aparece para os dois. O aviso é um contador no painel inicial: "avaliações a avaliar" para Bruno e "autoavaliações pendentes" para Ana. Não foi possível verificar envio de e-mail | [painel do Bruno](orangehrm/notif-painel-bruno.png) |
| B3 | Ana | Preencher a autoavaliação e salvar sem concluir | Nota e comentário por KPI, mais um comentário geral. Avaliação e autoavaliação passam a *In Progress* | — |
| B4 | Bruno | Abrir a avaliação | Bruno vê apenas o status da autoavaliação ("em andamento"), sem conteúdo nem opção de expandir. Teste refeito em uma segunda avaliação, com o mesmo resultado | [B4](orangehrm/B4-bruno-expande-rascunho-ana.png) |
| B5 | Ana | Concluir a autoavaliação | Aparece a confirmação: "a avaliação ficará somente leitura; a ação não pode ser desfeita". Depois disso Ana não edita mais | — |
| B6 | Bruno | Abrir de novo a avaliação | Bruno pode expandir a autoavaliação concluída e ver notas e comentários de Ana enquanto preenche a própria avaliação | [B6](orangehrm/B6-bruno-autoavaliacao-expandida.png) |
| B7 | Bruno | Preencher a avaliação e salvar sem concluir | Nota e comentário por KPI e comentário geral. A seção de finalização pede data de conclusão, nota final e comentário final | — |
| B8 | Ana | Abrir a avaliação | Ana vê só o status da avaliação de Bruno ("em andamento"), sem conteúdo nem opção de expandir | [B8](orangehrm/B8-ana-expandido.png) |
| B9 | Bruno | Concluir com data, nota final e comentário final | Mesma confirmação de ação irreversível. A avaliação passa a *Completed*, com nota final 4 | [B9](orangehrm/B9-dialogo.png) |
| B10 | Ana | Abrir a avaliação concluída | Ana vê as duas avaliações por KPI, os comentários, a nota final e o comentário final. Não há campo de resposta, contestação nem confirmação de leitura | [B10](orangehrm/B10-ana-avaliacao-concluida.png) |
| B11 | Admin | Tentar editar ou reabrir | A avaliação concluída só tem as ações visualizar e excluir | [B11](orangehrm/B11-admin-lista.png) |
| B12 | Admin | Criar e ativar uma avaliação com prazo vencido (15/07/2026) | O sistema aceitou, pela API e pelo formulário, sem aviso. A lista não marca atraso | [B12](orangehrm/B12-lista-admin.png) |

## C. Registro contínuo (*trackers*)

| Passo | Quem | Ação | Observado | Captura |
| --- | --- | --- | --- | --- |
| C1 | Bruno | Registrar um fato positivo e um negativo sobre Ana | Cada registro tem título, classificação (positivo ou negativo) e comentário; a data é gravada automaticamente | — |
| C2 | Ana | Abrir o *tracker* | Ana vê os registros de Bruno, com autor e data. Não há aviso no painel | [C2 e C3](orangehrm/C3-ana-registrou.png) |
| C3 | Ana | Registrar um fato próprio | O registro entra no mesmo *tracker* e Bruno o vê. O cabeçalho soma os positivos e os negativos | [C2 e C3](orangehrm/C3-ana-registrou.png) |
| C4 | Ana e Bruno | Verificar quem edita ou exclui | Cada pessoa só edita ou exclui os próprios registros | [C4](orangehrm/C4-bruno-acoes.png) |
| C5 | Bruno | Procurar os registros na tela da avaliação | A tela da avaliação não mostra os registros do *tracker*. As duas funções não estão ligadas | [B6](orangehrm/B6-bruno-autoavaliacao-expandida.png) |

## D. Recursos ausentes

O módulo de desempenho tem apenas *Configure* (KPIs e *Trackers*), *Manage Reviews* (*Manage Reviews*, *My Reviews*, *Employee Reviews*), *My Trackers* e *Employee Trackers*. Não há feedback de pares, 360°, feedback informal fora do *tracker*, metas, plano de ação, registro de conversa nem anonimato. O *Buzz*, fora do módulo de desempenho, é um mural interno de publicações, curtidas e comentários, sem relação com as avaliações.

## Diferenças em relação à central de ajuda

- **Visibilidade durante a avaliação:** O2 e O3 divergiam. No teste, o supervisor vê a autoavaliação assim que ela é concluída, mesmo antes de concluir a própria avaliação; o colaborador só vê a avaliação do supervisor depois que toda a avaliação é concluída.
- **Quem cria *trackers*:** a central não dizia. Só o Admin cria e escolhe os revisores.
- **Não descrito na central:** o aviso por contador no painel, a ausência de controle de prazo vencido e a falta de ligação entre *trackers* e avaliação.

## Fontes

Central de ajuda e repositório do OrangeHRM Starter, consultados em 06/12/2026.

- O1 — [How to Create Performance Reviews](https://starterhelp.orangehrm.com/hc/en-us/articles/360018658059-How-to-Create-Performance-Reviews)
- O2 — [How to evaluate a Performance Review as a Supervisor](https://starterhelp.orangehrm.com/hc/en-us/articles/6398111746076-How-to-evaluate-a-Performance-Review-as-a-Supervisor)
- O3 — [Self Evaluating your Performance Review](https://starterhelp.orangehrm.com/hc/en-us/articles/360019459940-Self-Evaluating-your-Performance-Review)
- O4 — [My Trackers](https://starterhelp.orangehrm.com/hc/en-us/articles/4417207036818-My-Trackers)
- O5 — [How to Add an Employee](https://starterhelp.orangehrm.com/hc/en-us/articles/360018588500-How-to-Add-an-Employee)
- O6 — [How to Add/Remove a Supervisor or Subordinates](https://starterhelp.orangehrm.com/hc/en-us/articles/360018590920-How-to-Add-Remove-a-Supervisor-or-Subordinates)
- O7 — [How to Add a User Account](https://starterhelp.orangehrm.com/hc/en-us/articles/360018588480-How-to-Add-a-User-Account)
- O8 — [Repositório orangehrm/orangehrm](https://github.com/orangehrm/orangehrm)
