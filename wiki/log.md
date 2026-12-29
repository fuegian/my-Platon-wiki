# Registro

Solo agregar. Las entradas más nuevas van al final. Formato: `## [YYYY-MM-DD] tipo | título`.

## [2026-07-07] setup
Inicializada la wiki de Platón: creado `CLAUDE.md`, `raw/`, `raw/assets/`, y las carpetas
de `wiki/` (dialogos, cartas, personajes, lugares, instituciones, eventos, mitos, autores,
conceptos, preguntas, argumentos, trabajos, fuentes, entidades).

## [2026-07-07] setup
Instalado poppler (pdftoppm/pdftotext/pdfinfo vía winget) porque no había forma de leer
contenido de PDF en este entorno. Encontrados 9 PDFs preexistentes de los volúmenes Gredos
en `raw/Dialogos Platón/` (subcarpeta dentro de `raw/`, no movidos). Verificado
título/editorial/año de cada uno leyendo portada y colofón (no el nombre de archivo
original) y renombrados según la convención Chicago-adaptada:
- Diálogos II (Gorgias, Menéxeno, Eutidemo, Menón, Crátilo; BCG 61) → `Platón - Diálogos II - Madrid, Gredos - 2008.pdf`
- Diálogos IX (Leyes, libros VII-XII; BCG 266) → `Platón - Diálogos IX - Madrid, Gredos - 1999.pdf`
- Diálogos VIII (Leyes, libros I-VI; BCG 265) → `Platón - Diálogos VIII - Madrid, Gredos - 1999.pdf`
- Diálogos VII (Dudosos, Apócrifos, Cartas; BCG 162) → `Platón - Diálogos VII - Madrid, Gredos - 2008.pdf`
- Diálogos IV (República; BCG 94) → `Platón - Diálogos IV - Madrid, Gredos - 1988.pdf`
- Diálogos I (Apología, Critón, Eutifrón, Ion, Lisis, Cármides, Hipias menor, Hipias mayor, Laques, Protágoras; BCG 37) → `Platón - Diálogos I - Madrid, Gredos - 1985.pdf`
- Diálogos VI (Filebo, Timeo, Critias; BCG 160) → `Platón - Diálogos VI - Madrid, Gredos - 1992.pdf`
- Diálogos V (Parménides, Teeteto, Sofista; BCG 117) → `Platón - Diálogos V - Madrid, Gredos - 1988.pdf`
- Diálogos III (Fedón, Banquete, Fedro; BCG 93) → `Platón - Diálogos III - Madrid, Gredos - 2008.pdf`

Nota: el año usado es el que figura en la línea de copyright (©) del ejemplar digitalizado;
varios volúmenes tuvieron ediciones/reimpresiones posteriores no reflejadas en ese año.

## [2026-07-07] ingreso | Diálogos I (Platón - Diálogos I - Madrid, Gredos - 1985.pdf)
Leídos de forma exhaustiva los 10 diálogos del volumen: Apología de Sócrates, Critón,
Eutifrón, Ion, Lisis, Cármides, Hipias Menor, Hipias Mayor, Laques y Protágoras. Se
detectaron y corrigieron (con verificación visual contra la imagen del PDF) dos tramos
donde el OCR había invertido el orden de una página par/impar dentro de un mismo spread
escaneado (en Cármides, Estéfano 153a/154a, y en Laques, 190d/191a); en ambos casos era
el mismo patrón de escaneo, sin pérdida real de contenido.

Tocadas — diálogos (`wiki/dialogos/`): apologia-de-socrates, criton, eutifron, ion, lisis,
carmides, hipias-menor, hipias-mayor, laques, protagoras.

Tocadas — personajes (`wiki/personajes/`): socrates, criton-personaje, eutifron-personaje,
ion-personaje, lisis-personaje, menexeno, hipotales, ctesipo, carmides-personaje, critias,
hipias, eudico, lisimaco, melesias, nicias, laques-personaje, protagoras-personaje,
prodico, alcibiades, calias, hipocrates, meleto, querefonte.

Tocadas — conceptos (`wiki/conceptos/`): sophrosyne, philia, andreia, kalon, arete,
hosiotes, sophia, enthousiasmos, metretike.

Tocadas — argumentos (`wiki/argumentos/`): dilema-de-eutifron, prosopopeya-de-las-leyes,
paradoja-del-mentiroso-voluntario, el-arte-de-medir, unidad-de-las-virtudes.

Tocadas — mitos (`wiki/mitos/`): mito-de-prometeo-y-epimeteo.

Tocadas — lugares (`wiki/lugares/`): atenas, delfos, esparta.

Tocadas — instituciones (`wiki/instituciones/`): sofistica.

Tocadas — eventos (`wiki/eventos/`): la-guerra-del-peloponeso, los-treinta-tiranos.

Convención nueva adoptada en este ingreso: los nombres de página de `wiki/conceptos/` para
términos griegos usan la transliteración latina como título/filename (p. ej. `sophrosyne`,
no "sensatez"); ver `CLAUDE.md` actualizado.

## [2026-07-07] ingreso | Diálogos II (Platón - Diálogos II - Madrid, Gredos - 2008.pdf)
Leídos de forma exhaustiva los 5 diálogos del volumen: Gorgias, Menéxeno, Eutidemo, Menón y
Crátilo (trad. Calonge, Acosta, Olivieri, Olivieri y Calvo respectivamente).

