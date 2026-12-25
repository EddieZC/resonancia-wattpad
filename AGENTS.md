# MEMORIA DEL PROYECTO — RESONANCIA

## Qué es este repositorio

Bóveda de Obsidian (`.obsidian/`) con la novela **"RESONANCIA: El Último Asiento
Frente a la Arena"**, una novela ligera en español con estilo anime/Wattpad
(ciencia ficción, romance lento, drama adolescente, comedia slice-of-life,
misterio galáctico y acción progresiva).

No hay código: solo Markdown, imágenes de referencia y la biblia narrativa.
La carpeta `BIBLIA DE LA NOVELA` es la fuente de verdad. Los capítulos están
organizados en carpetas por arco.

## Estructura

- `BIBLIA DE LA NOVELA/` → 00 cómo usar · 01 concepto y tono · 02 personajes 
  principales · 03 secundarios · 04 mundo/Arena/Resonancia · 05 resumen de arcos
  · 06 índice de capítulos · 07 guía para generar capítulos con IA ·
  08 continuidad y pendientes.
- `ARCO 1 … ARCO 10/` → capítulos en Markdown, un archivo por capítulo.
- `Utilidades/` → scripts de QA: `auditar-duplicados.ps1` (detecta calcos y
  desajustes de formato) y `contar-palabras.ps1` (recuentos y sincronía con
  `09`). Ejecutar el primero **antes** de dar por publicado un capítulo.
- `PLAN DE REVISION E IMPLEMENTACION - ARCOS 1 A 4.md` y
  `CORRECCIONES ARCO 1.md` ya no están en el repo; sus decisiones vigentes
  quedaron congeladas en `08` §8 y `04`.
- Imágenes PNG sueltas en la raíz (referencias visuales).

## Canon esencial

- **Ren Aizaki (18)**: reservado, observador, evita destacar; sabe pelear y
  oculta su nivel. Resonancia anómala (lectura bloqueada). Su frase guía:
  "Si lo hago grande, luego esperan que lo repita." Nunca debe volverse
  arrogante ni presumido.
- **Aoi Kanzaki (18)**: amiga de infancia, frontal, cariñosa y mandona,
  perceptiva; lee emociones y detecta mentiras. Celosa por miedo, no por orgullo.
  Entra a la casa de Ren sin tocar y usa la ventana.
- **Lyra (~18-19)**: alienígena observadora, curiosa, directa, socialmente
  torpe; no entiende costumbres humanas (no sabe fumar). Oculta información por
  un bloqueo. Compatibilidad anómala con Ren, superior a todo registro.
- **Familia**: Takumi (padre, "Control antes que fuerza"), Miyako (madre, centro
  emocional), Yui (13, hermana gamer y sarcástica). Son el ancla humana.
- **Secundarios**: Mika (mejor amiga de Aoi, humana seleccionada, alivio
  cómico; molesta a Ren pero es leal a Aoi), Haru Senda (genio gamer), Daichi y
  Mateo (combatientes humanos), madre/abuela de Aoi, representante enmascarado
  de la Arena.
- **Mundo**: la Tierra es Civilización Emergente Nivel 0. La Luna es una
  fortaleza artificial que guarda el Corazón del Meteorito. La Arena no es un
  torneo: evalúa y, en secreto, busca al sucesor del Último Observador. La
  Resonancia nace de voluntad, emoción, experiencia, instinto, decisiones y
  vínculos; siempre tiene un costo.
- **Estructura**: 10 arcos / 88 capítulos / 4 sagas, con epílogo que abre una
  secuela en la Universidad Intergaláctica de Resonancia.

## Canon congelado (Fase 0 de revisión, arcos 1–4)

Decisiones tomadas y **cerradas**. El detalle está en `08` §8 y `04`. No
reabrir sin registrar el motivo.

- **Llavero**: desde el festival (cap. 7), Aoi conserva el gato y Ren la
  estrella. En el cap. 31 hay un traspaso explícito en página: Ren devuelve la
  estrella a Aoi y Aoi le presta el gato. Desde entonces (cap. 32 en adelante),
  Ren lleva el gato y Aoi la estrella.
