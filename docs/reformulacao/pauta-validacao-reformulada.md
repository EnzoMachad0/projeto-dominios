# Pauta de validação da reformulação

Atende à issue #25 e à [seção 4 da especificação reformulada](especificacao-requisitos-reformulada.md#4-validação), que pede registrar a versão do requisito avaliado, a evidência e a decisão do stakeholder. A [pauta da primeira etapa](../validacao/pauta-validacao-stakeholder.md) permanece como foi entregue e não se aplica aos requisitos reformulados.

Nenhum requisito reformulado está validado. A situação "Validado" usada na primeira etapa não vale para esta versão.

## Objetivo

Confirmar com o stakeholder os requisitos reformulados e decidir as questões em aberto dos casos de uso, do processo e dos modelos. Duração sugerida: 60 minutos, ou duas sessões de 30 minutos (feedback direto; 360° e planos).

## Antes da reunião

- Enviar com antecedência a [visão reformulada](visao-reformulada.md), os diagramas do [processo em BPMN](../modelos/processo/reformulado/README.md) e os [casos de uso CU-FB01 a CU-FB06](../casos-de-uso/reformulados/README.md).
- Anotar a versão avaliada: o identificador do commit da [lista geral](lista-geral-reformulada.md) e da [especificação](especificacao-requisitos-reformulada.md) usadas na reunião. Hoje, a lista geral está no commit `df6aae0`.
- Definir quem conduz e quem registra. O registrador anota as respostas com as palavras do stakeholder.
- Avisar que o [protótipo](../prototipos/README.md#4-correspondência-com-os-requisitos-reformulados) é da primeira etapa e não mostra o feedback direto, o plano de ação nem a síntese revisada. Usar os casos de uso como evidência desses fluxos.
- Pedir autorização para gravar, se houver gravação.

## Roteiro

| # | Tema | Tempo | O que perguntar | Itens afetados | Evidência a apresentar |
| --- | --- | --- | --- | --- | --- |
| 1 | Abertura | 3 min | Objetivo da reunião e forma de registro | — | — |
| 2 | Perfis e organização | 6 min | Os três perfis bastam? Uma conta pode ter mais de um perfil? Quem cadastra a organização e o responsável inicial? | RF-FB01 · RN-FB01, RN-FB18 · A07 | Seção 4 da lista geral · CU-FB08 |
| 3 | Autonomia do gestor | 7 min | A autonomia ou a aprovação valem também para o informal que o gestor dá ao liderado? O responsável inicia o formal sem aprovação? O colaborador nunca registra feedback? | RF-FB02, RF-FB17 · RN-FB19 | BPMN informal e formal · CU-FB01, CU-FB09 |
| 4 | Feedback formal | 6 min | Participantes podem editar fatos acrescentados pelo outro? As perguntas padrão por cargo atendem? | RF-FB03, RF-FB04, RF-FB12 · RN-FB03, RN-FB12 | CU-FB02 · BPMN formal |
| 5 | Participantes do 360° | 7 min | Quais grupos de relação podem ser usados, além de gestor, pares e liderados? Quem indica nomes e até quando? | RF-FB05 · RN-FB04 | CU-FB03 · BPMN 360° |
| 6 | Resposta ao 360° | 5 min | O participante pode salvar e retomar antes do envio? Pode consultar a própria resposta depois? | RF-FB06 · RN-FB05, RN-FB06 | CU-FB04 |
| 7 | Encerramento do 360° | 4 min | Além do prazo e do envio de todos, a coordenação pode encerrar antes? | RN-FB06 | Tela T14, botão "Encerrar coleta" · CU-FB13 |
| 8 | Síntese e devolutiva | 8 min | Quem são os destinatários autorizados da síntese, além da pessoa avaliada? Quem conduz a devolutiva? O mínimo de três notas válidas é adequado? | RF-FB07, RF-FB08 · RN-FB07, RN-FB08 | CU-FB05, CU-FB14 · BPMN 360° |
| 9 | Plano de ação | 5 min | Executor e verificador podem ser a mesma pessoa? Há avisos fora da aplicação para ações vencidas? | RF-FB10, RF-FB11 · RN-FB11 · A01 | CU-FB06 · BPMN do plano |
| 10 | Dados e operação | 5 min | Qual é a política de retenção dos registros? As metas de perda máxima e de tempo de restauração da primeira etapa continuam? O segundo fator de autenticação continua? | RNF-FB05, RNF-FB06 · A02, A05 | Especificação suplementar |
| 11 | Encerramento | 4 min | Ler em voz alta o que foi decidido e confirmar | — | — |

## Registro das respostas

Preencher durante a reunião. Só marcar **Validado** o que o stakeholder confirmar explicitamente.

| # | Item | Versão avaliada | Evidência apresentada | Resposta do stakeholder | Decisão | Situação |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | Perfis e organização | | | | | Validado / Não validado / Parcial |
| 3 | Autonomia do gestor | | | | | |
| 4 | Feedback formal | | | | | |
| 5 | Participantes do 360° | | | | | |
| 6 | Resposta ao 360° | | | | | |
| 7 | Encerramento do 360° | | | | | |
| 8 | Síntese e devolutiva | | | | | |
| 9 | Plano de ação | | | | | |
| 10 | Dados e operação | | | | | |

Dados da reunião: data, participantes, quem conduziu, quem registrou e se houve gravação.

## Depois da reunião

- Atualizar os requisitos afetados na [lista geral](lista-geral-reformulada.md), citando a decisão como fonte.
- Responder as questões em aberto nos casos de uso reformulados, no [BPMN](../modelos/processo/reformulado/README.md#pontos-para-a-validação) e no [modelo de dados](../modelos/dominio/reformulado/README.md#5-dúvidas-registradas).
- Atualizar a [matriz reformulada](matriz-rastreabilidade-reformulada.md) se algum requisito mudar.
