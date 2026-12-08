# Matriz de rastreabilidade

| Campo | Informação |
| --- | --- |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Situação | Proposta. Os requisitos aguardam validação ([pauta](../validacao/pauta-validacao-stakeholder.md)). |
| Requisitos | [Lista geral](../requisitos/lista-geral.md) e [especificação](../requisitos/especificacao-requisitos.md) |

A matriz trabalha no nível do requisito pai (RF01, RN01, RNF01...). Os filhos, as fontes de cada filho e os pontos pendentes estão na [lista geral](../requisitos/lista-geral.md).

A matriz liga cada requisito às suas fontes (rastreabilidade horizontal, para trás) e aos artefatos que o atendem (rastreabilidade vertical, para a frente): casos de uso, processo BPMN, componentes da arquitetura, entidades do MER e critérios de aceitação.

## 1. Fontes

| Código | Fonte |
| --- | --- |
| V | [Visão](../visao.md) |
| P | [Definição do processo de feedback (#61)](../modelos/processo/definicao-processo-feedback.md) |
| Q | [Questionário](../levantamento/questionario/sintese.md) |
| E | [Entrevistas](../levantamento/entrevistas/sintese.md): E01 (professora) e E02 (gerente de operações) |
| L | [Pesquisa bibliográfica](../levantamento/pesquisa-literatura/sintese.md) |
| S | [Análise do Spidergap](../levantamento/sistemas-analogos/spidergap/analise.md) |
| DOC | [Pesquisa documental](../levantamento/pesquisa-documental.md) |
| D | Decisão de produto registrada na lista geral |

A [síntese dos sistemas análogos](../levantamento/sistemas-analogos/sintese.md) também alimentou as decisões. As fontes de cada regra de negócio e de cada requisito não funcional estão na [lista geral](../requisitos/lista-geral.md).

## 2. Requisitos funcionais × fontes

| Requisito | V | P | Q | E | L | S | DOC | D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RF01 | X | X | | | | | X |
| RF02 | | X | | X | | | X |
| RF03 | | X | X | | | | X |
| RF04 | | X | | | | | X |
| RF05 | | X | X | | | X | X |
| RF06 | | X | | | | X | X |
| RF07 | | X | | | X | X | X |
| RF08 | | X | | | X | | X |
| RF09 | | X | X | X | | | |
| RF10 | | X | X | | | | |
| RF11 | | X | X | | X | | |
| RF12 | | | X | | | | X |
| RF13 | | X | | | | X | X |
| RF14 | | | | | | X | X |
| RF15 | | X | | | | X | X |
| RF16 | | X | | | | | X |
| RF17 | | | | | | | X |
| RF18 | X | | | | | | X |
| RF19 | | | | | | | X | |

## 3. Requisitos funcionais × artefatos

Componentes da [arquitetura C4](../modelos/arquitetura/README.md#5-nível-3--componentes-da-api). Etapas dos [BPMN](../modelos/processo/README.md). Entidades do [MER](../modelos/dominio/modelo-entidade-relacionamento.md). Critérios de aceitação da [especificação](../requisitos/especificacao-requisitos.md#36-critérios-de-aceitação).

| Requisito | Casos de uso | BPMN | Componente C4 | Entidades | Aceitação |
| --- | --- | --- | --- | --- | --- |
| RF01 | CU-09, CU-13 | — | Autenticação, Organização | ORGANIZACAO, CONTA, CARGO, VINCULO_GESTAO | CA01 |
| RF02 | CU-01 | Informal | Feedback direto | FEEDBACK_DIRETO | CA02 |
| RF03 | CU-02 | Formal | Feedback direto, Roteiros e questionários | FEEDBACK_DIRETO, PERGUNTA_PREPARACAO, CONTRIBUICAO, EVIDENCIA | CA03 |
| RF04 | CU-02 | Formal | Feedback direto, Planos de ação | FEEDBACK_DIRETO, PLANO_ACAO, ACAO | CA03 |
| RF05 | CU-04 | 360° | Ciclos 360° | CICLO_360, PARTICIPANTE_360, PERGUNTA_CICLO | CA06 |
| RF06 | CU-05, CU-12 | 360° | Ciclos 360°, Respostas 360° | PARTICIPANTE_360, RESPOSTA_360, ITEM_RESPOSTA | CA06, CA11 |
| RF07 | CU-06 | 360° | Síntese e devolutiva | SINTESE_360, RESULTADO_SINTESE, DESTINATARIO_SINTESE | CA08, CA11 |
| RF08 | CU-06 | 360° | Síntese e devolutiva, Planos de ação | DEVOLUTIVA_360, PLANO_ACAO | CA09 |
| RF09 | CU-07, CU-08 | Plano de ação | Histórico, Feedback direto | EVIDENCIA, COMPLEMENTO | CA05, CA09 |
| RF10 | CU-01, CU-02, CU-06, CU-07 | Plano de ação | Planos de ação | PLANO_ACAO, ACAO | CA09 |
| RF11 | CU-07 | Plano de ação | Planos de ação | ACAO, REGISTRO_ACAO | CA09 |
| RF12 | CU-10, CU-02 | Formal | Roteiros e questionários | PERGUNTA_PADRAO | CA03 |
| RF13 | CU-10, CU-04 | 360° | Roteiros e questionários, Ciclos 360° | MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO, PERGUNTA_CICLO | CA07 |
| RF14 | CU-04, CU-05 | 360° | Ciclos 360° | CICLO_360, ITEM_RESPOSTA | CA07 |
| RF15 | CU-06 | 360° | Síntese e devolutiva | RESULTADO_SINTESE, DESTAQUE | CA07 |
| RF16 | CU-11, CU-02 | Formal | Feedback direto | AGENDAMENTO | CA04 |
| RF17 | CU-03, CU-09 | Informal, Formal | Autonomia e aprovações | CONTA, SOLICITACAO_AUTORIZACAO | CA04 |
| RF18 | CU-08 | — | Histórico | Consultas sobre FEEDBACK_DIRETO, PLANO_ACAO e SINTESE_360 | CA05 |
| RF19 | — | — | Organização | CONTA e registros anonimizados | CA10 |

## 4. Regras de negócio × artefatos

| Regra | Casos de uso | Entidades e restrições | Projeto | Aceitação |
| --- | --- | --- | --- | --- |
| RN01 | Todos; CU-08 | Organização em todo registro | PoliticaDeAcesso | CA05 |
| RN02 | CU-01, CU-02, CU-06 | Campos obrigatórios de FEEDBACK_DIRETO e DEVOLUTIVA_360 | CO01, CO02 | CA02 |
| RN03 | CU-01, CU-02, CU-06 | FORMAL registrado exige PLANO_ACAO | CO02; estado do feedback direto | CA02, CA03 |
| RN04 | CU-04 | UQ em PARTICIPANTE_360; administrador ≠ avaliado | CO04 | CA06, CA08 |
| RN05 | CU-04, CU-05, CU-06 | RESPOSTA_360 de acesso restrito | RepositorioRespostas; AD06 | CA06, CA08 |
| RN06 | CU-05, CU-12 | UQ em RESPOSTA_360; envio antes de `encerra_em` | CO05, CO06; estado do ciclo | CA06, CA11 |
| RN07 | CU-06 | `RESULTADO_SINTESE.omitido` | CalculadoraDeSintese | CA07, CA11 |
| RN08 | CU-06 | SINTESE_360 em versões; DESTINATARIO_SINTESE | CO07; VerificadorDeProtecao | CA08 |
| RN09 | CU-07, CU-08 | Acesso por item | PoliticaDeAcesso | CA05, CA09 |
| RN10 | CU-08, CU-09 | COMPLEMENTO; contas desativadas, não excluídas | Registro somente de inclusão | CA09 |
| RN11 | CU-07 | REGISTRO_ACAO; regras de conclusão e ajuste | CO08; estado da ação | CA09 |
| RN12 | CU-02, CU-10 | PERGUNTA_PREPARACAO copia o texto | Cópia (Prototype); AD08 | CA03 |
| RN13 | CU-04, CU-10 | PERGUNTA_CICLO copia o modelo | Cópia (Prototype); AD08 | CA07 |
| RN14 | CU-04, CU-05 | Escala 1 a 5; `sem_observacao` | Ciclo360.aceitarResposta | CA07 |
| RN15 | CU-04, CU-06 | `nota_esperada`; `diferenca` | EstrategiaDeComparacao (Strategy) | CA07 |
| RN16 | CU-06 | RESULTADO_SINTESE nível COMPETENCIA | CalculadoraDeSintese | CA07 |
| RN17 | CU-06 | DESTAQUE `sugerido` e `ordem` | Sintese360.ajustarDestaques | CA07 |
| RN18 | CU-01, CU-03, CU-09 | VINCULO_GESTAO sem ciclos | Hierarquia | CA01 |
| RN19 | CU-01, CU-02, CU-03 | SOLICITACAO_AUTORIZACAO; `id_solicitacao` | CO01, CO03; estado da solicitação | CA02, CA04 |
| RN20 | CU-11 | AGENDAMENTO preservado | Estado do feedback direto | CA04 |
| RN21 | — | Prazo de retenção da organização | PoliticaDeAcesso | CA10 |
| RN22 | CU-05, CU-10 | — | Sem envio de e-mail além da recuperação de acesso | CA11 |

## 5. Requisitos não funcionais × artefatos

| Requisito | Característica ISO/IEC 25010 | Onde é atendido | Verificação |
| --- | --- | --- | --- |
| RNF01 | Adequação funcional | Todos os casos de uso | CA01 a CA11 |
| RNF02 | Eficiência de desempenho | AD01; CU-01, CU-05 | [Suplementar](../requisitos/especificacao-suplementar.md) |
| RNF03 | Compatibilidade | Container Aplicação web | Suplementar |
| RNF04 | Capacidade de interação | Requisitos especiais dos casos de uso | Suplementar |
| RNF05 | Confiabilidade | AD01; Unidade de trabalho; chave de idempotência; Backup | Suplementar |
| RNF06 | Segurança da informação | AD02 a AD04, AD06, AD07; Política de acesso; Auditoria; EVENTO_AUDITORIA | CA05, CA08 |
| RNF07 | Manutenibilidade | Repositórios e Política de acesso testáveis; [padrões de projeto](../modelos/projeto/padroes-de-projeto.md) | Suplementar |
| RNF08 | Flexibilidade | AD08; CU-10 | CA03, CA07 |
| RNF09 | Segurança operacional | CU-06; VerificadorDeProtecao; estado BLOQUEADA da síntese | CA08 |

## 6. Cobertura

- Todos os RF têm ao menos um critério de aceitação. Todos têm caso de uso, exceto o RF19, incluído em 08/12/2026 e ainda sem caso de uso nem entidade própria no MER.
- Todas as RN têm ao menos uma restrição no MER ou no projeto. Todas têm caso de uso, exceto a RN21, na mesma situação do RF19.
- Os pontos sem decisão estão na [pauta de validação](../validacao/pauta-validacao-stakeholder.md) (PV-04 a PV-12).
- A rastreabilidade da primeira etapa está no [registro congelado](../../primeira-etapa/docs/rastreabilidade/matriz-rastreabilidade.md).