Tocadas — diálogos (`wiki/dialogos/`): gorgias-(dialogo), menexeno-(dialogo),
eutidemo-(dialogo), menon-(dialogo), cratilo-(dialogo).

Tocadas — personajes nuevos (`wiki/personajes/`): gorgias, polo, calicles, arquelao,
aspasia, pericles, eutidemo, dionisodoro, clinias, menon, anito, temistocles, aristides,
cimon, milciades, cratilo, hermogenes.

Tocadas — personajes actualizados: querefonte, alcibiades, ctesipo, criton, prodico,
lisimaco, melesias, protagoras, calias, eutifron, menexeno.

Tocadas — conceptos (`wiki/conceptos/`): physis, kosmos, eristike, protreptikos, anamnesis,
episteme, orthotes-onomaton, mimesis, eidos. Actualizado: sophrosyne.

Tocadas — argumentos (`wiki/argumentos/`): retorica-como-adulacion,
es-preferible-sufrir-injusticia-a-cometerla, no-pagar-el-castigo-es-peor-que-pagarlo,
el-derecho-del-mas-fuerte, contra-el-hedonismo-de-calicles, el-orador-como-ordenador-del-alma,
argumento-de-los-bienes-y-la-felicidad, busqueda-del-arte-regio, y las quince falacias
erísticas del Eutidemo (falacia-de-aprender-sabios-o-ignorantes,
falacia-de-la-muerte-de-clinias, falacia-de-la-imposibilidad-de-mentir,
falacia-de-la-imposibilidad-de-contradecir, falacia-conoces-todo-desde-antes-de-nacer,
falacia-los-buenos-son-injustos, falacia-de-queredemo-el-padre, falacia-del-perro-padre,
falacia-del-elboro-y-las-armas, falacia-del-oro-en-el-craneo-escita,
falacia-de-ver-y-ser-visto, falacia-de-hablar-callando, falacia-de-lo-bello-y-la-participacion,
falacia-de-lo-que-conviene-a-cada-artesano, falacia-del-zeus-patrio), paradoja-de-menon,
demostracion-de-la-anamnesis-con-el-esclavo, la-virtud-como-conocimiento,
conocimiento-vs-opinion-verdadera, el-nombre-como-instrumento-del-legislador,
argumento-de-los-dos-cratilos, argumento-del-legislador-falible,
argumento-contra-el-flujo-universal.

Tocadas — mitos (`wiki/mitos/`): mito-escatologico-del-gorgias.

Tocadas — lugares (`wiki/lugares/`): liceo. Actualizado: atenas.

Tocadas — eventos (`wiki/eventos/`): guerras-medicas, guerra-de-corinto. Actualizados:
la-guerra-del-peloponeso, los-treinta-tiranos.

Convención nueva adoptada en este ingreso (dos etapas): primero diálogo con slug simple y
personaje con sufijo `-personaje`; luego, a pedido del usuario, se invirtió a la forma
definitiva: **todo diálogo lleva el sufijo literal `-(dialogo)`** (sin excepción, incluidos
los de Diálogos I) y el **personaje homónimo nunca lleva sufijo**. Se migraron todos los
archivos y wikilinks preexistentes de Diálogos I y II a esta convención. Ver `CLAUDE.md`
actualizado, sección "Colisiones de nombre entre carpetas".

## [2026-07-07] ingreso | Diálogos III (Platón - Diálogos III - Madrid, Gredos - 2008.pdf)
Leídos de forma exhaustiva los 3 diálogos del volumen: Fedón (trad. Carlos García Gual),
Banquete (trad. M. Martínez Hernández) y Fedro (trad. E. Lledó Íñigo).

Tocadas — diálogos (`wiki/dialogos/`): fedon-(dialogo), banquete-(dialogo), fedro-(dialogo).

Tocadas — personajes nuevos (`wiki/personajes/`): fedon, equecrates, simmias, cebes,
apolodoro, critobulo, diotima, aristodemo, fedro, pausanias, eriximaco, aristofanes, agaton,
lisias, isocrates.

Tocadas — personajes actualizados: criton (corregido además un enlace roto preexistente:
"Critóbulo su hijo" apuntaba por error a la página de Hipócrates, el joven de Protágoras),
alcibiades (actualización mayor — su aparición más extensa del corpus), laques, carmides,
eutidemo.

Tocadas — conceptos nuevos (`wiki/conceptos/`): katharsis, soma-sema, aitia, eros, daimon,
theia-mania, psicagogia, pharmakon, dialectica. Reescritos a fondo (con las tres fuentes
integradas): eidos (ya no es "esbozo temprano", desarrollo metafísico pleno), kalon (Forma
de la Belleza), anamnesis (versión de Fedón y versión erótica de Fedro).

Tocadas — mitos (`wiki/mitos/`): mito-escatologico-del-fedon, mito-del-androgino,
mito-del-carro-alado, mito-de-theuth.

Tocadas — instituciones (`wiki/instituciones/`): simposio.

Tocadas — argumentos (`wiki/argumentos/`): argumento-de-los-contrarios,
argumento-de-la-reminiscencia-en-el-fedon, argumento-de-la-afinidad (con las objeciones de
Simmias y Cebes embebidas), la-segunda-navegacion, argumento-de-la-forma-inmanente,
refutacion-de-agaton, eros-como-deseo-de-inmortalidad, la-escalera-del-amor,
argumento-de-la-inmortalidad-por-automovimiento, critica-a-la-retorica-sin-dialectica.

