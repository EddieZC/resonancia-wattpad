# Desarrollo editorial — Tercera pasada (misterio) — Capítulo 09: "El Cielo Se Rompió" (Arco 1, final de arco)

**Revisado (solo lectura):** `Revision IA/Arco 1 - Cap 09/borrador.md` (281 líneas; ~1.833 palabras estimadas).
**Cotejo:** `Revision IA/Arco 1 - Cap 09/borrador-correccion-1.md` (265 líneas; versión previa a los 8 beats, ya corregida); `desarrollo-correccion.md` y `continuidad-correccion.md` (2.ª pasada); capítulo definitivo `ARCO 1 - EL CIELO ANTES DE ROMPERSE/Capitulo 09 - El Cielo Se Rompió.md` (262 líneas; aún sin los beats); caps. 1, 3, 5–8 y 10 para ecos; `01`, `04` (protocolo), `06` (entradas 9–10), `07`, `08` §6/§8/§9.2.
**Modo:** B (tercera pasada de desarrollo editorial, solo notas). Sin `plan.md` ni prompt. No se modifica el capítulo ni ningún otro archivo.
**Fecha:** 23/12/2026.

---

## Veredicto general

**Sin BLOQUEANTES. 2 GRAVES, 3 MEDIOS y 2 MENORES, todos concentrados en la colocación y la forma de los 8 beats nuevos** (el cuerpo corregido en la 2.ª pasada —glitch, portón, tablet, cierre— no empeora y sigue con 0 problemas). Los 8 beats **suman misterio real**: la mitad rinde con semillas ya plantadas (la línea blanca que atraviesa la Luna en el cap. 1; el "No fue reflejo" del mismo capítulo; el zumbido del cap. 8; los animales del martes) y ninguno adelanta nombres, facciones, cifras ni causas. El problema no es el *qué* ni el *cuánto* (≈1.833 palabras, dentro de 1.600–2.000 y bajo el tope de 2.000 que pidió el autor), sino el **dónde**: uno parte el bloque de los 4 mensajes de sistema, tres se apilan alrededor del anuncio, cuatro saturan la escena 5 con la misma fórmula (anomalía mínima + negación) y el último sustituye el cierre canónico de `06`. El capítulo conserva su función de final de arco y su gancho; corrigiendo ubicaciones y condensando uno o dos beats, la capa de misterio queda limpia.

---

## Extensión y techos

### Extensión

| Concepto | Palabras |
|---|---:|
| Definitivo aprobado (`08` §8, 23/12/2026) | 1.603 |
| Diferencia neta de la 1.ª pasada (glitch − condensación del portón; estimada en 2.ª pasada) | +22 |
| Cuerpo base de `borrador.md` (idéntico a `borrador-correccion-1.md`; cotejado línea a línea: solo cambian los beats y sus líneas en blanco) | ≈1.625 |
| 8 beats nuevos (conteo manual: 33 + 28 + 35 + 35 + 13 + 38 + 14 + 12) | +208 |
| **Total estimado** | **≈1.833** |

- **Dentro de D11–D12 (1.600–2.000)** y por debajo de 2.000 (margen ≈167). Confirmar con `Utilidades/contar-palabras.ps1` (margen ±15). No hay relleno: cada beat añade una anomalía distinta; los que sobran son por redundancia o ubicación (ver hallazgos), no por palabras de más.
- **Estructura formal:** encabezado de 3 líneas + `---` (l. 1–7); **4 separadores `***`** (l. 41, 63, 173, 215) = 5 escenas; `---` solo en l. 7; cierre `**FIN DEL ARCO 1.**` en línea propia (l. 281), sin "Continuará…". 281 líneas (267 + 2 por beat). Correcto.
- **Reparto de los beats por escena:** escena 1 → 1 (l. 35); escena 2 → 0; escena 3 → 3 (l. 73, 87, 97); escena 4 → 0; escena 5 → 4 (l. 219, 225, 239, 279). Las dos escenas humanas (2 y 4) quedan limpias: acierto. Que la escena 5 cargue la mitad de los beats es lo que produce la saturación del hallazgo 4.

### Techos y formato (detección rápida)

