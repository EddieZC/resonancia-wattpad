# Revisión de desarrollo — Capítulo 12: «Error de Selección» (borrador candidato)

- **Revisado:** `Revision IA/Arco 2 - Cap 12/borrador.md` (525 líneas, ampliación del publicado de 1.304).
- **Referencias:** `plan.md`, `acuerdos-lote-2.md`, `06` (entrada 12 y vecinas), `07` (§LONGITUD, formato y techos), `08` (§1, §2, §5, §6, §8, §9), `09`, ficha `12`, y los definitivos 10, 11, 12 y 13.
- **Prompts:** no hay `prompt.md` de capítulo en la carpeta de trabajo (`Revision IA/Arco 2 - Cap 12/` solo tiene `borrador.md` y `plan.md`); la comprobación se hace contra plan y acuerdos.
- **Nota de conteo:** no dispongo de ejecución de PowerShell en esta pasada; recuento **declarado 2.123 palabras**, coherente con mi estimación manual por tramos (~2.080–2.125).

---

## 1. Veredicto general

El borrador cumple el encargo: capítulo dentro del rango vigente (2.123 frente a 2.050–2.150), sin escenas, `***`, personajes, cifras ni horas nuevas, y con los intocables literales intactos. Las dos propuestas de canon aprobadas se aplicaron, el pronombre de «mirándola» quedó aclarado y los añadidos A–F dramatizan lo que en el publicado era telégrafo sin repetir caps. 11 ni 13. **Sin bloqueantes ni graves.** Quedan cuatro puntos medios de ritmo/redundancia, uno de ellos heredado del publicado pero ahora más visible, y tres detalles menores de puesta en escena y foco.

---

## 2. Cumplimiento del plan y de los acuerdos

- **Tramos A–F:** los seis están presentes y dentro de su función: A (entrada y frase cortada a Takumi, 13–39), B (materialización, Arena, proximidad, Mika: 45–161), C (casa Aizaki: 165–245), D (figura, error, ANOMALÍA: 249–313), E (mediciones, lectura, PATRÓN: 317–411), F (regreso y cierre: 415–525). Los añadidos caen todos dentro de secuencias existentes.
- **Techos:** `demasiado` **0** (se aplicaron los seis cambios: «cerca / Cerca» 57–59, «de sobra» 203, «con prisa» 331, «Ya era tarde.» 361, «tardó en contestar» 465); `Como si…` **2** (153 y 471, ambos heredados, 0 nuevos); `por primera vez` **0**; `…en el pecho` **0** (solo el heredado «Miyako llevó una mano al pecho», 25); fórmulas de raya **1** (`—No lo sé —dijo Takumi.`, 431); `seguir`/`sigu-` **0**; bloques de diálogo de 3+ líneas repetidos: **0** por cotejo manual con 10, 11 y 13 (no pasé `auditar-duplicados.ps1`).
- **Propuestas de canon:** aplicadas las dos: «anillos y anillos» (63) y «Aoi cruzó por la repisa» (437). «nivel» solo existe en las dos pantallas del sistema (71, 81); ningún otro «anillo» en el cuerpo.
- **Pronombre:** aclarado en 323 («mirando a la criatura fijamente»).
- **Beats opcionales A y B:** aplicados (A: 21–23, «Le debía lo del teléfono y el pulso» + barrera; B: 117, «Le dije a Aoi que tú cuidarías de ella… Míranos»).
- **Intocables:** verificados uno a uno: apertura 9–11; «La columna de luz lo envolvió…» (15); «Estoy bien.» / «Mentira.» (33–35); doble pantalla y «—No. / —No, no, no.» (71–83); intercambio de nombres y réplicas clave de Mika (95–115, 133, 159); «Está absurdamente cerca.» (175), «Voy.» / «No puedes.» / «No estaba pidiendo permiso.» / «La voz de Takumi no fue dura. Fue firme.» (185–199), «Está pensando en escapar.» / «Sí. Cien por ciento.» (205–213), «Es mi mejor amiga.» (229), «Cuando vuelva, me va a oír.» (245); réplicas de la figura (253, 267, 279); `**"ANOMALÍA REGISTRADA."**` (297); «—Perfecto —murmuró—. Ahora también soy un error con expediente.» (303) y el intercambio 307–313; «No eran combates todavía. / Eran mediciones.» (319–321); «Ren lo vio todo. / Y el sistema lo vio ver.» (339–341); `**"PATRÓN DE ANÁLISIS DETECTADO."**` (365) y `**"CONFIRMADO: ANÁLISIS PASIVO."**` (375); «—No lo sé —dijo Takumi.» (431) y «Era la primera vez que Ren lo oía admitirlo.» (433); cierre 511–525 con `Continuará…` sin negrita.
- **Función de `06`/`09`:** «llevar a Ren a la Arena y presentar a Mika como seleccionada» se cumple; se paga el traslado del 11 sin que Ren llegue a contarle a Takumi (la deuda queda abierta a propósito) y se siembra la selección de Mika que preparaba su chat.
- **Objetivos de `07`:** 6 completos y 1 parcial. **1** (avanzar): Ren trasladado, proximidad 2, ANOMALÍA y PATRÓN registrados, Mika seleccionada. **2** (personajes): Mika con miedo y lealtad; Ren observador que levanta la mano y se avergüenza; Aoi que lee a Ren; Takumi brevísimo. **3** (regla del mundo): la Arena como observación; la posición es lectura, no castigo; las mediciones no son combates; el sistema detecta análisis pasivo. **4** (vínculos): Ren–Mika vía Aoi (callback del 11), Aoi–Mika, familia Aizaki, Ren–Aoi en el cierre. **5** (misterio): por qué Ren en proximidad 2, qué es la anomalía, qué es el patrón. **6** (conflicto futuro): el sistema ya lo fichó; la lectura se medirá en 13–14 sin nombrarlos. **7** parcial: traslado y conversación pendiente con Takumi interrumpida.
- **Lo que NO debía revelarse:** nada adelantado. No hay cifras, ni Resonancia explicada, ni llaveros, ni hospital, ni madre/abuela, ni Chinatsu/Sumire/Casa Veyra, ni Daichi/Haru/Mateo/Lyra, ni Fase 02. La familia en C no ve ni reacciona a ANOMALÍA ni a PATRÓN; Aoi no sabe qué es «proximidad»; Mika no conoce los secretos de Ren.