Convención aplicada consistentemente: los tres diálogos usan el sufijo `-(dialogo)` desde
su creación (fedon-(dialogo).md, banquete-(dialogo).md, fedro-(dialogo).md); los personajes
homónimos Fedón y Fedro quedaron con slug simple sin necesidad de migración posterior.

Nota de mantenimiento: se detectó y corrigió que `fedon-(dialogo).md` nunca había enlazado
a `[[socrates]]` (faltaba en intro, Interlocutores y Relacionados) y que `socrates.md`
llevaba dos volúmenes enteros (Diálogos II y III) sin actualizar su lista de Apariciones —
quedó corregido y ahora lista los 18 diálogos.

## [2026-07-07] ingreso | Diálogos IV (Platón - Diálogos IV - Madrid, Gredos - 1988.pdf)
Leída de forma exhaustiva la *República* completa (10 libros, Stephanus 327a-621d; trad.
Conrado Eggers Lan, BCG 94). El PDF es un escaneo OCR de calidad notablemente inferior a los
volúmenes anteriores; además, el primer intento de extracción de texto quedó truncado antes
de las últimas ~320 líneas (justo el tramo final del mito de Er, Stephanus 616b-621d) por un
error de cálculo del total de líneas — se detectó, se corrigió la extracción, y se leyó el
tramo faltante directamente antes de escribir nada.

Tocadas — diálogo (`wiki/dialogos/`): republica-(dialogo).

Tocadas — personajes nuevos (`wiki/personajes/`): cefalo, polemarco, trasimaco, glaucon,
adimanto, leoncio.

Tocadas — personajes actualizados: lisias, socrates (agregada República a Apariciones),
laques y carmides (nota de reencuadre de andreia/sophrosyne).

Tocadas — conceptos nuevos (`wiki/conceptos/`): agathon, triparticion-del-alma, timocracia,
oligarquia, democracia, tirania. Reescritos integrando ambas etapas (aporía temprana +
reencuadre de República): andreia, sophrosyne, arete.

Tocadas — mitos (`wiki/mitos/`): alegoria-de-la-caverna, mito-de-er, mito-de-los-metales,
el-anillo-de-giges.

Tocadas — argumentos (`wiki/argumentos/`): el-gobernante-no-yerra-en-su-propio-interes,
la-injusticia-como-discordia, el-argumento-de-la-funcion-propia-del-alma (las tres etapas de
la refutación de Trasímaco), el-principio-de-especializacion,
el-argumento-de-las-cuatro-virtudes, el-argumento-del-principio-de-no-contradiccion,
argumento-del-conocimiento-opinion-e-ignorancia, el-simil-del-sol,
el-simil-de-la-linea-dividida, el-argumento-de-la-obligacion-filosofica-de-gobernar,
el-ciclo-de-decadencia-constitucional, la-prueba-de-la-experiencia,
la-prueba-del-placer-puro, la-prueba-numerica, la-bestia-policiforme,
la-teoria-de-los-tres-lechos.

Tensión anotada explícitamente (sin resolver, por indicación del propio corpus): la
tripartición del alma de República IV vs. la simplicidad del alma que exige el argumento de
afinidad del Fedón — ver también el mito del carro alado del Fedro como versión narrativa
alternativa de la misma tripartición.

## [2026-07-08] ingreso | Diálogos V (Platón - Diálogos V - Madrid, Gredos - 1988.pdf)
Leídos de forma exhaustiva los 4 diálogos del volumen: Parménides (trad. María Isabel Santa
Cruz), Teeteto (trad. A. Vallejo Campos), Sofista (trad. N. L. Cordero) y Político (trad.
María Isabel Santa Cruz), BCG 117. Corrección de registro: la entrada de setup del
2026-07-07 (no editada, por convención de solo-agregar) listaba este volumen con solo tres
diálogos (Parménides, Teeteto, Sofista) — en realidad contiene también el Político,
detectado recién al leer el contenido real del PDF. PDF nuevamente con OCR de calidad
deficiente (ABBYY FineReader).

Tocadas — diálogos (`wiki/dialogos/`): parmenides-(dialogo), teeteto-(dialogo),
sofista-(dialogo), politico-(dialogo).

Tocadas — personajes nuevos (`wiki/personajes/`): parmenides, zenon-de-elea,
cefalo-de-clazomenas, antifonte, pitodoro, aristoteles-tirano, euclides-de-megara,
terpsion, teodoro-de-cirene, teeteto, extranjero-de-elea, joven-socrates.

Tocadas — personajes actualizados: cefalo (nota de desambiguación con
cefalo-de-clazomenas), socrates (agregados los 4 diálogos de este volumen).

Tocadas — conceptos nuevos (`wiki/conceptos/`): chorismos, mayeutica, megista-gene,
eikon-eidolon-phantasma, paradeigma, symploke, basilike-techne, to-metrion. Reescritos a
fondo: eidos (agregadas las etapas de sistematización en República, autocrítica en
Parménides, y suavización ontológica en Sofista — ya son seis etapas documentadas),
episteme (integrado el examen exhaustivo del Teeteto), dialectica (agregada la práctica
extensa del método en Sofista/Político).

