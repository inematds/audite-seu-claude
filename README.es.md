# audite-seu-claude

[![audite-seu-claude](guia/assets/banner-es.jpg)](https://inematds.github.io/audite-seu-claude/guia/es/)

🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · **🇪🇸 Español**

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/audite-seu-claude/guia/es/**

## Qué es

Un auditor para tu Claude Code antes (o después) de pasar a **Claude Fable 5.2**. Lee tu `CLAUDE.md`, skills, agentes, memorias, hooks, plugins y scripts, y encuentra las líneas escritas para modelos anteriores que ahora estorban: la «herencia invisible». Genera un informe con gráficos y una lista de sugerencias; marcas las que apruebas y tu propio Claude aplica solo esas.

Solo lectura: `varrer.py` no cambia ningún archivo. Sin red, solo Python 3 (biblioteca estándar).

## Por qué

Anthropic publicó la página [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2) con 10 puntos de atención. Fable 5.2 sigue las instrucciones al pie de la letra, así que las líneas antiguas cambian de efecto: pedir el razonamiento en el texto puede causar un rechazo, «responde sin pensar» no reduce el razonamiento, ordenar «usar siempre subagentes» multiplica el costo y las reglas acumuladas de «nunca» frenan el trabajo rutinario. El orden recomendado por Anthropic: esfuerzo en `high`, limpiar las instrucciones antiguas, ejecutar las tareas largas y corregir un síntoma a la vez, midiendo.

## Inicio rápido

```bash
git clone https://github.com/inematds/audite-seu-claude.git ~/audite-seu-claude
cd ~/meu-projeto
python3 ~/audite-seu-claude/varrer.py . --home --html relatorio.html --saida-json relatorio.json
# abre relatorio.html, marca lo que apruebas, haz clic en "gerar correcoes.md"
# en Claude Code: "aplique o correcoes.md"
```

## Qué busca

| Capa | Regla | Punto de Anthropic | Severidad |
|---|---|---|---|
| Fable 5.2 | Pide el razonamiento en el texto de la respuesta | P10 Rechazos | alta |
| Fable 5.2 | «Responde sin pensar» / «piensa menos» | P8 Instrucciones antiguas | media |
| Fable 5.2 | Presupuesto de tokens escrito en el prompt | P8 | media |
| Fable 5.2 | «Trata la respuesta anterior como cerrada» | P8 | media |
| Fable 5.2 | Regla rígida de estilo (límite de palabras, telegráfico) | P8 | media |
| Fable 5.2 | Orden de delegar siempre a subagentes | P6 Subagentes | media |
| Fable 5.2 | Orden absoluta en mayúsculas («no es negociable») | P7 Precaución acumulada | media |
| Fable 5.2 | «Nunca lo intentes de nuevo» / «detente ante el primer error» | P7 | media |
| Fable 5.2 | Aprobación para «cualquier acción» | P3 Aprobaciones | media |
| Fable 5.2 | `claude -p "continue"` en un script | P3 | baja |
| Fable 5.2 | «Nunca» sin motivo ni alcance (una regla de seguridad se vuelve «protegida») | P7 | baja / info |
| Fable 5.2 | «El código es tuyo» | P4 Responsable del código | info |
| Fable 5.2 | Esfuerzo `max` fijo, `xhigh` predeterminado, ajuste de modelo antiguo, Fable 5.2 en low/medium | P1 Esfuerzo | alta → info |
| Fable 5.2 | Falta el texto para terminar la tarea / avisar del progreso / presentar un informe claro | P2, P5, P9 | info |
| Volumen | Peso fijo del contexto (CLAUDE.md, MEMORY.md, descripciones de skills) | — | gráfico |
| Volumen | Muchas skills, skills repetidas o parecidas, skills sin uso (`--uso 30`) | — | baja / info |
| Volumen | Memorias sin cambios desde hace más de 60 días; hooks y plugins activados | P7 | info |

## Contenido

| Archivo | Qué hace |
|---|---|
| `varrer.py` | El auditor. Opciones: `--home`, `--html`, `--saida-json`, `--json`, `--uso DIAS`, `--anonimo`, `--fundo N`, `--estrito` (CI), `--correcoes IDs --de relatorio.json`. |
| `blocos/` | Textos listos para pegar en `CLAUDE.md`: `terminar-tarefa.md`, `avisar-progresso.md`, `relatorio-claro.md` (traducciones de los textos oficiales, con el costo medido por Anthropic) y `aprovacoes.md` (modelo con la lista de acciones nombradas). Originales en `blocos/en/`. Más información en `biblioteca-skills.md`: cómo guardar las skills que no usas todos los días. |
| `skill/audite-seu-claude/` | Skill para Claude Code: audita, espera tu aprobación y aplica el `correcoes.md`. Copia a `~/.claude/skills/`. |
| `tests/` | 19 pruebas sin red: `python3 -m unittest discover tests`. |

## Cuánto cuesta

La guía, el kit y el informe son gratis: la auditoría se ejecuta en tu computadora, sin IA y sin cobro por uso. Solo para que Claude aplique las correcciones necesitas tener ya acceso a Claude Code, y eso consume el límite de tu plan. Consulta el precio en el sitio oficial.

- **🧠 IA:** Claude Code lee la lista que aprobaste y hace solo esas correcciones. Eso consume el límite de tu plan.
- **⚙️ Programa, sin IA:** El auditor en Python lee tu configuración y arma el informe con gráficos y la lista de correcciones. No usa IA ni internet.

## Qué incluye el kit

Este kit te ayuda a encontrar, en la configuración de tu Claude Code, las instrucciones antiguas que dificultan el uso de Claude Fable 5.2 y a corregir solo lo que tú apruebes. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Auditor de la configuración](varrer.py)**: lee instrucciones, skills, memorias, plugins y scripts y señala las líneas antiguas, con motivo y sugerencia, sin modificar esos archivos.
- **[Informe con gráficos](varrer.py)**: muestra los hallazgos por tema y gravedad en una página que se abre en el navegador, con casillas para que marques lo que apruebas.
- **[Medidor de peso](varrer.py)**: estima cuánto texto entra en cada sesión y señala las skills repetidas; si lo pides, también lista las que parecen sin uso.
- **[Lista de correcciones aprobadas](varrer.py)**: reúne solo los ítems que marcaste en una solicitud para Claude, con la indicación de copiar el original antes de cambiarlo.
- **[Skill para Claude Code (en portugués)](skill/audite-seu-claude/SKILL.md)**: le enseña a Claude a ejecutar la auditoría, esperar tu aprobación y aplicar solo los ítems aprobados.

**Lo que viene incluido**

- **[Textos para terminar y avisar (en portugués e inglés)](blocos/)**: orientan al modelo a terminar la tarea y avisar del avance; sirven para quienes lo usan desde un programa propio.
- **[Texto para un informe claro (en portugués)](blocos/relatorio-claro.md)**: le pide a Claude mensajes finales simples y completos, para quienes no siguieron el trabajo.
- **[Plantilla de aprobaciones (en portugués)](blocos/aprovacoes.md)**: separa las acciones que requieren tu sí de las que Claude hace por su cuenta; tú cambias los ejemplos por los tuyos.
- **[Paso a paso de la biblioteca de skills (en portugués)](blocos/biblioteca-skills.md)**: explica cómo guardar las skills poco usadas fuera de la carga, con un índice para que Claude encuentre cada una.
- **[Pruebas y ejemplos](tests/)**: verifican el auditor sin usar internet, con una configuración llena de problemas y otra limpia.

## El proceso de principio a fin

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Descargar el kit | `git clone https://github.com/inematds/audite-seu-claude.git ~/audite-seu-claude` | 🧠 tú |
| 2 | Poner Fable 5.2 en `high` para las tareas largas | `/effort high` (o `--effort high` en los robots) | 🧠 tú |
| 3 | Auditar | `python3 ~/audite-seu-claude/varrer.py . --home --html relatorio.html --saida-json relatorio.json` | ⚙️ script |
| 4 | Leer el informe y marcar lo que apruebas | abrir `relatorio.html` → «gerar correcoes.md» y mover el archivo descargado a la carpeta del proyecto (o `varrer.py --correcoes A001,A004 --de relatorio.json --saida correcoes.md`) | 🧠 tú |
| 5 | Aplicar solo lo aprobado | en Claude Code: «aplique o correcoes.md» | 🤖 Claude |
| 6 | Revisar | ejecutar de nuevo el paso 3 y comparar | ⚙️ script |
| 7 | Ejecutar la tarea más larga y anotar dónde se detiene, se queda callado o delega demasiado | — | 🧠 tú |
| 8 | Para cada síntoma, pegar el bloque adecuado y medir (uno a la vez) | `blocos/*.md` | 🧠 + 🤖 |

## Junto con el /doctor prompt-audit

Claude Code 2.1.283 o posterior tiene un auditor oficial: `/doctor prompt-audit`. Busca instrucciones escritas para modelos antiguos, archivos o comandos mencionados que ya no existen y reglas que se contradicen entre archivos, y propone las ediciones. Este kit cubre lo que el auditor no lee: memorias, textos pegados por plugins, prompts dentro de scripts y bots, el nivel de esfuerzo en `settings.json` y el peso de las skills, con un informe en gráficos. Ejecuta ambos.

Con Fable 5.2, Claude Code ya activa automáticamente el texto para terminar la tarea y el recordatorio cuando se queda callado (pruebas publicadas en la versión 2.1.322). Los bloques `terminar-tarefa.md` y `avisar-progresso.md` sirven para quienes llaman al modelo mediante la API o con un programa propio.

## Consejo: biblioteca de skills

Cada skill en `~/.claude/skills` carga su descripción en cada sesión. En vez de borrar las que usas poco, guárdalas en una **biblioteca**: una carpeta fuera de la carga (p. ej., `~/projetos/skills-reserva/.claude/skills`) con un `INDICE.md` (nombre, para qué sirve, palabras de búsqueda). Una línea en el `CLAUDE.md` global le indica a Claude que busque en el índice cuando pidas una skill que no está cargada. Antes de moverla, comprueba si otra skill, script o timer la invoca. En la máquina del autor: 148 → 107 skills cargadas, de 13,7 mil → 9,6 mil tokens de descripción por sesión. Paso a paso y la línea lista: [`blocos/biblioteca-skills.md`](blocos/biblioteca-skills.md).

## Precauciones

- El auditor señala; tú decides. Las reglas de seguridad (API, crédito, borrar, publicar) aparecen como **protegidas**: la sugerencia es definir su alcance y motivo, nunca borrarlas.
- Archivo de plugin: no lo edites (volverá con la actualización). Escribe en el `CLAUDE.md` global que esa regla no se aplica.
- Los textos de `blocos/` cuestan tokens (terminar: +~30%; avisar del progreso: +~20%, cifras de Anthropic). Pégalos solo si observas el síntoma.

Licencia MIT.