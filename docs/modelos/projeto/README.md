# Modelo de projeto (design)

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para revisão da equipe**.

Detalha como o sistema cumpre os requisitos por dentro, abaixo do nível 3 da [visão arquitetural C4](../arquitetura/README.md). Segue a sequência de Larman (*Utilizando UML e padrões*): contratos de operação, diagramas de interação e diagrama de classes de projeto, guiados pelos [padrões de projeto](padroes-de-projeto.md). Nenhuma linguagem foi escolhida (AD05): nomes e tipos são ilustrativos. Os dados persistidos estão no [MER](../dominio/modelo-entidade-relacionamento.md).

## 1. Artefatos

| Artefato | Fonte | Casos de uso |
| --- | --- | --- |
| Estado do feedback direto | [estado-feedback-direto.mmd](estado-feedback-direto.mmd) | CU-01, CU-02, CU-11 |
| Estado do ciclo 360° | [estado-ciclo-360.mmd](estado-ciclo-360.mmd) | CU-04, CU-05, CU-12 |
| Estado da síntese 360° | [estado-sintese.mmd](estado-sintese.mmd) | CU-06 |
| Estado da ação do plano | [estado-acao.mmd](estado-acao.mmd) | CU-07 |
| Sequência: registrar feedback informal | [sequencia-registrar-feedback-informal.mmd](sequencia-registrar-feedback-informal.mmd) | CU-01 |
| Sequência: enviar resposta ao 360° | [sequencia-enviar-resposta-360.mmd](sequencia-enviar-resposta-360.mmd) | CU-05 |
| Sequência: encerrar ciclo e gerar síntese | [sequencia-encerrar-ciclo-gerar-sintese.mmd](sequencia-encerrar-ciclo-gerar-sintese.mmd) | CU-12, CU-06 |
| Sequência: compartilhar síntese | [sequencia-compartilhar-sintese.mmd](sequencia-compartilhar-sintese.mmd) | CU-06 |
| Sequência: verificar ação | [sequencia-verificar-acao.mmd](sequencia-verificar-acao.mmd) | CU-07 |
| Classes de domínio | [classes-dominio.mmd](classes-dominio.mmd) | Todos |
| Classes de aplicação | [classes-aplicacao.mmd](classes-aplicacao.mmd) | Todos |

As imagens estão em [exportacoes/](exportacoes/).

## 2. Diagramas de estado

### 2.1. Feedback direto

![Estado do feedback direto](exportacoes/estado-feedback-direto.png)

O informal nasce REGISTRADO. O formal passa por EM_PREPARACAO e só chega a REGISTRADO com um plano de ao menos uma ação (RN03). Um registro não volta a ser editado: correções viram complementos (RN10).

### 2.2. Ciclo 360°

![Estado do ciclo 360°](exportacoes/estado-ciclo-360.png)

O prazo pode ser prorrogado enquanto o ciclo está ABERTO, sem mudar a situação (RN06.6). O cancelamento é possível até o compartilhamento da síntese (RN06). Depois de COMPARTILHADO, o ciclo permanece encerrado e correções geram nova versão da síntese (RN08).

### 2.3. Síntese 360°

![Estado da síntese](exportacoes/estado-sintese.png)

### 2.4. Ação do plano

![Estado da ação](exportacoes/estado-acao.png)

## 3. Contratos de operação

### CO01 — `registrarInformal(dados)`

- **Referências:** CU-01; RF02; RN02, RN19.
- **Pré-condições:** registrador autenticado; registrador é o gestor imediato do destinatário ou um responsável pela organização (RN19). Nenhuma autorização prévia é exigida.
- **Pós-condições:** criado FEEDBACK_DIRETO com `modalidade = INFORMAL`, `situacao = REGISTRADO` e origem igual ao registrador (RN19.5).

### CO02 — `registrarConversa(idFeedback, dados, plano)`

- **Referências:** CU-02; RF04, RF10; RN03.
- **Pré-condições:** feedback formal em EM_PREPARACAO; registrador com permissão; plano com ao menos uma ação completa.
- **Pós-condições:** campos da RN02 preenchidos; `situacao = REGISTRADO`; criado PLANO_ACAO EM_ANDAMENTO com as ações ABERTAS; tudo na mesma transação.

### CO03 — removido

O contrato `decidir(idSolicitacao, decisao)` foi removido com o fluxo de aprovação (PV-12). O identificador não é reutilizado.

### CO04 — `abrir(idCiclo)`

- **Referências:** CU-04; RF05; RN04, RN05, RN13.
- **Pré-condições:** ciclo EM_PREPARACAO; administrador diferente da pessoa avaliada; ao menos duas perspectivas de outras pessoas com participantes confirmados; `encerra_em` futuro; no modo REFERENCIA_UNICA, nota esperada em todas as perguntas.
- **Pós-condições:** `situacao = ABERTO`; perguntas, escala, modo, prazo e participantes fixados; evento CICLO_ABERTO criado.

### CO05 — `enviar(idCiclo, itens)`

- **Referências:** CU-05; RF06; RN05, RN06, RN14.
- **Pré-condições:** ciclo ABERTO e antes de `encerra_em`; ator participante confirmado sem envio; um item válido por pergunta aplicável.
- **Pós-condições:** criada RESPOSTA_360 com seus itens; se todos os participantes previstos enviaram, o ciclo passa a ENCERRADO e a síntese é gerada (CO06).

### CO06 — `encerrar(idCiclo)`

