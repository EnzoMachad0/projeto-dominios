# Modelos de domínio e de dados da reformulação

Modelos derivados da [lista geral](../../../reformulacao/lista-geral-reformulada.md) e da [especificação](../../../reformulacao/especificacao-requisitos-reformulada.md) reformuladas, do [processo de feedback da #61](../../processo/definicao-processo-feedback.md) e da [arquitetura C4, versão 0.2](../../arquitetura/README.md). Situação: **proposta para validação com a equipe e o stakeholder (#25)**.

Os [modelos da primeira etapa](../README.md) permanecem como foram entregues. Esta pasta segue a mesma opção de modelagem: um **modelo de domínio** conceitual (Larman, cap. 9) e um **MER** lógico, na notação pé de galinha. Os atributos, tipos e validações estão no [dicionário de dados](dicionario-dados.md).

| Arquivo | Conteúdo |
| --- | --- |
| [modelo-dominio.mmd](modelo-dominio.mmd) | Diagrama de classes conceitual |
| [mer-organizacao-acesso.mmd](mer-organizacao-acesso.mmd) | Organização, contas, cargos, vínculos de gestão, autonomia, aprovações, perguntas padrão e auditoria |
| [mer-feedback-planos.mmd](mer-feedback-planos.mmd) | Feedback direto e devolutiva do 360°, preparação formal, agenda, complementos, planos, ações e evidências |
| [mer-ciclo-360.mmd](mer-ciclo-360.mmd) | Modelos de questionário, ciclos, participantes, respostas e sínteses |
| `exportacoes/*.png` | Imagens geradas a partir das fontes |

Para regenerar as imagens:

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i modelo-dominio.mmd -o exportacoes/modelo-dominio.png -b white -s 2
```

## 1. Modelo de domínio

![Modelo de domínio](exportacoes/modelo-dominio.png)

### Conceitos

| Conceito | Descrição |
| --- | --- |
| Organização | Empresa que usa a aplicação. Todo registro pertence a uma organização, e nenhuma consulta cruza organizações (RN-FB01, AD07). |
| Usuário | Conta com um perfil: Responsável pela organização, Gestor ou Colaborador. Pode ter um gestor, sem ciclos na hierarquia (RN-FB18). |
| Cargo | Função ocupada pelo usuário. Seleciona as perguntas padrão do feedback formal (RN-FB12). |
| Autonomia do gestor | Define se o gestor cria feedback direto para seus liderados sem aprovação (RF-FB17). |
| Solicitação de aprovação | Pedido do gestor sem autonomia para um feedback e seu agendamento, com destinatário, modalidade, situação e decisão (RN-FB19). |
| Feedback | Devolutiva registrada com data, origem, destinatário, fato e contexto, impacto, mensagem e classificação (RN-FB02). Tem duas especializações. |
| Feedback direto | Conversa informal ou formal entre duas pessoas, com quem deu, quem recebeu e quem registrou (RF-FB02 a RF-FB04). |
| Devolutiva do ciclo | Registro da conversa sobre a síntese do 360°, com pontos fortes e prioridades. A origem é apresentada por perspectiva (RF-FB08, RN-FB02). |
| Preparação formal | Objetivo, período, critérios, perguntas e autoavaliação de uma conversa formal (RF-FB03). |
| Pergunta da conversa | Cópia fixa de uma pergunta padrão, ou pergunta específica, usada em uma preparação (RN-FB12, AD08). |
| Contribuição do participante | Fato acrescentado por um participante durante a preparação (RF-FB03). |
| Agendamento | Data e hora da conversa, com histórico de reagendamentos e cancelamentos (RF-FB16, RN-FB20). |
| Complemento | Correção ou complemento vinculado a um feedback, com autoria e data próprias; o original não muda (RN-FB10). |
| Evidência | Descrição ou referência a documento existente, ligada a um feedback ou a um acompanhamento (RF-FB09). |
| Plano de ação e ação | Ações vinculadas ao feedback que as motivou, com executor, verificador, prazos e evidência esperada (RF-FB10). |
| Registro de acompanhamento | Progresso, conclusão, ajuste ou encerramento de uma ação (RF-FB11, RN-FB11). |
| Modelo de questionário, competência e pergunta do modelo | Questionários 360° reutilizáveis, com perguntas por competência e perspectivas que as respondem (RF-FB13, RN-FB13). |
| Ciclo 360° | Coleta sobre uma pessoa avaliada, com objetivo, período, prazo, escala e modo de comparação (RF-FB05, RF-FB14). |
| Pergunta do ciclo | Cópia fixa da pergunta no momento da abertura, com nota esperada no modo de referência única (RN-FB13, RN-FB15). |
| Participante do ciclo | Pessoa convidada, em uma única perspectiva (RN-FB04). |
| Resposta 360° e item de resposta | Envio final do participante, com nota, indicação de observação insuficiente e exemplo por pergunta (RF-FB06, RN-FB14). |
| Síntese e resultado agregado | Versões da síntese do ciclo e médias por pergunta ou competência e perspectiva, com omissões motivadas (RF-FB07, RF-FB15, RN-FB07). |

## 2. MER

### 2.1 Organização e acesso

![MER de organização e acesso](exportacoes/mer-organizacao-acesso.png)

### 2.2 Feedback e planos de ação

![MER de feedback e planos](exportacoes/mer-feedback-planos.png)

`FEEDBACK` guarda as três modalidades. No 360°, `id_quem_deu` fica nulo, a origem é apresentada por perspectiva e `id_ciclo` liga a devolutiva ao ciclo. `PREPARACAO_FORMAL` existe apenas para o formal.

### 2.3 Ciclo 360°

![MER do ciclo 360°](exportacoes/mer-ciclo-360.png)

## 3. Restrições principais

| Restrição | Regra |
| --- | --- |
| Toda tabela com dados de negócio guarda `id_organizacao`, diretamente ou pelo registro pai, e as consultas filtram por ela | RN-FB01 · AD07 |
| `USUARIO.id_gestor` pertence à mesma organização e não forma ciclo | RN-FB18 |
| O gestor só registra feedback direto em que é quem deu e quem recebeu é seu liderado imediato, com autonomia ou solicitação aprovada | RN-FB19 |
| Feedback formal só passa a `REGISTRADO` com plano e ao menos uma ação | RN-FB03 |
| `PERGUNTA_CONVERSA` e `PERGUNTA_CICLO` são cópias; mudar o catálogo ou o modelo não as altera | RN-FB12, RN-FB13 · AD08 |
| `CICLO_360.id_administrador` é diferente de `id_avaliado` | RN-FB04 |
| Cada usuário participa uma vez por ciclo, em uma perspectiva; um `RESPOSTA_360` por participante | RN-FB04, RN-FB06 |
| Envios após `encerra_em` ou com ciclo encerrado ou cancelado são rejeitados | RN-FB06 |
| `ACAO` só passa a `CONCLUIDA` com acompanhamento de conclusão registrado pelo verificador; `ENCERRADA` exige motivo | RN-FB11 |
| Registros não são apagados; correções viram `COMPLEMENTO` e cancelamentos guardam autoria e data | RN-FB10, RN-FB20 |

### 3.1 Sigilo das respostas do 360° (lacuna A04 da arquitetura)

O vínculo entre a resposta e seu autor fica em `RESPOSTA_360.id_participante`. Ele é necessário para impedir um segundo envio e para o autor consultar a própria resposta. Seguindo a AD06:

- `RESPOSTA_360` e `ITEM_RESPOSTA` só são lidas pelo componente Respostas 360°, e apenas para o próprio autor.
- A coordenação vê a pendência por `PARTICIPANTE_CICLO.enviado_em`, sem acesso ao conteúdo (RN-FB05).
- `RESULTADO_AGREGADO` não guarda nenhuma referência a participantes ou respostas; só médias, contagens e omissões (RN-FB07, RN-FB08).

## 4. Rastreabilidade

| Conceito | Entidades | Requisitos | Casos de uso |
| --- | --- | --- | --- |
| Organização, usuário, cargo e vínculo | ORGANIZACAO, USUARIO, CARGO | RF-FB01 · RN-FB01, RN-FB18 | CU-FB07, CU-FB08 |
| Autonomia e aprovação | AUTONOMIA_GESTOR, SOLICITACAO_APROVACAO | RF-FB17 · RN-FB19 | CU-FB09 |
| Perguntas padrão | PERGUNTA_PADRAO, PERGUNTA_CONVERSA | RF-FB12 · RN-FB12 | CU-FB02, CU-FB11 |
| Feedback direto | FEEDBACK, PREPARACAO_FORMAL, CONTRIBUICAO, AGENDAMENTO | RF-FB02 a RF-FB04, RF-FB16 · RN-FB02, RN-FB03, RN-FB19, RN-FB20 | CU-FB01, CU-FB02, CU-FB10 |
| Histórico, complementos e evidências | COMPLEMENTO, EVIDENCIA | RF-FB09, RF-FB18 · RN-FB09, RN-FB10 | CU-FB15 |
| Plano de ação | PLANO_ACAO, ACAO, ACOMPANHAMENTO | RF-FB10, RF-FB11 · RN-FB03, RN-FB09, RN-FB11 | CU-FB06 |
| Modelos de questionário | MODELO_QUESTIONARIO, COMPETENCIA, PERGUNTA_MODELO | RF-FB13 · RN-FB13 | CU-FB12 |
| Ciclo 360° e respostas | CICLO_360, PERGUNTA_CICLO, PARTICIPANTE_CICLO, RESPOSTA_360, ITEM_RESPOSTA | RF-FB05, RF-FB06, RF-FB14 · RN-FB04 a RN-FB06, RN-FB13 a RN-FB15 | CU-FB03, CU-FB04, CU-FB13 |
| Síntese e devolutiva | SINTESE, RESULTADO_AGREGADO, FEEDBACK (CICLO_360) | RF-FB07, RF-FB08, RF-FB15 · RN-FB07, RN-FB08, RN-FB15 a RN-FB17 · RNF-FB09 | CU-FB05, CU-FB14 |
| Auditoria | EVENTO_AUDITORIA | RNF-FB06 | CU-FB05, CU-FB08, CU-FB09 |

## 5. Dúvidas registradas

- Quem cadastra a organização e o responsável inicial (lacuna A07 da arquitetura). O modelo prevê a entidade, mas não o caso de uso.
- Um usuário pode ter mais de um perfil? O modelo assume um perfil por conta, como sugere a seção 4 da lista geral.
- Os grupos de relação do 360° (`perspectiva`) foram propostos como autoavaliação, gestor, par, liderado e outro. A lista definitiva depende da validação.
- A política de retenção dos dados não está nos requisitos reformulados. A especificação suplementar remete ao [levantamento documental](../../../levantamento/pesquisa-documental.md).