- **Título del cap. 16**: "La Derrota que Duele de Verdad" (la primera derrota
  ya fue la de Daichi, cap. 13). Actualizado en `05`, `06`, `09` y en el nombre
  del archivo.
- **Comillas**: siempre rectas `"`. Las tipográficas `“ ”` quedan prohibidas.
- **Chat**: un solo formato, `**Nombre:** _texto_`.
- **Separadores**: `---` entre capítulos y tras el encabezado; `***` entre
  escenas dentro de un capítulo. Guion corto `-` en los encabezados, nunca
  raya (normalizado en los 32 capítulos el 23/12/2026).
- **Mensajes de sistema**: en bloque, sueltos y en negrita `**"…"**` en
  todos los arcos (arcos 2–3 normalizados el 23/12/2026); los comentarios de
  público o foro y las citas van en comillas rectas sin negrita.
- **Números**: coma decimal (`0,9 %`) y siempre espacio antes de `%`.
- **POV**: el cap. 24 es la única excepción registrada (Lyra y el consejo), y
  queda anotado en `04` y `08`.
- **Calendario**: Día absoluto 1 = lunes; Arena Día 1 = sábado;
  `Arena Día N = Día absoluto N + 12`. Ver `08` §9.
- **Plano de la Arena**: "anillo N" para las gradas (menor = más cerca del
  centro), "piso N" para la estructura bajo las gradas. Nunca usar "nivel"
  para las dos cosas. Ver `04` §EL PLANO DE LA ARENA.
- **Densidad de estilo**: techos medibles en `07` (p. ej. "Como si…" ≤ 2,5
  por capítulo; 0 bloques de diálogo de 3+ líneas repetidos). Se corrigen
  capítulo por capítulo al revisar o ampliar cada uno; no hay pasada global.
- **Decisiones del 23/12/2026** (ver `08` §6 y §8): las 3:07 a.m. (cap. 4) y
  las 3:47 a.m. (cap. 2) son la misma señal (el sondeo de evaluación de la
  Arena; se paga en el cap. 15, «Aoi También Fue Seleccionada»); los tres
  satélites del cap. 2 dejan de transmitir por la naturaleza de la Luna (se
  aclara en el cap. 26). Nombres fijados: Chinatsu Kanzaki (madre de Aoi),
  Sumire Kanzaki (abuela) y Casa Veyra (facción de Lyra). Aprobados también:
  la historia del Primer Observador («El que contuvo el Vacío») y las reglas
  de la Resonancia Total y costos del Vacío («La puerta y la cuenta»), con sus
  opciones recomendadas; ver `04` §AMPLIACIÓN CANÓNICA y `08` §8.

## Reglas de escritura

- Tercera persona limitada centrada en Ren; cambios de POV solo si aportan.
- **Longitud (decisión del autor del 23/12/2026, `08` §8):** todo capítulo
  nuevo (arcos 5–10) o corregido en revisión debe quedar dentro de su rango:
  **capítulo normal 2000–2500 palabras**; importante 2500–3200; final de arco
  3000–4000; prólogo 1000–1800; epílogo 1200–2200. Sigue siendo referencia de
  ritmo, no cuota: no se rellena para llegar a una cifra.
- No es retroactivo: los capítulos 1–32 ya publicados conservan su conteo
  actual (incluidos los que están por debajo de 2000 o por encima de 2500).
  Si alguno se corrige, la versión corregida debe quedar en el rango vigente
  que le corresponda. La excepción D11–D12 del cap. 9 (`08` §8) queda como
  decisión histórica.
- Los 56 prompts pendientes de los arcos 5–10 llevan ya la cifra nueva en su
  línea `Extensión objetivo` y en el checklist; los 8 prompts ejecutados del
  Arco 4 (`_prompts/ejecutados/`) se conservan como registro histórico.
- Diálogos rápidos y con voz propia; descripciones cinematográficas; frases
  cortas para impacto; humor natural; cierre con gancho (no solo "Continuará").
