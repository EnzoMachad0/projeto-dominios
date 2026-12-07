# Síntese comparativa dos sistemas análogos

Síntese da [issue #60](https://github.com/EnzoMachad0/projeto-dominios/issues/60). Compara como o [Culture Amp](culture-amp-processo.md) e o [OrangeHRM Starter](orangehrm-processo.md) apoiam o processo de feedback, do início ao acompanhamento, e indica o que isso traz para a definição do processo na [#61](https://github.com/EnzoMachad0/projeto-dominios/issues/61).

## Sistemas e evidências

| Sistema | Por que foi escolhido | Evidência | Limite de acesso |
| --- | --- | --- | --- |
| Culture Amp | Já era o sistema análogo do projeto; cobre avaliação formal, 360°, feedback informal, conversas e plano de desenvolvimento | Central de suporte oficial | Sem plano gratuito nem teste; nada foi observado em uso |
| OrangeHRM Starter | Gratuito, de código aberto e testável sem cadastro; representa um processo mínimo, em contraste com o Culture Amp | [Teste no demo público](orangehrm-teste.md) e central de ajuda | Demo compartilhado; envio de e-mail não verificado |

Os dois sistemas mostram o que o software permite fazer. Não mostram como as organizações conduzem o feedback, nem comprovam um processo correto ou universal.

## Comparação do processo

| Aspecto | Culture Amp | OrangeHRM |
| --- | --- | --- |
| **Fluxos** | Seis fluxos independentes: ciclo formal, 360°, feedback informal, reconhecimento, conversas individuais e plano de desenvolvimento | Dois fluxos independentes: avaliação formal e registro contínuo (*tracker*) |
| **Início do formal** | Administrador agenda um ciclo para muitas pessoas; começa sozinho na data | RH cria e ativa uma avaliação por colaborador |
| **Início do informal** | Qualquer pessoa dá ou pede feedback a qualquer colega | Só existe dentro de um *tracker* que o RH cria |
| **Avaliadores** | Autoavaliação, pares indicados pelo colaborador e escolhidos pelo gestor, liderados e gestor | Autoavaliação e supervisor direto; ninguém mais |
| **Critérios** | Perguntas configuradas por ciclo | KPIs fixos por cargo |
| **Gestor vê a autoavaliação antes de avaliar** | Sim, na mesma tela, com feedback recebido e metas | Sim, depois que a autoavaliação é concluída |
| **Devolutiva do formal** | Gestor ou administrador compartilha manualmente, por pergunta; não tem volta | Automática quando o supervisor conclui |
| **Devolutiva do informal** | Imediata, sem aprovação; autor identificado; quem envia escolhe se o gestor vê | Imediata para todos os participantes do *tracker* |
| **Registro da conversa** | Colaborador confirma que conversou com o gestor (opcional); conversas individuais têm pauta e itens de ação | Nenhum |
| **Resposta do colaborador** | Confirmação de conversa; não há contestação descrita | Nenhuma |
| **Encaminhamentos** | Suporte recomenda definir metas; plano de desenvolvimento é fluxo separado, criado pelo colaborador e ativado pelo gestor | Nenhum |
| **Acompanhamento** | Itens de ação nas conversas individuais; plano revisado nas conversas | Nenhum |
| **Término do formal** | Administrador fecha o ciclo manualmente; pode reabrir | Supervisor conclui; irreversível, sem reabertura |
| **Término do informal e do plano** | Sem término; o plano é fechado sem critério descrito | Sem término |
| **Anonimato** | 360° não é anônimo e não tem mínimo de respostas; informal identificado | Nenhum |
| **Prazo** | Prazos não bloqueiam envios | Prazo sem efeito; aceita prazo vencido |

## O que os dois sistemas têm em comum

- **Formal e informal são fluxos separados.** Nenhum dos dois trata o feedback como um processo único; cada modalidade tem início, participantes e fim próprios.
- **O gestor vê a autoavaliação antes de concluir a própria avaliação.** Os dois fazem o contrário da RN09 do projeto, que exige responder cada avaliação sem acesso às demais.
- **O informal chega sem aprovação.** Em nenhum dos dois o gestor ou o RH filtra o feedback informal antes de quem o recebe.
- **O processo não tem um fim claro depois da devolutiva.** No OrangeHRM nada acontece depois da nota; no Culture Amp, metas e plano dependem de iniciativa e o plano não tem critério de conclusão. A [síntese da literatura](../pesquisa-literatura/sintese.md) (seção 4) também não oferece critério comum de encerramento.

## Onde diferem, e o que isso significa para o projeto

| Diferença | Consequência para o projeto |
| --- | --- |
| Liberação manual (Culture Amp) ou automática (OrangeHRM) | A RN09 já escolhe a liberação pelo gestor ou pelo RH, como no Culture Amp. O BPMN ainda mostra essa etapa na raia do sistema e precisa ser corrigido |
| Confirmação de conversa e itens de ação (Culture Amp) ou nada (OrangeHRM) | O projeto prevê plano de ação com pontos de verificação (RF18, RN13), mais próximo do Culture Amp. Falta decidir se a devolutiva em si é registrada |
| Plano como fluxo separado, criado pelo colaborador (Culture Amp), ou inexistente (OrangeHRM) | A RN13 liga o plano ao feedback que o motivou, o que nenhum dos dois faz diretamente. É uma escolha do projeto, sem apoio nos sistemas |
| Registro contínuo aberto a qualquer colega (Culture Amp) ou restrito a um *tracker* criado pelo RH (OrangeHRM) | O RF20 prevê feedback informal motivado por um evento, mais próximo do Culture Amp. O *tracker* mostra uma alternativa: um registro de fatos do período, sem destinatário |
| Fatos do período na tela da avaliação (Culture Amp) ou à parte (OrangeHRM) | O questionário pede fatos à mão na preparação (P03, P12). O OrangeHRM mostra o problema de deixá-los separados |

## Contribuições para a definição do processo

Cada item é uma proposta para a #61, com a necessidade que atende. Nenhum é decisão.

1. **Mostrar ao gestor, na preparação da devolutiva, os feedbacks e registros do período.** Atende à dificuldade de lembrar fatos concretos ([questionário](../questionario-feedback/sintese.md), P03, P04, P12; dor D3). Culture Amp faz; OrangeHRM não.
2. **Permitir ao colaborador trazer contexto antes da avaliação.** Os dois sistemas fazem isso pela autoavaliação; atende à P12 do questionário. A ordem de visibilidade precisa ser conciliada com a RN09.
3. **Registrar que a devolutiva aconteceu.** O Culture Amp usa a confirmação do colaborador. Dá ao gestor e ao RH evidência de que o resultado foi conversado, e não só liberado (RN09; dor D4).
4. **Registrar e retomar combinados.** Itens de ação que passam para a conversa seguinte (Culture Amp) atendem às respostas P05 e P06 do questionário e à dor D4, e se encaixam no plano de ação do RF18.
5. **Definir o término de cada fluxo.** Nenhum dos sistemas o faz bem; o projeto precisa dizer quando um feedback formal, um informal e um plano de ação terminam.

## Dúvidas para a #61

- A RN09 (cada avaliação respondida sem acesso às demais) se mantém, mesmo que os dois sistemas mostrem a autoavaliação ao gestor antes de ele avaliar?
- O feedback informal chega direto a quem recebe, como nos dois sistemas, ou passa por gestor ou RH?
- O colaborador pode responder, contestar ou confirmar a devolutiva?
- O plano de ação nasce de um feedback (RN13) ou pode ser criado pelo colaborador de forma independente, como no Culture Amp?
- Quando termina um plano de ação: no prazo, na verificação pelo gestor ou na conclusão das ações?
- O que acontece quando uma coleta passa do prazo?
- A regra de anonimato do projeto (RN-DOC-02 e RN-DOC-03) é mais rígida que a dos dois sistemas. Isso se mantém?
