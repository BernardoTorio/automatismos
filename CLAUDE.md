# Automatismos Industriales — I.E.S. Trinidad Arroyo (Palencia)

Web de clase para alumnos de FP (unos 16 años, muchos con problemas de atención): apuntes, prácticas y ejercicios en PDF, animaciones HTML interactivas de los esquemas y tests. Se publica con **GitHub Pages** desde `main`, carpeta raíz: **https://bernardotorio.github.io/automatismos/** (repositorio `BernardoTorio/automatismos`, carpeta local `C:\dev\instituto\automatismos`). Es el modelo de las otras dos webs (domotica, maquinas): **las tres se mueven igual**.

Los alumnos entran desde **códigos QR impresos en los apuntes**, que apuntan a `https://bernardotorio.github.io/automatismos/<archivo>.html`. Por eso:
- **Los nombres de archivo no se cambian nunca**: al corregir algo se sobrescribe el mismo archivo.
- **Las animaciones y los tests se quedan en la raíz**.
- **Los nombres de las pestañas (`#…`) no se cambian**: las animaciones y los tests vuelven a ellas.

## Estructura del repositorio
```
index.html            portada: «Ahora en clase», el curso tema a tema y las pestañas
test_28oct.html       test examen 28 de octubre (T1-T4, P1 y P2)
test_28oct_II.html    test II del 28 de octubre (100 preguntas, con peso en medidas y averías)
test_diciembre.html   test examen de diciembre (Práctica 3)
test_t5_t6.html       test Temas 5 y 6 (100 preguntas)
test_repaso.html      antiguo test: redirige a index.html#tests
medidas.html          práctica de medidas: polímetro (V~, Ω) y pinza en 7 circuitos, ligada a las preguntas de medida
pinza.html            cómo se usa la pinza amperimétrica (pestaña Medidas)
*.html                una animación por archivo
temas/                apuntes en PDF (T1, T2, T3 + R3 resumen, T4, T5, T6)
ejercicios/           problemas en PDF (T6_Ejercicios_Dimensionamiento_protecciones.pdf y sus soluciones, T6_Soluciones_…)
practicas/            prácticas en PDF (P1 … P6, soluciones de la P4, examen práctico y P5_Automatismos_hoja_medidas_y_solucion_5_2.pdf, la hoja de taller de la P5)
.github/, .lycheeignore   revisión de enlaces al subir
subir.bat             publica todo con doble clic
.gitignore            *.zip
```
- Apuntes, prácticas y ejercicios se suben **solo en PDF** (nunca .docx); para actualizar uno, se sustituye el PDF con el **mismo nombre**.
- El Tema 3 se llama **«Conexionado básico II»** (no «Conexionado complejo»).

## index.html
- Arriba, **«Ahora en clase»**: apuntes, ejercicios y animaciones del tema que se está dando. Al pasar de tema solo se cambia `var HOY = 6;` (al final del archivo); los temas están en la lista `T` de debajo.
- Pestañas: `#inicio` («Por temas», por defecto: el curso tema a tema, el último arriba), `#temas` (Apuntes), `#practicas`, `#ejercicios`, `#animaciones`, `#tests` y `#medidas`. Secciones con id `sec-inicio`, `sec-temas`… para que el navegador no salte al abrir con `#…`.
- En las demás páginas, la miga «Automatismos» lleva a `index.html`.
- **Marca «✓ vista»** (`localStorage`, clave `visto:<archivo>`): la pone la portada al tocar una tarjeta y cada animación de los Temas 5 y 6 y cada solución de las Prácticas 1 a 5 al abrirse (también desde un QR, y también si la dirección llega sin `.html`: se le añade). No se marca en tests ni en medidas (tampoco `pinza.html`).
- Temas, Prácticas y Ejercicios: un recuadro por PDF con enlace `download`; si aún no está en el servidor, un `fetch HEAD` lo marca en gris como «próximamente».
- Ejercicios: los PDF y, debajo, las animaciones que ayudan a hacerlos (también salen en Animaciones); esas vuelven a `index.html#ejercicios`.
- Animaciones: una tarjeta por animación (número, título y una línea), en el orden de los apuntes; grupos en orden cronológico. Las soluciones animadas de las prácticas salen en dos sitios: Prácticas y Animaciones.
- **Cada grupo de práctica empieza por las animaciones del tema que la explican** (con T), igual en Prácticas y en Animaciones, y después sus soluciones (con P): P1 → T3.1; P2 → T3.3 (las dos), T3.4, T3.5, T3.7 y T3.8; P3 → T3.9; P4 → T5.2 y T5.5; P5 → T3.6, T3.10, T5.2, T5.5 y T5.9, y después P5.1a, P5.1b, P5.2 y P5.3; P6 → T5.2 y T5.5, y después P6.1 … P6.4. Los grupos se llaman «Práctica n · animaciones del tema y soluciones» (la 4: «Práctica 4 · para qué se usa cada temporizador y soluciones»). Al añadir una animación de un tema, mirar si alguna práctica la usa y ponerla también en su grupo.
- Tests: una tarjeta por test; el test vuelve a `index.html#tests`.
- **Letra delante del número (T, P, E)**, igual en las tres webs: **T** si explica un apartado del tema (`T5.5`), **P** si es la solución de un ejercicio de una práctica (`P4.1`, `P3.2 y 3.3`), **E** si es un ejercicio suelto, como los de los exámenes (`E1`). Va en las tarjetas, en «Ahora en clase» (`ruta` y `chips`), en la tira, en la última miga, en el título y en el botón «Siguiente». Tests y medidas no llevan letra.