| Patrón | Conteo ahora | Techo / regla | Estado | Citas (l. de `borrador.md`) |
|---|---:|---|---|---|
| `Como si…` | **2** | ≤ 2,5 | **Dentro** (sin cambio por los beats) | l. 223 "Como si alguien hubiera rajado la realidad."; l. 277 "como si se prepararan para escuchar." (l. 13 "Como una nota" no cuenta; l. 73 "como todos los demás" no es `como si`) |
| `Demasiado + adjetivo` | **0** propios (1 en cita) | ≤ 1,2 | Dentro | l. 249 "ya es demasiado tarde" (cita del foro, cap. 4) |
| `por primera vez` | **0** | ≤ 12 saga | Dentro | — |
| `…en el pecho` | **0** | motivos 1, 9, 24, 27, 32 | Dentro (no se usó en l. 235) | l. 235 "una presión bajo la camiseta, un calor sin forma" |
| `—Lo sé.` | **1** | ≤ 8 saga | Dentro | l. 189 (remate del chiste; sin cambios) |
| `—No lo sé.` | **0** | ≤ 8 saga | Dentro | — |
| `—¿Por qué?` (fórmula) | **0** | ≤ 8 saga | Dentro | — |
| Remates "Nadie…" en narración | **2** | textura | Igual que en 2.ª pasada | l. 55 "Nadie respondió."; l. 57 "Nadie podía." (l. 115 es diálogo; l. 91 no es remate); los beats no añaden ninguno |
| Viñetas de anónimos | **2 viñetas + 2 miniaturas nuevas = 4** | textura | Subió | l. 75 (señora/hombre/niño), l. 99 (hombre/mujer/hijo); nuevas: l. 73 (perro sin collar), l. 97 (vecino). Ver hallazgo 7 |
| Bloques de diálogo de 3+ líneas repetidos | **0** | 0 | Dentro | Los beats no añaden diálogo. Ecos de 2 líneas del cap. 6 ("—No me sueltes" / "—No pienso hacerlo.", l. 269–273) sin cambio. **Falta ejecutar `Utilidades/auditar-duplicados.ps1`** (sin shell en esta pasada) |
| Comillas tipográficas / `…` | **0 / 0** | 0 | Dentro | Comillas rectas en los 4 mensajes (l. 79, 83, 85, 89), en "Se busca dignidad de Ren" (l. 181) y en la cita del foro (l. 249) |
| Números | "6:02 a.m." (l. 27); "1,7 %" y "1 %" (l. 249) | coma decimal, espacio antes de `%` | Dentro | Los beats no añaden cifras ni horas |
| Diálogo / atribución / raya | Sin cambios | `07` | Correcto | Los beats no tocan diálogo |

- **Secuencia canónica del sistema:** l. 79 **"CIVILIZACIÓN TERRESTRE."** → l. 83 **"CONFIRMACIÓN ACEPTADA."** → l. 85 **"EVALUACIÓN APROBADA."** → l. 89 **"PREPÁRENSE PARA LA CLASIFICACIÓN."** Texto, orden y negrita intactos (`04` §PROTOCOLO; D06). Única objeción: el beat 3 (l. 87) se intercala entre la 3.ª y la 4.ª línea (ver hallazgo 1).
- **Cierre:** `**FIN DEL ARCO 1.**` correcto y legible (l. 281). Lo que cambia es la línea narrativa que lo precede (l. 279; ver hallazgo 2).

### Repeticiones y textura introducidas por los beats (detección rápida)

| Forma | Antes (`borrador-correccion-1.md`) | Ahora | Nuevas por beats | Líneas ahora |
|---|---:|---:|---|---|
| `volvió` | 7 | **10** | +3 | l. 19, 33, **35**, **97**, 123, 147, 213, 217, **239**, 249 (+ "volvemos" l. 177) |
| `seguía / seguían / siguieron / siguió` | 9 | **13** | +4 | l. 51, **73**, 101, 119, 141, 165, 179, **219**, **225**, 237, 251, 275, **279** |
| `instante` | 2 | **5** | +3 | l. 31, **35**, **87**, 123, **239** |
| `pantalla(s)` | 7 | **10** | +3 | l. 29, **35**, 39, 77, **87**, 95, **97**, 153, 159, 169 |
| `misma / mismo` | 4 | **7** | +3 | l. 31, **35 (×3)**, 37, 231, 255 |
| `parpadeo` (+ `parpadeó`) | 1 | 2 (+1) | +1 | l. 39 "fue un parpadeo"; **l. 87** "menos que un parpadeo. Aoi parpadeó" |
| `grieta` | 2 | **3** | +1 | l. 221, **225**, 275 |
| `reflej*` | 1 | 2 | +1 | l. 69 "reflejarla"; **l. 225** "se reflejó" |
| Miniaturas anónimas | 2 | **4** | +2 | l. **73**, 75, **97**, 99 |

- Ecos aprovechables (no son tics): "fue un parpadeo" (l. 39) → "menos que un parpadeo" (l. 87) puede leerse como gradación deliberada (el fallo duró un parpadeo; los signos, menos), si se conserva esa intención; "un rectángulo blanco" (l. 97) → "seguían rectas" (l. 279); "los escaparates" (l. 97 y 225). Solo hay que decidir si son motivo o coincidencia.

---

## Los 8 beats: evaluación beat por beat

