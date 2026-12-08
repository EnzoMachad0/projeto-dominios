# Auditoria de conformidade com normas ISO

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para revisão da equipe**.

## 1. Natureza desta auditoria

Esta é uma **auditoria interna de documentação**, feita pela própria equipe em contexto acadêmico. Ela não é certificação, não substitui auditoria por organismo acreditado e não declara conformidade formal com nenhuma norma.

- **Objeto:** a documentação atual em `docs/`: visão, requisitos, processo BPMN, casos de uso, modelos de domínio e de projeto, arquitetura C4, rastreabilidade e pauta de validação.
- **Critério:** a estrutura pública e os requisitos gerais de cada norma listada na seção 2. O texto das normas não é reproduzido aqui. Para a versão final, confira os itens nas normas oficiais (ISO ou ABNT).
- **Limite de fase:** o sistema não foi construído. Normas sobre operação ou produto em execução são avaliadas apenas quanto ao que os requisitos já preveem.
- A auditoria da primeira etapa está no [registro congelado](../../primeira-etapa/docs/auditoria/auditoria-conformidade-iso.md). Seus achados se referiam a artefatos que foram substituídos.

### 1.1. Classificação dos resultados

| Resultado | Significado |
| --- | --- |
| **C** — Conforme | Os artefatos atendem ao que a norma pede para esta fase. |
| **CP** — Conforme parcialmente | Atende em parte; há achados menores ou pendências registradas. |
| **NC** — Não conforme | Falta algo que a norma pede para esta fase. |
| **NA** — Não aplicável | Fora do escopo do produto ou desta fase. |

| Gravidade do achado | Significado |
| --- | --- |
| **Maior** | Impede verificar, validar ou cumprir um requisito central. Deve ser tratado antes da entrega. |
| **Menor** | Lacuna pontual que não compromete o conjunto. |
| **Observação** | Ponto de atenção ou oportunidade de melhoria. |

## 2. Normas avaliadas e resultado

| Norma | Assunto | Por que se aplica | Resultado |
| --- | --- | --- | --- |
| ISO/IEC/IEEE 29148:2018 | Engenharia de requisitos | Lista geral, especificação e critérios de aceitação | **CP** — AA01 a AA03 |
| ISO/IEC 25010:2023 | Modelo de qualidade do produto | Base dos RNF-FB01 a RNF-FB09 | **C** — as nove características estão cobertas |
| ISO/IEC 25019:2023 | Qualidade em uso | Adesão de quem dá e recebe feedback | **Observação** — AA10 |
| ISO/IEC/IEEE 42010:2022 | Descrição de arquitetura | Visão C4 e decisões AD01 a AD08 | **CP** — AA09 |
| ISO/IEC 19505 (UML) e ISO/IEC 19510 (BPMN) | Notações de modelagem | Casos de uso, domínio, projeto e processo | **C** — as notações são declaradas em cada artefato |
| ISO/IEC 27001:2022 e 27002:2022 | Segurança da informação | Dados de desempenho; RNF-FB06 | **CP** — AA05, AA06 |
| ISO/IEC 29100 e 27701 | Privacidade | Tratamento de dados pessoais; complementam a LGPD | **NC** — AA04 |
| ISO 9241-210:2019 e ISO/IEC 40500:2012 | Projeto centrado no usuário e acessibilidade web | RNF-FB04 e protótipo | **CP** — AA07, AA08 |
| ISO 10667-1 e 10667-2:2020 | Avaliação de pessoas em contexto de trabalho | Domínio do 360° | **CP** — AA11 |

## 3. ISO/IEC/IEEE 29148:2018 — engenharia de requisitos

**Pontos atendidos.** Os requisitos têm identificador único, redação verificável e base de origem. A especificação traz critérios de aceitação por cenário (CA-FB01 a CA-FB09). A [matriz de rastreabilidade](../rastreabilidade/matriz-rastreabilidade.md) cobre as direções para trás e para a frente. Os casos de uso derivam dos requisitos e citam as regras que aplicam.

- **AA01 (Maior).** Os requisitos atuais não foram validados com o stakeholder. **Recomendação:** realizar a reunião da [pauta de validação](../validacao/pauta-validacao-stakeholder.md) e registrar versão, evidência e decisão, como pede a seção 4 da especificação.
- **AA02 (Menor).** A [lista geral](../requisitos/lista-geral.md) não indica prioridade nem situação por requisito, atributos que a norma recomenda e que a etapa 3.3 do [processo](../PROCESSO_REQUISITOS.md) prevê. **Recomendação:** acrescentar as colunas depois da validação.
- **AA03 (Menor).** Os documentos de requisitos não têm cabeçalho com versão, data e situação. **Recomendação:** acrescentar o controle de versão, como nos demais artefatos.