## Retoques de interfaz y distribución de la portada
Iguales en las cinco webs (automatismos, domotica, maquinas, RecuperacionAutomatismos y provisional). Solo en `index.html`: dos bloques de CSS al final del `<style>`, «retoques de interfaz (29/11/2026)» y «distribución (29/11/2026)». **Si se rehace o se copia la portada, no se pueden perder** (copia en `claude/automatismos/recuperacion_interfaz_estado.md`, proyecto «Materiales para instituto»).
- **Distribución**: tarjetas (`.cards2`) en **4 columnas en el ordenador** (desde 1000 px; la página pasa de 860 a 1180 px) y **2 en el móvil**, con el número arriba y el título y la descripción debajo («es una web de clase, tiene que organizar conocimientos, debe ser seria»).
- **Retoques**: accesos de cada tema a 44 px; al pulsar, los botones **se hunden 2 px, como un pulsador del aula**, y las tarjetas cambian de fondo; títulos con `text-wrap: balance`; foco de teclado con el **recuadro amarillo de un pulsador fijado** (`#F2B400`); por la barra verde de «Ahora en clase» y del tema de ahora bajan **los puntos amarillos de la corriente** (`#FFE28A`). Con «reducir movimiento», ni se hunden ni se mueven.
- No aplicado (cambia el aspecto; lo decide el profesor): radios concéntricos, sombras en vez de bordes y letra más fina en Mac.

## Tests
- Mapa de preguntas a la izquierda (verde, rojo, gris) y «Cómo vas» a la derecha; en el móvil, una barra abajo que abre el mapa.
- El test a medias **se guarda solo en ese navegador** (`localStorage`, `testProg:<archivo>`): al volver, «Seguir donde lo dejé» o «Borrarlo». Se borra al terminarlo entero.
- «En orden» coincide con el test en papel (mismo número y mismo orden de respuestas).
- **Nada de medir tensión en el contactor que no está activado**: en la fuerza de la inversión de giro no se pregunta la tensión en los 1-3-5 / 2-4-6 del contactor que no está activado ni en sus puentes (tienen tensión por los puentes, pero las animaciones los pintan sin ella y el alumno se lía). Sí se puede preguntar la **corriente** (la pinza marca 0 A) y la tensión en lo común (entrada de -Q1, térmico, motor).
- **Letras en los puntos de medida**:
  - En cada esquema sobre el que se mide, los tornillos que se usan llevan una **letra en una bolita amarilla** (A, B, C…), una serie por figura. Sin I, L, N ni O (se confunden con 1, la fase, el neutro y el 0).
  - En `DATA` se escriben con la letra en círculo (`Ⓐ`, `Ⓑ`…): `pts()` la pinta como la bolita, y así no se confunde con las opciones A-B-C-D ni con `-F2`, `-H1`, `-KM1`.
  - La pregunta lleva solo la letra («negra en N y roja en Ⓓ»); el **«¿Por qué?» empieza diciendo qué tornillo es** («Ⓓ es el 3 de -S1.»). `L` y `N` se siguen llamando así.
  - La letra va a la izquierda del hilo con una guía hasta el tornillo; si no cabe, al lado del número. En la fuerza solo caben en los hilos de fuera (L1 y L3): las medidas entre fases se hacen entre esos dos.
  - Las figuras van dentro de cada test (`IMGS`, en base64) y una misma figura se repite en varios tests: si se cambia, se cambia en todos.
  - `medidas.html`: las tareas ligadas a una pregunta dicen el tornillo y, entre paréntesis, la letra del dibujo del test.

### Cómo se escriben las preguntas de un test (lo pidió el profesor)
Vale para **todo test que se pida**, en la web, en papel o en un examen, y es igual en las tres asignaturas:
- **De los repasos ya hechos, como mucho 20 de cada 50** (el 40 %). Las demás se crean **nuevas pero parecidas**: otra situación, otro punto de medida u otros datos. Cambiar solo los nombres de los aparatos no es una pregunta nueva.
- **La letra buena va repartida**: no hace falta el mismo número de cada una, pero no se puede repetir siempre la misma.
- **La buena no es siempre la más larga**: como mucho en el 30 % de las preguntas. Tampoco siempre la más corta.
- **En los exámenes, cada fallo resta la mitad de lo que vale un acierto**; las preguntas en blanco no restan. El examen lo dice con estas palabras: «Cada acierto vale 0,04 puntos; cada fallo resta la mitad (0,02); las preguntas en blanco no restan» (con los puntos que toquen).
- Las tres primeras **se cuentan con un programa** antes de entregar el test.

