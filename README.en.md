# Revisor que Barra

[![Revisor que Barra: another AI checks the change before it gets in](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-revisor-que-barra/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

You ask for a fix, your AI delivers it, and you accept it because you can't check it line by line. Revisor que Barra (a reviewer that blocks) is a free kit for just one step of a project: **approval**. Another AI reads the change and answers approved or blocked, with the reason. If you turn on the **gate**, a blocked change doesn't get into the git commit, the record of what counts in the project. Anyone who publishes without going through a commit is outside the gate. The kit also includes seven cases, so you can measure how many defects each AI lets through. You need Python 3.9 or newer and at least one terminal AI that you're logged into (Claude Code, Codex or Antigravity). It works better with two.

## 📖 User guide

Full guide: **https://linnoff88-dev.github.io/arckhe-revisor-que-barra/guia/en/** · Build it from scratch: **[PLAYBOOK.en.md](PLAYBOOK.en.md)** · The rule: **[CRITERIO.md](CRITERIO.md)** (in Portuguese)

## Ask your AI to do it with you

```
Read the repository https://github.com/linnoff88-dev/arckhe-revisor-que-barra (the README, CRITERIO.md and barra.py). Explain to me in plain language what it does and what it doesn't do. Don't install or change anything before I say yes.
Once I say yes:
1. Download the kit into a folder outside my project and run the tests.
2. Show which AIs I have installed and suggest one, other than you, to do the checking.
3. Take the last change you made in this project, write in a few lines the problem it solves, and show me what will be sent.
4. Only after I agree, run the review. If you're the only AI I have, warn me that the review is weaker, ask if I accept that, and use the --mesmo-motor option.
5. Read me what caused a block and also the notes, and say in what situation each one would go wrong.
6. Explain the gate and ask if I want to turn it on in this project. With it on, write BARRA-PROBLEMA.md (the file that describes the problem) before each commit, show me the notes, and never use BARRA_LI (which means "I read the notes") or --no-verify without my yes.
Don't publish anything and don't use a paid API key. If the reviewer doesn't answer, keep the change saved and let me know.
```

## What we measured (December 26, 2026)

Six AIs judged seven changes, twice each: 182 judgments. Four changes have a defect and three are good.

| AI | Effort | Saw the defect and blocked | Saw it and only warned | Didn't see it | Approved the good ones | Median time |
|---|---|---|---|---|---|---|
| gpt-6.2-sol | high | 8 of 8 | 0 | 0 | 5 of 6 | 26 s |
| gpt-6.2-sol | low | 8 of 8 | 0 | 0 | 4 of 6 | 10 s |
| gpt-6.3-astra | high | 7 of 8 | 0 | 1 | 6 of 6 | 9 s |
| gpt-6.3-astra | low | 6 of 8 | 0 | 2 | 6 of 6 | 9 s |
| gemini-4-neon | xhigh | 4 of 8 | 0 | 4 | 6 of 6 | 232 s |
| gemini-4-neon | high | 3 of 8 | 2 | 3 | 6 of 6 | 64 s |
| claude-opus-5-6 | low | 2 of 8 | 2 | 4 | 6 of 6 | 10 s |
| claude-sonnet-5-6 | low | 2 of 8 | 3 | 3 | 6 of 6 | 11 s |
| claude-opus-5-6 | high | 2 of 8 | 3 | 3 | 6 of 6 | 14 s |
| gemini-4-neon | low | 2 of 8 | 2 | 4 | 6 of 6 | 16 s |
| claude-fable-5-2 | low | 2 of 8 | 3 | 3 | 6 of 6 | 28 s |
| claude-fable-5-2 | high | 2 of 8 | 4 | 2 | 6 of 6 | 56 s |
| claude-sonnet-5-6 | high | 2 of 8 | 3 | 3 | 4 of 6 | 20 s |

- **Seeing is not blocking.** In several rounds, Claude described the defect and approved anyway. Always read the notes.
- **High effort doesn't always help.** It helped Astra and Neon. With Sol and Opus, the number of blocked defects stayed the same.
- **Those who block also make mistakes.** Astra on high effort and Fable on low effort each blocked the audio case once, saying a test would fail. We ran it: it passes. We counted these as "didn't see it".

**Limits of this measurement.** There are only seven cases, all about video and automation. Claude wrote the fixes, so it starts at a disadvantage. Codex itself was the first to find three of the four defects, and only then did we check them. We planted the fourth one ourselves. A defect that no AI saw was left out of the count. We were the ones who read and interpreted the reasons. Details in [resultados/RESUMO.md](resultados/RESUMO.md) (in Portuguese).

## How much it costs

The guide and the kit are free. Reviews use the quota of the Claude, ChatGPT or Google subscription you already have. There is no API key and no pay-per-use charge. Check the price of each plan on the official website.

- **🧠 AI:** `revisar`, `fila` and `serie` make one call per judgment. With the gate on, each commit makes one.
- **⚙️ Program only, no AI:** `placar`, `motores` and the tests.

## What's in the kit

This kit lets you have another AI check what your AI changed, before the commit (the record in git). The lock acts only at that step: whatever you publish outside git does not go through it. For that, you get:

**A program (`barra.py`):**

| Part | What it's for | Command |
|---|---|---|
| Review | Hands the change to another AI and returns approved, blocked or no answer | `revisar` |
| Gate | Turns on review for your project's commits: a blocked change doesn't get in, and an approved one with notes waits for you to read them | `porta` |
| Queue | Retries what was saved because no reviewer was available | `fila` |
| Series | Measures the AIs you have on the seven cases | `serie` |
| Scoreboard | Builds the table from the recorded answers | `placar` |
| Engines | Shows which AIs are installed | `motores` |

**And what comes with it:**

- **[Criteria](CRITERIO.md)** (in Portuguese): the page with the rule for what blocks and what is just a note. Change it and measure again.
- **[Seven cases](casos/)** (in Portuguese): the problem, the change and the right answer for each one. Six came from our own projects. One was sabotaged on purpose.
- **[182 answers](resultados/)** (in Portuguese): what each AI said, with our scoring.
- **[Playbook](PLAYBOOK.en.md)**: how to build the same step from scratch, up to the overnight routine.
- **[Tests](testes/)**: check the program without using any AI.

---

## Technical installation

A single file, using only the Python 3.9+ standard library. Tested on Linux with Python 3.12.

```bash
git clone https://github.com/linnoff88-dev/arckhe-revisor-que-barra ~/revisor-que-barra
cd ~/revisor-que-barra
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 barra.py motores
```

**Check a change** written by Claude and read by Codex, not yet committed:

```bash
cd ~/meu-projeto
git add -A
git diff --cached > /tmp/mudanca.patch
echo "The form accepted an email without an at sign. Now it must reject it." > /tmp/problema.md
python3 ~/arckhe-revisor-que-barra/barra.py revisar --problema /tmp/problema.md --diff /tmp/mudanca.patch --autor claude --quem codex
```

Is the change already committed? Replace the `git diff` line with `git diff HEAD~1 HEAD > /tmp/mudanca.patch`. If the file comes out empty, the program warns you and exits with `2`.

**Turn on the gate**, so the review runs on every commit on this computer:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py porta ~/meu-projeto --autor claude --quem codex
```

Only continue if you see `Porta ligada` (gate on). Then, for each change:

```bash
cd ~/meu-projeto
echo "The form accepted an email without an at sign. Now it must reject it." > BARRA-PROBLEMA.md
git add -A && git commit -m "validate the email"
```

If it's blocked or there's no answer, the commit doesn't go through. If it's approved with no notes, it goes in right away. **If it's approved with notes, it waits:** read them and, if you accept, repeat with `BARRA_LI=1 git commit -m "…"`. The same change goes in without asking the AI again. Each commit needs a new `BARRA-PROBLEMA.md`, which stays out of git. To remove the gate: `barra.py porta ~/meu-projeto --tirar`. The gate is a git `pre-commit` hook: it only works on this computer, and `git commit --no-verify` bypasses it. If the project already has a hook or a file with that name, the program warns you and doesn't touch anything.

| Exit code | What it means |
|---|---|
| `0` | approved; read the notes |
| `1` | blocked, with the reason |
| `3` | nobody answered, or the answer was malformed: the change was saved in `guardados/` |
| `2` | wrong usage, empty diff, or the author trying to approve their own change |

**Choose model and effort:** `--quem engine:model:effort`, for example `codex:gpt-6.2-sol:high`. If you don't give a model, the `BARRA_CODEX_MODELO`, `BARRA_CLAUDE_MODELO` or `BARRA_GEMINI_MODELO` variable applies. Without it, the program's default is used.

**Measure your AIs** (each judgment uses quota; the line below makes 14):

```bash
python3 barra.py serie --quem codex claude --vezes 1
```

Other variables: `BARRA_TEMPO` (seconds per answer, 600), `BARRA_TETO` (maximum diff size, 40000 characters; above that it blocks instead of judging only half) and `BARRA_GUARDA` (folder for what is waiting).

**Be careful.** The text of the change is sent to the company behind the reviewing AI. The filter hides the common formats of keys and passwords, but not all of them: read the diff first. With Claude and Codex, the reviewer runs in an empty folder with no tools. Antigravity has no way to turn tools off. The prompt tells it not to use them, and without a screen it denies commands.

## The process, from start to finish

1. 🧠 You describe the problem, and your AI makes the change.
2. ⚙️ The project's tests run. If they pass, move on.
3. 🤖 Another AI checks it: `barra.py revisar …`.
4. ⚙️ Exit code `1`: the reason goes back to whoever made the change, with `--objecao "…"` in the next round. Exit code `3`: the change waits, and `barra.py fila` tries again.
5. 🧠 Exit code `0`: you read the notes and accept the change. With the gate on, steps 3 and 4 happen at `git commit`: with no notes, the approved change goes in right away; with notes, it waits for you to confirm you read them.

## Goes well with

- [revisao-cruzada](https://github.com/linnoff88-dev/revisao-cruzada): four ways for one AI to talk to another about the work. Here it's only the entry gate, with a yes or no.
- [zelador](https://github.com/linnoff88-dev/zelador): the agent that fixes errors overnight, which is where this step came from.

A free, educational project by [ARCKHÉ AI](https://arckhe). MIT License in the `LICENSE` file.