---

## 3. Ritmo

- **Dónde va bien:** la materialización en la grada y el pánico contenido ante `PROXIMIDAD: NIVEL 2` (49–83) crecen sin explicar; la intervención de la figura (249–313) mantiene la escalada; las cuatro mediciones (323) y la lectura de Ren (325–341) pasan de telégrafo a escena sin añadir pruebas; el regreso (415–435) gana con la admisión de Takumi y el silencio de la casa.
- **Dónde se espesa:** la charla con Mika en B encadena dos ciclos de «¿miedo? → Mucho» (123–133 y 157–159) y ahora intercala entre ellos el beat de la salida (147–153) y la descripción «Mika no parecía preocupada…» (153), lo que alarga un intercambio que ya era circular en el publicado; además el nuevo «Ren no supo si reírse o disculparse.» (119) queda delante de «Ren casi sonrió.» (121), dos reacciones seguidas de Ren. Unas 25–35 palabras podrían recortarse de ese tramo sin perder nada.
- **Extensión:** 2.123 declaradas → dentro de banda (2.050–2.150) y de rango (2.000–2.500). El crecimiento (+819) está en el tramo alto de lo previsto por el plan (+761 a +835; central +796). No hay relleno grave; los únicos párrafos que no añaden información son la lista de puesta en escena de C (167) y la doble reacción de Mika citada.
- **Repetición de episodios:** no se repite ningún episodio de 11 ni de 13. Coincidencias **heredadas** del publicado (no introducidas por la ampliación; no requieren acción en este borrador): «Mika soltó un silbido bajo.» (303) también está en el cap. 13 l. 313; «Ren no tuvo respuesta para eso.» (161) también en el cap. 13 l. 41.

---

## 4. Tensión y emoción

- La rareza de la anomalía no se afloja: el humor de Mika aparece antes de la figura y se apaga en cuanto la pantalla registra `ANOMALÍA REGISTRADA.` (299–313) y cuando su predicción se cumple (395–399). La escalada `PROXIMIDAD: NIVEL 2` → `ANOMALÍA REGISTRADA.` → `PATRÓN DE ANÁLISIS DETECTADO.` es legible y pesa.
- C funciona como contrapunto: «Voy.» / «No puedes.» con la mano ya en el pomo (187–191) sostiene la tensión doméstica; «Primero contaba. Luego decidía» (203) y «Mira hacia los lados» (209) dan a Aoi autoridad de lectura, no celos. Su «No. —Aoi soltó una risa sin humor—» (481) mantiene el miedo por los dos, no rivalidad con Mika.
- El cierre emocional está ganado: la pausa «—Que quiero que se equivoquen.» (469) y el pulso de la nave (471) quedan intactos; el último intercambio (513–523) mantiene el gancho.
- Único momento al borde del desgaste: el segundo «—Mucho.» (157–159) llega cuando el lector ya ha visto la mandíbula tensa y la «calma deliberada»; si se toca, recortar ahí, no en la escena D.

---

## 5. Estructura y escenas

