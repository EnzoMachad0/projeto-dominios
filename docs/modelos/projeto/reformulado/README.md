# Modelo de projeto da reformulação

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta para revisão da equipe e validação (#25)**.

Detalha, abaixo do nível 3 da [arquitetura C4, versão 0.2](../../arquitetura/README.md), como o sistema cumpre os [requisitos reformulados](../../../reformulacao/lista-geral-reformulada.md). Usa as entidades do [modelo de dados reformulado](../../dominio/reformulado/README.md) e os [casos de uso reformulados](../../../casos-de-uso/reformulados/README.md). O [modelo de projeto da primeira etapa](../README.md) e os [padrões de projeto](../padroes-de-projeto.md) permanecem como foram entregues. Os padrões são citados aqui pelos mesmos identificadores (PP01 a PP22).

Segue a mesma sequência de Larman: estados → contratos de operação → diagramas de sequência → classes de projeto. Nenhuma linguagem foi escolhida (AD05): nomes e tipos são ilustrativos.

| Artefato | Arquivos |
| --- | --- |
| [Diagramas de estado](#1-diagramas-de-estado) | `estado-*.mmd` |
| [Contratos de operação](#2-contratos-de-operação) | Este README |
| [Diagramas de sequência](#3-diagramas-de-sequência) | `sequencia-*.mmd` |
| [Classes de projeto](#4-classes-de-projeto) | `classes-*.mmd` |
| Imagens geradas | `exportacoes/*.png` |

## 1. Diagramas de estado

### 1.1 Feedback direto

![Estados do feedback direto](exportacoes/estado-feedback-direto.png)

### 1.2 Solicitação de aprovação

![Estados da solicitação](exportacoes/estado-solicitacao.png)

### 1.3 Ciclo 360°

![Estados do ciclo 360°](exportacoes/estado-ciclo-360.png)

### 1.4 Síntese do 360°

![Estados da síntese](exportacoes/estado-sintese.png)

### 1.5 Ação e plano de ação

![Estados da ação](exportacoes/estado-acao.png)

## 2. Contratos de operação

### CO-FB01 — `registrarInformal(dados)`

- **Referências:** CU-FB01 · RF-FB02 · RN-FB01, RN-FB02, RN-FB19.
- **Pré-condições:** usuário ativo. É o responsável, ou o gestor que deu o feedback a um liderado imediato com autonomia ou solicitação aprovada e ainda não usada.
- **Pós-condições:** um `FEEDBACK` INFORMAL em REGISTRADO com quem deu, quem recebeu, quem registrou e os campos da RN-FB02. A solicitação usada fica vinculada. Um evento de auditoria é gravado na mesma transação (AD03).

### CO-FB02 — `registrarFormal(idFeedback, registro, acoes)`

- **Referências:** CU-FB02 · RF-FB04, RF-FB10 · RN-FB02, RN-FB03.
- **Pré-condições:** feedback FORMAL em EM_PREPARACAO; o usuário tem a mesma autorização do CO-FB01.
- **Pós-condições:** o feedback passa a REGISTRADO, com `PLANO_ACAO` EM_ANDAMENTO e ao menos uma `ACAO` ABERTA. Sem ação, nada é gravado.

### CO-FB03 — `enviar(idCiclo, itens)`

- **Referências:** CU-FB04 · RF-FB06 · RN-FB05, RN-FB06, RN-FB14.
- **Pré-condições:** o usuário é participante do ciclo, o ciclo está ABERTO, `encerra_em` não venceu e não há envio anterior.
- **Pós-condições:** uma `RESPOSTA_360` com um item por pergunta aplicável à perspectiva. `PARTICIPANTE_CICLO.enviado_em` é preenchido. Se era o último participante, o ciclo passa a ENCERRADO e a síntese é gerada. Nenhum evento de auditoria guarda o conteúdo.

### CO-FB04 — `encerrarVencidos(agora)`

- **Referências:** CU-FB13 · RF-FB06, RF-FB07 · RN-FB06, RN-FB07.
- **Pré-condições:** ciclos ABERTOS com `encerra_em` vencido. Disparada pelo tempo, sem ator humano.
- **Pós-condições:** cada ciclo passa a ENCERRADO, novos envios são rejeitados e uma `SINTESE` GERADA é criada a partir de `notasAgregadas` (AD06), com omissões abaixo de três notas válidas.

### CO-FB05 — `liberar(idSintese)`

- **Referências:** CU-FB05 · RF-FB07 · RN-FB07, RN-FB08 · RNF-FB09.
- **Pré-condições:** síntese REVISADA; o usuário conduz a devolutiva do ciclo.
- **Pós-condições:** se a proteção de autoria se aplica, a síntese passa a COMPARTILHADA, com quem liberou e quando, e o ciclo passa a COMPARTILHADO. Se não, a síntese passa a BLOQUEADA com o motivo, e o conteúdo continua restrito.

### CO-FB06 — `verificar(idAcao, tipo, dados)`

- **Referências:** CU-FB06 · RF-FB11 · RN-FB09, RN-FB11.
- **Pré-condições:** ação ABERTA; o usuário é o verificador.
- **Pós-condições:** um `ACOMPANHAMENTO` do tipo informado. Conclusão exige evidência e muda a ação para CONCLUIDA. Ajuste exige oportunidade e apoio e nova data. Encerramento exige motivo e muda para ENCERRADA. O plano passa a TERMINADO quando não restam ações abertas.

## 3. Diagramas de sequência

### 3.1 Registrar feedback informal (CU-FB01)

![Sequência: registrar informal](exportacoes/sequencia-registrar-informal.png)

### 3.2 Registrar feedback formal (CU-FB02)

![Sequência: registrar formal](exportacoes/sequencia-registrar-formal.png)

### 3.3 Responder ao 360° (CU-FB04)

![Sequência: responder ao 360°](exportacoes/sequencia-responder-360.png)

### 3.4 Revisar e compartilhar a síntese (CU-FB05)

![Sequência: liberar síntese](exportacoes/sequencia-liberar-sintese.png)

### 3.5 Verificar ação do plano (CU-FB06)

![Sequência: verificar ação](exportacoes/sequencia-verificar-acao.png)

## 4. Classes de projeto

### 4.1 Domínio

![Classes de domínio](exportacoes/classes-dominio.png)

### 4.2 Aplicação e infraestrutura

![Classes de aplicação](exportacoes/classes-aplicacao.png)

Cada controlador corresponde a um componente de negócio da arquitetura C4 v0.2. `ControladorHistorico` só lê. `EncerradorCiclos` representa o ator Tempo do CU-FB13.

## 5. Padrões aplicados

| Padrão | Onde | Motivo |
| --- | --- | --- |
| PP01 Especialista | `Acao.concluir`, `Ciclo360.aceitaEnvio`, `ConteudoFeedback.validar` | A regra fica com quem tem os dados (RN-FB02, RN-FB06, RN-FB11) |
| PP03 Controlador | Um controlador por componente da C4 | Cada caso de uso tem um ponto de entrada |
| PP07 e PP19 Invenção pura e política | `PoliticaAcesso`, `ProtecaoAutoria`, `CalculadoraSintese` | Acesso, proteção de autoria e cálculo testáveis sem dados reais (RNF-FB07) |
| PP10 Estado | `FeedbackDireto`, `Ciclo360`, `Sintese`, `Acao`, solicitação | Transições permitidas explícitas (seção 1) |
| PP13 Observador e PP17 Unidade de trabalho | `UnidadeDeTrabalho` e `Auditoria` | Operação e evento gravados juntos (AD03, RNF-FB05) |
| PP16 Repositório | `RepositorioRespostas360` | Só ele lê as respostas individuais, e só oferece ao exterior `doAutor` e `notasAgregadas` (AD06) |
| PP18 Bloqueio pessimista | Envio 360°, registro formal, liberação, verificação | Impede envio duplicado e publicação parcial (RNF-FB05) |
| PP20 Exclusão lógica | Todas as entidades | Nada é apagado (RN-FB10, RN-FB20) |
| PP21 Cópia imutável | `PerguntaCiclo`, `PerguntaConversa` | Catálogos editáveis sem alterar conversas e ciclos abertos (AD08) |
| PP22 Objeto de transferência | Respostas da API | Cada perfil recebe só o que pode ver (RN-FB09) |

A herança `Feedback` → `FeedbackDireto` e `DevolutivaCiclo` aplica o polimorfismo (PP06): o histórico (RF-FB09, RF-FB18) trata os dois tipos da mesma forma, e a origem é exibida como pessoa ou como perspectiva.

## 6. Limites

- Os casos de uso resumidos (CU-FB07 a CU-FB15) não têm sequência própria; os contratos e estados cobrem suas regras principais.
- Notificações por e-mail não foram modeladas, pois dependem da lacuna A01 da arquitetura.
- A tecnologia e a forma de autenticação seguem em aberto (AD05, A02).

## 7. Exportar imagens

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i estado-ciclo-360.mmd -o exportacoes/estado-ciclo-360.png -b white -s 2
```
