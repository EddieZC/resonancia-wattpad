# Desarrollo editorial (segunda pasada) — Capítulo 08: "Algo Se Está Acercando" (Arco 1)

**Revisado (solo lectura):** `Revision IA/Arco 1 - Cap 08/borrador.md` — copia corregida (433 líneas; ≈1.740 palabras estimadas por diferencia; 10 escenas con 9 separadores `***`; encabezado de 3 líneas + `---`; cierre `Continuará…`).
**Comparado con:** `ARCO 1 - EL CIELO ANTES DE ROMPERSE/Capitulo 08 - Algo Se Está Acercando.md` (original; 437 líneas; 1.633 palabras según `09` y ficha 08; 12 escenas con 11 `***`); notas de la primera pasada `Revision IA/Arco 1 - Cap 08/desarrollo.md` y `continuidad.md`.
**Modo:** B (copia corregida de capítulo definitivo; solo notas; no se modifica el capítulo ni ningún otro archivo).
**Fecha de revisión:** 23/12/2026.
**Fuentes contrastadas:** `AGENTS.md`; `BIBLIA DE LA NOVELA/01 - Concepto general y tono.md`; `05 - Resumen de arcos.md` (Arco 1); `06 - Índice de capítulos.md` (entradas 7–9); `07 - Guía para generar capítulos con IA.md` (objetivos, estructura, longitud, formato, techos de densidad); `08 - Guía para la Continuidad y pendientes.md` (§5, §6 cap. 8, §8 D08/D09/D10, §9.2, §10); `09 - Lista de capítulos vigente.md` (fila 8); capítulos definitivos 6, 7 y 9 (contraste de gestos, ecos y cierres). La contradicción fina de canon corresponde al `continuity-editor`; aquí solo se señala.

---

## Veredicto general

**Sin BLOQUEANTES. 1 GRAVE (una línea), 2 MEDIOS (uno de ellos documental) y 4 MENORES.**

El capítulo queda listo para la aprobación del autor con una salvedad local: las cuatro correcciones de fondo de la primera pasada están resueltas y la secuencia del lunes-martes ya es inequívoca. La única corrección que conviene aplicar antes de aprobar es de una línea: al sustituir "En la sala, nadie comentó nada." (l. 347), la frase que sigue ("Y no por incredulidad. / Por reconocimiento.") se ha quedado sin sujeto y pierde el golpe. Fuera de eso, el arranque gana mucho (imagen sensorial, sin explicación ni resumen), las dos fusiones de escenas funcionan, las fórmulas están contenidas y la coda final da un cierre mejor que "Ren guardó el teléfono.".

---

## Extensión y techos de densidad (`07`)

| Patrón | Conteo real | Techo | Estado | Citas |
|---|---:|---|---|---|
| `Como si…` | **2** | ≤ 2,5 por capítulo | Dentro (al límite, igual que antes) | l. 55: "—Como si alguien estuviera apagando zonas para probar respuesta."; l. 367: "Al anochecer, el cielo tenía un tono metálico, como si una lámina invisible cubriera la ciudad." La coda nueva (l. 431) usa "como una pantalla encendida", no `como si`: no suma. |
| `Demasiado + adjetivo` | **1** (en cita canónica; 0 adjetival) | ≤ 1,2 por capítulo | Dentro | l. 417: "La advertencia del foro regresó a su memoria: "Si ya pasaste el 1 %, ya es demasiado tarde."" (cita literal del cap. 4). l. 45 "sin decir demasiado" es adverbio, no cuenta. |
| `por primera vez` | **0** | ≤ 12 en toda la saga 1 | Dentro | — |
| `…en el pecho` | **0** | Solo caps. 1, 9, 24, 27 y 32 | Dentro | — |
| `—Lo sé.` | **0** | ≤ 8 en toda la saga 1 (grupo) | Dentro | — (variantes, no la fórmula: l. 299 "—No sé si alegrarme."; l. 423 "—Sí. No sé qué mide. Solo sé que supera el uno por ciento.") |
| `—¿Por qué?` | **0** | ≤ 8 en toda la saga 1 (grupo) | Dentro | — |
| `—No lo sé.` | **0** | ≤ 8 en toda la saga 1 (grupo) | Dentro | — |
| Bloques de diálogo de 3+ líneas repetidos | **0** en cotejo manual con caps. 6, 7 y 9 | 0 | Dentro | No se ha ejecutado `Utilidades/auditar-duplicados.ps1` (sin shell): pasarlo antes de publicar. |

- **Longitud real (estimada):** ≈1.700–1.740 palabras. El original registra 1.633 en `09`; las correcciones quitan ~45 palabras (explicación y resumen de apertura) y añaden ~150 (imagen sensorial de apertura, gestos, anclas y coda), para un neto de ≈+105. Confirmar con `Utilidades/contar-palabras.ps1`. Rango normal del Arco 1: 1.500–2.200: **encaja, sin relleno**. Lo añadido son gestos, anclas y una coda; nada reitera información ni añade explicaciones. No alargar.
- **Nota sobre `Como si…`:** sigue en 2 de 2,5. No añadir otro en una corrección.
- **Techos de gestos/fórmulas (no medidos en `07`, seguimiento de la primera pasada):** narración "Nadie" = **3** (l. 173, 211, 357) + 1 en diálogo (l. 205); "nada" = 5 (l. 65, 89 x2, 333, 391); "sonrió apenas" = 1 (l. 271) + "Ren casi sonrió" (l. 81); "risa corta" = 1 (l. 207) + "Aoi rio entre dientes" (l. 307); "Miyako no dijo nada" = 0. Se ha cumplido lo pedido.

---

## Función, objetivos y "lo que NO debe revelarse"

**Plan/prompt:** no existen plan ni prompt previos para este capítulo (Modo B). Se contrasta con `06` (entrada 8), `05` (Arco 1), `09`, `08` §6/§9.2 y la ficha 08.