- **Apertura:** imagen fuerte y dato (6:03 a.m. + columna de luz). La inserción de 13, sin embargo, **duplica** lo que 15 ya dice (ver hallazgo MEDIO 2).
- **Escenas y separadores:** 6 escenas con 5 `***` en 43, 163, 247, 315 y 413, en los mismos cortes que el publicado; ningún `---` en el cuerpo; ningún `***` nuevo.
- **Transiciones:** B→C, C→D, D→E, E→F limpias; los añadidos desembocan sin fricción en los remates existentes. En F, el cruce de Aoi por la repisa (437) es fiel al canon D01, pero deja una costura de puesta en escena (ver MEDIO 1).
- **Gancho final:** intacto y narrativo («Mañana volvemos a intentarlo.» / «Sobrevivir.» / «Qué plan.» / «El único que tenemos.»).

---

## 6. Misterio y arco

- Cada respuesta abre otra pregunta: «El sistema no comete errores de proximidad.» (279) deja la anomalía sin explicar; «ANOMALÍA REGISTRADA.» la ficha; `PATRÓN DE ANÁLISIS DETECTADO.` / `CONFIRMADO: ANÁLISIS PASIVO.` (365–375) siembra el 13–14 sin nombrarlo. La palabra «lectura» (255) se recoge en F («Pensó en la pantalla, en las risas, en la palabra lectura.», 459), buen cierre de motivo.
- Las pistas del plan y de `08` §6/§7 se pagan donde toca: traslado del 11 (21–23), «proximidad» leído por Takumi (75), chat de Mika (117), selección de Mika (105), repisa (437), anillos (63).
- No se filtra ningún secreto de arcos posteriores.

---

## 7. Formato y densidad (detección rápida)

- Encabezado de 3 líneas + `---` (1–7): correcto; guion corto; «Capítulo 12» con dos dígitos.
- `***`: 5 en 43, 163, 247, 315, 413; ningún `---` en el cuerpo.
- Comillas: todas rectas (0 tipográficas); diálogo con raya y atribución en la misma línea; sin chat.
- Sistema: 5 bloques sueltos y en negrita con comillas rectas (71, 81, 297, 365, 375), idénticos al canon.
- Cierre: `Continuará…` en 525, en línea propia y sin negrita.
- Hora: 6:03 a.m. (sin cero inicial). Sin porcentajes nuevos («Cien por ciento» de 213 es heredado). Sin cifras nuevas.
- Techos: ver §2 (todos en límite).
- No corrí `auditar-duplicados.ps1` ni `contar-palabras.ps1`; la comprobación de duplicados es por cotejo manual.

---

## 8. Hallazgos

**Sin bloqueantes ni graves.** (Las severidades se ordenan de mayor a menor.)

1. **MEDIO — Mika, doble reacción y bucle del miedo (117–121, 147–161).**
   - *Qué falla:* tras el callback del chat (117) quedan dos párrafos seguidos de reacción de Ren —«Ren no supo si reírse o disculparse.» (119) y «Ren casi sonrió.» (121)—; además «Ren no supo si…» es la tercera aparición de esa fórmula en el capítulo (107, 119, 411). Con ello, «Conozco a Aoi. Es casi lo mismo.» (115) pierde el «casi sonrió» que en el publicado le correspondía, y el tramo suma un segundo ciclo «¿miedo? → Mucho» (123–127 y 157–159) con dos descripciones de su calma forzada (129 y 153).
   - *Sugerencia:* dejar «Ren casi sonrió.» junto a «Conozco a Aoi. Es casi lo mismo.» (como en el publicado) y sustituir 119 por un gesto no verbal o eliminarlo; si se recorta, quitar una de las dos frases que explican su calma (129 o 153) o el segundo «—Mucho.», para librar 25–35 palabras y quitar la tercera «no supo».

2. **MEDIO — «Ese hombre» / «el hombre» sin referente (331 y 395).**
   - *Qué falla:* entre las mediciones descritas solo hay una mujer, una chica, un anciano y un niño (323). «Ese hombre iba a fallar por respirar con prisa» (331) se hereda del publicado, pero el nuevo beat «En la plataforma, el hombre perdió el ritmo y falló…» (395) convierte la referencia suelta en un quinto participante implícito y deja al lector preguntándose quién es. El plan pedía el beat de que «el hombre falla» sin añadir participantes.
   - *Sugerencia:* dar referente al fallo sin añadir participantes: o bien la primera medición pasa a ser de un hombre (cambio de una palabra, participante anónimo, sin efecto de canon), o bien 331 y 395 remiten a la mujer de la roca («La mujer iba a fallar por respirar con prisa» / «la mujer de la roca perdió el ritmo»).

