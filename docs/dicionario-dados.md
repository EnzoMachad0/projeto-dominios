# Dicionário de dados e glossário

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para validação com a equipe**.

Este documento tem duas partes: o **dicionário de dados**, que define os atributos do [modelo entidade-relacionamento](modelos/dominio/modelo-entidade-relacionamento.md), e o **glossário** (seção final), que padroniza os termos usados na aplicação. Os termos do processo de feedback estão nos [conceitos de feedback](modelos/processo/conceitos-feedback.md). Tipos e tamanhos são propostas da equipe.

## Convenções gerais

`UUID` é um identificador de 128 bits. `VARCHAR(n)` limita o tamanho em caracteres. `TEXT` é texto livre de até 4.000 caracteres, salvo indicação. `DATE` é uma data sem hora. `TIMESTAMPTZ` é um instante com fuso, gravado em UTC e exibido no fuso da organização. `ENUM` lista os valores aceitos. **Obr.** indica atributo obrigatório; "cond." indica obrigatoriedade condicionada à regra.

Todo registro pertence, direta ou indiretamente, a uma organização. Nenhuma consulta cruza organizações (RN-FB01).

## ORGANIZACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| nome | VARCHAR(150) | Sim | Nome exibido. |
| ativa | BOOLEAN | Sim | Organização inativa não permite operações. |

## CONTA

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_organizacao | UUID | Sim | FK ORGANIZACAO. |
| id_cargo | UUID | Não | FK CARGO da mesma organização. |
| nome | VARCHAR(150) | Sim | Nome da pessoa. |
| email | VARCHAR(254) | Sim | Único. Identificador de acesso. |
| perfil | ENUM | Sim | RESPONSAVEL, GESTOR, COLABORADOR (RF-FB01). |
| ativa | BOOLEAN | Sim | Só contas ativas entram e operam. |
| autonomia_feedback_direto | BOOLEAN | Sim | Padrão falso. Só tem efeito para GESTOR (RF-FB17). |
| desativada_em | TIMESTAMPTZ | Cond. | Preenchido na desativação. A conta continua identificada no histórico (RN-FB10). |

## CARGO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_organizacao | UUID | Sim | FK ORGANIZACAO. |
| nome | VARCHAR(100) | Sim | Único por organização. |
| ativo | BOOLEAN | Sim | Cargo inativo não é atribuído a novas contas. |

## VINCULO_GESTAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_liderado | UUID | Sim | FK CONTA. |
| id_gestor | UUID | Sim | FK CONTA da mesma organização, diferente do liderado. |
| inicio | DATE | Sim | Início do vínculo. |
| fim | DATE | Não | Nulo no vínculo vigente. Um vínculo vigente por liderado; sem ciclos (RN-FB18). |

## SOLICITACAO_AUTORIZACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_gestor | UUID | Sim | FK CONTA com perfil GESTOR, sem autonomia. |
| id_destinatario | UUID | Sim | FK CONTA; liderado imediato do gestor (RN-FB19). |
| modalidade | ENUM | Sim | INFORMAL, FORMAL. |
| justificativa | TEXT | Não | Texto do gestor. |
| situacao | ENUM | Sim | PENDENTE, APROVADA, RECUSADA, UTILIZADA. |
| id_decidida_por | UUID | Cond. | FK CONTA com perfil RESPONSAVEL. Obrigatório após a decisão. |
| decidida_em | TIMESTAMPTZ | Cond. | Obrigatório após a decisão. Imutável. |
| criada_em | TIMESTAMPTZ | Sim | Instante da solicitação. |

## PERGUNTA_PADRAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_cargo | UUID | Sim | FK CARGO. |
| texto | VARCHAR(500) | Sim | Pergunta sugerida na preparação do formal (RF-FB12). |
| ordem | INTEGER | Sim | Ordem de exibição, maior que zero. |
| ativa | BOOLEAN | Sim | Pergunta inativa deixa de ser sugerida. Cópias já feitas são preservadas (RN-FB12). |

## MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO e PERGUNTA_MODELO_PERSPECTIVA

