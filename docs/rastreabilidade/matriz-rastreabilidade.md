# Matriz de rastreabilidade

| Campo | Informação |
| --- | --- |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Situação | Proposta. Os requisitos aguardam validação ([pauta](../validacao/pauta-validacao-stakeholder.md)). |
| Requisitos | [Lista geral](../requisitos/lista-geral.md) e [especificação](../requisitos/especificacao-requisitos.md) |

A matriz liga cada requisito às suas fontes (rastreabilidade horizontal, para trás) e aos artefatos que o atendem (rastreabilidade vertical, para a frente): casos de uso, processo BPMN, componentes da arquitetura, entidades do MER e critérios de aceitação.

## 1. Fontes

| Código | Fonte |
| --- | --- |
| V | [Visão](../visao.md) |
| P | [Definição do processo de feedback (#61)](../modelos/processo/definicao-processo-feedback.md) |
| Q | [Questionário](../levantamento/questionario-feedback/sintese.md) |
| E | [Entrevistas](../levantamento/entrevista-feedback/sintese.md): E01 (professora) e E02 (gerente de operações) |
| L | [Pesquisa bibliográfica](../levantamento/pesquisa-literatura/sintese.md) |
| S | [Análise do Spidergap](../levantamento/sistemas-analogos/spidergap/analise.md) |
| D | Decisão de produto registrada na lista geral |

A [síntese dos sistemas análogos](../levantamento/sistemas-analogos/sintese.md) e a [pesquisa documental](../levantamento/pesquisa-documental.md) também alimentaram as decisões. A pesquisa documental relaciona seus candidatos aos requisitos atuais.

## 2. Requisitos funcionais × fontes

| Requisito | V | P | Q | E | L | S | D |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RF-FB01 | X | X | | | | | X |
| RF-FB02 | | X | | X | | | X |
| RF-FB03 | | X | X | | | | X |
| RF-FB04 | | X | | | | | X |
| RF-FB05 | | X | X | | | X | X |
| RF-FB06 | | X | | | | X | X |
| RF-FB07 | | X | | | X | X | X |
| RF-FB08 | | X | | | X | | X |
| RF-FB09 | | X | X | X | | | |
| RF-FB10 | | X | X | | | | |
| RF-FB11 | | X | X | | X | | |
| RF-FB12 | | | X | | | | X |
| RF-FB13 | | X | | | | X | X |
| RF-FB14 | | | | | | X | X |
| RF-FB15 | | X | | | | X | X |
| RF-FB16 | | X | | | | | X |
| RF-FB17 | | | | | | | X |
| RF-FB18 | X | | | | | | X |

## 3. Requisitos funcionais × artefatos

Componentes da [arquitetura C4](../modelos/arquitetura/README.md#5-nível-3--componentes-da-api). Etapas dos [BPMN](../modelos/processo/README.md). Entidades do [MER](../modelos/dominio/modelo-entidade-relacionamento.md). Critérios de aceitação da [especificação](../requisitos/especificacao-requisitos.md#36-critérios-de-aceitação).

| Requisito | Casos de uso | BPMN | Componente C4 | Entidades | Aceitação |
| --- | --- | --- | --- | --- | --- |
| RF-FB01 | CU-FB09, CU-FB13 | — | Autenticação, Organização | ORGANIZACAO, CONTA, CARGO, VINCULO_GESTAO | CA-FB01 |
| RF-FB02 | CU-FB01 | Informal | Feedback direto | FEEDBACK_DIRETO | CA-FB02 |
| RF-FB03 | CU-FB02 | Formal | Feedback direto, Roteiros e questionários | FEEDBACK_DIRETO, PERGUNTA_PREPARACAO, CONTRIBUICAO, EVIDENCIA | CA-FB03 |
| RF-FB04 | CU-FB02 | Formal | Feedback direto, Planos de ação | FEEDBACK_DIRETO, PLANO_ACAO, ACAO | CA-FB03 |
| RF-FB05 | CU-FB04 | 360° | Ciclos 360° | CICLO_360, PARTICIPANTE_360, PERGUNTA_CICLO | CA-FB06 |
| RF-FB06 | CU-FB05, CU-FB12 | 360° | Ciclos 360°, Respostas 360° | PARTICIPANTE_360, RESPOSTA_360, ITEM_RESPOSTA | CA-FB06 |
| RF-FB07 | CU-FB06 | 360° | Síntese e devolutiva | SINTESE_360, RESULTADO_SINTESE, DESTINATARIO_SINTESE | CA-FB08 |
| RF-FB08 | CU-FB06 | 360° | Síntese e devolutiva, Planos de ação | DEVOLUTIVA_360, PLANO_ACAO | CA-FB09 |
| RF-FB09 | CU-FB07, CU-FB08 | Plano de ação | Histórico, Feedback direto | EVIDENCIA, COMPLEMENTO | CA-FB05, CA-FB09 |
| RF-FB10 | CU-FB01, CU-FB02, CU-FB06, CU-FB07 | Plano de ação | Planos de ação | PLANO_ACAO, ACAO | CA-FB09 |
| RF-FB11 | CU-FB07 | Plano de ação | Planos de ação | ACAO, REGISTRO_ACAO | CA-FB09 |
| RF-FB12 | CU-FB10, CU-FB02 | Formal | Roteiros e questionários | PERGUNTA_PADRAO | CA-FB03 |
| RF-FB13 | CU-FB10, CU-FB04 | 360° | Roteiros e questionários, Ciclos 360° | MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO, PERGUNTA_CICLO | CA-FB07 |
| RF-FB14 | CU-FB04, CU-FB05 | 360° | Ciclos 360° | CICLO_360, ITEM_RESPOSTA | CA-FB07 |
| RF-FB15 | CU-FB06 | 360° | Síntese e devolutiva | RESULTADO_SINTESE, DESTAQUE | CA-FB07 |
| RF-FB16 | CU-FB11, CU-FB02 | Formal | Feedback direto | AGENDAMENTO | CA-FB04 |
| RF-FB17 | CU-FB03, CU-FB09 | Informal, Formal | Autonomia e aprovações | CONTA, SOLICITACAO_AUTORIZACAO | CA-FB04 |
| RF-FB18 | CU-FB08 | — | Histórico | Consultas sobre FEEDBACK_DIRETO, PLANO_ACAO e SINTESE_360 | CA-FB05 |

## 4. Regras de negócio × artefatos

| Regra | Casos de uso | Entidades e restrições | Projeto | Aceitação |
| --- | --- | --- | --- | --- |
| RN-FB01 | Todos; CU-FB08 | Organização em todo registro | PoliticaDeAcesso | CA-FB05 |
| RN-FB02 | CU-FB01, CU-FB02, CU-FB06 | Campos obrigatórios de FEEDBACK_DIRETO e DEVOLUTIVA_360 | CO01, CO02 | CA-FB02 |
| RN-FB03 | CU-FB01, CU-FB02, CU-FB06 | FORMAL registrado exige PLANO_ACAO | CO02; estado do feedback direto | CA-FB02, CA-FB03 |
| RN-FB04 | CU-FB04 | UQ em PARTICIPANTE_360; administrador ≠ avaliado | CO04 | CA-FB06, CA-FB08 |
| RN-FB05 | CU-FB04, CU-FB05, CU-FB06 | RESPOSTA_360 de acesso restrito | RepositorioRespostas; AD06 | CA-FB06, CA-FB08 |
| RN-FB06 | CU-FB05, CU-FB12 | UQ em RESPOSTA_360; envio antes de `encerra_em` | CO05, CO06; estado do ciclo | CA-FB06 |
| RN-FB07 | CU-FB06 | `RESULTADO_SINTESE.omitido` | CalculadoraDeSintese | CA-FB07 |
| RN-FB08 | CU-FB06 | SINTESE_360 em versões; DESTINATARIO_SINTESE | CO07; VerificadorDeProtecao | CA-FB08 |
| RN-FB09 | CU-FB07, CU-FB08 | Acesso por item | PoliticaDeAcesso | CA-FB05, CA-FB09 |
| RN-FB10 | CU-FB08, CU-FB09 | COMPLEMENTO; contas desativadas, não excluídas | Registro somente de inclusão | CA-FB09 |
| RN-FB11 | CU-FB07 | REGISTRO_ACAO; regras de conclusão e ajuste | CO08; estado da ação | CA-FB09 |
| RN-FB12 | CU-FB02, CU-FB10 | PERGUNTA_PREPARACAO copia o texto | Cópia (Prototype); AD08 | CA-FB03 |
| RN-FB13 | CU-FB04, CU-FB10 | PERGUNTA_CICLO copia o modelo | Cópia (Prototype); AD08 | CA-FB07 |
| RN-FB14 | CU-FB04, CU-FB05 | Escala 1 a 5; `sem_observacao` | Ciclo360.aceitarResposta | CA-FB07 |
| RN-FB15 | CU-FB04, CU-FB06 | `nota_esperada`; `diferenca` | EstrategiaDeComparacao (Strategy) | CA-FB07 |
| RN-FB16 | CU-FB06 | RESULTADO_SINTESE nível COMPETENCIA | CalculadoraDeSintese | CA-FB07 |
| RN-FB17 | CU-FB06 | DESTAQUE `sugerido` e `ordem` | Sintese360.ajustarDestaques | CA-FB07 |
| RN-FB18 | CU-FB01, CU-FB03, CU-FB09 | VINCULO_GESTAO sem ciclos | Hierarquia | CA-FB01 |
| RN-FB19 | CU-FB01, CU-FB02, CU-FB03 | SOLICITACAO_AUTORIZACAO; `id_solicitacao` | CO01, CO03; estado da solicitação | CA-FB02, CA-FB04 |
| RN-FB20 | CU-FB11 | AGENDAMENTO preservado | Estado do feedback direto | CA-FB04 |

## 5. Requisitos não funcionais × artefatos

| Requisito | Característica ISO/IEC 25010 | Onde é atendido | Verificação |
| --- | --- | --- | --- |
| RNF-FB01 | Adequação funcional | Todos os casos de uso | CA-FB01 a CA-FB09 |
| RNF-FB02 | Eficiência de desempenho | AD01; CU-FB01, CU-FB05 | [Suplementar](../requisitos/especificacao-suplementar.md) |
| RNF-FB03 | Compatibilidade | Container Aplicação web | Suplementar |
| RNF-FB04 | Capacidade de interação | Requisitos especiais dos casos de uso | Suplementar |
| RNF-FB05 | Confiabilidade | AD01; Unidade de trabalho; chave de idempotência; Backup | Suplementar |
| RNF-FB06 | Segurança da informação | AD02 a AD04, AD06, AD07; Política de acesso; Auditoria; EVENTO_AUDITORIA | CA-FB05, CA-FB08 |
| RNF-FB07 | Manutenibilidade | Repositórios e Política de acesso testáveis; [padrões de projeto](../modelos/projeto/padroes-de-projeto.md) | Suplementar |
| RNF-FB08 | Flexibilidade | AD08; CU-FB10 | CA-FB03, CA-FB07 |
| RNF-FB09 | Segurança operacional | CU-FB06; VerificadorDeProtecao; estado BLOQUEADA da síntese | CA-FB08 |

## 6. Cobertura

- Todos os RF-FB têm ao menos um caso de uso e um critério de aceitação.
- Todas as RN-FB têm ao menos um caso de uso e uma restrição no MER ou no projeto.
- Os pontos sem decisão estão na [pauta de validação](../validacao/pauta-validacao-stakeholder.md) (PV-01 a PV-09).
- A rastreabilidade da primeira etapa está no [registro congelado](../../primeira-etapa/docs/rastreabilidade/matriz-rastreabilidade.md).
