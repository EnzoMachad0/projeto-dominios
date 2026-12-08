# Modelos de domínio e de dados

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para validação com a equipe e o stakeholder**. Os modelos seguem a [lista geral](../../requisitos/lista-geral.md), a [especificação](../../requisitos/especificacao-requisitos.md) e os componentes da [arquitetura C4](../arquitetura/README.md).

## Opção de modelagem adotada

A equipe adotou **os dois modelos**, com papéis diferentes:

| Modelo | Nível | Pergunta que responde | Documento |
| --- | --- | --- | --- |
| Modelo de domínio | Conceitual (Larman, cap. 9) | Quais conceitos existem no negócio e como se relacionam? | [modelo-dominio.md](modelo-dominio.md) |
| Modelo entidade-relacionamento (MER) | Lógico | Como esses conceitos serão armazenados, com chaves, cardinalidades e restrições? | [modelo-entidade-relacionamento.md](modelo-entidade-relacionamento.md) |

O modelo de domínio usa a notação de classes da UML apenas com conceitos, atributos essenciais e associações. O MER usa a notação pé de galinha e detalha chaves e restrições. Os tipos e as validações estão no [dicionário de dados](../../dicionario-dados.md).

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [modelo-dominio.md](modelo-dominio.md) · [mmd](modelo-dominio.mmd) | Conceitos, responsabilidades e exemplos; diagrama de classes conceitual. |
| [modelo-entidade-relacionamento.md](modelo-entidade-relacionamento.md) | Entidades, chaves, restrições, sigilo e preservação. |
| [mer-organizacao-acesso.mmd](mer-organizacao-acesso.mmd) | Organização, contas, hierarquia, autorização e catálogo. |
| [mer-feedback-direto.mmd](mer-feedback-direto.mmd) | Feedback direto, agendamento, preparação, evidências e complementos. |
| [mer-ciclo-360.mmd](mer-ciclo-360.mmd) | Ciclo 360°, respostas, síntese e devolutiva. |
| [mer-plano-auditoria.mmd](mer-plano-auditoria.mmd) | Planos de ação e auditoria. |
| `exportacoes/*.png` | Imagens geradas a partir das fontes. |

Para regenerar as exportações, a partir desta pasta:

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i modelo-dominio.mmd -o exportacoes/modelo-dominio.png -b white -s 4
npx -p @mermaid-js/mermaid-cli mmdc -i mer-ciclo-360.mmd -o exportacoes/mer-ciclo-360.png -b white -s 2
```

## Conceitos, entidades e rastreabilidade

| Conceito (domínio) | Entidades (MER) | Requisitos | Casos de uso |
| --- | --- | --- | --- |
| Organização, Conta, Cargo, Vínculo de gestão | ORGANIZACAO, CONTA, CARGO, VINCULO_GESTAO | RF-FB01 · RN-FB01, RN-FB18 | CU-FB09, CU-FB13 |
| Solicitação de autorização | SOLICITACAO_AUTORIZACAO | RF-FB17 · RN-FB19 | CU-FB03 |
| Pergunta padrão | PERGUNTA_PADRAO | RF-FB12 · RN-FB12 | CU-FB10, CU-FB02 |
| Modelo de questionário, Competência, Pergunta 360° | MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO, PERGUNTA_CICLO | RF-FB13 · RN-FB13 | CU-FB10, CU-FB04 |
| Feedback direto, Agendamento, Contribuição | FEEDBACK_DIRETO, AGENDAMENTO, PERGUNTA_PREPARACAO, CONTRIBUICAO | RF-FB02 a RF-FB04, RF-FB16 · RN-FB02, RN-FB03, RN-FB20 | CU-FB01, CU-FB02, CU-FB11 |
| Evidência, Complemento | EVIDENCIA, COMPLEMENTO | RF-FB09 · RN-FB10 | CU-FB02, CU-FB07, CU-FB08 |
| Ciclo 360°, Participante | CICLO_360, PARTICIPANTE_360 | RF-FB05, RF-FB06, RF-FB14 · RN-FB04 a RN-FB06 | CU-FB04, CU-FB12 |
| Resposta 360°, Item de resposta | RESPOSTA_360, ITEM_RESPOSTA | RF-FB06 · RN-FB05, RN-FB14 | CU-FB05 |
| Síntese, Resultado agregado, Destaque, Devolutiva | SINTESE_360, RESULTADO_SINTESE, DESTAQUE, DESTINATARIO_SINTESE, DEVOLUTIVA_360 | RF-FB07, RF-FB08, RF-FB15 · RN-FB07, RN-FB08, RN-FB15 a RN-FB17 | CU-FB06 |
| Plano de ação, Ação, Registro de ação | PLANO_ACAO, ACAO, REGISTRO_ACAO | RF-FB10, RF-FB11 · RN-FB11 | CU-FB07 |
| Histórico | Consultas sobre FEEDBACK_DIRETO, DEVOLUTIVA_360, SINTESE_360 e PLANO_ACAO | RF-FB09, RF-FB18 | CU-FB08 |
| — | EVENTO_AUDITORIA | RNF-FB06 | Todos os que alteram permissões, decisões ou publicações |

## Pontos em aberto

- Cadastro da organização (lacuna A07 da arquitetura) e prazo de validade de uma aprovação não utilizada (PV-01 da [pauta de validação](../../validacao/pauta-validacao-stakeholder.md)).
- Requisitos de LGPD não incorporados à lista atual, como retenção e requisições de titulares (PV-08).