- **Función en `06`/`09`:** cumplida. Fallos de comunicación el lunes (l. 27–35, 97–115, 119–157); Ren comunica a su familia que no quiere mudarse antes de la llamada de la empresa (l. 189–195) y la empresa congela el traslado (l. 203–207); Aoi se queda en casa Aizaki porque su madre sigue en el hospital con su abuela (l. 219, 255, 259–277); la televisión muestra objetos no identificados (l. 183) y "una sombra colosal" con "No estamos solos" (l. 339–349); Aoi pide a Ren que no finja que nada cambió (l. 403) y él se compromete (l. 407–411); al cierre ve **SINCRONIZACIÓN: 1,7 %** (l. 415), se lo muestra a Aoi (l. 419–425) y acuerdan contárselo a Takumi por la mañana (l. 427–429).
- **Semilla del capítulo:** "la presencia que ya está aquí" (l. 383–399: "Un estruendo sordo atravesó el aire. / No vibró el piso. / El estruendo le resonó en los dientes. / Ambos levantaron la mirada. / No vieron nada. / Pero supieron. / Algo ya estaba aquí."). Presente y graduada. La coda nueva la refuerza sin nombrarla.
- **Qué cambia al final:** trama (mudanza congelada, oferta aún pendiente; crisis visible a escala global; 1,7 % compartido); personajes (Ren se posiciona y admite miedo; Aoi baja defensas y pide entrar); relaciones (Aoi acogida por la familia Aizaki; Ren y Aoi dan un paso de confianza; Ren decide no ocultarle el 1,7 % a Takumi); misterio (las zonas que se apagan, la sombra, el zumbido, el 1,7 %).
- **"Lo que NO debe revelarse":** respetado. No se nombra la Arena, ni "alienígenas", ni "naves", ni "evaluación", ni la Resonancia; solo "objetos no identificados", "una sombra colosal", "No estamos solos". No se explica qué mide el porcentaje ni se menciona el foro. No se adelanta el cap. 9: la transmisión de las 4:22 p.m. es un avistamiento parcial, no el anuncio de las pantallas del 9. La coda nueva no revela nada: solo cielo y zumbido.

### Objetivos de `07` (mínimo 3 de 7) — sin cambios de fondo

| Objetivo | ¿Cumple? | Evidencia (líneas de la copia corregida) |
|---|---|---|
| Avanzar la historia | **Sí** | Escalada de fallos a aviso en pantallas (l. 119–129), zumbido del cielo (l. 159), mensaje del colegio (l. 177), emisión de objetos no identificados (l. 183), sombra y "No estamos solos" (l. 339–349), estruendo y 1,7 % (l. 383–415). |
| Desarrollar un personaje | **Sí** | Ren: "—Papá, no quiero mudarme." (l. 189), "**Ren:** _Yo también._" (l. 233), decide "No quiero ocultárselo" (l. 429); su tic de control ("Iba por la cuarta cuando cerró el cuaderno.", l. 41). Aoi: toca la puerta (l. 241–249), "—Todavía no. Si voy, mi casa se siente más vacía. Eso sería admitirlo." (l. 225), "**Aoi:** _Tengo miedo._" (l. 229). |
| Mostrar una regla del mundo | **Parcial** | Los avisos en pantalla y el zumbido del cielo amplían la amenaza, y Yui formula la hipótesis de zonas apagadas "para probar respuesta" (l. 55), pero no se fija una regla explícita de la Resonancia ni de la Luna. No es necesario que lo haga. |
| Fortalecer vínculos | **Sí** | Ren–Aoi: "**Aoi:** _Tengo miedo._" / "**Ren:** _Yo también._" (l. 229–233), manos que se rozan en la mesa (l. 333–337), "Pero esta vez, pareció creerle un poco." (l. 411). Aoi–familia Aizaki: "—Te quedas aquí." (l. 259), "—Mejor juntos." (l. 265), "—Bienvenida al búnker caótico." (l. 269). Ren–Takumi: "—Te escuché." (l. 193). |
| Generar misterio | **Sí** | ¿Qué son las zonas que se apagan? (l. 51–55), ¿qué sombra cruzó las nubes? (l. 339–349), ¿qué fue el estruendo? (l. 383–395), ¿qué mide el 1,7 %? (l. 423); el zumbido que "no se iba" (l. 431). |
| Preparar conflicto futuro | **Sí** | Llegada inminente (l. 383–395), decisión de contárselo a Takumi (l. 427–429), advertencia del 1 % (l. 417), "Algo ya estaba aquí." (l. 395), zumbido final (l. 431). |
| Resolver parcialmente algo previo | **Sí** | Trama de la mudanza: Ren comunica su postura antes de la llamada (l. 189–195); la empresa congela el traslado (l. 203–207); "La oferta seguía pendiente, pero su respuesta ya no." (l. 195); "La noticia le quitaba una preocupación, no la incertidumbre." (l. 213). Congelada, no cancelada (D10). |

**Balance:** 6 objetivos cumplidos + 1 parcial. Sin riesgo de capítulo de relleno.

---

## Resolución de los hallazgos de la primera pasada