| # | Línea | Beat (cita breve) | Qué aporta | Veredicto |
|---|---|---|---|---|
| 1 | 35 | "todos los relojes y las pantallas del barrio marcaron la misma hora equivocada… Después cada reloj volvió a la suya." | Sincronía inexplicable: un agente coordinado; no revela causa. Idea buena, forma redundante | **Conservar la idea; fundir o recolocar.** Repite l. 33 ("la hora saltó y volvió a su sitio"), choca con "quedaron en negro"/"sin mostrar nada" (l. 33, 39) al decir que las *pantallas* marcaron hora, y suma 3 "misma", 1 "volvió" y 1 "instante" a dos líneas ya cargadas. Fundir en l. 33 o poner tras l. 37; reducir "misma" a una y sustituir "pantallas" por relojes/despertadores/carteles; "en cada muñeca" puede leerse como muñeca de juguete (ver hallazgos 5 y 6) |
| 2 | 73 | "un perro sin collar seguía sentado. No miraba el cielo como todos los demás: miraba a Ren. No ladró, y Ren lo notó." | Algo animal "señala" a Ren en vez de mirar el cielo; enlaza con perros/pájaros del cap. 8 (l. 27) y con el perro que ladra una vez en cap. 10 l. 27 | **Conservar condensado y fundido en l. 71.** "Los perros ya no ladraban" + "No ladró" repiten la misma información en dos líneas; "seguía sentado" es el 1.º de cuatro "seguía" de los beats. Dejar "un perro sin collar miraba a Ren en vez del cielo" y decidir si "miraba a Ren" se registra como pista o se deja ambiental (no tiene pago previsto en `08`) |
| 3 | 87 | "Entre un mensaje y el siguiente… unos signos que no pertenecían a ningún idioma… Aoi parpadeó y ya no estaban; Ren sí los vio." | Primera escritura no traducida del sistema; Ren ve lo que Aoi no (percepción anómala, coherente con su lectura bloqueada y con su "ni siquiera parpadeó" del cap. 1) | **Mover.** Parte el bloque de los 4 mensajes justo antes de la línea más grave y reutiliza "parpadeo"/"instante". Llevarlo detrás de l. 89 (y ajustar el arranque "Entre un mensaje y el siguiente") y aclarar la frase de Aoi: hoy "Aoi parpadeó y ya no estaban" admite leer que Aoi también los vio y parpadeó (ver hallazgo 1) |
| 4 | 97 | "Una sola pantalla permaneció encendida al fondo de la calle, en un escaparate: un rectángulo blanco, sin imagen. Cuando un vecino se acercó, se apagó. El vecino esperó un momento y volvió con los demás." | Contrapunto a "no hubo instrucciones" (l. 95): queda un canal abierto que se cierra al acercarse; pre-eco del "se volvió blanca" del cap. 10 (l. 199) | **Conservar en su sitio; corregir el roce con l. 95.** "Las pantallas… quedaron en negro" (l. 95) choca con "una sola permaneció encendida" (l. 97): calificar ("las demás", "casi todas"). "Volvió con los demás" es ambiguo ("regresó junto a los demás" / "se volvió como los demás"): precisar. Añade la 3.ª/4.ª miniatura anónima (hallazgo 7) |
| 5 | 219 | "Bajaba del lado del cielo donde la Luna seguía pálida contra el amanecer." | **El mejor beat.** Da origen direccional a la grieta y rinde con la semilla del cap. 1 ("una línea blanca la atravesó", l. 399; cap. 3 l. 29), con la luz geométrica sobre la Luna del cap. 5 (l. 201) y con "casi como una grieta fugaz" del cap. 7 (l. 383). No nombra nada | **Conservar casi entero.** Solo pulir el arranque: "Bajaba" queda como fragmento con sujeto elidido tras el corte de párrafo (la línea de luz) y "seguía" engorda la serie de "seguía". Una mención explícita al sujeto ("La línea bajaba…") o variar "seguía pálida" → "pálida" evita la microrelectura |
| 6 | 225 | "La luz de la grieta atravesó el cielo, pero no llegó a la calle. La acera y los edificios siguieron en penumbra. No proyectó sombra ni se reflejó en ninguna superficie; ni siquiera los escaparates devolvieron un brillo." | Regla inquietante: la luz no interactúa con el mundo físico; rima con "No fue reflejo." (cap. 1 l. 401); prepara el beat 8 | **Condensar.** "Atravesó el cielo" repite el "cruzó el cielo" de l. 217 (dos líneas antes) y encadena cuatro negaciones. Dejar una o dos ("no llegó a la calle… no se reflejó en ninguna superficie") y conservar el eco del escaparate solo si se queda el beat 4. Si se mueve o se quita el beat 8, "no se reflejó" puede quedarse o no según se quiera sembrar |
| 7 | 239 | "Al llegar a cuatro, el zumbido se cortó un instante. Después volvió, más bajo." | Primer indicio de que el zumbido responde a Ren (o a su calma: el método del padre, "Control antes que fuerza"). Es el beat más ligado al personaje | **Conservar, fusionándolo con l. 237.** "Contó hasta cuatro" (l. 237) y "Al llegar a cuatro" (l. 239) repiten el número en dos párrafos seguidos; además suma un "instante" y un "volvió" a una zona que ya tiene "se volvió gris" (l. 213), "volvió la vista" (l. 217) y "volvió a su memoria" (l. 249). Ojo: Ren, definido por observar, no registra el corte; si se quiere, un mínimo de registro basta (o dejarlo sin comentario a propósito: el lector lo ve antes que él) |
| 8 | 279 | "En el cristal de la ventana de Ren, las estructuras seguían rectas." | Idea potente (el reflejo no coincide → ¿qué son las estructuras?, ¿otra capa?) y enlaza con la ventana de Ren (cap. 2, l. 115; "la ventana compartida", l. 181) | **Reubicar antes de l. 277** para que el cierre canónico de `06` siga siendo la inclinación; si el autor lo quiere como última línea, anclarlo ("A sus espaldas…", "Desde el portón…") y actualizar `06` cierre, ficha 09 y `08` §6 (ver hallazgo 2) |

