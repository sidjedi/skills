# 01: Sugestão: padrão de testes e CI para todo repositório

**Status:** done

Padrão definido pelo dono em 2026-12-31 e aplicado: ver o Registro no fim.

As skills ensinam o modelo de trabalho: o que garantir, quando, quem faz e como decidir se vale para o repositório. Linguagem, ferramenta e provedor são escolhidos por quem prepara o repositório, a partir do que ele encontra. Nomes citados são exemplos, não requisitos.

## O que garantir

| Regra | Quando se aplica |
|---|---|
| No local, só os testes do que mudou, nunca a suíte completa (o teto está em `rodada-local-no-ticket`) | sempre que houver CI |
| No pedido de merge, a suíte completa, o lint e as checagens de estrutura, em ambiente limpo | o repositório está num serviço com CI. Sem CI, a suíte roda uma vez, no fim, no local |
| Mudança que não afeta build nem teste não roda suíte nem capturas | sempre. Documento que o build ou um teste lê conta como código |
| Suíte dividida em partes paralelas, uma a cada 1000 testes, arredondando para cima | o executor de testes permite dividir sem deixar teste de fora. A soma das partes é a suíte inteira |
| A suíte roda de novo na branch principal depois do merge, e a falha vira issue (uma só enquanto estiver aberta) | há merge por pedido e CI |
| As telas são capturadas no pedido de merge e comparadas com a branch principal | o projeto tem interface que o CI consegue subir com dados fixos |

Nada disso bloqueia quem não se encaixa: a regra que não se aplica fica registrada no `AGENTS.md`, com o motivo.

## Como decidir num repositório

Ao preparar, o `setup-jedi` olha o que existe (linguagem, executor de testes, provedor de CI, se há interface) e mostra, na confirmação que ele já faz, cada regra como "aplica" ou "não aplica, porque". O dono pode trocar.

## Quem faz o quê

| Peça | Quem | Quando |
|---|---|---|
| Automação de testes no CI, escrita para a stack encontrada | `setup-jedi` | ao preparar o repositório |
| Automação de capturas e comparação, se há interface | `setup-jedi` | ao preparar o repositório, ou quando a primeira tela surgir |
| Dados fixos de demonstração e lista de telas | o primeiro ticket de tela; `to-tickets` inclui isso nele | na primeira tela |
| Telas e estados novos na lista | `implement` e `implement-spec` | em cada ticket de tela |
| Regras no `AGENTS.md` e no `testing.md` | `setup-jedi` | ao preparar o repositório |
| Issues, rótulos e aprovação do dono | `setup-matt-pocock-skills` (já existe) | ao preparar o repositório |
| Conferência visual pelo mesmo agente | `finish-spec` (ver `conferencia-visual`) | ao fechar a spec |

## Critérios que a automação precisa cumprir

- **Comparação das telas:** não usa IA e não bloqueia o merge. Os dois lados são capturados com a mesma receita e os mesmos dados. A lista do que mudou pode ser lida sem baixar as imagens, e a versão anterior do que mudou fica guardada.
- **Divisão dos testes:** a quantidade é contada a cada execução, sem número fixo de partes para alguém lembrar de ajustar.
- **Lint e checagens:** rodam uma vez, não uma por parte.
- **Custo:** dizer ao dono quantos minutos de CI cada peça acrescenta, quando o provedor cobra por minuto.

## O que acontece hoje

- Nenhuma skill cria automação de CI. O `setup-jedi` só escreve no `AGENTS.md` que a suíte completa roda no CI.
- O modelo de `AGENTS.md` manda conferir o visual com uma ferramenta específica (`browser-harness`), mesmo quando o CI captura as telas.
- `implement`, na branch principal, pergunta se deve rodar a suíte completa antes do push.
- `finish-spec`, passo 3: se nenhuma execução começar, roda a suíte no local, inclusive quando ela foi pulada de propósito por não haver o que testar.

## O que mudaria

- `setup-jedi`: aplicar as tabelas acima. As notas por stack podem trazer exemplos, mas a regra fica na skill e nos templates, sem depender de stack.
- Templates do `AGENTS.md` e do `testing.md`: as regras acima, e a conferência visual "pelo meio que o projeto tiver" (capturas do CI; sem elas, navegador na sessão).
- `finish-spec`, passo 3: quando a mudança não afeta build nem teste, não esperar nem rodar suíte, e dizer isso na Evidence.
- `implement`: com CI, não oferecer a suíte completa no local.
- Páginas em `docs/` das skills alteradas: sincronizar.

## O que continua manual

Criar o repositório no serviço remoto e dar acesso ao agente, aprovar a issue, fazer o merge, escolher os dados de demonstração, começar cada trabalho e instalar as skills em ambiente de nuvem.

## Registro

Commits: d4b5fc0, 40aa002, 4378e86.

- Aplicado: `setup-jedi/ci.md`, passos do `setup-jedi`, modelos de `AGENTS.md` e `testing.md`, `finish-spec`, `implement`, `implement-spec`, `to-tickets` e páginas.
- Ajuste: o padrão vale também para stack sem notas próprias; o `setup-jedi` confere o Python 3 usado pelos scripts das skills.
- Fora: exemplos de CI nas notas por stack (opcionais); o `DESIGN.md` pede rodar cada comando antes de escrevê-lo, e nenhum foi rodado num provedor.
