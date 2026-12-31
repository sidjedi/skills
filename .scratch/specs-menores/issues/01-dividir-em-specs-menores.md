# 01: Sugestão: dividir trabalho grande em specs menores

**Status:** done

Sugestão aplicada: ver o Registro no fim.

## O que acontece hoje

Uma feature inteira vira uma spec só. O `implement-spec` junta tudo numa branch de integração e o `finish-spec` abre o PR no fim. Em trabalho grande, o resultado é um PR de milhares de linhas, difícil de revisar, de localizar um erro e de desfazer.

O esperado: cada PR pequeno o bastante para revisar, sem repetir a suíte a cada ticket.

## Por quê

- Guia de revisão do Google: 100 linhas costuma ser razoável e 1.000 costuma ser demais. https://google.github.io/eng-practices/review/developer/small-cls.html
- DORA: lotes que se concluem em horas a poucos dias, integrados ao menos uma vez por dia. https://dora.dev/capabilities/working-in-small-batches/

## Opção A: várias specs, uma por fatia

| Prós | Contras |
|---|---|
| Cada PR fecha um contrato inteiro | Mais specs para escrever e aprovar |
| `implement-spec` e `finish-spec` ficam como estão | Decisões comuns precisam de um lugar (roadmap ou ADR) |
| Já há base: `to-roadmap` e a regra "uma etapa, uma spec" | Risco de cortar por camada (a regra vertical evita) |
| A suíte completa continua rodando uma vez por spec | Uma execução de CI a mais por fatia |

## Opção B: etapas dentro da spec, com PR ao fim de cada uma

| Prós | Contras |
|---|---|
| Um documento só, com todo o contexto | `implement-spec` precisa saber parar na etapa e recomeçar a branch da `main` |
| Decisões ficam juntas | `finish-spec` hoje fecha a spec inteira (checagens, roadmap, fechamento da issue); teria de fechar parte |
| Menos arquivos | A spec fica "pela metade" no tracker e envelhece enquanto as próximas etapas esperam |

## Recomendação: opção A

É a menor mudança e reaproveita o que o framework já tem.

## O que mudaria

- `to-spec`: antes de escrever, ver se o pedido tem mais de uma fatia que pode ir para produção sozinha. Se tiver, propor a divisão, gravar as etapas em `docs/roadmap.md` (modelo do `to-roadmap`) e escrever só a spec da primeira.
- `to-tickets`: a skill já sugere 3 a 6 tickets por spec. Se o corte passar de 6, parar e propor dividir a spec.
- `docs/engineering/to-spec.md`, `docs/engineering/to-tickets.md` e `ask-matt`: alinhar com o novo comportamento.
- `implement-spec`, `finish-spec` e `to-roadmap`: sem mudança.

## Critério de uma fatia

1. **Funciona sozinha:** o usuário consegue usar ou ver algo, atravessando dados, lógica e tela.
2. **Pode ir para produção:** quando a `main` é publicada, nada fica meio ligado (o que está incompleto nasce desligado), a migração convive com o que está no ar e a suíte passa.
3. **Depende só do que veio antes:** cada fatia diz de quais depende e nenhuma espera uma posterior para funcionar.
4. **Sinal de que está grande:** mais de 6 tickets, ou diff esperado acima de umas 1.000 linhas.

## Registro

Commit: c1f3d8a (opção A).

- Aplicado: divisão proposta no `to-spec`, teto de 6 tickets no `to-tickets`, critério de fatia, páginas do `to-spec`, `to-tickets` e `ask-matt`.
- Ajuste: a refatoração ampla (expandir e contrair) não conta no teto; a tela do critério 1 vale como "o que o usuário toca", para projeto sem interface.
- Fora: os links de referência não foram para a skill, que ensina o conceito; continuam aqui.
