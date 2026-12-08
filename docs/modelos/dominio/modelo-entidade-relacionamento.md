# Modelo entidade-relacionamento

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para validação com a equipe**.

Modelo lógico para armazenar contas e hierarquia, autorizações, feedbacks diretos, ciclos 360°, sínteses, planos de ação e auditoria. Ele detalha o [modelo de domínio](modelo-dominio.md) e atende aos [requisitos](../../requisitos/lista-geral.md). Os tipos e as validações de cada atributo estão no [dicionário de dados](../../dicionario-dados.md).

## Convenções

`PK` indica chave primária, `FK` chave estrangeira e `UQ` ou `UK` unicidade. Os identificadores são UUIDs propostos. A notação é a pé de galinha (*crow's foot*). Os diagramas não fixam um SGBD (AD05 da [arquitetura](../arquitetura/README.md)).

## 1. Organização, acesso e catálogo

Fonte: [mer-organizacao-acesso.mmd](mer-organizacao-acesso.mmd).

![MER — organização, acesso e catálogo](exportacoes/mer-organizacao-acesso.png)

## 2. Feedback direto

Fonte: [mer-feedback-direto.mmd](mer-feedback-direto.mmd).

![MER — feedback direto](exportacoes/mer-feedback-direto.png)

## 3. Ciclo 360°

Fonte: [mer-ciclo-360.mmd](mer-ciclo-360.mmd).

![MER — ciclo 360°](exportacoes/mer-ciclo-360.png)

## 4. Planos de ação e auditoria

Fonte: [mer-plano-auditoria.mmd](mer-plano-auditoria.mmd). EVIDENCIA aparece resumida; os atributos completos estão no diagrama do feedback direto.

![MER — planos de ação e auditoria](exportacoes/mer-plano-auditoria.png)

## 5. Entidades e responsabilidades

| Entidade | Guarda | Componente dono (C4) | Requisitos |
| --- | --- | --- | --- |
| ORGANIZACAO | Organização usuária | Organização | RN01 |
| CONTA | Pessoa, perfil, cargo, situação e autonomia | Organização; Autonomia e aprovações | RF01, RF17 |
| CARGO | Cargos da organização | Organização | RF01, RF12 |
| VINCULO_GESTAO | A quem cada pessoa se reporta, com vigência | Organização | RF01 · RN18 |
| SOLICITACAO_AUTORIZACAO | Pedido do gestor e decisão do responsável | Autonomia e aprovações | RF17 · RN19 |
| PERGUNTA_PADRAO | Perguntas por cargo para o formal | Roteiros e questionários | RF12 · RN12 |
| MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO, PERGUNTA_MODELO_PERSPECTIVA | Modelos reutilizáveis do 360° | Roteiros e questionários | RF13 · RN13 |
| FEEDBACK_DIRETO | Registro informal ou formal e sua preparação | Feedback direto | RF02 a RF04 · RN02, RN03 |
| AGENDAMENTO | Data e hora da conversa e suas alterações | Feedback direto | RF16 · RN20 |
| PERGUNTA_PREPARACAO | Cópia do roteiro usado na preparação | Feedback direto | RF03 · RN12 |
| CONTRIBUICAO | Fatos e autoavaliação dos participantes | Feedback direto | RF03 |
| EVIDENCIA | Fatos descritos ou documentos referenciados | Feedback direto; Planos de ação | RF09, RF11 |
| COMPLEMENTO | Correção ou complemento vinculado ao original | Feedback direto; Síntese e devolutiva | RF09 · RN10 |
| CICLO_360 | Configuração e situação do ciclo | Ciclos 360° | RF05, RF14 · RN04 a RN06 |
| PERGUNTA_CICLO, PERGUNTA_CICLO_PERSPECTIVA | Cópia fixa das perguntas e nota esperada | Ciclos 360° | RF13 · RN13, RN15 |
| PARTICIPANTE_360 | Convidados por perspectiva e indicações | Ciclos 360° | RF05 · RN04 |
| RESPOSTA_360, ITEM_RESPOSTA | Resposta individual, visível só ao autor | Respostas 360° | RF06 · RN05, RN06, RN14 |
| SINTESE_360, RESULTADO_SINTESE, DESTAQUE, DESTINATARIO_SINTESE | Síntese em versões, resultados agregados, destaques e destinatários | Síntese e devolutiva | RF07, RF15 · RN07, RN08, RN15 a RN17 |
| DEVOLUTIVA_360 | Registro da conversa sobre a síntese | Síntese e devolutiva | RF08 |
| PLANO_ACAO, ACAO, REGISTRO_ACAO | Plano, ações e acompanhamento | Planos de ação | RF10, RF11 · RN11 |
| EVENTO_AUDITORIA | Permissões, decisões e publicações | Auditoria | RNF06 |

## 6. Chaves e restrições

### Organização e acesso

- `CONTA.email` é único. `CONTA.perfil` ∈ {RESPONSAVEL, GESTOR, COLABORADOR}. `autonomia_feedback_direto` só tem efeito para GESTOR.
- `CONTA.id_cargo`, quando informado, aponta para um cargo da mesma organização.
- VINCULO_GESTAO: liderado e gestor são contas distintas da mesma organização. Cada liderado tem no máximo um vínculo vigente (`fim` nulo). A hierarquia vigente não forma ciclos (RN18).
- SOLICITACAO_AUTORIZACAO: o destinatário é liderado imediato do gestor na data da solicitação. `situacao` ∈ {PENDENTE, APROVADA, RECUSADA, UTILIZADA}. `id_decidida_por` e `decidida_em` são obrigatórios em APROVADA e RECUSADA e imutáveis depois da decisão (RN19).

### Feedback direto

- `modalidade` ∈ {INFORMAL, FORMAL}. `situacao` ∈ {EM_PREPARACAO, REGISTRADO, CANCELADO}.
- `id_origem` ≠ `id_destinatario`. As três contas pertencem à organização do registro.
- Se o registrador for GESTOR: `id_origem` = `id_registrador`, o destinatário é seu liderado imediato e, sem autonomia, `id_solicitacao` aponta para uma solicitação APROVADA com o mesmo destinatário e modalidade (RN19).
- Em REGISTRADO, os campos da RN02 são obrigatórios. Um FORMAL só passa a REGISTRADO com PLANO_ACAO de ao menos uma ACAO (RN03).
- Campos de preparação (`objetivo`, período, `criterios`) são obrigatórios no FORMAL.
- AGENDAMENTO: `situacao` ∈ {AGENDADO, SUBSTITUIDO, CANCELADO}. Reagendar marca o anterior como SUBSTITUIDO e cria outro. No máximo um AGENDADO por feedback (RN20).
- EVIDENCIA e COMPLEMENTO têm exatamente um pai entre as FKs opcionais.

### Ciclo 360°

- `id_administrador` ≠ `id_avaliado`, e o administrador tem perfil RESPONSAVEL (RN04).
- `modo_avaliacao` ∈ {APENAS_ATUAL, REFERENCIA_UNICA, ATUAL_DESEJADO}. `situacao` ∈ {EM_PREPARACAO, ABERTO, ENCERRADO, COMPARTILHADO, CANCELADO}.
- Escala padrão 1 a 5 (RN14). Em REFERENCIA_UNICA, toda PERGUNTA_CICLO tem `nota_esperada` (RN15).
- PARTICIPANTE_360: UQ(`id_ciclo`, `id_conta`), de modo que cada observador fica em uma única perspectiva. `perspectiva` ∈ {AUTOAVALIACAO, GESTOR, PAR, LIDERADO, OUTRA}. AUTOAVALIACAO só para a pessoa avaliada. Para abrir: ao menos duas perspectivas de outras pessoas com participantes confirmados (RN04).
- Depois de ABERTO, PERGUNTA_CICLO, escala, modo, prazo e participantes não mudam (RN05).
- RESPOSTA_360: UQ(`id_participante`), o que garante o envio único. Só é aceita com o ciclo ABERTO e antes de `encerra_em` (RN06).
- ITEM_RESPOSTA: UQ(`id_resposta`, `id_pergunta_ciclo`). `sem_observacao` verdadeiro exige notas nulas. Notas dentro da escala do ciclo.
- SINTESE_360: UQ(`id_ciclo`, `versao`). `situacao` ∈ {EM_REVISAO, BLOQUEADA, COMPARTILHADA, SUBSTITUIDA}. Só pode ser COMPARTILHADA com `id_revisor` e sem motivo de bloqueio (RNF09).
- RESULTADO_SINTESE: `omitido` é verdadeiro quando `notas_validas` < 3 ou há risco de identificação. Nesse caso, a média não é exibida (RN07).

### Planos de ação

- PLANO_ACAO tem exatamente uma origem: `id_feedback_direto` ou `id_devolutiva_360`. `situacao` ∈ {EM_ANDAMENTO, CONCLUIDO}.
- ACAO: todos os campos da RF10 são obrigatórios. `situacao` ∈ {ABERTA, CONCLUIDA, ENCERRADA}.
- REGISTRO_ACAO: `tipo` ∈ {PROGRESSO, AJUSTE, CONCLUSAO, ENCERRAMENTO}. CONCLUSAO exige evidência e autor igual ao verificador. AJUSTE exige `houve_oportunidade_apoio` e `nova_data_verificacao`. ENCERRAMENTO exige o motivo no texto (RN11).
- O plano passa a CONCLUIDO quando nenhuma ação está ABERTA.

## 7. Sigilo e preservação

- O vínculo entre RESPOSTA_360 e a conta passa por PARTICIPANTE_360. Ele só é lido pelo componente Respostas 360°, para impedir um segundo envio e mostrar a resposta ao autor. A síntese lê apenas agregados (AD06, lacuna A04 da arquitetura).
- Nenhuma entidade é excluída no uso operacional. Contas são desativadas, ciclos e agendamentos são cancelados, e correções viram COMPLEMENTO (RN06, RN10, RN20).
- EVENTO_AUDITORIA é somente inclusão e não guarda conteúdo de feedbacks, respostas ou exemplos (RNF06, AD03, AD04).