## Animaciones del Tema 3 · Conexionado básico II
| Apdo. | Archivo | Qué muestra |
|---|---|---|
| 3.1 | `pulsadores_na.html` | 3 NA en paralelo (→ KM1) y 3 NA en serie (→ KM2) |
| 3.2 | `pulsadores_nc.html` | 3 NC en serie (→ KM1) y 3 NC en paralelo (→ KM2) |
| 3.3 | `realimentacion.html` | Marcha-paro con prioridad al paro, pilotos H1/H2, quitar el 13-14 |
| 3.3 | `realimentacion_marcha.html` | Realimentación con prioridad a la marcha (paro solo en la rama del 13-14) |
| 3.4 | `combinaciones.html` | Paros S1‖S2 en serie con S3; marchas (S4+S5 en serie) ‖ S6 ‖ 13-14 |
| 3.5 | `condicionada.html` | Activación condicionada: 53-54 de KM1 en serie con la bobina de KM2 |
| 3.6 | `enclavamiento.html` | Enclavamiento con los 61-62; sin él → cortocircuito |
| 3.7 | `rele_auxiliar.html` | KA1 con 3 conmutados (11-12-14, 21-22-24, 31-32-34) maneja KM1, H1, H2 |
| 3.8 | `rele_base.html` | Base (1-14), pegatina de dos fabricantes y esquema; modos Explorar / Polímetro / Reto |
| 3.9 | `arranque_motor.html` | Arranque directo: fuerza + mando, térmico con sobrecarga y RESET |
| 3.10 | `inversion_giro.html` | Inversión de giro: fuerza (KM2 cruza L1-L3) + mando con enclavamiento y F2 |

## Animaciones del Tema 5 · Temporizadores y cambio de sentido
| Apdo. | Archivo | Qué muestra |
|---|---|---|
| 5.2 | `cronograma_temporizadores.html` | Un pulsador da tensión a la vez a -KT1 (a la conexión) y -KT2 (a la desconexión): cronograma en directo con los 67-68 y los 55-56; pulsos cortos, cámara lenta y congelar |
| 5.5 | `usos_temporizadores.html` | Para qué se usa un temporizador: los cuatro usos de la Práctica 4 y un quinto que no sale en ella (ver abajo). Se abre en un caso con `#1`…`#5` |
| 5.9 | `puentes_inversion.html` | Los puentes de la inversión, en dos partes (`#1`, `#2`): 1 · Dónde se cruza (cableado de frente, cruce arriba —el del aula— o abajo —el de antes—, qué fase llega a U1-V1-W1); 2 · Tensión sin corriente («Cómo es de verdad» / «Cómo lo pintamos», puntos Ⓐ-Ⓓ con polímetro y pinza) |

- Vuelven a `index.html#animaciones`, llevan la tira del tema (`.t6nav`, «Tema 5 · n de 3») y el botón grande «Siguiente», y se marcan como vistas al abrirse. Si se añade otra animación del tema, hay que actualizar la tira en todas.
- **Los cinco usos de 5.5**: 1 se para solo (conexión + 55-56 en serie); 2 arranca más tarde (-KT1 realimentado con su 13-14 y su 67-68 alimenta -KM1); 3 sigue un rato más (desconexión + 67-68); 4 hay que mantener pulsado (-KT1 detrás del NA de la marcha y su 67-68 en paralelo con el 13-14 de -KM1); 5 filtro de señales dudosas (el montaje del 3 con un detector que da una señal que va y viene: el temporizador a la desconexión le da inercia).
- Cada caso de 5.5 lleva tres columnas: **la parte del mando que hace falta** (sin -Q2, sin 95-96, sin fuerza y sin pilotos), **el cronograma** (uno de ejemplo ya dibujado; «Ver cómo funciona» lo repite paso a paso; al tocar un pulsador se dibuja en directo) y **«Para qué sirve»** (a la derecha y no debajo, porque así se pidió); «Qué está pasando» va debajo.
- Los cronogramas de 5.5 llevan **pocas filas** (con muchas, lían; están en `rows`, e `ivRow` dice dónde va la flecha del tiempo): el del caso 1, solo la marcha -S2, la bobina de -KT1 (con la flecha T) y -KM1, **sin -S1 y sin el 55-56**; el del 5, solo el detector y el motor. El caso 3 lleva un cajón con **la diferencia con el 1**: en el 3 cada pulsación reinicia el tiempo; en el 1, no.
- 5.5 **no da las soluciones de la Práctica 4**, solo las piezas: no lleva los cronogramas de la 4.5 ni de la 4.8 (se entregan); de esos dos ejercicios solo dice, con las palabras de la pista del enunciado, qué casos se juntan.
- `usos_temporizadores.html` sale en tres sitios: en Animaciones (Tema 5) y en los dos grupos de la Práctica 4 (Animaciones y Prácticas), detrás de T5.2.
- En las animaciones de temporizadores, **la ruleta va de 1 a 5 s** (por defecto, 3 s). En 5.2, «Pulsos cortos» son de medio segundo.
- Temporizador del aula: bloque temporizado delante del contactor; -KT1 tiene A1-A2, su 13-14 y los temporizados **55-56 (NC)** y **67-68 (NA)**. Paraguas `(` a la conexión y `)` a la desconexión; bobina con cuadro aspado (conexión) o relleno (desconexión).

