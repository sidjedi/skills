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

- `setup-jedi`: oferecer os workflows com as peças acima, por stack (começando por Python), e alinhar `templates/agents-core.md` e `templates/testing.md`.
- `finish-spec`, passo 3: PR só de documentação não espera nem roda suíte; dizer isso na Evidence.
- `implement`: quando há CI, não oferecer a suíte completa no local.
- Páginas em `docs/` das skills alteradas: sincronizar.