3. **MEDIO — Apertura redundante (13 + 15).**
   - *Qué falla:* la nueva línea 13 dice «con un zapato puesto y el otro a medio atar» y «La luz ocupaba la puerta», y la línea siguiente (15, intocable) repite «La columna de luz lo envolvió en la entrada de su casa antes de que pudiera terminar de ponerse los zapatos». El zapato vuelve a aparecer en 49 como pago; al tablero le sobra una de las dos puertas de entrada y la apertura seca del 6:03 pierde filo.
   - *Sugerencia:* recortar 13 a una sola imagen que no anticipe 15 (la casa a oscuras detrás / el umbral y la ropa vieja), sin repetir «zapato» ni «luz en la puerta/entrada»; el detalle del zapato se conserva solo en 15 y 49.

4. **MEDIO — Cierre en la casa: costura del cruce por la repisa (437–439).**
   - *Qué falla:* con la propuesta 1 aplicada, la repisa une las ventanas de los dormitorios sobre el pasillo lateral (canon D01, cap. 1), pero Ren aparece «frente a su casa» (419) y la charla ocurre junto a «la reja» (491, 487). El texto no dice cómo llega Aoi hasta él (¿bajó?, ¿estaba Ren ya dentro?, ¿qué es «la reja»?) y, además, Aoi estaba en casa de los Aizaki al iniciar C (167) sin que se diga cuándo volvió a la suya. La corrección de canon es válida; lo que queda es la puesta en escena.
   - *Sugerencia:* añadir una cláusula corta que sitúe el cruce («Aoi cruzó por la repisa hasta la ventana de Ren…» o «…y bajó al portal») y, si se quiere, un puente de tres palabras en C/F que indique que volvió a su casa. No hace falta tocar nada más.

5. **MENOR — Puesta en escena de C en forma de inventario (167).**
   - *Qué falla:* «Miyako sostenía la taza. Takumi estaba sentado, con los brazos cruzados. Yui tenía la tablet en la mesa. Aoi estaba sentada cerca de la pantalla.» encadena cuatro «estaba/tenía» y anticipa gestos que llegan dos líneas después (Yui abre la boca, 177; Miyako aprieta la taza, 181; Takumi calla, 179). Además, el mismo párrafo alterna «la sala» (187) y «el salón» (215) para la misma habitación.
   - *Sugerencia:* condensar la lista a dos gestos y un dato de lugar (pantalla, taza, tablet), o reducirla a una línea; unificar «sala»/«salón».

6. **MENOR — Doble explicación de la mano alzada (257–259).**
   - *Qué falla:* «Ren levantó una mano sin pensarlo.» (257, intocable) y la nueva línea «El brazo se le alzó antes de que la decisión llegara.» (259) dicen lo mismo dos veces seguidas.
   - *Sugerencia:* conservar 257 y dejar de 259 solo lo que añade (Mika se tensa, le tira de la manga, «¿Qué haces?»), quitando la primera frase o fundiéndola.

7. **MENOR — Foco en F y un «su» ambiguo.**
   - *Qué falla:* en 439 «No encontró nada, y eso no la tranquilizó.» atribuye un interior a Aoi dentro del foco de Ren; y en 323 «Todo su peso se fue hacia adelante.» deja un «su» que puede leerse como de la mujer de la roca y no de la chica de las luces.
   - *Sugerencia:* mostrar el desasosiego de Aoi con un gesto externo (si se quiere foco estricto) y escribir «el peso de la chica» o «su peso» con el sujeto explícito en la frase anterior de la medición.

*Resto de observaciones (sin acción obligatoria en este borrador):* «calma» dos veces en 87–89 («sospechosamente competitiva» / «calma deliberada»); «Mika soltó un silbido bajo.» (303) y «Ren no tuvo respuesta para eso.» (161) coinciden literalmente con el cap. 13 (l. 313 y l. 41), pero son herencia del publicado, no de la ampliación; el intercambio de nombres (95–97) se conserva tal cual, como manda el plan, aunque el cap. 13 lo vuelva a presentar (ya contemplado en los acuerdos del Lote 2 para el 13).

---

## 9. Recomendación priorizada

- **Sí, apto para aprobación** una vez resueltos (o descartados por el autor) los puntos 1 y 2, que son los que un lector notaría: el doble remate de Mika con la fórmula repetida y el «hombre» sin referente. Ambos se arreglan con recortes/referencias de 1–2 líneas, sin salir del plan ni tocar techos ni canon.
- **Punto 3 (apertura)** y **punto 4 (repisa/reja)** conviene resolverlos en la misma pasada: son de bajo coste y afectan a la primera y a la última impresión del capítulo.
- **Puntos 5–7:** opcionales de pulido.
- Tras la edición, recontar (debe seguir en 2.050–2.150) y pasar `Utilidades/auditar-duplicados.ps1` antes de elevar la propuesta de sustitución del definitivo.
