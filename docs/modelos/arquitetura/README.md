# Visão arquitetural de alto nível (modelo C4)

Autoria: Luiz Augusto Vaz. Versão 0.2 — 8 de dezembro de 2026. Situação: **proposta para validação com a equipe e o stakeholder**.

Este documento mostra como a aplicação web de feedback se organiza em alto nível e liga cada parte aos requisitos que a motivam. A versão 0.2 segue os [requisitos reformulados](../../requisitos/lista-geral.md), a [especificação reformulada](../../requisitos/especificacao-requisitos.md) e o [processo de feedback da #61](../processo/definicao-processo-feedback.md). A versão 0.1 seguia os requisitos da primeira etapa e está no [registro congelado](../../../primeira-etapa/docs/modelos/arquitetura/README.md).

Os requisitos não definem linguagem, framework nem hospedagem. Por isso, os diagramas mostram **responsabilidades e limites**, não produtos.

## 1. Notação e níveis adotados

O [modelo C4](https://c4model.com) descreve a arquitetura em quatro níveis de zoom. A equipe adotou os três primeiros:

| Nível | Diagrama | Pergunta que responde | Público |
| --- | --- | --- | --- |
| 1 | [Contexto](#3-nível-1--contexto-do-sistema) | Quem usa o sistema e com quais sistemas externos ele conversa? | Stakeholder, professor, equipe |
| 2 | [Containers](#4-nível-2--containers) | Em quais partes executáveis e de armazenamento o sistema se divide? | Equipe |
| 3 | [Componentes da API](#5-nível-3--componentes-da-api) | Como a lógica do servidor se divide e qual parte atende cada requisito? | Equipe |
| 4 | Código | — | Não há código. O [modelo de projeto](../projeto/README.md) detalha classes, estados e sequências abaixo deste nível. |

Legenda das cores, seguindo a convenção do C4: azul escuro para pessoas, azul para o sistema e seus containers, azul claro para componentes, cinza para sistemas externos. **Borda ou linha tracejada** indica elemento ou relação **ainda não confirmada** (opcional ou a confirmar).

## 2. Direcionadores arquiteturais

Os requisitos abaixo são os que mais influenciam a estrutura. Cada decisão da seção 6 aponta para eles.

| Direcionador | Requisitos | Efeito na arquitetura |
| --- | --- | --- |
| Autorização sempre no servidor | RN-FB01, RN-FB09, RN-FB18, RN-FB19; RNF-FB06 | A API é a única porta para os dados. Cada operação verifica organização, perfil, vínculo de gestão, participação e autonomia, inclusive no acesso por link direto. |
| Separação entre organizações | RN-FB01; RNF-FB06 | Todo registro pertence a uma organização, e nenhuma consulta cruza organizações. |
| Sigilo das respostas do 360° | RN-FB05, RN-FB07, RN-FB08; RNF-FB06, RNF-FB09 | A resposta individual só é visível a quem a enviou. A síntese usa apenas valores agregados e é bloqueada quando pode expor a autoria. |
| Versões fixas e registros preservados | RN-FB10, RN-FB12, RN-FB13; RNF-FB08 | Abrir um ciclo ou preparar uma conversa fixa a versão das perguntas. Correções viram complementos ligados ao original. |
| Envios sem duplicata nem publicação parcial | RN-FB06; RNF-FB05 | Envio de resposta, encerramento do ciclo e liberação da síntese acontecem em transações do banco. |
| Rastreabilidade das decisões administrativas | RNF-FB06 | Mudanças de permissão, decisões de aprovação e publicações geram eventos de auditoria, sem o conteúdo das respostas. |
| Testes de regras sensíveis | RNF-FB07 | Autorização, cálculo da síntese, limites de privacidade e encerramento de ações ficam em componentes que podem ser testados sem dados reais. |
| Interface acessível no navegador | RNF-FB03, RNF-FB04 | Uma única aplicação web para Chrome e Firefox, operável por teclado. |
| Desempenho e recuperação | RNF-FB02, RNF-FB05 | Até 2 s no percentil 95 com 20 usuários simultâneos; restauração demonstrada a partir de uma cópia de segurança. |

## 3. Nível 1 — Contexto do sistema

Fonte editável: [c4-1-contexto.mmd](c4-1-contexto.mmd).

```mermaid
flowchart TB
    RESP["<b>Responsável pela organização</b><br/>[Pessoa]<br/><br/>Administra contas, cargos e vínculos<br/>de gestão; define a autonomia dos<br/>gestores; conduz o 360° e libera<br/>as sínteses"]
    GESTOR["<b>Gestor</b><br/>[Pessoa]<br/><br/>Agenda, prepara e registra feedback<br/>direto e planos de ação dos liderados<br/>diretos, com autonomia ou aprovação"]
    COLAB["<b>Colaborador</b><br/>[Pessoa]<br/><br/>Consulta os feedbacks em que participou,<br/>acrescenta fatos e autoavaliação e<br/>informa o progresso das suas ações"]

    SIS["<b>Aplicação web de feedback</b><br/>[Sistema de software]<br/><br/>Registra o feedback direto informal e formal,<br/>conduz a coleta do 360° e acompanha os<br/>planos de ação, separando os dados<br/>de cada organização"]

    EMAIL["<b>Serviço de e-mail</b><br/>[Sistema externo]<br/><br/>Recuperação de acesso; convites<br/>e lembretes a confirmar"]
    IDP["<b>Provedor de identidade</b><br/>[Sistema externo — opcional]<br/><br/>Autenticação, se não for<br/>feita pelo próprio sistema"]

    RESP -- "Administra a organização, conduz<br/>o 360° e consulta o histórico<br/>[HTTPS]" --> SIS
    GESTOR -- "Registra feedback direto e planos;<br/>responde ao 360° quando convidado<br/>[HTTPS]" --> SIS
    COLAB -- "Consulta seus feedbacks, registra<br/>progresso; responde ao 360°<br/>[HTTPS]" --> SIS

    SIS -- "Envia recuperação de acesso<br/>[SMTP/API]" --> EMAIL
    SIS -. "Envia convites e lembretes<br/>(a confirmar)" .-> EMAIL
    SIS -. "Delega autenticação<br/>[OIDC]" .-> IDP

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef optional fill:#999999,stroke:#6b6b6b,color:#ffffff,stroke-dasharray:5 5
    class RESP,GESTOR,COLAB person
    class SIS system
    class EMAIL external
    class IDP optional
```

| Elemento | Tipo | Responsabilidade | Rastreabilidade | Situação |
| --- | --- | --- | --- | --- |
| Responsável pela organização | Pessoa | Administra contas, cargos, vínculos de gestão e perguntas padrão. Define a autonomia dos gestores, decide solicitações, conduz o 360° e consulta o histórico da organização. | RF-FB01, RF-FB05, RF-FB07, RF-FB08, RF-FB12, RF-FB13, RF-FB17, RF-FB18 | Proposto |
| Gestor | Pessoa | Cria, agenda e registra feedback direto e planos para seus liderados diretos, com autonomia ou aprovação. Pode ser liderado de outro gestor. | RF-FB02 a RF-FB04, RF-FB16, RF-FB17; RN-FB18, RN-FB19 | Proposto |
| Colaborador | Pessoa | Consulta os feedbacks em que participou, acrescenta fatos e autoavaliação e informa o progresso das ações atribuídas. | RF-FB03, RF-FB09, RF-FB11 | Proposto |
| Aplicação web de feedback | Sistema | Objeto desta especificação. Qualquer perfil responde ao 360° quando convidado. | Visão reformulada, seções 2 e 5 | Proposto |
| Serviço de e-mail | Externo | Recuperação de acesso. Convites e lembretes ainda sem requisito. | RF-FB01; lacuna A01 | Recuperação proposta; convites a confirmar |
| Provedor de identidade | Externo | Alternativa à autenticação própria. | Lacuna A02 | Opcional |

A integração com sistemas de RH, presente na versão 0.1, saiu do diagrama porque não consta nos requisitos reformulados (lacuna A03).

## 4. Nível 2 — Containers

Fonte editável: [c4-2-containers.mmd](c4-2-containers.mmd).

```mermaid
flowchart TB
    USERS["<b>Responsável, Gestor e Colaborador</b><br/>[Pessoas]<br/><br/>Usam o sistema pelo navegador<br/>(Chrome ou Firefox)"]

    subgraph SIS["Aplicação web de feedback"]
        direction TB
        WEB["<b>Aplicação web</b><br/>[Container: interface no navegador<br/>— tecnologia a definir]<br/><br/>Telas em português, operáveis por teclado,<br/>com foco visível e erros que indicam<br/>o que corrigir sem perder o preenchido"]
        API["<b>API da aplicação</b><br/>[Container: servidor de aplicação<br/>— tecnologia a definir]<br/><br/>Regras de negócio; autorização no servidor<br/>por organização, perfil, vínculo de gestão<br/>e participação; transações; síntese do 360°"]
        DB[("<b>Banco de dados</b><br/>[Container: banco relacional]<br/><br/>Organizações, contas, feedbacks, ciclos 360°,<br/>respostas, sínteses, planos e auditoria;<br/>correções sem sobrescrever o original")]
        LOG["<b>Logs técnicos</b><br/>[Container: armazenamento de logs]<br/><br/>Erros e operação, sem conteúdo<br/>de feedbacks nem de respostas"]
    end

    BKP[("<b>Backup</b><br/>[Armazenamento externo separado]<br/><br/>Cópia periódica com<br/>restauração testada")]
    EMAIL["<b>Serviço de e-mail</b><br/>[Sistema externo]"]
    IDP["<b>Provedor de identidade</b><br/>[Sistema externo — opcional]"]

    USERS -- "Acessa<br/>[HTTPS]" --> WEB
    WEB -- "Chama operações<br/>[JSON/HTTPS]" --> API
    API -- "Lê e grava em transação<br/>[SQL]" --> DB
    API -- "Registra eventos técnicos" --> LOG
    DB -- "Cópia periódica" --> BKP
    API -- "Envia recuperação de acesso" --> EMAIL
    API -. "Valida identidade [OIDC]" .-> IDP

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef optional fill:#999999,stroke:#6b6b6b,color:#ffffff,stroke-dasharray:5 5
    classDef infra fill:#999999,stroke:#6b6b6b,color:#ffffff
    class USERS person
    class WEB,API,DB,LOG container
    class EMAIL external
    class IDP optional
    class BKP infra
    style SIS fill:none,stroke:#0b4884,stroke-width:2px,stroke-dasharray:8 4,color:#0b4884
```

| Container | Responsabilidade | Não faz | Rastreabilidade |
| --- | --- | --- | --- |
| Aplicação web | Apresenta as telas; informa quem verá cada registro; indica o campo e o que corrigir quando há erro. | Não decide permissões nem calcula a síntese. | RNF-FB03, RNF-FB04 |
| API da aplicação | Executa todas as regras de negócio e verifica a autorização em cada requisição. | Não guarda estado de sessão que impeça mais de uma instância (proposta). | RF-FB01 a RF-FB18; RN-FB01 a RN-FB20; RNF-FB05, RNF-FB06 |
| Banco de dados | Persiste os dados de cada organização e os eventos de auditoria. Desativa contas e cancela ciclos e agendamentos em vez de excluí-los. | Não é acessado diretamente pela aplicação web nem por usuários. | RN-FB06, RN-FB10, RN-FB20; RNF-FB05 |
| Logs técnicos | Guarda erros e métricas de operação. | Não registra o conteúdo de feedbacks, respostas, exemplos nem comentários. | RNF-FB06 |
| Backup | Cópia periódica em local separado, com restauração do histórico, das respostas e dos planos testada. | Não é réplica em tempo real. | RNF-FB05; lacuna A05 |

## 5. Nível 3 — Componentes da API

Fonte editável: [c4-3-componentes-api.mmd](c4-3-componentes-api.mmd).

```mermaid
flowchart TB
    WEB["<b>Aplicação web</b><br/>[Container]"]

    subgraph API["API da aplicação"]
        direction TB
        AUTH["<b>Autenticação</b><br/>[Componente]<br/><br/>Entrar, sair, recuperar acesso;<br/>só contas ativas<br/><i>RF-FB01 · RNF-FB06</i>"]
        POL["<b>Política de acesso</b><br/>[Componente transversal]<br/><br/>Organização, perfil, vínculo de gestão,<br/>participação e sigilo do 360°<br/><i>RN-FB01, RN-FB05, RN-FB09 · RNF-FB06</i>"]

        subgraph NEG["Componentes de negócio"]
        direction LR
        ORG["<b>Organização</b><br/>[Componente]<br/><br/>Contas, perfis, cargos<br/>e hierarquia de gestão<br/><i>RF-FB01 · RN-FB18</i>"]
        AUT["<b>Autonomia e aprovações</b><br/>[Componente]<br/><br/>Autonomia dos gestores,<br/>solicitações e decisões<br/><i>RF-FB17 · RN-FB19</i>"]
        ROT["<b>Roteiros e questionários</b><br/>[Componente]<br/><br/>Perguntas padrão por cargo e<br/>modelos de questionário 360°<br/><i>RF-FB12, RF-FB13 · RN-FB12, RN-FB13</i>"]
        DIR["<b>Feedback direto</b><br/>[Componente]<br/><br/>Agenda, preparação formal, registro<br/>informal e formal, correções<br/><i>RF-FB02–RF-FB04, RF-FB16 · RN-FB02, RN-FB03, RN-FB10</i>"]
        CIC["<b>Ciclos 360°</b><br/>[Componente]<br/><br/>Prepara, abre (fixa a versão), convida,<br/>mostra pendências, encerra e cancela<br/><i>RF-FB05, RF-FB06, RF-FB14 · RN-FB04–RN-FB06</i>"]
        RES["<b>Respostas 360°</b><br/>[Componente]<br/><br/>Envio único por participante;<br/>resposta visível só ao autor<br/><i>RF-FB06 · RN-FB05, RN-FB06, RN-FB14</i>"]
        SIN["<b>Síntese e devolutiva</b><br/>[Componente]<br/><br/>Médias válidas, mínimo de três notas,<br/>destaques, revisão, liberação e devolutiva<br/><i>RF-FB07, RF-FB08, RF-FB15 · RN-FB07, RN-FB08, RN-FB15–RN-FB17</i>"]
        PLA["<b>Planos de ação</b><br/>[Componente]<br/><br/>Ações, pendências, progresso,<br/>verificação e encerramento<br/><i>RF-FB10, RF-FB11 · RN-FB11</i>"]
        HIS["<b>Histórico</b><br/>[Componente]<br/><br/>Consulta autorizada por pessoa,<br/>modalidade e período<br/><i>RF-FB09, RF-FB18</i>"]
        end
        AUD["<b>Auditoria</b><br/>[Componente transversal]<br/><br/>Permissões, aprovações e publicações,<br/>sem expor respostas nem autores<br/><i>RNF-FB06</i>"]
    end

    DB[("<b>Banco de dados</b><br/>[Container]")]

    WEB -- "[JSON/HTTPS]" --> AUTH
    AUTH -- "Encaminha requisições<br/>de contas ativas" --> NEG
    NEG -- "Consulta permissões<br/>em cada operação" --> POL
    POL -. "Lê vínculos e autonomia" .-> ORG & AUT
    DIR -- "Sugere perguntas do cargo" --> ROT
    CIC -- "Fixa a versão do questionário" --> ROT
    SIN -- "Lê só notas agregadas" --> RES
    DIR & SIN -- "Vincula plano" --> PLA
    NEG -- "Registra permissões, aprovações<br/>e publicações" --> AUD
    API -- "[SQL]" --> DB

    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef cross fill:#c5dff8,stroke:#5d82a8,color:#000000
    class WEB,DB container
    class AUTH,ORG,AUT,ROT,DIR,CIC,RES,SIN,PLA,HIS component
    class POL,AUD cross
    style NEG fill:none,stroke:#5d82a8,stroke-dasharray:4 4,color:#2e6295
    style API fill:none,stroke:#2e6295,stroke-width:2px,stroke-dasharray:8 4,color:#2e6295
```

Cada componente de negócio agrupa os requisitos que mexem nos mesmos dados. Assim, cada conjunto de dados tem um único dono que o altera. As entidades correspondentes estão no [MER](../dominio/modelo-entidade-relacionamento.md#5-entidades-e-responsabilidades).

| Componente | Requisitos | Dados que altera |
| --- | --- | --- |
| Autenticação | RF-FB01; RNF-FB06 | Credenciais e sessões |
| Organização | RF-FB01; RN-FB01, RN-FB18 | Organizações, contas, perfis, cargos e vínculos de gestão |
| Autonomia e aprovações | RF-FB17; RN-FB19 | Autonomia de cada gestor, solicitações e decisões |
| Roteiros e questionários | RF-FB12, RF-FB13; RN-FB12, RN-FB13 | Perguntas padrão por cargo, modelos de questionário e competências |
| Feedback direto | RF-FB02 a RF-FB04, RF-FB09, RF-FB16; RN-FB02, RN-FB03, RN-FB10, RN-FB20 | Agendamentos, preparações, registros informais e formais, evidências, correções e complementos |
| Ciclos 360° | RF-FB05, RF-FB06, RF-FB14; RN-FB04 a RN-FB06, RN-FB13 | Ciclos, participantes por perspectiva, versão fixa do questionário, escala, modo de comparação e prazo |
| Respostas 360° | RF-FB06; RN-FB05, RN-FB06, RN-FB14 | Respostas individuais, autoavaliação e exemplos |
| Síntese e devolutiva | RF-FB07, RF-FB08, RF-FB15; RN-FB07, RN-FB08, RN-FB15 a RN-FB17; RNF-FB09 | Sínteses e suas versões, destaques, liberação e devolutiva |
| Planos de ação | RF-FB10, RF-FB11; RN-FB09, RN-FB11 | Planos, ações, progresso, evidências e verificações |
| Histórico | RF-FB09, RF-FB18 | Nenhum (somente leitura dos registros autorizados) |
| Política de acesso | RN-FB01, RN-FB05, RN-FB09, RN-FB18, RN-FB19; RNF-FB06 | Nenhum (só decide) |
| Auditoria | RNF-FB06 | Eventos de auditoria (somente inclusão) |

## 6. Decisões arquiteturais propostas

Registradas no formato curto de *Architecture Decision Record*. Todas estão **propostas** até a revisão da equipe.

| ID | Decisão | Motivo | Alternativa descartada | Requisitos |
| --- | --- | --- | --- | --- |
| AD01 | Um único servidor de aplicação dividido em componentes (monólito modular). | Envio, encerramento e liberação dependem uns dos outros e precisam de transações únicas; o volume previsto é pequeno. | Microsserviços: exigiriam transações distribuídas sem ganho para 20 usuários simultâneos. | RNF-FB02, RNF-FB05 |
| AD02 | Toda decisão de acesso fica na API, centralizada na Política de acesso. | Uma regra duplicada na interface pode vazar registros; um ponto único facilita os testes. | Esconder dados apenas na interface. | RNF-FB06, RNF-FB07 |
| AD03 | Eventos de auditoria são gravados no mesmo banco e na mesma transação da operação. | Não existe operação sem evento nem evento sem operação. | Auditoria só em arquivo de log. | RNF-FB06 |
| AD04 | Logs técnicos ficam separados dos dados de negócio e nunca recebem conteúdo de feedbacks ou respostas. | Logs costumam ter acesso mais amplo e retenção diferente. | Registrar o corpo das requisições para depuração. | RNF-FB06 |
| AD05 | Diagramas sem tecnologias definidas. | A tecnologia ainda está em aberto; escolher agora seria decisão sem fonte. | Fixar uma pilha só para preencher o diagrama. | — |
| AD06 | As respostas individuais do 360° ficam em um componente próprio. A Síntese lê apenas valores agregados, e nenhuma consulta de outra pessoa retorna uma resposta individual. | A resposta é privada até para o responsável (RN-FB05). Isolar o acesso reduz o risco de vazamento por uma consulta nova. | Guardar as respostas junto do ciclo e confiar só em filtros nas consultas. | RN-FB05, RN-FB07, RN-FB08; RNF-FB06, RNF-FB09 |
| AD07 | Todo registro guarda a organização a que pertence, e a Política de acesso a verifica em cada operação. | Os dados de organizações diferentes não podem se misturar (RN-FB01). Um banco compartilhado é suficiente para o volume previsto. | Um banco por organização: mais caro de operar, sem exigência nos requisitos. | RN-FB01; RNF-FB06 |
| AD08 | Abrir um ciclo 360° ou preparar uma conversa formal copia as perguntas em uso; os modelos continuam editáveis. | Alterações no catálogo valem só para novas preparações e novos ciclos. | Referenciar o modelo vivo e controlar versões por data. | RN-FB12, RN-FB13; RNF-FB08 |

## 7. Lacunas e pontos a confirmar

| ID | Ponto | Encaminhamento |
| --- | --- | --- |
| A01 | O RF-FB01 pede recuperação de acesso, o que exige um canal como o e-mail. Nenhum requisito pede convite ou lembrete por e-mail para o 360° ou para ações vencidas; o RF-FB11 só pede mostrar as pendências na aplicação. | Confirmar com o stakeholder. Se confirmado, criar o requisito e marcar a relação como proposta. |
| A02 | Autenticação própria ou provedor de identidade externo. O segundo fator, exigido na primeira etapa, não consta nos requisitos reformulados. | Decidir junto com a tecnologia. |
| A03 | Integração com sistemas de RH. | Fora dos requisitos reformulados; removida dos diagramas. |
| A04 | Como guardar o vínculo entre a resposta do 360° e seu autor. Ele é necessário para impedir um segundo envio e para o autor consultar a própria resposta, mas não pode ser exposto a outros perfis. | Detalhar no modelo de dados (AD06). |
| A05 | O RNF-FB05 pede restauração demonstrada, sem meta de perda máxima nem de tempo de restauração. As metas de 24 h e 4 h da primeira etapa deixaram de constar. | Confirmar se as metas continuam. |
| A06 | O MER, o modelo de projeto, os casos de uso e a [matriz de rastreabilidade](../../rastreabilidade/matriz-rastreabilidade.md) seguiam a primeira etapa. | Resolvida: os artefatos foram refeitos a partir dos requisitos atuais. A versão anterior está em [primeira-etapa/](../../../primeira-etapa/docs/modelos/arquitetura/README.md). |
| A07 | A RN-FB01 diz que a organização indica um responsável inicial, mas nenhum requisito descreve quem cadastra a organização no sistema. | Confirmar se o cadastro é feito fora da aplicação ou por um perfil administrativo. |

## 8. Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [c4-1-contexto.mmd](c4-1-contexto.mmd) | Nível 1 — contexto |
| [c4-2-containers.mmd](c4-2-containers.mmd) | Nível 2 — containers |
| [c4-3-componentes-api.mmd](c4-3-componentes-api.mmd) | Nível 3 — componentes da API |

O GitHub desenha os diagramas Mermaid deste README direto na página. Ao alterar um `.mmd`, copie o mesmo conteúdo para o bloco correspondente deste README. Para gerar as imagens, a partir desta pasta:

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i c4-1-contexto.mmd -o exportacoes/c4-1-contexto.png -b white -s 2
npx -p @mermaid-js/mermaid-cli mmdc -i c4-2-containers.mmd -o exportacoes/c4-2-containers.png -b white -s 2
npx -p @mermaid-js/mermaid-cli mmdc -i c4-3-componentes-api.mmd -o exportacoes/c4-3-componentes-api.png -b white -s 2
```