| Hallazgo (1.ª pasada) | Estado | Comprobación en la copia corregida |
|---|---|---|
| **GRAVE 1** — "10:40 a.m." rompe la secuencia del lunes | **Resuelto** | l. 97: "A las 10:40 p.m., Ren salió al pasillo exterior, descalzo sobre un cemento que ya estaba frío." Secuencia: lunes 7:14–8:00 p.m. (l. 27–35) → 10:40 p.m. (l. 97) → 11:17 p.m. (l. 119) → 1:12 a.m. (l. 159) → "El martes, antes de que amaneciera" (l. 177). Encaja con `08` §9.2 (días 8–9, lunes-martes), D08/D10 y el arranque del cap. 9 (miércoles 6:02 a.m.). |
| **MEDIO 2** — Apertura: aviso no registrado, explicación del efecto y resumen | **Resuelto en el texto; parcial en documentación** | Suprimidos "con la certeza de que el mundo había tomado nota de él" / "Lo hizo sentir observado" / "El lunes pasó como una sala de espera…". Nuevo cierre sensorial: "Ren sostuvo el teléfono hasta que la pantalla se apagó del todo. La habitación volvió a estar oscura: su escritorio, la pila de ropa, la ventana a medio cerrar." (l. 19); "el olor a humo del festival todavía en la camiseta" (l. 21); "Abajo, la nevera arrancó y volvió a callarse. La pantalla no se encendió otra vez." (l. 23). El aviso "SINCRONIZACIÓN EN OBSERVACIÓN." (l. 13) se conserva — por decisión autorizada — pero sigue sin registrar: ver residual 3. |
| **MEDIO 3** — Doce escenas y once `***` | **Resuelto en lo esencial** | Quedan **10 escenas y 9 `***`** (l. 25, 43, 95, 117, 175, 217, 239, 309, 365). Fusión 1: l. 119–173 (11:17 p.m. → 1:12 a.m.) con hora explícita en l. 159 y "Un minuto después…" (l. 145) en cadena con "Takumi se puso de pie frente a la puerta" (l. 139). Fusión 2: l. 311–363 (mañana de televisión → 4:22 p.m.), misma sala, marcada por "A las 4:22 p.m." (l. 339). Gestos añadidos en pasillo (l. 109) y en el chat del miedo (l. 223, 227). El encadenado de gestos del pasillo abre el residual 7; el del chat trae el residual 2. |
| **MEDIO 4** — Fórmulas repetidas | **Resuelto en lo principal** | "Nadie" en narración = 3 (l. 173, 211, 357); "Nadie la contradijo." → "Takumi asintió, sin levantar la vista de la cerradura." (l. 93); "Nadie lo confundió con normalidad." → "Takumi no se movió de la puerta." (l. 145); "Ren sonrió apenas." → "Ren casi sonrió." (l. 81), queda un solo "sonrió apenas" (l. 271); "Aoi soltó una risa corta." → "Aoi rio entre dientes." (l. 307), queda un solo "risa corta" (l. 207, la de Yui); "Miyako no dijo nada. Solo tomó la mano…" → "Miyako le buscó la mano a su hija menor y se la apretó." (l. 171). La sustitución de l. 347 abre el residual 1. |
| **MENOR 5** — La última línea era un trámite | **Resuelto** | Coda nueva tras "Aoi asintió." (l. 431): "Ren guardó el teléfono y los dos volvieron a mirar arriba: el cielo metálico brillaba como una pantalla encendida, y muy alto, parecía haber un zumbido que no se iba." Enlaza con el cap. 9 y cierra en imagen, no en trámite. Ver residuales 4 y 5. |
| **MENOR 6** — "sin tocar" aplicado a Takumi | **Resuelto** | l. 161: "Takumi abrió la puerta de la habitación de Ren despacio, sin encender la luz del pasillo." El motivo del knock de Aoi (l. 241–249) queda limpio. |
| **MENOR 7** — "La cuarta vez, cerró el cuaderno." | **Resuelto** | l. 41: "Iba por la cuarta cuando cerró el cuaderno." Ahora se entiende: se detuvo antes de escribir la frase por cuarta vez. |
| Continuidad — obs. 1: "Mamá salió otra vez con mi abuela" | **Resuelto** | l. 219: "**Aoi:** _Mamá se fue otra vez al hospital con mi abuela. Dice que no me preocupe, así que obviamente me preocupo._" Despeja la lectura de salida conjunta desde casa. |
| Continuidad — obs. 2: "el primer corte breve de señal" | **Parcial** | l. 33: "…el primer corte breve de señal tumbó media red **de la zona**." Se pierde "local" (que era la sugerencia de continuidad). "de la zona" ya orienta a ámbito local; si se quiere cerrar del todo: "en la zona". No bloquea. |
| Apunte: "En casa Aizaki" (l. 183) | **No tocado** | Pasa al residual 6. |
| Apunte: Aoi y la advertencia del 1 % | **No tocado** | Sigue solo en la memoria de Ren (l. 417) y en voz alta como "supera el uno por ciento" (l. 423). Continuidad da por conocido "el umbral" en Aoi (`continuidad.md`, "Verificado"), así que no bloquea; si el Archivista actualiza `08` §5, conviene precisar si Aoi conoce la frase del foro o solo el umbral. |
| Nota de continuidad del cap. 9 ("el día anterior", L113) | **Pendiente fuera de este capítulo** | Sigue sin corregir en el cap. 9; no afecta a este texto. |

---

## Evaluación de las correcciones (¿introducen problemas nuevos?)

