# Padrões de projeto

Versão 0.2 — 8 de dezembro de 2026. Situação: **proposta para revisão da equipe**.

Este documento diz quais padrões de projeto o sistema adota e por quê, sempre a partir de um requisito. Os padrões aparecem nos [diagramas de classes e de sequência](README.md) e se encaixam nos componentes da [visão arquitetural C4](../arquitetura/README.md). Como a tecnologia ainda não foi escolhida, os padrões são descritos de forma independente de linguagem.

## 1. GRASP — atribuição de responsabilidades

| Padrão | Onde | Motivo | Requisitos |
| --- | --- | --- | --- |
| Especialista na informação | `FeedbackDireto.registrarConversa`, `Ciclo360.aceitarResposta`, `Acao.concluir` | Quem tem os dados valida a própria transição: o feedback conhece a modalidade e o plano, o ciclo conhece prazo e participantes, a ação conhece a evidência esperada. | RN03, RN06, RN11 |
| Criador | `FeedbackDireto` cria `Agendamento`; `Ciclo360` cria `Participante360` e `PerguntaCiclo`; `PlanoDeAcao` cria `Acao` | O agregado contém e registra os objetos que cria. | RF05, RF10, RF16 |
| Controlador | Um controlador por componente C4 | Recebe a operação do sistema e coordena domínio, política de acesso e transação, sem regras de negócio. | Todos os casos de uso |
| Baixo acoplamento | `CalculadoraDeSintese` depende só de notas agregáveis | A síntese não conhece quem respondeu. | RN05, RN07; AD06 |
| Alta coesão | `PoliticaDeAcesso` concentra organização, perfil, vínculo, e participação | Uma única regra de acesso, testável em um só lugar. | RNF06, RNF07; AD02 |
| Invenção pura | `ServicoDeEncerramento`, `VerificadorDeProtecao`, `UnidadeDeTrabalho`, `Auditoria` | Responsabilidades que não pertencem a um conceito do domínio. | RN06, RNF05, RNF06, RNF09 |
| Variações protegidas | `EstrategiaDeComparacao` | Os três modos de comparação variam sem alterar a síntese. | RF14, RN15 |

## 2. GoF — padrões clássicos

| Padrão | Onde | Motivo | Requisitos |
| --- | --- | --- | --- |
| Strategy | `EstrategiaDeComparacao` com `ApenasAtual`, `ReferenciaUnica` e `AtualDesejado` | Cada modo do 360° calcula a diferença de um jeito e é escolhido por ciclo. | RF14, RN15 |
| State (por enumeração com guardas) | Transições de FeedbackDireto, Ciclo360, Sintese360 e Acao | As operações permitidas dependem da situação. Os diagramas de estado documentam as guardas. Classes de estado separadas seriam excessivas para o número de estados. | RN03, RN06, RN08, RN11 |
| Template Method | `CalculadoraDeSintese.gerar`: agregar, reunir no grupo "outros" as perspectivas abaixo do mínimo, omitir, calcular competência, comparar, sugerir destaques | A ordem dos passos é fixa e só a comparação varia. | RN07, RN15 a RN17 |
| Prototype (cópia) | Abertura do ciclo e preparação formal copiam as perguntas | As versões em uso ficam fixas e os modelos continuam editáveis. | RN12, RN13; AD08 |

## 3. Arquiteturais e de persistência

| Padrão | Onde | Motivo | Requisitos |
| --- | --- | --- | --- |
| Camadas | Controladores, domínio e infraestrutura | Separar regras de negócio de interface e persistência. | RNF07 |
| Agregado e raiz de agregado | FeedbackDireto, Ciclo360, Sintese360, PlanoDeAcao | Cada agregado é alterado por inteiro em uma transação. | RNF05 |
| Repositório | Um por raiz de agregado | Isola a persistência e permite testes com dados fictícios. | RNF07 |
| Unidade de trabalho | `UnidadeDeTrabalho.executarEmTransacao` | Envio, encerramento e compartilhamento sem publicação parcial. | RNF05; AD01 |
| Chave de idempotência | `chaveDeEnvio` no envio da resposta | A repetição por falha de conexão não cria duplicata. | RNF05 |
| Registro somente de inclusão | `Auditoria`, `REGISTRO_ACAO`, `COMPLEMENTO` | O histórico preserva o original e as decisões. | RN10, RNF06; AD03 |

## 4. Padrões considerados e não adotados

| Padrão | Motivo da não adoção |
| --- | --- |
| Observer ou eventos de domínio assíncronos | O encerramento ao último envio cabe na mesma transação. Os avisos ficam só na aplicação, sem envio de e-mail (RN22.1). |
| Microsserviços | Exigiriam transações distribuídas sem ganho para o volume previsto (AD01). |
| Classes de estado (State com polimorfismo) | Os ciclos de vida têm poucos estados. Enumerações com guardas são suficientes e mais simples de testar. |

## 5. Pontos que dependem de decisão

- Tecnologia do processo de tarefas agendadas que executa o encerramento por prazo e a anonimização (AD09).
- Armazenamento do vínculo entre resposta e autor (lacuna A04 da arquitetura).
