# Especificação suplementar

## 1. Objetivo

Orientar a verificação dos requisitos de qualidade da [lista geral](lista-geral.md#2-requisitos-não-funcionais). Os critérios se aplicam à aplicação web descrita na [visão](../visao.md) e à [especificação de requisitos](especificacao-requisitos.md).

## 2. Verificação dos requisitos de qualidade

| ID | Característica | O que verificar |
| --- | --- | --- |
| RNF01 | Adequação funcional | Executar os cenários de feedback informal, formal e 360° com as condições de autorização, coleta incompleta e acompanhamento definidas nos [critérios de aceitação](especificacao-requisitos.md#36-critérios-de-aceitação). |
| RNF02 | Eficiência de desempenho | Medir o percentil 95 por operação de gravação de feedback, envio de resposta e consulta ao histórico. A meta proposta é até 2 segundos com 20 usuários simultâneos e 1.000 registros no histórico em homologação. |
| RNF03 | Compatibilidade | Usar Chrome e Firefox nas versões estáveis adotadas em homologação. Executar os fluxos nos dois navegadores e confirmar que um registro criado em um é consultado no outro com as mesmas permissões. |
| RNF04 | Capacidade de interação | Usar teclado para percorrer os fluxos principais. Conferir foco visível, rótulos de campos e mensagens de erro que indiquem o que corrigir e preservem o restante do formulário. |
| RNF05 | Confiabilidade | Simular falha e repetição no envio. Conferir preservação do último estado confirmado, ausência de duplicatas e de publicações parciais. Demonstrar a recuperação a partir de uma cópia de segurança. |
| RNF06 | Segurança da informação | Testar a autorização no servidor em cada operação, inclusive por link direto. Conferir separação entre organizações, relação de gestão, permissões de criação pela hierarquia e sigilo do 360°. A auditoria registra operações administrativas sem expor respostas ou autores. |
| RNF07 | Manutenibilidade | Executar testes automatizados com dados fictícios para autorização, transições do ciclo, agregação, limites de privacidade e encerramento de ações. |
| RNF08 | Flexibilidade | Alterar perguntas padrão por cargo e critérios, escala e prazo de um novo ciclo na aplicação. Confirmar que preparações e ciclos anteriores preservam as versões usadas. |
| RNF09 | Segurança operacional | Tentar compartilhar a síntese sem revisão ou sem cumprir as regras de privacidade. O sistema deve manter a síntese restrita e informar o motivo ao responsável. |

A classificação segue as nove características de qualidade do produto da [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html).

## 3. Privacidade e integridade dos registros

O responsável consulta os feedbacks diretos da própria organização. Os colaboradores, gestores ou não, consultam os registros diretos em que participaram. O gestor também consulta os feedbacks diretos recebidos pelos liderados diretos atuais, inclusive os anteriores ao vínculo, mas não os de liderados indiretos. O prazo de retenção é definido pelo responsável, e registros vencidos são anonimizados (RF19, RN21). A autorização também se aplica a evidências, ações e complementos associados. No 360°, cada autor tem acesso à própria resposta, e os demais consultam apenas a síntese agregada que lhes foi autorizada. A mesma proteção se aplica a novas versões da síntese.

Correções preservam o registro original com data e autoria. O [levantamento documental](../levantamento/pesquisa-documental.md) reúne questões de privacidade e retenção que devem ser avaliadas para a implantação. A lista geral define a política funcional da versão atual.

