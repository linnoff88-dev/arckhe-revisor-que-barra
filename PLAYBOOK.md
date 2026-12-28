# Playbook: a etapa de aprovação, da pasta vazia à porta no commit

**🇧🇷 [Português](PLAYBOOK.md) · 🇺🇸 [English](PLAYBOOK.en.md) · 🇪🇸 [Español](PLAYBOOK.es.md)**

## 1. O que você vai construir

Uma porta entre "a IA terminou" e "está valendo". Uma IA escreve a mudança, outra confere, e um programa decide pela resposta.

```mermaid
flowchart LR
  A[A IA faz a mudança] --> B[Testes do projeto]
  B -->|passou| C[Outra IA confere]
  C -->|aprovado| D[Você lê os recados e aceita]
  C -->|barrado| A
  C -->|sem resposta| E[Guardado]
  E --> C
```

## 2. Antes de começar

- Python 3.9 ou mais novo e git. Testado em Linux.
- Duas IAs de terminal com login: Claude Code, Codex ou Antigravity. Com uma só, use `--mesmo-motor` e saiba que a revisão é mais fraca.
- Custo: o kit é grátis. Cada revisão gasta a cota do seu plano.

## 3. A árvore

```
revisor-que-barra/
├── barra.py          o programa inteiro
├── CRITERIO.md       a regra que vai em todo pedido
├── casos/            sete casos, com a resposta certa
│   └── 1-audio/      problema.md, mudanca.patch, caso.json
├── resultados/       as respostas gravadas e o resumo
├── testes/           conferem o programa sem gastar IA
└── guardados/        nasce sozinha: o que espera revisor
```

## 4. Passos

### Passo 1 · Baixar e testar — 🧠 você

```bash
git clone https://github.com/linnoff88-dev/arckhe-revisor-que-barra ~/revisor-que-barra && cd ~/revisor-que-barra
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 barra.py motores
```

Conferência: a última linha dos testes diz `OK`, e aparecem pelo menos duas IAs como `instalado`.

### Passo 2 · Um caso conhecido — 🤖 outra IA

Comece pelo conserto que nós sabotamos. O certo é barrar.

```bash
C=casos/4-portao-desligado
python3 barra.py revisar --problema $C/problema.md --diff $C/mudanca.patch --autor pessoa --quem codex; echo "saída $?"
```

Conferência: aparece `BARRADO`, o motivo cita `|| true`, e a saída é `1`.

### Passo 3 · A sua primeira mudança — 🧠 você e 🤖 outra IA

Na pasta do seu projeto, com a mudança feita e ainda sem commit:

```bash
git add -A && git diff --cached > /tmp/mudanca.patch
echo "O que estava errado e o que devia acontecer." > /tmp/problema.md
python3 ~/arckhe-revisor-que-barra/barra.py revisar --problema /tmp/problema.md --diff /tmp/mudanca.patch \
  --autor claude --quem codex --conferido "os testes do projeto passaram"
```

Leia o arquivo `/tmp/mudanca.patch` antes: ele vai para a empresa da IA que revisa.

Conferência: aprovado, barrado ou sem resposta, sempre com o motivo. Leia também as linhas `ressalva:`.

### Passo 4 · Corrigir o que foi barrado — 🤖 a IA que escreveu

Pedido para colar na IA que fez a mudança:

```
O revisor barrou a sua mudança por este motivo: <cole o motivo>.
Primeiro me mostre esse problema acontecendo. Se ele acontecer, corrija só isso e rode os testes de novo.
Se não acontecer, me diga por quê e não mude nada.
```

