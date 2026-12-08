# Pauta de validação com o stakeholder

Versão 0.1 — 8 de dezembro de 2026. Situação: **pauta preparada, reunião não realizada**.

Atende à etapa 3.5 do [processo de requisitos](../PROCESSO_REQUISITOS.md) e à seção 4 da [especificação](../requisitos/especificacao-requisitos.md#4-validação). A validação deve registrar a versão do requisito avaliado, a evidência e a decisão do stakeholder. Os pontos PV-01 a PV-09 são citados nos casos de uso, nos modelos e na pesquisa documental.

## Objetivo

Confirmar com o stakeholder o processo de feedback da [definição da #61](../modelos/processo/definicao-processo-feedback.md), os [requisitos](../requisitos/lista-geral.md) e as decisões pendentes, e registrar o que for validado. Duração sugerida: 50 minutos.

## Antes da reunião

- Enviar com antecedência a [visão](../visao.md), os [BPMN do processo](../modelos/processo/README.md) e a [lista de requisitos](../requisitos/lista-geral.md).
- Definir quem conduz e quem registra. O registrador anota as respostas com as palavras do stakeholder.
- Levar os [critérios de aceitação](../requisitos/especificacao-requisitos.md#36-critérios-de-aceitação) para conferir com exemplos.

## Pontos de validação

| ID | Ponto | Origem | Itens afetados |
| --- | --- | --- | --- |
| PV-01 | Uma aprovação concedida ao gestor expira se não for utilizada? Em quanto tempo? | [CU-FB03](../casos-de-uso/CU-FB03-solicitar-e-decidir-autorizacao.md) | RF-FB17 · RN-FB19 |
| PV-02 | O responsável pode iniciar o formal sem passar pelo fluxo de aprovação, como mostra o segundo evento de início do BPMN? O gestor também precisa de autonomia ou aprovação para registrar um informal dado ao liderado? | [BPMN](../modelos/processo/README.md#pontos-para-a-validação) | RF-FB02 a RF-FB04 · RN-FB19 |
| PV-03 | O colaborador pode registrar sozinho um feedback informal que deu ou recebeu? Hoje o registro depende do responsável ou do gestor autorizado. | [CU-FB01](../casos-de-uso/CU-FB01-registrar-feedback-informal.md) | RF-FB02 · RN-FB19 |
| PV-04 | No 360°, a conversa de devolutiva deve ter uma etapa própria do condutor, além do registro? | [BPMN](../modelos/processo/README.md#pontos-para-a-validação) | RF-FB08 |
| PV-05 | Convidados do 360° e responsáveis por ações recebem convites e lembretes por e-mail, ou basta mostrar as pendências na aplicação? | Lacuna A01 da [arquitetura](../modelos/arquitetura/README.md#7-lacunas-e-pontos-a-confirmar) | RF-FB06, RF-FB11 |
| PV-06 | Quem cadastra a organização e seu responsável inicial? | Lacuna A07 da arquitetura | RF-FB01 · RN-FB01 |
| PV-07 | Autenticação multifator para responsáveis e metas de recuperação (perda máxima e tempo de restauração) continuam exigidas? | Lacunas A02 e A05 da arquitetura | RF-FB01 · RNF-FB05, RNF-FB06 |
| PV-08 | Os requisitos de LGPD consolidados na primeira etapa e ausentes da lista atual devem voltar? Por exemplo: aviso de privacidade, canal do encarregado, requisições de titulares, retenção e anonimização, exportação de dados e uso em celular. | [Pesquisa documental](../levantamento/pesquisa-documental.md#5-requisitos-candidatos) | Candidatos marcados como "não incorporado" |
| PV-09 | A resposta ao 360° pode ser salva como rascunho antes do envio final? | [CU-FB05](../casos-de-uso/CU-FB05-responder-ao-360.md) | RF-FB06 · RN-FB06 |

## Roteiro

| # | Tema | Tempo | O que perguntar | Pontos |
| --- | --- | --- | --- | --- |
| 1 | Abertura | 3 min | Objetivo da reunião e forma de registro | — |
| 2 | Processo de feedback | 10 min | Os fluxos informal, formal, 360° e plano de ação dos BPMN correspondem ao esperado? | PV-02, PV-04 |
| 3 | Quem registra o feedback direto | 8 min | Autonomia do gestor, aprovação e registro pelo colaborador | PV-01, PV-02, PV-03 |
| 4 | 360° | 10 min | Escala, modos de comparação, mínimo de três notas válidas, revisão e compartilhamento da síntese; rascunho da resposta | PV-09 |
| 5 | Notificações e implantação | 6 min | E-mail, cadastro da organização, segurança e recuperação | PV-05, PV-06, PV-07 |
| 6 | Privacidade | 8 min | Requisitos de LGPD da primeira etapa | PV-08 |
| 7 | Encerramento | 5 min | Ler o que foi decidido e confirmar | — |

## Registro das respostas

Preencher durante a reunião. Só marcar como **Validado** o que o stakeholder confirmar explicitamente.

| Ponto | Resposta do stakeholder | Decisão | Validado? |
| --- | --- | --- | --- |
| PV-01 | | | Sim / Não / Parcial |
| PV-02 | | | Sim / Não / Parcial |
| PV-03 | | | Sim / Não / Parcial |
| PV-04 | | | Sim / Não / Parcial |
| PV-05 | | | Sim / Não / Parcial |
| PV-06 | | | Sim / Não / Parcial |
| PV-07 | | | Sim / Não / Parcial |
| PV-08 | | | Sim / Não / Parcial |
| PV-09 | | | Sim / Não / Parcial |

## Depois da reunião

- Atualizar a [lista geral](../requisitos/lista-geral.md) e os casos de uso afetados.
- Registrar a decisão de cada ponto nesta pauta e na [matriz de rastreabilidade](../rastreabilidade/matriz-rastreabilidade.md).