**Patrón de conjunto:** los 8 beats comparten la misma fórmula —escena mínima (1–3 frases) + negación ("No…", "sin…") + anomalía sin explicación— y solo 3 de los 8 tocan a un personaje (Ren nota el perro, ve los signos, cuenta hasta cuatro). Leídos seguidos suenan a la misma nota: es el riesgo de "lista de tics" (hallazgos 4 y 6). Repartir el registro entre los personajes (Aoi o un vecino que reaccione a una de las anomalías) rompe la monotonía sin añadir información ni resolver nada.

---

## Ritmo, estructura y cierre

- **Apertura (l. 9–39):** sigue siendo una imagen fuerte sin explicación; el beat 1 alarga el glitch pero no cambia el arranque ni el anclaje horario (l. 27). Efecto neto: neutro con la forma actual (redundante con l. 33); si se funde con l. 33 o se pasa tras l. 37, la apertura gana ("la misma hora equivocada" es un detalle mejor que "volvió a su sitio").
- **Anuncio (l. 77–99):** aquí está la sobrecarga. El bloque canónico de los 4 mensajes queda ahora rodeado de tres anomalías nuevas (perro l. 73, signos l. 87, pantalla l. 97) en 25 líneas. Los mensajes siguen completos y en orden, pero el beat 3 se mete **entre la 3.ª y la 4.ª**, justo antes de "PREPÁRENSE PARA LA CLASIFICACIÓN.", y la criba del ritmo (líneas cortas, negrita, una tras otra) se rompe. Con el beat 3 movido tras l. 89 y el perro fundido en l. 71, el anuncio respira y la pantalla encendida (l. 97) funciona como contrapunto a "no hubo instrucciones".
- **Escenas 2 y 4:** intactas y limpias. El contraste entre escenas humanas sin beats y escenas cósmicas cargadas es el reparto correcto; no tocar.
- **Escena 5 (l. 217–279):** es la que más cambia. Antes: 8 párrafos de lo cósmico y luego el giro humano a Aoi y Ren. Ahora: 12 párrafos (l. 217–239) seguidos de anomalías —línea, lado de la Luna, grieta, "como si", luz sin reflejo, silencio, pulso azul, otras, planeta, presión, cuenta, zumbido se corta— antes de que Aoi pregunte "¿Ren?" (l. 243). Nada se procesa por un personaje durante 12 párrafos; las dos únicas notas buenas (Luna, zumbido) se pierden entre la acumulación. Recomendación: dejar los seis motivos canónicos (grieta, pulso azul, presión sin marca, 1,7 %, voz sin nombre, mano) como están; conservar los beats 5 y 7; condensar el 6; y el 8, antes de la inclinación (o registrado como cierre).
- **Final de arco (`07`):**
  1. *Cierra el conflicto principal:* sí (naves + anuncio de evaluación/clasificación; el glitch mundial mantiene su tercer escalón del cap. 8).
  2. *Responde preguntas importantes:* sí (qué se acercaba y qué quiere), sin explicar quién evalúa ni las reglas.
  3. *Deja una revelación nueva:* sí, y los beats la amplían sin sobrepasar "lo que NO debe revelarse": origen lunar de la grieta (l. 219), luz que no se refleja (l. 225), zumbido que obedece a la cuenta (l. 239), reflejo desfasado (l. 279).
  4. *Abre el Arco 2:* sí ("PREPÁRENSE PARA LA CLASIFICACIÓN.", l. 89; Aoi separada de madre y abuela; conversación con Takumi pendiente; canal del sistema vivo en la tablet).
  5. *No termina sin consecuencias:* sí (barrio en la calle, autos atravesados, deudas abiertas, ciudad bloqueada).
- **Gancho:** con el beat 8 en su sitio actual, la última línea narrativa antes de `**FIN DEL ARCO 1.**` es un acertijo óptico y no la amenaza de las estructuras inclinadas (canon de `06` cierre: "La voz no pronuncia el nombre de Ren. Las estructuras se inclinan, como si fueran a escuchar."). Sin ese beat, el cierre funciona como estaba aprobado. Si se reubica el beat 8 antes de l. 277, el gancho vuelve a ser el canónico y el beat 8 suma sin restar.

---

## Claridad: lo que sabe el lector y lo que NO debe revelarse

