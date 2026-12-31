# 01: Sugestão: limitar a rodada de testes dentro do ticket

**Status:** needs-triage

Sugestão para o dono avaliar. Nenhuma skill foi alterada.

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
