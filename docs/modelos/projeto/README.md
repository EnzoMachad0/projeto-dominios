# Modelo de projeto (design)

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para revisão da equipe**.

Detalha como o sistema cumpre os requisitos por dentro, abaixo do nível 3 da [visão arquitetural C4](../arquitetura/README.md). Segue a sequência de Larman (*Utilizando UML e padrões*): contratos de operação, diagramas de interação e diagrama de classes de projeto, guiados pelos [padrões de projeto](padroes-de-projeto.md). Nenhuma linguagem foi escolhida (AD05): nomes e tipos são ilustrativos. Os dados persistidos estão no [MER](../dominio/modelo-entidade-relacionamento.md).

## 1. Artefatos

| Artefato | Fonte | Casos de uso |
| --- | --- | --- |
| Estado do feedback direto | [estado-feedback-direto.mmd](estado-feedback-direto.mmd) | CU-FB01, CU-FB02, CU-FB11 |
| Estado da solicitação de autorização | [estado-solicitacao.mmd](estado-solicitacao.mmd) | CU-FB03 |
| Estado do ciclo 360° | [estado-ciclo-360.mmd](estado-ciclo-360.mmd) | CU-FB04, CU-FB05, CU-FB12 |
| Estado da síntese 360° | [estado-sintese.mmd](estado-sintese.mmd) | CU-FB06 |
| Estado da ação do plano | [estado-acao.mmd](estado-acao.mmd) | CU-FB07 |
| Sequência: registrar feedback informal | [sequencia-registrar-feedback-informal.mmd](sequencia-registrar-feedback-informal.mmd) | CU-FB01 |
| Sequência: decidir solicitação | [sequencia-decidir-solicitacao.mmd](sequencia-decidir-solicitacao.mmd) | CU-FB03 |
| Sequência: enviar resposta ao 360° | [sequencia-enviar-resposta-360.mmd](sequencia-enviar-resposta-360.mmd) | CU-FB05 |
| Sequência: encerrar ciclo e gerar síntese | [sequencia-encerrar-ciclo-gerar-sintese.mmd](sequencia-encerrar-ciclo-gerar-sintese.mmd) | CU-FB12, CU-FB06 |
| Sequência: compartilhar síntese | [sequencia-compartilhar-sintese.mmd](sequencia-compartilhar-sintese.mmd) | CU-FB06 |
| Sequência: verificar ação | [sequencia-verificar-acao.mmd](sequencia-verificar-acao.mmd) | CU-FB07 |
| Classes de domínio | [classes-dominio.mmd](classes-dominio.mmd) | Todos |
| Classes de aplicação | [classes-aplicacao.mmd](classes-aplicacao.mmd) | Todos |

As imagens estão em [exportacoes/](exportacoes/).

## 2. Diagramas de estado

### 2.1. Feedback direto

![Estado do feedback direto](exportacoes/estado-feedback-direto.png)

O informal nasce REGISTRADO. O formal passa por EM_PREPARACAO e só chega a REGISTRADO com um plano de ao menos uma ação (RN-FB03). Um registro não volta a ser editado: correções viram complementos (RN-FB10).

### 2.2. Solicitação de autorização

![Estado da solicitação](exportacoes/estado-solicitacao.png)

### 2.3. Ciclo 360°

![Estado do ciclo 360°](exportacoes/estado-ciclo-360.png)

O cancelamento é possível até o compartilhamento da síntese (RN-FB06). Depois de COMPARTILHADO, o ciclo permanece encerrado e correções geram nova versão da síntese (RN-FB08).

### 2.4. Síntese 360°

![Estado da síntese](exportacoes/estado-sintese.png)

### 2.5. Ação do plano

![Estado da ação](exportacoes/estado-acao.png)

## 3. Contratos de operação

### CO01 — `registrarInformal(dados)`

- **Referências:** CU-FB01; RF-FB02; RN-FB02, RN-FB19.
- **Pré-condições:** registrador autenticado; responsável pela organização ou gestor autorizado para o destinatário e a modalidade INFORMAL.
- **Pós-condições:** criado FEEDBACK_DIRETO com `modalidade = INFORMAL`, `situacao = REGISTRADO`, origem, destinatário e registrador; se usada, a solicitação passa a UTILIZADA.

### CO02 — `registrarConversa(idFeedback, dados, plano)`

- **Referências:** CU-FB02; RF-FB04, RF-FB10; RN-FB03.
- **Pré-condições:** feedback formal em EM_PREPARACAO; registrador com permissão; plano com ao menos uma ação completa.
- **Pós-condições:** campos da RN-FB02 preenchidos; `situacao = REGISTRADO`; criado PLANO_ACAO EM_ANDAMENTO com as ações ABERTAS; tudo na mesma transação.

### CO03 — `decidir(idSolicitacao, decisao)`

- **Referências:** CU-FB03; RF-FB17; RN-FB19.
- **Pré-condições:** solicitação PENDENTE; ator responsável da mesma organização.
- **Pós-condições:** `situacao` = APROVADA ou RECUSADA; `id_decidida_por` e `decidida_em` registrados; evento SOLICITACAO_DECIDIDA criado.

### CO04 — `abrir(idCiclo)`

- **Referências:** CU-FB04; RF-FB05; RN-FB04, RN-FB05, RN-FB13.
- **Pré-condições:** ciclo EM_PREPARACAO; administrador diferente da pessoa avaliada; ao menos duas perspectivas de outras pessoas com participantes confirmados; `encerra_em` futuro; no modo REFERENCIA_UNICA, nota esperada em todas as perguntas.
- **Pós-condições:** `situacao = ABERTO`; perguntas, escala, modo, prazo e participantes fixados; evento CICLO_ABERTO criado.