Tocadas — mitos (`wiki/mitos/`): mito-del-ciclo-cosmico.

Tocadas — argumentos (`wiki/argumentos/`): el-problema-de-la-participacion,
argumento-del-tercer-hombre, la-incognoscibilidad-de-las-formas-separadas,
la-aporia-de-las-formas-de-cosas-viles (Parménides); la-autorrefutacion-de-protagoras,
el-simil-de-la-tablilla-de-cera, el-simil-de-la-pajarera, los-tres-sentidos-de-logos
(Teeteto); el-parricidio-de-parmenides, la-teoria-de-los-generos-supremos,
el-argumento-del-discurso-falso (Sofista); la-superioridad-del-conocimiento-sobre-la-ley,
clasificacion-de-regimenes-en-el-politico (Político). Por indicación del usuario, las ocho
hipótesis de la segunda parte del Parménides NO se atomizaron en argumentos separados —
quedaron documentadas como tabla de conclusiones generales dentro de la página del diálogo.

Naming edge cases resueltos: cefalo-de-clazomenas (distinto del Céfalo de República),
extranjero-de-elea (personaje sin nombre propio), aristoteles-tirano (futuro Treinta
Tirano, para no chocar con el filósofo homónimo cuando se ingiera literatura sobre él).

## [2026-07-08] ingreso | Diálogos VI (Platón - Diálogos VI - Madrid, Gredos - 1992.pdf)
Leídos de forma exhaustiva los 3 diálogos del volumen: Filebo (trad. M.ª Ángeles Durán),
Timeo y Critias (trad. Francisco Lisi), BCG 160. PDF nuevamente con OCR de calidad
deficiente (ABBYY FineReader). Criterio de detalle calibrado con el usuario: máximo detalle
para contenido genuinamente argumentativo, consolidado para material puramente descriptivo/
técnico del Timeo (geometría de los elementos, fisiología) dentro de una sola página de
concepto o de la propia página del diálogo, en vez de atomizar cada pieza.

Tocadas — diálogos (`wiki/dialogos/`): filebo-(dialogo), timeo-(dialogo),
critias-(dialogo) (este último, diálogo incompleto — se corta a mitad de frase en 121c).

Tocadas — personajes nuevos (`wiki/personajes/`): filebo, protarco, timeo-de-locros,
hermocrates, critias-el-viejo (narrador de Timeo/Critias, distinto del Critias de
Cármides según el propio texto — ver más abajo).

Tocadas — personajes actualizados: critias (nota de identidad + enlace a la pregunta
abierta), socrates (agregados los 3 diálogos de este volumen), calias (mención como padre
de Protarco en Filebo), gorgias (mención en Filebo).

Tocadas — pregunta nueva (`wiki/preguntas/`): quien-es-critias-en-timeo-critias — el
propio Timeo (20d-21d) distingue genealógicamente a "Critias el abuelo" (receptor directo
del relato de Solón) del Critias narrador (su nieto); se investigó en fuentes web si este
narrador es el mismo Critias del Cármides/Treinta Tiranos — hallazgo: es un debate
académico real y sin consenso desde que Burnet lo cuestionó por primera vez en 1914, así
que se documentó como pregunta abierta con ambas posiciones en vez de resolverlo
editorialmente.

Tocadas — conceptos nuevos (`wiki/conceptos/`): peras-apeiron (Filebo), demiurgo, khora,
ananke, eikos-logos, teoria-geometrica-de-los-elementos (Timeo, consolidada según el
criterio de detalle acordado). Actualizados: to-metrion (la medida pasa de principio
metodológico en Político a primer elemento de la jerarquía del bien en Filebo),
mito-de-prometeo-y-epimeteo (reutilización del mismo material mítico con función
metodológica en Filebo, distinta de la ético-política de Protágoras),
triparticion-del-alma (localización corporal de las tres partes en Timeo 69a-72d).

Tocadas — mitos (`wiki/mitos/`): atlantida (extenso — geografía, genealogía dinástica,
urbanismo, organización militar y legal; discutido si corresponde a `mitos/` o `lugares/`
dado que Critias insiste en su historicidad — se optó por `mitos/` por su función
narrativa y filosófica, análoga a otros grandes relatos platónicos).

Tocadas — argumentos (`wiki/argumentos/`): el-argumento-de-autosuficiencia,
la-distincion-placeres-verdaderos-y-falsos, el-argumento-genesis-ousia-contra-el-placer,
la-jerarquia-final-de-bienes (Filebo); el-argumento-causal-teleologico-del-cosmos,
el-argumento-de-unicidad-del-cosmos, la-enfermedad-moral-como-involuntaria (Timeo).

Bugs menores corregidos (pre-existentes, detectados al grepear el volumen nuevo): enlaces
"gorgias-personaje" (debía ser "gorgias") en fedon-(dialogo).md ya corregido antes,
reaparecidos por error propio en protarco.md y filebo-(dialogo).md, corregidos; enlace
"menexeno-personaje" (debía ser "menexeno") en fedon-(dialogo).md, error
preexistente de una sesión anterior, corregido ahora al detectarlo.

