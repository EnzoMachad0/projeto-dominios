# Dicionário de dados da reformulação

Atributos das entidades do [MER reformulado](README.md#2-mer). Situação: **proposta para validação (#25)**. O [MER da primeira etapa](../modelo-entidade-relacionamento.md) permanece como foi entregue.

Convenções:

- `uuid` identifica cada registro. `datetime` é gravado em UTC e exibido no fuso da organização.
- **Obr.** indica se o atributo é obrigatório (S) ou opcional (N).
- Nenhum registro de negócio é apagado. Desativação, cancelamento e encerramento mudam a situação e mantêm o histórico (RN-FB10, RN-FB20).
- Toda tabela de negócio guarda `id_organizacao` ou herda a organização do registro pai. As consultas filtram por ela (RN-FB01, AD07).

## 1. Organização e acesso

### ORGANIZACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| nome | texto (120) | S | Único na aplicação |
| ativa | booleano | S | Organização inativa bloqueia todas as operações dos seus usuários |

### USUARIO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_organizacao | uuid | S | Organização da conta |
| id_cargo | uuid | N | Cargo da mesma organização. Seleciona as perguntas padrão do formal (RN-FB12) |
| id_gestor | uuid | N | Usuário ativo da mesma organização. A cadeia de gestores não pode voltar ao próprio usuário (RN-FB18) |
| nome | texto (120) | S | Mantido no histórico após a desativação (RN-FB10) |
| email | texto (254) | S | Único; usado para entrar e recuperar o acesso (RF-FB01) |
| perfil | enumeração | S | RESPONSAVEL, GESTOR ou COLABORADOR. A organização tem ao menos um responsável ativo (RN-FB01) |
| ativo | booleano | S | Conta inativa não entra na aplicação (RN-FB01) |

A senha e os dados de sessão ficam no serviço de autenticação e não fazem parte deste modelo.

### CARGO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_organizacao | uuid | S | Organização que define o cargo |
| nome | texto (80) | S | Único na organização |
| ativo | booleano | S | Cargo inativo não pode ser atribuído a novas contas |

### AUTONOMIA_GESTOR

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id_gestor | uuid | S | Chave primária; usuário com perfil GESTOR |
| cria_sem_aprovacao | booleano | S | Verdadeiro: o gestor registra feedback direto para liderados imediatos sem solicitação (RF-FB17, RN-FB19) |
| definida_por | uuid | S | Responsável que definiu |
| definida_em | datetime | S | Data e hora da definição |

Sem registro, o gestor depende de aprovação.

### SOLICITACAO_APROVACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_gestor | uuid | S | Gestor que solicita |
| id_destinatario | uuid | S | Liderado imediato do gestor (RN-FB18, RN-FB19) |
| modalidade | enumeração | S | INFORMAL ou FORMAL |
| situacao | enumeração | S | PENDENTE, APROVADA ou RECUSADA. Só sai de PENDENTE uma vez |
| id_decisor | uuid | N | Responsável que decidiu; obrigatório fora de PENDENTE (RN-FB19) |
| decidida_em | datetime | N | Obrigatória fora de PENDENTE |
| criada_em | datetime | S | Data e hora do pedido |

Uma solicitação aprovada autoriza um único feedback e o agendamento correspondente (RN-FB20).

### PERGUNTA_PADRAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_cargo | uuid | S | Cargo a que a pergunta se aplica (RN-FB12) |
| texto | texto (500) | S | Redação da pergunta |
| ativa | booleano | S | Pergunta inativa não é sugerida em novas preparações |

Alterar ou desativar a pergunta não muda as cópias já feitas em `PERGUNTA_CONVERSA` (RN-FB12).

### EVENTO_AUDITORIA

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_organizacao | uuid | S | Organização do evento |
| id_ator | uuid | N | Usuário que executou; nulo em operação automática, como o encerramento do ciclo no prazo |
| operacao | texto (60) | S | Por exemplo: decisão de solicitação, mudança de perfil, liberação ou bloqueio de síntese, cancelamento de ciclo, acesso negado |
| entidade | texto (60) | S | Nome da entidade afetada |
| id_entidade | uuid | S | Registro afetado |
| ocorrido_em | datetime | S | Data e hora |

O evento nunca guarda conteúdo de respostas do 360° (RN-FB05, RNF-FB06).

## 2. Feedback e planos de ação

### FEEDBACK

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_organizacao | uuid | S | Organização do registro |
| modalidade | enumeração | S | INFORMAL, FORMAL ou CICLO_360 |
| situacao | enumeração | S | EM_PREPARACAO (só no formal) ou REGISTRADO |
| id_quem_deu | uuid | N | Obrigatório no direto. Nulo no 360°, em que a origem é a perspectiva (RN-FB02) |
| id_quem_recebeu | uuid | S | Diferente de quem deu |
| id_quem_registrou | uuid | S | Responsável, ou gestor que é quem deu e tem autonomia ou solicitação aprovada (RN-FB19) |
| id_solicitacao | uuid | N | Solicitação aprovada da mesma dupla e modalidade, usada uma única vez |
| id_ciclo | uuid | N | Obrigatório e único quando a modalidade é CICLO_360; o ciclo deve estar COMPARTILHADO (RF-FB08) |
| data_devolutiva | data | S | Data da conversa; não pode ser futura no registro |
| fato_contexto | texto | S | Fato observado e contexto (RN-FB02) |
| impacto | texto | S | Impacto do comportamento (RN-FB02) |
| mensagem | texto | S | Mensagem transmitida (RN-FB02) |
| manter_ou_mudar | texto | S | O que vale manter ou mudar (RN-FB02) |
| classificacao | enumeração | S | POSITIVO, CONSTRUTIVO ou AMBOS (RN-FB02) |
| registrado_em | datetime | S | Data e hora do registro; não muda depois (RN-FB10) |

Um feedback FORMAL só passa a REGISTRADO com plano e ao menos uma ação (RN-FB03). No informal e no 360°, o plano é opcional.

### PREPARACAO_FORMAL

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id_feedback | uuid | S | Chave primária; feedback FORMAL |
| objetivo | texto | S | Objetivo da conversa (RF-FB03) |
| periodo_inicio | data | S | Início do período observado |
| periodo_fim | data | S | Não anterior ao início |
| criterios | texto | S | Critérios da conversa |
| autoavaliacao | texto | N | Preenchida apenas por quem recebe (RF-FB03) |

### PERGUNTA_CONVERSA

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_preparacao | uuid | S | Preparação a que pertence |
| id_pergunta_padrao | uuid | N | Origem no catálogo; nulo para pergunta específica da conversa |
| texto | texto (500) | S | Cópia fixa no momento da inclusão (RN-FB12, AD08) |
| ordem | inteiro | S | Posição no roteiro; maior que zero |

### CONTRIBUICAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_preparacao | uuid | S | Preparação em EM_PREPARACAO |
| id_autor | uuid | S | Quem deu ou quem recebe o feedback |
| fato | texto | S | Fato acrescentado (RF-FB03) |
| criada_em | datetime | S | Data e hora |

### AGENDAMENTO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_feedback | uuid | S | Feedback direto agendado |
| inicio | datetime | S | Data e hora da conversa; futura ao agendar ou reagendar |
| situacao | enumeração | S | AGENDADO, REAGENDADO ou CANCELADO |
| id_autor | uuid | S | Quem tem autorização para criar o feedback (RN-FB20) |
| alterado_em | datetime | S | Data e hora da alteração |

Cada reagendamento ou cancelamento gera um novo registro; o anterior permanece visível aos participantes (RN-FB20).

### COMPLEMENTO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_feedback | uuid | S | Feedback REGISTRADO |
| id_autor | uuid | S | Usuário com acesso ao feedback |
| tipo | enumeração | S | CORRECAO ou COMPLEMENTO |
| conteudo | texto | S | Texto acrescentado; o original não muda (RN-FB10) |
| criado_em | datetime | S | Data e hora |

### PLANO_ACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_feedback | uuid | S | Único; feedback que motivou o plano (RF-FB10) |
| situacao | enumeração | S | EM_ANDAMENTO ou TERMINADO |
| terminado_em | datetime | N | Preenchido quando todas as ações estão concluídas ou encerradas (RN-FB11) |

### ACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_plano | uuid | S | Plano a que pertence |
| o_que_fazer | texto | S | Ação a executar ou prática a manter (RN-FB03) |
| resultado_esperado | texto | S | Resultado observável |
| id_executor | uuid | S | Usuário ativo da organização |
| id_verificador | uuid | S | Usuário ativo da organização |
| prazo_execucao | data | S | Não anterior à data do feedback |
| data_verificacao | data | S | Não anterior ao prazo de execução |
| evidencia_esperada | texto | S | O que comprova o resultado |
| situacao | enumeração | S | ABERTA, CONCLUIDA ou ENCERRADA |

Executor e verificador consultam apenas os dados necessários à ação (RN-FB09).

### ACOMPANHAMENTO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_acao | uuid | S | Ação ABERTA |
| id_autor | uuid | S | Executor em PROGRESSO; verificador nos demais tipos (RF-FB11) |
| tipo | enumeração | S | PROGRESSO, CONCLUSAO, AJUSTE ou ENCERRAMENTO |
| descricao | texto | S | O que foi feito ou verificado |
| houve_oportunidade_apoio | booleano | N | Obrigatório em AJUSTE (RN-FB11) |
| nova_data_verificacao | data | N | Obrigatória em AJUSTE; posterior à data atual |
| motivo | texto | N | Obrigatório em ENCERRAMENTO (RN-FB11) |
| registrado_em | datetime | S | Data e hora |

CONCLUSAO exige ao menos uma evidência vinculada e muda a ação para CONCLUIDA. ENCERRAMENTO muda para ENCERRADA. AJUSTE atualiza a data de verificação da ação.

### EVIDENCIA

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_feedback | uuid | N | Preencher exatamente um entre `id_feedback` e `id_acompanhamento` |
| id_acompanhamento | uuid | N | Ver acima |
| id_autor | uuid | S | Quem registrou |
| descricao | texto | S | Descrição da evidência (RF-FB09) |
| referencia_documento | texto (500) | N | Localização de documento já existente; a aplicação não armazena arquivos |
| registrada_em | datetime | S | Data e hora |

## 3. Ciclo 360°

### MODELO_QUESTIONARIO, COMPETENCIA e PERGUNTA_MODELO

| Entidade | Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- | --- |
| MODELO_QUESTIONARIO | id | uuid | S | Chave primária |
| | id_organizacao | uuid | S | Organização dona do modelo |
| | nome | texto (120) | S | Único na organização |
| | ativo | booleano | S | Modelo inativo não pode ser copiado para novos ciclos |
| COMPETENCIA | id | uuid | S | Chave primária |
| | id_modelo | uuid | S | Modelo a que pertence |
| | nome | texto (120) | S | Único no modelo |
| | ordem | inteiro | S | Maior que zero |
| PERGUNTA_MODELO | id | uuid | S | Chave primária |
| | id_competencia | uuid | S | Toda pergunta pertence a uma competência (RN-FB13) |
| | comportamento | texto (500) | S | Comportamento observável avaliado (RN-FB13) |
| | perspectivas | conjunto | S | Ao menos uma entre AUTOAVALIACAO, GESTOR, PAR, LIDERADO e OUTRO |
| | ordem | inteiro | S | Maior que zero |

### CICLO_360

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_organizacao | uuid | S | Organização do ciclo |
| id_avaliado | uuid | S | Usuário ativo da organização |
| id_administrador | uuid | S | Responsável diferente da pessoa avaliada (RN-FB04) |
| objetivo | texto | S | Objetivo do ciclo (RF-FB05) |
| periodo_inicio | data | S | Início do período observado |
| periodo_fim | data | S | Não anterior ao início |
| encerra_em | datetime | S | Data e hora de encerramento; futura na abertura |
| modo | enumeração | S | ATUAL, REFERENCIA_UNICA ou ATUAL_DESEJADO (RF-FB14) |
| escala | texto (60) | S | Padrão de 1 a 5 com os rótulos da RN-FB14; comum a todas as perspectivas |
| situacao | enumeração | S | EM_PREPARACAO, ABERTO, ENCERRADO, CANCELADO ou COMPARTILHADO |
| motivo_cancelamento | texto | N | Obrigatório em CANCELADO; só antes do compartilhamento (RN-FB06) |
| aberto_em | datetime | N | Preenchido na abertura |
| encerrado_em | datetime | N | Preenchido no encerramento, pelo prazo ou pelo último envio (RN-FB06) |

Para abrir: participantes confirmados, ao menos duas perspectivas de outras pessoas, liderados incluídos quando a pessoa avaliada exerce liderança, e nota esperada em todas as perguntas no modo REFERENCIA_UNICA (RN-FB04, RN-FB15). Depois da abertura, perguntas, participantes, escala e prazo ficam fixos (RN-FB05).

### PERGUNTA_CICLO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_ciclo | uuid | S | Ciclo a que pertence |
| id_pergunta_modelo | uuid | N | Origem no modelo; nulo se criada no próprio ciclo |
| competencia | texto (120) | S | Cópia fixa (RN-FB13, AD08) |
| comportamento | texto (500) | S | Cópia fixa |
| perspectivas | conjunto | S | Ao menos uma |
| nota_esperada | decimal (3,2) | N | Obrigatória e dentro da escala apenas no modo REFERENCIA_UNICA (RN-FB15) |
| ordem | inteiro | S | Maior que zero |

### PARTICIPANTE_CICLO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_ciclo | uuid | S | Ciclo |
| id_usuario | uuid | S | Único por ciclo; um único grupo de relação (RN-FB04) |
| perspectiva | enumeração | S | AUTOAVALIACAO, GESTOR, PAR, LIDERADO ou OUTRO. AUTOAVALIACAO só para a pessoa avaliada |
| indicado_pelo_avaliado | booleano | S | Indicação da pessoa avaliada, confirmada pelo responsável (RF-FB05) |
| enviado_em | datetime | N | Nulo enquanto pendente. É o único dado de resposta visível à coordenação (RN-FB05) |

### RESPOSTA_360 e ITEM_RESPOSTA

| Entidade | Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- | --- |
| RESPOSTA_360 | id | uuid | S | Chave primária |
| | id_participante | uuid | S | Único: um envio final por participante (RN-FB06) |
| | enviada_em | datetime | S | Anterior a `encerra_em`, com o ciclo ABERTO (RN-FB06) |
| ITEM_RESPOSTA | id | uuid | S | Chave primária |
| | id_resposta | uuid | S | Resposta a que pertence |
| | id_pergunta_ciclo | uuid | S | Pergunta aplicável à perspectiva do participante; uma por resposta |
| | nota_atual | inteiro | N | Dentro da escala. Nulo se e somente se `nao_observou` for verdadeiro (RN-FB14) |
| | nota_desejada | inteiro | N | Dentro da escala; aceita apenas no modo ATUAL_DESEJADO |
| | nao_observou | booleano | S | Conta como resposta enviada e fica fora da média (RN-FB07) |
| | exemplo | texto | N | Visível apenas ao autor; nunca copiado para a síntese (RN-FB05, RN-FB08) |

Essas duas tabelas são lidas apenas pelo componente de respostas e somente pelo autor (AD06). Ver a [seção 3.1 do README](README.md#31-sigilo-das-respostas-do-360-lacuna-a04-da-arquitetura).

### SINTESE

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_ciclo | uuid | S | Ciclo ENCERRADO ou COMPARTILHADO |
| versao | inteiro | S | Sequencial por ciclo; uma nova versão não apaga a anterior (RN-FB08) |
| situacao | enumeração | S | GERADA, REVISADA, BLOQUEADA ou COMPARTILHADA |
| limites_comparacao | texto | N | Limites indicados na revisão (RF-FB07, RN-FB16) |
| comentarios_selecionados | texto | N | Redigidos por quem conduz a devolutiva, sem identificar respondentes (RN-FB08) |
| destaques | texto | N | Pontos fortes e prioridades na ordem ajustada (RN-FB17) |
| motivo_bloqueio | texto | N | Obrigatório em BLOQUEADA (RNF-FB09) |
| id_liberada_por | uuid | N | Obrigatório em COMPARTILHADA |
| liberada_em | datetime | N | Obrigatória em COMPARTILHADA |

Só passa a COMPARTILHADA a partir de REVISADA (RN-FB08).

### RESULTADO_AGREGADO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | uuid | S | Chave primária |
| id_sintese | uuid | S | Síntese a que pertence |
| nivel | enumeração | S | PERGUNTA ou COMPETENCIA (RF-FB15) |
| item | texto (500) | S | Comportamento ou nome da competência |
| perspectiva | texto (60) | S | Perspectiva ou agrupamento aprovado na revisão (RN-FB07) |
| media_atual | decimal (3,2) | N | Nulo quando omitido. Na competência, média simples das médias publicáveis (RN-FB16) |
| diferenca | decimal (4,2) | N | Calculada conforme o modo do ciclo (RN-FB15); nulo no modo ATUAL |
| notas_validas | inteiro | S | Quantidade de notas usadas no cálculo |
| omitido | booleano | S | Verdadeiro quando há menos de três observadores com nota válida (RN-FB07) |
| motivo_omissao | texto (200) | N | Obrigatório quando omitido |

Não guarda referência a participantes, respostas ou exemplos (AD06, RN-FB08).
