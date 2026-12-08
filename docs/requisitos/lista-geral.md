# Lista geral de requisitos

Versão 0.4 — 8 de dezembro de 2026. Situação: **proposta, aguardando validação com o stakeholder** ([pauta de validação](../validacao/pauta-validacao-stakeholder.md)).

**Escopo da primeira versão.** Aplicação web para preparar, registrar e acompanhar o feedback direto informal e formal, conduzir coletas de feedback 360° e manter o histórico e os planos de ação. A conversa de feedback direto e seu pedido ocorrem entre as pessoas. No 360°, as contribuições são enviadas pela aplicação.

Lista única de requisitos funcionais (RF), requisitos não funcionais (RNF) e regras de negócio (RN), conforme a etapa 3.3 do [processo de requisitos](../PROCESSO_REQUISITOS.md). O detalhamento está na [especificação de requisitos](especificacao-requisitos.md) e na [especificação suplementar](especificacao-suplementar.md).

## Fontes

| Código | Fonte |
| --- | --- |
| V | [Visão do produto](../visao.md); "§" indica a seção |
| P | [Processo de feedback da #61](../modelos/processo/definicao-processo-feedback.md); "§" indica a seção |
| Q | [Questionário](../levantamento/questionario/sintese.md) |
| E | [Entrevistas](../levantamento/entrevistas/sintese.md) |
| L | [Pesquisa bibliográfica](../levantamento/pesquisa-literatura/sintese.md) |
| S | [Análise do Spidergap](../levantamento/sistemas-analogos/spidergap/analise.md) |
| DOC | [Pesquisa documental sobre LGPD e ISO/IEC 25010](../levantamento/pesquisa-documental.md); a seção 5 indica qual candidato originou cada item |
| D | Decisão de produto da equipe, a validar com o stakeholder |

## Convenções

- **Requisito pai e requisitos filhos.** Cada requisito pai (RF01, RN01, RNF01...) agrupa uma funcionalidade, um tema de regras ou uma característica de qualidade e não é verificado diretamente. Ele é atendido quando todos os seus filhos (RF01.1, RF01.2...) são atendidos. Casos de uso, modelos e a matriz de rastreabilidade podem citar o pai para se referir ao grupo.
- **Qualidade de cada filho.** Cada filho segue as características de um requisito individual da ISO/IEC/IEEE 29148:2018: necessário, apropriado, sem ambiguidade, completo, singular, viável, verificável, correto e conforme. Cada filho trata de uma única capacidade, regra ou condição e tem fonte, prioridade e situação próprias.
- **Forma.** Requisitos funcionais começam por "O sistema deve" e, quando dependem de uma condição, por "Quando…, o sistema deve". Regras de negócio são afirmações sobre o domínio que o sistema deve garantir. Requisitos não funcionais indicam a subcaracterística da ISO/IEC 25010:2023 e um critério mensurável.
- **Identificadores:** estáveis. Um identificador removido não é reutilizado.
- **Prioridade:** **Essencial** (sem ele a primeira versão não atende ao objetivo), **Importante** (agrega valor relevante, mas admite solução provisória) e **Desejável** (pode ficar para versão futura). A prioridade é uma proposta da equipe e precisa ser discutida com o stakeholder.
- **Situação:** **Validado** (confirmado explicitamente pelo stakeholder; a evidência aparece entre parênteses), **Proposto** (levantado, aguardando validação) e **Pendente** (depende de um ponto em aberto da [pauta de validação](../validacao/pauta-validacao-stakeholder.md), indicado entre parênteses).

### Termos usados nos requisitos

| Termo | Significado |
| --- | --- |
| Responsável | Conta com o perfil Responsável pela organização. |
| Colaborador | Conta com o perfil Colaborador. |
| Gestor | Papel, e não perfil: conta que tem ao menos um liderado direto. Responsáveis e colaboradores podem ser gestores. |
| Liderado direto | Conta cujo vínculo de gestão vigente aponta para o gestor. |
| Participante de um feedback direto | Quem deu ou quem recebeu o feedback. |
| Participante de um ciclo 360° | Conta convidada a responder ao ciclo, inclusive a pessoa avaliada quando há autoavaliação. |
| Administrador do ciclo | Responsável que configura o ciclo 360°, acompanha a coleta, revisa e compartilha a síntese e registra a devolutiva. |
| Perspectiva | Grupo de relação de trabalho de um participante do 360°: autoavaliação, gestor, par, liderado ou outra. |
| Critério do 360° | Cada pergunta do questionário de um ciclo 360°. |
| Nota válida | Nota na escala do ciclo. A indicação de observação insuficiente não é nota válida. |
| Ação pendente | Ação não concluída nem encerrada cujo prazo de execução ainda não passou. |
| Ação vencida | Ação não concluída nem encerrada cujo prazo de execução já passou. |
| Verificação pendente | Ação aguardando registro do verificador cuja data de verificação ainda não passou; vencida, se a data já passou. |

Os demais termos estão no [glossário](../dicionario-dados.md#glossário).

## 1. Requisitos funcionais

| ID | Requisito | Fonte | Prioridade | Situação |
| --- | --- | --- | --- | --- |
| **RF01** | **Contas, perfis, cargos, hierarquia e acesso** | | | |
| RF01.1 | O sistema deve permitir que o responsável cadastre contas de usuário na sua organização. | V §3.2 · D | Essencial | Proposto |
| RF01.2 | O sistema deve permitir que o responsável ative e desative contas da sua organização. | V §3.2 · D | Essencial | Proposto |
| RF01.3 | O sistema deve permitir que o responsável atribua a cada conta um dos perfis Responsável pela organização ou Colaborador, conforme a RN01.7. | V §3.2 · D | Essencial | Proposto |
| RF01.4 | O sistema deve permitir que o responsável cadastre os cargos da sua organização. | Q · D | Essencial | Proposto |
| RF01.5 | O sistema deve permitir que o responsável atribua um cargo a cada conta. | Q · D | Essencial | Proposto |
| RF01.6 | O sistema deve permitir que o responsável defina o gestor imediato de cada conta, conforme a RN18. | V §3.2 · D | Essencial | Proposto |
| RF01.7 | O sistema deve permitir que um usuário com conta ativa entre no sistema com suas credenciais. | V §6 · D | Essencial | Pendente (PV-07) |
| RF01.8 | O sistema deve permitir que o usuário saia do sistema, encerrando sua sessão. | D | Essencial | Proposto |
| RF01.9 | O sistema deve permitir que o usuário recupere o acesso à própria conta por meio do e-mail cadastrado nela. | D | Essencial | Proposto |
| **RF02** | **Registro do feedback direto informal** | | | |
| RF02.1 | O sistema deve permitir que um gestor registre um feedback informal para um liderado direto seu, conforme a RN19.2. | P §4 · E · D | Essencial | Proposto |
| RF02.2 | O sistema deve permitir que o responsável registre um feedback informal para qualquer pessoa da sua organização, conforme a RN19.1. | D | Essencial | Proposto |
| RF02.3 | O sistema deve recusar o registro de um feedback informal quando quem registra não é o responsável nem o gestor imediato de quem recebe, conforme a RN19.3. | D | Essencial | Proposto |
| RF02.4 | O sistema deve identificar, em cada feedback informal, quem deu e quem recebeu o feedback. | P §3 · D | Essencial | Proposto |
| RF02.5 | O sistema deve permitir que quem deu o feedback informal vincule a ele um plano de ação. | P §§4, 7 | Essencial | Proposto |
| **RF03** | **Preparação do feedback direto formal** | | | |
| RF03.1 | O sistema deve permitir que um gestor inicie a preparação de um feedback formal para um liderado direto seu, conforme a RN19.2. | P §5 · D | Essencial | Proposto |
| RF03.2 | O sistema deve permitir que o responsável inicie a preparação de um feedback formal para qualquer pessoa da sua organização, conforme a RN19.1. | D | Essencial | Proposto |
| RF03.3 | O sistema deve recusar o início de uma preparação formal quando quem a inicia não é o responsável nem o gestor imediato de quem recebe, conforme a RN19.3. | D | Essencial | Proposto |
| RF03.4 | O sistema deve registrar na preparação o objetivo, o período e os critérios da conversa. | P §5 | Essencial | Proposto |
| RF03.5 | O sistema deve mostrar aos participantes da preparação o objetivo, o período e os critérios registrados. | P §5 | Essencial | Proposto |
| RF03.6 | O sistema deve mostrar aos participantes da preparação o histórico de quem recebe o feedback, conforme as RN01 e RN09. | P §5 · Q | Essencial | Proposto |
| RF03.7 | O sistema deve sugerir na preparação as perguntas padrão do cargo de quem recebe o feedback, conforme a RN12. | Q · D | Essencial | Proposto |
| RF03.8 | O sistema deve permitir que os participantes acrescentem à preparação perguntas específicas para aquela conversa. | P §5 | Essencial | Proposto |
| RF03.9 | O sistema deve permitir que os participantes acrescentem fatos à preparação. | P §5 | Essencial | Proposto |
| RF03.10 | O sistema deve permitir que quem recebe o feedback registre uma autoavaliação na preparação. | P §5 | Essencial | Proposto |
| **RF04** | **Registro do feedback direto formal** | | | |
| RF04.1 | O sistema deve permitir que quem iniciou a preparação registre o feedback formal ao concluir a conversa. | P §5 · D | Essencial | Proposto |
| RF04.2 | O sistema deve recusar o registro de um feedback formal por quem não iniciou a preparação. | D | Essencial | Proposto |
| RF04.3 | O sistema deve permitir que quem registra o feedback formal registre o plano de ação no mesmo registro, conforme a RN03. | P §§5, 7 | Essencial | Proposto |
| **RF05** | **Preparação e abertura do ciclo 360°** | | | |
| RF05.1 | O sistema deve permitir que o responsável crie um ciclo 360°, conforme a RN19.6, informando pessoa avaliada, objetivo, período observado e data e hora de encerramento. | P §6 · D | Essencial | Proposto |
| RF05.2 | O sistema deve permitir que o administrador do ciclo associe ao ciclo um questionário, conforme o RF13. | P §6 · S | Essencial | Proposto |
| RF05.3 | O sistema deve permitir que o administrador do ciclo escolha a escala de notas do ciclo, conforme a RN14. | P §6 · S | Essencial | Proposto |
| RF05.4 | O sistema deve permitir que o administrador do ciclo selecione os participantes e indique a perspectiva de cada um. | P §6 · Q · S | Essencial | Proposto |
| RF05.5 | O sistema deve permitir que a pessoa avaliada indique nomes de possíveis participantes antes da abertura. | P §6 | Importante | Proposto |
| RF05.6 | O sistema deve permitir que o administrador do ciclo inclua a autoavaliação da pessoa avaliada no ciclo. | P §6 · S | Essencial | Proposto |
| RF05.7 | O sistema deve permitir que o administrador do ciclo abra o ciclo, conforme as RN04 e RN05. | P §6 · D | Essencial | Proposto |
| RF05.8 | O sistema deve recusar a criação de um ciclo 360° por uma conta sem o perfil Responsável pela organização, conforme a RN19.6. | P §6 · D | Essencial | Proposto |
| **RF06** | **Coleta das respostas do 360°** | | | |
| RF06.1 | Quando o ciclo for aberto, o sistema deve mostrar o questionário pendente na tela inicial de cada participante, conforme a RN22.1. | P §6 · S | Essencial | Proposto |
| RF06.2 | Quando o ciclo for aberto, o sistema deve informar a cada participante quem poderá consultar sua resposta e quem receberá a síntese. | P §6 · DOC | Essencial | Proposto |
| RF06.3 | O sistema deve aceitar, em cada pergunta atribuída à perspectiva do participante, uma nota da escala do ciclo ou a indicação de observação insuficiente. | P §6 · S | Essencial | Proposto |
| RF06.4 | O sistema deve permitir que o participante acrescente um exemplo opcional a cada pergunta. | P §6 | Importante | Proposto |
| RF06.5 | O sistema deve permitir que o participante envie sua resposta, conforme a RN06. | P §6 · D | Essencial | Pendente (PV-09) |
| RF06.6 | O sistema deve mostrar ao administrador do ciclo quais participantes ainda não enviaram resposta, sem mostrar o conteúdo das respostas enviadas. | P §6 · D | Essencial | Proposto |
| RF06.7 | O sistema deve encerrar a coleta automaticamente, conforme a RN06. | P §6 · D | Essencial | Proposto |
| RF06.8 | O sistema deve permitir que o administrador do ciclo cancele o ciclo informando o motivo, conforme a RN06. | P §6 · D | Essencial | Proposto |
| RF06.9 | O sistema deve permitir que o administrador do ciclo prorrogue a data e hora de encerramento da coleta, conforme a RN06.6. | S · D | Importante | Proposto |
| **RF07** | **Revisão e compartilhamento da síntese do 360°** | | | |
| RF07.1 | Quando a coleta for encerrada, o sistema deve gerar a síntese agregada, conforme as RN07, RN15 e RN16. | P §6 · S | Essencial | Proposto |
| RF07.2 | O sistema deve permitir que o administrador do ciclo registre a revisão da síntese. | P §6 · L | Essencial | Proposto |
| RF07.3 | O sistema deve permitir que o administrador do ciclo registre na síntese as comparações que ficaram sem evidência suficiente. | P §6 · L | Essencial | Proposto |
| RF07.4 | O sistema deve permitir que o administrador do ciclo omita da síntese um comentário ou exemplo de participante. | P §6 · DOC | Essencial | Proposto |
| RF07.5 | O sistema deve permitir que o administrador do ciclo escreva comentários próprios na síntese. | P §6 · D | Importante | Proposto |
| RF07.6 | O sistema deve definir como destinatários da síntese a pessoa avaliada e seu gestor imediato, conforme a RN08.7. | P §6 · D | Essencial | Proposto |
| RF07.7 | O sistema deve permitir que o administrador do ciclo compartilhe a síntese revisada com seus destinatários, conforme a RN08. | P §6 · S | Essencial | Proposto |
| **RF08** | **Devolutiva do 360°** | | | |
| RF08.1 | O sistema deve permitir que o administrador do ciclo registre a devolutiva do 360°. | P §6 · L | Essencial | Pendente (PV-04) |
| RF08.2 | O sistema deve permitir registrar na devolutiva os pontos fortes discutidos. | P §6 · L | Essencial | Proposto |
| RF08.3 | O sistema deve permitir registrar na devolutiva as prioridades de desenvolvimento discutidas. | P §6 · L | Essencial | Proposto |
| RF08.4 | O sistema deve permitir vincular um plano de ação à devolutiva do 360°. | P §§6–7 · D | Essencial | Proposto |
| **RF09** | **Histórico, evidências e correções** | | | |
| RF09.1 | O sistema deve permitir que o usuário consulte os feedbacks a que tem acesso, filtrando por pessoa, modalidade e período. | P §7 · Q · E | Essencial | Proposto |
| RF09.2 | O sistema deve mostrar, em cada feedback consultado, as evidências e as ações vinculadas a que o usuário tem acesso, conforme a RN09. | P §7 · Q | Essencial | Proposto |
| RF09.3 | O sistema deve permitir registrar uma evidência descrita em texto. | P §7 · Q · E | Essencial | Proposto |
| RF09.4 | O sistema deve permitir registrar uma evidência como referência a um documento existente fora do sistema. | Q · E | Importante | Proposto |
| RF09.5 | O sistema deve permitir acrescentar uma correção a um feedback registrado, conforme a RN10. | P §7 · DOC | Essencial | Proposto |
| RF09.6 | O sistema deve permitir acrescentar um complemento a um feedback registrado, conforme a RN10. | P §7 · DOC | Essencial | Proposto |
| **RF10** | **Plano de ação** | | | |
| RF10.1 | O sistema deve permitir vincular uma ou mais ações ao feedback que as motivou. | P §7 · Q | Essencial | Proposto |
| RF10.2 | O sistema deve registrar, para cada ação, o que fazer, o resultado esperado, o executor, o verificador, o prazo de execução, a data de verificação e a evidência esperada. | P §7 · Q | Essencial | Proposto |
| **RF11** | **Acompanhamento das ações** | | | |
| RF11.1 | O sistema deve mostrar na tela inicial de cada executor suas ações pendentes e vencidas, distinguindo umas das outras, conforme a RN22.1. | P §7 · Q | Essencial | Proposto |
| RF11.2 | O sistema deve mostrar na tela inicial de cada verificador suas verificações pendentes e vencidas, distinguindo umas das outras, conforme a RN22.1. | P §7 · Q | Essencial | Proposto |
| RF11.3 | O sistema deve permitir que o executor registre o progresso de uma ação. | P §7 · Q | Essencial | Proposto |
| RF11.4 | O sistema deve permitir que o executor registre evidências de uma ação, conforme os RF09.3 e RF09.4. | P §7 · Q | Essencial | Proposto |
| RF11.5 | O sistema deve permitir que o verificador registre a conclusão de uma ação, conforme a RN11. | P §7 · L | Essencial | Proposto |
| RF11.6 | O sistema deve permitir que o verificador ajuste uma ação e defina nova data de verificação, conforme a RN11. | P §7 · L | Essencial | Proposto |
| RF11.7 | O sistema deve permitir que o verificador encerre uma ação, conforme a RN11. | P §7 | Essencial | Proposto |
| **RF12** | **Perguntas padrão por cargo** | | | |
| RF12.1 | O sistema deve permitir que o responsável crie perguntas padrão vinculadas a um cargo. | Q · D | Importante | Proposto |
| RF12.2 | O sistema deve permitir que o responsável altere uma pergunta padrão, conforme a RN12. | Q · D | Importante | Proposto |
| RF12.3 | O sistema deve permitir que o responsável desative uma pergunta padrão. | Q · D | Importante | Proposto |
| **RF13** | **Modelos de questionário 360°** | | | |
| RF13.1 | O sistema deve permitir que o responsável crie modelos de questionário 360°. | S · D | Importante | Proposto |
| RF13.2 | O sistema deve permitir que o administrador do ciclo monte o questionário do ciclo a partir de uma cópia de um modelo. | S · D | Importante | Proposto |
| RF13.3 | O sistema deve permitir que o administrador do ciclo monte o questionário do ciclo sem partir de um modelo. | P §6 · D | Importante | Proposto |
| RF13.4 | O sistema deve permitir associar cada pergunta do questionário a uma competência, conforme a RN13. | P §6 · S | Importante | Proposto |
| RF13.5 | O sistema deve permitir alterar a redação das perguntas do questionário de um ciclo antes da abertura. | S · D | Importante | Proposto |
| RF13.6 | O sistema deve permitir alterar a ordem das perguntas do questionário de um ciclo antes da abertura. | S · D | Importante | Proposto |
| RF13.7 | O sistema deve permitir que o administrador do ciclo defina quais perspectivas respondem a cada pergunta antes da abertura. | S · D | Importante | Proposto |
| **RF14** | **Modo de comparação do 360°** | | | |
| RF14.1 | O sistema deve permitir que o administrador do ciclo escolha, antes da abertura, um modo de comparação: apenas atual, referência única ou atual × desejado. | S · D | Importante | Proposto |
| RF14.2 | Quando o modo for referência única, o sistema deve permitir que o administrador do ciclo defina a nota esperada de cada pergunta antes da abertura. | S · D | Importante | Proposto |
| RF14.3 | Quando o modo for atual × desejado, o sistema deve pedir ao participante uma nota atual e uma nota desejada em cada pergunta. | S · D | Importante | Proposto |
| **RF15** | **Relatório do 360°** | | | |
| RF15.1 | O sistema deve apresentar no relatório a média de cada pergunta, separada por perspectiva, conforme a RN07. | P §6 · S | Essencial | Proposto |
| RF15.2 | O sistema deve apresentar no relatório a nota de cada competência, separada por perspectiva, conforme a RN16. | S · D | Importante | Proposto |
| RF15.3 | Quando o modo de comparação não for apenas atual, o sistema deve apresentar no relatório a diferença em relação ao esperado, conforme a RN15. | S · D | Importante | Proposto |
| RF15.4 | O sistema deve sugerir pontos fortes ao administrador do ciclo, conforme a RN17. | S · D | Importante | Pendente (PV-10) |
| RF15.5 | O sistema deve sugerir prioridades de desenvolvimento ao administrador do ciclo, conforme a RN17. | S · D | Importante | Pendente (PV-10) |
| RF15.6 | O sistema deve permitir que o administrador do ciclo altere a seleção e a ordem dos destaques sugeridos antes do compartilhamento. | S · D | Importante | Proposto |
| **RF16** | **Agenda do feedback direto** | | | |
| RF16.1 | O sistema deve permitir que um gestor agende uma conversa de feedback direto com um liderado direto seu, informando data e hora, conforme a RN20. | P §§4–5 · D | Importante | Proposto |
| RF16.2 | O sistema deve permitir que o responsável agende uma conversa de feedback direto com qualquer pessoa da sua organização, informando data e hora, conforme a RN20. | D | Importante | Proposto |
| RF16.3 | O sistema deve recusar um agendamento quando quem agenda não é o responsável nem o gestor imediato de quem recebe o feedback. | D | Importante | Proposto |
| RF16.4 | O sistema deve permitir que quem agendou a conversa a reagende, conforme a RN20. | D | Importante | Proposto |
| RF16.5 | O sistema deve permitir que quem agendou a conversa cancele o agendamento, conforme a RN20. | D | Importante | Proposto |
| RF16.6 | O sistema deve mostrar a cada participante as conversas agendadas de que participa. | P §5 · D | Importante | Proposto |
| **RF17** | **Removido na versão 0.3.** O gestor passou a criar feedback direto para seus liderados diretos sem autorização (RN19.2), e o fluxo de solicitação e aprovação deixou de existir. O identificador não será reutilizado. | | | |
| **RF18** | **Histórico da organização** | | | |
| RF18.1 | O sistema deve permitir que o responsável consulte os feedbacks formais e informais da sua organização. | V §6 · D | Essencial | Proposto |
| RF18.2 | O sistema deve permitir que o responsável consulte os planos de ação da sua organização. | V §6 · D | Essencial | Proposto |
| RF18.3 | O sistema deve permitir que o responsável consulte as sínteses agregadas dos ciclos 360° da sua organização, conforme a RN05. | V §6 · D | Essencial | Proposto |
| **RF19** | **Privacidade e dados pessoais** | | | |
| RF19.1 | O sistema deve apresentar o aviso de privacidade antes do primeiro uso de cada conta. | DOC | Essencial | Proposto |
| RF19.2 | O sistema deve manter o aviso de privacidade acessível em todas as telas depois do primeiro uso. | DOC | Essencial | Proposto |
| RF19.3 | O sistema deve permitir que o usuário consulte os dados pessoais que o sistema mantém sobre ele, conforme a RN21.1. | DOC | Essencial | Proposto |
| RF19.4 | O sistema deve permitir que o usuário exporte os próprios dados em formato estruturado de uso comum, conforme a RN21.1. | DOC | Importante | Proposto |
| RF19.5 | O sistema deve permitir que quem recebeu um feedback direto registre uma contestação, como complemento vinculado ao registro original (RN10). | DOC | Essencial | Proposto |
| RF19.6 | O sistema deve permitir que o responsável defina o prazo de retenção dos registros da sua organização, conforme a RN21.2. | DOC | Essencial | Proposto |
| RF19.7 | Quando o prazo de retenção de um registro vencer, o sistema deve anonimizá-lo, conforme a RN21.3. | DOC | Essencial | Proposto |

## 2. Requisitos não funcionais

Os critérios abaixo cobrem as nove características do modelo de qualidade de produto da [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). As metas numéricas e os navegadores de referência são parâmetros iniciais de homologação propostos para o projeto. Salvo indicação, as medições são feitas no ambiente de homologação.

| ID | Característica / subcaracterística | Critério de aceitação | Fonte | Prioridade | Situação |
| --- | --- | --- | --- | --- | --- |
| **RNF01** | **Adequação funcional** | | | | |
| RNF01.1 | Adequação funcional / completude | O teste de aceitação que reproduz o exemplo de feedback informal da seção 8.1 do processo #61 deve terminar com o feedback registrado sem plano de ação. | P §8 · D | Essencial | Proposto |
| RNF01.2 | Adequação funcional / completude | O teste de aceitação que reproduz o exemplo de feedback formal da seção 8.2 do processo #61 deve terminar com o feedback registrado com perguntas padrão do cargo, plano de ação e evidência. | P §8 · D | Essencial | Proposto |
| RNF01.3 | Adequação funcional / correção | Em um teste de aceitação com um 360° de liderança encerrado no prazo com respostas pendentes e indicações de observação insuficiente, a síntese deve considerar apenas as respostas enviadas e excluir das médias as observações insuficientes. | P §6 · D | Essencial | Proposto |
| **RNF02** | **Eficiência de desempenho** | | | | |
| RNF02.1 | Eficiência de desempenho / comportamento temporal | Com 20 usuários simultâneos e 1.000 registros no histórico, salvar um feedback deve levar até 2 segundos no percentil 95. | DOC · D | Importante | Proposto |
| RNF02.2 | Eficiência de desempenho / comportamento temporal | Com 20 usuários simultâneos e 1.000 registros no histórico, enviar uma resposta 360° deve levar até 2 segundos no percentil 95. | DOC · D | Importante | Proposto |
| RNF02.3 | Eficiência de desempenho / comportamento temporal | Com 20 usuários simultâneos e 1.000 registros no histórico, consultar o histórico deve levar até 2 segundos no percentil 95. | DOC · D | Importante | Proposto |
| **RNF03** | **Execução em navegadores** | | | | |
| RNF03.1 | Flexibilidade / adaptabilidade | Os fluxos informal, formal e 360° devem ser concluídos com sucesso nas versões estáveis do Chrome e do Firefox adotadas na homologação, sem extensões. | D | Importante | Proposto |
| RNF03.2 | Compatibilidade / interoperabilidade | Um registro gravado em um dos dois navegadores deve ser exibido no outro com os mesmos dados e as mesmas permissões. | D | Importante | Proposto |
| **RNF04** | **Capacidade de interação** | | | | |
| RNF04.1 | Capacidade de interação / inclusividade | Todos os controles dos fluxos informal, formal e 360° devem ser acionáveis apenas pelo teclado. | DOC · D | Importante | Proposto |
| RNF04.2 | Capacidade de interação / inclusividade | O elemento com foco deve ter indicação visual em todas as telas dos fluxos informal, formal e 360°. | DOC · D | Importante | Proposto |
| RNF04.3 | Capacidade de interação / autodescritividade | Todo campo de entrada deve ter um rótulo visível associado a ele. | DOC · D | Importante | Proposto |
| RNF04.4 | Capacidade de interação / assistência ao usuário | Quando um campo for preenchido incorretamente, a mensagem de erro deve indicar o campo e o que corrigir. | DOC · D | Importante | Proposto |
| RNF04.5 | Capacidade de interação / proteção contra erros do usuário | Quando o envio de um formulário for recusado por erro de preenchimento, os demais campos devem manter os valores informados. | DOC · D | Importante | Proposto |
| **RNF05** | **Confiabilidade** | | | | |
| RNF05.1 | Confiabilidade / tolerância a falhas | Em um teste com falha simulada durante uma gravação, o sistema deve manter o último estado confirmado e não registrar dados parciais da operação que falhou. | DOC · D | Essencial | Proposto |
| RNF05.2 | Confiabilidade / tolerância a falhas | Em um teste com envio repetido da mesma resposta 360°, o sistema deve registrar uma única resposta. | DOC · D | Essencial | Proposto |
| RNF05.3 | Confiabilidade / tolerância a falhas | Em um teste com falha simulada durante o compartilhamento da síntese, nenhum destinatário deve ter acesso a uma versão parcial. | DOC · D | Essencial | Proposto |
| RNF05.4 | Confiabilidade / recuperabilidade | A equipe deve demonstrar, em homologação, a restauração do histórico, das respostas 360° e dos planos de ação a partir de uma cópia de segurança. | DOC · D | Essencial | Pendente (PV-07) |
| **RNF06** | **Segurança da informação** | | | | |
| RNF06.1 | Segurança / confidencialidade | Toda comunicação entre o navegador e o servidor deve usar HTTPS. | DOC · D | Essencial | Proposto |
| RNF06.2 | Segurança / confidencialidade | Em testes com cada operação, inclusive por link direto, o servidor deve recusar o acesso de um usuário sem o perfil ou o vínculo exigidos pelas RN01, RN09, RN18 e RN19. | V §6 · DOC · D | Essencial | Proposto |
| RNF06.3 | Segurança / confidencialidade | Em testes com duas organizações, nenhum usuário deve consultar dados da organização a que não pertence. | DOC · D | Essencial | Proposto |
| RNF06.4 | Segurança / confidencialidade | Em testes com dois níveis de gestão, cada gestor só deve consultar os feedbacks diretos de que é participante e os recebidos por seus liderados diretos atuais. | D | Essencial | Proposto |
| RNF06.5 | Segurança / confidencialidade | Em testes com contas de cada perfil, apenas o autor deve consultar sua resposta individual do 360°. | S · DOC | Essencial | Proposto |
| RNF06.6 | Segurança / confidencialidade | Em testes com sínteses compartilhadas, nenhuma síntese deve exibir o nome do autor de uma nota, comentário ou exemplo, salvo as notas da perspectiva de gestor (RN07.7). | S · DOC | Essencial | Proposto |
| RNF06.7 | Segurança / responsabilização | Cada alteração de perfil ou de vínculo de gestão e cada compartilhamento de síntese deve gerar um evento de auditoria com data, hora e conta responsável. | DOC · D | Essencial | Proposto |
| RNF06.8 | Segurança / confidencialidade | Nenhum evento de auditoria deve conter o conteúdo de respostas 360°. | DOC · D | Essencial | Proposto |
| **RNF07** | **Testabilidade das regras sensíveis** | | | | |
| RNF07.1 | Manutenibilidade / testabilidade | Deve haver testes automatizados para as regras de autorização das RN01, RN09, RN18 e RN19, e todos devem passar. | DOC · D | Importante | Proposto |
| RNF07.2 | Manutenibilidade / testabilidade | Deve haver testes automatizados para o encerramento e o cancelamento da coleta (RN06), e todos devem passar. | DOC · D | Importante | Proposto |
| RNF07.3 | Manutenibilidade / testabilidade | Deve haver testes automatizados para o cálculo das médias com notas válidas e o mínimo de três notas (RN07), e todos devem passar. | DOC · D | Importante | Proposto |
| RNF07.4 | Manutenibilidade / testabilidade | Deve haver testes automatizados para o cálculo da nota por competência (RN16), e todos devem passar. | DOC · D | Importante | Proposto |
| RNF07.5 | Manutenibilidade / testabilidade | Deve haver testes automatizados para os dois cálculos de diferença em relação ao esperado (RN15), e todos devem passar. | DOC · D | Importante | Proposto |
| RNF07.6 | Manutenibilidade / testabilidade | Deve haver testes automatizados para a conclusão e o encerramento de ações (RN11), e todos devem passar. | DOC · D | Importante | Proposto |
| RNF07.7 | Manutenibilidade / testabilidade | Os testes automatizados devem ser executados apenas com dados fictícios, sem dados reais de colaboradores. | DOC · D | Importante | Proposto |
| **RNF08** | **Configuração sem alteração de código** | | | | |
| RNF08.1 | Flexibilidade / adaptabilidade | O responsável deve conseguir alterar as perguntas padrão por cargo pela aplicação, sem alteração de código nem nova implantação. | P §5 · D | Importante | Proposto |
| RNF08.2 | Flexibilidade / adaptabilidade | O administrador do ciclo deve conseguir definir critérios, escala e prazo de um novo ciclo pela aplicação, sem alteração de código nem nova implantação. | P §6 · D | Importante | Proposto |
| **RNF09** | **Segurança operacional da síntese** | | | | |
| RNF09.1 | Segurança operacional / restrição operacional | O sistema deve impedir o compartilhamento de uma síntese sem revisão registrada. | P §6 · D | Essencial | Proposto |
| RNF09.2 | Segurança operacional / falha segura | Quando não for possível verificar a RN07.3 em algum resultado da síntese, o sistema deve impedir o compartilhamento. | P §6 · D | Essencial | Proposto |
| RNF09.3 | Segurança operacional / alerta de risco | Quando impedir o compartilhamento, o sistema deve informar a causa ao administrador do ciclo. | P §6 · D | Essencial | Proposto |

## 3. Regras de negócio

| ID | Regra | Fonte | Prioridade | Situação |
| --- | --- | --- | --- | --- |
| **RN01** | **Organização e acesso ao feedback direto** | | | |
| RN01.1 | Cada organização tem ao menos um responsável, indicado por ela. | D | Essencial | Pendente (PV-06) |
| RN01.2 | Somente contas ativas podem executar operações no sistema. | DOC · D | Essencial | Proposto |
| RN01.3 | Um usuário só acessa dados da organização à qual sua conta pertence. | DOC · D | Essencial | Proposto |
| RN01.4 | O responsável pode consultar todos os feedbacks diretos da sua organização. | V §6 · D | Essencial | Proposto |
| RN01.5 | Um colaborador só pode consultar os feedbacks diretos de que é participante e os previstos na RN01.8. | V §6 · P §7 | Essencial | Proposto |
| RN01.6 | O participante de um feedback direto mantém o acesso a ele após mudança de vínculo de gestão. | V §6 · D | Essencial | Proposto |
| RN01.7 | Toda conta tem exatamente um perfil: Responsável pela organização ou Colaborador. | D | Essencial | Proposto |
| RN01.8 | Um gestor pode consultar todos os feedbacks diretos recebidos por seus liderados diretos atuais, inclusive os registrados antes de ele se tornar gestor deles. | P §5 · V §2.1 · D | Essencial | Proposto |
| RN01.9 | Um gestor não consulta feedbacks diretos de liderados indiretos, salvo como participante. | D | Essencial | Proposto |
| **RN02** | **Conteúdo do feedback** | | | |
| RN02.1 | Todo feedback registrado contém data da devolutiva, origem, destinatário, fato e contexto, impacto e mensagem. | P §3 · E | Essencial | Proposto |
| RN02.2 | Todo feedback registrado indica se a mensagem contém pontos positivos, construtivos ou ambos. | P §3 · E | Essencial | Proposto |
| RN02.3 | No feedback direto, a origem é a pessoa que deu o feedback. | P §3 | Essencial | Proposto |
| RN02.4 | No 360°, a origem é apresentada por perspectiva, conforme a RN07. | P §3 · P §6 | Essencial | Proposto |
| **RN03** | **Modalidades e plano de ação** | | | |
| RN03.1 | As modalidades informal e formal seguem as mesmas regras de quem pode criar o feedback, definidas na RN19. | D | Essencial | Proposto |
| RN03.2 | Quem dá e quem recebe um feedback direto são pessoas diferentes. | P §3 | Essencial | Proposto |
| RN03.3 | Um feedback formal só pode ser finalizado com ao menos uma ação no plano, inclusive quando a ação é manter uma prática. | P §5 · D | Essencial | Proposto |
| RN03.4 | Um feedback informal pode ser finalizado sem plano de ação. | P §4 · D | Essencial | Proposto |
| RN03.5 | A devolutiva do 360° pode ser finalizada sem plano de ação. | P §6 · D | Essencial | Proposto |
| **RN04** | **Participantes do 360°** | | | |
| RN04.1 | O administrador do ciclo confirma a lista de participantes antes de abrir o ciclo. | P §6 · D | Essencial | Proposto |
| RN04.2 | Cada participante pertence a uma única perspectiva no ciclo. | P §6 · S | Essencial | Proposto |
| RN04.3 | Um ciclo só pode ser aberto com participantes de ao menos duas perspectivas além da autoavaliação. | P §6 · L | Essencial | Proposto |
| RN04.4 | Quando a pessoa avaliada tem liderados diretos, o ciclo só pode ser aberto com ao menos um participante na perspectiva de liderado. | V §2.1 · P §6 · E | Essencial | Proposto |
| RN04.5 | A pessoa avaliada não pode ser administradora do próprio ciclo. | P §6 · D | Essencial | Proposto |
| RN04.6 | Um responsável só pode ser pessoa avaliada de um 360° quando a organização tem outro responsável para administrar o ciclo. | D | Essencial | Proposto |
| **RN05** | **Sigilo das respostas do 360°** | | | |
| RN05.1 | Após a abertura, participantes, perspectivas, critérios, escala e regras de acesso do ciclo não podem ser alterados, e o prazo só pode ser prorrogado conforme a RN06.6. | P §6 · S | Essencial | Proposto |
| RN05.2 | O administrador do ciclo não acessa o conteúdo das respostas individuais. | V §6 · P §6 · DOC | Essencial | Proposto |
| RN05.3 | A pessoa avaliada não pode saber quais participantes enviaram resposta. | P §6 · S | Essencial | Proposto |
| RN05.4 | Uma resposta individual, incluindo autoavaliação e exemplos, só pode ser consultada por quem a enviou, em qualquer perfil. A única exceção são as notas da perspectiva de gestor, exibidas na síntese conforme a RN07.7. | V §6 · P §6 · S · DOC | Essencial | Proposto |
| **RN06** | **Envio, encerramento e cancelamento da coleta** | | | |
| RN06.1 | Cada participante envia uma única resposta por ciclo, que não pode ser alterada após o envio. | P §6 · DOC | Essencial | Pendente (PV-09) |
| RN06.2 | A coleta encerra na data e hora de encerramento do ciclo ou quando todos os participantes enviam resposta, o que ocorrer primeiro. | P §6 · D | Essencial | Proposto |
| RN06.3 | O ciclo só pode ser cancelado antes do compartilhamento da síntese, com registro do motivo. | P §6 · D | Essencial | Proposto |
| RN06.4 | Após o encerramento ou o cancelamento, o ciclo não aceita novas respostas. | P §6 · D | Essencial | Proposto |
| RN06.5 | O encerramento e o cancelamento preservam o registro do ciclo e as respostas já recebidas. | DOC · D | Essencial | Proposto |
| RN06.6 | O prazo da coleta só pode ser prorrogado antes do encerramento, para uma data e hora posteriores à atual, e pode ser prorrogado mais de uma vez. | S · D | Importante | Proposto |
| **RN07** | **Cálculo e proteção da síntese** | | | |
| RN07.1 | A síntese apresenta, para cada pergunta e perspectiva, a média das notas válidas. | P §6 · S | Essencial | Proposto |
| RN07.2 | A indicação de observação insuficiente conta como resposta enviada e não entra na média. | P §6 · S | Essencial | Proposto |
| RN07.3 | Nas perspectivas de par, liderado e outra, um resultado só é exibido quando há ao menos três participantes com nota válida naquela pergunta e perspectiva. | S · DOC · D | Essencial | Proposto |
| RN07.4 | Quando uma perspectiva de par, liderado ou outra não alcança o mínimo da RN07.3 em uma pergunta, suas notas nessa pergunta passam para um grupo "outros", que reúne todas as perspectivas nessa situação. | S · DOC · D | Essencial | Proposto |
| RN07.5 | Quando o grupo "outros" também não alcança o mínimo da RN07.3, o resultado é omitido, e a síntese indica que houve omissão por falta de base. | P §6 · DOC | Essencial | Proposto |
| RN07.6 | A autoavaliação não entra nas médias das demais perspectivas e é exibida separadamente apenas à pessoa avaliada. | P §6 · S | Essencial | Proposto |
| RN07.7 | As notas da perspectiva de gestor são exibidas na síntese identificadas como do gestor, sem o mínimo da RN07.3. | S · D | Essencial | Proposto |
| **RN08** | **Compartilhamento da síntese** | | | |
| RN08.1 | A síntese só pode ser compartilhada depois de revisada pelo administrador do ciclo. | P §6 · L | Essencial | Proposto |
| RN08.2 | Os destinatários consultam apenas a versão compartilhada da síntese. | P §6 · DOC | Essencial | Proposto |
| RN08.3 | A versão compartilhada não exibe respostas individuais nem nomes de participantes, salvo a perspectiva de gestor (RN07.7). | P §6 · DOC | Essencial | Proposto |
| RN08.4 | A versão compartilhada só exibe os comentários e exemplos mantidos na revisão. | P §6 · DOC | Essencial | Proposto |
| RN08.5 | Após o compartilhamento, a coleta do ciclo não pode ser reaberta. | P §6 · D | Essencial | Proposto |
| RN08.6 | Correções da síntese e comparações entre versões seguem as RN07 e RN08. | DOC · D | Essencial | Proposto |
| RN08.7 | Os destinatários da síntese são a pessoa avaliada e seu gestor imediato vigente no momento do compartilhamento. | P §6 · D | Essencial | Proposto |
| **RN09** | **Acesso a ações, complementos e evidências** | | | |
| RN09.1 | Quem tem acesso a um feedback tem acesso às ações, complementos e evidências vinculados a ele. | P §7 · D | Essencial | Proposto |
| RN09.2 | O executor e o verificador de uma ação que não são participantes do feedback de origem consultam apenas a ação, seu resultado esperado, sua evidência esperada e seus registros de progresso e verificação. | P §7 · D | Essencial | Proposto |
| **RN10** | **Preservação dos registros** | | | |
| RN10.1 | Um feedback registrado não pode ser alterado nem excluído; mudanças são feitas por correção ou complemento (RF09.5, RF09.6). | V §6 · P §7 · DOC | Essencial | Proposto |
| RN10.2 | Todo registro guarda a conta que o fez e a data e hora em que foi feito. | V §6 · P §7 | Essencial | Proposto |
| RN10.3 | Uma correção ou um complemento fica vinculado ao registro original. | P §7 · DOC | Essencial | Proposto |
| RN10.4 | A desativação de uma conta mantém a identificação da pessoa nos registros já feitos. | DOC · D | Essencial | Proposto |
| **RN11** | **Conclusão e ajuste das ações** | | | |
| RN11.1 | Uma ação só pode ser concluída pelo verificador, com registro de evidência que ele declara compatível com o resultado esperado. | P §7 · Q · L | Essencial | Proposto |
| RN11.2 | Quando o verificador não conclui a ação por falta de evidência ou de resultado, ele registra se o executor teve oportunidade e apoio para executá-la. | P §7 · L | Essencial | Proposto |
| RN11.3 | O ajuste de uma ação exige nova data de verificação. | P §7 | Essencial | Proposto |
| RN11.4 | O encerramento de uma ação sem conclusão exige o registro do motivo. | P §7 | Essencial | Proposto |
| RN11.5 | Um plano de ação termina quando todas as suas ações estão concluídas ou encerradas. | P §7 | Essencial | Proposto |
| **RN12** | **Perguntas padrão por cargo** | | | |
| RN12.1 | As perguntas padrão sugeridas na preparação são as do cargo de quem recebe o feedback formal. | P §5 · Q | Essencial | Proposto |
| RN12.2 | As perguntas acrescentadas na preparação valem apenas para aquela conversa. | P §5 · D | Essencial | Proposto |
| RN12.3 | Alterações nas perguntas padrão valem para novas preparações e não modificam as perguntas já vinculadas a uma preparação. | Q · D | Essencial | Proposto |
| **RN13** | **Perguntas do 360°** | | | |
| RN13.1 | Cada pergunta do 360° pertence a uma única competência. | P §6 · S | Essencial | Proposto |
| RN13.2 | Cada participante responde apenas às perguntas atribuídas à sua perspectiva. | S · D | Essencial | Proposto |
| RN13.3 | Após a abertura, as perguntas, a escala e as notas esperadas do ciclo não podem ser alteradas. | P §6 · S | Essencial | Proposto |
| RN13.4 | Alterações em um modelo de questionário não modificam os ciclos já abertos. | S · D | Essencial | Proposto |
| **RN14** | **Escala de notas** | | | |
| RN14.1 | A escala padrão vai de 1 a 5: muito abaixo do esperado, abaixo do esperado, dentro do esperado, acima do esperado e muito acima do esperado. | S · D | Essencial | Proposto |
| RN14.2 | Todas as perspectivas de um ciclo usam a mesma escala. | P §6 · S | Essencial | Proposto |
| RN14.3 | Toda pergunta oferece a opção "não tive oportunidade de observar", que não gera nota. | P §6 · S | Essencial | Proposto |
| **RN15** | **Diferença em relação ao esperado** | | | |
| RN15.1 | No modo de referência única, a diferença de cada pergunta é a nota esperada menos a média das notas atuais válidas. | S · D | Importante | Proposto |
| RN15.2 | No modo atual × desejado, a diferença de cada pergunta é a média de (nota desejada − nota atual) entre as respostas com as duas notas. | S · D | Importante | Proposto |
| RN15.3 | A diferença só é exibida quando atende ao mínimo de notas da RN07.3. | S · DOC | Importante | Proposto |
| RN15.4 | No modo apenas atual, a síntese não apresenta diferença. | S · D | Importante | Proposto |
| **RN16** | **Nota por competência** | | | |
| RN16.1 | Em cada perspectiva, a nota de uma competência é a média simples das médias exibíveis de suas perguntas. | S · D | Importante | Proposto |
| RN16.2 | A comparação de uma competência entre perspectivas usa apenas as perguntas com resultado exibível em todas as perspectivas comparadas. | S · D | Importante | Proposto |
| RN16.3 | Quando não há pergunta com resultado exibível em todas as perspectivas comparadas, a síntese indica que a comparação daquela competência não é possível. | S · D | Importante | Proposto |
| RN16.4 | Resultados omitidos pela RN07 não entram em nenhum resumo exibido. | S · DOC | Importante | Proposto |
| **RN17** | **Destaques sugeridos** | | | |
| RN17.1 | Os pontos fortes sugeridos são as perguntas com as maiores médias atuais. | S · DOC · D | Importante | Pendente (PV-10) |
| RN17.2 | Nos modos com referência, as prioridades sugeridas são as perguntas com as maiores diferenças positivas em relação ao esperado. | S · D | Importante | Pendente (PV-10) |
| RN17.3 | No modo apenas atual, as prioridades sugeridas são as perguntas com as menores médias atuais. | S · D | Importante | Pendente (PV-10) |
| RN17.4 | Alterar a seleção ou a ordem dos destaques não modifica as notas calculadas. | S · DOC | Importante | Proposto |
| **RN18** | **Hierarquia de gestão** | | | |
| RN18.1 | Cada conta tem no máximo um gestor imediato vigente. | V §3.2 · D | Essencial | Proposto |
| RN18.2 | O gestor imediato pertence à mesma organização que o liderado. | V §3.2 · D | Essencial | Proposto |
| RN18.3 | A hierarquia de gestão não forma ciclos. | D | Essencial | Proposto |
| RN18.4 | Um gestor pode ter um gestor imediato. | V §3.2 | Essencial | Proposto |
| RN18.5 | O gestor que recebe feedback de seu gestor imediato mantém as permissões sobre os próprios liderados. | V §3.2 · D | Essencial | Proposto |
| RN18.6 | Qualquer conta da organização, de qualquer perfil, pode ser gestor imediato de outra conta. | D | Essencial | Proposto |
| RN18.7 | Uma conta passa a ser gestor ao receber o primeiro liderado direto e deixa de ser ao perder o último. | D | Essencial | Proposto |
| **RN19** | **Quem cria feedback direto e ciclo 360°** | | | |
| RN19.1 | O responsável pode criar feedback direto para qualquer pessoa da sua organização. | D | Essencial | Proposto |
| RN19.2 | Um gestor pode criar feedback direto para seus liderados diretos sem solicitar autorização. | D | Essencial | Proposto |
| RN19.3 | Fora do perfil Responsável, o feedback direto só vai de cima para baixo na hierarquia: quem cria é o gestor imediato de quem recebe. | D | Essencial | Proposto |
| RN19.4 | Um colaborador sem liderados diretos não pode criar feedback direto. | D | Essencial | Proposto |
| RN19.5 | Quem cria um feedback direto é quem dá o feedback. | D | Essencial | Proposto |
| RN19.6 | Somente o responsável pode criar um ciclo 360°. | P §6 · D | Essencial | Proposto |
| **RN20** | **Agenda do feedback direto** | | | |
| RN20.1 | Quem pode criar um feedback direto pode agendar e reagendar a conversa correspondente. | D | Importante | Proposto |
| RN20.2 | Alterações e cancelamentos de um agendamento ficam visíveis aos participantes. | D | Importante | Proposto |
| RN20.3 | Um agendamento cancelado permanece registrado com a conta que cancelou e a data. | D | Importante | Proposto |
| **RN21** | **Privacidade e retenção** | | | |
| RN21.1 | A consulta e a exportação dos próprios dados não incluem respostas 360° de outras pessoas nem a identidade de quem respondeu. | DOC | Essencial | Proposto |
| RN21.2 | O prazo de retenção conta a partir da data do registro do feedback ou do encerramento do ciclo 360°. | DOC · D | Essencial | Proposto |
| RN21.3 | A anonimização substitui a identificação das pessoas por um código sem relação com elas e preserva os resultados agregados. | DOC · D | Essencial | Proposto |
| RN21.4 | Na anonimização, os textos livres do registro são substituídos por um aviso de remoção, porque podem citar pessoas. | DOC · D | Essencial | Proposto |
| **RN22** | **Avisos** | | | |
| RN22.1 | O sistema avisa sobre pendências apenas na própria aplicação. O e-mail é usado somente para a recuperação de acesso. | D | Essencial | Proposto |

A privacidade das respostas individuais no 360° é obrigatória. O mínimo de três notas válidas por grupo e pergunta é o parâmetro inicial proposto para reduzir a identificação indireta. A perspectiva de gestor é exibida identificada (RN07.7), e grupos abaixo do mínimo são reunidos em "outros" (RN07.4). [Processo da #61](../modelos/processo/definicao-processo-feedback.md#6-processo-do-feedback-360) · [Análise do Spidergap](../levantamento/sistemas-analogos/spidergap/analise.md#6-confidencialidade-segurança-e-limites)

## 4. Perfis de acesso

Resumo das regras RN01, RN09, RN18 e RN19. "Gestor" é um papel: vale para qualquer conta com liderados diretos, inclusive o responsável. Assim, a mesma regra atende a uma organização em que o responsável é o único gestor, a uma em que ele lidera outros gestores e a hierarquias com mais níveis.

| Operação | Responsável pela organização | Colaborador que é gestor | Colaborador sem liderados |
| --- | --- | --- | --- |
| Administrar contas, perfis, cargos e vínculos de gestão | Na própria organização | — | — |
| Manter perguntas padrão e modelos de questionário | Na própria organização | — | — |
| Criar, agendar e registrar feedback direto e seu plano | Para qualquer pessoa da organização (RN19.1) | Para seus liderados diretos, sem autorização (RN19.2, RN19.3) | — (RN19.4) |
| Receber feedback direto | Sim | Sim, do seu gestor imediato ou do responsável | Sim, do seu gestor imediato ou do responsável |
| Consultar feedback direto e histórico | Na própria organização (RN01.4) | Quando participou e os recebidos por seus liderados diretos atuais (RN01.8) | Quando participou (RN01.5) |
| Contribuir em feedback direto já criado | Acrescentar fatos e apresentar autoavaliação ao receber | Acrescentar fatos e apresentar autoavaliação ao receber | Acrescentar fatos e apresentar autoavaliação ao receber |
| Acompanhar ações do plano | Consultar os planos da organização e atuar como executor ou verificador | Atuar como executor ou verificador das ações atribuídas | Atuar como executor ou verificador das ações atribuídas |
| Configurar, abrir e cancelar o 360° | Na própria organização (RN19.6, RN04, RN06). A coleta encerra no prazo ou após o último envio | — | — |
| Revisar, compartilhar e consultar sínteses 360° | Na própria organização, conforme RN05 e RN08 | Consultar a própria síntese e a dos liderados diretos após o compartilhamento (RN08.7) | Consultar a própria síntese após o compartilhamento |
| Responder ao 360° | Quando convidado | Quando convidado | Quando convidado |

O feedback de liderados para gestores e entre colegas é coletado pelo 360°, nas perspectivas de liderado e de par (RN04.4).

## 5. Orientações do processo que não são requisitos do sistema

As frases abaixo constavam de requisitos anteriores. Elas orientam as pessoas no processo de feedback, mas o sistema não consegue verificá-las. Por isso, ficam registradas aqui e na [definição do processo](../modelos/processo/definicao-processo-feedback.md).

| Orientação | Origem | Onde estava |
| --- | --- | --- |
| Priorizar o registro do feedback informal, mesmo quando a conversa for suficiente. | P §4 | RN03 |
| Convidar para o 360° apenas pessoas que conhecem o trabalho da pessoa avaliada. | P §6 | RN04 |
| Incluir no 360° os liderados que tiveram oportunidade de observar a atuação de quem exerce liderança. O sistema verifica apenas a presença da perspectiva de liderado (RN04.4). | P §6 | RN04 |
| Formular cada pergunta do 360° sobre um comportamento observável. | P §6 · S | RN13 |
| Omitir da síntese comentários e exemplos que possam identificar a autoria. O sistema oferece a omissão (RF07.4) e aplica o mínimo de notas (RN07.3). | P §6 | RN07 e RN08 |