## [2026-07-08] convención | carpetas y sufijos para dudosos/apócrifos/cartas
A pedido del usuario, se crean carpetas propias `wiki/dialogos-dudosos/` y
`wiki/dialogos-apocrifos/` (antes CLAUDE.md decía que irían en `wiki/dialogos/` con
`autenticidad: disputada`) y se establece que el sufijo de desambiguación varía según
categoría exacta: `-(dialogo)` / `-(dialogo-dudoso)` / `-(dialogo-apocrifo)` / `-(carta)`.
CLAUDE.md actualizado en la sección "Estructura de carpetas" y "Colisiones de nombre entre
carpetas".

## [2026-07-08] ingreso | Diálogos VII (Platón - Diálogos VII - Madrid, Gredos - 2008.pdf)
Leídas de forma exhaustiva las 12 obras dudosas/apócrifas y las 13 Cartas del volumen
"Dudosos, Apócrifos, Cartas" (BCG 162, trad. Juan Zaragoza —dudosos y cartas— y Pilar
Gómez Cardó —apócrifos—). A diferencia de volúmenes anteriores, el PDF es un ebook
(calibre), no un escaneo OCR — texto limpio. Corrección de alcance a mitad de la lectura:
el primer sondeo del índice no había detectado Alcibíades I y Alcibíades II (al principio
del volumen, antes de Hiparco) — el volumen tiene 12 piezas dudosas/apócrifas, no 10.
Clasificación (Souilhé, recogida por la edición): **dudosos** — Alcibíades II, Hiparco,
Minos, Téages, Clitofonte; **apócrifos** — Alcibíades I (pese a que Souilhé no lo incluía
en ninguna lista, la mayoría de la crítica moderna sí lo considera apócrifo), Definiciones,
Sobre la virtud, Demódoco, Sísifo, Erixias, Axíoco.

Un agente de lectura resumió preguntando por internet si el narrador de Timeo/Critias es
el mismo Critias del Cármides — eso ya se había resuelto en la entrada de Diálogos VI; acá
no se repitió esa investigación.

Tocadas — diálogos dudosos (`wiki/dialogos-dudosos/`): alcibiades-ii-(dialogo-dudoso),
hiparco-(dialogo-dudoso), minos-(dialogo-dudoso), teages-(dialogo-dudoso),
clitofonte-(dialogo-dudoso) (este último termina sin que Sócrates responda — único caso
del corpus).

Tocadas — diálogos apócrifos (`wiki/dialogos-apocrifos/`): alcibiades-i-(dialogo-apocrifo),
sobre-la-virtud-(dialogo-apocrifo), demodoco-(dialogo-apocrifo), sisifo-(dialogo-apocrifo),
erixias-(dialogo-apocrifo), axioco-(dialogo-apocrifo), definiciones-(dialogo-apocrifo) (por
indicación del usuario, transcripción completa del léxico —~200 entradas— cotejada entrada
por entrada contra ocho conceptos ya existentes: sophrosyne, andreia, arete, sophia,
philia, eros, hosiotes, episteme — todos actualizados con nota de coincidencia/diferencia).

Tocadas — cartas (`wiki/cartas/`): las trece, Carta I a Carta XIII. Carta VII (la más
extensa) con desarrollo completo: autobiografía política de Platón, digresión filosófica
sobre por qué no existe tratado escrito de su filosofía (esquema de "los cinco"), fórmula
filósofo-rey citada como autocita de República. Carta I y XIII marcadas como las más
dudosas del corpus; Carta VII como la más defendida como genuina.

Tocadas — personajes nuevos (`wiki/personajes/`): demodoco, teages, clitofonte,
hiparco-tirano, minos-mitico, sisifo, erixias, erasistrato, axioco (los tres últimos
renombrados durante la sesión: se habían creado por error con sufijo `-personaje`,
convención superada — corregidos a nombre plano y todas las referencias cruzadas
actualizadas); dion, dionisio-i, dionisio-ii, arquitas-de-tarento, espeusipo, heraclides,
teodotes, hermias-de-atarnea, erasto, corisco, eufreo, perdicas-iii.

Tocadas — personajes actualizados: alcibiades (Alcibíades I y II), clinias (confirmación
de Axíoco ya ingerido), critias (aparición en Erixias, confirmación genealógica por Carta
VII de su parentesco con Platón), socrates (los 12 diálogos de este volumen; no
aparece en las Cartas).

Tocadas — conceptos actualizados: daimon (desarrollo extenso en Téages), protreptikos
(crítica interna en Clitofonte), eros (confirmación cruzada en Téages; distinción de
*agápēsis* en Definiciones), hosiotes, sophrosyne, andreia, arete, sophia, philia,
episteme (notas de cotejo con Definiciones), basilike-techne (retomado en Téages),
mito-de-theuth (contraparte no mítica en Carta VII).

Tocadas — argumentos actualizados: el-argumento-de-la-obligacion-filosofica-de-gobernar y
es-preferible-sufrir-injusticia-a-cometerla (ambos confirmados como autocita en Carta VII).

Bug propio corregido durante la sesión: tres personajes creados con sufijo `-personaje`
(erixias-personaje, sisifo-personaje, axioco-personaje) pese a que sus diálogos ya llevan
sufijo categorizado propio — no había colisión que lo justificara. Renombrados a
erixias.md, sisifo.md, axioco.md; todas las referencias cruzadas corregidas por
find/replace.