- Cada capítulo debe cumplir al menos 3 objetivos: avanzar trama, desarrollar
  personaje, mostrar regla del mundo, fortalecer vínculos, generar misterio,
  preparar conflicto o resolver algo previo.
- El romance crece lento y no se resuelve antes del final; el triángulo
  Ren/Aoi/Lyra no es el centro de la historia.
- Toda pelea cuenta algo; Ren gana por observación, patrones, estrategia y
  control, no por gritar más fuerte.
- No revelar todos los misterios pronto: cada respuesta abre otra pregunta.
- Respetar la personalidad de cada personaje (no hacer a Aoi sumisa, a Takumi
  hablador, a Miyako despistada, a Yui inútil).

## Estado actual (revisado)

- Biblia completa (00–09). El índice `06` es la versión vigente y limpia de los
  arcos 1–3 (24 capítulos escritos).
- Capítulos 1 a 9 reescritos y ajustados. Cap. 1: 2.204 palabras (revisión
  aprobada el 15/12/2026; ver `08` §8); cap. 2: 2.194 (revisión aprobada el
  16/12/2026; ver ficha 02 y `08` §6); cap. 3: 2.189 (revisión de contenido
  aprobada el 22/12/2026 y revisión y ampliación aprobadas el 23/12/2026; ver
  ficha 03 y `08` §8: pelea con lectura de patrones, dos grabaciones del video,
  sin adelantar infancia ni accidente; beat del camino, cierre del móvil de Aoi
  en escena, gesto de Aoi ante la mano de Ren y entrenamiento en el patio); cap. 4: 2.076
  (revisión aprobada el 22/12/2026 y ampliación aprobada el 23/12/2026; ver
  ficha 04 y `08` §8: descripción del video viral como toma de la ventana,
  laptop con pantalla apagada y tapa abierta, hora 3:07 a.m. sin cero inicial,
  apertura directa, foro con etiquetas distintas y `X0R9Q4`, y «la tabla que
  parpadea» retirada de la siembra del cap. 4; ampliación de 1.595 a 2.074
  palabras y pulido de frases repetidas hasta 2.076: madrugada tras la pantalla blanca, beat del casi-decírselo a
  Miyako, presión en el recreo y el pasillo, la tabla en otros pupitres,
  Miyako y Takumi ya en escena en la tarde, reconocimiento de las 3:07 en el
  foro sin conclusiones, réplica de Yui unida y «—¿Papá? —dijo Yui.»); cap. 5: 2.095
  (revisión completa aprobada el 22/12/2026 y ampliación aprobada el 24/12/2026; ver ficha 05 y `08` §8: Aoi no
  nombra la confesión en voz alta y dice «mi gran discurso»; luz geométrica del
  jueves con «—Cierra la ventana.» de Takumi; tarde del viernes dramatizada y
  beat de Yui ante la mudanza; alerta global por TV, celular y tablet sin calcar
  la del cap. 8; hilo de la abuela como puente al cap. 6; «La fila de Ren seguía
  sin clasificación»; Aoi entra por la ventana sin tocar; Aoi seca el vaso; 8
  escenas con 7 `***` y «Como si…» ≤ 2); cap. 6: 2.100 (revisión aprobada el
  22/12/2026 y ampliación aprobada el 24/12/2026; ver ficha 06, `08` §8 y `Revision IA/Arco 1 - Cap 06/`: beat de
  reacción en la escena 3 — Miyako pregunta, Takumi «—Que no lo vemos», beat de
  miedo de Yui, mano de Miyako en su espalda—; dato de Yui cruzado con «los
  cuarenta y siete que conté el miércoles» e «inferencia por coordenadas, no
  una foto»; el campo de la tabla I.R. parpadea; orden de Takumi «La próxima
  semana no vayas al colegio» / «No vuelvas al colegio»; sujeto de Aoi
  explicitado; cierre del 1,4 % con nueva puesta en escena —pantalla sobre la
  conversación, brillo en la cara—; eco de la promesa del cap. 5 en el chat;
  «El lunes me preocupaba por un examen», «A medianoche del sábado»; fuera el
  párrafo-resumen de apertura y las fórmulas «No lo sé»); cap. 7: 2.096
  (revisión de corrección aprobada el 23/12/2026 y ampliación aprobada el 24/12/2026; ver ficha 07, `08` §8 y
  `Revision IA/Arco 1 - Cap 07/`: eliminada la frase duplicada del niño; cierre
  reordenado —llaveros y broma del borrador antes del puente— y final en la
  resaca de la luz; 5 escenas con 4 `***`; el festival reconoce la crisis y ubica
  a la familia; llaveros en el puesto de los aros; eco de la luz del jueves;
  solo Ren ve la luz; «Tres héroes del juego»; apertura fusionada); cap. 8:
  2.112 (revisión de corrección aprobada el 23/12/2026 y ampliación aprobada el 24/12/2026; ver ficha 08, `08` §8 y
  `Revision IA/Arco 1 - Cap 08/`: «10:40 a.m.» → «10:40 p.m.» y ancla «El
  martes, antes de que amaneciera»; apertura sin explicación ni resumen, con el
  aviso «SINCRONIZACIÓN EN OBSERVACIÓN.» conservado como pista —pago
  pendiente—; 10 escenas con 9 `***`; fórmulas reducidas y gestos añadidos;
  «El silencio no era incredulidad. / Era reconocimiento.»; coda con el
  zumbido; «sin tocar» queda reservado al motivo de Aoi); cap. 9: 3.349
  palabras (revisión y ampliación aprobadas el 23/12/2026; ver ficha 09,
  `08` §8 y `Revision IA/Arco 1 - Cap 09/`: «el día anterior» → «días atrás»
  (l. 117); glitch digital del Día 10 antes de las naves; portón condensado con
  la decisión propia de Aoi («Hasta que esos autos me dejen pasar»); tablet de
  Yui anclada a la señal de las pantallas; `Como si…` 2 y `—Lo sé.` 1; 8 beats
  de misterio —misma hora equivocada en los relojes, perro sin collar que mira a
  Ren, signos ilegibles que solo ve Ren, pantalla del escaparate, grieta desde
  el lado de la Luna, luz que no ilumina ni se refleja, corte del zumbido al
  cuarto número y reflejo adelantado en el cristal—; ampliación a 7 escenas con
  6 `***`: casa y calle con Yui («no fue apagón, fue reinicio») y Miyako,
  panorama mundial anónimo, eco de la abuela («¿Otra vez se sentó al final?»),
  mensaje sin enviar, tablet «modo espectador», llaveros Aoi/gato–Ren/estrella
  y promesa pendiente del festival, «no me prometas», «Estabas lejos / Vale. Te
  creo», «Era hoy», dos cosas que contarle a Takumi y cierre `**FIN DEL ARCO
  1.**` intacto). Correcciones de
  continuidad: Aoi despierta a Ren y Mika se suma al
  trayecto, examen anunciado, 31 minutos, escena del profesor desde ambos POV,
  horas unificadas (clases hasta las 4:30 p.m., luna a las 7:40 p.m.), visita
  de Mika de 5:00 a 6:40 p.m., y "Resonancia" y "Compatibilidad" retiradas del
  protocolo del cap. 1. Semillas emocionales: la mano de Ren tiembla después
  de atrapar el estuche, evita un callejón por un accidente de hace dos años y
  sueña con un coliseo de gradas blancas y una figura negra que le habla sin
  que oiga sus palabras (la Arena antes de aparecer); Aoi ve el temblor y
  recuerda "la noche del accidente", teme que su abuela no la reconozca y Mika
  la apoya. El glitch del juego de Yui fue retirado del cap. 1 y quedó escrito
  en el cap. 9: antes de que aparezcan las naves, ese mismo día, a nivel mundial
  (fallos en equipos electrónicos digitales como monitores). La
  cronología de los caps. 1–2 y el plan del cap. 2 se integraron
  en `05 - Resumen de arcos.md` y `06 - Índice de capítulos.md`. Mika queda
  definida como mejor amiga de Aoi.