## 4. ISO/IEC 27001 e 27002:2022 — segurança da informação

**Pontos atendidos.** Controle de acesso no servidor por organização, perfil, vínculo e participação (RNF-FB06, AD02); separação entre organizações (AD07); auditoria somente de inclusão (AD03); logs sem conteúdo de feedbacks (AD04); sigilo da resposta individual (AD06).

- **AA05 (Menor).** O RNF-FB05 pede restauração demonstrada, sem metas de perda máxima e tempo de restauração (lacuna A05). **Recomendação:** decidir no PV-07.
- **AA06 (Observação).** A autenticação multifator para perfis administrativos não consta nos requisitos atuais (lacuna A02). **Recomendação:** decidir no PV-07.

## 5. ISO/IEC 29100 e 27701 — privacidade

- **AA04 (Maior).** Os requisitos de privacidade da primeira etapa não constam na lista atual: aviso de privacidade, canal do encarregado, requisições de titulares, retenção e anonimização, exportação de dados. A [pesquisa documental](../levantamento/pesquisa-documental.md#5-requisitos-candidatos) indica quais candidatos ficaram de fora. **Recomendação:** decidir no PV-08 quais voltam à lista e registrar a justificativa dos que não voltarem.

## 6. ISO 9241-210 e ISO/IEC 40500 — interação e acessibilidade

- **AA07 (Menor).** O RNF-FB04 pede operação por teclado, foco visível e rótulos, mas não fixa um nível de acessibilidade (por exemplo, WCAG 2.0 nível AA, equivalente à ISO/IEC 40500). **Recomendação:** indicar o nível na especificação suplementar.
- **AA08 (Menor).** As telas do protótipo seguem a primeira etapa e não foram refeitas para os requisitos atuais. **Recomendação:** produzir as telas listadas no [inventário de protótipos](../prototipos/README.md) e avaliá-las com usuários.

## 7. ISO/IEC/IEEE 42010:2022 — descrição de arquitetura

**Pontos atendidos.** A [arquitetura C4](../modelos/arquitetura/README.md) declara os pontos de vista (níveis 1 a 3), liga cada elemento a requisitos e registra decisões e lacunas.

- **AA09 (Observação).** Não há tabela que relacione cada stakeholder às suas preocupações (*concerns*) e à visão que as atende. **Recomendação:** acrescentar a tabela à seção 1 da arquitetura.

## 8. ISO/IEC 25019 e ISO 10667 — uso e avaliação de pessoas

- **AA10 (Observação).** A qualidade em uso (eficácia, eficiência e satisfação de quem dá e recebe feedback) não tem metas. **Recomendação:** definir uma medida simples, como o tempo para registrar um informal, para a avaliação do protótipo.
- **AA11 (Observação).** O 360° informa as regras de sigilo antes da resposta (RF-FB06), mas não orienta os convidados sobre critérios e vieses comuns, como a ISO 10667 recomenda para quem avalia. **Recomendação:** prever um texto de orientação junto às perguntas.

## 9. Consolidação

| ID | Gravidade | Norma | Achado | Encaminhamento |
| --- | --- | --- | --- | --- |
| AA01 | Maior | 29148 | Requisitos não validados | Reunião de validação |
| AA02 | Menor | 29148 | Sem prioridade e situação por requisito | Lista geral, após a validação |
| AA03 | Menor | 29148 | Sem controle de versão nos documentos de requisitos | Cabeçalho nos documentos |
| AA04 | Maior | 29100, 27701 | Requisitos de privacidade ausentes | PV-08 |
| AA05 | Menor | 27002 | Backup sem metas | PV-07 |
| AA06 | Observação | 27002 | Sem autenticação multifator | PV-07 |
| AA07 | Menor | 40500 | Nível de acessibilidade não fixado | Especificação suplementar |
| AA08 | Menor | 9241-210 | Protótipo desatualizado | Inventário de telas |
| AA09 | Observação | 42010 | Sem tabela stakeholder × preocupação | Arquitetura, seção 1 |
| AA10 | Observação | 25019 | Qualidade em uso sem metas | Avaliação do protótipo |
| AA11 | Observação | 10667 | Sem orientação aos convidados do 360° | Texto de orientação |

**Ordem sugerida:** AA01 e AA04 na reunião de validação; AA02, AA03 e AA07 em seguida, nos documentos de requisitos; AA08 com a refação do protótipo.