## [2026-07-08] ingreso | Diálogos VIII (Platón - Diálogos VIII - Madrid, Gredos - 1999.pdf) — PARCIAL
Leídos de forma exhaustiva los Libros I a VI de Leyes (BCG 265, trad. Francisco Lisi —
confirmado por búsqueda web, no aparecía con claridad en el texto extraído). Ebook limpio,
no OCR. Leyes es UN solo diálogo continuo (confirmado: mismos tres interlocutores sin
cambio de escena a lo largo de los 6 libros), publicado por Gredos en dos volúmenes
físicos — este (I-VI) y Diálogos IX (VII-XII, no ingerido todavía). Por eso
`wiki/dialogos/leyes-(dialogo).md` se escribe ya pero se marca explícitamente como
PARCIAL: deberá reescribirse por completo (no solo ampliarse) cuando se ingiera Diálogos
IX.

Tocadas — diálogo (`wiki/dialogos/`): leyes-(dialogo) (parcial, Libros I-VI).

Tocadas — personajes nuevos (`wiki/personajes/`): clinias-de-creta (desambiguado del
Clinias ya existente —joven ateniense de Eutidemo/Axíoco— con gentilicio, mismo patrón que
Céfalo/Céfalo de Clazómenas), megilo.

Tocadas — personajes actualizados: clinias (nota de desambiguación cruzada).

Tocadas — conceptos nuevos (`wiki/conceptos/`): khoreia, teatrocracia (término acuñado en
Libro III 700a-701b, aunque el problema ya está presente sin nombre en Libro II),
dios-es-la-medida-de-todas-las-cosas (respuesta teológica explícita a Protágoras),
el-preambulo-legislativo, las-dos-igualdades.

Tocadas — argumentos nuevos (`wiki/argumentos/`): el-simil-del-titiritero,
el-argumento-de-la-mezcla-constitucional, el-argumento-del-tirano-joven (con nota crítica
de Hackforth sobre posible referencia velada a Hiparino, hijo de Dión, no a Dionisio II
directamente), el-numero-5040.