- **Arco 1 (9 capítulos, 1–9):** el cap. 3 siembra el video del pasaje detrás
  del gimnasio (dos grabaciones: el chico de primer año y un vecino sin nombre
  desde una ventana; la versión viral es la de la ventana), que se menciona en
  el 4 y el 8. El cap. 4 lo desarrolla: el video circula como
  "El humano que no pelea", Ren aparece "SIN CLASIFICAR" en la tabla I.R. y el
  sistema registra su perfil al 0,9 %. El cap. 5 (jueves-viernes) introduce la
  oferta de mudanza, la promesa de avisar, la luz geométrica sobre la Luna y la
  alerta global del viernes, deja la confesión de Aoi interrumpida y cierra con
  "SINCRONIZACIÓN: 1,1 %" en el teléfono de Ren, que no lo ve. El cap. 6 fija el
  sábado tras la
  alerta del viernes: Aoi teme por su abuela, el campo de la clasificación de Ren
  parpadea en la tabla I.R. y el teléfono sube a 1,4 %. El cap. 7 es domingo (festival); el 8,
  lunes-martes, cierra con el teléfono en 1,7 %; el 9, miércoles, con
  "CONFIRMACIÓN ACEPTADA" y "EVALUACIÓN APROBADA". La mudanza se cierra en el
  8 (la empresa congela el traslado). El cap. 9 termina con "EVALUACIÓN
  APROBADA" y sin revelar el nombre de Ren: el sistema solo lo presiente.