| Entidade.atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| MODELO_QUESTIONARIO.id | UUID | Sim | Chave primária. |
| MODELO_QUESTIONARIO.id_organizacao | UUID | Sim | FK ORGANIZACAO. |
| MODELO_QUESTIONARIO.nome | VARCHAR(150) | Sim | Único por organização. |
| MODELO_QUESTIONARIO.ativo | BOOLEAN | Sim | Modelo inativo não é oferecido para novos ciclos. |
| COMPETENCIA.id | UUID | Sim | Chave primária. |
| COMPETENCIA.id_modelo | UUID | Sim | FK MODELO_QUESTIONARIO. |
| COMPETENCIA.nome | VARCHAR(100) | Sim | Único por modelo. |
| COMPETENCIA.ordem | INTEGER | Sim | Ordem no questionário. |
| PERGUNTA_MODELO.id | UUID | Sim | Chave primária. |
| PERGUNTA_MODELO.id_competencia | UUID | Sim | FK COMPETENCIA. |
| PERGUNTA_MODELO.texto | VARCHAR(500) | Sim | Comportamento observável (RN-FB13). |
| PERGUNTA_MODELO.ordem | INTEGER | Sim | Ordem na competência. |
| PERGUNTA_MODELO_PERSPECTIVA.perspectiva | ENUM | Sim | Perspectiva que responde à pergunta. Ao menos uma por pergunta. Valores em PARTICIPANTE_360.perspectiva. |

## FEEDBACK_DIRETO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_organizacao | UUID | Sim | FK ORGANIZACAO. |
| modalidade | ENUM | Sim | INFORMAL, FORMAL. |
| situacao | ENUM | Sim | EM_PREPARACAO, REGISTRADO, CANCELADO. |
| id_origem | UUID | Sim | FK CONTA: quem deu o feedback. |
| id_destinatario | UUID | Sim | FK CONTA: quem recebeu. Diferente da origem. |
| id_registrador | UUID | Sim | FK CONTA: responsável ou gestor autorizado (RN-FB19). |
| id_solicitacao | UUID | Cond. | FK SOLICITACAO_AUTORIZACAO aprovada, única. Obrigatória para gestor sem autonomia. |
| objetivo | TEXT | Cond. | Obrigatório no FORMAL. |
| periodo_inicio, periodo_fim | DATE | Cond. | Obrigatórios no FORMAL; início ≤ fim. |
| criterios | TEXT | Cond. | Comportamentos ou resultados esperados. Obrigatório no FORMAL. |
| data_devolutiva | DATE | Cond. | Obrigatória em REGISTRADO. Não pode ser futura. |
| fato_contexto | TEXT | Cond. | Obrigatório em REGISTRADO (RN-FB02). |
| impacto | TEXT | Cond. | Obrigatório em REGISTRADO. |
| mensagem | TEXT | Cond. | Obrigatória em REGISTRADO. |
| natureza | ENUM | Cond. | POSITIVO, CONSTRUTIVO, AMBOS. Obrigatória em REGISTRADO. |
| manter_mudar | TEXT | Cond. | O que vale manter ou mudar. Obrigatório em REGISTRADO. |
| registrado_em | TIMESTAMPTZ | Cond. | Instante da passagem a REGISTRADO. |
| cancelado_em | TIMESTAMPTZ | Cond. | Instante do cancelamento. |

## AGENDAMENTO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_feedback_direto | UUID | Sim | FK FEEDBACK_DIRETO. |
| data_hora | TIMESTAMPTZ | Sim | Data e hora da conversa. |
| situacao | ENUM | Sim | AGENDADO, SUBSTITUIDO, CANCELADO. No máximo um AGENDADO por feedback. |
| id_autor | UUID | Sim | FK CONTA de quem agendou, reagendou ou cancelou. |
| alterado_em | TIMESTAMPTZ | Sim | Instante da última mudança de situação (RN-FB20). |
| motivo_cancelamento | VARCHAR(500) | Não | Informado no cancelamento. |

## PERGUNTA_PREPARACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_feedback_direto | UUID | Sim | FK FEEDBACK_DIRETO formal. |
| id_pergunta_padrao | UUID | Não | Pergunta de origem, quando sugerida pelo cargo. |
| origem | ENUM | Sim | PADRAO_CARGO, ESPECIFICA. |
| texto | VARCHAR(500) | Sim | Cópia do texto no momento da preparação (RN-FB12). |
| ordem | INTEGER | Sim | Ordem no roteiro. |

## CONTRIBUICAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_feedback_direto | UUID | Sim | FK FEEDBACK_DIRETO. |
| id_autor | UUID | Sim | FK CONTA: origem ou destinatário do feedback. |
| tipo | ENUM | Sim | FATO, AUTOAVALIACAO. AUTOAVALIACAO só pelo destinatário. |
| texto | TEXT | Sim | Conteúdo da contribuição. |
| criada_em | TIMESTAMPTZ | Sim | Instante da gravação. |

## EVIDENCIA

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_feedback_direto | UUID | Cond. | Exatamente um entre este e `id_registro_acao`. |
| id_registro_acao | UUID | Cond. | Idem. |
| id_autor | UUID | Sim | FK CONTA. |
| descricao | TEXT | Sim | Fato do trabalho, entrega ou resultado. |
| referencia | VARCHAR(500) | Não | Identificação de um documento existente (RF-FB09). |
| criada_em | TIMESTAMPTZ | Sim | Instante da gravação. |

## COMPLEMENTO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_feedback_direto | UUID | Cond. | Exatamente um entre este e `id_devolutiva_360`. |
| id_devolutiva_360 | UUID | Cond. | Idem. |
| id_autor | UUID | Sim | FK CONTA participante do registro ou responsável. |
| tipo | ENUM | Sim | CORRECAO, COMPLEMENTO. |
| texto | TEXT | Sim | Não altera o registro original (RN-FB10). |
| criado_em | TIMESTAMPTZ | Sim | Instante da gravação. |

## CICLO_360

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_organizacao | UUID | Sim | FK ORGANIZACAO. |
| id_avaliado | UUID | Sim | FK CONTA: pessoa avaliada. |
| id_administrador | UUID | Sim | FK CONTA RESPONSAVEL diferente da avaliada (RN-FB04). |
| id_modelo_origem | UUID | Não | Modelo copiado, se houver. |
| objetivo | TEXT | Sim | Objetivo do ciclo. |
| periodo_inicio, periodo_fim | DATE | Sim | Período observado; início ≤ fim. |
| encerra_em | TIMESTAMPTZ | Sim | Data e hora de encerramento, no futuro na abertura. |
| modo_avaliacao | ENUM | Sim | APENAS_ATUAL, REFERENCIA_UNICA, ATUAL_DESEJADO (RF-FB14). |
| escala_min, escala_max | INTEGER | Sim | Padrão 1 e 5 (RN-FB14). |
| autoavaliacao_prevista | BOOLEAN | Sim | Indica se a pessoa avaliada participa como AUTOAVALIACAO. |
| regras_acesso | TEXT | Sim | Quem recebe a síntese e quem conduz a devolutiva, apresentado aos convidados. |
| situacao | ENUM | Sim | EM_PREPARACAO, ABERTO, ENCERRADO, COMPARTILHADO, CANCELADO. |
| aberto_em, encerrado_em | TIMESTAMPTZ | Cond. | Preenchidos nas transições. |
| motivo_cancelamento | VARCHAR(500) | Cond. | Obrigatório no cancelamento (RN-FB06). |

## PERGUNTA_CICLO e PERGUNTA_CICLO_PERSPECTIVA

| Entidade.atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| PERGUNTA_CICLO.id | UUID | Sim | Chave primária. |
| PERGUNTA_CICLO.id_ciclo | UUID | Sim | FK CICLO_360. |
| PERGUNTA_CICLO.competencia | VARCHAR(100) | Sim | Cópia do nome da competência. |
| PERGUNTA_CICLO.texto | VARCHAR(500) | Sim | Cópia fixa após a abertura (RN-FB13). |
| PERGUNTA_CICLO.ordem | INTEGER | Sim | Ordem no questionário. |
| PERGUNTA_CICLO.nota_esperada | DECIMAL(3,1) | Cond. | Obrigatória no modo REFERENCIA_UNICA, dentro da escala (RN-FB15). |
| PERGUNTA_CICLO_PERSPECTIVA.perspectiva | ENUM | Sim | Perspectiva que responde à pergunta. |