- **Referências:** CU-12, CU-06; RN06, RN07, RN15 a RN17.
- **Pré-condições:** ciclo ABERTO; prazo vencido ou todos os envios recebidos.
- **Pós-condições:** `situacao = ENCERRADO`; criada SINTESE_360 versão n em EM_REVISAO, com RESULTADO_SINTESE calculados, omitidos marcados e destaques sugeridos.

### CO07 — `compartilhar(idSintese)`

- **Referências:** CU-06; RF07; RN08, RN08.7; RNF09.
- **Pré-condições:** síntese EM_REVISAO; ator é o administrador do ciclo.
- **Pós-condições:** se protegida, síntese COMPARTILHADA, DESTINATARIO_SINTESE criados para a pessoa avaliada e seu gestor imediato vigente, versão anterior SUBSTITUIDA, ciclo COMPARTILHADO e evento SINTESE_COMPARTILHADA criado. Caso contrário, síntese BLOQUEADA com `motivo_bloqueio`.

### CO08 — `verificar(idAcao, desfecho, dados)`

- **Referências:** CU-07; RF11; RN11.
- **Pré-condições:** ação ABERTA; ator verificador da ação ou responsável pela organização.
- **Pós-condições:** criado REGISTRO_ACAO do tipo correspondente. Conclusão: ação CONCLUIDA com evidência. Ajuste: ação ABERTA com nova `data_verificacao`. Encerramento: ação ENCERRADA com motivo. Se nenhuma ação do plano estiver ABERTA, o plano passa a CONCLUIDO.

### CO09 — `prorrogar(idCiclo, novoEncerramento)`

- **Referências:** CU-12; RF06.9; RN05.1, RN06.6.
- **Pré-condições:** ciclo ABERTO; ator é o administrador do ciclo; `novoEncerramento` posterior ao `encerra_em` atual.
- **Pós-condições:** `encerra_em` = `novoEncerramento`; evento PRAZO_PRORROGADO criado com o prazo anterior; respostas e participantes inalterados.

### CO10 — `anonimizarVencidos(agora)`

- **Referências:** CU-14; RF19.7; RN21.2, RN21.3.
- **Pré-condições:** organização com `prazo_retencao_meses` definido.
- **Pós-condições:** cada feedback direto e cada ciclo 360° cujo prazo venceu, contado do registro ou do encerramento, tem as referências a contas redirecionadas para contas substitutas anônimas, os textos livres trocados pelo aviso de remoção e `anonimizado_em` preenchido; resultados agregados preservados; evento REGISTRO_ANONIMIZADO criado.

## 4. Diagramas de sequência

### 4.1. Registrar feedback informal (CU-01)

![Sequência — registrar feedback informal](exportacoes/sequencia-registrar-feedback-informal.png)

### 4.2. Enviar resposta ao 360° (CU-05)

![Sequência — enviar resposta ao 360°](exportacoes/sequencia-enviar-resposta-360.png)

### 4.3. Encerrar ciclo e gerar síntese (CU-12, CU-06)

![Sequência — encerrar ciclo e gerar síntese](exportacoes/sequencia-encerrar-ciclo-gerar-sintese.png)

### 4.4. Compartilhar síntese (CU-06)

![Sequência — compartilhar síntese](exportacoes/sequencia-compartilhar-sintese.png)

### 4.5. Verificar ação (CU-07)

![Sequência — verificar ação](exportacoes/sequencia-verificar-acao.png)

## 5. Diagramas de classes de projeto

### 5.1. Camada de domínio

![Classes de domínio](exportacoes/classes-dominio.png)

As raízes de agregado (FeedbackDireto, Ciclo360, Sintese360, PlanoDeAcao) são as únicas portas para alterar seus objetos internos e protegem as regras de estado. A diferença em relação ao esperado varia com o modo do ciclo e é calculada por uma estratégia (RN15).

### 5.2. Camadas de aplicação e infraestrutura

![Classes de aplicação](exportacoes/classes-aplicacao.png)

| Controlador | Componente C4 | Casos de uso | Operações |
| --- | --- | --- | --- |
| ControladorFeedbackDireto | Feedback direto | CU-01, CU-02, CU-11 | CO01, CO02 |
| ControladorCiclos360 | Ciclos 360° | CU-04, CU-12 | CO04, CO06, CO09 |
| ControladorRespostas360 | Respostas 360° | CU-05 | CO05 |
| ControladorSintese | Síntese e devolutiva | CU-06 | CO07 |
| ControladorPlanos | Planos de ação | CU-07 | CO08 |
| ControladorHistorico | Histórico | CU-08 | — |
| ControladorPrivacidade | Privacidade | CU-14 | CO10 |

Os componentes Organização (CU-09), Roteiros e questionários (CU-10) e Autenticação (CU-13) seguem o mesmo formato, com um controlador, um repositório e as regras no domínio. Não foram detalhados porque são cadastros sem interação relevante entre objetos.

## 6. Limites

- O encerramento por prazo e a anonimização rodam no processo de tarefas agendadas (AD09), cuja tecnologia não foi escolhida. Se a tarefa atrasar, o envio de resposta continua recusado depois de `encerra_em` (CO05).
- A forma de guardar o vínculo entre resposta e autor (lacuna A04 da arquitetura) está representada por `RepositorioRespostas`, que é o único a lê-lo.
- Avisos de pendência ficam só na aplicação, e o e-mail só serve para recuperar o acesso (RN22.1, PV-05 da [pauta de validação](../../validacao/pauta-validacao-stakeholder.md)).

## 7. Exportar imagens

A partir desta pasta:

```bash
for f in *.mmd; do npx -p @mermaid-js/mermaid-cli mmdc -i "$f" -o "exportacoes/${f%.mmd}.png" -b white -s 2; done
```