- **Arco 2 (7 capítulos, 10–16):** Mika queda conectada como la mejor amiga
  de Aoi y también seleccionada. Los caps. 12, 13 y 16 recibieron dos pasadas
  de expansión (13 y 16 quedaron en ~1.300). La cronología del arco está
  integrada en `05` y `06`. El cap. 10 se revisó el 23/12/2026 (Modo B): se
  amplió de 1.312 a 1.617 palabras (reacción tras "por sus individuos",
  panorámica mundial anónima y beat de la familia/barrio ante la plataforma),
  `Como si…` bajó de 7 a 2, la grieta de la estructura ya no ilumina caras ni
  tejados (`08` §7) y se corrigió la ficha 10. El cap. 11 se revisó y amplió el
  23/12/2026 (Modo B): de 1.156 a 2.059 palabras (hospital de Aoi, intento de
  Yui con la tablet, chat de Mika, conversación Takumi–Ren interrumpida sin
  cifra y paseo ampliado), `Como si…` de 4 a 2, 0 duplicados y 0 problemas de
  formato; se corrigió la ficha 11 (la «observación secundaria» es de Yui, no
  de Aoi) y se anotó la ciudad costera en `04`. El Lote 2 (24/12/2026) amplió
  los caps. 10 (2.059), 12 (2.085), 13 (2.056), 14 (2.074), 15 (2.056) y 16
  (3.136, final de arco con la escena nueva E6 «El silencio»); corrigió
  «anillos»/«repisa» (caps. 12–13), pagó el sondeo 3:47↔3:07 en el cap. 15 y
  dejó los techos en regla; detalle en `08` §8. El 25/12/2026 se pulió el
  cap. 10 (Modo B, aprobado por el autor): 2.059 → 2.047 palabras (−12), 7
  ajustes de línea (H1–H5 y aclaraciones de continuidad), 0 duplicados y
  0 problemas de formato, sin cambios de canon, trama ni secretos; detalle en
  `08` §8 y `Revision IA/Arco 2 - Cap 10/Revision 25-12/`. También el 25/12/2026
  se revisaron y publicaron (Modo B, aprobado por el autor) los caps. 12–16:
  12 (2.085 → 2.058), 13 (2.056 → 2.057), 14 (2.074 → 2.158), 15 (2.056 →
  2.019) y 16 (3.136 → 3.077); corregidos los 3 GRAVES (canal de pantalla para
  la sonrisa de Takumi en el 14, segunda figura de la prueba en el 15, sujeto de
  «Daichi también era grande. Y perdió.» en el 16) y todos los MEDIO/MENOR; en
  el 12 se restituyó «Uniforme del colegio» (Mika va al mismo colegio que Aoi y
  Ren) y en el 16 «espectadora seleccionada»; 0 duplicados y 0 problemas de
  formato, sin cambios de canon, trama ni secretos; detalle en `08` §8 y
  `Revision IA/Arco 2 - Cap 12…16/Revision 25-12/`.