- **Ningún beat revela** nombres de la Arena, Resonancia, Observadores, Lyra ni alienígenas; no explica quién evalúa, qué es la clasificación, qué mide el porcentaje, qué es el umbral del 1 %, ni deja marca en el cuerpo (l. 235–237 siguen "sin marca"; `08` §5 y §6 intactos en conocimiento de personajes). Tampoco adelanta la plataforma, "ESPEREN." ni el anuncio enmascarado del cap. 10. **Respetado.**
- **Lo que el lector gana a saber:** la anomalía digital sincroniza la hora (l. 35), hay una escritura no traducida (l. 87), queda una pantalla encendida que se apaga al acercarse (l. 97), la grieta viene del lado de la Luna (l. 219), su luz no se refleja ni proyecta sombra (l. 225), el zumbido cesa con la cuenta de Ren (l. 239), un perro lo mira (l. 73), el reflejo de las estructuras no coincide (l. 279). Ningún personaje obtiene información nueva de los beats salvo Ren a medias (ve los signos, nota el perro, cuenta); no hay contradicción con lo que cada uno sabe a esta altura.
- **Huecos de conocimiento que conviene señalar** (no contradicciones; la contradicción fina es del continuity-editor): (a) Ren no menciona en voz alta los signos ni el corte del zumbido — coherente con su reserva, pero justifica que no lo use como prueba; (b) Aoi no ve los signos, cuando es la perceptiva del grupo — no contradice; conviene que la frase no la haga parecer torpe; (c) la grieta deja de coincidir con la física conocida (luz sin reflejo/sombra): si se queda el beat 8, dos anomalías ópticas seguidas piden una tercera respuesta en el Arco 2 o quedarán sueltas.
- **Pistas nuevas que quedarían pendientes de registro** (para ficha 09 y `08` §6 si el autor aprueba los beats): hora equivocada idéntica (l. 35), perro que mira a Ren (l. 73), signos ilegibles (l. 87), pantalla blanca que resiste (l. 97), grieta del lado de la Luna (l. 219), luz sin reflejo (l. 225), zumbido que corta (l. 239), reflejo desfasado (l. 279). Hoy la ficha 09 no recoge ninguna y `08` §6 solo tiene pendiente el glitch (ya escrito en l. 31–39).

---

## Ecos con capítulos previos y con el cap. 10

- **Cap. 1:** l. 399 "una línea blanca la atravesó" (la Luna) y l. 401 "No fue reflejo." → los beats 5 y 6 (l. 219, 225) son ecos que devuelven la semilla más antigua de la novela; el beat 5 conviene conservarlo por eso. Además cap. 1 l. 205 "Ni siquiera parpadeó" (Ren) rima con "Ren sí los vio" (l. 87) y "menos que un parpadeo".
- **Cap. 3:** l. 29 "aquella línea blanca atravesando la Luna"; l. 283 "otra pantalla seguía encendida" (vecino grabando desde una ventana) → eco del beat 4; no es calco.
- **Caps. 5–6:** luz geométrica sobre la Luna (cap. 5, l. 201), "La Luna parecía tranquila" (cap. 6, l. 289), patrones en vecindad lunar (cap. 6, l. 25, 227) → el beat 5 no los contradice; "seguía pálida" hereda bien de "parecía tranquila".
- **Cap. 7:** l. 353 "El jueves, sobre la Luna, tres segundos antes de que su padre le dijera que cerrara la ventana"; l. 383 "casi como una grieta fugaz" → la grieta de l. 221 cumple el presagio; el beat 5 añade el lado exacto.
- **Cap. 8:** l. 27 perros del barrio ladran a las 7:14 p.m.; l. 121 "Todas las pantallas de la casa parpadearon"; l. 145 "las pantallas volvieron a mostrar lo de antes"; l. 159 "un zumbido grave cruzó el aire… Venía del cielo, no de ningún aparato"; l. 431 zumbido y "pantalla encendida". El beat 7 no contradice ese origen (el zumbido sigue siendo del cielo; se corta y vuelve más bajo). El beat 1 ("mismo/misma") situado cerca de l. 31–37 convive con el motivo "misma" del cap. 8 (l. 37 "la misma línea", l. 109 "la misma pantalla"): es una tic del estilo de la saga, pero en l. 35 queda a 5 usos en 7 líneas. Ningún bloque de 3+ líneas repetido.
- **Cap. 10:** l. 19 estructuras inmóviles; l. 27 "Un perro ladró una vez. Luego se calló."; l. 173 "Ren miró por la ventana"; l. 199 "La pantalla se volvió blanca"; l. 329 "abrió lentamente una grieta de luz en su parte inferior". El beat 2 no choca (perro distinto o negativa; es eco invertido aprovechable); el beat 4 anticipa el "blanco" del cap. 10 sin revelar; el beat 6 no contradice la grieta del cap. 10; el beat 8 no contradice el cap. 10 (allí las estructuras no se reflejan en ninguna frase; el eco es la ventana de l. 173). Nada de esto lo cuenta el capítulo dos veces.

---

## Hallazgos nuevos

**Balance: 0 BLOQUEANTES · 2 GRAVES · 3 MEDIOS · 2 MENORES.** Todos nacen de los 8 beats; el cuerpo corregido en la 2.ª pasada no tiene hallazgos nuevos.