### CO05 — `enviar(idCiclo, itens)`

- **Referências:** CU-FB05; RF-FB06; RN-FB05, RN-FB06, RN-FB14.
- **Pré-condições:** ciclo ABERTO e antes de `encerra_em`; ator participante confirmado sem envio; um item válido por pergunta aplicável.
- **Pós-condições:** criada RESPOSTA_360 com seus itens; se todos os participantes previstos enviaram, o ciclo passa a ENCERRADO e a síntese é gerada (CO06).

### CO06 — `encerrar(idCiclo)`

- **Referências:** CU-FB12, CU-FB06; RN-FB06, RN-FB07, RN-FB15 a RN-FB17.
- **Pré-condições:** ciclo ABERTO; prazo vencido ou todos os envios recebidos.
- **Pós-condições:** `situacao = ENCERRADO`; criada SINTESE_360 versão n em EM_REVISAO, com RESULTADO_SINTESE calculados, omitidos marcados e destaques sugeridos.

### CO07 — `compartilhar(idSintese, destinatarios)`

- **Referências:** CU-FB06; RF-FB07; RN-FB08; RNF-FB09.
- **Pré-condições:** síntese EM_REVISAO; ator é o administrador do ciclo.
- **Pós-condições:** se protegida, síntese COMPARTILHADA, DESTINATARIO_SINTESE criados, versão anterior SUBSTITUIDA, ciclo COMPARTILHADO e evento SINTESE_COMPARTILHADA criado. Caso contrário, síntese BLOQUEADA com `motivo_bloqueio`.

### CO08 — `verificar(idAcao, desfecho, dados)`

- **Referências:** CU-FB07; RF-FB11; RN-FB11.
- **Pré-condições:** ação ABERTA; ator verificador da ação ou responsável pela organização.
- **Pós-condições:** criado REGISTRO_ACAO do tipo correspondente. Conclusão: ação CONCLUIDA com evidência. Ajuste: ação ABERTA com nova `data_verificacao`. Encerramento: ação ENCERRADA com motivo. Se nenhuma ação do plano estiver ABERTA, o plano passa a CONCLUIDO.

## 4. Diagramas de sequência

### 4.1. Registrar feedback informal (CU-FB01)

![Sequência — registrar feedback informal](exportacoes/sequencia-registrar-feedback-informal.png)

### 4.2. Decidir solicitação (CU-FB03)

![Sequência — decidir solicitação](exportacoes/sequencia-decidir-solicitacao.png)

### 4.3. Enviar resposta ao 360° (CU-FB05)

![Sequência — enviar resposta ao 360°](exportacoes/sequencia-enviar-resposta-360.png)

### 4.4. Encerrar ciclo e gerar síntese (CU-FB12, CU-FB06)

![Sequência — encerrar ciclo e gerar síntese](exportacoes/sequencia-encerrar-ciclo-gerar-sintese.png)

### 4.5. Compartilhar síntese (CU-FB06)

![Sequência — compartilhar síntese](exportacoes/sequencia-compartilhar-sintese.png)

### 4.6. Verificar ação (CU-FB07)

![Sequência — verificar ação](exportacoes/sequencia-verificar-acao.png)

## 5. Diagramas de classes de projeto

### 5.1. Camada de domínio

![Classes de domínio](exportacoes/classes-dominio.png)

As raízes de agregado (FeedbackDireto, Ciclo360, Sintese360, PlanoDeAcao) são as únicas portas para alterar seus objetos internos e protegem as regras de estado. A diferença em relação ao esperado varia com o modo do ciclo e é calculada por uma estratégia (RN-FB15).

### 5.2. Camadas de aplicação e infraestrutura

![Classes de aplicação](exportacoes/classes-aplicacao.png)

| Controlador | Componente C4 | Casos de uso | Operações |
| --- | --- | --- | --- |
| ControladorFeedbackDireto | Feedback direto | CU-FB01, CU-FB02, CU-FB11 | CO01, CO02 |
| ControladorAprovacoes | Autonomia e aprovações | CU-FB03, CU-FB09 | CO03 |
| ControladorCiclos360 | Ciclos 360° | CU-FB04, CU-FB12 | CO04, CO06 |
| ControladorRespostas360 | Respostas 360° | CU-FB05 | CO05 |
| ControladorSintese | Síntese e devolutiva | CU-FB06 | CO07 |
| ControladorPlanos | Planos de ação | CU-FB07 | CO08 |
| ControladorHistorico | Histórico | CU-FB08 | — |

Os componentes Organização (CU-FB09), Roteiros e questionários (CU-FB10) e Autenticação (CU-FB13) seguem o mesmo formato, com um controlador, um repositório e as regras no domínio. Não foram detalhados porque são cadastros sem interação relevante entre objetos.

## 6. Limites

- O encerramento por prazo depende de um agendador de tarefas, cuja tecnologia não foi escolhida.
- A forma de guardar o vínculo entre resposta e autor (lacuna A04 da arquitetura) está representada por `RepositorioRespostas`, que é o único a lê-lo.
- Convites e lembretes por e-mail não estão modelados (PV-05 da [pauta de validação](../../validacao/pauta-validacao-stakeholder.md)).

## 7. Exportar imagens

A partir desta pasta:

```bash
for f in *.mmd; do npx -p @mermaid-js/mermaid-cli mmdc -i "$f" -o "exportacoes/${f%.mmd}.png" -b white -s 2; done
```