## PARTICIPANTE_360

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_ciclo | UUID | Sim | FK CICLO_360. |
| id_conta | UUID | Sim | FK CONTA. Único por ciclo (RN-FB04). |
| perspectiva | ENUM | Sim | AUTOAVALIACAO, GESTOR, PAR, LIDERADO, OUTRA. |
| indicado_pelo_avaliado | BOOLEAN | Sim | Verdadeiro quando a pessoa avaliada sugeriu o nome. |
| situacao | ENUM | Sim | INDICADO, CONFIRMADO, RECUSADO. Só CONFIRMADO recebe a resposta pendente. |

## RESPOSTA_360 e ITEM_RESPOSTA

Dados de acesso restrito: visíveis apenas ao autor (RN-FB05).

| Entidade.atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| RESPOSTA_360.id | UUID | Sim | Chave primária. |
| RESPOSTA_360.id_participante | UUID | Sim | FK PARTICIPANTE_360, única: um envio por participante (RN-FB06). |
| RESPOSTA_360.enviada_em | TIMESTAMPTZ | Sim | Antes de `CICLO_360.encerra_em`. |
| ITEM_RESPOSTA.id | UUID | Sim | Chave primária. |
| ITEM_RESPOSTA.id_resposta | UUID | Sim | FK RESPOSTA_360. |
| ITEM_RESPOSTA.id_pergunta_ciclo | UUID | Sim | FK PERGUNTA_CICLO aplicável à perspectiva do participante. Único por resposta. |
| ITEM_RESPOSTA.nota_atual | INTEGER | Cond. | Dentro da escala. Nula quando `sem_observacao`. |
| ITEM_RESPOSTA.nota_desejada | INTEGER | Cond. | Só no modo ATUAL_DESEJADO. |
| ITEM_RESPOSTA.sem_observacao | BOOLEAN | Sim | "Não tive oportunidade de observar". Não gera nota (RN-FB14). |
| ITEM_RESPOSTA.exemplo | TEXT | Não | Exemplo opcional. Nunca vai para logs técnicos (AD04). |

## SINTESE_360, RESULTADO_SINTESE, DESTAQUE e DESTINATARIO_SINTESE

| Entidade.atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| SINTESE_360.id | UUID | Sim | Chave primária. |
| SINTESE_360.id_ciclo | UUID | Sim | FK CICLO_360 encerrado. |
| SINTESE_360.versao | INTEGER | Sim | Começa em 1; única por ciclo. |
| SINTESE_360.situacao | ENUM | Sim | EM_REVISAO, BLOQUEADA, COMPARTILHADA, SUBSTITUIDA. |
| SINTESE_360.limites_comparacao | TEXT | Não | Comparações sem base comum (RN-FB16). |
| SINTESE_360.comentarios | TEXT | Não | Comentários redigidos pelo condutor. |
| SINTESE_360.motivo_bloqueio | VARCHAR(500) | Cond. | Obrigatório em BLOQUEADA (RNF-FB09). |
| SINTESE_360.id_revisor | UUID | Cond. | Obrigatório para compartilhar. |
| SINTESE_360.gerada_em, compartilhada_em | TIMESTAMPTZ | Cond. | Preenchidos nas transições. |
| RESULTADO_SINTESE.nivel | ENUM | Sim | PERGUNTA, COMPETENCIA. |
| RESULTADO_SINTESE.id_pergunta_ciclo | UUID | Cond. | Obrigatório no nível PERGUNTA. |
| RESULTADO_SINTESE.competencia | VARCHAR(100) | Sim | Competência do resultado. |
| RESULTADO_SINTESE.perspectiva | VARCHAR(100) | Sim | Perspectiva ou agrupamento de perspectivas comparáveis (RN-FB07). |
| RESULTADO_SINTESE.media_atual | DECIMAL(4,2) | Cond. | Média das notas válidas. Não exibida se omitido. |
| RESULTADO_SINTESE.diferenca | DECIMAL(4,2) | Cond. | Conforme o modo (RN-FB15). |
| RESULTADO_SINTESE.notas_validas | INTEGER | Sim | Quantidade de notas consideradas. |
| RESULTADO_SINTESE.omitido | BOOLEAN | Sim | Verdadeiro com menos de 3 notas válidas ou risco de identificação. |
| RESULTADO_SINTESE.motivo_omissao | VARCHAR(200) | Cond. | Obrigatório quando omitido. |
| DESTAQUE.tipo | ENUM | Sim | PONTO_FORTE, PRIORIDADE (RN-FB17). |
| DESTAQUE.id_resultado | UUID | Sim | FK RESULTADO_SINTESE não omitido. |
| DESTAQUE.ordem | INTEGER | Sim | Ajustável pelo condutor. |
| DESTAQUE.sugerido | BOOLEAN | Sim | Verdadeiro quando sugerido pelo sistema. |
| DESTINATARIO_SINTESE.id_conta | UUID | Sim | Conta autorizada a consultar a versão compartilhada (RN-FB08). |