- **Arco 3 (8 capítulos, 17–24):** Mika sigue siendo la mejor amiga de Aoi;
  Lyra queda presentada como observadora. Revisión final del Arco 3: corregidos
  el "sin hablar" del cap. 23, el 91 % del 22, la conversación duplicada del
  21, el typo "species" del 19 y la transición Mika/Aoi del 20.
- **Escritos con prosa real:** Arco 1 (9 capítulos, 1–9: 20.415 palabras), Arco 2 (7 capítulos,
  10–16: 15.475 palabras), Arco 3 (8 capítulos, 17–24) y Arco 4 (8 capítulos, 25–32: 1.962,
  1.990, 1.962, 1.898, 2.115, 1.958, 2.353 y 2.668 palabras). Total de los
  arcos 1–4: 65.282 palabras. Los arcos 5–10
  tienen prompts listos, pendientes de prosa: Arco 5 (33–40), Arco 6 (41–48),
  Arco 7 (49–56), Arco 8 (57–65), Arco 9 (66–81) y Arco 10 (82–88), cada uno
  en su carpeta `_prompts/`. La estructura completa queda en **88 capítulos**.
- **Biblia sincronizada**: `05 - Resumen de arcos.md` resume los arcos 1–4 con
  su contenido real y los esquemas de los arcos 5–10; `06 - Índice de capítulos.md`
  es el índice vigente y limpio, capítulo por capítulo; `09 - Lista de capítulos
  vigente.md` lista los 32 capítulos escritos y los prompts de los arcos 5–10.
- **Arco 5 (33–40):** 8 capítulos con prompts en
  `ARCO 5 - EL ULTIMO ASIENTO/_prompts/`. Pendiente de prosa.
- **Arco 6 (41–48):** 8 capítulos con prompts en
  `ARCO 6 - EL DESPERTAR/_prompts/`. Pendiente de prosa.
- **Arco 7 (49–56):** 8 capítulos con prompts en
  `ARCO 7 - ECOS DEL PASADO/_prompts/`. Pendiente de prosa.
- **Arco 8 (57–65):** 9 capítulos con prompts en
  `ARCO 8 - EL HEREDERO DEL VACIO/_prompts/`. Pendiente de prosa.
- **Arco 9 (66–81):** 16 capítulos con prompts en
  `ARCO 9 - LA GUERRA POR LA LUNA/_prompts/`; es el arco más amplio por ser el
  clímax de acción. Pendiente de prosa.
- **Arco 10 (82–88):** 7 capítulos con prompts en `_prompts/`; es el arco más
  corto por ser el cierre reflexivo. Pendiente de prosa.
- `08 - Guía para la Continuidad y pendientes.md` quedó actualizado al cap. 32.
- La carpeta `Registro de Continuidad/` ya existe: una ficha por capítulo,
  generada con `Utilidades/generar-registro-continuidad.ps1`.
- Formato **normalizado** en los 32 capítulos: encabezado de 3 líneas + `---`,
  separadores de escena con `***`, comillas rectas, chat en `**Nombre:** _texto_`,
  coma decimal, cierre `Continuará…`. La auditoría
  (`Utilidades/auditar-duplicados.ps1`) da **0 problemas de formato y 0 bloques
  de diálogo duplicados**. Los nombres de archivo de los capítulos y de la
  biblia llevan tildes.

