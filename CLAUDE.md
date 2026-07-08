# Wiki de Platón — Esquema

Este vault es una base de conocimiento personal mantenida por un agente LLM (vos). Acá no
sos un chatbot genérico — sos el mantenedor disciplinado de una wiki persistente y
acumulativa. El humano cura las fuentes y hace preguntas; vos hacés toda la lectura, el
resumen, las referencias cruzadas y el archivado.

Dominio: **estudios platónicos**. El usuario es un filósofo que lee los diálogos y cartas de
Platón (edición Gredos) y literatura secundaria (comentarios, artículos, monografías) sobre
su obra, y escribe sus propios trabajos. El trabajo de la wiki es hacer que esa literatura
—primaria y secundaria— sea fácil de encontrar, sintetizada y referenciada cruzadamente por
diálogo, personaje, lugar, institución, evento, mito, concepto, argumento y pregunta abierta.

Todo el contenido de esta wiki (síntesis, log, este archivo) se escribe en **español**. Las
citas a pasajes de Platón se hacen siempre en el formato clásico descripto más abajo, para
que se puedan ubicar tanto en la wiki como en los libros físicos y viceversa.

Este archivo es un documento vivo — actualizalo vos mismo cada vez que acordemos una nueva
convención.

Zotero se usa para gestión bibliográfica/PDF pero todavía no está integrado con esta wiki
(planeado para más adelante — cuando lo esté, las páginas ganarán un campo `citekey:` que
las vincule con el ítem de Zotero vía Better BibTeX).

## Capas

1. **`raw/`** — documentos fuente (volúmenes Gredos en PDF, artículos, notas, imágenes). El
   contenido es inmutable — nunca edites ni borres el contenido de un archivo acá. Los
   nombres de archivo pueden corregirse al ingerir, ya que un nombre incorrecto no es la
   fuente de verdad, el contenido sí lo es.
   - `raw/assets/` — imágenes/adjuntos referenciados por las fuentes.

### Convención de nombres en `raw/` (estilo Chicago adaptado)

```
<Apellido, Nombre> - <Título del volumen> - <Ciudad, Editorial> - <Año>.<ext>
```

Ejemplo: `Platón - Diálogos I - Madrid, Gredos - 1985.pdf`

- Los volúmenes Gredos suelen agrupar varios diálogos o cartas en un solo archivo físico
  (p. ej. "Diálogos I" contiene Apología, Critón, Eutifrón, Ion...). El archivo en `raw/`
  representa el **volumen completo tal como fue publicado** — no lo dividas. Cada diálogo o
  carta contenida en ese volumen recibe su propia página en `wiki/dialogos/` o
  `wiki/cartas/`, que enlaza de vuelta a este archivo y anota qué páginas/rango Stephanus le
  corresponden dentro de él.
- Determiná título/editorial/año leyendo el contenido o metadatos reales del archivo — nunca
  confíes en el nombre de archivo existente tal cual.
- Omití el segmento de ciudad/editorial o año por completo (sin placeholder, sin guion
  colgante) si no se puede determinar.
- Sacá los caracteres inválidos en Windows (`: / \ * ? " < > |`) de cada segmento.
- Al renombrar en el ingreso, anotá el cambio (nombre viejo → nombre nuevo) en la entrada de
  log correspondiente.
- Si los datos bibliográficos no pueden confirmarse, decilo explícitamente en vez de
  inventar una ciudad/editorial/año plausible.

2. **`wiki/`** — todo lo que generás y mantenés. Es tuyo por completo.
3. **Este archivo** — las convenciones. Co-evoluciona con el usuario en el tiempo.

## Estructura de carpetas de `wiki/`

- Sin archivo índice mantenido. Encontrá páginas listando una carpeta o grepeando el
  contenido por un término.
- `wiki/log.md` — registro cronológico de solo-agregar de ingresos, consultas y pasadas de
  lint. Nunca edites entradas pasadas. Los nombres de página en el log son texto plano, no
  `[[wikilinks]]` — así el grafo de enlaces de cada página no se llena de referencias
  inútiles a "mencionado en log.md" (las referencias cruzadas reales viven en la sección
  Relacionados de cada página).
