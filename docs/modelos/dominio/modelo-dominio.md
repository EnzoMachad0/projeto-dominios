# Modelo de domínio

Versão 0.2 — 8 de dezembro de 2026. Situação: **proposta para validação com a equipe e o stakeholder**.

O domínio é o processo de feedback nas empresas, conforme a [definição do processo](../processo/definicao-processo-feedback.md). Uma organização registra feedbacks diretos, informais ou formais, conduz ciclos de feedback 360° e acompanha os planos de ação que nascem desses feedbacks. O modelo segue o capítulo 9 de Larman: conceitos, associações e atributos essenciais, sem operações.

## Conceitos e linguagem do negócio

Os termos de negócio, como feedback, origem, destinatário, fato, impacto e mensagem, estão no [glossário de conceitos](../processo/conceitos-feedback.md). Esta seção descreve como eles aparecem no sistema.

**Organização** reúne as contas, os cargos e todos os registros. Nenhuma informação é compartilhada entre organizações (RN01). Ela guarda o **prazo de retenção** definido pelo responsável. Vencido o prazo, o registro é anonimizado: as pessoas passam a ser representadas por contas anônimas substitutas, os textos livres são removidos, e os resultados agregados se mantêm (RF19, RN21).

**Conta** é a pessoa cadastrada, com um único perfil de acesso: Responsável pela organização ou Colaborador (RN01.7). **Gestor** é um papel, e não um perfil: é gestor quem tem liderados diretos, inclusive o responsável (RN18). Outros papéis, como quem dá, quem recebe, convidado, executor e verificador, também são circunstanciais.

**Vínculo de gestão** indica a quem cada pessoa se reporta. A hierarquia pode ter vários níveis e não admite ciclos. O vínculo guarda início e fim, para que o histórico continue consultável depois de uma mudança (RN01, RN18).

**Feedback direto** é o registro de uma conversa entre duas pessoas: quem dá (origem) e quem recebe (destinatário). Também identifica quem registrou. É **informal** ou **formal**. O formal tem preparação com objetivo, período, critérios e perguntas, e exige plano (RN03). O **agendamento** marca a conversa. As **contribuições** são os fatos e a autoavaliação trazidos pelos participantes na preparação. Os **complementos** corrigem, completam ou contestam um registro sem alterá-lo (RN10, RF19.5). As **evidências** descrevem fatos do trabalho ou referenciam documentos existentes.

**Pergunta padrão** é uma pergunta vinculada a um cargo, sugerida na preparação do formal. A preparação guarda uma cópia das perguntas usadas (RN12).

**Modelo de questionário** organiza perguntas do 360° por **competência**. Cada pergunta avalia um comportamento observável e indica as perspectivas que podem respondê-la (RN13).

**Ciclo 360°** é a coleta de observações sobre uma **pessoa avaliada**, administrada por um responsável que não é ela. Ao abrir, o ciclo fixa uma cópia das perguntas, a escala, o modo de avaliação, o prazo e os **participantes**, cada um em uma única **perspectiva** (RN04, RN05).

**Resposta 360°** é o envio único de um participante, com um **item** por pergunta: nota atual, nota desejada (no modo atual × desejado) ou a indicação de observação insuficiente, e um exemplo opcional. É visível apenas ao autor (RN05).

**Síntese 360°** é o resultado agregado do ciclo, em versões. Apresenta **resultados agregados** por pergunta e competência e por perspectiva, reúne em "outros" as perspectivas abaixo do mínimo, mostra as notas do gestor identificadas, omite o que segue sem base suficiente e traz **destaques** (pontos fortes e prioridades) revisados por quem conduz a devolutiva (RN07, RN15 a RN17).

**Devolutiva 360°** é o registro da conversa sobre a síntese, com pontos fortes e prioridades (RF08).

**Plano de ação** nasce de um feedback direto ou de uma devolutiva 360°. Cada **ação** tem resultado esperado, executor, verificador, prazo, data de verificação e evidência esperada. Os **registros de ação** guardam progresso, ajustes, conclusão e encerramento (RF10, RF11, RN11).

## Modelo conceitual

Fonte editável: [modelo-dominio.mmd](modelo-dominio.mmd). Exportação: [exportacoes/modelo-dominio.png](exportacoes/modelo-dominio.png).

![Modelo de domínio](exportacoes/modelo-dominio.png)

## Responsabilidades do domínio

| Regra | Onde se aplica |
| --- | --- |
| Separação entre organizações | Todo conceito pertence, direta ou indiretamente, a uma organização (RN01). |
| Quem pode criar feedback direto | O responsável cria para qualquer pessoa da organização. O gestor cria para seus liderados diretos, sem autorização. Quem cria é quem dá o feedback (RN18, RN19). |
| Plano obrigatório no formal | Um feedback formal só passa a registrado com um plano de ao menos uma ação (RN03). |
| Versões fixas | A preparação formal e o ciclo 360° guardam cópias das perguntas. Modelos e catálogo continuam editáveis (RN12, RN13). |
| Sigilo do 360° | A resposta pertence ao participante e só é visível a ele. Síntese e destaques usam apenas valores agregados (RN05, RN07, RN08). |
| Preservação | Contas são desativadas, ciclos e agendamentos são cancelados, e registros recebem complementos. Nada é sobrescrito (RN06, RN10, RN20). |
| Conclusão de ações | Só o verificador conclui, com evidência. O plano termina quando todas as ações estão concluídas ou encerradas (RN11). |

## Exemplos

Os exemplos reproduzem os casos da [definição do processo](../processo/definicao-processo-feedback.md#8-exemplos-de-feedback-direto).

**Informal.** Júlia dá um feedback a André, seu liderado direto. Ela registra um feedback direto informal com origem e registradora Júlia e destinatário André. A conversa foi suficiente, e o registro não tem plano.

**Formal.** Luana, gestora de Rafael, prepara um feedback formal para Rafael, seu liderado imediato. O sistema copia as perguntas padrão do cargo de Rafael. Depois da conversa, Luana registra o feedback e um plano com a ação "pedir as confirmações às terças-feiras", executor Rafael, verificadora Luana e data de verificação 1º de abril. Na data, Luana registra a conclusão com a evidência dos quatro repasses no prazo, e o plano termina.

**360°.** Um ciclo para uma gestora tem perspectivas gestor, pares e liderados. Os liderados enviaram duas notas válidas em uma pergunta. Essas notas vão para o grupo "outros". Se o grupo também ficar abaixo de três notas, a síntese omite o resultado. A nota do gestor aparece identificada, sem mínimo.

## Limites e decisões propostas

- O cadastro da própria organização não tem requisito. A equipe propõe fazê-lo na implantação, fora da aplicação (AD12 e lacuna A06 da [arquitetura](../arquitetura/README.md)).
- O vínculo entre resposta e autor é necessário para impedir um segundo envio, mas nunca é exposto a outros perfis (AD06, lacuna A04).
- Não há conceitos para os requisitos de LGPD que ficaram fora do RF19, como o registro de requisições de titulares (ponto PV-08 da [pauta de validação](../../validacao/pauta-validacao-stakeholder.md)).