- **Arranque:** gana fuerza. El capítulo ya no empieza explicando: empieza con una vibración, una pantalla y un cuerpo en la oscuridad ("Ren sostuvo el teléfono hasta que la pantalla se apagó del todo"). El detalle "la ventana a medio cerrar" dialoga con el "—Cierra la ventana." de Takumi (cap. 5/7) y "el olor a humo del festival" se ancla en el festival del cap. 7 (que ya hablaba de "humo de parrillas" y del humo de los fuegos), sin explicar nada. La última línea ("La pantalla no se encendió otra vez.") deja la amenaza en el aire y no adelanta el significado del aviso. **Buen arreglo.**
- **"Iba por la cuarta cuando cerró el cuaderno." (l. 41):** se entiende. La elipsis es leve y natural ("iba por la cuarta [vez]"), y el verbo "cerró" remata el gesto sin explicar por qué. Resuelto.
- **Fusiones de escenas:** funcionan las dos. La de 11:17 p.m.–1:12 a.m. se sostiene porque la hora ("A la 1:12 a.m.", l. 159) reemplaza el separador y porque el nuevo "Takumi no se movió de la puerta." (l. 145) ata el salto al gesto anterior (l. 139); la llegada de Yui con la manta y la mano de Miyako cierran en el mismo bloque sin ambigüedad de lugar. La de la mañana de televisión + 4:22 p.m. se sostiene porque todo ocurre en la misma sala y la hora lo marca; queda un hueco de tarde no narrada entre "La mañana pasó pegada a la televisión." (l. 311) y "A las 4:22 p.m." (l. 339) que no confunde pero se podría suavizar con "El día pasó pegado a la televisión." (opcional, no bloquea).
- **Coda final:** funciona y enlaza con el cap. 9, pero concentra tres "volvió a" en veinte líneas ("el teléfono volvió a vibrar", l. 413; "Aoi volvió a mirar el teléfono", l. 425; "los dos volvieron a mirar arriba", l. 431), repite "metálico" (l. 367 / l. 431) y repite "mirar" dos párrafos seguidos. Además "un zumbido que no se iba" abre una pregunta de coordinación con el cap. 9 (ver residuales 4 y 5). El "cielo metálico… como una pantalla encendida" se lee como llamada deliberada al mismo cielo del anochecer y al motivo de las pantallas; el eco no lastra por sí solo, pero junto al resto del bloque pide una variación mínima.
- **Gesto añadido en el pasillo ("con la misma pantalla sin señal", l. 109):** refuerza la reciprocidad del silencio y la idea de "sigo aquí". Efecto lateral: subraya el "sin señal" de las 10:40 p.m. treinta y siete minutos antes de los mensajes y el audio de Aoi (l. 147–157). El propio texto ya lo resolvía de pasada ("antes de que la señal volviera a caer", l. 155) al volver las pantallas (l. 145); no es contradicción, pero conviene un matiz (ver residual 7).
- **Gesto añadido en el chat del miedo (l. 223):** buena función (duda antes de "Tengo miedo"), pero calca un gesto del cap. 6 (ver residual 2).
- **"Takumi asintió, sin levantar la vista de la cerradura." (l. 93):** buen reemplazo del remate negativo; solo un detalle: "la cerradura" en singular definido no tiene antecedente ("revisó cerraduras", l. 45). Opcional: "de la puerta" o "de las cerraduras".
- **Chat del hospital (l. 219):** arregla la lectura ambigua y conserva la voz de Aoi ("Dice que no me preocupe, así que obviamente me preocupo.").
- **"…tumbó media red de la zona" (l. 33):** cambio neutro; pierde el "local" que pedía continuidad (ver "Resolución").

---

## Hallazgos residuales

**Balance: 0 BLOQUEANTES · 1 GRAVE · 2 MEDIOS · 4 MENORES.**

### 1. GRAVE — El remate "Y no por incredulidad. / Por reconocimiento." se queda sin sujeto

- **Ubicación:** l. 343–355 (escena 9, transmisión de las 4:22 p.m.).
- **Citas:** "—No estamos solos —dijo, voz rota. / En la sala, **la televisión fue lo único que siguió hablando**. / Y no por incredulidad. / Por reconocimiento. / Takumi apagó el televisor un momento." (l. 345–353). En el original: "En la sala, nadie comentó nada. / Y no por incredulidad. / Por reconocimiento."
- **Qué falla:** al sustituir "nadie comentó nada" por "la televisión fue lo único que siguió hablando", el fragmento "Y no por incredulidad." pierde su antecedente: ya no se refiere al silencio de la sala, sino —gramaticalmente— a "la televisión… siguió hablando", que no tiene sentido. Es el golpe emocional del capítulo (el reconocimiento, no la incredulidad) y en la copia corregida tropieza. Es un problema de coherencia interna introducido por la corrección; no toca hechos ni cronología.
- **Sugerencia (una línea):** recuperar un sujeto de silencio antes del contraste, sin reintroducir "nadie comentó nada" si se quiere evitar el cuarto "Nadie". Por ejemplo: "En la sala, la televisión fue lo único que siguió hablando. / **El silencio no era incredulidad.** / **Era reconocimiento.**" (dos cambios de palabra en l. 347–351). Alternativa: "En la sala, nadie habló. La televisión fue lo único que siguió con voz." y mantener "Y no por incredulidad. / Por reconocimiento." Cualquiera de las dos conserva el remate y el gesto de Takumi apagando el televisor.

### 2. MEDIO — El gesto del chat (l. 223) repite el del cap. 6, L315

- **Ubicación:** l. 223 (escena 7, chat del miedo).
- **Citas:** copia corregida: "Aoi tardó en responder. **Los puntitos de "escribiendo" aparecieron, se borraron, volvieron a aparecer.**" (l. 223). Cap. 6, L315: "**El aviso de que Aoi estaba escribiendo apareció, desapareció y volvió a aparecer.**" Mismo par de personajes, mismo canal (chat), misma función (duda de Aoi antes de decir algo que la expone), cuatro días antes en el calendario del relato y con el mismo cierre léxico ("volvió a aparecer").
- **Qué falla:** no incumple el techo de bloques de diálogo repetidos (no lo es), pero es exactamente el tipo de calco que la primera pasada marcó en "risa corta" y "Miyako no dijo nada." (cap. 6) y que aquí se ha reintroducido en una corrección. El cap. 6 es el capítulo inmediatamente anterior de esta línea narrativa; el lector atento lo oye. Además, el texto llama "el aviso" a ese indicador (cap. 6) y aquí "los puntitos": dos nombres para lo mismo.
- **Sugerencia:** cambiar el gesto por otro que muestre la misma duda sin el indicador de escritura: por ejemplo, "Aoi tardó en responder. La pantalla quedó quieta un minuto. Luego llegó un solo mensaje." (y quitar la referencia a "escribiendo"), o bien "Ren miró el chat. Aoi escribía, borraba y volvía a empezar; al final no envió nada hasta que él volvió a mirar la pantalla." Si se prefiere conservar el indicador, variar el remate para no calcar "volvió a aparecer" (p. ej., "aparecieron y desaparecieron dos veces").