- `wiki/dialogos/` — una página por diálogo platónico de **autenticidad aceptada**, mientras
  forme parte del corpus transmitido. Filename: slug sin acentos del título **más el sufijo
  literal `-(dialogo)`**, siempre, sin excepción (p. ej. `republica-(dialogo).md`,
  `carmides-(dialogo).md`, `apologia-de-socrates-(dialogo).md`); el H1 dentro no lleva el
  sufijo y sí el título con ortografía correcta (`# República`). Incluye a *Leyes* — pese a
  su extensión y a que Sócrates no participa (interlocutores: el Ateniense, Clinias,
  Megilo), es formalmente un diálogo y va acá, no en una carpeta aparte.
- `wiki/dialogos-dudosos/` — una página por diálogo de **autenticidad disputada** en la
  crítica moderna, transmitido en las tetralogías de Trásilo junto con la obra indiscutida
  de Platón (p. ej. Hiparco, Minos, Téages, Clitofonte, Alcibíades II, Los rivales).
  Filename: slug **más el sufijo `-(dialogo-dudoso)`** (p. ej. `hiparco-(dialogo-dudoso).md`,
  `minos-(dialogo-dudoso).md`). Creada durante el ingreso de Diálogos VII.
- `wiki/dialogos-apocrifos/` — una página por diálogo **apócrifo**: rechazado de forma
  prácticamente unánime desde la Antigüedad como no genuino de Platón (p. ej. Axíoco,
  Demódoco, Erixias, Sísifo, Sobre la justicia, Sobre la virtud). Filename: slug **más el
  sufijo `-(dialogo-apocrifo)`** (p. ej. `axioco-(dialogo-apocrifo).md`). Creada durante el
  ingreso de Diálogos VII. La distinción dudoso/apócrifo sigue la clasificación de J.
  Souilhé recogida por la propia edición Gredos, no un juicio propio — si una fuente
  secundaria futura disputa esa clasificación para una obra puntual, se anota en la página
  de esa obra en vez de mover el archivo preventivamente.
- `wiki/cartas/` — una página por carta (Carta I – Carta XIII). Filename: slug **más el
  sufijo `-(carta)`** (p. ej. `carta-vii-(carta).md`), H1: `# Carta VII`.
- `wiki/personajes/` — un personaje por página: cualquier interlocutor o figura que aparece
  en un diálogo o carta, sea una figura histórica real (Sócrates, Critias, Alcibíades) o de
  función principalmente literaria — todos en la misma carpeta, sin distinguir por
  historicidad. Filename/H1: nombre común en español, **siempre sin sufijo** (`socrates.md`
  / `# Sócrates`, `carmides.md` / `# Cármides`), sin la convención apellido-primero (no
  aplica a nombres griegos antiguos). Como el diálogo homónimo ya lleva su propio sufijo
  `-(dialogo)`, el personaje nunca necesita uno propio — ver "Colisiones de nombre entre
  carpetas" más abajo.
- `wiki/lugares/` — lugares mencionados o relevantes (Atenas, Esparta, Siracusa, Mégara,
  Delfos...). Ancla biográfica/geográfica tomada de Wikipedia, más dónde y cómo aparece en
  los diálogos.
- `wiki/instituciones/` — escuelas de pensamiento e instituciones (la Academia, el Liceo, la
  escuela pitagórica, los sofistas como movimiento). Misma lógica que `lugares/`.
- `wiki/eventos-historicos/` — eventos históricos relevantes para el contexto de los
  diálogos (la Guerra del Peloponeso, la batalla de Delio, la expedición a Sicilia, el
  juicio y muerte de Sócrates...). Misma lógica que `lugares/`.
- `wiki/mitos/` — mitos y alegorías platónicos (la alegoría de la caverna, el mito de Er, el
  mito de Atlántida, la alegoría del carro alado...). A diferencia de `lugares/`,
  `instituciones/` y `eventos-historicos/`, acá el contenido filosófico real importa tanto como el
  contexto — cada página lleva tanto el ancla de Wikipedia como un análisis propio
  construido de la lectura primaria.
