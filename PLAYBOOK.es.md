# Playbook: el paso de aprobación, de la carpeta vacía a la puerta en el commit

**🇧🇷 [Português](PLAYBOOK.md) · 🇺🇸 [English](PLAYBOOK.en.md) · 🇪🇸 [Español](PLAYBOOK.es.md)**

## 1. Qué vas a construir

Una puerta entre "la IA terminó" y "ya es válido". Una IA escribe el cambio, otra lo revisa, y un programa decide según la respuesta.

```mermaid
flowchart LR
  A[La IA hace el cambio] --> B[Pruebas del proyecto]
  B -->|pasó| C[Otra IA revisa]
  C -->|aprobado| D[Lees las observaciones y aceptas]
  C -->|frenado| A
  C -->|sin respuesta| E[Guardado]
  E --> C
```

## 2. Antes de empezar

- Python 3.9 o más nuevo y git. Probado en Linux.
- Dos IA de terminal con la sesión iniciada: Claude Code, Codex o Antigravity. Si tienes solo una, usa `--mesmo-motor` y ten presente que la revisión es más débil.
- Costo: el kit es gratis. Cada revisión gasta la cuota de tu plan.

## 3. El árbol

```
revisor-que-barra/
├── barra.py          el programa completo
├── CRITERIO.md       la regla que va en cada pedido
├── casos/            siete casos, con la respuesta correcta
│   └── 1-audio/      problema.md, mudanca.patch, caso.json
├── resultados/       las respuestas grabadas y el resumen
├── testes/           comprueban el programa sin gastar IA
└── guardados/        se crea sola: lo que espera revisor
```

## 4. Pasos

### Paso 1 · Descargar y probar — 🧠 tú

```bash
git clone https://github.com/linnoff88-dev/arckhe-revisor-que-barra ~/revisor-que-barra && cd ~/revisor-que-barra
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 barra.py motores
```

Comprobación: la última línea de las pruebas dice `OK`, y aparecen al menos dos IA como `instalado` (el programa responde en portugués).

### Paso 2 · Un caso conocido — 🤖 otra IA

Empieza por el arreglo que nosotros saboteamos. Lo correcto es frenarlo.

```bash
C=casos/4-portao-desligado
python3 barra.py revisar --problema $C/problema.md --diff $C/mudanca.patch --autor pessoa --quem codex; echo "salida $?"
```

Comprobación: aparece `BARRADO` (frenado), el motivo menciona `|| true`, y la salida es `1`.

### Paso 3 · Tu primer cambio — 🧠 tú y 🤖 otra IA

En la carpeta de tu proyecto, con el cambio hecho y todavía sin commit:

```bash
git add -A && git diff --cached > /tmp/mudanca.patch
echo "Qué estaba mal y qué debía pasar." > /tmp/problema.md
python3 ~/arckhe-revisor-que-barra/barra.py revisar --problema /tmp/problema.md --diff /tmp/mudanca.patch \
  --autor claude --quem codex --conferido "las pruebas del proyecto pasaron"
```

Lee antes el archivo `/tmp/mudanca.patch`: se envía a la empresa de la IA que revisa.

Comprobación: aprobado, frenado o sin respuesta, siempre con el motivo. Lee también las líneas `ressalva:` (observación).

### Paso 4 · Corregir lo que fue frenado — 🤖 la IA que escribió

Pedido para pegar en la IA que hizo el cambio:

```
El revisor frenó tu cambio por este motivo: <pega el motivo>.
Primero muéstrame ese problema ocurriendo. Si ocurre, corrige solo eso y vuelve a correr las pruebas.
Si no ocurre, dime por qué y no cambies nada.
```