## DEVOLUTIVA_360

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_ciclo | UUID | Sim | FK CICLO_360 compartilhado; única. |
| id_registrador | UUID | Sim | FK CONTA: condutor da devolutiva. |
| data_devolutiva | DATE | Sim | Data da conversa. |
| pontos_fortes | TEXT | Sim | Discutidos na conversa. |
| prioridades | TEXT | Sim | Prioridades de desenvolvimento (RF-FB08). |
| mensagem | TEXT | Sim | O que manter ou desenvolver. |
| natureza | ENUM | Sim | POSITIVO, CONSTRUTIVO, AMBOS. |
| registrada_em | TIMESTAMPTZ | Sim | Instante da gravação. |

## PLANO_ACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_feedback_direto | UUID | Cond. | Exatamente uma origem entre esta e `id_devolutiva_360`. Única. |
| id_devolutiva_360 | UUID | Cond. | Idem. |
| id_criador | UUID | Sim | FK CONTA de quem registrou o feedback. |
| situacao | ENUM | Sim | EM_ANDAMENTO, CONCLUIDO. |
| criado_em, concluido_em | TIMESTAMPTZ | Cond. | `concluido_em` quando nenhuma ação estiver ABERTA (RN-FB11). |

## ACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_plano | UUID | Sim | FK PLANO_ACAO. |
| descricao | TEXT | Sim | O que fazer. |
| resultado_esperado | TEXT | Sim | Resultado a verificar. |
| id_executor | UUID | Sim | FK CONTA. |
| id_verificador | UUID | Sim | FK CONTA. |
| prazo_execucao | DATE | Sim | Prazo da ação. |
| data_verificacao | DATE | Sim | Atualizada em cada ajuste. |
| evidencia_esperada | TEXT | Sim | Evidência que comprova o resultado (RF-FB10). |
| situacao | ENUM | Sim | ABERTA, CONCLUIDA, ENCERRADA. "Vencida" é derivada das datas. |
| finalizada_em | TIMESTAMPTZ | Cond. | Na conclusão ou no encerramento. |

## REGISTRO_ACAO

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_acao | UUID | Sim | FK ACAO. |
| id_autor | UUID | Sim | Executor para PROGRESSO; verificador ou responsável para os demais. |
| tipo | ENUM | Sim | PROGRESSO, AJUSTE, CONCLUSAO, ENCERRAMENTO. |
| texto | TEXT | Sim | Descrição; no ENCERRAMENTO, o motivo. |
| houve_oportunidade_apoio | BOOLEAN | Cond. | Obrigatório no AJUSTE (RN-FB11). |
| nova_data_verificacao | DATE | Cond. | Obrigatória no AJUSTE. |
| criado_em | TIMESTAMPTZ | Sim | Instante da gravação. Registros não são alterados. |

## EVENTO_AUDITORIA

| Atributo | Tipo | Obr. | Regra |
| --- | --- | --- | --- |
| id | UUID | Sim | Chave primária. |
| id_organizacao | UUID | Sim | FK ORGANIZACAO. |
| id_autor | UUID | Sim | FK CONTA que executou a operação. |
| tipo | VARCHAR(60) | Sim | Por exemplo: PERFIL_ALTERADO, AUTONOMIA_ALTERADA, SOLICITACAO_DECIDIDA, CICLO_ABERTO, SINTESE_COMPARTILHADA. |
| entidade, id_entidade | VARCHAR(60), UUID | Sim | Objeto afetado. |
| ocorrido_em | TIMESTAMPTZ | Sim | Instante da operação. |
| detalhes | TEXT | Não | Metadados administrativos. Nunca conteúdo de feedbacks, respostas ou exemplos (RNF-FB06). |

