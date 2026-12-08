# Protótipo

Versão 0.2 — 8 de dezembro de 2026. Situação: **telas a produzir**.

O [protótipo no Figma](https://www.figma.com/design/pD7rcKYlK7cQ0M5KidV1kL/PulsarRH?node-id=1-3&t=DMEMqjiEkqlY5LWK-1) e suas capturas foram feitos para um escopo anterior, com coletas recíprocas e os perfis RH, Gestor e Profissional. Eles estão registrados em [primeira-etapa/docs/prototipos](../../primeira-etapa/docs/prototipos/README.md) e não correspondem aos requisitos desta documentação.

Este documento lista as telas que os [casos de uso](../casos-de-uso/README.md) exigem. Ele serve de roteiro para refazer o protótipo. A coluna "Tela existente" indica telas do Figma que podem ser aproveitadas com ajustes.

## 1. Inventário de telas

Perfis: Responsável pela organização (Resp.) e Colaborador (Colab.). Gestor é o papel de quem tem liderados diretos, inclusive o responsável. "Todos" inclui qualquer conta.

| ID | Tela | Perfil | Caso de uso | Requisitos | Tela existente |
| --- | --- | --- | --- | --- | --- |
| TF01 | Entrar e recuperar acesso | Todos | CU-13 | RF01 | T01, com recuperação de acesso |
| TF02 | Início com pendências: ações a executar, verificações e respostas 360°, sem envio por e-mail | Todos | CU-07, CU-05 | RF06, RF11 · RN22 | T03a, T03b, como referência de layout |
| TF03 | Contas: lista e formulário com perfil (Responsável ou Colaborador), cargo e gestor imediato | Resp. | CU-09 | RF01 · RN18 | T04, T05, trocando time por cargo e gestor |
| TF04 | Cargos e perguntas padrão por cargo | Resp. | CU-10 | RF12 | T08, T09, trocando grupo por cargo |
| TF05 | *Removida na versão 0.2: o fluxo de aprovação deixou de existir.* | — | — | — | — |
| TF06 | *Removida na versão 0.2: o fluxo de aprovação deixou de existir.* | — | — | — | — |
| TF07 | *Removida na versão 0.2: o fluxo de aprovação deixou de existir.* | — | — | — | — |
| TF08 | Registrar feedback informal, com aviso de quem verá o registro | Resp., Gestor | CU-01 | RF02 · RN02 | — |
| TF09 | Preparar feedback formal: objetivo, período, critérios, perguntas sugeridas e agendamento | Resp., Gestor | CU-02, CU-11 | RF03, RF16 | — |
| TF10 | Preparação do formal vista pelos participantes: fatos, evidências e autoavaliação | Todos | CU-02 | RF03 | — |
| TF11 | Registrar a conversa formal com o plano de ação | Resp., Gestor | CU-02 | RF04, RF10 · RN03 | — |
| TF12 | Agenda de conversas: agendar, reagendar e cancelar | Resp., Gestor; consulta por todos | CU-11 | RF16 · RN20 | — |
| TF13 | Modelos de questionário 360° por competência | Resp. | CU-10 | RF13 | T08, como referência |
| TF14 | Novo ciclo 360°: dados, questionário, modo de avaliação e participantes por perspectiva | Resp. | CU-04 | RF05, RF13, RF14 · RN04 | T11 a T13b, como referência do assistente |
| TF15 | Acompanhamento do ciclo: pendências sem conteúdo, prorrogação do prazo e cancelamento | Resp. | CU-04, CU-12 | RF06 · RN05, RN06 | T14, T15 |
| TF16 | Responder ao 360°: regras de sigilo, escala e observação insuficiente | Todos | CU-05 | RF06, RF14 · RN14 | T16a, como referência |
| TF17 | Revisão da síntese: resultados, grupo "outros", omissões, destaques e compartilhamento com a pessoa avaliada e o gestor imediato | Resp. | CU-06 | RF07, RF15 · RN07, RN08 | — |
| TF18 | Síntese liberada; autoavaliação separada, só para a pessoa avaliada | Pessoa avaliada, gestor imediato | CU-06 | RF07 · RN07, RN08.7 | T23a, como referência |
| TF19 | Registrar devolutiva do 360° com plano | Resp. | CU-06 | RF08, RF10 | — |
| TF20 | Ação do plano: progresso, evidências e verificação | Todos (executor, verificador) | CU-07 | RF11 · RN11 | — |
| TF21 | Histórico por pessoa, modalidade e período, com complementos; o gestor vê também os liderados diretos | Todos | CU-08 | RF09, RF18 · RN01, RN10 | T23a, T23b, como referência |
| TF22 | Privacidade: aviso, meus dados, exportação e contestação | Todos | CU-14 | RF19.1 a RF19.5 · RN21.1 | — |
| TF23 | Prazo de retenção da organização | Resp. | CU-14 | RF19.6 · RN21.2 | — |

## 2. Critérios para o protótipo

- Cada tela de registro informa quem poderá consultar o conteúdo (RN01, RN05).
- Telas operáveis por teclado, com foco visível, rótulos e mensagens que indicam o que corrigir (RNF04).
- Nas telas do 360°, nenhuma visão de outra pessoa mostra respostas individuais ou nomes de quem respondeu (RN05, RN08).
- Os dados de exemplo são fictícios.

## 3. Situação

As telas TF01 a TF23, exceto as removidas TF05 a TF07, ainda não foram produzidas. O achado AA08 da [auditoria](../auditoria/auditoria-conformidade-iso.md) acompanha essa pendência.