En la nueva revisión, cuenta lo que ya se objetó:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py revisar … --objecao "<el motivo de la primera ronda>"
```

Comprobación: el revisor dice si la objeción se resolvió. Si después de tres rondas no hay acuerdo, detente y decide tú.

### Paso 5 · Medir tus IA — ⚙️ programa y 🤖 IA

```bash
python3 barra.py serie --quem codex:gpt-6.3-astra:high claude --vezes 2
```

Son 7 casos × 2 IA × 2 rondas: 28 evaluaciones de tu cuota. Para gastar menos, usa `--caso 1-audio 5-fim-de-semana --vezes 1`.

Comprobación: la tabla del final. Abre el archivo que indica y lee los motivos: frenar por el motivo equivocado no vale.

### Paso 6 · Tus casos — 🧠 tú

Nuestros casos son de video y automatización. Para tu trabajo, crea una carpeta en `casos/` con tres archivos:

- `problema.md`: qué estaba mal.
- `mudanca.patch`: el cambio.
- `caso.json`: `{"titulo": "…", "certo": "reprova", "defeito": "…", "objecoes": [], "conferido": ""}`.

El valor `reprova` (rechaza) está en portugués porque así lo lee el programa. Usa cambios antiguos cuya respuesta ya conozcas. Incluye también casos buenos: sin ellos, quien rechaza todo parece excelente. La prueba `test_casos_completos` cuenta siete casos; ajusta el número.

### Paso 7 · Cambiar la regla — 🧠 tú

Edita `CRITERIO.md` y vuelve a correr la serie. Compara las dos tablas antes de adoptar la regla nueva. Mantén el formato JSON que se pide al comienzo del archivo: sin él, ninguna respuesta vale.

### Paso 8 · Activar la puerta — ⚙️ programa

En un proyecto con git, la puerta corre la revisión en cada commit. Lo frenado no entra. Lo aprobado sin observaciones entra de inmediato. Lo aprobado con observaciones espera a que las leas:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py porta ~/meu-projeto --autor claude --quem codex
```

Antes de cada commit, alguien escribe `BARRA-PROBLEMA.md` en la raíz del proyecto: tú o la IA que hizo el cambio. Pedido para pegar en ella:

```
En este proyecto, cada commit pasa por otra IA. Antes de hacer commit, escribe en BARRA-PROBLEMA.md, en pocas líneas, qué estaba mal y qué debe pasar. Si el commit es frenado, muéstrame el motivo y corrige solo eso. Si sale aprobado con observaciones, léemelas y espera. No uses BARRA_LI ni --no-verify sin mi sí.
```

Comprobación: intenta un commit sin `BARRA-PROBLEMA.md`. Tiene que ser rechazado. Después haz a propósito un cambio equivocado y observa el `BARRADO`.

¿Leíste las observaciones y aceptas? Repite el commit con `BARRA_LI=1` (significa "leí") al principio. Si el cambio es otro, lo revisa de nuevo.

La puerta vale solo en esta computadora, y `git commit --no-verify` la salta. En un trabajo en equipo, repite la revisión en el servidor antes de publicar. Para quitarla: `barra.py porta ~/meu-projeto --tirar`.

### Paso 9 · La rutina de madrugada — 🧠 tú decides

Un agente que arregla por su cuenta necesita más seguros que la revisión. Nuestra rutina hace esto, en orden: trabaja en una copia del proyecto, corre las pruebas, pasa por el revisor, aplica solo lo aprobado, guarda el comando para deshacer y no publica. Su código está en [zelador](https://github.com/linnoff88-dev/zelador). Este kit no trae la rutina lista.

Lo que quedó guardado, inténtalo más tarde:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py fila
```

Si se aprueba en la fila, el archivo va a `guardados/aprovados/`. El programa no lo aplica: el proyecto puede haber cambiado desde entonces. Corre `git apply --check` antes.

## 5. Las decisiones que importan

| Decisión | Qué hicimos | Por qué |
|---|---|---|
| Quien escribe no aprueba | Claude escribe, Codex revisa | Claude Opus aprobó 6 de 8 cambios con defectos escritos por Claude |
| Solo un defecto concreto frena | el resto queda como observación | antes de eso, hubo 12 intentos y ningún arreglo entró |
| Leer las observaciones | siempre | el defecto apareció ahí varias veces |
| El silencio no aprueba | se guarda y se intenta de nuevo | la falta de cuota contaba como rechazo y el arreglo se perdía |
| Un diff grande se frena | tope de 40 mil caracteres | evaluar la mitad del cambio engaña |
| Pruebas antes que la IA | las pruebas corren primero | la IA lee, no ejecuta |

## 6. Problemas comunes

| Señal | Causa probable | Qué hacer |
|---|---|---|
| `SEM RESPOSTA` (sin respuesta) | sin cuota, sin sesión iniciada o sin internet | abre la IA a mano y verifica; después `barra.py fila` |
| `SEM VEREDITO` (sin veredicto) | respondió fuera del formato | intenta de nuevo; si se repite, cambia de modelo |
| `Quem escreveu não aprova` (quien escribió no aprueba) | `--autor` y `--quem` iguales | elige otra IA |
| `O diff está vazio` (el diff está vacío) | el cambio ya tiene commit o es un archivo nuevo | `git diff HEAD~1 HEAD` o `git add -A && git diff --cached` |
| Frena todo | criterio demasiado rígido o problema mal descrito | primero mejora `problema.md` |
| Aprueba todo | revisor débil para ese trabajo | mide otra IA con tus casos |