## Soluciones animadas de las prácticas
- Llevan bajo la barra la tira `.t6nav` del grupo («Práctica n · k de N») y al final el botón grande «Siguiente» (en la última: «Has llegado al final de la Práctica n · Volver a las prácticas»), vuelven a `index.html#practicas` y se marcan como vistas al abrirse. Si se añade una solución, hay que rehacer la tira en todas las del grupo.
- Práctica 4: `p4_1_bomba_riego.html` … `p4_8_baliza.html` (pasos P4.1 … P4.8). Salen en Prácticas (el PDF de soluciones no se publica) y en Animaciones («Práctica 4 · animaciones de las soluciones»).
- Práctica 5: `p5_1a_inversion_giro.html` (P5.1a), `p5_1b_cambio_directo.html` (P5.1b), `p5_2_ida_vuelta.html` (P5.2, la que se monta) y `p5_3_inversion_pausa.html` (P5.3, ida y vuelta sin fin, vista desde arriba con tabique, puerta -FC3 y puesto de mando con -S2, -S1 y -H1…-H3), con la tira «Práctica 5 · n de 4», al final de los dos grupos de la P5. Las soluciones animadas de la P5 se publican aquí (lo pidió el profesor); el PDF de soluciones de la P5, no (sigue en la web provisional).
- P5.2: arriba, el carro va y viene entre -FC1 (origen) y -FC2 (4 s por viaje) y los pisa solo; debajo, en el mismo dibujo, **la fuerza a la izquierda** (-Q1, -KM1, -KM2 cruzando L1 y L3, -F1, -X1 y -M1 con flecha del sentido de giro) y el mando a la derecha, con la corriente sutil y las bobinas achatadas. El esquema va a todo lo ancho; el estado y los botones, debajo, en dos columnas; ruletas de -KT1 (5 s) y -KT2 (3 s). Sin cronograma.
- La P5 tiene 5.1a (inversión sin cambio directo), 5.1b (cambio directo con los NC de los pulsadores), 5.2 (la que se monta) y 5.3 (ida y vuelta sin fin). **No tiene cuestiones**: se entregan los esquemas de la 5.1 (fuerza y los mandos de la 5.1a y la 5.1b) y de la 5.3 (mando), y la tabla de medidas, medida sobre la 5.2. **Los enunciados dan cada vez menos pistas**: la 5.1a lo dice casi todo, la 5.1b menos y la 5.3 es la **versión de examen** (cajón «VERSIÓN DE EXAMEN», sin PISTA y casi sin números de contactos).
- Práctica 6 «Ejercicios repaso examen» (`P6_Ejercicios_repaso_examen_Automatismos.pdf`): cuatro mandos cortos para preparar el Examen 2; **no se entrega**. Sus cuatro soluciones animadas se publican aquí (lo pidió el profesor): `p6_1_cinta_reversible.html`, `p6_2_prensa_pulsacion_larga.html`, `p6_3_bombas_por_turnos.html` y `p6_4_semaforo_obras.html` (P6.1 … P6.4), con la tira «Práctica 6 · n de 4». El PDF de soluciones de la P6, no (sigue en la web provisional). En P6.4, -H3 (ámbar) va solo por el 67-68 de -KT2: -KT3 tiene un único 55-56, el que corta la bobina de -KT1.

## Animaciones del Tema 6 · Dimensionamiento de protecciones (pestaña Ejercicios)
| Apdo. | Archivo | Qué muestra |
|---|---|---|
| 6.4 | `intensidad_calor.html` | Motor de 11 kW: intensidad y calor del cable según tensión (230/400/690 V) y sección; pico de arranque a cámara lenta; sobrecarga |
| 6.5 | `regla_ib_in_iz.html` | Regla IB ≤ In ≤ Iz con los motores de placa del ejercicio 2; calibre y sección; calibre máximo de cada cable; reto (vale cualquier calibre entre IB e Iz) |
| 6.6 | `curvas_disparo.html` | Curvas B/C/D en veces y en amperios según el calibre; zona, tiempos de la tabla (columna siguiente) y comprobación de arranque; para qué se usa cada curva |
| 6.7 | `arranque_curvas.html` | Varias curvas a la vez y hasta 4 motores de placa con pico y duración: si arranca con cada curva |
| 6.8 | `proteger_motor.html` | «Dos formas de proteger un motor»: magnetotérmico + térmico o guardamotor, en motores de 3, 7,5, 11 y 22 kW; arranque, eje duro, cortocircuito; ruleta alta o baja |
| 6.10 | `cuadro_motores.html` | Hasta 4 motores con su placa (caja Y o Δ); receta de los 6 pasos; líneas y general; pinzas L1-L2-L3; falta de fase; cortocircuito con y sin selectividad |
| 6.12 | `linea_motor.html` | La receta de la línea de un motor en un diagrama paso a paso, con la línea (-Q1, cable, -KM1, -F1, -M1 y su placa) que se rellena; motor, arranque (5-12 veces, 0,2-1 s) y «¿Qué te da el enunciado?» (nada, la curva o el calibre) |