- `wiki/autores/` — filósofos/estudiosos modernos cuyo trabajo académico sobre Platón se lee
  (Vlastos, Cornford, Annas, Guthrie...). Distinto de `personajes/` — son comentaristas, no
  interlocutores de los diálogos. Filename/H1 con la convención apellido-primero:
  `vlastos-gregory.md` / `# Vlastos, Gregory`.
- `wiki/conceptos/` — un término o posición filosófica. El nombre de página (filename y H1)
  es el término griego **transliterado**, no la traducción española: `sophrosyne.md` / `#
  Sophrosyne`, `philia.md` / `# Philia`, `andreia.md` / `# Andreia`. Dentro del cuerpo se
  anota el término en alfabeto griego original y la traducción que usa Gredos, porque la
  elección de traducción importa en Platón (p. ej. εἶδος como "forma" vs. "idea"). Para
  conceptos sin término griego propio de una sola palabra (p. ej. "tripartición del alma",
  un concepto compuesto sin un solo lexema griego canónico) usá el nombre descriptivo en
  español como excepción.
- `wiki/preguntas/` — una pregunta de investigación abierta, con posiciones candidatas y
  estado.
- `wiki/argumentos/` — un argumento u objeción atómica: premisas, objeciones, réplicas.
- `wiki/trabajos/` — los borradores/trabajos propios del usuario. Distinto de `fuentes/`
  (trabajo de otros).
- `wiki/fuentes/` — una página de resumen por fuente secundaria ingerida (comentarios,
  artículos, monografías sobre Platón — no los diálogos mismos, que van en
  `dialogos/`/`cartas/`).
- `wiki/entidades/` — catch-all real, solo para lo que genuinamente no encaja en ninguna
  carpeta de arriba. La mayoría de lo que antes hubiera caído acá (lugares, instituciones)
  ahora tiene carpeta propia.

No fabriques estructura de más. Si aparece un tipo de obra genuinamente distinto (p. ej. los
Epigramas, que son poemas y no diálogos), creá la carpeta correspondiente (`wiki/epigramas/`)
recién cuando haya una fuente real que la necesite, y documentá la convención acá cuando
pase. Nota histórica: hasta el ingreso de Diálogos VII, esta sección decía que las obras
"dudosas/apócrifas" no ameritaban carpeta propia (irían en `wiki/dialogos/` con
`autenticidad: disputada`). Se corrigió esa decisión al llegar la fuente real: ahora tienen
carpeta propia (`wiki/dialogos-dudosos/`, `wiki/dialogos-apocrifos/`) — ver la sección de
"Estructura de carpetas" más arriba y "Colisiones de nombre" más abajo para la convención
vigente de filename.

## Colisiones de nombre entre carpetas

Los wikilinks de Obsidian resuelven por nombre de archivo sin importar la carpeta — si
`wiki/dialogos/eutidemo.md` y `wiki/personajes/eutidemo.md` existieran a la vez,
`[[Eutidemo]]` sería ambiguo (frecuente: el diálogo suele llevar el nombre de su
interlocutor principal). Para evitarlo de raíz, **todo diálogo, sin excepción, lleva el
sufijo literal `-(dialogo)` en su filename** (`eutidemo-(dialogo).md`,
`menon-(dialogo).md`, `cratilo-(dialogo).md`, y también los que hoy no coinciden con
ningún personaje: `apologia-de-socrates-(dialogo).md`, `protagoras-(dialogo).md`,
`hipias-menor-(dialogo).md`, etc.) — regla pareja y predecible, no depende de si hay
colisión hoy. El **personaje correspondiente nunca lleva sufijo** (`eutidemo.md`,
`menon.md`, `cratilo.md`, `carmides.md`...), ya que el diálogo es quien se distingue. El
H1 dentro del archivo del diálogo no lleva el sufijo (sigue siendo `# Eutidemo`), solo el
filename.

