# Gestão de Competências e Feedback — resumo do projeto

Versão 0.1 — 8 de dezembro de 2026. Reúne o essencial de cada etapa. Os detalhes estão nos documentos indicados ao fim de cada seção.

## 1. O projeto

**Problema** = nas empresas, o feedback se perde entre conversas e documentos soltos. Sem histórico, preparar uma conversa leva tempo, os critérios ficam vagos e a evolução da pessoa não é acompanhada. Os combinados raramente são retomados e verificados, embora a literatura mostre que o feedback só produz efeito quando a informação é usada. A equipe tem pouco espaço para dar feedback à liderança. No 360°, a autoria das respostas precisa ser protegida, ponto frágil nos sistemas analisados, e avaliações são dados pessoais sujeitos à LGPD.

**Proposta** = aplicação web que organiza o feedback nas empresas: registra conversas informais, prepara conversas formais com evidências, coleta várias perspectivas no 360° e acompanha planos de ação. As pessoas conversam e decidem; o sistema registra, protege e lembra.

| Quem usa | O que faz |
| --- | --- |
| **Responsável pela organização** (perfil) | Administra contas, cargos e hierarquia. Dá feedback direto a qualquer pessoa. É o único que cria e conduz o 360°. |
| **Colaborador** (perfil) | Consulta os feedbacks em que participou, contribui com fatos e autoavaliação, responde ao 360° e informa o progresso das suas ações. |
| **Gestor** (papel) | Qualquer conta com liderados diretos, inclusive o responsável. Dá feedback direto aos seus liderados, sem pedir autorização. |

**Fora do escopo** = integração com sistemas de RH, aplicativo móvel e avisos por e-mail (só a recuperação de acesso usa e-mail). A tecnologia ainda não foi escolhida.

[Documento de visão](visao.md)

## 2. Levantamento

| Técnica | Fonte | Contribuição principal |
| --- | --- | --- |
| Entrevistas | Professora da disciplina e gestão de operações | Como o feedback acontece na prática e o que falta |
| Questionário | Gestão de operações, com respostas escritas | Preparação, combinados e acompanhamento |
| Pesquisa bibliográfica | 6 artigos (Hattie e Timperley, 2007; Shute, 2008; Aguinis et al., 2012; Boud e Molloy, 2013; Bracken et al., 2016; Carless e Boud, 2018) | O que torna um feedback útil e como o ciclo continua |
| Sistemas análogos | Culture Amp, OrangeHRM Starter e Spidergap | Como produtos reais separam feedback direto, avaliação e 360° |
| Pesquisa documental | LGPD e ISO/IEC 25010:2023 | Obrigações legais e modelo de qualidade |

- **Literatura** = feedback é informação sobre a atuação que orienta manter ou mudar. Parte dos autores entende que o ciclo só se fecha quando a pessoa usa a informação. Os artigos não prescrevem um processo único nem um critério comum de encerramento, por isso a equipe definiu o próprio processo.
- **Sistemas análogos** = separar o feedback direto, rápido, do 360°, planejado; separar encerrar a coleta, liberar o resultado e registrar a conversa; proteger a autoria em grupos pequenos.
- **Pesquisa documental** = avaliações e comentários são dados pessoais. "Anônimo" na interface não é "anonimizado" na LGPD se o vínculo com o autor puder ser restabelecido. A segurança entra desde a concepção.

As decisões sem fonte direta estão marcadas como propostas da equipe e reunidas na pauta de validação com o stakeholder.

[Síntese da literatura](levantamento/pesquisa-literatura/sintese.md) · [Sistemas análogos](levantamento/sistemas-analogos/sintese.md) · [Pesquisa documental](levantamento/pesquisa-documental.md)

## 3. Entrevistas

1. **Feedback parte de fatos.** É comunicação sobre o desempenho com base em fatos estabelecidos e serve para desenvolver e engajar a pessoa.
2. **Duas formas.** O informal é pontual, para reconhecer ou corrigir na hora. O formal é planejado, periódico, com objetivo e critérios.
3. **Preparação com evidências.** Um feedback convence quando quem o dá conhece as atividades da pessoa e mostra resultados concretos do período.
4. **O histórico é a base.** Sem registros fáceis de encontrar, preparar a conversa demora, os critérios ficam vagos e a evolução não é acompanhada.
5. **Plano com verificação.** O feedback precisa de meta, pontos de verificação e parâmetros observáveis para se saber se teve efeito. O registro é preservado, sem exclusão.
6. **Da equipe para a liderança.** Ouvir os liderados ajuda o gestor a perceber aspectos da própria atuação.

**O que isso decidiu** = as modalidades informal e formal (RF02 a RF04), o histórico (RF09), o plano de ação com verificador e evidência (RF10, RF11), a preservação dos registros (RN10) e o 360° com a perspectiva de liderados (RN04.4).

[Síntese das entrevistas](levantamento/entrevistas/sintese.md)

## 4. Questionário