### 1. GRAVE — l. 87: los signos interrumpen el bloque canónico de los 4 mensajes y reutilizan "parpadeo"/"instante"

- **Ubicación:** escena 3; l. 87, entre l. 85 (**"EVALUACIÓN APROBADA."**) y l. 89 (**"PREPÁRENSE PARA LA CLASIFICACIÓN."**).
- **Cita:** "Entre un mensaje y el siguiente, las pantallas mostraron por un instante unos signos que no pertenecían a ningún idioma. Fue menos que un parpadeo. Aoi parpadeó y ya no estaban; Ren sí los vio."
- **Qué falla:** (a) el anuncio en cuatro líneas es el clímax del arco y la única secuencia de sistema en bloque del capítulo; abrir un párrafo de 3 frases entre la 3.ª y la 4.ª rompe la caída de golpe. (b) Justo detrás vienen l. 91–95 (voz sin emoción, vecinos, "no hubo instrucciones"): el beat añade otra anomalía en una zona que ya tiene perro (l. 73), mensajes, reacciones y pantalla (l. 97); tres beats nuevos en 25 líneas. (c) "Aoi parpadeó y ya no estaban; Ren sí los vio" admite leerse como que Aoi *sí* los vio y parpadeó; el contraste pretendido (solo Ren los ve) exige releer. (d) "por un instante… menos que un parpadeo" duplica "fue un parpadeo" (l. 39) y "un instante" (l. 35, 123).
- **Sugerencia:** mover el párrafo **detrás de l. 89** (después de la cuarta línea y antes de l. 91) y cambiar el arranque por uno que no dependa de "entre un mensaje y el siguiente" (p. ej., "Antes de que las pantallas se apagaran…" o "En el filo entre una línea y la siguiente…" si se prefiere conservar la idea). En la frase de Aoi, dejar explícito que no los vio ("Aoi no llegó a verlos; Ren sí." o "Aoi parpadeó en ese momento; Ren los vio."). Conservar solo uno de los dos "parpadeo"/"instante" del beat. Con eso, los 4 mensajes se leen seguidos y el beat conserva su aporte (escritura no traducida + percepción de Ren).

### 2. GRAVE — l. 279: el beat del reflejo sustituye el cierre canónico de `06` y vuelve ambiguo el último gesto

- **Ubicación:** escena 5; l. 279, última línea narrativa antes de `**FIN DEL ARCO 1.**` (l. 281).
- **Citas:** l. 277 "Las estructuras negras se inclinaron ligeramente, como si se prepararan para escuchar."; l. 279 "En el cristal de la ventana de Ren, las estructuras seguían rectas."; `06` (entrada 9): "**Cierre:** **FIN DEL ARCO 1.** La voz no pronuncia el nombre de Ren. Las estructuras se inclinan, como si fueran a escuchar."
- **Qué falla:** (a) El cierre quedó definido en `06` con la inclinación como última imagen; ahora la última imagen es otra y quien solo lea `06`/ficha 09 no la encuentra. No es contradicción de hechos (ambas ocurren), pero sí del cierre. (b) "En el cristal… seguían rectas" puede leerse como que **no** se inclinaron (fue sugestión), lo que debilita la amenaza del arco en su línea final. (c) No hay anclaje espacial: la familia está en el portón; la ventana de Ren (habitación) queda a espaldas o arriba, y el omnisciente salta a ella sin señalizar el cambio. (d) El gancho de final de arco pasa de "las estructuras escuchan / se preparan" a un acertijo óptico, más cerebral que amenazante; y si el beat 6 (l. 225) afirma que la luz "no se reflejó en ninguna superficie", dos anomalías sobre reflejos sin regla declarada pueden leerse como acumulación de rarezas.
- **Sugerencia (dos opciones, en orden de preferencia):** (1) **Mover l. 279 antes de l. 277**, de modo que el orden quede: pulso apagado / grieta abierta (l. 275) → en el cristal las estructuras rectas (l. 279) → las estructuras se inclinan como si fueran a escuchar (l. 277) → `FIN DEL ARCO 1.`; el cierre canónico se restaura y el beat suma (el reflejo llega tarde, no miente). (2) Si el autor quiere conservarlo como última línea, añadir un ancla mínima ("A sus espaldas…", "Desde el portón…") y actualizar `06` (cierre), ficha 09 y `08` §6 para que la imagen final quede registrada y no se lea como error. En ningún caso añadir explicación.

### 3. MEDIO — l. 95–97: "quedaron en negro" choca con "una sola pantalla permaneció encendida"; "volvió con los demás" es ambiguo