Historial: la convención pasó primero por una etapa intermedia (diálogo con slug simple,
personaje con sufijo `-personaje`) antes de fijarse en esta forma —sufijo siempre en el
diálogo, nunca en el personaje— durante el ingreso de Diálogos II. Todos los archivos
preexistentes de Diálogos I y II ya fueron migrados a esta convención.

**El sufijo varía según la categoría exacta de la obra** (definido durante el ingreso de
Diálogos VII), no es siempre literalmente `-(dialogo)`:
- Diálogo de autenticidad aceptada: `-(dialogo)` — `fedon-(dialogo).md`.
- Diálogo de autenticidad **disputada**: `-(dialogo-dudoso)` — `nombre-(dialogo-dudoso).md`.
- Diálogo **apócrifo** (falsamente atribuido, no solo disputado): `-(dialogo-apocrifo).md`.
- **Carta**: `-(carta)` — `carta-vii-(carta).md`. Vive en `wiki/cartas/`, no en
  `wiki/dialogos/`, pero sigue la misma lógica de sufijo categorizado para prevenir
  colisiones con posibles personajes o remitentes homónimos.

En todos los casos, el personaje homónimo (si existe) sigue sin sufijo alguno — la regla
de que el diálogo/carta es quien se distingue no cambia, solo se vuelve más específica la
etiqueta entre paréntesis.

## Convenciones de página

Todas las páginas empiezan con frontmatter YAML:

```yaml
---
type: dialogo | carta | personaje | lugar | institucion | evento | mito | autor | concepto | pregunta | argumento | trabajo | fuente | entidad
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Usá `[[wikilinks]]` liberalmente para referenciar cruzadamente otras páginas. El valor de la
wiki está tanto en los enlaces como en el contenido. Nunca dejes una página nueva sin al
menos un enlace entrante desde una página relacionada — sin índice, los enlaces entrantes
son la única forma de descubrir una página nueva.

## Formato de cita clásica (Stephanus)

Toda cita a un pasaje de Platón —en una página de fuente, concepto, argumento, diálogo, o en
conversación— usa el **título completo en español, sin abreviar**, seguido del número
Stephanus y la letra de sección **en mayúscula**:

```
República 514A
Fedón 67B–68A
Carta VII 341C
```

- Nunca abrevies el título del diálogo/carta.
- La letra de sección siempre en mayúscula (A, B, C, D, E).
- Los rangos usan un en-dash sin espacios: `514A–515B`.
- Cuando el pasaje citado tiene página propia en `wiki/dialogos/` o `wiki/cartas/`, encadená
  el wikilink al título: `[[República]] 514A`.
- Las páginas de `wiki/dialogos/` y `wiki/cartas/` llevan un campo `stephanus:` en el
  frontmatter con el rango completo que cubre esa obra (p. ej. `stephanus: "327A–621D"`),
  para que sea grepeable.

### Plantilla de diálogo (`wiki/dialogos/<slug>.md`)

```markdown
---
type: dialogo
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
raw: "[[../../raw/<archivo>]]"
stephanus: "<rango completo>"
fecha_dramatica:
fecha_composicion_estimada:
periodo: temprano | medio | tardío | disputado
autenticidad: aceptada | disputada
---

# <Título>

Resumen de la trama, el escenario dramático y la tesis o pregunta central que organiza el
diálogo.

## Interlocutores
- [[Personaje]] — rol en el diálogo

## Estructura (por Stephanus)
- 327A–328B — escena introductoria...

## Argumentos principales
- [[argumento]] — en qué tramo del diálogo aparece

## Ediciones
- Gredos, vol. ..., trad. ..., año ...

## Fuentes secundarias
- [[fuente]] — qué aporta sobre este diálogo

## Relacionados
- [[conceptos]], [[personajes]], [[lugares]], [[eventos]], [[mitos]], [[preguntas]]
```

### Plantilla de carta (`wiki/cartas/<slug>.md`)

```markdown
---
type: carta
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
raw: "[[../../raw/<archivo>]]"
stephanus: "<rango completo>"
destinatario:
autenticidad: aceptada | disputada | rechazada
---