- **Sin fusibles** (lo pidió el profesor): el Tema 6 no los trata. Apartados: … 6.9 El guardamotor, 6.10 Varios motores: la línea general, 6.11 El mando y el diferencial, 6.12 La receta (por eso el cuadro es la **T6.10**). Los Ejercicios 1 y `test_t5_t6.html` usan magnetotérmicos en su lugar. El Tema 2 sigue explicando el fusible como aparato.
- Vuelven a `index.html#ejercicios` (botón, Esc y Retroceso; Retroceso no actúa con el foco en un desplegable).
- Bajo la barra, la tira `.t6nav` («Tema 6 · n de 7», pasos 6.4 … 6.12) y al final el botón grande «Siguiente». Si se añade o se quita una animación del tema, hay que actualizar la tira en las siete.
- Bajo el título, «Te sirve para los ejercicios …». Debajo de «Qué está pasando», el cajón fijo **«Para qué sirve»**.
- Móvil (dibujo de menos de 620 px): cada una tiene un **dibujo estrecho propio** con texto de 10 px reales o más, fijo arriba (`.stick`) y con una línea de veredicto debajo (`#verd`).
- Mismas listas en todas: 13 calibres (6 a 160 A), cables hasta 70 mm², los once motores de placa. Nombres `-M1`, `-Q1`, `-F1`.
- Redacción: «salta en el funcionamiento normal del motor» (nunca «sin avería»); «Eje duro (sobrecarga)», un 18 % más. Las tres zonas de la curva se llaman siempre **«Zona térmica», «Zona dudosa» y «Zona magnética»** (no «salta seguro» ni «dudosa» a secas); en 6.6 van en una tira de colores encima de la gráfica, en dos líneas si no caben.
- Orden para dimensionar (apuntes, ejercicios, tests y animaciones): **corriente → cable → protección**. Primero el cable más fino que aguante IB; después vale **cualquier calibre** entre IB e Iz (todos igual de buenos: el magnetotérmico protege el cable, no el motor); si no cabe ninguno, se sube la sección. Nunca «el primer calibre» ni «la solución más ajustada».
- **Modelo de clase acordado** (no «corregir» hacia la norma): en la zona dudosa no se dan tiempos (puede saltar al instante); con menos de 2 veces «tarda mucho: de 20 s a 1 hora»; «caja equivocada» es caja mal leída (el motor pide su corriente real y la línea queda mal dimensionada); la general no salta por debajo de 1,13 veces; el térmico salta si el motor pide más que la ruleta (2 % de margen); arranque de 6 veces y 0,4 s en 6.11.
- **La receta de 6.12** (lo pidió el profesor): 1 corriente → 2 cable (el más fino con Iz ≥ IB) → ¿cabe un calibre entre IB e Iz? (si no, **se sube un tramo el cable** y se vuelve a intentar) → 3 calibre (cualquiera de los que caben; el alumno elige) → **añadidos a la línea**: 4 curva, **primero B, luego C, luego D** (la más pequeña con la que arranca: pico/calibre por debajo de donde empieza la magnética y arranque más corto que el tiempo mínimo; si no arranca con ninguna, se sube el calibre hasta el primero con el que arranca y, si no cabe en el cable, se sube el cable hasta el que lo aguante) y 5 **relé térmico como otro añadido, igual que la curva** (no cambia cable ni calibre; en los apuntes 6.12 va en el paso 2) → 6 comprobar. Con la **curva impuesta** solo se prueba esa; con el **calibre impuesto**, primero In ≥ IB y el cable se elige por el calibre (Iz ≥ In).
- Solo se redibuja cuando cambia algo y se respeta `prefers-reduced-motion`.

## Criterios de dibujo de los esquemas (obligatorios)
- **Colores**: fase **roja**, neutro **azul**; símbolos, nombres y números en **negro** (colores de dibujo, no los de los cables reales).
- **Nombres** de los aparatos siempre **a la izquierda** del símbolo (`-KM1`, `-S1`…), a la altura de su centro.
- **Números de bornes** pegados al símbolo y **a la derecha del hilo** (el impar arriba, el par abajo).
- Símbolos **sobre el cable, centrados y sin girar**; el hilo entra y sale por sus extremos.
- Todo **en reposo**. Fuerza a la izquierda, mando a la derecha. En el mando, L arriba y N abajo.
- Orden en el mando, de arriba abajo: protecciones (magnetotérmico, 95-96 del térmico) → paros (NC) → marchas y contactos → bobinas y pilotos.
- **Consumos** (bobinas, pilotos, motores) abajo del todo y **todos a la misma altura**; nada entre A2/X2 y el N.
- El **magnetotérmico** se dibuja completo (contacto, disparo térmico y magnético, mando manual).
- El **accionamiento** de los pulsadores (y el bimetal del térmico) va siempre **a la izquierda** del contacto, y su **línea discontinua llega a la mitad de la lámina**, no al tornillo.
- Uniones con punto; evitar cruces (si no hay más remedio, cruce sin punto).
- Paros siempre **NC en serie**; marchas **NA en paralelo**, con el 13-14 en paralelo con ellas.
- **Inversión de giro: el cruce va ARRIBA**, en las entradas de -KM2: el 1 de -KM1 al 5 de -KM2, el 3 al 3 y el 5 al 1. Las salidas, con **tres puentes iguales** de cable rígido: 2 con 2, 4 con 4 y 6 con 6 (se doblan igual y entran junto a las clavijas del térmico). Lo pidió el profesor y vale para todo: apuntes (T3 3.10, T5 5.7 y 5.9), prácticas (P5), tests (fig10) y animaciones (T3.10, T5.9, P5.2).

