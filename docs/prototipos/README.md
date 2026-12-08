# Protótipo

Versão 0.1 — 8 de dezembro de 2026. Situação: **telas a produzir**.

O [protótipo no Figma](https://www.figma.com/design/pD7rcKYlK7cQ0M5KidV1kL/PulsarRH?node-id=1-3&t=DMEMqjiEkqlY5LWK-1) e suas capturas foram feitos na primeira etapa, para coletas recíprocas e os perfis RH, Gestor e Profissional. Eles estão registrados em [primeira-etapa/docs/prototipos](../../primeira-etapa/docs/prototipos/README.md) e não correspondem aos requisitos atuais.

Este documento lista as telas que os [casos de uso](../casos-de-uso/README.md) atuais exigem. Ele serve de roteiro para refazer o protótipo. A coluna "Primeira etapa" indica telas antigas que podem ser aproveitadas com ajustes.

## 1. Inventário de telas

Perfis: Responsável pela organização (Resp.), Gestor e Colaborador (Colab.). "Todos" inclui os três.

| ID | Tela | Perfil | Caso de uso | Requisitos | Primeira etapa |
| --- | --- | --- | --- | --- | --- |
| TF01 | Entrar e recuperar acesso | Todos | CU-FB13 | RF-FB01 | T01, com recuperação de acesso |
| TF02 | Início com pendências: ações a executar, verificações, respostas 360° e solicitações | Todos | CU-FB07, CU-FB05, CU-FB03 | RF-FB06, RF-FB11, RF-FB17 | T03a, T03b, como referência de layout |
| TF03 | Contas: lista e formulário com perfil, cargo e gestor imediato | Resp. | CU-FB09 | RF-FB01 · RN-FB18 | T04, T05, trocando time por cargo e gestor |
| TF04 | Cargos e perguntas padrão por cargo | Resp. | CU-FB10 | RF-FB12 | T08, T09, trocando grupo por cargo |
| TF05 | Autonomia dos gestores | Resp. | CU-FB09 | RF-FB17 | — |
| TF06 | Solicitar autorização e consultar decisão | Gestor | CU-FB03 | RF-FB17 · RN-FB19 | — |
| TF07 | Solicitações pendentes e decisão | Resp. | CU-FB03 | RF-FB17 | — |
| TF08 | Registrar feedback informal, com aviso de quem verá o registro | Resp., Gestor | CU-FB01 | RF-FB02 · RN-FB02 | — |
| TF09 | Preparar feedback formal: objetivo, período, critérios, perguntas sugeridas e agendamento | Resp., Gestor | CU-FB02, CU-FB11 | RF-FB03, RF-FB16 | — |
| TF10 | Preparação do formal vista pelos participantes: fatos, evidências e autoavaliação | Todos | CU-FB02 | RF-FB03 | — |
| TF11 | Registrar a conversa formal com o plano de ação | Resp., Gestor | CU-FB02 | RF-FB04, RF-FB10 · RN-FB03 | — |
| TF12 | Agenda de conversas: agendar, reagendar e cancelar | Resp., Gestor; consulta por todos | CU-FB11 | RF-FB16 · RN-FB20 | — |
| TF13 | Modelos de questionário 360° por competência | Resp. | CU-FB10 | RF-FB13 | T08, como referência |
| TF14 | Novo ciclo 360°: dados, questionário, modo de avaliação e participantes por perspectiva | Resp. | CU-FB04 | RF-FB05, RF-FB13, RF-FB14 · RN-FB04 | T11 a T13b, como referência do assistente |
| TF15 | Acompanhamento do ciclo: pendências sem conteúdo e cancelamento | Resp. | CU-FB04, CU-FB12 | RF-FB06 · RN-FB05, RN-FB06 | T14, T15 |
| TF16 | Responder ao 360°: regras de sigilo, escala e observação insuficiente | Todos | CU-FB05 | RF-FB06, RF-FB14 · RN-FB14 | T16a, como referência |
| TF17 | Revisão da síntese: resultados, omissões, agrupamentos, destaques e compartilhamento | Resp. | CU-FB06 | RF-FB07, RF-FB15 · RN-FB07, RN-FB08 | — |
| TF18 | Síntese liberada e autoavaliação separada | Pessoa avaliada | CU-FB06 | RF-FB07 · RN-FB07 | T23a, como referência |
| TF19 | Registrar devolutiva do 360° com plano | Resp. | CU-FB06 | RF-FB08, RF-FB10 | — |
| TF20 | Ação do plano: progresso, evidências e verificação | Todos (executor, verificador) | CU-FB07 | RF-FB11 · RN-FB11 | — |
| TF21 | Histórico por pessoa, modalidade e período, com complementos | Todos | CU-FB08 | RF-FB09, RF-FB18 · RN-FB01, RN-FB10 | T23a, T23b, como referência |

## 2. Critérios para o protótipo

- Cada tela de registro informa quem poderá consultar o conteúdo (RN-FB01, RN-FB05).
- Telas operáveis por teclado, com foco visível, rótulos e mensagens que indicam o que corrigir (RNF-FB04).
- Nas telas do 360°, nenhuma visão de outra pessoa mostra respostas individuais ou nomes de quem respondeu (RN-FB05, RN-FB08).
- Os dados de exemplo são fictícios.

## 3. Situação

As telas TF01 a TF21 ainda não foram produzidas. O achado AA08 da [auditoria](../auditoria/auditoria-conformidade-iso.md) acompanha essa pendência.