Tocadas — actualizadas: symploke (aplicación matrimonial concreta en Leyes VI 773a-d),
minos-(dialogo-dudoso) (comparación textual directa Zeus-Minos entre Leyes I y Minos,
señalada por la propia edición), republica-(dialogo) (Leyes se autodescribe como "segunda
mejor ciudad" frente a la comunidad de bienes de República), timeo-(dialogo) y atlantida
(el diluvio de Leyes III comparte familia mítica explícita, citada por la propia edición,
con el cataclismo de Timeo/Critias), carta-vii-(carta) (el argumento del tirano joven como
"la referencia más clara en todo el tratado" a la fórmula filósofo-rey).

Pendiente: completar Leyes con Diálogos IX (Libros VII-XII) cuando se ingiera.

## [2026-07-08] ingreso | Diálogos IX (Platón - Diálogos IX - Madrid, Gredos - 1999.pdf)
Leídos de forma exhaustiva los Libros VII a XII de Leyes (BCG 266, trad. Francisco Lisi,
mismo traductor que Diálogos VIII, confirmado directamente en el texto esta vez). Ebook
limpio. Con esto, Leyes queda COMPLETO — `wiki/dialogos/leyes-(dialogo).md` fue reescrita
por completo (no solo ampliada, como se había anticipado) para cubrir los 12 libros como
un único diálogo continuo.

Tocadas — diálogo (`wiki/dialogos/`): leyes-(dialogo) (reescritura completa, ya no
parcial).

Tocadas — conceptos nuevos (`wiki/conceptos/`): la-educacion-matematica-universal
(tercera función de las matemáticas en el corpus, tras Menón/anamnesis y República VII/
currículo del filósofo-rey — esta vez educación cívica universal), dano-vs-culpa (Libro
IX, concilia parcialmente "nadie es malo voluntariamente" con penas graduadas).

Tocadas — argumentos nuevos (`wiki/argumentos/`): el-argumento-del-tabu-del-incesto
(Libro VIII), el-argumento-cosmologico-de-leyes-x (el más elaborado de toda la obra: el
alma como autokinesis, misma doctrina que Fedro 245c-246a pero con función distinta según
crítica citada por la edición), el-respeto-a-los-padres (Libro XI, "estatuas vivientes").

Tocada — institución nueva (`wiki/instituciones/`): el-consejo-nocturno (cierre de toda
la obra platónica; ya prefigurado como "correccional" desde el Libro X, según nota
explícita de la edición sobre la ubicación física compartida y la supervisión exclusiva
de sus miembros).

Tocada — pregunta nueva (`wiki/preguntas/`): la-tension-entre-leyes-viii-y-el-eros-de-
banquete-y-fedro — el rigorismo sexual de Leyes VIII (ideal de abolición total del sexo
extramatrimonial) contrasta marcadamente con el tratamiento del eros en Banquete/Fedro;
las notas de la propia edición documentan el trasfondo histórico-legal sin comentar ni
resolver la tensión doctrinal — queda abierta.

Tocadas — actualizadas: unidad-de-las-virtudes (retomada institucionalmente por el
Consejo Nocturno: al ciudadano común le basta la opinión correcta, el Consejo debe dar la
definición de la unidad), no-pagar-el-castigo-es-peor-que-pagarlo (desarrollo
institucional concreto en Leyes IX), eros (nota de la tensión con Leyes VIII).

Bug de wiki detectado por el usuario y corregido (no relacionado con el ingreso): dos
archivos vacíos (platon.md, republica-(dialogo).md) en la raíz del vault, fuera de
wiki/, generando nodos fantasma en el grafo de Obsidian — borrados tras confirmación.

## [2026-07-08] lint
A pedido del usuario: pausa de ingesta, pase de pulido general.

Estructura: borradas carpetas vacías wiki/autores, wiki/entidades, wiki/fuentes,
wiki/trabajos (nunca usadas — no se ingirió fuente secundaria ni hay trabajos propios
todavía). Renombrada wiki/eventos → wiki/eventos-historicos (4 archivos movidos,
CLAUDE.md actualizado en todas sus menciones a la carpeta).

Lint mecánico sobre las ~330 páginas de la wiki (script propio vía PowerShell, no
agentes): extracción de todos los wikilinks y comparación contra los archivos reales.

Hallazgos: 12 enlaces rotos reales (aparte de falsos positivos de rutas a `raw/`).
Corregidos: 3 referencias a `[[carta-vii]]` sin sufijo (escritas antes de que Carta VII
existiera) en la-aporia-de-las-formas-de-cosas-viles.md, orthotes-onomaton.md,
parmenides-(dialogo).md → `[[carta-vii-(carta)]]`; enlace fantasma
`[[la-necesidad-del-consejo-nocturno]]` en el-consejo-nocturno.md (nunca creado, se
simplificó la referencia); formato de dos menciones en log.md
(`[[gorgias-personaje]]`, `[[menexeno-personaje]]`) que generaban nodos fantasma en
Obsidian, igual que el bug de la raíz del vault — reformateadas sin corchetes dobles.

Páginas nuevas creadas para resolver enlaces rotos: platon (personaje, autorreferencial
— aparece en Apología 34a/38b, Fedón 59b, Carta VII), kolakeia (concepto, Gorgias
462b-466a), delos (lugar, Fedón 58a-c), filistion, pisistrato, hipias-tirano (con nota de
desambiguación explícita respecto de hipias, el sofista — mero homónimo),
harmodio-y-aristogiton, radamanto.

Huérfanas: solo carta-xi-(carta) (sin ningún enlace entrante) — corregido agregando
referencia desde leyes-(dialogo).md.

Frontmatter: sin problemas — type/created/updated consistentes en todas las páginas
tipadas.

Convención de sufijos (-(dialogo), -(dialogo-dudoso), -(dialogo-apocrifo), -(carta),
personajes sin sufijo): sin violaciones en ningún archivo de ninguna carpeta, incluidos
los de Diálogos I-II escritos antes de fijarse la convención final.

Resultado final: 0 enlaces rotos, 0 páginas huérfanas.

Pendiente (explícitamente pospuesto por el usuario): revisión de las preguntas abiertas
existentes (quien-es-critias-en-timeo-critias, la-tension-entre-leyes-viii-y-el-eros-de-
banquete-y-fedro) para ver si hay pistas no usadas dentro de lo ya ingerido.

Con Leyes completo, quedan ingeridos los 9 volúmenes de Diálogos de la edición Gredos
(Diálogos I-IX). Pendiente evaluar si hay más fuentes primarias por ingerir (Epigramas u
otras obras menores no cubiertas por esta colección) o pasar a fuentes secundarias.

## [2026-07-12] lint | lugares de nacimiento de personajes
A pedido del usuario: revisión del campo `lugar_nacimiento` de las 107 páginas de
`wiki/personajes/`, enlace de cada personaje con su lugar de nacimiento, y creación de
página propia para todo lugar de nacimiento que no la tuviera. Trabajo dividido en cuatro
agentes en paralelo (creación de lugares nuevos + tres lotes de edición de personajes).

Creadas 26 páginas nuevas en `wiki/lugares/`: tebas, mileto, quios, tarento, escepsis,
siracusa, eubea, fliunte, megara, creta, elide, elea, clazomenas, mantinea, locros,
leontinos, atarnea, efeso, larisa, acragante, abdera, macedonia, ceos, farsalia, cirene,
calcedonia — todas con link y descripción verificados contra Wikipedia. Casos donde el
slug real de Wikipedia en español difiere del nombre griego/clásico usado como filename
(anotado explícitamente en cada página, no solo en el frontmatter): elea → artículo real es
"Velia"; atarnea → "Atarneo"; farsalia → "Farsala" (Farsalia en Wikipedia es el poema de
Lucano); calcedonia → "Calcedón" (Calcedonia es el mineral); acragante → "Agrigento" (sin
artículo propio para el nombre griego antiguo).

Enlazados con `[[wikilink]]` (en Biografía, donde el texto ya mencionaba el gentilicio/
origen, y en Relacionados) los personajes cuyo `lugar_nacimiento` corresponde a un lugar
existente o nuevo: 57 con Atenas (incluidos los nacidos en demos áticos — Falero,
Cidatenón, Anagirunte, Estiria, Alopece, Peania, Mirrinunte, Sunio, Píteo, Acarnas,
Aixone — que no reciben página propia por ser subdivisiones de la propia Atenas), 1 con
Esparta (Megilo), y el resto repartidos entre las 26 páginas nuevas.

Completado `lugar_nacimiento: "Atenas"` en `eudico.md` (estaba vacío en el frontmatter pese
a que el cuerpo ya afirmaba "Ateniense, hijo de Apemanto..." — dato tomado de la propia
página, no inventado). Dejados sin enlazar, por no tener lugar de nacimiento conocido ni
en frontmatter ni en el cuerpo: arquelao, eudico (el resto de datos, no el lugar ya
resuelto), erasistrato, eutifron, filebo.

`updated: 2026-07-12` en las ~102 páginas de personaje tocadas y en las 26 páginas de
lugar nuevas.

## [2026-07-12] consulta | por qué Sócrates no aparecía enlazado a episteme
El usuario notó que `socrates.md` no enlazaba `episteme.md` pese a que Sócrates desarrolla
la distinción episteme/orthé doxa en Menón, República y Teeteto. Corregido: agregado un
párrafo en "Posición filosófica atribuida" de `socrates.md` sobre esa distinción, y
enlace cruzado en ambas direcciones (`socrates.md` ↔ `episteme.md`).

## [2026-07-12] lint | referencias cruzadas faltantes entre diálogos/cartas y conceptos-argumentos-lugares-mitos-instituciones
A partir del hallazgo anterior, corrida de un script (Node, ad hoc) sobre las 356 páginas
de la wiki para detectar el mismo patrón de forma sistemática: páginas de
`conceptos/argumentos/lugares/mitos/instituciones` que enlazan a un diálogo o carta como
fuente, sin que ese diálogo/carta enlace de vuelta en ningún lugar de su propio archivo.
Encontrados 205 enlaces faltantes en 39 páginas de `wiki/dialogos/`, `wiki/dialogos-dudosos/`
y `wiki/cartas/`. Corregidos todos agregando los wikilinks faltantes a la sección
Relacionados de cada página afectada (sin reescribir prosa existente) y actualizando su
`updated:` a 2026-07-12.

Tocadas: republica-(dialogo), protagoras-(dialogo), gorgias-(dialogo), eutidemo-(dialogo),
banquete-(dialogo), parmenides-(dialogo), apologia-de-socrates-(dialogo), politico-(dialogo),
sofista-(dialogo), fedro-(dialogo), cratilo-(dialogo), leyes-(dialogo),
teages-(dialogo-dudoso), carmides-(dialogo), criton-(dialogo), eutifron-(dialogo),
fedon-(dialogo), filebo-(dialogo), hipias-mayor-(dialogo), hipias-menor-(dialogo),
ion-(dialogo), laques-(dialogo), lisis-(dialogo), menexeno-(dialogo), menon-(dialogo),
minos-(dialogo-dudoso), teeteto-(dialogo), timeo-(dialogo), critias-(dialogo),
carta-i-(carta), carta-ii-(carta), carta-iii-(carta), carta-iv-(carta), carta-vi-(carta),
carta-vii-(carta), carta-viii-(carta), carta-ix-(carta), carta-xii-(carta),
carta-xiii-(carta).

Verificado con el mismo script tras los arreglos: 0 enlaces asimétricos restantes, 0
páginas huérfanas (salvo `log.md`, que no cuenta como página de contenido).

Pendiente, no cubierto por este lint: chequeo simétrico equivalente para
`personajes/` y `autores/` como fuente (el script solo evaluó
conceptos/argumentos/lugares/mitos/instituciones como origen), y una revisión más fina de
si cada enlace agregado merece prosa explicativa en vez de quedar como link suelto.

## [2026-12-28] ingreso | Diálogos VII — obras omitidas: Los rivales y Sobre lo justo
Corrección de la entrada del 2026-07-08: el volumen contiene 14 piezas dudosas/apócrifas, no
12. Se habían omitido Los rivales (dudoso, 132A–139A, trad. Juan Zaragoza) y Sobre lo justo
(apócrifo, 372A–375D, trad. Pilar Gómez Cardó). Ambas leídas completas, con sus notas.
Cotejados los índices o portadas de los nueve volúmenes contra las páginas de la wiki: no
falta ninguna otra obra. Epínomis no está en ninguno de los nueve archivos.

Creadas: los-rivales-(dialogo-dudoso), sobre-lo-justo-(dialogo-apocrifo),
el-filosofo-como-pentatlo, la-injusticia-como-ignorancia-del-momento-oportuno.

Tocadas con contenido: sophrosyne, basilike-techne, sophia, to-metrion,
unidad-de-las-virtudes, delfos, socrates.

Tocadas solo con enlaces en Relacionados: dano-vs-culpa, busqueda-del-arte-regio, el-principio-de-especializacion, el-arte-de-medir, paradoja-del-mentiroso-voluntario, la-enfermedad-moral-como-involuntaria, la-virtud-como-conocimiento, carmides-(dialogo), eutidemo-(dialogo), politico-(dialogo), republica-(dialogo), menon-(dialogo), gorgias-(dialogo), criton-(dialogo), protagoras-(dialogo), hipias-menor-(dialogo), leyes-(dialogo), hiparco-(dialogo-dudoso), teages-(dialogo-dudoso), clitofonte-(dialogo-dudoso), minos-(dialogo-dudoso), alcibiades-ii-(dialogo-dudoso), sobre-la-virtud-(dialogo-apocrifo), erixias-(dialogo-apocrifo).