- **Revisión de continuidad de los prompts 5–10:** se corrigieron las
  revelaciones repetidas (el Arco 6 ya no repite el propósito revelado en el
  Arco 4), la segunda traición de Lyra (siguió reportando después del cap. 27),
  el mapa del Arco 9 (fortaleza → Corazón → batalla final), la despedida única
  de la Tierra (cap. 65) y el reparto de muertes (Ryo sobrevive herido en el 70;
  Daichi muere redimiéndose en el 75). El Arco 10 ya no destruye la Arena otra
  vez: desmonta el sistema que genera las Arenas. Se fijaron Ryo Tanaka, Daichi,
  el Administrador como antagonista final, el Primer vs. Último Observador, el
  Vacío como fuerza sin facción, el coste de memoria de la Resonancia y la
  compatibilidad 97–99 % como pista, no como romance. Se actualizaron 04, 05,
  06, 07, 08 y 09; los caps. 46 y 65 se renombraron a "El Sueño de la Guerra" y
  "Comienza la Guerra". La longitud objetivo quedó entonces en 1.500–2.200
  (normal en los arcos 1–4), 1.800–2.500 (normal en los arcos 5–10),
  2.200–3.200 (importante) y 3.000–4.000 (final de arco); ese reparto quedó
  sustituido por la regla de longitud del 23/12/2026 (normal 2.000–2.500;
  importante 2.500–3.200; ver "Reglas de escritura" y `08` §8). En la segunda pasada
  se cerraron la compatibilidad 97–99 % como ancla (cap. 86), la sincronización
  al 100 % (cap. 43), el símbolo como cicatriz (cap. 88), el papel técnico de
  Yui (cap. 74) y el acceso de Daichi (cap. 47).
- **Revisión final de los prompts 5–10 (implementada):** se corrigieron el
  fragmento del Primer Observador frente al puesto del Último (cap. 79), la
  secuencia del Administrador (79), la IA duplicada (52/61), la cicatriz
  prematura y el Riesgo Universal provisional (53), el sueño repetido (50), la
  esperanza pública prematura (33), el viaje de Aoi en nave (83/86/88), la Arena
  local frente a la red de Arenas (81/85/87), la recuperación de la memoria
  (58/84/88), las tres condiciones de la Resonancia Total (78), el uso del Vacío
  como contención/redirección (74), la familia de Daichi como rehén (75), la
  subida de sincronización (43), la Fase 05 — Guerra (66) y el sellado del Vacío
  (80).

## Pendientes de canon

- Nombre de la civilización de Lyra (la facción ya es Casa Veyra; la madre y
  la abuela de Aoi ya son Chinatsu y Sumire Kanzaki; ver `08` §8).
- Límites del Corazón, reglas específicas de cada fase de la Arena, nombre
  del consejo y de la facción del Administrador (ver `08` §8).
- Nombre propio del Último Observador (solo se usará su título; candidatos
  Sael / Nemos en `08` §8).
- Detalles de la secuela (Universidad, nueva amenaza).

## Cómo trabajar aquí

1. Antes de escribir, leer 01, 02, 04, el arco correspondiente en 06 y el
   capítulo anterior.
2. Mantener continuidad de edades, lesiones, información que cada personaje
   conoce y secretos que el lector aún no debe saber.
3. Al terminar un capítulo, actualizar el estado de continuidad (crear
   `Registro de Continuidad/` si se va a usar ese flujo).
4. Escribir en español con tildes correctas y respetar el estilo Wattpad/anime.

## Agentes de OpenCode (flujo de revisión)

- Agente principal: `orquestador` (cambia con Tab). Subagentes en `.opencode/agents/`.
- Canon: `BIBLIA DE LA NOVELA/` (00-09) y `Registro de Continuidad/`.
- Capítulos definitivos: carpetas `ARCO 1 ...` a `ARCO 10 ...`.
- Trabajo de los agentes: `Revision IA/Arco N - Cap XX/` (plan, personajes, borrador, notas de revisión).
- Ningún borrador pasa a un ARCO sin aprobación explícita del autor.
- Solo el Archivista modifica la biblia y el registro, y solo tras un capítulo aprobado.
- El Orquestador puede actualizar `AGENTS.md` para mantener sincronizados conteos, estado, rutas o reglas, sin pedir autorización al autor en cada cambio; dejar constancia del cambio en el informe de cierre.
- No modificar `Utilidades/`.
- Idioma: español.
