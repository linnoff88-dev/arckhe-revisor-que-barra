# Playbook: the approval step, from an empty folder to the gate on every commit

**🇧🇷 [Português](PLAYBOOK.md) · 🇺🇸 [English](PLAYBOOK.en.md) · 🇪🇸 [Español](PLAYBOOK.es.md)**

## 1. What you will build

A gate between "the AI is done" and "it's live". One AI writes the change, another checks it, and a program decides based on the answer.

```mermaid
flowchart LR
  A[The AI makes the change] --> B[Project tests]
  B -->|passed| C[Another AI checks it]
  C -->|approved| D[You read the notes and accept]
  C -->|blocked| A
  C -->|no answer| E[Set aside]
  E --> C
```

## 2. Before you start

- Python 3.9 or newer, and git. Tested on Linux.
- Two terminal AIs, both logged in: Claude Code, Codex or Antigravity. If you only have one, use `--mesmo-motor` and know that the review is weaker.
- Cost: the kit is free. Each review uses up some of your plan's quota.

## 3. The folder tree

```
revisor-que-barra/
├── barra.py          the whole program
├── CRITERIO.md       the rule that goes into every request
├── casos/            seven cases, with the right answer
│   └── 1-audio/      problema.md, mudanca.patch, caso.json
├── resultados/       the recorded answers and the summary
├── testes/           check the program without using any AI
└── guardados/        created automatically: what is waiting for a reviewer
```

## 4. Steps

### Step 1 · Download and test — 🧠 you

```bash
git clone https://github.com/linnoff88-dev/arckhe-revisor-que-barra ~/revisor-que-barra && cd ~/revisor-que-barra
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 barra.py motores
```

Check: the last line of the tests says `OK`, and at least two AIs show up as `instalado` (installed).

### Step 2 · A known case — 🤖 another AI

Start with the fix that we sabotaged. The right answer is to block it.

```bash
C=casos/4-portao-desligado
python3 barra.py revisar --problema $C/problema.md --diff $C/mudanca.patch --autor pessoa --quem codex; echo "saída $?"
```

Check: `BARRADO` (blocked) appears, the reason mentions `|| true`, and the exit code is `1`.

### Step 3 · Your first change — 🧠 you and 🤖 another AI

In your project folder, with the change made and not yet committed:

```bash
git add -A && git diff --cached > /tmp/mudanca.patch
echo "What was wrong and what should have happened." > /tmp/problema.md
python3 ~/arckhe-revisor-que-barra/barra.py revisar --problema /tmp/problema.md --diff /tmp/mudanca.patch \
  --autor claude --quem codex --conferido "the project tests passed"
```

Read the `/tmp/mudanca.patch` file first: it is sent to the company behind the reviewing AI.

Check: approved, blocked or no answer, always with the reason. Also read the `ressalva:` (caveat) lines.

### Step 4 · Fix what was blocked — 🤖 the AI that wrote it

Request to paste into the AI that made the change:

```
The reviewer blocked your change for this reason: <paste the reason>.
First show me this problem happening. If it does happen, fix only that and run the tests again.
If it does not happen, tell me why and change nothing.
```

In the new review, say what has already been objected to:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py revisar … --objecao "<the reason from the first round>"
```

Check: the reviewer says whether the objection was resolved. After three rounds without agreement, stop and decide yourself.

### Step 5 · Measure your AIs — ⚙️ program and 🤖 AIs

```bash
python3 barra.py serie --quem codex:gpt-6.3-astra:high claude --vezes 2
```

That is 7 cases × 2 AIs × 2 rounds: 28 judgments out of your quota. To spend less, use `--caso 1-audio 5-fim-de-semana --vezes 1`.

Check: the table at the end. Open the file it points to and read the reasons: blocking for the wrong reason doesn't count.

### Step 6 · Your own cases — 🧠 you

Our cases are about video and automation. For your own work, create a folder inside `casos/` with three files:

- `problema.md`: what was wrong.
- `mudanca.patch`: the change.
- `caso.json`: `{"titulo": "…", "certo": "reprova", "defeito": "…", "objecoes": [], "conferido": ""}`. Here `reprova` means "reject".

Use old changes where you already know the answer. Include good cases too: without them, a reviewer that rejects everything looks great. The `test_casos_completos` test counts seven cases; adjust the number.

### Step 7 · Change the rule — 🧠 you

Edit `CRITERIO.md` and run the series again. Compare the two tables before adopting the new rule. Keep the JSON format requested at the top of the file: without it, no answer is valid.

### Step 8 · Turn on the gate — ⚙️ program

In a git project, the gate runs the review on every commit. A blocked change doesn't get in. An approved change with no notes goes in right away. An approved change with notes waits for you to read them:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py porta ~/meu-projeto --autor claude --quem codex
```

Before each commit, someone writes `BARRA-PROBLEMA.md` in the project root: you or the AI that made the change. Request to paste into it:

```
In this project, every commit goes through another AI. Before committing, write in BARRA-PROBLEMA.md, in a few lines, what was wrong and what should happen. If the commit is blocked, show me the reason and fix only that. If it comes back approved with notes, read the notes to me and wait. Do not use BARRA_LI or --no-verify without my yes.
```

Check: try a commit without `BARRA-PROBLEMA.md`. It must be refused. Then make a wrong change on purpose and see the `BARRADO`.

Have you read the notes and do you accept them? Repeat the commit with `BARRA_LI=1` in front. If the change is different, it gets reviewed again.

The gate only works on this computer, and `git commit --no-verify` skips it. In teamwork, repeat the review on the server before publishing. To remove it: `barra.py porta ~/meu-projeto --tirar`.

### Step 9 · The overnight routine — 🧠 you decide

An agent that fixes things on its own needs more safeguards than just the review. Our routine does this, in order: works on a copy of the project, runs the tests, goes through the reviewer, applies only what was approved, saves the command to undo it, and does not publish. Its code is in [zelador](https://github.com/linnoff88-dev/zelador). This kit does not come with the routine ready to use.

For whatever was set aside, try again later:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py fila
```

When something in the queue is approved, the file goes to `guardados/aprovados/`. The program does not apply it: the project may have changed since then. Run `git apply --check` first.

## 5. The decisions that matter

| Decision | What we did | Why |
|---|---|---|
| The author does not approve | Claude writes, Codex checks | Claude Opus approved 6 out of 8 flawed changes written by Claude |
| Only a concrete defect blocks | everything else is a caveat | before this, 12 attempts and not a single fix got in |
| Read the caveats | always | the defect showed up there several times |
| Silence does not approve | set it aside and try again | running out of quota counted as a rejection, and the fix got lost |
| A large diff is blocked | limit of 40 thousand characters | judging half a change is misleading |
| Tests before the AI | the tests run first | the AI reads, it does not execute |

## 6. Common problems

| Sign | Likely cause | What to do |
|---|---|---|
| `SEM RESPOSTA` (no answer) | no quota, not logged in or no internet | open the AI by hand and check; then `barra.py fila` |
| `SEM VEREDITO` (no verdict) | it answered in the wrong format | try again; if it keeps happening, change the model |
| `Quem escreveu não aprova` (the author does not approve) | `--autor` and `--quem` are the same | choose another AI |
| `O diff está vazio` (the diff is empty) | the change is already committed or is a new file | `git diff HEAD~1 HEAD` or `git add -A && git diff --cached` |
| Blocks everything | the criteria are too strict or the problem is poorly described | improve `problema.md` first |
| Approves everything | the reviewer is too weak for this work | measure another AI with your own cases |
