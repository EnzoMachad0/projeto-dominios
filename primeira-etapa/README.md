# Gestão de Competências e Feedback

> **Registro congelado da primeira etapa.** Esta pasta reproduz o repositório no commit `12531f3` (24/11/2026), entregue antes da reformulação pedida pela professora. Os documentos não são mais atualizados e seus identificadores (RF01, CU-01, E01 etc.) não correspondem aos da documentação vigente, que está em [`../docs`](../docs). Veja [SOBRE.md](SOBRE.md).

Projeto acadêmico desenvolvido para a disciplina de Domínios de Software, com o objetivo de especificar um sistema web para gestão de competências e avaliação de desempenho por meio de feedbacks.

## Atividades previstas

- Avaliações por gestores, colegas e feedback 360°.
- Questionários para avaliação de competências.
- Relatórios e indicadores de desempenho.
- Histórico de feedbacks e acompanhamento de evolução.
- Planos de desenvolvimento individual.
- Confidencialidade, anonimato e proteção de dados conforme a LGPD.

## Tecnologias e ferramentas

- Figma — prototipação das interfaces.
- Git e GitHub — controle de versão e documentação.
- BPMN e UML — modelagem de processos e casos de uso.
- Modelo C4 — visão arquitetural de alto nível ([docs/modelos/arquitetura](docs/modelos/arquitetura)).
- UML de projeto e padrões de projeto (GRASP, GoF) — estados, sequências e classes ([docs/modelos/projeto](docs/modelos/projeto)).

## Status do projeto

Primeira etapa (levantamento e especificação de requisitos) com 16 de 19 entregáveis do enunciado prontos, 1 parcial (BPMN a validar) e 2 pendentes (questionários e sua síntese). A [documentação mestre (v1.4) e o roteiro da apresentação (v1.2)](docs/entregas) já incluem a visão arquitetural C4, o modelo e os padrões de projeto e a [auditoria de conformidade com normas ISO](docs/auditoria/auditoria-conformidade-iso.md).

As entrevistas E01 e E02 foram feitas oralmente e não foram gravadas. A E01 está registrada como resumo anotado das respostas e a E02, com a professora da disciplina, sem anotação das respostas, em [docs/levantamento/entrevistas](docs/levantamento/entrevistas). Os requisitos identificados estão na [síntese das entrevistas](docs/levantamento/sintese-entrevistas.md), e todos os requisitos da [lista geral](docs/requisitos/lista-geral.md) foram validados nas duas entrevistas.

### O que ainda falta

| Pendência | Issue |
| --- | --- |
| Atualizar o roteiro da apresentação e os slides para a validação dos requisitos e a nova E02 | #41, #25 |
| Aplicar os dois questionários e sintetizar seus requisitos | #7, #8 |
| Validar o BPMN do processo atual e do proposto ([docs/modelos/processo](docs/modelos/processo)) | #10 |
| Decidir a necessidade de notificação por e-mail (lacuna A01 da arquitetura) | — |
| Tratar os 2 achados maiores ainda abertos da [auditoria de normas ISO](docs/auditoria/auditoria-conformidade-iso.md): disponibilidade (AC06) e RIPD (AC19) | #40 |
| Acrescentar ao dicionário e ao MER os atributos de liberação dos resultados, prazo de retenção e anonimização | #40 |
| Ligar cada tela do [protótipo no Figma](#protótipo) aos requisitos na matriz de rastreabilidade (lacuna L03) e testar o protótipo com usuários (achado AC21) | — |
| Adicionar ao repositório a versão em PowerPoint da apresentação, depois da revisão | — |

## Planejamento das atividades

O planejamento e o acompanhamento das atividades estão no [quadro Kanban do GitHub Projects](https://github.com/users/EnzoMachad0/projects/1).

## Protótipo

As telas e os fluxos do sistema estão no [protótipo PulsarRH no Figma](https://www.figma.com/design/pD7rcKYlK7cQ0M5KidV1kL/PulsarRH?node-id=1-3&t=DMEMqjiEkqlY5LWK-1).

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
