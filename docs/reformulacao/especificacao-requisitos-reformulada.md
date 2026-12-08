# Especificação de requisitos

## 1. Objetivo e escopo

A aplicação web apoia o registro e o acompanhamento de feedbacks diretos e conduz a coleta de respostas do 360°. O pedido de feedback direto e a conversa acontecem entre as pessoas. A solicitação de autorização para um gestor criar um registro é uma operação administrativa do sistema.

A [lista geral](lista-geral-reformulada.md) define os requisitos funcionais e as regras de negócio. Esta especificação descreve os fluxos e como verificar seu comportamento. [Visão do produto](visao-reformulada.md) · [Processo de feedback](../modelos/processo/definicao-processo-feedback.md) · [Glossário](../modelos/processo/conceitos-feedback.md)

## 2. Perfis e permissões

| Perfil | Acesso |
| --- | --- |
| Responsável pela organização | Administra contas, perfis, cargos, hierarquia e perguntas padrão. Registra e agenda feedback direto da organização, consulta seu histórico, define autonomia dos gestores e decide suas solicitações. Configura e conduz o 360° e consulta sínteses agregadas. |
| Gestor | Cria, agenda e registra feedback direto e plano de ação para liderados imediatos quando tem autonomia ou aprovação. Consulta os feedbacks em que participou. Pode ser liderado de outro gestor e responder ao 360° quando convidado. |
| Colaborador | Consulta os feedbacks em que participou. Pode acrescentar fatos, apresentar autoavaliação em um feedback já criado e registrar progresso ou evidências das ações atribuídas. Responde ao 360° quando convidado. |