## Letras de los aparatos
Q magnetotérmico/diferencial · F fusible y relé térmico · S pulsadores y detector fotoeléctrico · FC final de carrera · KM contactor · KA relé auxiliar · H piloto · M motor · T transformador.

## Material real del aula
- Pulsadores: bloque extraíble con **NC 1-2** y **NA 3-4**. Finales de carrera, igual: **NC 1-2** y **NA 3-4**.
- Contactores: principales 1-2, 3-4, 5-6 + auxiliar **13-14 (NA)**, **sin 21-22**; bloque frontal de 4 contactos **53-54 NA, 61-62 NC, 71-72 NC, 83-84 NA**.
- Relés auxiliares: enchufables en base, conmutados de 3 tornillos por contacto, **común arriba** en el símbolo (11 arriba; 12 NC y 14 NA abajo; 21 / 22-24 el segundo…). De 2, 3 y 4 contactos (8, 11 y 14 tornillos). La base usa además numeración **1-14**: NC = n, NA = n+4, común = n+8, bobina 13 (A1) y 14 (A2). El de 2 contactos usa las posiciones 1.ª y 4.ª; el de 3, las tres primeras (pendiente de confirmar con la pegatina real).
- Relé térmico: 95-96 NC y 97-98 NA.
- Detector fotoeléctrico: alimentación a 230 V (L, N) y salida por relé conmutado COM / NC / NA sin números (cables por colores según la leyenda del aparato).
- El mando del aula va a **230 V**.
- «Borne» = **tornillo** del aparato. **La aclaración «borne = tornillo» solo se pone en las Prácticas 1 y 2**; en las demás prácticas, exámenes, tests y animaciones ya no se repite (lo pidió el profesor: queda muy repetitivo).

## Estilo de las animaciones
- Un único `.html` autocontenido (CSS y JS dentro). Nombres en minúsculas, sin tildes ni espacios. De fuera solo Google Fonts (Atkinson Hyperlegible, con fuente de respaldo).
- Fondo claro, el esquema sobre «papel» blanco; responsive y con modo oscuro para la interfaz.
- **Disposición**: esquema a la izquierda y, a la derecha, una columna corta con el estado (leds, motor) y los botones. **Las explicaciones van en cajones debajo del dibujo**, nunca en una columna lateral alta: «Qué está pasando» (cambia en cada momento) y «Para qué sirve» (fijo).
- Arriba del todo, botón **«← Volver al índice»** (con ese texto; title «Volver al índice (tecla Esc)») a la pestaña de la que viene (`#animaciones`, `#practicas`, `#ejercicios`, `#medidas`); **Esc** y **Retroceso** hacen lo mismo, salvo con el foco en `INPUT`, `TEXTAREA` o `SELECT`. Obligatorio en todas.
- La **corriente**, **sutil**: puntos pequeños y claros que se mueven por dentro del cable (`.flow`: `stroke:#FFE28A; stroke-width:3; stroke-linecap:round; stroke-dasharray:0.5 17.5`, 0,9 s por ciclo), solo por los caminos cerrados hasta un consumo y **sin huecos** de L a N (un tramo por trozo de cable, encendido solo si por él pasa corriente). **Nada de la línea amarilla gruesa a trazos.** Respetar `prefers-reduced-motion`.
- En la **fuerza con dos contactores** (inversión de giro), los cables del contactor que **no está activado** (la derivación hasta sus 1-3-5 y los puentes de sus 2-4-6) se pintan **sin tensión**, aunque por los puentes la tengan (si no, parece que pasa corriente y el alumno se lía; así se pidió). Lo que siempre tiene tensión (de L1-L2-L3 por -Q1 hasta los 1-3-5 de -KM1) sigue encendido, y desde donde se juntan los puentes hasta el motor se enciende con cualquiera de los dos contactores. Va en todas las animaciones de cambio de sentido (`inversion_giro.html`, las cuatro `p5_*.html` y las que se hagan).
- Los aparatos se accionan **tocándolos en el esquema** y también con botones y teclado.
- Pulsadores: pulsados mientras se aprieta; **doble clic** los deja **fijados** (recuadro y borde amarillos) y un clic más los suelta. Obligatorio en todas.
- Cuando tiene sentido, se puede **quitar un contacto** tocándolo (13-14, 61-62, 53-54): queda en gris con una cruz roja y, si estaba en serie, se sustituye por un puente.
- Lenguaje sencillo y directo, en español; frases cortas.

