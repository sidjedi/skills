<!-- setup-jedi: testing v2 -->
# Testes

Um modelo por camada; use o menor que prova o AC.

| Camada | Modelo |
|---|---|
| Regra de negócio (services) | Unitário com stub; sem IO. |
| Rota + banco | Contrato HTTP e restrições do banco (índice único etc.) por integração. |
| Repositório | Sem suíte própria; é coberto pela integração. |
| Tela | Status, permissão e dados exibidos: teste de rota. Aparência, texto, CSS e marcação: só visual. |

Antes de criar um teste, estenda um existente. Um teste por comportamento, conferindo tudo o que ele produz (vale sobre a regra de uma asserção por teste). Preparo caro é feito uma vez por execução, não por teste.

Comando da suíte: `<comando com paralelismo>`. Armadilhas da stack: `<preencher ao descobrir>`.
<!-- /setup-jedi -->
