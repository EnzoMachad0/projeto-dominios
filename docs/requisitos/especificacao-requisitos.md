# Especificação de requisitos

Versão 0.1 — 8 de dezembro de 2026. Situação: **proposta, aguardando validação com o stakeholder**. Estrutura baseada na IEEE 830.

## 1. Introdução

### 1.1. Propósito

Este documento detalha os requisitos da aplicação web de feedback: o contexto em que ela opera, as funções, os perfis de usuário, as restrições e os critérios para verificar seu comportamento. Destina-se à equipe do projeto, à professora da disciplina e ao stakeholder, que valida os requisitos.

### 1.2. Escopo

A aplicação web apoia o registro e o acompanhamento de feedbacks diretos e conduz a coleta de respostas do 360°. O pedido de feedback direto e a conversa acontecem entre as pessoas. O sistema registra a conversa e define, pela hierarquia, quem pode criar cada registro, sem etapa de autorização.

O objetivo é permitir que a organização recupere feedbacks anteriores, prepare conversas com evidências, ouça diferentes perspectivas sem expor a autoria das respostas do 360° e verifique se as ações acordadas deram resultado ([visão](../visao.md), seção 2).

### 1.3. Definições, acrônimos e abreviações

| Termo | Definição |
| --- | --- |
| RF, RNF, RN | Requisito funcional, requisito não funcional e regra de negócio, definidos na [lista geral](lista-geral.md). |
| CA | Critério de aceitação, definido na seção 3.6. |
| Feedback direto | Devolutiva entre duas pessoas, informal (sobre um fato pontual) ou formal (preparada, com critérios e plano de ação). |
| Feedback 360° | Ciclo de coleta e devolutiva que reúne perspectivas de diferentes relações de trabalho sobre uma pessoa avaliada. |
| Perspectiva | Grupo de relação de trabalho de quem responde ao 360°, como gestor, colega ou liderado. |
| Síntese | Resultado agregado do 360°, revisado antes de ser compartilhado. |
| Plano de ação | Conjunto de ações vinculadas a um feedback, com executor, verificador, prazo e evidência esperada. |