A autorização considera organização, perfil, vínculo de gestão e participação. Respostas individuais do 360° ficam disponíveis apenas para quem as enviou. [Matriz de perfis de acesso](lista-geral-reformulada.md#4-perfis-de-acesso) · [Especificação suplementar](especificacao-suplementar-reformulada.md)

## 3. Fluxos do sistema

### 3.1. Feedback direto informal

1. O responsável registra a conversa em nome dos envolvidos quando o feedback é entre colegas ou ascendente. O gestor autorizado pode registrar o feedback que deu a um liderado imediato.
2. O registro identifica quem deu, quem recebeu e quem registrou o feedback. Inclui data, fato, contexto, impacto e o que manter ou ajustar.
3. Os participantes consultam o registro. Quando houver ação posterior, o responsável ou o gestor autorizado vincula o plano ao feedback.

### 3.2. Feedback direto formal

1. O responsável agenda ou inicia a preparação. O gestor pode fazer o mesmo para seus liderados imediatos se tiver autonomia. Caso contrário, solicita aprovação para aquela conversa. A decisão fica registrada e uma recusa impede a criação.
2. A preparação reúne objetivo, período, critérios, perguntas, histórico e evidências. O sistema sugere perguntas padrão do cargo de quem recebe. Os participantes podem acrescentar fatos, e quem recebe pode apresentar autoavaliação.
3. Após a conversa, o responsável ou gestor autorizado registra o feedback e pelo menos uma ação, inclusive quando o objetivo é manter uma prática.
4. Quem executa registra progresso e evidências. Quem verifica registra o resultado, agenda nova verificação após um ajuste ou encerra a ação com motivo.

### 3.3. Feedback 360°

1. O responsável prepara o ciclo, define participantes, prazo e perguntas por competência e escolhe a escala e o modo de avaliação. Ao avaliar liderança, inclui os liderados que puderam observar o trabalho. Se o responsável for avaliado, outro responsável conduz o ciclo.
2. Cada convidado envia sua resposta antes do prazo. A opção de observação insuficiente fica fora da média. A coleta termina no prazo ou após o último envio, e pode ser cancelada antes do compartilhamento.
3. O sistema gera a síntese por pergunta, competência e perspectiva. O cálculo usa o modo escolhido e os limites de agregação da lista geral. O responsável revisa os destaques e libera a síntese aos destinatários autorizados.
4. O responsável registra a devolutiva e as prioridades discutidas. Vincula um plano quando houver ações a executar ou verificar.

### 3.4. Histórico e planos de ação

O histórico reúne feedbacks, correções e ações associadas. Correções preservam o original e identificam data e autoria. Cada ação registra resultado esperado, executor, verificador, prazo, data de verificação e evidência esperada. O plano termina quando todas as ações forem concluídas ou encerradas com motivo.

### 3.5. Requisitos de qualidade

Aplicam-se os critérios RNF-FB01 a RNF-FB09 da [lista geral](lista-geral-reformulada.md#2-requisitos-não-funcionais), com orientações de verificação na [especificação suplementar](especificacao-suplementar-reformulada.md).

### 3.6. Critérios de aceitação

| ID | Cenário | Resultado esperado | Base |
| --- | --- | --- | --- |
| CA-FB01 | Cadastrar contas, cargos e vínculos em uma hierarquia com dois níveis de gestores. | Um gestor pode ser liderado de outro. A criação de direto pelo gestor fica limitada aos seus liderados imediatos. | RF-FB01 · RN-FB18 |
| CA-FB02 | Registrar um informal entre colegas e um feedback informal da equipe para o gestor. | O responsável pode registrar em nome dos participantes. O histórico distingue quem deu, quem recebeu e quem registrou. A gravação pode terminar sem plano. | RF-FB02 · RN-FB02, RN-FB03, RN-FB19 |
| CA-FB03 | Preparar um formal para uma pessoa que tem perguntas padrão vinculadas ao cargo. | O sistema sugere as perguntas, preserva o roteiro do registro após mudanças no catálogo e permite que os participantes contribuam. O formal exige plano para ser finalizado. | RF-FB03, RF-FB04, RF-FB12 · RN-FB03, RN-FB12 |
| CA-FB04 | Gestor sem autonomia tenta criar ou agendar um direto. | A operação depende de aprovação. Ao aprovar, o responsável libera apenas aquela conversa. Reagendamento e cancelamento ficam no histórico da agenda. | RF-FB16, RF-FB17 · RN-FB19, RN-FB20 |
| CA-FB05 | Consultar feedbacks diretos como participante, terceiro, responsável da organização e responsável de outra organização. | Participantes e responsável da própria organização têm acesso conforme o perfil. Terceiros e responsáveis de outra organização ficam sem acesso. | RF-FB09, RF-FB18 · RN-FB01, RN-FB09 · RNF-FB06 |
| CA-FB06 | Abrir um 360° de liderança e tentar enviar uma resposta sem convite ou após o prazo. | Somente o responsável abre o ciclo, com liderados elegíveis. Envios fora da atribuição ou do prazo são rejeitados. A coordenação pode acompanhar pendências sem consultar o conteúdo das respostas. | RF-FB05, RF-FB06 · RN-FB04 a RN-FB06 |
| CA-FB07 | Avaliar a mesma pergunta com e sem referência esperada, incluindo resposta sem observação e grupo abaixo do mínimo. | A síntese calcula pelo modo escolhido, exclui notas ausentes e omite o resultado que não tem base suficiente ou possa expor autoria. | RF-FB13 a RF-FB15 · RN-FB07, RN-FB13 a RN-FB17 |
| CA-FB08 | Consultar uma resposta individual como responsável e tentar liberar a síntese como gestor. | A resposta fica acessível ao autor. A liberação exige o responsável autorizado e revisão dos resultados agregados. | RF-FB07 · RN-FB04, RN-FB05, RN-FB08 · RNF-FB06, RNF-FB09 |
| CA-FB09 | Registrar a devolutiva do 360°, corrigir um feedback anterior e retomar uma ação sem evidência suficiente. | Prioridades e ações ficam vinculadas. A correção preserva o original. A ação requer nova verificação ou encerramento motivado. | RF-FB08 a RF-FB11 · RN-FB09 a RN-FB11 |

## 4. Validação

As decisões de produto estão registradas na lista geral. A validação da reformulação deve registrar a versão do requisito avaliado, a evidência e a decisão do stakeholder.

## 5. Artefatos derivados

Os artefatos da primeira etapa permanecem como foram entregues. As versões alinhadas a esta especificação são:

| Artefato | Local |
| --- | --- |
| Processo em BPMN | [modelos/processo/reformulado](../modelos/processo/reformulado/README.md) |
| Arquitetura C4, versão 0.2 | [modelos/arquitetura](../modelos/arquitetura/README.md) |
| Casos de uso CU-FB01 a CU-FB15 | [casos-de-uso/reformulados](../casos-de-uso/reformulados/README.md) |
| Modelo de domínio, MER e dicionário de dados | [modelos/dominio/reformulado](../modelos/dominio/reformulado/README.md) |
| Modelo de projeto | [modelos/projeto/reformulado](../modelos/projeto/reformulado/README.md) |
| Correspondência com o protótipo | [prototipos, seção 4](../prototipos/README.md#4-correspondência-com-os-requisitos-reformulados) |
| Matriz de rastreabilidade | [matriz-rastreabilidade-reformulada.md](matriz-rastreabilidade-reformulada.md) |
| Pauta de validação | [pauta-validacao-reformulada.md](pauta-validacao-reformulada.md) |

O protótipo não foi ampliado: parte dos requisitos reformulados não tem tela.
