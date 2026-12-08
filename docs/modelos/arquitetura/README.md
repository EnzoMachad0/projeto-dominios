# Visão arquitetural de alto nível (modelo C4)

Autoria: Luiz Augusto Vaz. Versão 0.2 — 8 de dezembro de 2026. Situação: **proposta para validação com a equipe e o stakeholder**.

Este documento mostra como a aplicação web de feedback se organiza em alto nível e liga cada parte aos requisitos que a motivam. Ele segue a [lista geral de requisitos](../../requisitos/lista-geral.md), a [especificação](../../requisitos/especificacao-requisitos.md) e o [processo de feedback da #61](../processo/definicao-processo-feedback.md).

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
| Autorização sempre no servidor | RN01, RN09, RN18, RN19; RNF06 | A API é a única porta para os dados. Cada operação verifica organização, perfil, vínculo de gestão, e participação, inclusive no acesso por link direto. O papel de gestor é calculado pelos vínculos vigentes. |
| Separação entre organizações | RN01; RNF06 | Todo registro pertence a uma organização, e nenhuma consulta cruza organizações. |
| Sigilo das respostas do 360° | RN05, RN07, RN08; RNF06, RNF09 | A resposta individual só é visível a quem a enviou. A síntese usa apenas valores agregados e é bloqueada quando pode expor a autoria. |
| Versões fixas e registros preservados | RN10, RN12, RN13; RNF08 | Abrir um ciclo ou preparar uma conversa fixa a versão das perguntas. Correções viram complementos ligados ao original. |
| Envios sem duplicata nem publicação parcial | RN06; RNF05 | Envio de resposta, encerramento do ciclo e liberação da síntese acontecem em transações do banco. |
| Rastreabilidade das decisões administrativas | RNF06 | Mudanças de perfil e de vínculo, prorrogações, publicações e anonimizações geram eventos de auditoria, sem o conteúdo das respostas. |
| Testes de regras sensíveis | RNF07 | Autorização, cálculo da síntese, limites de privacidade e encerramento de ações ficam em componentes que podem ser testados sem dados reais. |
| Interface acessível no navegador | RNF03, RNF04 | Uma única aplicação web para Chrome e Firefox, operável por teclado. |
| Desempenho e recuperação | RNF02, RNF05 | Até 2 s no percentil 95 com 20 usuários simultâneos; restauração demonstrada a partir de uma cópia de segurança. |

## 3. Nível 1 — Contexto do sistema

Fonte editável: [c4-1-contexto.mmd](c4-1-contexto.mmd).

```mermaid
flowchart TB
    RESP["<b>Responsável pela organização</b><br/>[Pessoa]<br/><br/>Administra contas, cargos e vínculos<br/>de gestão; dá feedback direto a<br/>qualquer pessoa; conduz o 360° e<br/>libera as sínteses"]
    GESTOR["<b>Gestor</b><br/>[Pessoa, papel]<br/><br/>Agenda, prepara e registra feedback<br/>direto e planos de ação dos liderados<br/>diretos, sem aprovação"]
    COLAB["<b>Colaborador</b><br/>[Pessoa]<br/><br/>Consulta os feedbacks em que participou,<br/>acrescenta fatos e autoavaliação e<br/>informa o progresso das suas ações"]

    SIS["<b>Aplicação web de feedback</b><br/>[Sistema de software]<br/><br/>Registra o feedback direto informal e formal,<br/>conduz a coleta do 360° e acompanha os<br/>planos de ação, separando os dados<br/>de cada organização"]

    EMAIL["<b>Serviço de e-mail</b><br/>[Sistema externo]<br/><br/>Recuperação de acesso"]
    IDP["<b>Provedor de identidade</b><br/>[Sistema externo — opcional]<br/><br/>Autenticação, se não for<br/>feita pelo próprio sistema"]

    RESP -- "Administra a organização, conduz<br/>o 360° e consulta o histórico<br/>[HTTPS]" --> SIS
    GESTOR -- "Registra feedback direto e planos;<br/>responde ao 360° quando convidado<br/>[HTTPS]" --> SIS
    COLAB -- "Consulta seus feedbacks, registra<br/>progresso; responde ao 360°<br/>[HTTPS]" --> SIS

    SIS -- "Envia recuperação de acesso<br/>[SMTP/API]" --> EMAIL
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
| Responsável pela organização | Pessoa | Administra contas, cargos, vínculos de gestão e perguntas padrão. Cria feedback direto para qualquer pessoa da organização, conduz o 360°, define o prazo de retenção e consulta o histórico da organização. | RF01, RF02, RF05, RF07, RF08, RF12, RF13, RF18, RF19 | Proposto |
| Gestor | Pessoa | Papel de qualquer conta com liderados diretos, inclusive o responsável. Cria, agenda e registra feedback direto e planos para seus liderados diretos, sem aprovação, e consulta o histórico deles. Pode ser liderado de outro gestor. | RF02 a RF04, RF16; RN01.8, RN18, RN19 | Proposto |
| Colaborador | Pessoa | Consulta os feedbacks em que participou, acrescenta fatos e autoavaliação e informa o progresso das ações atribuídas. | RF03, RF09, RF11 | Proposto |
| Aplicação web de feedback | Sistema | Objeto desta especificação. Qualquer perfil responde ao 360° quando convidado. | [Visão](../../visao.md), seções 2 e 5 | Proposto |
| Serviço de e-mail | Externo | Recuperação de acesso. Convites e lembretes ficam só na aplicação (RN22.1). | RF01 · RN22 | Proposto |
| Provedor de identidade | Externo | Alternativa à autenticação própria. | Lacuna A02 | Opcional |

A integração com sistemas de RH não aparece no diagrama porque nenhum requisito a pede (lacuna A03).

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
        JOB["<b>Tarefas agendadas</b><br/>[Container: processo em segundo plano<br/>— tecnologia a definir]<br/><br/>Encerra ciclos com prazo vencido e<br/>anonimiza registros com retenção vencida"]
        LOG["<b>Logs técnicos</b><br/>[Container: armazenamento de logs]<br/><br/>Erros e operação, sem conteúdo<br/>de feedbacks nem de respostas"]
    end

    BKP[("<b>Backup</b><br/>[Armazenamento externo separado]<br/><br/>Cópia periódica com<br/>restauração testada")]
    EMAIL["<b>Serviço de e-mail</b><br/>[Sistema externo]"]
    IDP["<b>Provedor de identidade</b><br/>[Sistema externo — opcional]"]

    USERS -- "Acessa<br/>[HTTPS]" --> WEB
    WEB -- "Chama operações<br/>[JSON/HTTPS]" --> API
    API -- "Lê e grava em transação<br/>[SQL]" --> DB
    API -- "Registra eventos técnicos" --> LOG
    JOB -- "Executa os mesmos serviços de domínio<br/>em transação [SQL]" --> DB
    DB -- "Cópia periódica" --> BKP
    API -- "Envia recuperação de acesso" --> EMAIL
    API -. "Valida identidade [OIDC]" .-> IDP

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef optional fill:#999999,stroke:#6b6b6b,color:#ffffff,stroke-dasharray:5 5
    classDef infra fill:#999999,stroke:#6b6b6b,color:#ffffff
    class USERS person
    class WEB,API,DB,LOG,JOB container
    class EMAIL external
    class IDP optional
    class BKP infra
    style SIS fill:none,stroke:#0b4884,stroke-width:2px,stroke-dasharray:8 4,color:#0b4884
```

| Container | Responsabilidade | Não faz | Rastreabilidade |
| --- | --- | --- | --- |
| Aplicação web | Apresenta as telas; informa quem verá cada registro; indica o campo e o que corrigir quando há erro. | Não decide permissões nem calcula a síntese. | RNF03, RNF04 |
| API da aplicação | Executa todas as regras de negócio e verifica a autorização em cada requisição. | Não guarda estado de sessão que impeça mais de uma instância (proposta). | RF01 a RF19; RN01 a RN22; RNF05, RNF06 |
| Banco de dados | Persiste os dados de cada organização e os eventos de auditoria. Desativa contas e cancela ciclos e agendamentos em vez de excluí-los. | Não é acessado diretamente pela aplicação web nem por usuários. | RN06, RN10, RN20; RNF05 |
| Tarefas agendadas | Encerra os ciclos cujo prazo venceu e anonimiza os registros cujo prazo de retenção venceu, usando os mesmos serviços de domínio da API. | Não atende usuários nem decide permissões. | RN06, RN21; RF19.7; AD09 |
| Logs técnicos | Guarda erros e métricas de operação. | Não registra o conteúdo de feedbacks, respostas, exemplos nem comentários. | RNF06 |
| Backup | Cópia periódica em local separado, com restauração do histórico, das respostas e dos planos testada. Depois de uma restauração, a anonimização é reexecutada antes de liberar o acesso (AD10). | Não é réplica em tempo real. | RNF05, RN21; lacuna A05 |

## 5. Nível 3 — Componentes da API

Fonte editável: [c4-3-componentes-api.mmd](c4-3-componentes-api.mmd).

```mermaid
flowchart TB
    WEB["<b>Aplicação web</b><br/>[Container]"]

    subgraph API["API da aplicação"]
        direction TB
        AUTH["<b>Autenticação</b><br/>[Componente]<br/><br/>Entrar, sair, recuperar acesso;<br/>só contas ativas<br/><i>RF01 · RNF06</i>"]
        POL["<b>Política de acesso</b><br/>[Componente transversal]<br/><br/>Organização, perfil, vínculo de gestão,<br/>participação e sigilo do 360°<br/><i>RN01, RN05, RN09 · RNF06</i>"]

        subgraph NEG["Componentes de negócio"]
        direction LR
        ORG["<b>Organização</b><br/>[Componente]<br/><br/>Contas, perfis, cargos<br/>e hierarquia de gestão<br/><i>RF01 · RN18</i>"]
        PRI["<b>Privacidade</b><br/>[Componente]<br/><br/>Aviso, consulta e exportação dos<br/>próprios dados, retenção e anonimização<br/><i>RF19 · RN21</i>"]
        ROT["<b>Roteiros e questionários</b><br/>[Componente]<br/><br/>Perguntas padrão por cargo e<br/>modelos de questionário 360°<br/><i>RF12, RF13 · RN12, RN13</i>"]
        DIR["<b>Feedback direto</b><br/>[Componente]<br/><br/>Agenda, preparação formal, registro<br/>informal e formal, correções<br/><i>RF02–RF04, RF09, RF16 · RN02, RN03, RN10, RN20</i>"]
        CIC["<b>Ciclos 360°</b><br/>[Componente]<br/><br/>Prepara, abre (fixa a versão), convida,<br/>mostra pendências, prorroga,<br/>encerra e cancela<br/><i>RF05, RF06, RF14 · RN04–RN06</i>"]
        RES["<b>Respostas 360°</b><br/>[Componente]<br/><br/>Envio único por participante;<br/>resposta visível só ao autor<br/><i>RF06 · RN05, RN06, RN14</i>"]
        SIN["<b>Síntese e devolutiva</b><br/>[Componente]<br/><br/>Médias válidas, mínimo de três notas,<br/>destaques, revisão, liberação e devolutiva<br/><i>RF07, RF08, RF15 · RN07, RN08, RN15–RN17</i>"]
        PLA["<b>Planos de ação</b><br/>[Componente]<br/><br/>Ações, pendências, progresso,<br/>verificação e encerramento<br/><i>RF10, RF11 · RN09, RN11</i>"]
        HIS["<b>Histórico</b><br/>[Componente]<br/><br/>Consulta autorizada por pessoa,<br/>modalidade e período<br/><i>RF09, RF18</i>"]
        end
        AUD["<b>Auditoria</b><br/>[Componente transversal]<br/><br/>Perfis, vínculos, prorrogações,<br/>publicações e anonimizações,<br/>sem expor respostas nem autores<br/><i>RNF06</i>"]
    end

    DB[("<b>Banco de dados</b><br/>[Container]")]

    WEB -- "[JSON/HTTPS]" --> AUTH
    AUTH -- "Encaminha requisições<br/>de contas ativas" --> NEG
    NEG -- "Consulta permissões<br/>em cada operação" --> POL
    POL -. "Lê perfis e vínculos" .-> ORG
    DIR -- "Sugere perguntas do cargo" --> ROT
    CIC -- "Fixa a versão do questionário" --> ROT
    SIN -- "Lê só notas agregadas" --> RES
    DIR & SIN -- "Vincula plano" --> PLA
    NEG -- "Registra perfis, vínculos,<br/>prorrogações e publicações" --> AUD
    API -- "[SQL]" --> DB

    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef cross fill:#c5dff8,stroke:#5d82a8,color:#000000
    class WEB,DB container
    class AUTH,ORG,PRI,ROT,DIR,CIC,RES,SIN,PLA,HIS component
    class POL,AUD cross
    style NEG fill:none,stroke:#5d82a8,stroke-dasharray:4 4,color:#2e6295
    style API fill:none,stroke:#2e6295,stroke-width:2px,stroke-dasharray:8 4,color:#2e6295
```

Cada componente de negócio agrupa os requisitos que mexem nos mesmos dados. Assim, cada conjunto de dados tem um único dono que o altera. As entidades correspondentes estão no [MER](../dominio/modelo-entidade-relacionamento.md#5-entidades-e-responsabilidades).

| Componente | Requisitos | Dados que altera |
| --- | --- | --- |
| Autenticação | RF01; RNF06 | Credenciais e sessões |
| Organização | RF01; RN01, RN18 | Organizações, contas, perfis, cargos e vínculos de gestão |
| Privacidade | RF19; RN21 | Prazo de retenção, aviso de privacidade visto, exportações e anonimização dos registros vencidos |
| Roteiros e questionários | RF12, RF13; RN12, RN13 | Perguntas padrão por cargo, modelos de questionário e competências |
| Feedback direto | RF02 a RF04, RF09, RF16; RN02, RN03, RN10, RN20 | Agendamentos, preparações, registros informais e formais, evidências, correções e complementos |
| Ciclos 360° | RF05, RF06, RF14; RN04 a RN06, RN13 | Ciclos, participantes por perspectiva, versão fixa do questionário, escala, modo de comparação e prazo |
| Respostas 360° | RF06; RN05, RN06, RN14 | Respostas individuais, autoavaliação e exemplos |
| Síntese e devolutiva | RF07, RF08, RF15; RN07, RN08, RN15 a RN17; RNF09 | Sínteses e suas versões, destaques, liberação e devolutiva |
| Planos de ação | RF10, RF11; RN09, RN11 | Planos, ações, progresso, evidências e verificações |
| Histórico | RF09, RF18 | Nenhum (somente leitura dos registros autorizados) |
| Política de acesso | RN01, RN05, RN09, RN18, RN19; RNF06 | Nenhum (só decide) |
| Auditoria | RNF06 | Eventos de auditoria (somente inclusão) |

## 6. Decisões arquiteturais propostas

Registradas no formato curto de *Architecture Decision Record*. Todas estão **propostas** até a revisão da equipe.

| ID | Decisão | Motivo | Alternativa descartada | Requisitos |
| --- | --- | --- | --- | --- |
| AD01 | Um único servidor de aplicação dividido em componentes (monólito modular). | Envio, encerramento e liberação dependem uns dos outros e precisam de transações únicas; o volume previsto é pequeno. | Microsserviços: exigiriam transações distribuídas sem ganho para 20 usuários simultâneos. | RNF02, RNF05 |
| AD02 | Toda decisão de acesso fica na API, centralizada na Política de acesso. | Uma regra duplicada na interface pode vazar registros; um ponto único facilita os testes. | Esconder dados apenas na interface. | RNF06, RNF07 |
| AD03 | Eventos de auditoria são gravados no mesmo banco e na mesma transação da operação. | Não existe operação sem evento nem evento sem operação. | Auditoria só em arquivo de log. | RNF06 |
| AD04 | Logs técnicos ficam separados dos dados de negócio e nunca recebem conteúdo de feedbacks ou respostas. | Logs costumam ter acesso mais amplo e retenção diferente. | Registrar o corpo das requisições para depuração. | RNF06 |
| AD05 | Diagramas sem tecnologias definidas. | A tecnologia ainda está em aberto; escolher agora seria decisão sem fonte. | Fixar uma pilha só para preencher o diagrama. | — |
| AD06 | As respostas individuais do 360° ficam em um componente próprio. A Síntese lê apenas valores agregados, e nenhuma consulta de outra pessoa retorna uma resposta individual. | A resposta é privada até para o responsável (RN05). Isolar o acesso reduz o risco de vazamento por uma consulta nova. | Guardar as respostas junto do ciclo e confiar só em filtros nas consultas. | RN05, RN07, RN08; RNF06, RNF09 |
| AD07 | Todo registro guarda a organização a que pertence, e a Política de acesso a verifica em cada operação. | Os dados de organizações diferentes não podem se misturar (RN01). Um banco compartilhado é suficiente para o volume previsto. | Um banco por organização: mais caro de operar, sem exigência nos requisitos. | RN01; RNF06 |
| AD08 | Abrir um ciclo 360° ou preparar uma conversa formal copia as perguntas em uso; os modelos continuam editáveis. | Alterações no catálogo valem só para novas preparações e novos ciclos. | Referenciar o modelo vivo e controlar versões por data. | RN12, RN13; RNF08 |
| AD09 | O encerramento por prazo e a anonimização rodam num processo de tarefas agendadas, com o mesmo código de domínio da API e o mesmo banco. A API também recusa envios depois de `encerra_em`, mesmo que a tarefa atrase. | Nenhum usuário dispara essas operações, e as regras não podem ficar duplicadas. | Encerrar o ciclo só quando alguém o acessar: não resolve a anonimização e deixa a síntese pendente. | RN06, RN21; RF19.7 |
| AD10 | Na anonimização, as referências a contas do registro passam para contas substitutas anônimas, uma por pessoa e por registro, e os textos livres são trocados por um aviso de remoção. Eventos de auditoria mantêm só metadados e não são anonimizados. Depois de restaurar um backup, a anonimização é reexecutada. | Preserva as chaves estrangeiras e os agregados sem permitir ligar dois registros anonimizados à mesma pessoa. Textos livres podem citar nomes. | Trocar as chaves por códigos soltos: quebraria a integridade e obrigaria a tornar opcionais dezenas de colunas. | RF19.7; RN21.3, RN21.4; RNF06.7 |
| AD11 | A autenticação é própria, com senha guardada só como *hash* e recuperação por *token* de uso único enviado por e-mail. O provedor de identidade fica como alternativa futura. | Atende ao RF01 sem depender de sistema externo. | Exigir provedor externo: depende de cada organização ter um. | RF01; RNF06 |
| AD12 | A organização e seu primeiro responsável são cadastrados na implantação, por um comando administrativo fora da aplicação web. Depois disso, o responsável cadastra as demais contas (CU-09). | Nenhum requisito pede autosserviço de cadastro, e um perfil acima das organizações ampliaria o risco de acesso cruzado. | Perfil de administrador da plataforma dentro da aplicação. | RN01; RNF06 |

## 7. Lacunas e pontos a confirmar

| ID | Ponto | Encaminhamento |
| --- | --- | --- |
| A01 | O RF01 pede recuperação de acesso, o que exige um canal como o e-mail. Nenhum requisito pede convite ou lembrete por e-mail para o 360° ou para ações vencidas; o RF11 só pede mostrar as pendências na aplicação. | Resolvido pela equipe em 08/12/2026 com a RN22.1: avisos só na aplicação, e-mail só para recuperação. Confirmar no PV-05. |
| A02 | Autenticação própria ou provedor de identidade externo. Nenhum requisito pede segundo fator de autenticação (PV-07). | Proposta da equipe em 08/12/2026 (AD11): autenticação própria. O segundo fator segue no PV-07. |
| A03 | Integração com sistemas de RH. | Nenhum requisito a pede; fora dos diagramas. |
| A04 | Como guardar o vínculo entre a resposta do 360° e seu autor. Ele é necessário para impedir um segundo envio e para o autor consultar a própria resposta, mas não pode ser exposto a outros perfis. | Detalhar no modelo de dados (AD06). |
| A05 | O RNF05 pede restauração demonstrada, sem meta de perda máxima nem de tempo de restauração. | Confirmar com o stakeholder se há metas, por exemplo 24 h de perda máxima e 4 h de restauração. |
| A06 | A RN01 diz que a organização indica um responsável inicial, mas nenhum requisito descreve quem cadastra a organização no sistema. | Proposta da equipe em 08/12/2026 (AD12): cadastro na implantação, fora da aplicação. Confirmar no PV-06. |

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