## Indicadores derivados

| Indicador | Cálculo | Regra |
| --- | --- | --- |
| Média por pergunta e perspectiva | Média das notas atuais válidas | Exibida com ao menos 3 notas válidas (RN-FB07). |
| Nota da competência | Média simples das médias publicáveis das perguntas da competência, por perspectiva | RN-FB16. |
| Diferença (referência única) | Nota esperada − média das notas atuais válidas | RN-FB15. |
| Diferença (atual × desejado) | Média de (nota desejada − nota atual) entre respostas com o par completo | RN-FB15. |
| Ação vencida | `situacao = ABERTA` e data atual > `prazo_execucao` ou > `data_verificacao` | RF-FB11. |

## Glossário

Termos da aplicação em ordem alfabética. Termos do processo, como feedback, origem, destinatário, fato, impacto, mensagem, ponto positivo e ponto construtivo, estão nos [conceitos de feedback](modelos/processo/conceitos-feedback.md).

| Termo | Definição | Representação | Termos a evitar |
| --- | --- | --- | --- |
| Administrador do ciclo | Responsável pela organização que prepara, abre e encerra um ciclo 360°. Não pode ser a pessoa avaliada. | `CICLO_360.id_administrador` | "Coordenação" sem indicar a pessoa. |
| Autonomia | Permissão do gestor para criar feedback direto para liderados imediatos sem aprovação prévia. | `CONTA.autonomia_feedback_direto` | — |
| Autoavaliação | Reflexão da pessoa sobre a própria atuação: contribuição no formal ou perspectiva própria no 360°. | CONTRIBUICAO, PARTICIPANTE_360 | — |
| Ciclo 360° | Coleta e devolutiva de observações de diferentes perspectivas sobre uma pessoa avaliada. | CICLO_360 | "Coleta" sozinha, "campanha". |
| Complemento | Correção ou acréscimo vinculado a um registro sem alterá-lo. | COMPLEMENTO | "Editar" um registro. |
| Condutor da devolutiva | Quem revisa a síntese, a compartilha e registra a devolutiva. Nos requisitos atuais, é o administrador do ciclo. | `SINTESE_360.id_revisor` | — |
| Contribuição | Fato ou autoavaliação acrescentado por um participante à preparação do formal. | CONTRIBUICAO | — |
| Destaque | Ponto forte ou prioridade selecionado na síntese. | DESTAQUE | — |
| Executor e verificador | Papéis de uma ação: quem executa e quem confere o resultado. | `ACAO.id_executor`, `ACAO.id_verificador` | "Responsável pela ação", ambíguo. |
| Gestor autorizado | Gestor com autonomia, ou com solicitação aprovada para aquele destinatário e modalidade. | CONTA, SOLICITACAO_AUTORIZACAO | — |
| Liderado imediato | Pessoa cujo vínculo de gestão vigente aponta para o gestor. | VINCULO_GESTAO | "Subordinado". |
| Modo de avaliação | Forma de comparar o desempenho no 360°: apenas atual, referência única ou atual × desejado. | `CICLO_360.modo_avaliacao` | — |
| Observação insuficiente | Indicação de que o participante não teve oportunidade de observar o comportamento. Conta como resposta, mas não gera nota. | `ITEM_RESPOSTA.sem_observacao` | "Não se aplica". |
| Perspectiva | Grupo de relação de trabalho de um participante do 360°: autoavaliação, gestor, par, liderado ou outra. | `PARTICIPANTE_360.perspectiva` | "Papel", que tem outro sentido. |
| Registrador | Quem grava um feedback direto: responsável ou gestor autorizado. Pode ser diferente de quem deu o feedback. | `FEEDBACK_DIRETO.id_registrador` | "Autor", ambíguo. |
| Responsável pela organização | Perfil que administra a organização e conduz o 360°. | `CONTA.perfil = RESPONSAVEL` | "RH" como perfil; "responsável da organização". |
| Síntese | Resultado agregado de um ciclo 360°, revisado antes do compartilhamento. | SINTESE_360 | "Relatório individual". |
| Solicitação de autorização | Pedido do gestor sem autonomia para criar um feedback direto específico. | SOLICITACAO_AUTORIZACAO | — |
