# Evidências de validação

Capturas usadas no relatório e nos testes. Os testes automatizados ficam em `src/tests/PlanningTest.java` (instruções no README principal).

## Caso de referência e testes adicionais

| Cenário | Entrada | Esperado | Obtido | Evidência |
|---|---|---|---|---|
| Caso de referência | Ana, Bruno e Carla; 4 despesas da proposta | Total R$ 210,00; Ana e Carla excedem R$ 5,00; Bruno no limite | Conforme (`referenceCase`) | [01](01-caso-referencia.png) |
| Testes automatizados | `java -ea -cp bin tests.PlanningTest` | "Todos os testes passaram." | Conforme | [02](02-testes-automatizados.jpg) |
| Centavos no rateio | Fixa de R$ 100,00 para os códigos 1, 2 e 3 | R$ 33,34, 33,33 e 33,33 | Conforme (`centDistribution`) | [03](03-centavos-rateio.png) |
| Entrada inválida | Valor negativo, despesa sem participantes, campo vazio | Mensagem, sem alterar os dados | Conforme (`validationDoesNotChangeState`) | [04](04-entrada-invalida.png) |
| Alteração de orçamento | Orçamento de Ana para R$ 80,00 | Custo R$ 75,00, dentro do limite | Conforme (`expenseDeletionAndBudgetUpdate`) | [05](05-alteracao-orcamento.png) |
| Exclusão de despesa | Excluir a atividade recreativa | R$ 60,00 por pessoa; total R$ 180,00 | Conforme (`expenseDeletionAndBudgetUpdate`) | [06](06-exclusao-despesa.png) |
| Salvar e reiniciar | Salvar, fechar e abrir | Dados e vínculos recuperados, sem duplicar | Conforme (`persistenceRoundTrip`) | [07](07-salvar.png), [08](08-reabrir.png) |
| Problema no arquivo | Arquivo inválido ou ausente | Mensagem; planejamento em uso preservado | Conforme (`failedLoadPreservesPlanning`, `missingFilePreservesPlanning`) | [09](09-arquivo-invalido.png) |

## Cenário da equipe e simulador (objetivo extra)

Confraternização de fim de semestre com os seis integrantes (valores fictícios). Os dados estão em [`../exemplo-cenario-equipe.dat`](../exemplo-cenario-equipe.dat).

| Pessoa | Van | Almoço | Buggy | Bebidas | Total | Orçamento | Situação |
|---|---|---|---|---|---|---|---|
| Ana Karla | 50,00 | 35,00 | 33,34 | 0,00 | 118,34 | 120,00 | Dentro do limite |
| Anderson | 50,00 | 35,00 | 0,00 | 20,00 | 105,00 | 110,00 | Dentro do limite |
| Arley | 50,00 | 35,00 | 33,33 | 0,00 | 118,33 | 110,00 | Excede R$ 8,33 |
| Davi | 50,00 | 35,00 | 33,33 | 0,00 | 118,33 | 100,00 | Excede R$ 18,33 |
| Fernanda | 50,00 | 35,00 | 0,00 | 20,00 | 105,00 | 105,00 | Dentro do limite |
| Mateus | 50,00 | 35,00 | 0,00 | 0,00 | 85,00 | 90,00 | Dentro do limite |

Custo total: R$ 650,00. Capturas: [participantes](10-cenario-equipe-participantes.png), [despesas](11-cenario-equipe-despesas.png), [resumo](12-cenario-equipe-resumo.png).

Simulador (van e almoço essenciais; buggy prioridade 3; bebidas prioridade 1): retira o buggy e mantém as bebidas, com prioridade total 1. Antes: R$ 650,00 com dois participantes acima do orçamento. Depois: R$ 550,00, todos dentro do orçamento. Captura: [simulador](13-cenario-equipe-simulador.png). Teste automatizado: `teamScenario`.

Casos do simulador no caso de referência (teste `simulatorCases`): retira a sobremesa e mantém a atividade (Ana e Carla R$ 65,00, Bruno R$ 50,00, total R$ 180,00); com o orçamento de Ana em R$ 40,00 não há solução, pois suas essenciais custam R$ 50,00.
