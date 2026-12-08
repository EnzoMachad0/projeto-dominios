# Pauta de validação com o stakeholder

Versão 0.1 — 8 de dezembro de 2026. Situação: **pauta preparada, reunião não realizada**.

Atende à etapa 3.5 do [processo de requisitos](../PROCESSO_REQUISITOS.md) e à seção 4 da [especificação](../requisitos/especificacao-requisitos.md#4-validação). A validação deve registrar a versão do requisito avaliado, a evidência e a decisão do stakeholder. Os pontos PV-01 a PV-12 são citados nos casos de uso, nos modelos e na pesquisa documental.

## Objetivo

Confirmar com o stakeholder o processo de feedback da [definição da #61](../modelos/processo/definicao-processo-feedback.md), os [requisitos](../requisitos/lista-geral.md) e as decisões pendentes, e registrar o que for validado. Duração sugerida: 50 minutos.

## Antes da reunião

- Enviar com antecedência a [visão](../visao.md), os [BPMN do processo](../modelos/processo/README.md) e a [lista de requisitos](../requisitos/lista-geral.md).
- Definir quem conduz e quem registra. O registrador anota as respostas com as palavras do stakeholder.
- Levar os [critérios de aceitação](../requisitos/especificacao-requisitos.md#36-critérios-de-aceitação) para conferir com exemplos.

## Pontos de validação

| ID | Ponto | Origem | Itens afetados |
| --- | --- | --- | --- |
| PV-01 | ~~Uma aprovação concedida ao gestor expira se não for utilizada? Em quanto tempo?~~ Substituído pelo PV-12 em 08/12/2026: a equipe adotou o modelo de gestor pela hierarquia, sem fluxo de aprovação. | CU-03, removido | RF17 · RN19 |
| PV-02 | ~~O responsável pode iniciar o formal sem passar pelo fluxo de aprovação, como mostra o segundo evento de início do BPMN? O gestor também precisa de autonomia ou aprovação para registrar um informal dado ao liderado?~~ Substituído pelo PV-12 em 08/12/2026: a equipe adotou o modelo de gestor pela hierarquia, sem fluxo de aprovação. | [BPMN](../modelos/processo/README.md#pontos-para-a-validação) | RF02 a RF04 · RN19 |
| PV-03 | ~~O colaborador pode registrar sozinho um feedback informal que deu ou recebeu? Hoje o registro depende do responsável ou do gestor autorizado.~~ Substituído pelo PV-12 em 08/12/2026: a equipe adotou o modelo de gestor pela hierarquia, sem fluxo de aprovação. | [CU-01](../casos-de-uso/CU-01-registrar-feedback-informal.md) | RF02 · RN19 |
| PV-04 | No 360°, a conversa de devolutiva deve ter uma etapa própria do condutor, além do registro? | [BPMN](../modelos/processo/README.md#pontos-para-a-validação) | RF08 |
| PV-05 | Convidados do 360° e responsáveis por ações recebem convites e lembretes por e-mail, ou basta mostrar as pendências na aplicação? Proposta da equipe em 08/12/2026, a confirmar: avisos só na aplicação e e-mail só para recuperação de acesso (RN22.1). | Lacuna A01 da [arquitetura](../modelos/arquitetura/README.md#7-lacunas-e-pontos-a-confirmar) | RF06.1, RF11.1, RF11.2 · RN22 |
| PV-06 | Quem cadastra a organização e seu responsável inicial? Proposta da equipe em 08/12/2026, a confirmar: cadastro na implantação, fora da aplicação (AD12 da arquitetura). | Lacuna A06 da arquitetura | RF01 · RN01 |
| PV-07 | Autenticação multifator para responsáveis e metas de recuperação (perda máxima e tempo de restauração) são exigidas? | Lacunas A02 e A05 da arquitetura | RF01 · RNF05, RNF06 |
| PV-08 | Os requisitos de LGPD levantados na pesquisa documental e ausentes da lista geral devem entrar? Por exemplo: aviso de privacidade, canal do encarregado, requisições de titulares, retenção e anonimização, exportação de dados e uso em celular. Proposta da equipe em 08/12/2026, a confirmar: incorporar aviso de privacidade, consulta e exportação dos próprios dados, contestação, retenção e anonimização (RF19, RN21). Os demais candidatos ficam fora desta versão. | [Pesquisa documental](../levantamento/pesquisa-documental.md#5-requisitos-candidatos) | RF19 · RN21 · candidatos marcados como "não incorporado" |
| PV-09 | A resposta ao 360° pode ser salva como rascunho antes do envio final? | [CU-05](../casos-de-uso/CU-05-responder-ao-360.md) | RF06 · RN06 |
| PV-10 | Quantas perguntas o sistema sugere como pontos fortes e como prioridades de desenvolvimento? Nenhuma fonte define a quantidade. | [Lista geral](../requisitos/lista-geral.md), RN17 | RF15.4, RF15.5 · RN17.1 a RN17.3 |
| PV-11 | Além da pessoa avaliada, quem pode receber a síntese do 360°? Por exemplo, o gestor imediato da pessoa avaliada. Proposta da equipe em 08/12/2026, a confirmar: a pessoa avaliada e seu gestor imediato vigente no compartilhamento (RN08.7). | [Lista geral](../requisitos/lista-geral.md), RN08 | RF07.6, RF07.7 · RN08.7 |
| PV-12 | O modelo de permissões atende à organização? Gestor é papel de quem tem liderados diretos, inclusive o responsável. O gestor cria feedback direto, sem autorização, só para os liderados diretos. O colaborador sem liderados não cria feedback. Só o responsável cria o 360°. Feedback de liderados e de colegas é coletado pelo 360°. | Decisão da equipe em 08/12/2026 | RF01 a RF05 · RN01, RN03, RN18, RN19 |

## Roteiro

| # | Tema | Tempo | O que perguntar | Pontos |
| --- | --- | --- | --- | --- |
| 1 | Abertura | 3 min | Objetivo da reunião e forma de registro | — |
| 2 | Processo de feedback | 10 min | Os fluxos informal, formal, 360° e plano de ação dos BPMN correspondem ao esperado? | PV-04 |
| 3 | Quem cria feedback direto e 360° | 8 min | Gestor pela hierarquia, sem aprovação; colaborador sem liderados; 360° só pelo responsável | PV-12 |
| 4 | 360° | 10 min | Escala, modos de comparação, mínimo de três notas válidas, destaques sugeridos, destinatários da síntese; rascunho da resposta | PV-09, PV-10, PV-11 |
| 5 | Notificações e implantação | 6 min | E-mail, cadastro da organização, segurança e recuperação | PV-05, PV-06, PV-07 |
| 6 | Privacidade | 8 min | Requisitos de LGPD da pesquisa documental | PV-08 |
| 7 | Encerramento | 5 min | Ler o que foi decidido e confirmar | — |

## Registro das respostas

Preencher durante a reunião. Só marcar como **Validado** o que o stakeholder confirmar explicitamente.

| Ponto | Resposta do stakeholder | Decisão | Validado? |
| --- | --- | --- | --- |
| PV-04 | | | Sim / Não / Parcial |
| PV-05 | | | Sim / Não / Parcial |
| PV-06 | | | Sim / Não / Parcial |
| PV-07 | | | Sim / Não / Parcial |
| PV-08 | | | Sim / Não / Parcial |
| PV-09 | | | Sim / Não / Parcial |
| PV-10 | | | Sim / Não / Parcial |
| PV-11 | | | Sim / Não / Parcial |
| PV-12 | | | Sim / Não / Parcial |

## Depois da reunião

- Atualizar a [lista geral](../requisitos/lista-geral.md) e os casos de uso afetados.
- Registrar a decisão de cada ponto nesta pauta e na [matriz de rastreabilidade](../rastreabilidade/matriz-rastreabilidade.md).