- **Ubicación:** l. 95–97.
- **Citas:** l. 95 "Las pantallas mostraron frases breves y luego quedaron en negro; no hubo instrucciones sobre qué hacer después."; l. 97 "Una sola pantalla permaneció encendida al fondo de la calle, en un escaparate: un rectángulo blanco, sin imagen. Cuando un vecino se acercó, se apagó. El vecino esperó un momento y volvió con los demás."
- **Qué falla:** (a) la afirmación absoluta "quedaron en negro" es desmentida por la línea siguiente; con el lector atento se lee como descuido, no como excepción deliberada. (b) "volvió con los demás" puede leerse como "se reunió con los demás" o "se volvió como los demás" (se contuvo/imitó); en una escena de desconcierto la segunda lectura confunde. (c) "Un vecino" anónimo añade la cuarta miniatura anónima del capítulo (ver hallazgo 7); el beat funciona mejor si esta es la única miniatura nueva.
- **Sugerencia:** calificar en l. 95 ("Las demás pantallas quedaron en negro" / "Casi todas quedaron en negro"); en l. 97 cambiar "volvió con los demás" por "regresó junto a los demás" (o "se reunió con los demás"). No tocar el resto del beat: su ubicación tras "no hubo instrucciones" es la correcta.

### 4. MEDIO — Escena 5 (l. 219–239): cuatro beats nuevos apilados, con la misma fórmula y sin que ningún personaje los registre

- **Ubicación:** l. 217–239 (beats 5, 6, 7 y 8; el 8 ya tratado en hallazgo 2).
- **Citas:** l. 219, 225, 235–239 ("El zumbido cambió de tono." → "Al llegar a cuatro, el zumbido se cortó un instante. Después volvió, más bajo.").
- **Qué falla:** la escena ya tenía el motivo canónico más cargado del capítulo (grieta, pulso, presión sin marca, 1,7 %, voz, mano); los beats nuevos la convierten en una sucesión de 12 párrafos de anomalías sin una sola reacción humana entre l. 217 y l. 241 ("Aoi fue la única que advirtió…"). Al compartir los beats la fórmula "escena mínima + negación + anomalía", la lectura los empieza a contar como lista. Además no añaden información a los personajes: solo el narrador los ve.
- **Sugerencia:** (a) **condensar l. 225 a una línea** (quitar "La luz de la grieta atravesó el cielo" porque l. 217 ya dice "cruzó el cielo", y dos de las cuatro negaciones; sirve "No llegó a la calle ni se reflejó en superficie alguna"); (b) conservar l. 219 (Luna) y l. 239 (zumbido) porque son los dos únicos con deuda previa; (c) **fusionar l. 237 y l. 239** para eliminar "contó hasta cuatro / Al llegar a cuatro" en dos párrafos seguidos, y variar el "volvió" del beat (p. ej. "Después siguió, más bajo"); (d) opcional: un mínimo de registro de Aoi o Ren en l. 225 o 239 (una mirada, un silencio, "—¿Viste eso?" seco) para que la anomalía pase por alguien y deje de ser solo del narrador. No añadir más beats ni explicar nada.

### 5. MEDIO — l. 35: el beat de los relojes se pisa con l. 33, acumula "mismo/misma" y "volvió" y devuelve el retorno antes de tiempo

- **Ubicación:** escena 1; l. 33–39.
- **Citas:** l. 31 "En ese mismo instante…"; l. 33 "En los carteles luminosos, la hora saltó y volvió a su sitio."; l. 35 "Por un instante, todos los relojes y las pantallas del barrio marcaron la misma hora equivocada, la misma en cada casa, la misma en cada muñeca. Después cada reloj volvió a la suya."; l. 37 "el mismo corte"; l. 39 "fue un parpadeo. Las pantallas recuperaron su imagen de siempre sin mostrar nada."
- **Qué falla:** (a) l. 33 ya dijo que la hora se fue y volvió; l. 35 lo repite y añade la sincronía ("la misma hora equivocada"), que es lo valioso, pero con el mismo verbo desde el mismo campo semántico. (b) En 7 líneas quedan cinco "mismo/misma" (l. 31, 35 ×3, 37), dos "volvió" (l. 33, 35) y dos "instante" (l. 31, 35), más "hora"/"reloj" repetidos: denso para un párrafo que se lee de golpe. (c) "las pantallas del barrio marcaron… la hora" se cruza con l. 33 ("Monitores encendidos se quedaron en negro") y l. 39 ("sin mostrar nada"): ¿qué pantallas marcan hora? (d) El "retorno" (l. 35) ocurre antes de las líneas que todavía describen alcance mundial (l. 37) y brevedad (l. 39); el orden lógico sería: fallo → alcance → hora equivocada común → retorno.
- **Sugerencia:** fundir l. 35 con l. 33 o trasladarla detrás de l. 37; dentro del beat dejar una sola "misma" ("…marcaron todos la misma hora equivocada, en cada casa, en cada muñeca" o similar); cambiar "pantallas" por "despertadores, relojes de pared y carteles" (sin pantallas que estén en negro); sustituir el segundo "volvió" ("Después cada reloj regresó a su hora"). "En cada muñeca" tiene doble lectura (muñeca de juguete): añadir "en cada muñeca" precedido de "reloj" o reformular ("en cada muñeca, en cada salvapantallas") o quitarlo. Mantener la idea de la hora idéntica: es buena pista.

### 6. MENOR — Los beats suman repeticiones de "volvió", "instante", "seguía" y "pantalla", y heredan ecos de "parpadeo" y de la lista de relojes

