<!-- setup-jedi: testing v3 -->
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

## CI
- No PR: suíte completa, lint e checagens de estrutura em ambiente limpo. Lint e checagens rodam uma vez.
- A suíte é dividida em partes paralelas, contadas pelo CI a cada execução.
- Depois do merge a suíte roda de novo na branch principal; a falha abre uma issue (`needs-triage`), uma só enquanto estiver aberta. Ninguém espera por essa execução.
- Telas: capturadas no PR e comparadas com a branch principal, sem bloquear o merge. Lista do que mudou: `<onde sai>`. Dados de demonstração e lista de telas: `<onde ficam>`; tela ou estado novo entra na lista no mesmo ticket.
<!-- /setup-jedi -->
