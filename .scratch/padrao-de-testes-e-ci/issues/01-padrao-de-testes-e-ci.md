# 01: Sugestão: padrão de testes e CI para todo repositório

**Status:** needs-triage

Padrão definido pelo dono em 2026-12-31. Nenhuma skill foi alterada.

## O padrão

- **No local:** só os testes do que mudou, nunca a suíte completa. O teto dessa rodada está em `rodada-local-no-ticket`.
- **No PR:** a suíte completa e o lint, no GitHub Actions. Sem CI, a suíte roda uma vez, no fim, no local.
- **PR só de documentação:** sem suíte e sem capturas (filtro de caminhos no workflow).
- **Jobs conforme a quantidade:** um job a cada 1000 testes, arredondando para cima. Em Python basta um hook no `conftest.py` que lê a parte pela variável de ambiente, sem dependência nova.
- **Depois do merge:** a suíte roda de novo na branch principal, e a falha abre uma issue (ou comenta na que já está aberta).
- **Projeto com tela:** o workflow captura as telas e compara com a branch principal. A conferência está em `conferencia-visual`.

## O que acontece hoje

- Nenhuma skill cria workflows de CI. O `setup-jedi` só escreve no `AGENTS.md` que a suíte completa roda no CI do PR.
- `implement`, na branch principal, pergunta se deve rodar a suíte completa antes do push.
- `finish-spec`, passo 3: se nenhuma execução começar, roda a suíte no local. Num PR só de documentação, com o filtro acima, isso roda a suíte à toa.

## O que mudaria

- `setup-jedi`: criar as peças abaixo a partir de modelos, por stack (começando por Python).
- `finish-spec`, passo 3: PR só de documentação não espera nem roda suíte; dizer isso na Evidence.
- `implement`: quando há CI, não oferecer a suíte completa no local.
- Páginas em `docs/` das skills alteradas: sincronizar.

## Num repositório novo: quem cria o quê

Sem este trecho, o repositório novo não nasce completo: nada cria workflows, e o `templates/agents-core.md` ainda manda conferir o visual pelo `browser-harness`.

| Peça | Quem cria | Quando |
|---|---|---|
| Workflow de testes (PR e branch principal) e a divisão em jobs | `setup-jedi`, por modelo da stack | ao preparar o repositório |
| Workflow de capturas, script de captura e script de comparação | `setup-jedi`, por modelo, só em projeto com tela | ao preparar o repositório |
| Demo com relógio e dados fixos, e a lista de telas | o primeiro ticket de tela; `to-tickets` inclui isso nele | na primeira tela |
| Telas e estados novos no demo e na lista | `implement` e `implement-spec` | em cada ticket de tela |
| `AGENTS.md` e `docs/agents/testing.md` | `setup-jedi`, pelos templates atualizados | ao preparar o repositório |
| Issues, rótulos e aprovação do dono | `setup-matt-pocock-skills`, tracker híbrido (já existe) | ao preparar o repositório |
| Conferência visual pelo mesmo agente | `finish-spec`, com o PR em rascunho | ao fechar a spec |

## O que os modelos precisam ter

**Workflow de testes**
- Roda no PR para a branch principal e no push nela, ignorando caminhos só de documentação.
- Um job curto conta os testes e monta a matriz (um a cada 1000). Em Python, o hook no `conftest.py` lê `i/n` e fica com um teste a cada `n`. Em outras stacks, usar a divisão do próprio executor de testes.
- Lint e camadas em um job só.
- Falha no push da branch principal abre a issue com `needs-triage`, ou comenta na aberta (permissão de escrita em issues).

**Workflow de capturas**
- Roda só no PR e não bloqueia o merge.
- Tira as capturas da branch principal e as do PR no mesmo job, com o roteiro do PR.
- Compara pixel a pixel, sem IA, e publica a lista no artefato, no resumo e numa anotação da execução (que se lê pela API, sem baixar nada).
- Guarda no artefato a versão anterior do que mudou.

**Templates**
- `agents-core.md`: no local, só os testes do que mudou; visual pelas capturas do PR, abrindo as dos ACs visuais e as da lista; tela nova entra no demo; sem conseguir abrir, PR em rascunho.
- `testing.md` e `DESIGN.md`: trocar o `browser-harness` pelas capturas do PR quando há CI. Ele fica para projeto sem CI.

## O que continua manual

- Criar o repositório no GitHub e dar acesso ao Claude (o `setup-jedi` não cria remoto).
- Aprovar a issue e fazer o merge.
- Escolher os dados do demo.
- Começar o trabalho a partir da aprovação: nenhuma automação está nesta sugestão.
- Instalar as skills em ambiente de nuvem, quando for usado.
