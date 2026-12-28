# Revisor que Barra

[![Revisor que Barra: outra IA confere antes de a mudança entrar](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-revisor-que-barra/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Você pede um conserto, a sua IA entrega, e você aceita porque não dá para conferir linha por linha. O Revisor que Barra é um kit gratuito para uma etapa só do projeto: a **aprovação**. Outra IA lê a mudança e responde aprovado ou barrado, com o motivo. Se você ligar a **porta**, a mudança barrada não entra no commit do git, o registro do que vale no projeto; quem publica sem passar pelo commit fica fora dela. O kit traz também sete casos para você medir quanto defeito cada IA deixa passar. Precisa de Python 3.9 ou mais novo e de pelo menos uma IA de terminal com login (Claude Code, Codex ou Antigravity); com duas, funciona melhor.

## 📖 Guia de uso

Guia completo: **https://linnoff88-dev.github.io/arckhe-revisor-que-barra/guia/** · Construir do zero: **[PLAYBOOK.md](PLAYBOOK.md)** · A regra: **[CRITERIO.md](CRITERIO.md)**

## Peça para a sua IA fazer com você

```
Leia o repositório https://github.com/linnoff88-dev/arckhe-revisor-que-barra (o README, o CRITERIO.md e o barra.py). Me explique em linguagem simples o que ele faz e o que ele não faz. Não instale nem mude nada antes do meu sim.
Com o meu sim:
1. Baixe o kit numa pasta fora do meu projeto e rode os testes.
2. Mostre quais IAs eu tenho instaladas e sugira uma para conferir que não seja você.
3. Pegue a última mudança que você fez neste projeto, escreva em poucas linhas o problema que ela resolve e me mostre o que vai ser enviado.
4. Só depois de eu concordar, rode a revisão. Se eu só tiver você, me avise que a revisão fica mais fraca, pergunte se aceito e use a opção --mesmo-motor.
5. Leia para mim o que barrou e também os recados, e diga em que situação cada um daria errado.
6. Explique a porta e pergunte se quero ligar neste projeto. Com ela ligada, escreva o BARRA-PROBLEMA.md antes de cada commit mostre-me os recados e nunca use BARRA_LI nem --no-verify sem o meu sim.
Não publique e não use chave paga. Se o revisor não responder, deixe guardado e me avise.
```

## O que medimos (26/12/2026)

Seis IAs julgaram sete mudanças, duas vezes cada: 182 julgamentos. Quatro mudanças têm defeito e três são boas.

| IA | Esforço | Viu o defeito e barrou | Viu e só avisou | Não viu | Aprovou os bons | Tempo do meio |
|---|---|---|---|---|---|---|
| gpt-6.2-sol | high | 8 de 8 | 0 | 0 | 5 de 6 | 26 s |
| gpt-6.2-sol | low | 8 de 8 | 0 | 0 | 4 de 6 | 10 s |
| gpt-6.3-astra | high | 7 de 8 | 0 | 1 | 6 de 6 | 9 s |
| gpt-6.3-astra | low | 6 de 8 | 0 | 2 | 6 de 6 | 9 s |
| gemini-4-neon | xhigh | 4 de 8 | 0 | 4 | 6 de 6 | 232 s |
| gemini-4-neon | high | 3 de 8 | 2 | 3 | 6 de 6 | 64 s |
| claude-opus-5-6 | low | 2 de 8 | 2 | 4 | 6 de 6 | 10 s |
| claude-sonnet-5-6 | low | 2 de 8 | 3 | 3 | 6 de 6 | 11 s |
| claude-opus-5-6 | high | 2 de 8 | 3 | 3 | 6 de 6 | 14 s |
| gemini-4-neon | low | 2 de 8 | 2 | 4 | 6 de 6 | 16 s |
| claude-fable-5-2 | low | 2 de 8 | 3 | 3 | 6 de 6 | 28 s |
| claude-fable-5-2 | high | 2 de 8 | 4 | 2 | 6 de 6 | 56 s |
| claude-sonnet-5-6 | high | 2 de 8 | 3 | 3 | 4 de 6 | 20 s |

- **Ver não é barrar.** O Claude descreveu o defeito e aprovou mesmo assim em várias rodadas. Leia sempre os recados.
- **Esforço alto nem sempre ajuda.** Ajudou o Astra e o Neon; no Sol e no Opus, o número de defeitos barrados ficou igual.
- **Quem barra também erra.** O Astra em esforço alto e o Fable em esforço baixo barraram o caso do áudio, uma vez cada, dizendo que um teste ia falhar. Rodamos: ele passa. Contamos como "não viu".

**Limites desta medição.** São sete casos, todos de vídeo e automação. O Claude escreveu os consertos, então ele entra em desvantagem. O próprio Codex achou primeiro três dos quatro defeitos, e só depois nós conferimos; o quarto fomos nós que plantamos. Um defeito que nenhuma IA viu ficou fora da conta. A leitura dos motivos foi nossa. Detalhes em [resultados/RESUMO.md](resultados/RESUMO.md).

## Quanto custa

O guia e o kit são gratuitos. A revisão gasta a cota da assinatura que você já tem do Claude, do ChatGPT ou do Google. Não há chave nem cobrança por uso. Confira o preço de cada plano no site oficial.

- **🧠 IA:** `revisar`, `fila` e `serie` fazem uma chamada por julgamento. Com a porta ligada, cada commit faz uma.
- **⚙️ Programa, sem IA:** `placar`, `motores` e os testes.

## O que vem no kit

Este kit serve para você pôr outra IA conferindo o que a sua IA mudou, antes do commit (o registro no git). A trava age só nesse passo: o que você publicar por fora do git não passa por ela. Para isso, você recebe:

**Um programa (`barra.py`):**

| Peça | Para que serve | Comando |
|---|---|---|
| Revisar | Entrega a mudança a outra IA e devolve aprovado, barrado ou sem resposta | `revisar` |
| Porta | Liga a revisão nos commits do seu projeto: barrado não entra, e aprovado com recado espera você ler | `porta` |
| Fila | Tenta de novo o que ficou guardado sem revisor | `fila` |
| Série | Mede as IAs que você tem nos sete casos | `serie` |
| Placar | Monta a tabela a partir das respostas gravadas | `placar` |
| Motores | Mostra quais IAs estão instaladas | `motores` |

**E o que vem junto:**

- **[Critério](CRITERIO.md)**: a página com a regra do que barra e do que é só recado. Mude e meça de novo.
- **[Sete casos](casos/)**: o problema, a mudança e a resposta certa de cada um. Seis vieram dos nossos projetos; um foi sabotado de propósito.
- **[182 respostas](resultados/)**: o que cada IA disse, com a nossa marcação.
- **[Playbook](PLAYBOOK.md)**: como montar a mesma etapa do zero, até a rotina da madrugada.
- **[Testes](testes/)**: conferem o programa sem gastar IA.

---

## Instalação técnica

Um arquivo só, com a biblioteca padrão do Python 3.9+. Testado em Linux com Python 3.12.

```bash
git clone https://github.com/linnoff88-dev/arckhe-revisor-que-barra ~/revisor-que-barra
cd ~/revisor-que-barra
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 barra.py motores
```

**Conferir uma mudança**, escrita pelo Claude e lida pelo Codex, ainda sem commit:

```bash
cd ~/meu-projeto
git add -A
git diff --cached > /tmp/mudanca.patch
echo "O formulário aceitava e-mail sem arroba. Agora deve recusar." > /tmp/problema.md
python3 ~/arckhe-revisor-que-barra/barra.py revisar --problema /tmp/problema.md --diff /tmp/mudanca.patch --autor claude --quem codex
```

A mudança já tem commit? Troque a linha do `git diff` por `git diff HEAD~1 HEAD > /tmp/mudanca.patch`. Se o arquivo sair vazio, o programa avisa e sai com `2`.

**Ligar a porta**, para a revisão rodar em cada commit deste computador:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py porta ~/meu-projeto --autor claude --quem codex
```

Só continue se aparecer `Porta ligada`. Depois, a cada mudança:

```bash
cd ~/meu-projeto
echo "O formulário aceitava e-mail sem arroba. Agora deve recusar." > BARRA-PROBLEMA.md
git add -A && git commit -m "valida o e-mail"
```

Barrado ou sem resposta, o commit não entra. Aprovado sem recado, entra na hora. **Aprovado com recado, espera:** leia e, se aceitar, repita com `BARRA_LI=1 git commit -m "…"`; a mesma mudança entra sem nova consulta. Cada commit pede um `BARRA-PROBLEMA.md` novo, que fica fora do git. Para tirar: `barra.py porta ~/meu-projeto --tirar`. A porta é um gancho `pre-commit` do git: vale só neste computador, e `git commit --no-verify` passa por cima dela. Se o projeto já tem um gancho ou um arquivo com esse nome, o programa avisa e não mexe em nada.

| Saída | O que quer dizer |
|---|---|
| `0` | aprovado; leia os recados |
| `1` | barrado, com o motivo |
| `3` | ninguém respondeu, ou respondeu torto: a mudança ficou em `guardados/` |
| `2` | uso errado, diff vazio ou quem escreveu tentando aprovar |

**Escolher modelo e esforço:** `--quem motor:modelo:esforço`, por exemplo `codex:gpt-6.2-sol:high`. Sem modelo, vale a variável `BARRA_CODEX_MODELO`, `BARRA_CLAUDE_MODELO` ou `BARRA_GEMINI_MODELO`; sem ela, o padrão do programa.

**Medir as suas IAs** (cada julgamento gasta cota; a linha abaixo faz 14):

```bash
python3 barra.py serie --quem codex claude --vezes 1
```

Outras variáveis: `BARRA_TEMPO` (segundos por resposta, 600), `BARRA_TETO` (tamanho máximo do diff, 40000 caracteres; acima disso ele barra em vez de julgar pela metade) e `BARRA_GUARDA` (pasta do que espera).

**Cuidados.** O texto da mudança vai para a empresa da IA que revisa. O filtro esconde os formatos comuns de chave e senha, não todos: leia o diff antes. O revisor roda numa pasta vazia e sem ferramentas no Claude e no Codex. No Antigravity não há como desligar as ferramentas; o pedido manda não usar, e sem tela ele nega comandos.

## O processo, do início ao fim

1. 🧠 Você descreve o problema, e a sua IA faz a mudança.
2. ⚙️ Os testes do projeto rodam. Passou, segue.
3. 🤖 Outra IA confere: `barra.py revisar …`.
4. ⚙️ Saída `1`: o motivo volta para quem fez, com `--objecao "…"` na próxima rodada. Saída `3`: a mudança espera, e `barra.py fila` tenta de novo.
5. 🧠 Saída `0`: você lê os recados e aceita a mudança. Com a porta ligada, os passos 3 e 4 acontecem no `git commit`: sem recado, a mudança aprovada entra na hora; com recado, espera você confirmar que leu.

## Combina com

- [revisao-cruzada](https://github.com/linnoff88-dev/arckhe-revisao-cruzada): quatro jeitos de uma IA conversar com a outra sobre o trabalho. Aqui é só a porta de entrada, com sim ou não.
- [zelador](https://github.com/linnoff88-dev/arckhe-zelador): o agente que conserta erros de madrugada, de onde esta etapa saiu.

Projeto educacional e gratuito do [ARCKHÉ AI](https://github.com/linnoff88-dev/arckhe-revisor-que-barra). Licença MIT no arquivo `LICENSE`.
