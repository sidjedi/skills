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
- Visual: valide no browser-harness (é um teste de confirmação, feito visualmente).
- Suíte completa uma vez, no CI do PR; sem CI, local no fim: `<comando com paralelismo>`.
<!-- /setup-jedi -->