### 3. MEDIO (documental) — El aviso "SINCRONIZACIÓN EN OBSERVACIÓN." (l. 13) sigue sin registrar y sin retomar

- **Ubicación:** l. 9–13 (escena 1).
- **Citas:** "El lunes, a la 1:03 a.m., su teléfono vibró. / Pantalla negra. Texto blanco: / **"SINCRONIZACIÓN EN OBSERVACIÓN."** / Parpadeó. / Desapareció." Al cierre: "Lo sacó. La pantalla decía **SINCRONIZACIÓN: 1,7 %**." (l. 415).
- **Qué falla:** el aviso se conserva por decisión autorizada y el arreglo de la apertura lo deja funcionando como imagen; pero sigue ausente de la ficha 08 y de `08` §6/§9.2 (que solo registran el 1,7 %) y de `08` §5 (solo 1,7 % y advertencia del 1 % del foro). Tampoco hay en el texto un beat que diga que Ren reconoce la palabra "sincronización": el lector sí, él no lo verbaliza. El capítulo puede publicarse así; lo que falta es **registrarlo como semilla y decidir dónde se paga** (¿el 9, el 10, la ficha?).
- **Sugerencia:** no tocar el texto salvo, si el autor lo quiere, media línea en l. 413–415 ("Ren conocía esa palabra; la había visto el lunes, sin número." — opcional, no necesario). Pedir al Orquestador/Archivista que anote en ficha 08 y `08` §6 el aviso de la 1:03 a.m. como hecho nuevo del capítulo (junto con los de la nota documental de `continuidad.md`).

### 4. MENOR — La coda concentra ecos: "cielo metálico", "volvió a mirar", "volvió a vibrar"

- **Ubicación:** l. 413–431 (final del capítulo), con l. 367.
- **Citas:** l. 367: "Al anochecer, el cielo tenía un tono metálico, como si una lámina invisible cubriera la ciudad."; l. 413: "el teléfono volvió a vibrar"; l. 425: "Aoi volvió a mirar el teléfono."; l. 431: "…y los dos volvieron a mirar arriba: el cielo metálico brillaba como una pantalla encendida, y muy alto, parecía haber un zumbido que no se iba."
- **Qué falla:** en el bloque final, "volvió a" se repite tres veces (413, 425, 431), dos de ellas con "mirar" (425, 431), y "metálico" vuelve tras sesenta líneas de su primera aparición. Como llamada al mismo cielo del anochecer, el eco de "metálico" puede defenderse; junto al resto del bloque y en un capítulo de ~1.700 palabras, empieza a notarse. Además "brillaba" pide un cambio de luz del cielo que nadie comenta (a las 367 no brillaba, "tenía un tono"), aunque se admite como licencia del cielo metálico.
- **Sugerencia (opcional, mínima):** variar uno de los tres "volvió a" —p. ej. "Aoi miró el teléfono otra vez" (425) o "y los dos levantaron la vista" (431)— y, si se quiere evitar el calco de "metálico", "arriba, el cielo brillaba como una pantalla encendida" (431). No cambiar el zumbido ni la imagen de la pantalla.

### 5. MENOR — "un zumbido que no se iba" (l. 431) y el arranque del cap. 9 ("El zumbido volvió.")

- **Ubicación:** l. 431; contraste con cap. 9, L11–23.
- **Citas:** l. 431: "…parecía haber un zumbido que no se iba." Cap. 9: "Hubo un zumbido. / Grave, continuo, imposible de ignorar. Como una nota sostenida dentro de los huesos." (L11–13); "El zumbido volvió. / Más profundo. / Más cerca." (L19–23).
- **Qué falla:** la coda nueva encaja con "continuo" del cap. 9, pero "volvió" del cap. 9 presupone que el zumbido se había ido, y "que se iba" en el cierre del 8 puede leer como que ya no se va. En el cap. 8 hay tres zumbidos/estruendos (l. 159, l. 383, l. 431); el del anochecer es nuevo y conviene que continuidad decida si el "zumbido" del cap. 9 es el mismo que "no se iba" o el que "volvió". No es contradicción formal ("volvió" puede leerse como "se dejó oír de nuevo, más cerca"), pero el lector atento puede tropezar la mañana siguiente.
- **Sugerencia:** o bien en la coda "…parecía haber un zumbido que no encontraba de dónde venir" / "que había vuelto" (dejando "volvió" reservado al cap. 9), o bien anotar en continuidad que el zumbido del cap. 9 es la continuación del de la noche del 8. No tocar el cap. 9 por esto.

### 6. MENOR — Costura horaria y rótulo en el arranque del martes (l. 177–183)

- **Ubicación:** l. 177–183 (escena 6).
- **Citas:** "El martes, antes de que amaneciera, Ren leyó el mensaje del colegio sentado en el borde de la cama…" (l. 177); "Desde la cocina llegaba el sonido de la televisión; no había música ni bromas de Miyako, solo noticias." (l. 179); "**En casa Aizaki**, la televisión quedó encendida desde las 6:00 a.m." (l. 181); "Todos los canales mostraban lo mismo…" (l. 183).
- **Qué falla:** con el ancla nueva de l. 177, la costura se ve un poco más: la escena abre "antes de que amaneciera" y la televisión ya suena en la cocina; dos líneas después, la panorámica dice que "quedó encendida desde las 6:00 a.m." (una hora posterior a "antes de que amaneciera"). Además el rótulo "En casa Aizaki" es redundante (la escena ya está en casa Aizaki: Ren y su familia). Era un reparo menor de la primera pasada que la corrección no tocó; con el ancla del martes, es el momento de arreglarlo de paso.
- **Sugerencia:** "A las 6:00 a.m., la televisión de casa Aizaki seguía encendida." o "En casa Aizaki, la televisión ya estaba encendida cuando amaneció." y, si se quiere, quitar el rótulo o cambiarlo por el dato de hora ("A las 6:00 a.m.…"). Sin tocar el resto.

### 7. MENOR — El gesto nuevo del pasillo tensa el encadenado y el salto "sin señal" → mensajes