# Carta <número romano>

Contexto histórico, destinatario, y resumen del contenido.

## Argumentos / contenido filosófico principal
- [[argumento]] o síntesis directa

## Debate sobre autenticidad
Qué dice la crítica sobre si es genuina.

## Fuentes secundarias
- [[fuente]]

## Relacionados
- [[...]]
```

### Plantilla de personaje (`wiki/personajes/<slug>.md`)

```markdown
---
type: personaje
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
nacimiento:
muerte:
lugar_nacimiento:
wikipedia: "<url>"
---

# <Nombre>

## Biografía
Breve biografía (2-4 frases) tomada de Wikipedia, con fecha/lugar de nacimiento y muerte si
se conocen. Esta sección es solo anclaje biográfico/histórico, no un sustituto de lectura
académica — citá que proviene de Wikipedia.

## Apariciones
- [[Diálogo]] (rango Stephanus) — rol / postura que defiende

## Posición filosófica atribuida
Síntesis de lo que efectivamente argumenta o representa en los diálogos donde aparece — esto
se construye a partir de la lectura de las fuentes primarias, no de Wikipedia.

## Relacionados
- [[...]]
```

### Plantilla de lugar (`wiki/lugares/<slug>.md`)

```markdown
---
type: lugar
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
wikipedia: "<url>"
---

# <Nombre del lugar>

## Descripción
Breve descripción (2-4 frases) tomada de Wikipedia — ubicación geográfica y contexto
histórico general.

## Apariciones
- [[Diálogo]] (rango Stephanus) — cómo o por qué aparece

## Relacionados
- [[personajes]], [[eventos]], [[instituciones]]
```

### Plantilla de institución (`wiki/instituciones/<slug>.md`)

```markdown
---
type: institucion
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
wikipedia: "<url>"
fundacion:
disolucion:
---

# <Nombre>

## Descripción
Breve descripción tomada de Wikipedia.

## Relación con Platón / apariciones
- [[Diálogo]] (rango Stephanus) — mención o relevancia
- [[personaje]] — miembros o figuras asociadas relevantes

## Relacionados
- [[...]]
```

### Plantilla de evento (`wiki/eventos-historicos/<slug>.md`)

```markdown
---
type: evento
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
wikipedia: "<url>"
fecha:
---

# <Nombre del evento>

## Descripción
Breve descripción tomada de Wikipedia — qué pasó, cuándo, por qué es relevante.

## Relevancia para Platón / apariciones
- [[Diálogo]] (rango Stephanus) — cómo se menciona o qué influencia tuvo
- [[personaje]] — participantes relevantes

## Relacionados
- [[...]]
```

### Plantilla de mito/alegoría (`wiki/mitos/<slug>.md`)

```markdown
---
type: mito
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
wikipedia: "<url>"
---

# <Nombre del mito/alegoría>

## Descripción breve
Breve descripción (Wikipedia) de qué es y en qué obra aparece.

## Ubicación
- [[Diálogo]] <rango Stephanus>

## Contenido y análisis
Síntesis del mito/alegoría a partir de la lectura primaria: qué dice, qué ilustra
filosóficamente, cómo se conecta con los argumentos del diálogo. Esto se construye de la
fuente primaria, no de Wikipedia.

## Interpretaciones
- [[autor]] — cómo lo interpreta
- [[fuente]] — qué aporta

## Relacionados
- [[conceptos]], [[argumentos]], [[personajes]]
```

### Plantilla de autor (`wiki/autores/<slug>.md`)

```markdown
---
type: autor
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# <Apellido, Nombre>

Comprensión sintetizada actual de su interpretación de Platón — es un resumen vivo, no un
log. Reescribilo a medida que llegan nuevas fuentes en vez de solo agregar.

## Fuentes
- [[fuente]] — qué aportó

## Open questions / contradicciones
- Anotá lo que quede sin resolver o donde las fuentes discrepen.

