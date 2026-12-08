# Matriz de rastreabilidade da reformulação

Liga cada requisito reformulado à sua origem e aos artefatos que o realizam ou verificam. Situação: **proposta para validação (#25)**. A [matriz da primeira etapa](../rastreabilidade/matriz-rastreabilidade.md) permanece como foi entregue e continua valendo para os requisitos daquela versão.

## Artefatos rastreados

| Sigla | Artefato |
| --- | --- |
| Fontes | V, P, Q, E, L, S e D, conforme a [lista geral reformulada](lista-geral-reformulada.md) |
| BPMN | [Processo de feedback em BPMN (reformulação)](../modelos/processo/reformulado/README.md): Informal, Formal, 360° e Plano |
| C4 | Componentes do nível 3 da [arquitetura, versão 0.2](../modelos/arquitetura/README.md#5-nível-3--componentes-da-api) |
| CU | [Casos de uso reformulados](../casos-de-uso/reformulados/README.md), CU-FB01 a CU-FB15 |
| Dados | Entidades do [MER reformulado](../modelos/dominio/reformulado/README.md) |
| Projeto | Contratos (CO-FB) e diagramas do [modelo de projeto reformulado](../modelos/projeto/reformulado/README.md) |
| Telas | Telas do [protótipo](../prototipos/README.md#4-correspondência-com-os-requisitos-reformulados). "—" indica requisito sem tela |
| CA | Critérios de aceitação da [especificação](especificacao-requisitos-reformulada.md#36-critérios-de-aceitação) |

## 1. Requisitos funcionais

| RF | Fontes | BPMN | C4 | CU | Dados | Projeto | Telas | CA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RF-FB01 | V §§3, 6 · P §6 · D | — | Autenticação, Organização | CU-FB07, CU-FB08 | ORGANIZACAO, USUARIO, CARGO | — | T01, T04, T05 (parcial) | CA-FB01 |
| RF-FB02 | P §§3–4, 7 · E · D | Informal | Feedback direto | CU-FB01 | FEEDBACK | CO-FB01 · sequência 3.1 | — | CA-FB02 |
| RF-FB03 | P §5 · Q · D | Formal | Feedback direto, Roteiros | CU-FB02 | PREPARACAO_FORMAL, PERGUNTA_CONVERSA, CONTRIBUICAO | estado 1.1 | — | CA-FB03 |
| RF-FB04 | P §§5, 7 · D | Formal | Feedback direto, Planos | CU-FB02 | FEEDBACK, PLANO_ACAO, ACAO | CO-FB02 · sequência 3.2 | — | CA-FB03 |
| RF-FB05 | P §6 · Q · S · D | 360° | Ciclos 360° | CU-FB03 | CICLO_360, PARTICIPANTE_CICLO, PERGUNTA_CICLO | estado 1.3 | T10 a T13b (parcial) | CA-FB06 |
| RF-FB06 | P §6 · S · D | 360° | Ciclos 360°, Respostas 360° | CU-FB04, CU-FB13 | RESPOSTA_360, ITEM_RESPOSTA | CO-FB03, CO-FB04 · sequência 3.3 | T14, T16a, T16b (parcial) | CA-FB06 |
| RF-FB07 | P §6 · L · S · D | 360° | Síntese e devolutiva | CU-FB05 | SINTESE, RESULTADO_AGREGADO | CO-FB05 · estado 1.4 · sequência 3.4 | T23a (diverge) | CA-FB08 |
| RF-FB08 | P §§6–7 · L · D | 360°, Plano | Síntese e devolutiva, Planos | CU-FB14 | FEEDBACK (CICLO_360), PLANO_ACAO | — | — | CA-FB09 |
| RF-FB09 | P §7 · Q · E | — | Histórico, Feedback direto | CU-FB15 | COMPLEMENTO, EVIDENCIA | — | — | CA-FB05, CA-FB09 |
| RF-FB10 | P §7 · Q | Plano | Planos de ação | CU-FB02, CU-FB06 | PLANO_ACAO, ACAO | CO-FB02 | — | CA-FB09 |
| RF-FB11 | P §7 · Q · L | Plano | Planos de ação | CU-FB06 | ACAO, ACOMPANHAMENTO, EVIDENCIA | CO-FB06 · estado 1.5 · sequência 3.5 | T03a, T03b (parcial) | CA-FB09 |
| RF-FB12 | Q · D | Formal | Roteiros e questionários | CU-FB11 | PERGUNTA_PADRAO | — | — | CA-FB03 |
| RF-FB13 | P §6 · S · D | 360° | Roteiros e questionários | CU-FB12 | MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO | — | T08, T09 (parcial) | CA-FB07 |
| RF-FB14 | S · D | 360° | Ciclos 360° | CU-FB03 | CICLO_360.modo, PERGUNTA_CICLO.nota_esperada | — | T11 (parcial) | CA-FB07 |
| RF-FB15 | P §6 · S · D | 360° | Síntese e devolutiva | CU-FB05 | RESULTADO_AGREGADO | — | — | CA-FB07 |
| RF-FB16 | P §§4–5 · D | Formal | Feedback direto | CU-FB10 | AGENDAMENTO | estado 1.1 | — | CA-FB04 |
| RF-FB17 | D | Informal, Formal | Autonomia e aprovações | CU-FB09 | AUTONOMIA_GESTOR, SOLICITACAO_APROVACAO | estado 1.2 | — | CA-FB04 |
| RF-FB18 | V §6 · D | — | Histórico | CU-FB15 | FEEDBACK, PLANO_ACAO, SINTESE | — | — | CA-FB05 |

## 2. Regras de negócio

| RN | RF relacionados | CU | Dados e projeto | CA |
| --- | --- | --- | --- | --- |
| RN-FB01 | RF-FB01, RF-FB09, RF-FB18 | CU-FB07, CU-FB15 | `id_organizacao` em todas as tabelas · `PoliticaAcesso` | CA-FB05 |
| RN-FB02 | RF-FB02, RF-FB04, RF-FB08 | CU-FB01, CU-FB02, CU-FB14 | FEEDBACK · `ConteudoFeedback` | CA-FB02 |
| RN-FB03 | RF-FB02, RF-FB04, RF-FB08 | CU-FB01, CU-FB02, CU-FB14 | PLANO_ACAO, ACAO · CO-FB02 | CA-FB02, CA-FB03 |
| RN-FB04 | RF-FB05 | CU-FB03 | PARTICIPANTE_CICLO · estado 1.3 | CA-FB06, CA-FB08 |
| RN-FB05 | RF-FB06 | CU-FB04, CU-FB05 | RESPOSTA_360 isolada (AD06) · `RepositorioRespostas360` | CA-FB06, CA-FB08 |
| RN-FB06 | RF-FB06 | CU-FB04, CU-FB13 | `RESPOSTA_360.id_participante` único · CO-FB03, CO-FB04 | CA-FB06 |
| RN-FB07 | RF-FB07, RF-FB15 | CU-FB05 | RESULTADO_AGREGADO.omitido · `CalculadoraSintese` | CA-FB07 |
| RN-FB08 | RF-FB07 | CU-FB05 | SINTESE.versao, situacao · CO-FB05 | CA-FB08 |
| RN-FB09 | RF-FB09, RF-FB11 | CU-FB06, CU-FB15 | `PoliticaAcesso.podeVerAcao` | CA-FB05, CA-FB09 |
| RN-FB10 | RF-FB09 | CU-FB15 | COMPLEMENTO · exclusão lógica | CA-FB09 |
| RN-FB11 | RF-FB11 | CU-FB06 | ACOMPANHAMENTO · CO-FB06 · estado 1.5 | CA-FB09 |
| RN-FB12 | RF-FB03, RF-FB12 | CU-FB02, CU-FB11 | PERGUNTA_CONVERSA (cópia, AD08) | CA-FB03 |
| RN-FB13 | RF-FB13 | CU-FB03, CU-FB12 | PERGUNTA_CICLO (cópia, AD08) | CA-FB07 |
| RN-FB14 | RF-FB06, RF-FB14 | CU-FB04 | ITEM_RESPOSTA.nao_observou · `Escala` | CA-FB07 |
| RN-FB15 | RF-FB14, RF-FB15 | CU-FB03, CU-FB05 | RESULTADO_AGREGADO.diferenca | CA-FB07 |
| RN-FB16 | RF-FB15 | CU-FB05 | RESULTADO_AGREGADO nível COMPETENCIA | CA-FB07 |
| RN-FB17 | RF-FB15 | CU-FB05 | SINTESE.destaques | CA-FB07 |
| RN-FB18 | RF-FB01 | CU-FB08 | USUARIO.id_gestor sem ciclos | CA-FB01 |
| RN-FB19 | RF-FB02, RF-FB04, RF-FB17 | CU-FB01, CU-FB02, CU-FB09 | SOLICITACAO_APROVACAO · estado 1.2 | CA-FB02, CA-FB04 |
| RN-FB20 | RF-FB16 | CU-FB10 | AGENDAMENTO | CA-FB04 |

## 3. Requisitos não funcionais

| RNF | Característica | Onde é tratado | CA |
| --- | --- | --- | --- |
| RNF-FB01 | Adequação funcional | Exemplos do processo #61 nos CU-FB01, CU-FB02 e CU-FB04 | CA-FB02, CA-FB03, CA-FB06 |
| RNF-FB02 | Eficiência de desempenho | AD01 (monólito modular) | — |
| RNF-FB03 | Compatibilidade | Container da aplicação web (C4 nível 2) | — |
| RNF-FB04 | Capacidade de interação | Requisitos especiais dos CU-FB01, CU-FB02 e CU-FB04 | — |
| RNF-FB05 | Confiabilidade | `UnidadeDeTrabalho`, bloqueio pessimista e envio único | CA-FB06 |
| RNF-FB06 | Segurança da informação | Política de acesso e Auditoria (AD02, AD03, AD07) · EVENTO_AUDITORIA | CA-FB05, CA-FB08 |
| RNF-FB07 | Manutenibilidade | `PoliticaAcesso`, `CalculadoraSintese` e `ProtecaoAutoria` testáveis isoladamente | CA-FB07 |
| RNF-FB08 | Flexibilidade | Cópias fixas (AD08) e catálogos editáveis (CU-FB11, CU-FB12) | CA-FB03 |
| RNF-FB09 | Segurança operacional | SINTESE BLOQUEADA · CO-FB05 · estado 1.4 | CA-FB08 |

## 4. Cobertura e lacunas

- Todos os RF, RN e RNF reformulados têm caso de uso ou componente responsável. Os RNF-FB02 a RNF-FB04 ainda não têm critério de aceitação próprio na especificação; a verificação segue a [especificação suplementar](especificacao-suplementar-reformulada.md).
- Nenhum RF tem tela completa: sete têm telas parciais ou divergentes, e onze não têm tela. O protótipo não foi ampliado e se limita às telas da primeira etapa (ver a [seção 4 do protótipo](../prototipos/README.md#4-correspondência-com-os-requisitos-reformulados)).
- RF-FB01, RF-FB09 e RF-FB18 não têm etapa própria no BPMN, porque tratam de cadastro e consulta, fora do fluxo do processo.
- Pontos que dependem do stakeholder estão na [pauta de validação reformulada](pauta-validacao-reformulada.md).