- **Ubicación:** l. 101–115 (escena 4) y l. 145–157 (escena 5).
- **Citas:** "Solo levantaron la mano uno al otro, como una firma silenciosa de "sigo aquí"." (l. 103); "Aoi señaló su teléfono y luego hizo una mueca: sin señal." (l. 107); "Ren asintió y levantó su propio teléfono, con la misma pantalla sin señal." (l. 109); "Aoi bajó la mano primero. / Ren esperó un segundo más antes de hacer lo mismo." (l. 113–115). Después: "Un minuto después, las pantallas volvieron a mostrar lo de antes." (l. 145); "Ren recibió un audio corto de Aoi." (l. 147); "…antes de que la señal volviera a caer:" (l. 155).
- **Qué falla:** (a) El nuevo gesto es útil, pero deja a Aoi señalando el teléfono con la mano (l. 107) y luego "bajando la mano" (l. 113) — ¿la del saludo o la del teléfono? El lector lo resuelve, pero se encadenan tres posiciones de mano en siete líneas. (b) El gesto subraya "sin señal" a las 10:40 p.m. y treinta y siete minutos después llegan audio y mensajes; el texto lo justifica solo implícitamente (las pantallas vuelven a la normalidad y "la señal volviera a caer", l. 155, la da por recuperada). Con el añadido, el hueco se nota un poco más.
- **Sugerencia:** (a) en l. 113, "Aoi bajó el teléfono primero." si se prefiere anclar el objeto; o dejar "bajó la mano" y cambiar l. 109 a "Ren le mostró la suya: la misma pantalla sin señal." (b) en l. 145, añadir medio matiz: "Un minuto después, las pantallas volvieron a mostrar lo de antes y la señal volvió con ellas." (una cláusula). Alternativa: no tocar y confiar en l. 155; no bloquea.

### Otros apuntes (fuera del top 7, no bloqueantes)

- **"la cerradura" sin antecedente (l. 93):** "Takumi asintió, sin levantar la vista de la cerradura." Después de "cerró ventanas y revisó cerraduras" (l. 45), el singular definido pide un objeto concreto; opcional "de la puerta".
- **"media red de la zona" (l. 33):** si se quiere cerrar la observación 2 de continuidad, "el primer corte breve de señal **en la zona**".
- **"La mañana pasó pegada a la televisión." (l. 311):** tras la fusión con las 4:22 p.m., opcional "El día pasó pegado a la televisión."
- **Aoi y la advertencia del 1 %:** sigue sin verbalizarse que ella conozca la frase del foro (l. 417 es memoria de Ren; l. 423 "supera el uno por ciento"). Continuidad lo da por aceptado ("el umbral"); si el Archivista actualiza `08` §5, precisar si Aoi conoce la frase entera o solo el umbral.
- **Documentación (`08` §6 / ficha 08):** además del aviso de la 1:03 a.m. (residual 3), conviene registrar el de las 11:17 p.m., el zumbido de la 1:12 a.m., las trazas desde las 6:00 a.m., el estruendo del anochecer y la estancia de Aoi en casa Aizaki, según la nota documental de `continuidad.md`. No es defecto de este capítulo.
- **`06`, entrada 8:** dice "él se compromete a decírselo si algo pasa"; el texto dice "—No voy a fingir" (l. 407). Redacción documental; alinear si se actualiza.

---

## Ritmo

- **Dónde sube:** la gradación horaria de l. 27–35 sigue siendo limpia y cinematográfica; el aviso de l. 119–129 y la reacción de la familia funcionan muy bien; el zumbido de l. 159 y la puerta de Takumi abriéndose "despacio, sin encender la luz del pasillo" suben la tensión sin gritos; la llegada de Aoi (l. 241–307) es la mejor escena sostenida; la transmisión de las 4:22 p.m., "—Respiren." (l. 355) y el estruendo ("Algo ya estaba aquí.", l. 395) son los picos. El 1,7 % final está bien colocado y la coda nueva lo redondea.
- **Dónde se enlentece o se corta:** no hay escenas largas sin conflicto ni explicaciones extensas. Con las dos fusiones, el montaje ya no se lee como sucesión de viñetas: las dos escenas más largas (l. 119–173 y l. 311–363) sostienen dos bloques de tensión. Lo único que baja el cierre es el tropiezo de l. 347–351 (residual 1), por claridad más que por ritmo.
- **Repetición de episodio:** no se cuenta dos veces el mismo episodio; el 7 (festival) y el 9 (llegada) tienen funciones distintas y este capítulo no los invade. El gesto del chat sí reutiliza un recurso del 6 (residual 2).
- **Extensión:** ≈1.700–1.740 palabras; dentro de 1.500–2.200 y sin relleno. El añadido de la corrección es gesto y ancla, no argamasa. No alargar más.

---

## Tensión y emoción

- **Conflicto entendido y con peso:** la amenaza externa (fallos, pantallas, zumbido, sombra, estruendo) y la doméstica (mudanza, miedo de Aoi por su abuela, miedo a perder lo que tienen) presionan en la misma dirección. La coda nueva deja la presión abierta ("un zumbido que no se iba") en vez de cerrarla.
- **Momentos ganados:** el "**Aoi:** _Tengo miedo._" / "**Ren:** _Yo también._" (l. 229–233) sigue ganado por la retención anterior ("Todavía no. Si voy, mi casa se siente más vacía. Eso sería admitirlo.", l. 225) y por el cap. 6, y ahora el titubeo del chat (l. 223) lo prepara; el knock de Aoi (l. 241–249) sigue siendo la mejor señal de que algo se rompió en su rutina; la mano que se acerca en la mesa (l. 333–337) es sutil y no subraya de más; "Pero esta vez, pareció creerle un poco." (l. 411) cierra el beat de confianza.
- **Humor:** alivia en el momento justo: "—Mentiroso." / "—Lo digo casi siempre." (l. 281–283), "—Bienvenida al búnker caótico." (l. 269), "—Genial. La crisis nos salvó de la crisis." (l. 209), "—Cuando dicen "origen no confirmado", quieren decir "no sabemos y estamos sudando"." (l. 325). La disculpa de Yui por la grosería (l. 133–137) humaniza sin aflojar. "Aoi rio entre dientes." (l. 307) cierra la escena de llegada sin fórmula.
- **Romance:** avanza un paso justo y sirve a los personajes; no se resuelve y no es el centro. Cumple `07` y `01`.
- **Acción:** no hay pelea; no aplica. Ren no se vuelve arrogante ("—Nunca hago eso." / "—Estoy mejorando.", l. 373–379).

