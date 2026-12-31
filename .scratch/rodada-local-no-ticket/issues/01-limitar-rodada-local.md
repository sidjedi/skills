# 01: Sugestão: limitar a rodada de testes dentro do ticket

**Status:** done

Sugestão aplicada: ver o Registro no fim.

## O que acontece hoje

- `implement` proíbe rodar a suíte completa por conta própria e manda rodar, no fim do ticket, os testes novos, os editados e os dos módulos alterados. A lista não tem teto: num módulo que muitos testes atravessam (banco, base das telas, regra central), "os testes dos módulos alterados" vira quase a suíte inteira. A única exceção escrita é para template ou helper compartilhado.
- `implement` só pede o modo paralelo para a suíte completa, não para rodadas parciais.
- `implement` não diz o que rodar depois de corrigir o que o `code-review` apontou. O `implement-spec` diz (só os testes do que o conserto mudou).
- `implement` não diz para esperar os testes em primeiro plano. O `implement-spec` diz.
- `tdd` e `code-review` não têm regra sobre quais testes rodar.

## O que mudaria

`implement`, passo 4:

- O teto é pelo efeito, não pelo nome: se a lista passar de cerca de um quarto dos arquivos de teste (ou de poucos minutos), não rodar. Ficam os testes novos e editados, e o resto é da suíte do `finish-spec`.
- Rodada parcial também no modo paralelo do projeto, quando houver.
- Esperar em primeiro plano, com tempo limite folgado.

`implement`, passo 5: depois das correções da revisão, rodar só os testes do que o conserto mudou.

`implement-spec`, passo 4: o mesmo teto para o implementador de cada lane.

`docs/engineering/implement.md` e `implement-spec.md`: sincronizar.

## Fora daqui

- Quais módulos quase todos os testes atravessam é informação do projeto: fica no `AGENTS.md` dele.
- O contexto estourar no meio de um ticket grande é outro problema (o portão de contexto só atua entre tickets) e tem a ver com o tamanho do corte, assunto da sugestão de specs menores.

## Registro

Commit: 00031a7.

- Aplicado: teto, modo paralelo, espera em primeiro plano e rodada depois da revisão no `implement` e no `implement-spec`; páginas.
- Ajuste: o ticket de integração do `to-tickets` segue o mesmo teto; o modelo de `AGENTS.md` guarda os módulos que quase toda a suíte atravessa.
- Fora: `tdd` e `code-review` sem regra nova, como a sugestão propõe. Estouro de contexto dentro de um ticket grande segue em aberto.
