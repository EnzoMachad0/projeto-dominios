# Gestão de Competências e Feedback

Projeto acadêmico desenvolvido para a disciplina de Domínios de Software, com o objetivo de especificar um sistema web para gestão de competências e avaliação de desempenho por meio de feedbacks.

## Escopo do sistema

- Registrar e consultar feedback direto informal.
- Preparar, agendar e registrar feedback direto formal, com perguntas por cargo e plano de ação.
- Conduzir feedback 360°, com questionários adaptáveis, respostas privadas e sínteses agregadas.
- Acompanhar ações e consultar o histórico conforme o perfil e a participação.

## Organização do repositório

| Pasta | Conteúdo |
| --- | --- |
| [`docs/`](docs) | **Documentação vigente**, alinhada ao processo de feedback da #61 e aos requisitos RF-FB, RN-FB e RNF-FB. |
| [`primeira-etapa/`](primeira-etapa/SOBRE.md) | Registro congelado da primeira etapa (commit `12531f3`, 24/11/2026), com seus requisitos, casos de uso, modelos, protótipo e entregas. Não é mais atualizado. |

Os identificadores das duas etapas não se correspondem. Por exemplo, CU-01 e RF01 são da primeira etapa; CU-FB01 e RF-FB01 são da documentação vigente.

## Documentação vigente

| Documento | Conteúdo |
| --- | --- |
| [Processo de requisitos](docs/PROCESSO_REQUISITOS.md) | Como a equipe levanta, organiza e valida os requisitos. |
| [Levantamento](docs/levantamento) | [Entrevistas](docs/levantamento/entrevista-feedback/sintese.md), [questionário](docs/levantamento/questionario-feedback/sintese.md), [pesquisa bibliográfica](docs/levantamento/pesquisa-literatura/sintese.md), [sistemas análogos](docs/levantamento/sistemas-analogos/sintese.md) e [pesquisa documental](docs/levantamento/pesquisa-documental.md). |
| [Processo de feedback](docs/modelos/processo/definicao-processo-feedback.md), [glossário](docs/modelos/processo/conceitos-feedback.md) e [BPMN](docs/modelos/processo/README.md) | Conceitos e fluxos do feedback direto, do 360° e do plano de ação. |
| [Visão](docs/visao.md) | Problema, escopo e perfis da aplicação web. |
| [Lista geral](docs/requisitos/lista-geral.md), [especificação](docs/requisitos/especificacao-requisitos.md) e [suplementar](docs/requisitos/especificacao-suplementar.md) | Requisitos funcionais, não funcionais, regras de negócio e critérios de aceitação. |
| [Casos de uso](docs/casos-de-uso/README.md) | CU-FB01 a CU-FB13, com diagrama. |
| [Modelo de domínio e MER](docs/modelos/dominio/README.md) e [dicionário de dados](docs/dicionario-dados.md) | Conceitos, entidades, restrições e glossário. |
| [Arquitetura C4](docs/modelos/arquitetura/README.md) e [modelo de projeto](docs/modelos/projeto/README.md) | Containers, componentes, decisões, estados, sequências, classes e [padrões de projeto](docs/modelos/projeto/padroes-de-projeto.md). |
| [Matriz de rastreabilidade](docs/rastreabilidade/matriz-rastreabilidade.md) | Fontes, requisitos e artefatos. |
| [Pauta de validação](docs/validacao/pauta-validacao-stakeholder.md) | Pontos PV-01 a PV-09 a decidir com o stakeholder. |
| [Auditoria ISO](docs/auditoria/auditoria-conformidade-iso.md) | Achados AA01 a AA11 sobre a documentação vigente. |
| [Protótipo](docs/prototipos/README.md) | Inventário das telas a produzir. |

## Tecnologias e ferramentas

- Figma — prototipação das interfaces.
- Git e GitHub — controle de versão e documentação.
- BPMN e UML — modelagem de processos e casos de uso.
- Modelo C4 — visão arquitetural de alto nível.
- UML de projeto e padrões de projeto (GRASP, GoF) — estados, sequências e classes.

## Planejamento das atividades

O planejamento e o acompanhamento das atividades estão no [quadro Kanban do GitHub Projects](https://github.com/users/EnzoMachad0/projects/1).

## Protótipo

O [protótipo PulsarRH no Figma](https://www.figma.com/design/pD7rcKYlK7cQ0M5KidV1kL/PulsarRH?node-id=1-3&t=DMEMqjiEkqlY5LWK-1) ainda mostra as telas da primeira etapa. As telas exigidas pelos requisitos vigentes estão no [inventário](docs/prototipos/README.md).

## Objetivo acadêmico

Aplicar técnicas de Engenharia de Requisitos para identificar necessidades dos usuários, documentar requisitos e modelar uma solução alinhada às necessidades de gestão de competências e feedback.

## Contexto academico

| Campo | Informacao |
| --- | --- |
| Instituicao | Universidade Federal de Goias (UFG) |
| Unidade | Instituto de Informatica |
| Curso | Bacharelado em Engenharia de Software |
| Disciplina | Domínios de Software |
| Semestre | 2026/2 |

## Equipe

- Brenner Rodrigues Sardinha
- Danilo Sucupira Galvão
- Enzo de Oliveira Machado
- Heitor Barbosa Souza
- Luiz Augusto vaz 