---

## Estructura y escenas

- **Apertura:** ahora es imagen pura: vibración, pantalla negra, texto, oscuridad, el cuerpo de Ren en la cama, la nevera que arranca y se calla, la pantalla que no se vuelve a encender. Sin explicación y sin resumen. Cumple `07` ("nunca empezar explicando cosas").
- **Desarrollo:** mucho diálogo y acción; el conflicto se resuelve hablando y actuando. Momentos humanos presentes: la caja de emergencia de Miyako (l. 47), el café sin probar (l. 185), la manta de Yui a Aoi (l. 267), el ida y vuelta "—No molestas." / "—Eso dices ahora." / "—Lo digo casi siempre." / "—Mentiroso." (l. 277–283).
- **Transiciones y separadores:** 9 `***` para 10 escenas: l. 25, 43, 95, 117, 175, 217, 239, 309, 365. Las dos fusiones están bien resueltas (hora explícita + misma sala). Foco claro por escena; panorámicas globales válidas (ladridos, pájaros, pantallas, televisores, transmisión de la costa). Sin cambios de conciencia dentro de una frase.
- **Gancho final:** cumple. El 1,7 %, la advertencia del 1 % y el acuerdo de contárselo a Takumi abren pregunta real, y la coda en imagen (cielo como pantalla encendida + zumbido que no se iba) enlaza con el cap. 9. No es un "Continuará" vacío.
- **Final de arco:** no aplica (capítulo normal; cierre `Continuará…` en l. 433, sin negrita).

---

## Misterio y arco

- **Avanza el arco principal:** sí, en escalera: anomalías locales (l. 27–35) → aviso en todas las pantallas de la casa (l. 119–129) → zumbido del cielo (l. 159) → cancelación nacional de clases (l. 177) → objetos no identificados en televisión (l. 183) → sombra y "No estamos solos" (l. 339–349) → estruendo y "Algo ya estaba aquí." (l. 383–395) → 1,7 % compartido (l. 415–425). El porcentaje cierra la escalera del arco (0,9 → 1,1 → 1,4 → 1,7) y por primera vez Ren lo ve y lo comparte.
- **Cada respuesta abre otra pregunta:** la sombra no se identifica; el estruendo no se ve; Yui propone "alguien... apagando zonas para probar respuesta" (l. 55) y Takumi la frena ("—No afirmes lo que no sabemos.", l. 59); el 1,7 % no se explica; el zumbido queda sin origen. Correcto.
- **Siembras y pagos:** pagan la promesa de no fingir (cap. 7) en l. 403–411, la advertencia del 1 % (cap. 4) en l. 417 y la mudanza congelada (D10) en l. 205. Siembran la presencia que ya está aquí (l. 383–395), el "patrón de zonas" (l. 55), el aviso de l. 13 (pendiente de registro) y el zumbido final (l. 431), que el cap. 9 recoge. El eco del humo del festival en l. 21 dialoga con el cap. 7.
- **Sin revelaciones prematuras:** correcto.

---

## Formato y densidad (solo señalado, no editado)

- **Encabezado (l. 1–7):** `# RESONANCIA: El Último Asiento Frente a la Arena` / `## ARCO 1 - EL CIELO ANTES DE ROMPERSE` / `## Capítulo 08 - Algo Se Está Acercando` + `---`. Guion corto, dos dígitos, línea `---` presente. Correcto.
- **Separadores:** 9 `***` (l. 25, 43, 95, 117, 175, 217, 239, 309, 365); `---` solo en l. 7. Formalmente correcto y en cantidad razonable (ver MEDIO 3 de la primera pasada: resuelto).
- **Cierre:** `Continuará…` en línea propia, sin negrita (l. 433). Correcto.
- **Comillas:** todas rectas; 0 tipográficas (`“ ”`). Correcto.
- **Diálogo:** raya pegada al texto, atribución en la misma línea, sin diálogos partidos en dos párrafos, sin comillas alrededor del diálogo. Correcto.
- **Chat:** `**Nombre:** _texto_` en l. 67, 73, 77, 79, 149, 151, 155, 219, 221, 225, 229, 233. Correcto.
- **Sistema en bloque:** **"SINCRONIZACIÓN EN OBSERVACIÓN."** (l. 13), **"MANTENGAN LA CALMA. INSTRUCCIONES EN CURSO."** (l. 129), **SINCRONIZACIÓN: 1,7 %** (l. 415), sueltos, sin raya, en negrita. Correcto. Las comillas rectas dentro de narración ("escribiendo", l. 223) son admisibles como palabra citada.
- **Números:** coma decimal y espacio antes de `%` ("1,7 %", "1 %"); horas con dos puntos y a.m./p.m. Correcto.
- **Densidad:** ver tabla de techos. `Como si…` en el límite (2/2,5): no añadir otro. Ningún techo superado.
- **Duplicados:** sin bloques de diálogo de 3+ líneas repetidos en cotejo manual con caps. 6, 7 y 9. No se ha ejecutado `Utilidades/auditar-duplicados.ps1` (sin shell): pasarlo antes de publicar.
- **Extensión:** ≈1.700–1.740 palabras (estimación); dentro de 1.500–2.200. No alargar.

---

## Verificado sin problemas