## Valores fijos (se repiten en las páginas: respetarlos en las nuevas)
Entre paréntesis, en cuántos `.html` de la raíz aparecen (hay 50).
- **Paleta** (`:root`, 45): `--bg #EEF1F4`, `--ink #1a1a1a`, `--muted #56606b`, `--line #cfd6de`, `--paper`/`--panel`/`--btn` `#ffffff`, `--ok #2E8B3E`, `--warn #C0392B`, `--fase #D0191C` (rojo), `--neutro #1F5FBF` (azul). La corriente va en `#FFE28A` (ver «Estilo de las animaciones»). La variable `--flow` (`#F2B400`, en 44) es, pese al nombre, el amarillo del foco de teclado, del pulsador fijado y del borde de los cajones, **no el color de la corriente**; no cumplen la norma de la corriente (pendiente de corregir) las ocho `p4_*.html` (`stroke:var(--flow)`, 4,5 px, `3 9`, 0,7 s) y `proteger_motor.html` y `pinza.html` (`stroke:#F2B400`, 4 px, `10 10`). Oscuro: `--bg #15191e`, `--panel #1f252c`, `--btn #262d35`, `--ink #eef1f4`, `--muted #a9b3bd`, `--line #36404b`. En la portada, oscuro `--fase #FF7A70` y `--neutro #6FA8FF`; verdes `#5E8C1A`, `#6A9A1F`, `#9CCB4A` (iguales en las tres portadas).
- **Letra** (49): `"Atkinson Hyperlegible",Verdana,Arial,sans-serif`.
- **Modo claro/oscuro** (49): clave `tema` (`light` / `dark`) en `data-theme` de `<html>`; `@media (prefers-color-scheme: dark)` (49) y `@media (prefers-reduced-motion: reduce)` (40; las del Tema 6 lo miran con `matchMedia`).
- **Barra de arriba** (45): `<header class="topbar">` con `.tbback` («← Volver al índice», 44 px de alto), migas `<nav class="crumbs">` (`.in`, separador `<span class="sep">›</span>`) y `.themebtn` (44 px). En los tests el title es «Volver al índice (Esc)» (los 4); en lo demás, «(tecla Esc)» (44).
- **Animación de la corriente**: `@keyframes run` con `animation: run .9s linear infinite` (28). Línea discontinua del accionamiento: `.dash` `stroke:#111; stroke-width:2; stroke-dasharray:7 5` (28). Zonas táctiles invisibles: `.hitbox` (o `.hb`) transparentes con `stroke-dasharray:4 4` (36).
- **Botón grande final** (`.nextbig`, 26): «Siguiente: T5.5 Título →» / «Siguiente: P4.2 Título →»; en la última del grupo, «Has llegado al final de la Práctica 4 · Volver a las prácticas →».
- **Cortes de ancho** más usados en animaciones: 820 px y 460 px (26); página de 1180 px (25).
- **Tests** (los 4 con `DATA`): cada pregunta `{n, ans, tema, t, dif, tipo, q, ok, d, j, img, cap, cat}` — `ok` la buena, `d` las malas, `j` el «¿Por qué?», `ans` la letra en papel, `dif` `M` o `D`, `tipo` en mayúsculas (`MED`, `SIM`, `PULSA`, `SEG`, `MAL`, `APA`, `AVE`…). `IMGS = {"figNN.png": "data:image/png;base64,…"}`. Funciones `show`, `paint`, `answer`, `result`. Textos fijos: «Cómo vas», «Seguir donde lo dejé», «La buena es la opción C», modos «En orden», «Al azar», «Por tema» y «las que faltan». Mapa fijo a la izquierda desde 1240 px (`min-width:1240px` / `max-width:1239px`). Último modo en `testModoAuto`.

## Comprobaciones automáticas
- **Antes de publicar**, `comprobar_web.py` (proyecto «Materiales para instituto», `claude/herramientas/`; skill «comprobar-web-de-clase») abre todas las páginas con Chrome en escritorio y en 400 px, en claro y en oscuro. **Errores**: fallos de JavaScript, enlaces rotos (también los que crea la portada), páginas que se salen por la derecha, la tira mal, un archivo que ya no está. **Avisos**: falta el botón de volver, la miga, el modo claro/oscuro o Esc. Con `--antes-git origin/main` dice qué páginas se ven distintas de las publicadas: tienen que ser solo las tocadas.
- **Al subir**, `.github/workflows/enlaces.yml` (lychee) revisa los enlaces de los `.html` de la raíz; un enlace a un archivo que no existe deja ✗ roja en el commit y manda un correo (la web se publica igual). Un PDF enlazado que aún no está subido va en `.lycheeignore` (una línea) hasta que se suba.
- **Cada noche**, el repositorio privado `BernardoTorio/comprobaciones` comprueba las tres webs y abre una incidencia si hay errores o páginas que han cambiado de aspecto.