1. **Consulta ao passado.** Antes do formal, é preciso relembrar o período com um histórico que traga data, contexto e pontos tratados.
2. **Contexto de quem recebe.** Quem dá o feedback nem sempre conhece todo o trabalho da pessoa, que precisa poder complementá-lo.
3. **Critérios comuns e espaço individual.** Perguntas padrão esclarecem o que será discutido; perguntas específicas ligam a conversa aos objetivos de cada pessoa.
4. **Combinados soltos.** Os combinados nem sempre são registrados nem retomados.
5. **Registro breve.** A falta de tempo pede um registro rápido no dia a dia e mais contexto no formal.

**O que isso decidiu** = perguntas padrão por cargo com perguntas específicas (RF03, RF12), contribuição de fatos e autoavaliação por quem recebe (RF03), informal com poucos campos (RF02) e pendências de ações na tela inicial (RF11).

[Síntese do questionário](levantamento/questionario/sintese.md)

## 5. Processo de feedback

**Feedback** = devolutiva sobre fatos observáveis do trabalho que ajuda a pessoa a entender o impacto de sua atuação e decidir o que manter ou mudar. Todo registro contém data, origem, destinatário, fato e contexto, impacto e mensagem (RN02).

- **Informal** = conversa pontual, perto do fato. Pode terminar sem plano.
- **Formal** = conversa preparada, com objetivo, período, critérios e evidências. Termina com um plano de ação de ao menos uma ação.
- **360°** = ciclo planejado que reúne as perspectivas de gestor, pares, liderados e autoavaliação. O resultado é uma síntese agregada, revisada antes de ser compartilhada.
- **Plano de ação** = o que fazer, quem executa, quem verifica, prazo, data de verificação e evidência esperada. Só o verificador conclui uma ação, com evidência.

O feedback direto vai sempre de cima para baixo na hierarquia. O feedback de liderados e de colegas é coletado pelo 360°.

[Conceitos de feedback](modelos/processo/conceitos-feedback.md) · [Definição do processo](modelos/processo/definicao-processo-feedback.md) · [Diagramas BPMN](modelos/processo/README.md)

## 6. Requisitos

**Método** = a lista geral tem 18 requisitos funcionais vigentes, 9 não funcionais e 22 regras de negócio. Cada um é um requisito pai dividido em filhos singulares e verificáveis (244 no total), conforme as características da ISO/IEC/IEEE 29148. Cada filho tem fonte, prioridade e situação. A especificação segue a estrutura da IEEE 830, e os não funcionais seguem a ISO/IEC 25010:2023.

### Funções do sistema

| Função | Requisitos |
| --- | --- |
| Administrar contas, cargos, hierarquia e perguntas padrão | RF01, RF12 |
| Agendar, preparar e registrar feedback direto informal e formal | RF02 a RF04, RF16 |
| Preparar, abrir e acompanhar o 360°, com questionário e modo de comparação | RF05, RF06, RF13, RF14 |
| Revisar e compartilhar a síntese do 360° e registrar a devolutiva | RF07, RF08, RF15 |
| Registrar e acompanhar planos de ação | RF10, RF11 |
| Consultar o histórico e registrar correções | RF09, RF18 |
| Aviso de privacidade, exportação dos próprios dados, retenção e anonimização | RF19 |

### Regras que definem o sistema

1. **Feedback direto de cima para baixo.** O gestor cria para seus liderados diretos; o responsável, para qualquer pessoa da organização. Quem cria é quem dá o feedback (RN19).
2. **Só o responsável cria o 360°.** Quem administra o ciclo não pode ser a pessoa avaliada (RN04, RN19.6).
3. **Resposta do 360° é privada.** Só o autor a vê, nem o responsável (RN05).
4. **Proteção na síntese.** Par, liderado e outra perspectiva só aparecem com ao menos três notas válidas na pergunta. Abaixo disso, vão para o grupo "outros" ou são omitidos. As notas do gestor aparecem identificadas (RN07).
5. **Formal exige plano.** Um feedback formal só é finalizado com ao menos uma ação (RN03.3).
6. **Nada é apagado.** Correções viram complementos ligados ao original. Contas são desativadas e ciclos, cancelados (RN10).
7. **Retenção.** Vencido o prazo definido pelo responsável, o registro é anonimizado e os agregados se mantêm (RN21).
8. **Organizações separadas.** Nenhuma consulta cruza organizações (RN01).

### Quem pode o quê

| Operação | Responsável | Gestor | Colaborador sem liderados |
| --- | --- | --- | --- |
| Criar feedback direto e plano | Para qualquer pessoa | Para os liderados diretos | — |
| Consultar feedback direto | Toda a organização | Os seus e os dos liderados diretos atuais | Os seus |
| Criar e conduzir o 360° | Sim | — | — |
| Consultar a síntese do 360° | Toda a organização | A própria e a dos liderados diretos | A própria |

### Requisitos não funcionais com meta

