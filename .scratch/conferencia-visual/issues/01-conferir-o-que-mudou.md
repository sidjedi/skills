# 01: Sugestão: conferência visual pelo que mudou

**Status:** done

Sugestão aplicada: ver o Registro no fim.

## O que acontece hoje

- `finish-spec` abre só as capturas dos ACs visuais. Mudança numa tela que nenhum AC cita passa sem ninguém ver.
- Nenhuma skill diz o que fazer quando a sessão não consegue abrir as imagens (sem acesso aos arquivos do CI, sem navegador).
- `implement` pede `- AC-x.y -> visual: <captura>` no registro do ticket antes de a captura existir (ela só existe com o PR aberto), e o `code-review`, que roda antes do `finish-spec`, procura essa captura.

## O que mudaria

- `finish-spec`, passos 4 e 7:
  - se o workflow do projeto publica a lista das capturas que mudaram em relação à base (comparação por pixels, sem IA), abrir também essas, mesmo sem AC visual; mudança que nenhum AC explica deixa o PR em rascunho;
  - lista vazia e nenhum AC visual: não há imagem para abrir;
  - sem conseguir abrir as imagens: PR em rascunho, "Visual não validado" e a lista do que falta. A lista de mudanças não vale como conferência.
- `implement`, passo 7: quando a captura só existe no PR, gravar `- AC-x.y -> visual: pendente (finish-spec)`.
- `check_tickets.py --stale-visual`: listar também os ACs com prova pendente, e o `finish-spec` troca a nota pelo arquivo.
- `code-review`: AC visual com prova pendente sai como PENDENTE, não como FAIL.
- Páginas em `docs/` das skills alteradas: sincronizar.

O script e o workflow vivem no projeto, e o modelo deles vem do `setup-jedi` (ver `padrao-de-testes-e-ci`). As outras skills só leem a lista.

## Para quem montar a comparação

- Capturar os dois lados com a mesma receita, com relógio e dados fixos.
- Tirar o que faz a mesma tela sair diferente a cada execução: animações, cursor piscando, desenho parcial da tela pelo navegador (exemplo, no Chromium: `--disable-partial-raster`).
- Antes de confiar na lista, rodar um pedido sem mudança de tela e conferir que ela sai vazia.

## Registro

Commits: 4707c9f, 4378e86.

- Aplicado: `finish-spec`, prova pendente no `implement`, `check_tickets.py`, `code-review` e páginas. O guia para montar a comparação está em `setup-jedi/ci.md` (commit d4b5fc0).
- Ajuste: PENDENTE também vale para ticket ainda sem registro, porque o `code-review` roda antes dele.
- Fora: modelo de script ou workflow pronto; prenderia a um provedor. O `ci.md` traz os critérios.
