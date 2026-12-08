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
| [modelo-dominio-resumido.mmd](modelo-dominio-resumido.mmd) | Só os conceitos centrais, usado no [resumo do projeto](../../resumo-do-projeto.md). |
| [modelo-entidade-relacionamento.md](modelo-entidade-relacionamento.md) | Entidades, chaves, restrições, sigilo e preservação. |
| [mer-organizacao-acesso.mmd](mer-organizacao-acesso.mmd) | Organização, contas, hierarquia, autorização e catálogo. |
| [mer-feedback-direto.mmd](mer-feedback-direto.mmd) | Feedback direto, agendamento, preparação, evidências e complementos. |
| [mer-ciclo-360.mmd](mer-ciclo-360.mmd) | Ciclo 360°, respostas, síntese e devolutiva. |
| [mer-plano-auditoria.mmd](mer-plano-auditoria.mmd) | Planos de ação e auditoria. |
| `exportacoes/*.png` | Imagens geradas a partir das fontes. |

Para regenerar as exportações, a partir desta pasta:

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i modelo-dominio.mmd -o exportacoes/modelo-dominio.png -b white -s 4
npx -p @mermaid-js/mermaid-cli mmdc -i modelo-dominio-resumido.mmd -o exportacoes/modelo-dominio-resumido.png -b white -s 3
npx -p @mermaid-js/mermaid-cli mmdc -i mer-ciclo-360.mmd -o exportacoes/mer-ciclo-360.png -b white -s 2
```

## Conceitos, entidades e rastreabilidade

| Conceito (domínio) | Entidades (MER) | Requisitos | Casos de uso |
| --- | --- | --- | --- |
| Organização, Conta, Cargo, Vínculo de gestão | ORGANIZACAO, CONTA, CREDENCIAL, RECUPERACAO_ACESSO, CARGO, VINCULO_GESTAO | RF01 · RN01, RN18 | CU-09, CU-13 |
| Prazo de retenção, Anonimização | `ORGANIZACAO.prazo_retencao_meses`, `CONTA.aviso_privacidade_visto_em`, `anonimizado_em` | RF19 · RN21 | CU-14 |
| Pergunta padrão | PERGUNTA_PADRAO | RF12 · RN12 | CU-10, CU-02 |
| Modelo de questionário, Competência, Pergunta 360° | MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO, PERGUNTA_CICLO | RF13 · RN13 | CU-10, CU-04 |
| Feedback direto, Agendamento, Contribuição | FEEDBACK_DIRETO, AGENDAMENTO, PERGUNTA_PREPARACAO, CONTRIBUICAO | RF02 a RF04, RF16 · RN02, RN03, RN20 | CU-01, CU-02, CU-11 |
| Evidência, Complemento | EVIDENCIA, COMPLEMENTO | RF09, RF19.5 · RN10 | CU-02, CU-07, CU-08 |
| Ciclo 360°, Participante | CICLO_360, PARTICIPANTE_360 | RF05, RF06, RF14 · RN04 a RN06 | CU-04, CU-12 |
| Resposta 360°, Item de resposta | RESPOSTA_360, ITEM_RESPOSTA | RF06 · RN05, RN14 | CU-05 |
| Síntese, Resultado agregado, Destaque, Devolutiva | SINTESE_360, RESULTADO_SINTESE, DESTAQUE, DESTINATARIO_SINTESE, DEVOLUTIVA_360 | RF07, RF08, RF15 · RN07, RN08, RN15 a RN17 | CU-06 |
| Plano de ação, Ação, Registro de ação | PLANO_ACAO, ACAO, REGISTRO_ACAO | RF10, RF11 · RN11 | CU-07 |
| Histórico | Consultas sobre FEEDBACK_DIRETO, DEVOLUTIVA_360, SINTESE_360 e PLANO_ACAO | RF09, RF18 | CU-08 |
| — | EVENTO_AUDITORIA | RNF06 | Todos os que alteram permissões, decisões ou publicações |

## Pontos em aberto

- Cadastro da organização (lacuna A06 da arquitetura) e prazo de validade de uma aprovação não utilizada (PV-01 da [pauta de validação](../../validacao/pauta-validacao-stakeholder.md)).
- Requisitos de LGPD não incorporados à lista geral, como retenção e requisições de titulares (PV-08).