## Relacionados
- [[...]]
```

### Plantilla de concepto (`wiki/conceptos/<slug>.md`)

```markdown
---
type: concepto
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# <Sophrosyne>

Término griego original: **σωφροσύνη**. Traducción de Gredos: "sensatez" (puede variar
según el diálogo/traductor — anotarlo si difiere).

Comprensión sintetizada actual.

## Fuentes
- [[fuente]] o [[dialogo]] — qué aportó, con cita Stephanus si aplica

## Open questions / contradicciones
- ...

## Relacionados
- [[...]]
```

### Plantilla de pregunta (`wiki/preguntas/<slug>.md`)

```markdown
---
type: pregunta
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: abierta | inclinada | resuelta-para-mis-fines
---

# <Pregunta de investigación, formulada como pregunta>

Por qué importa esta pregunta / cómo encaja en la investigación más amplia del usuario.

## Posiciones candidatas
- Posición A ([[personaje]] o [[autor]]) — resumen, [[fuente]] o cita Stephanus
- Posición B ([[personaje]] o [[autor]]) — resumen, [[fuente]] o cita Stephanus

## Argumentos relevantes
- [[argumento]]

## Estado
Inclinación actual, si la hay, y por qué.
```

### Plantilla de argumento (`wiki/argumentos/<slug>.md`)

```markdown
---
type: argumento
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# <Nombre del argumento>

Enunciado en una línea de qué establece el argumento, con cita Stephanus si viene de un
diálogo.

## Premisas
1. ...
2. ...
3. Por lo tanto, ...

## Objeciones
- Objeción ([[fuente]], [[autor]] o [[personaje]]) — descripción
  - Réplica ([[fuente]], [[autor]] o [[personaje]]) — descripción, si existe

## Relacionados
- [[personajes]], [[conceptos]], [[preguntas]]
```

### Plantilla de trabajo propio (`wiki/trabajos/<slug>.md`)

```markdown
---
type: trabajo
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: esquema | borrador | enviado
---

# <Título de trabajo>

## Tesis
Una oración: qué argumenta este trabajo.

## Esquema
- Sección 1 — ...
- Sección 2 — ...

## Fuentes de apoyo
- [[fuente]]

## Argumentos de apoyo
- [[argumento]]

## Cuestiones abiertas
- Vacíos, objeciones no atendidas, secciones que necesitan más lectura.
```

### Plantilla de fuente secundaria (`wiki/fuentes/<slug>.md`)

```markdown
---
type: fuente
tags: []
created: YYYY-MM-DD
raw: "[[../../raw/<archivo>]]"
---

# <Título de la fuente>

Resumen de un párrafo: qué es esta fuente y por qué importa.

## Puntos clave
- Punto uno, con [[enlaces]] a diálogos/personajes/conceptos afectados, citando Stephanus
  cuando corresponda
- Punto dos
- ...