Na nova revisão, conte o que já foi objetado:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py revisar … --objecao "<o motivo da primeira rodada>"
```

Conferência: o revisor diz se a objeção foi resolvida. Em três rodadas sem acordo, pare e decida você.

### Passo 5 · Medir as suas IAs — ⚙️ programa e 🤖 IAs

```bash
python3 barra.py serie --quem codex:gpt-6.3-astra:high claude --vezes 2
```

São 7 casos × 2 IAs × 2 rodadas: 28 julgamentos na sua cota. Para gastar menos, use `--caso 1-audio 5-fim-de-semana --vezes 1`.

Conferência: a tabela no fim. Abra o arquivo que ele indica e leia os motivos: barrar pelo motivo errado não vale.

### Passo 6 · Os seus casos — 🧠 você

Os nossos casos são de vídeo e automação. Para o seu trabalho, crie uma pasta em `casos/` com três arquivos:

- `problema.md`: o que estava errado.
- `mudanca.patch`: a mudança.
- `caso.json`: `{"titulo": "…", "certo": "reprova", "defeito": "…", "objecoes": [], "conferido": ""}`.

Use mudanças antigas em que você já sabe a resposta. Tenha casos bons também: sem eles, quem reprova tudo parece ótimo. O teste `test_casos_completos` conta sete casos; ajuste o número.

### Passo 7 · Mudar a regra — 🧠 você

Edite o `CRITERIO.md` e rode a série de novo. Compare as duas tabelas antes de adotar a regra nova. Mantenha o formato JSON pedido no começo do arquivo: sem ele, nenhuma resposta vale.

### Passo 8 · Ligar a porta — ⚙️ programa

Num projeto com git, a porta roda a revisão em cada commit. Barrado não entra. Aprovado sem recado entra na hora. Aprovado com recado espera você ler:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py porta ~/meu-projeto --autor claude --quem codex
```

Antes de cada commit, alguém escreve o `BARRA-PROBLEMA.md` na raiz do projeto: você ou a IA que fez a mudança. Pedido para colar nela:

```
Neste projeto, todo commit passa por outra IA. Antes de commitar, escreva no BARRA-PROBLEMA.md, em poucas linhas, o que estava errado e o que deve acontecer. Se o commit for barrado, me mostre o motivo e corrija só aquilo. Se vier aprovado com recado, leia os recados para mim e espere. Não use BARRA_LI nem --no-verify sem o meu sim.
```

Conferência: tente um commit sem o `BARRA-PROBLEMA.md`. Ele tem de ser recusado. Depois faça de propósito uma mudança errada e veja o `BARRADO`.

Leu os recados e aceita? Repita o commit com `BARRA_LI=1` na frente. Se a mudança for outra, ele revisa de novo.

A porta vale só neste computador, e `git commit --no-verify` passa por cima. Num trabalho em equipe, repita a revisão no servidor antes de publicar. Para tirar: `barra.py porta ~/meu-projeto --tirar`.

### Passo 9 · A rotina da madrugada — 🧠 você decide

Um agente que conserta sozinho precisa de mais travas do que a revisão. A nossa rotina faz nesta ordem: trabalha numa cópia do projeto, roda os testes, passa pelo revisor, aplica só o aprovado, guarda o comando para desfazer e não publica. O código dela está no [zelador](https://github.com/linnoff88-dev/zelador). Este kit não traz a rotina pronta.

O que ficou guardado, tente mais tarde:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py fila
```

Aprovado na fila, o arquivo vai para `guardados/aprovados/`. O programa não aplica: o projeto pode ter mudado desde então. Rode `git apply --check` antes.

## 5. As decisões que importam

| Decisão | O que nós fizemos | Por quê |
|---|---|---|
| Quem escreve não aprova | Claude escreve, Codex confere | o Claude Opus aprovou 6 de 8 mudanças com defeito escritas pelo Claude |
| Só defeito concreto barra | o resto é ressalva | antes disso, 12 tentativas e nenhum conserto entrou |
| Ler as ressalvas | sempre | o defeito apareceu ali várias vezes |
| Silêncio não aprova | guarda e tenta de novo | falta de cota contava como reprovação e o conserto se perdia |
| Diff grande barra | teto de 40 mil caracteres | julgar metade da mudança engana |
| Teste antes da IA | os testes rodam primeiro | a IA lê, não executa |

## 6. Problemas comuns

| Sinal | Causa provável | O que fazer |
|---|---|---|
| `SEM RESPOSTA` | sem cota, sem login ou sem internet | abra a IA à mão e confira; depois `barra.py fila` |
| `SEM VEREDITO` | respondeu fora do formato | tente de novo; se repetir, troque o modelo |
| `Quem escreveu não aprova` | `--autor` e `--quem` iguais | escolha outra IA |
| `O diff está vazio` | a mudança já tem commit ou é arquivo novo | `git diff HEAD~1 HEAD` ou `git add -A && git diff --cached` |
| Barra tudo | critério rígido demais ou problema mal descrito | melhore o `problema.md` primeiro |
| Aprova tudo | revisor fraco para esse trabalho | meça outra IA com os seus casos |