- **Desempenho** = com 20 usuários simultâneos, salvar um feedback, enviar uma resposta ou consultar o histórico leva até 2 s no percentil 95 (RNF02).
- **Segurança** = o servidor recusa toda operação sem o perfil ou o vínculo exigido, inclusive por link direto (RNF06).
- **Confiabilidade** = uma falha não grava dados parciais, e o envio repetido gera uma única resposta (RNF05).
- **Segurança operacional** = a síntese não é compartilhada sem revisão nem quando a proteção da autoria não pode ser verificada (RNF09).

**Em aberto** = pontos a confirmar com o stakeholder, como os avisos só na aplicação (PV-05), quem cadastra a organização (PV-06), os requisitos de LGPD incorporados (PV-08) e o número de destaques da síntese (PV-10).

[Lista geral](requisitos/lista-geral.md) · [Especificação](requisitos/especificacao-requisitos.md) · [Casos de uso](casos-de-uso/README.md) · [Pauta de validação](validacao/pauta-validacao-stakeholder.md)

## 7. Arquitetura

**Estilo** = aplicação web com um único servidor dividido em componentes (monólito modular), descrita nos três primeiros níveis do modelo C4, sem tecnologia definida.

- **Containers** = aplicação web no navegador, API da aplicação, banco relacional, tarefas agendadas e logs técnicos. Externos: backup, serviço de e-mail e, opcionalmente, provedor de identidade.
- **Componentes da API** = Autenticação, Organização, Roteiros e questionários, Feedback direto, Ciclos 360°, Respostas 360°, Síntese e devolutiva, Planos de ação, Histórico e Privacidade, mais dois transversais: Política de acesso e Auditoria.

### Decisões principais

| Decisão | Motivo |
| --- | --- |
| Monólito modular (AD01) | Envio, encerramento e liberação precisam de transações únicas; o volume é pequeno. |
| Toda autorização na API, num ponto único (AD02) | Esconder dados só na interface pode vazar registros; um ponto único facilita os testes. |
| Respostas do 360° num componente isolado (AD06) | A síntese lê só valores agregados, e nenhuma consulta de outra pessoa retorna uma resposta individual. |
| Organização em todo registro (AD07) | Separa os dados das organizações num banco compartilhado. |
| Tarefas agendadas (AD09) | Encerram ciclos vencidos e anonimizam registros sem depender de um usuário. |
| Anonimização por contas substitutas (AD10) | Preserva a integridade dos dados e dos agregados sem ligar dois registros à mesma pessoa. |

**Lacunas** = tecnologia (AD05), segundo fator de autenticação e metas de backup (PV-07).

[Visão arquitetural C4](modelos/arquitetura/README.md)

## 8. Design

**Conceitos centrais** = Organização reúne Contas, ligadas por Vínculos de gestão. Um **Feedback direto** liga quem dá a quem recebe e pode gerar um **Plano de ação** com **Ações**. Um **Ciclo 360°** tem **Participantes** por perspectiva, cada um com no máximo uma **Resposta**, e gera **Sínteses** em versões.

![Modelo de domínio resumido](modelos/dominio/exportacoes/modelo-dominio-resumido.png)

*Modelo de domínio resumido. O modelo completo, com agendamento, contribuições, evidências, complementos e destaques, está no [modelo de domínio](modelos/dominio/modelo-dominio.md).*

**Ciclos de vida**

- **Feedback direto** = o informal nasce registrado. O formal vai de em preparação para registrado ou cancelado.
- **Ciclo 360°** = em preparação → aberto (pode ter o prazo prorrogado) → encerrado → compartilhado. Pode ser cancelado antes do compartilhamento.
- **Ação** = aberta → concluída pelo verificador ou encerrada com motivo; um ajuste mantém a ação aberta com nova data.

**Padrões e o requisito que os justifica**

| Padrão | Onde | Requisito |
| --- | --- | --- |
| Controlador (GRASP) | Um por componente, sem regra de negócio | Todos os casos de uso |
| Especialista na informação | Cada agregado valida as próprias transições | RN03, RN06, RN11 |
| Strategy | Três modos de comparar a nota com o esperado | RF14, RN15 |
| Agregado e unidade de trabalho | Envio, encerramento e compartilhamento numa transação | RNF05 |
| Política de acesso única | Organização, perfil, vínculo e participação em um só lugar | RNF06, RNF07 |

[Modelo de domínio](modelos/dominio/modelo-dominio.md) · [MER](modelos/dominio/modelo-entidade-relacionamento.md) · [Modelo de projeto](modelos/projeto/README.md) · [Padrões de projeto](modelos/projeto/padroes-de-projeto.md)

## 9. Rastreabilidade

Cada requisito aponta para a fonte que o originou. A matriz liga cada requisito aos casos de uso, ao processo, ao componente da arquitetura, às entidades e aos critérios de aceitação CA01 a CA11.

[Matriz de rastreabilidade](rastreabilidade/matriz-rastreabilidade.md)