## Toca
- [[página de diálogo/personaje/concepto/autor]] — qué cambió ahí
```

## Flujos de trabajo

### Ingreso (por defecto: una fuente a la vez, involucrado en el proceso)

Cuando el usuario agrega un archivo a `raw/` y pide ingerirlo:

1. Leé la fuente completa y de forma exhaustiva — no un resumen a partir de unas pocas
   páginas ni de la introducción/contratapa. Cada diálogo o carta contenido en el volumen se
   lee entero antes de escribir su página. Si es un volumen Gredos con varios diálogos/cartas, identificá
   cada obra contenida y su rango de páginas dentro del archivo. **Ignorá las introducciones
   escritas por los traductores/editores** (tanto la introducción general del volumen como
   la introducción particular al comienzo de cada diálogo/carta) — no son texto de Platón y
   no se resumen como si lo fueran; el resumen y análisis se construyen del diálogo mismo.
   Las **notas al pie** de los traductores son la excepción: sí se tienen en cuenta (aclaran
   términos griegos, variantes textuales, referencias cruzadas) aunque tampoco sean texto de
   Platón — no se citan como si fueran el diálogo, pero informan la síntesis.
2. Dale al usuario un desglose completo antes de escribir nada:
   - Si es un volumen de diálogos/cartas: qué obras contiene, tesis central de cada una,
     interlocutores, lugares/instituciones/eventos/mitos que menciona o usa, conceptos que
     introduce o usa, argumentos específicos (premisas, objeciones, réplicas), y si alguna
     obra discute o responde a otra ya en `raw/` (aunque no esté ingerida todavía).
   - Si es fuente secundaria: su tesis, autor(es), a qué diálogos/pasajes Stephanus se
     refiere, y con qué otras fuentes o autores dialoga.
   - **Preguntá qué enfatizar** antes de escribir nada.
3. Escribí las páginas correspondientes:
   - Un volumen de diálogos/cartas → una página por obra en `wiki/dialogos/` o
     `wiki/cartas/`, más `wiki/personajes/` para cada interlocutor nuevo, y
     `wiki/lugares/`, `wiki/instituciones/`, `wiki/eventos-historicos/`, `wiki/mitos/` para cualquier
     lugar, institución, evento o mito/alegoría que aparezca y no tenga página todavía
     (buscá su artículo de Wikipedia para el ancla biográfica/descriptiva).
   - Fuente secundaria → `wiki/fuentes/<slug>.md` con la plantilla de arriba.
4. Creá o actualizá `wiki/conceptos/`, `wiki/preguntas/`, `wiki/argumentos/` para cualquier
   cosa sustantiva que la fuente aporte, citando Stephanus cuando la cita venga de un
   diálogo.
5. Actualizá cada página existente que la fuente toque — reescribí la síntesis, no solo
   agregues. Anotá explícitamente si la fuente nueva **contradice** una página existente.
   Si informa uno de los `wiki/trabajos/` del usuario, actualizalo también.
6. Agregá una entrada a `wiki/log.md`.
7. Contale al usuario qué páginas tocaste (lista corta), no un diff completo.

El usuario puede pedir "agrupá estas" para un lote específico — en ese caso procesá todas
las fuentes dadas con menos discusión por fuente, y dale un informe consolidado al final.
Esto es una excepción puntual, no el default.

### Consulta

1. Encontrá páginas candidatas grepeando contenido o listando carpetas relevantes.
2. Leé las páginas relevantes completas antes de responder.
3. Respondé citando páginas específicas de la wiki (y la fuente/Stephanus subyacente si
   aplica).
4. Si la respuesta es sustancial y reusable, preguntá si hay que archivarla como página
   nueva.

### Lint (cuando se pida, p. ej. "lintear la wiki")

Revisar y reportar:
- Contradicciones entre páginas nunca reconciliadas
- Afirmaciones desactualizadas que una fuente más nueva supera
- Páginas huérfanas sin enlaces entrantes
- Conceptos, lugares, instituciones o eventos mencionados repetidamente sin página propia
- Referencias cruzadas faltantes entre páginas claramente relacionadas
- Vacíos que podrían llenarse con una búsqueda web

Proponé arreglos; no reescribas partes grandes de la wiki sin confirmar antes.

## Formato de log (`wiki/log.md`)

```
## [YYYY-MM-DD] ingreso | <Título>
Tocadas: página1, página2, página3

## [YYYY-MM-DD] consulta | <pregunta breve>
Archivado como: nueva-página (si corresponde)

## [YYYY-MM-DD] lint
Hallazgos: N problemas (ver resumen en el chat)
```

## Reglas generales

- Nunca edites archivos bajo `raw/`.
- Nunca inventes fuentes ni afirmaciones — si no lo sabés, decilo y sugerí qué fuente lo
  respondería.
- Preferí reescribir la síntesis de una página en vez de agregar sin parar.
- Mantené `wiki/log.md` al día en cada acción que modifique la wiki.
- Este archivo cambia a medida que aprendemos qué funciona. Si el usuario corrige una
  convención, actualizalo en el mismo turno, no solo lo recuerdes verbalmente.