Os demais termos estão no [glossário do dicionário de dados](../dicionario-dados.md#glossário) e nos [conceitos de feedback](../modelos/processo/conceitos-feedback.md).

### 1.4. Referências

- [Documento de visão](../visao.md)
- [Definição do processo de feedback (#61)](../modelos/processo/definicao-processo-feedback.md) e [modelos BPMN](../modelos/processo/README.md)
- [Lista geral de requisitos](lista-geral.md) e [especificação suplementar](especificacao-suplementar.md)
- [Dicionário de dados e glossário](../dicionario-dados.md) e [modelo de domínio e MER](../modelos/dominio/README.md)
- [Arquitetura C4](../modelos/arquitetura/README.md)
- [Pesquisa documental sobre LGPD e ISO/IEC 25010](../levantamento/pesquisa-documental.md)
- IEEE Std 830-1998, *Recommended Practice for Software Requirements Specifications*
- ISO/IEC 25010:2023, *Product quality model*
- Lei nº 13.709/2018, Lei Geral de Proteção de Dados Pessoais (LGPD)

### 1.5. Visão geral do documento

A seção 2 descreve o produto, seus usuários, restrições e dependências. A seção 3 traz os requisitos específicos: interfaces, fluxos funcionais, desempenho, restrições de projeto, atributos de qualidade e critérios de aceitação. A seção 4 trata da validação e a seção 5 lista os artefatos derivados. O texto completo de cada requisito está na [lista geral](lista-geral.md); esta especificação o detalha sem repeti-lo.

## 2. Descrição geral

### 2.1. Perspectiva do produto

A aplicação é um sistema novo e independente, usado pelo navegador. Ela não substitui nem integra sistemas de RH. Externamente, depende de um serviço de e-mail para a recuperação de acesso e pode delegar a autenticação a um provedor de identidade. Internamente, divide-se em aplicação web, API, banco de dados relacional e logs técnicos, com cópia de segurança em local separado ([arquitetura, níveis 1 e 2](../modelos/arquitetura/README.md#3-nível-1--contexto-do-sistema)).

### 2.2. Funções do produto

| Função | Requisitos |
| --- | --- |
| Administrar contas, perfis, cargos, hierarquia de gestão e perguntas padrão | RF01, RF12 |
| Agendar, preparar e registrar feedback direto informal e formal | RF02 a RF04, RF16 |
| Preparar e abrir o 360°, acompanhar a coleta e prorrogar o prazo até o encerramento, com questionário e modo de comparação | RF05, RF06, RF13, RF14 |
| Gerar, revisar e compartilhar a síntese do 360° e registrar a devolutiva | RF07, RF08, RF15 |
| Registrar e acompanhar planos de ação | RF10, RF11 |
| Consultar o histórico autorizado e registrar correções e complementos | RF09, RF18 |
| Apresentar o aviso de privacidade, permitir consultar e exportar os próprios dados e aplicar a retenção | RF19 |

### 2.3. Características dos usuários

| Perfil | Acesso |
| --- | --- |
| Responsável pela organização (perfil) | Administra contas, perfis, cargos, hierarquia, perguntas padrão e modelos de questionário. Cria feedback direto para qualquer pessoa da organização e consulta todo o histórico dela. É o único que cria, conduz e cancela ciclos 360°. |
| Colaborador (perfil) | Consulta os feedbacks em que participou. Pode acrescentar fatos, apresentar autoavaliação em um feedback já criado e registrar progresso ou evidências das ações atribuídas. Responde ao 360° quando convidado. Sem liderados, não cria feedback direto. |
| Gestor (papel) | Qualquer conta com liderados diretos, inclusive o responsável. Cria, agenda e registra feedback direto e plano de ação para seus liderados diretos, sem autorização. Consulta o histórico de feedback direto dos liderados diretos atuais, inclusive o anterior ao vínculo, e recebe a síntese do 360° deles. Pode ser liderado de outro gestor. |

Os usuários são pessoas da organização que participam do processo de feedback. Nenhum perfil exige conhecimento técnico. A autorização considera organização, perfil, vínculo de gestão e participação. Como o papel de gestor vem da hierarquia, as mesmas regras atendem a organizações com um único gestor ou com vários níveis de gestão. Respostas individuais do 360° ficam disponíveis apenas para quem as enviou. [Matriz de perfis de acesso](lista-geral.md#4-perfis-de-acesso)

### 2.4. Restrições

- **Plataforma:** aplicação web para as versões estáveis do Chrome e do Firefox, sem aplicativo móvel (RNF03). O uso em celular depende do PV-08.
- **Segurança:** comunicação por HTTPS e autorização verificada no servidor em cada operação (RNF06).
- **Privacidade:** tratamento de dados pessoais conforme a LGPD. A resposta individual do 360° é privada, e, na síntese, as perspectivas de par, liderado e outra só aparecem com ao menos três notas válidas por pergunta. Abaixo disso, as notas vão para o grupo "outros" ou são omitidas, e as notas do gestor aparecem identificadas (RN05, RN07).
- **Separação entre organizações:** nenhum dado é consultado fora da organização a que pertence (RN01).
- **Tecnologia:** linguagem, framework e hospedagem ainda não foram definidos ([decisão AD05 da arquitetura](../modelos/arquitetura/README.md#6-decisões-arquiteturais-propostas)).

### 2.5. Suposições e dependências

- A organização e seu responsável inicial já estão cadastrados quando o sistema começa a ser usado. Quem faz esse cadastro ainda não foi definido (PV-06).
- A recuperação de acesso depende de um serviço de e-mail. Convites, pendências e prazos são avisados só na aplicação (RN22.1), proposta da equipe a confirmar no PV-05.
- As conversas de feedback acontecem fora do sistema, que registra seu preparo, resultado e acompanhamento.
- Os requisitos marcados como **Pendente** na lista geral dependem dos pontos da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

### 2.6. Requisitos adiados

- Requisitos de LGPD levantados na pesquisa documental e não incorporados ao RF19 e à RN21, como canal do encarregado, registro de requisições de titulares e relatório das operações de tratamento (PV-08).
- Autenticação multifator e metas de perda máxima de dados e de tempo de restauração (PV-07).
- Integração com sistemas de RH (lacuna A03 da arquitetura).

## 3. Requisitos específicos

### 3.1. Interfaces externas

| Interface | Descrição | Requisitos |
| --- | --- | --- |
| Usuário | Telas web em português, operáveis por teclado, com foco visível, campos rotulados e mensagens que indicam o que corrigir sem perder o que foi preenchido. As telas previstas estão no [inventário de protótipos](../prototipos/README.md). | RNF03, RNF04 |
| Software | Serviço de e-mail para recuperação de acesso. Provedor de identidade opcional, se a autenticação não for própria (lacuna A02). | RF01 |
| Comunicação | HTTPS entre navegador e servidor. | RNF06 |

### 3.2. Requisitos funcionais

Os requisitos funcionais RF01 a RF19 e as regras de negócio RN01 a RN22 estão na [lista geral](lista-geral.md). Cada um é um requisito pai dividido em filhos singulares e verificáveis (RF01.1, RF01.2...), cada filho com fonte, prioridade e situação. Os fluxos abaixo mostram como eles se combinam. Os passos detalhados, alternativas e exceções estão nos [casos de uso](../casos-de-uso/README.md).

#### 3.2.1. Feedback direto informal

1. O gestor registra o feedback que deu a um liderado direto. O responsável pode registrar o feedback que deu a qualquer pessoa da organização. Um colaborador sem liderados não registra feedback direto.
2. O registro identifica quem deu e quem recebeu o feedback. Inclui data, fato, contexto, impacto e o que manter ou ajustar.
3. Os participantes consultam o registro. Quando houver ação posterior, quem deu o feedback vincula o plano a ele.

#### 3.2.2. Feedback direto formal

1. O gestor agenda ou inicia a preparação com um liderado direto, sem pedir autorização. O responsável pode fazer o mesmo com qualquer pessoa da organização.
2. A preparação reúne objetivo, período, critérios, perguntas, histórico e evidências. O sistema sugere perguntas padrão do cargo de quem recebe. Os participantes podem acrescentar fatos, e quem recebe pode apresentar autoavaliação.
3. Após a conversa, quem deu o feedback o registra e pelo menos uma ação, inclusive quando o objetivo é manter uma prática.
4. Quem executa registra progresso e evidências. Quem verifica registra o resultado, agenda nova verificação após um ajuste ou encerra a ação com motivo.

#### 3.2.3. Feedback 360°

1. O responsável prepara o ciclo, define participantes, prazo e perguntas por competência e escolhe a escala e o modo de avaliação. Ao avaliar liderança, inclui os liderados que puderam observar o trabalho. Se o responsável for avaliado, outro responsável conduz o ciclo.
2. Cada convidado envia sua resposta antes do prazo, que o administrador pode prorrogar enquanto a coleta está aberta. A opção de observação insuficiente fica fora da média. A coleta termina no prazo ou após o último envio, e pode ser cancelada antes do compartilhamento.
3. O sistema gera a síntese por pergunta, competência e perspectiva. O cálculo usa o modo escolhido e os limites de agregação da lista geral. O resultado de um grupo abaixo do mínimo passa para o grupo "outros", e as notas do gestor aparecem identificadas. O responsável revisa os destaques e libera a síntese à pessoa avaliada e ao gestor imediato dela.
4. O responsável registra a devolutiva e as prioridades discutidas. Vincula um plano quando houver ações a executar ou verificar.

#### 3.2.4. Histórico e planos de ação

O histórico reúne feedbacks, correções e ações associadas. Correções preservam o original e identificam data e autoria. Cada ação registra resultado esperado, executor, verificador, prazo, data de verificação e evidência esperada. O plano termina quando todas as ações forem concluídas ou encerradas com motivo.

### 3.3. Requisitos de desempenho

Em homologação, com 20 usuários simultâneos e 1.000 registros no histórico, salvar um feedback, enviar uma resposta 360° e consultar o histórico retornam em até 2 segundos no percentil 95 de cada operação (RNF02).

### 3.4. Requisitos lógicos de dados e restrições de projeto

- As entidades, atributos, tipos e regras de validação estão no [dicionário de dados](../dicionario-dados.md) e no [MER](../modelos/dominio/modelo-entidade-relacionamento.md).
- Registros não são excluídos: correções viram complementos ligados ao original, e contas, ciclos e agendamentos são desativados ou cancelados (RN06, RN10, RN20).
- Abrir um ciclo 360° ou preparar uma conversa formal fixa a versão das perguntas usadas (RN12, RN13).
- Alterações de perfil e de vínculo de gestão e compartilhamentos de síntese geram eventos de auditoria sem o conteúdo das respostas (RNF06).

### 3.5. Atributos de qualidade

Aplicam-se os critérios RNF01 a RNF09 da [lista geral](lista-geral.md#2-requisitos-não-funcionais), organizados pelas características da ISO/IEC 25010:2023. As orientações de verificação estão na [especificação suplementar](especificacao-suplementar.md).

### 3.6. Critérios de aceitação

| ID | Cenário | Resultado esperado | Base |
| --- | --- | --- | --- |
| CA01 | Cadastrar contas, cargos e vínculos em três hierarquias: o responsável como único gestor; o responsável acima de outros gestores; e três níveis de gestão. | Em todas, quem tem liderados diretos atua como gestor deles, inclusive o responsável. Um gestor pode ser liderado de outro. | RF01 · RN01, RN18 |
| CA02 | Um gestor registra um informal para um liderado direto e tenta registrar outro para o liderado de outro gestor. Um colaborador sem liderados tenta registrar um informal. | O registro para o liderado direto é aceito sem autorização e pode terminar sem plano. As outras duas tentativas são recusadas. O histórico distingue quem deu e quem recebeu. | RF02 · RN02, RN03, RN19 |
| CA03 | Preparar um formal para uma pessoa que tem perguntas padrão vinculadas ao cargo. | O sistema sugere as perguntas, preserva o roteiro do registro após mudanças no catálogo e permite que os participantes contribuam. O formal exige plano para ser finalizado. | RF03, RF04, RF12 · RN03, RN12 |
| CA04 | Um gestor agenda, reagenda e cancela uma conversa com um liderado direto. Um colaborador que não é gestor tenta criar um 360°. | A agenda é alterada sem autorização, e as alterações ficam visíveis aos participantes e registradas. A criação do 360° é recusada. | RF05, RF16 · RN19, RN20 |
| CA05 | Consultar feedbacks diretos como participante, terceiro, responsável pela organização e responsável de outra organização. | Participantes e responsável da própria organização têm acesso conforme o perfil. Terceiros e responsáveis de outra organização ficam sem acesso. | RF09, RF18 · RN01, RN09 · RNF06 |
| CA06 | Abrir um 360° de liderança e tentar enviar uma resposta sem convite ou após o prazo. | Somente o responsável abre o ciclo, com liderados elegíveis. Envios fora da atribuição ou do prazo são rejeitados. O responsável que administra o ciclo pode acompanhar pendências sem consultar o conteúdo das respostas. | RF05, RF06 · RN04 a RN06 |
| CA07 | Avaliar a mesma pergunta com e sem referência esperada, incluindo resposta sem observação e grupo abaixo do mínimo. | A síntese calcula pelo modo escolhido, exclui notas ausentes e omite o resultado que não tem base suficiente ou possa expor autoria. | RF13 a RF15 · RN07, RN13 a RN17 |
| CA08 | Consultar uma resposta individual como responsável e tentar liberar a síntese como gestor. | A resposta fica acessível ao autor. A liberação exige o responsável autorizado e revisão dos resultados agregados. | RF07 · RN04, RN05, RN08 · RNF06, RNF09 |
| CA09 | Registrar a devolutiva do 360°, corrigir um feedback anterior e retomar uma ação sem evidência suficiente. | Prioridades e ações ficam vinculadas. A correção preserva o original. A ação requer nova verificação ou encerramento motivado. | RF08 a RF11 · RN09 a RN11 |
| CA10 | Um colaborador consulta e exporta os próprios dados. O responsável define o prazo de retenção, e um feedback ultrapassa esse prazo. | A exportação não inclui respostas 360° de outras pessoas nem quem as enviou. O feedback vencido é anonimizado, e os resultados agregados se mantêm. | RF19 · RN21 |
| CA11 | Prorrogar o prazo de um ciclo aberto e de um ciclo encerrado. Gerar a síntese de um ciclo com dois pares e uma nota do gestor. Consultar as pendências de um convidado. | Só a prorrogação do ciclo aberto é aceita. As notas dos pares vão para o grupo "outros" ou são omitidas, e a nota do gestor aparece identificada. As pendências aparecem na aplicação, sem e-mail. | RF06, RF07 · RN06, RN07, RN22 |

## 4. Validação

As decisões de produto estão registradas na lista geral. A validação deve registrar a versão do requisito avaliado, a evidência e a decisão do stakeholder, e atualizar a situação do requisito na lista geral para **Validado**. Os pontos em aberto estão na [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## 5. Artefatos derivados

Os [casos de uso](../casos-de-uso/README.md), o [modelo de domínio e o MER](../modelos/dominio/README.md), o [modelo de projeto](../modelos/projeto/README.md) e a [matriz de rastreabilidade](../rastreabilidade/matriz-rastreabilidade.md) derivam desta especificação. O [inventário de protótipos](../prototipos/README.md) lista as telas a produzir.