- **Ubicación:** l. 35, 73, 87, 97, 219, 225, 239, 279; lista en la tabla de "Repeticiones y textura".
- **Qué falla:** sin ser error, el cuenta sube: `volvió` 7 → 10 (nuevas l. 35, 97, 239; con dos en 33–35 y tres en 213–249), `instante` 2 → 5 (l. 35, 87, 239), `seguía/siguieron` 9 → 13 (l. 73, 219, 225, 279), `pantalla` 7 → 10, `misma/mismo` 4 → 7, `parpadeo` 1 → 2 (+ "parpadeó"). "Relojes" reaparece en l. 35 y l. 77 casi como la misma lista ("todos los relojes y las pantallas del barrio" / "televisores desconectados, teléfonos bloqueados, carteles publicitarios y relojes digitales"). Funciona como motivo, pero en tres escenas la palabra "volvió" y en dos "instante" ya se notan.
- **Sugerencia (sustituciones puntuales, sin tocar sentido):** l. 35 "cada reloj regresó a su hora"; l. 97 "regresó junto a los demás"; l. 239 "Después siguió, más bajo"; l. 87 quitar "por un instante" (ya está "menos que un parpadeo"); l. 73 "estaba sentado" (en vez de "seguía sentado"); l. 219 "la Luna, pálida" (en vez de "seguía pálida"); l. 279 "permanecían rectas"/"continuaban rectas" (si se conserva "seguía" en l. 279, quitar otra); en l. 35, decidir si se acepta "fue un parpadeo" (l. 39) + "menos que un parpadeo" (l. 87) como gradación deliberada o se cambia el segundo. Nada de esto es bloqueante.

### 7. MENOR — l. 73 y l. 97: dos miniaturas anónimas nuevas se suman a las dos que ya había; la fórmula "un vecino que…" se repite

- **Ubicación:** l. 73 (perro sin dueño), l. 75 (señora/hombre/niño), l. 97 (vecino), l. 99 (hombre/mujer/hijo).
- **Citas:** l. 73 "un perro sin collar…"; l. 97 "Cuando un vecino se acercó… El vecino esperó…".
- **Qué falla:** el capítulo tenía dos viñetas de vecinos anónimos (l. 75 y 99, ya fusionadas en la 1.ª pasada); los beats añaden dos más. Cuatro "anónimo + gesto" en escena 3 hacen que el barrio se lea como comparsa y que el lector anticipe la fórmula antes de que llegue el siguiente beat. No es techo formal (es textura), pero van en la misma dirección que el hallazgo 4.
- **Sugerencia:** fundir el perro (l. 73) en la línea ya existente de los perros (l. 71: "Los perros ya no ladraban" + "uno, sin collar, miraba a Ren en vez del cielo") y dejar al vecino de l. 97 como única miniatura nueva (tiene función: la pantalla que se apaga). No añadir la señora/hombre/niño l. 75 ni la pareja l. 99: son canon y funcionan.

---

## Prioridad recomendada

1. **Antes de publicar:** resolver los 2 GRAVES (hallazgos 1 y 2): mover el beat de los signos tras l. 89 y reubicar el beat del reflejo antes de l. 277 (o registrar el cierre nuevo en `06`/ficha/`08` si el autor insiste en él). Con esos dos movimientos (sin tocar una palabra de los 4 mensajes ni de la inclinación) el capítulo recupera el clímax y el cierre canónicos.
2. **Segunda prioridad (MEDIOS):** hallazgo 3 (l. 95–97: "las demás" y "regresó junto a los demás", una línea), hallazgo 5 (l. 35: fundir/recolocar el beat de los relojes y bajar "misma"/"volvió"/"pantallas") y hallazgo 4 (escena 5: condensar l. 225, fusionar 237–239, opcional un registro mínimo).
3. **Opcional (MENORES):** hallazgo 6 (sustituciones de repetición: l. 35, 87, 97, 219, 239, 279) y hallazgo 7 (fundir el perro en l. 71).
4. **Verificación automática:** ejecutar `Utilidades/auditar-duplicados.ps1` y `Utilidades/contar-palabras.ps1` para confirmar 0 bloques duplicados, 0 incidencias de formato y la extensión real (esperada ≈1.833; rango 1.600–2.000; tope del autor: <2.000).
5. **Trámite documental (Archivista/Orquestador, tras aprobación):** registrar los 8 beats como pistas o como ambientales en ficha 09 y `08` §6, y actualizar `06` (entrada 9), `08` §6/§8, `09` y el recuento de palabras (1.603 → ≈1.833). El glitch del Día 10 ya está escrito en l. 31–39 y sigue pendiente de cierre documental.

---

**Resumen operativo:** 0 BLOQUEANTES · 2 GRAVES · 3 MEDIOS · 2 MENORES. Los beats suman; el problema es de ubicación (2), coherencia local (1), acumulación (1–2) y repeticiones (2). No se modificó ningún archivo salvo este `misterio/desarrollo.md`.