- **Cronología (ya sin el GRAVE de la 1.ª pasada):** lunes 1:03 a.m. aviso en el teléfono; lunes 7:14–8:00 p.m. anomalías; lunes ~10:40 p.m. saludo silencioso en el pasillo con ambos "sin señal"; lunes 11:17 p.m. aviso en pantallas; martes 1:12 a.m. zumbido; martes antes del amanecer mensaje del colegio (clases canceladas por la emergencia nacional); martes 6:00 a.m. televisión con trazas de objetos no identificados (ligera costura en l. 179–181, ver residual 6); martes Ren dice a Takumi que no quiere mudarse y la empresa congela el traslado; martes chat del miedo; martes a media mañana Aoi toca la puerta y se queda en casa Aizaki; martes 4:22 p.m. transmisión de la costa; martes al anochecer estruendo y 1,7 %; cierre "Mañana por la mañana" = miércoles del cap. 9 (6:02 a.m.). Encaja con `08` §9.2, D08 y D10 y con el arranque del cap. 9.
- **Porcentajes:** Ren no ve 0,9 %, 1,1 % ni 1,4 %; en este capítulo solo aparece el 1,7 % y la advertencia del 1 % (l. 417–419). Yui, Takumi y Miyako no ven ningún valor. Aoi ve el 1,7 % y lo lee ("Uno coma siete", l. 421). Correcto. La lectura de Aoi en voz alta y el "No sé qué mide. Solo sé que supera el uno por ciento." (l. 423) se conservan.
- **Sin revelar de más:** no se nombran Arena, aliens, naves ni evaluación; no se explica el porcentaje ni la luz del 7. La coda no añade información nueva. Correcto.
- **Voces:** Ren reservado, observador, sin arrogancia ("—Papá, no quiero mudarme.", "—Te escuché"; "**Ren:** _Yo también._"; "No quiero ocultárselo"); su tic de control ahora se lee ("Iba por la cuarta cuando cerró el cuaderno."). Aoi directa, cariñosa y mandona, nunca sumisa ("—No me tientes...", "—Tú también. Sin discutir.", "—Mientes fatal.", "—Tenemos que contárselo a Takumi."); el knock sigue siendo un acierto. Takumi habla poco y cada frase pesa ("—No afirmes lo que no sabemos.", "—¿Lo oíste?", "—Te escuché.", "—Mejor juntos.", "—Respiren."). Miyako es el centro emocional y perceptiva ("—Esta vez te la perdono.", "—Te quedas aquí.", "—Lenguaje técnico de crisis."; "Miyako le buscó la mano a su hija menor"). Yui, 13 años, competente y sarcástica, con su beat de culpa ("—Perdón."), "—No sonó a un transformador." (l. 169), "—La crisis nos salvó de la crisis." (l. 209), "—Bienvenida al búnker caótico." (l. 269). "—Mentiroso." (l. 283) mantiene la naturalidad del ida y vuelta que pide `01`.
- **Familia Aizaki:** presente y activa en todo el capítulo; Aoi acogida; la casa como refugio. Cumple `01`.
- **Mika/Haru:** ausentes; coherente con un capítulo de crisis familiar y de Aoi/Ren.
- **Omnisciencia cinematográfica:** foco claro por escena, panorámicas globales que aportan, sin saltos de conciencia dentro de una frase. Los `***` existen y ahora están en número adecuado.
- **Vínculos y romance:** miedo compartido y mano rozada; Aoi exige honestidad y Ren responde; la confianza queda en progreso. No resuelve ni se convierte en el centro.
- **Objetivos:** 6 de 7 cumplidos y 1 parcial (supera el mínimo de 3).
- **Formato:** verificado (encabezado, separadores, comillas rectas, chat, sistema en bloque, coma decimal y espacio antes de `%`, cierre `Continuará…` sin negrita). Sin problemas de formato detectados.
- **Densidad:** todos los techos dentro de rango.
- **Repetición estructural:** no se repite el episodio del 7 ni el del 9; el 1,7 % se estrena aquí según D08; los cierres con porcentaje de los caps. 5 y 6 son pauta canónica y aquí se dramatizan distinto (se comparte con Aoi y se decide contarlo).
- **Consecuencia y avance real:** la mudanza queda congelada y no cancelada; Aoi entra en casa Aizaki; Ren se compromete a decir la verdad a Takumi; el 1,7 % queda pendiente de contar. Nada queda igual que al final del 7.

---

## Prioridad recomendada

1. **Antes de aprobar (una línea, no toca la trama):** corregir l. 347–351 para devolver sujeto a "Y no por incredulidad. / Por reconocimiento." (residual 1).
2. **Junto al punto 1 (recomendado):** variar el gesto del chat de l. 223 para no calcar el del cap. 6 (residual 2) y aplicar una de las dos variaciones del residual 4 (coda) si se quiere pulir el cierre.
3. **Documental (fuera del texto):** registrar el aviso "SINCRONIZACIÓN EN OBSERVACIÓN." (l. 13) en ficha 08 y `08` §6, y decidir dónde se paga (residual 3); añadir los demás hechos nuevos del capítulo según `continuidad.md`. Precisar si Aoi conoce la advertencia del 1 % o solo el umbral.
4. **Opcionales:** residuales 5, 6 y 7; "la cerradura", "en la zona", "El día pasó pegado a la televisión".
5. **Pendiente ajeno:** corrección del cap. 9 L113 ("el día anterior") y comprobación del "El zumbido volvió." (L19) contra la coda nueva (residual 5).
6. No se ha ejecutado `Utilidades/auditar-duplicados.ps1` ni `Utilidades/contar-palabras.ps1` (sin shell): pasarlos antes de publicar. Conviene actualizar `09` con la extensión final del capítulo si el Orquestador lo estima oportuno.
7. No se ha modificado el capítulo revisado ni ningún otro archivo. Este informe es el único archivo escrito: `Revision IA/Arco 1 - Cap 08/revision-correccion/desarrollo.md`.
