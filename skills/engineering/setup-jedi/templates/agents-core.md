<!-- setup-jedi: core v3 -->
# <Projeto>
<uma linha de escopo>. Vocabulário: <arquivo do glossário>; termos em pt-BR, código em inglês.

## Ao implementar
Prefira o simples (KISS): sem abstração para um uso só, funções pequenas e com uma responsabilidade, pouca repetição, módulos que dependem uns dos outros só no sentido das camadas. Atente-se à complexidade: se está difícil de ler, simplifique antes de seguir. Decida e siga, sem pedir confirmação do que é reversível.

## Camadas
<bloco Camadas da stack>

## Testes
- Só no seam do spec; poucos por AC, cada um ligado a um AC.
- No ticket, só os testes do que mudou; se forem boa parte da suíte, só os novos e editados. Módulos que quase toda a suíte atravessa: `<preencher ao descobrir>`.
- Suíte completa uma vez, no CI do PR; sem CI, local no fim: `<comando com paralelismo>`.
- Mudança que não afeta build nem teste não pede suíte nem captura.
- Visual: confira pelo meio que o projeto tiver, nunca por teste: `<capturas do CI e onde sai a lista do que mudou | navegador na sessão>`.
- Não se aplica aqui: `<regra e motivo; apague a linha se todas se aplicam>`.
<!-- /setup-jedi -->
