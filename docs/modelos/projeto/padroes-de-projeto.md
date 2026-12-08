# Padrões de projeto

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para revisão da equipe**.

Este documento diz quais padrões de projeto o sistema adota e por quê, sempre a partir de um requisito. Os padrões aparecem nos [diagramas de classes e de sequência](README.md) e se encaixam nos componentes da [visão arquitetural C4](../arquitetura/README.md). Como a tecnologia ainda não foi escolhida, os padrões são descritos de forma independente de linguagem.

## 1. GRASP — atribuição de responsabilidades

| Padrão | Onde | Motivo | Requisitos |
| --- | --- | --- | --- |
| Especialista na informação | `FeedbackDireto.registrarConversa`, `Ciclo360.aceitarResposta`, `Acao.concluir` | Quem tem os dados valida a própria transição: o feedback conhece a modalidade e o plano, o ciclo conhece prazo e participantes, a ação conhece a evidência esperada. | RN-FB03, RN-FB06, RN-FB11 |
| Criador | `FeedbackDireto` cria `Agendamento`; `Ciclo360` cria `Participante360` e `PerguntaCiclo`; `PlanoDeAcao` cria `Acao` | O agregado contém e registra os objetos que cria. | RF-FB05, RF-FB10, RF-FB16 |
| Controlador | Um controlador por componente C4 | Recebe a operação do sistema e coordena domínio, política de acesso e transação, sem regras de negócio. | Todos os CU-FB |
| Baixo acoplamento | `CalculadoraDeSintese` depende só de notas agregáveis | A síntese não conhece quem respondeu. | RN-FB05, RN-FB07; AD06 |
| Alta coesão | `PoliticaDeAcesso` concentra organização, perfil, vínculo, participação e autonomia | Uma única regra de acesso, testável em um só lugar. | RNF-FB06, RNF-FB07; AD02 |
| Invenção pura | `ServicoDeEncerramento`, `VerificadorDeProtecao`, `UnidadeDeTrabalho`, `Auditoria` | Responsabilidades que não pertencem a um conceito do domínio. | RN-FB06, RNF-FB05, RNF-FB06, RNF-FB09 |
| Variações protegidas | `EstrategiaDeComparacao` | Os três modos de comparação variam sem alterar a síntese. | RF-FB14, RN-FB15 |

## 2. GoF — padrões clássicos

| Padrão | Onde | Motivo | Requisitos |
| --- | --- | --- | --- |
| Strategy | `EstrategiaDeComparacao` com `ApenasAtual`, `ReferenciaUnica` e `AtualDesejado` | Cada modo do 360° calcula a diferença de um jeito e é escolhido por ciclo. | RF-FB14, RN-FB15 |
| State (por enumeração com guardas) | Transições de FeedbackDireto, SolicitacaoAutorizacao, Ciclo360, Sintese360 e Acao | As operações permitidas dependem da situação. Os diagramas de estado documentam as guardas. Classes de estado separadas seriam excessivas para o número de estados. | RN-FB06, RN-FB08, RN-FB11, RN-FB19 |
| Template Method | `CalculadoraDeSintese.gerar`: agregar, omitir, calcular competência, comparar, sugerir destaques | A ordem dos passos é fixa e só a comparação varia. | RN-FB07, RN-FB15 a RN-FB17 |
| Prototype (cópia) | Abertura do ciclo e preparação formal copiam as perguntas | As versões em uso ficam fixas e os modelos continuam editáveis. | RN-FB12, RN-FB13; AD08 |

## 3. Arquiteturais e de persistência

| Padrão | Onde | Motivo | Requisitos |
| --- | --- | --- | --- |
| Camadas | Controladores, domínio e infraestrutura | Separar regras de negócio de interface e persistência. | RNF-FB07 |
| Agregado e raiz de agregado | FeedbackDireto, Ciclo360, Sintese360, PlanoDeAcao | Cada agregado é alterado por inteiro em uma transação. | RNF-FB05 |
| Repositório | Um por raiz de agregado | Isola a persistência e permite testes com dados fictícios. | RNF-FB07 |
| Unidade de trabalho | `UnidadeDeTrabalho.executarEmTransacao` | Envio, encerramento e compartilhamento sem publicação parcial. | RNF-FB05; AD01 |
| Chave de idempotência | `chaveDeEnvio` no envio da resposta | A repetição por falha de conexão não cria duplicata. | RNF-FB05 |
| Registro somente de inclusão | `Auditoria`, `REGISTRO_ACAO`, `COMPLEMENTO` | O histórico preserva o original e as decisões. | RN-FB10, RNF-FB06; AD03 |

## 4. Padrões considerados e não adotados

| Padrão | Motivo da não adoção |
| --- | --- |
| Observer ou eventos de domínio assíncronos | O encerramento ao último envio cabe na mesma transação. Notificações por e-mail ainda não têm requisito (PV-05). |
| Microsserviços | Exigiriam transações distribuídas sem ganho para o volume previsto (AD01). |
| Classes de estado (State com polimorfismo) | Os ciclos de vida têm poucos estados. Enumerações com guardas são suficientes e mais simples de testar. |

## 5. Pontos que dependem de decisão

- Agendador para o encerramento por prazo, dependente da tecnologia (AD05).
- Armazenamento do vínculo entre resposta e autor (lacuna A04 da arquitetura).
