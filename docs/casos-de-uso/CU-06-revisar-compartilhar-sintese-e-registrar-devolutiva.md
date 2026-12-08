# CU-06 — Revisar e compartilhar a síntese e registrar a devolutiva do 360°

| Campo | Informação |
| --- | --- |
| Responsável pela revisão | A definir |
| Versão | 0.1 — 8 de dezembro de 2026 |
| Formato | Completo, estilo essencial (Larman, cap. 6) |
| Situação | Proposto, aguarda validação com o stakeholder |

## Escopo

Aplicação web de feedback.

## Nível

Objetivo do usuário: o condutor da devolutiva libera uma síntese segura à pessoa avaliada e registra o que foi discutido. A liberação e o registro da devolutiva podem ocorrer em sessões diferentes.

## Ator principal

**Condutor da devolutiva**: o responsável pela organização que administra o ciclo (RN04, RN08).

## Partes interessadas e interesses

| Parte interessada | Interesse |
| --- | --- |
| Pessoa avaliada | Receber resultados comparáveis entre perspectivas, com pontos fortes e prioridades claros. |
| Convidados | Não ter a autoria identificada por grupos pequenos, comentários ou comparação entre versões. |
| Responsável pela organização | Conduzir a devolutiva com base em resultados calculados de forma verificável. |

## Pré-condições

1. O condutor está autenticado (CU-13).
2. O ciclo está **ENCERRADO**, no prazo ou após o último envio (RN06).

## Garantias de sucesso (pós-condições)

1. Existe uma síntese **COMPARTILHADA** com médias por pergunta e competência, separadas por perspectiva, calculadas pelo modo do ciclo (RF07, RF15).
2. Nenhum resultado de par, liderado ou outra perspectiva com menos de três notas válidas ou com risco de identificação foi exibido. Grupos abaixo do mínimo foram reunidos em "outros", e as notas do gestor aparecem identificadas (RN07).
3. A pessoa avaliada e seu gestor imediato consultam apenas a versão liberada, sem respostas individuais nem nomes de pares e liderados (RN08).
4. O ciclo fica **COMPARTILHADO**. Não recebe novas respostas.
5. Existe a devolutiva registrada com pontos fortes e prioridades e, se houver ações, um plano vinculado (RF08).

## Garantias mínimas

Se faltar revisão ou não for possível aplicar as regras de proteção da autoria, a síntese continua restrita e o condutor recebe o motivo (RNF09).

## Gatilho

O ciclo é encerrado.

## Fluxo principal de sucesso

1. O sistema gera a síntese com as respostas recebidas, em situação **EM_REVISAO**:
   1. calcula a média das notas válidas por pergunta e perspectiva, sem contar "não tive oportunidade de observar" (RN07);
   2. calcula a nota de cada competência pela média simples das médias publicáveis de suas perguntas (RN16);
   3. calcula a diferença em relação ao esperado conforme o modo do ciclo (RN15);
   4. reúne no grupo "outros" as notas de par, liderado ou outra perspectiva que não alcançam três notas válidas na pergunta, omite o grupo "outros" que também fica abaixo do mínimo, registra o motivo e mostra as notas do gestor identificadas, sem mínimo (RN07.3 a RN07.5, RN07.7);
   5. sugere pontos fortes e prioridades (RN17).
2. O condutor abre a síntese para revisão.
3. O sistema apresenta os resultados, os itens omitidos com o motivo e os destaques sugeridos. Não apresenta respostas individuais.
4. O condutor indica os limites da comparação, quando as perspectivas não tiverem base comum (RN16).
5. O condutor redige ou omite comentários da síntese e ajusta a seleção e a ordem dos destaques, sem alterar as notas calculadas (RN17).
6. O condutor solicita o compartilhamento. O sistema define como destinatários a pessoa avaliada e seu gestor imediato vigente (RN08.7).
7. O sistema verifica que houve revisão e que nenhuma regra de proteção foi violada (RNF09). Registra a versão compartilhada, muda a síntese para **COMPARTILHADA** e o ciclo para **COMPARTILHADO** e grava o evento de auditoria.
8. A pessoa avaliada consulta a síntese liberada e, separadamente, sua autoavaliação (RN07). O gestor imediato consulta a síntese liberada, sem a autoavaliação.
9. Depois da conversa (fora do sistema), o condutor registra a devolutiva: data, pontos fortes, prioridades discutidas e mensagem (RF08, RN02).
10. O condutor informa que há ações a executar e vincula um plano com cada ação (RF10).
11. O sistema grava a devolutiva e o plano e mostra as ações nas pendências dos responsáveis.

## Extensões (fluxos alternativos)

- **1a. Uma perspectiva de par, liderado ou outra tem menos de três notas válidas em uma pergunta.** Suas notas vão para o grupo "outros". Se o grupo também ficar abaixo de três notas válidas, o resultado é omitido, e a síntese indica a omissão por falta de base (RN07.4, RN07.5).
- **5a. Um comentário pode identificar quem respondeu.** O condutor o omite ou o redige de outra forma (processo, seção 6).
- **7a. A proteção da autoria não pode ser aplicada, por exemplo por um agrupamento que expõe notas.** O sistema muda a síntese para **BLOQUEADA**, mantém o conteúdo restrito e informa a causa. O condutor volta ao passo 4 (RNF09).
- **7b. Um gestor ou colaborador tenta liberar a síntese.** O sistema recusa (CA08).
- **8a. A síntese precisa de correção depois do compartilhamento.** O condutor gera nova versão. A mesma proteção se aplica à correção e à comparação entre versões (RN08).
- **10a. Não há ações a executar ou verificar.** A devolutiva é gravada sem plano (RN03).

## Requisitos especiais

- O componente de síntese lê apenas valores agregados. Nenhuma consulta de outra pessoa devolve uma resposta individual (AD06).
- Os cálculos são cobertos por testes automatizados com dados fictícios (RNF07).

## Frequência de ocorrência

Uma vez por ciclo encerrado, mais as correções.

## Questões em aberto

- A conversa de devolutiva deve ter uma etapa própria do condutor, além do registro? Ponto PV-04 da [pauta de validação](../validacao/pauta-validacao-stakeholder.md).

## Rastreabilidade

| Elemento | Referência |
| --- | --- |
| Requisitos funcionais | RF07, RF08, RF10, RF15 |
| Regras de negócio | RN03, RN05, RN07, RN08, RN15, RN16, RN17 |
| Requisitos não funcionais | RNF06, RNF07, RNF09 |
| Critérios de aceitação | CA07, CA08, CA09 |
| Processo | Etapas de síntese e devolutiva do [Feedback 360°](../modelos/processo/README.md#feedback-360) |
| Entidades | CICLO_360, SINTESE_360, RESULTADO_SINTESE, DESTAQUE, DEVOLUTIVA_360, PLANO_ACAO, ACAO |