## Los Word originales: `C:\dev\instituto\originales`
Los PDF salen de un Word, que no se sube a GitHub pero **no se pierde**: está en `C:\dev\instituto\originales` (PC del profesor, fuera de git), común a las tres webs: `automatismos\ domotica\ maquinas\` › `temas\ practicas\ ejercicios\ tests\ examenes\ programacion\ otros\`, con la última versión arriba y todas en `versiones\nombre__AAAA-MM-DD_HHMM.docx`; además `_sin_clasificar\`, `_registro\` (índice, log, `pdf_sin_word.txt`), `reglas.csv` y `LEEME.txt`. Reglas de nombres, en `C:\dev\instituto\originales\CLAUDE.md`.
- **El Word se llama igual que su PDF** (`temas\T6_Dimensionamiento_protecciones.docx` → `temas/T6_Dimensionamiento_protecciones.pdf`) y lleva la asignatura en el nombre (`…_Automatismos`, `2MT-…`, `…_Maquinas_2MB`); si no, una línea en `reglas.csv`.
- **Para cambiar un PDF publicado se parte de su Word** (la última o una de `versiones\`). Nunca se rehace desde el PDF sin mirar antes ahí; si no está (`_registro\pdf_sin_word.txt`), se avisa al profesor.
- **Todo Word nuevo o cambiado se guarda en su sitio** en cuanto está hecho; antes de escribir encima de la última, si no está ya en `versiones\` con su fecha, se copia allí. Sin acceso a la carpeta, se pide; si no se puede, se deja en esta carpeta o en «Claude outputs».
- La tarea de Windows «Archivo de Word de clase» (23:00 o al encender) guarda en `versiones\` los Word nuevos o cambiados de las tres webs, de «Claude outputs» y de Descargas, y pone arriba la última; no mueve ni borra nada. Para que pase ya: `C:\dev\instituto\originales\archivar_ahora.bat`.

## Cómo se publica
- Claude hace él mismo el commit y el push a `main`: un commit claro por bloque, probado antes en escritorio y en móvil (400 px), en claro y en oscuro (animación: marcha, paro, doble clic, volver al índice), y revisado después en la web publicada. **Nunca subir zips ni .docx.**
- Si un cambio toca lo que se explica o el texto de una pregunta, se pregunta antes al profesor; los de forma se hacen sin más.
- Con el `.bat`: los archivos nuevos llegan en un `automatismos*.zip` (en Descargas o aquí). Doble clic en `subir.bat`: enseña el contenido del zip más reciente, lo descomprime, lo aparta a Descargas como `automatismos_subido_fecha.zip`, hace `git pull`, `git add -A`, commit con fecha y `push`, y abre la web. Recargar con **Ctrl+F5** si se ve la versión vieja.

## Mantenimiento de este archivo
`CLAUDE.md` es **la única fuente de reglas**; `AGENTS.md` (lo carga Antigravity) solo apunta aquí. Se escribe en presente **lo que vale hoy**; cómo se llegó a ello queda en `git log`.

**«cierre web»** (al acabar una sesión en la que se ha tocado algo):
1. `git status`: nada sin subir; ni `.zip`, ni `.docx`, ni copias sueltas (`*-1.html`, PDF que no enlaza nadie). Si hay alguna, se pregunta qué hacer.
2. ¿Decisión nueva del profesor, archivo, animación o test nuevo, o regla que cambia? Se escribe **en su sección**, en presente, **sustituyendo** lo que contradiga, sin fechas. Si va contra la norma o contra lo de siempre, «(lo pidió el profesor)», para que nadie lo «corrija». Si afecta a las tres webs, en las tres.
3. Word nuevos o cambiados, guardados en `C:\dev\instituto\originales`.
4. `comprobar_web.py` sin errores; `AGENTS.md` sigue siendo solo el puntero.
5. Si `CLAUDE.md` pasa de **64 KB** (`wc -c CLAUDE.md`), se avisa: toca «compacta los md».
6. Commit (`CLAUDE.md: …` si solo cambian reglas) y push.

*Si lo hace Antigravity u otro agente:* `comprobar_web.py` no está en el PC (está en el proyecto «Materiales para instituto» de claude.ai, `claude/herramientas/`, y en el repositorio privado `BernardoTorio/comprobaciones`); si no lo tienes, prueba a mano las páginas tocadas (escritorio y 400 px, claro y oscuro: volver, Esc, tira, enlaces) y **avisa de que no se ha pasado**. Si solo tienes abierto este repositorio, **avisa de lo que haya que replicar en las otras webs** (automatismos, domotica, maquinas, RecuperacionAutomatismos, provisional).

**«compacta los md»** (cuando pase de 64 KB o una vez por trimestre):
- **Se quita**: fechas y «desde el…»; cómo era antes; commits de versiones viejas; lo dicho en dos sitios (se deja en el más lógico); detalles que se leen en el código; notas de cosas ya hechas o revisadas.
- **No se toca**: QR y nombres de archivo y de pestañas; criterios de dibujo; material del aula y letras; reglas de cableado, animaciones y tests; redacción y modelo de clase obligatorios; los «(lo pidió el profesor)»; Word originales y cómo se publica.
- Commit aparte que solo toque `CLAUDE.md` («CLAUDE.md: compactado»), con lo quitado resumido en el mensaje (se recupera con `git log -p CLAUDE.md`). Las secciones comunes a las tres webs, igual en las tres.
