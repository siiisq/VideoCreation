# Biblioteca de estilos de animación (referencias analizadas)

Patrones de ritmo y animación sacados de reels de referencia, para reutilizarlos en próximos reels.
Solo se guarda el **análisis del formato** (nunca el contenido, textos, logos ni imágenes del original).
Los vídeos descargados viven en `references/` (no versionado).

---

## 1. "Lista de cambios: de pago → gratis" (lista numerada con tachado)
Ref.: reel de Instagram de @heysansser (nov. 2026), 53,6 s, 9 elementos, 1080x1920 a 30 fps.

**Estructura y tiempos**
| Tramo | Duración | Qué pasa |
|---|---|---|
| Gancho | 0–4 s | Número enorme ("9") en caja de color + icono del tema + frase con la cifra de ahorro destacada en caja de color. El texto entra por partes. |
| Ítems ×9 | ~4,8 s cada uno | Misma plantilla repetida (ver abajo); la repetición hace de "ritmo". |
| Cierre | ~6 s | "Comenta PALABRA" con una caja de comentario simulada → PALABRA gigante en caja → "te mando los N enlaces" → cuadrícula con todos los iconos de la lista (resumen visual). |

**Plantilla de cada ítem** (todo dentro de una única animación continua, sin cortes secos)
1. Esquina superior izquierda: contador `#03` en etiqueta negra; superior derecha: píldora fija con la categoría ("OPEN SOURCE").
2. Fila central: icono A (lo viejo) → **tachado rojo + sello "CANCELLED"** que cae con rebote → flecha que se dibuja →
   icono B (lo nuevo) con insignia de color ("FREE") que entra con spring.
3. Nombre de B en negra muy gruesa sobre **subrayado de color tipo rotulador**; debajo una línea:
   "sustituye a ~~A~~ (tachado rojo) · beneficio en 3–5 palabras".
4. Mitad inferior: "prueba" visual (en el original, captura de la web) en ventana de navegador **inclinada** que entra
   deslizando desde abajo, cursor que hace clic y un sello "+1" que aparece.
5. Barra de progreso **segmentada** al pie (un segmento por ítem) que avanza con la lista.

**Estilo**
- Paleta mínima: fondo claro con cuadrícula suave + negro + UN color de acento (amarillo) + rojo solo para "cancelar".
- Garabatos decorativos pequeños (estrellitas, rayitas, círculos) flotando en los márgenes: dan vida sin tapar nada.
- Sin cortes: los elementos salen y entran; el contador y la píldora se quedan fijos (continuidad).
- Voz en off + música casi sin pausas; ritmo muy rápido (~5 s por ítem).
- CTA de interacción ("comenta X") en vez de "sígueme": tarjeta de comentario + palabra gigante.

**Cómo llevarlo a este repo**
- Nuevo tipo de escena `swap` (A tachado → B) o dibujo `drawing` con `data: {from, to, tagline, index, total}`
  respetando la plantilla de calidad (volumen, contornos, brillo, sombra).
- Contador `#N` + barra de progreso segmentada como capa fija en reels tipo lista ("top N").
- Tachado + sello que cae con `spring` (rebote), flecha con `strokeDashoffset`, subrayado de rotulador detrás del título.
- La "prueba" inferior puede ser una tarjeta o mini gráfico propio (no capturas de terceros).
- Cierre: cuadrícula resumen con todos los elementos + CTA "comenta PALABRA" (la capa de HyperFrames puede animar la palabra).
- Encaja con temas de listas: herramientas, hábitos, errores, trucos, comparativas "antes → después".

---

## 2. "Explicador ilustrado" (escenas por plano con fondos pictóricos)
Ref.: reel de Instagram de @menteshipoteticas, "¿Qué pasaría si no pones el modo avión…?" (nov. 2026), 1:42, 60 fps.
- Un plano por idea, cortes al ritmo de la voz; ilustración vectorial semiplana (avión, altavoz, móvil, antenas)
  sobre fondos pictóricos (nubes y cielos de mapa de bits) con paralaje; globo 3D casi fotográfico con arcos.
- Movimiento: zooms y paneos de cámara suaves, anillos de pulso, ondas en zigzag, haces de luz, contador grande.
- Subtítulos arriba: palabras ya dichas en gris, palabra clave con recuadro de selección y tiradores (→ `captionStyle: "select"`).

## 3. "Mundo técnico continuo" (el que adoptamos: estilo "mundo continuo")
Ref.: reel de Instagram de @speedy_devv, "How does the touchscreen really work?" (nov. 2026), 1:25, 60 fps.
Hecho con su herramienta propia (getkeyframes.com, según la descripción del post).
- Casi sin cortes: un único escenario y la cámara viaja de la sección del cristal a la rejilla de cables, a la rejilla
  en perspectiva y al móvil inclinado. Eso es lo que da la sensación de fluidez (no los fps).
- Realismo: materiales con textura (piel con huella, guante de punto, metal, cristal), paleta casi negra con un solo
  color de luz (dorado), brillos que se derraman, perspectiva 3D y viñeteado.
- Datos dentro de la escena (valores que cambian donde toca el dedo, "120 scans a second" con fuente), etiquetas con
  líneas guía, aviso "Magnified illustration".
- Implementación aquí: `src/worlds/` (escena `world`), `transitionStyle: "fade"`, `captionStyle: "select"`.

---

## 4. "Explicador editorial claro" (interfaz limpia que se construye paso a paso)
Ref.: canal de Instagram @rick.theengineer (nov. 2026). Analizados 2 reels: "Linux vs macOS" (2:37, ~4.600 likes) y
"Cómo se construye un LLM" (2:57, ~46.000 likes). 1080x1920 a 60 fps. Un tercero no se pudo descargar (límite de Instagram).
- **Estética**: fondo claro (crema / gris perla) con rejilla muy suave, tipografía grotesca grande para el titular,
  etiqueta de capítulo en mayúsculas monoespaciada ("02 / THE INTEGRATED SYSTEM", "PRE-TRAINING") y, arriba a la derecha,
  un indicador de progreso por segmentos (un segmento por capítulo). Mucho aire, colores pastel con un acento azul.
- **Contenido como interfaz**: tarjetas tipo UI (ventanas de terminal, listas de capas, chips de tokens, tablas de
  probabilidades, iconos de apps reales) que aparecen **una a una** al ritmo de la voz; casi sin cámara ni cortes.
  Es una "presentación que se va montando", no una ilustración.
- **Un visual estrella** en el reel que más funcionó: una pila isométrica de capas (la red neuronal) que reaparece en
  varios planos y cambia de estado (aleatoria → entrenada, flujo de atención, error en rojo). El que tiene ese visual
  recurrente tiene 10 veces más likes que la comparativa de listas.
- **Personaje fijo** abajo ("RICK / THE TAKEAWAY") con la conclusión de cada bloque en una frase + nota de fuente en
  pequeño ("Official Apple imagery", "Illustrative terminal sessions"). OJO: el personaje es de una serie con derechos;
  no copiar ni usar personajes ajenos.
- **Subtítulos**: pastilla oscura abajo, 2–4 palabras, palabra clave en verde/azul claro; barra de progreso fina debajo.
- **Ritmo**: largo (2,5–3 min), un dato por pantalla, frases cortas. Muy "educativo" y honesto (cita fuentes en pantalla).
- **Herramienta**: no se dice. Por la consistencia milimétrica de las plantillas parece hecho con código
  (HTML/React tipo Remotion o HyperFrames) más que con After Effects.
- **Qué aprovechar aquí**: (1) etiqueta de capítulo + indicador de progreso por segmentos; (2) tarjetas UI que se
  construyen en orden con la voz (encaja con `atWords`); (3) un visual recurrente que cambia de estado a lo largo del
  vídeo (p. ej. la "hucha" o el "billete" en la serie de inflación); (4) nota de fuente en pequeño en cada dato;
  (5) variante de tema CLARO del mundo continuo para romper la monotonía del fondo negro.

## 5. "Zambullida en el mecanismo a cámara lenta" (@howitworks_il, dic-2026)
Reel de 48 s ("Why does a bike click when you coast?"). Solo el FORMATO; nunca su contenido, personajes ni marca.
- **Estructura**: escena real (ciclista en un puerto) → la cámara se mete sin cortes en el buje → mecanismo a cámara
  lenta en 4 pasos numerados → se acelera hasta verse borroso → vuelve a la escena real → CTA pintado en el asfalto →
  el último plano enlaza con el primero (bucle).
- **Look**: 3D estilizado tipo cartoon (sombreado plano, contornos, colores planos turquesa/naranja sobre gris oscuro),
  textura de grano; el mecanismo es casi 2,5D: piezas planas con volumen sobre la rueda 3D.
- **HUD fijo**: arriba-izq. etiqueta de velocidad ("REAL SPEED" / "SLOWED 256X" / "SLOWING…"); arriba-dcha. pantalla LCD
  de 7 segmentos con la cifra clave en vivo (clics por segundo) y una unidad pequeña debajo. Rótulos en fuente pixel,
  cajas crema con borde oscuro, una caja roja para la palabra clave del gancho.
- **Pasos**: icono con número + título corto ("1 · La rueda se adelanta") + subtítulo de 2 líneas; rótulos con línea guía
  a la pieza ("Lado del pedal: 3 trinquetes"); flechas discontinuas que indican sentido de giro.
- **Truco narrativo**: el factor de cámara lenta es el hilo (256x → 128x → 32x → 8x → tiempo real) y el contador LCD
  sube con él: el espectador "oye" el mecanismo acelerar.
- **Cómo hacerlo aquí**:
  - Exterior: `@remotion/three` con `MeshToonMaterial` + contorno (`OutlineEffect` de three/examples), objetos con
    primitivas; personajes solo si hay un modelo CC0 (si no, evitar personas). Render con la GPU del PC (`--gl=angle`).
  - Zambullida: la cámara 3D se acerca hasta llenar la pantalla y se funde con un mundo 2D (`src/worlds/`) del mecanismo,
    alineado con el último fotograma 3D (mismo encuadre y colores) → el cambio no se nota.
  - Mecanismo: mundo continuo 2D (SVG) con colores planos + contorno grueso; piezas animadas con springs; rótulos con
    línea guía; flechas discontinuas animadas (stroke-dashoffset).
  - Tiempo: una curva global `timeScale(t)` que decide la velocidad del mecanismo y el texto "SLOWED NX"; el LCD se
    calcula a partir de ella (nunca a mano).
  - HUD: componente fijo encima de todo (fuente pixel OFL de Google Fonts, p. ej. Silkscreen/Pixelify Sans; LCD con
    fuente de 7 segmentos OFL o segmentos dibujados).
  - Sonido: un "clic" sintetizado por diente, cuya frecuencia sigue a `timeScale` (de clics sueltos a zumbido).

## Conclusiones: qué funciona en los explicadores animados (investigación dic-2026)
Muestra pequeña (Instagram bloquea listar perfiles: 429). Refs analizadas + fuentes públicas.
- Los que más se comparten: **objeto cotidiano + mecanismo oculto** ("¿por qué hace clic la bici?", lavavajillas, cajero).
  La pregunta se puede imaginar antes de verla.
- **Del mundo real al interior sin cortes** (corte / rayos X): el ancla real del principio es lo que retiene.
- **Un instrumento en pantalla** con una cifra viva ligada a la historia (LCD, "SLOWED 256X", contador).
- **3–4 pasos numerados**, texto mínimo (≤ 8 palabras por paso), rótulos con línea guía; el dibujo responde a la
  pregunta, no decora.
- **Identidad visual fija por cuenta** (mismo HUD, colores y fuente): se reconoce en 1 s.
- **Final en bucle** y sonido ligado al mecanismo; funciona sin voz.
- Ilustración IA genérica sin mecanismo: engagement muy bajo en la muestra (3 likes vs 7.000–7.800 de los mecanismos
  hechos a medida; cuentas distintas, solo orientativo).
Mejoras para nuestras plantillas: plantilla "mecanismo" (exterior → zambullida → pasos → vuelta), componente HUD de
marca con instrumento vivo, pasos numerados, banco de temas "dinero cotidiano por dentro".

## 6. "Lámina técnica en bucle con gráficas en vivo" (Chiong Lab, nov-2026) ★ le encanta al usuario
Reel de 12 s, ~41.000 likes y 285 comentarios (bomba de ariete hidráulico). Solo el FORMATO.
- **Un único plano fijo, sin cortes ni voz**, en bucle perfecto: el mecanismo hace un ciclo por segundo en tiempo real,
  así que al repetirse no se nota el empalme. Duración corta (12 s) → muchas repeticiones.
- **Fondo blanco tipo libro de texto**: dibujo vectorial en corte muy detallado (tornillería, juntas, manómetro,
  degradados metálicos, agua translúcida con partículas), rótulos finos con línea guía, tipografía serif estilo LaTeX.
- **Tres niveles a la vez**: arriba esquema del contexto (caída 2 m, subida 20 m), en medio el corte del mecanismo,
  abajo la cuenta (`1,0 kg × 10 N/kg × 2 m = 20 J`) y **dos gráficas que se dibujan sincronizadas** con el mecanismo
  (picos de presión, velocidad en diente de sierra) + una lectura viva (`v = 0,73 m/s`).
- **Gancho = pregunta-paradoja** en el título ("Sin motor ni combustible, el agua sube 10× más de lo que cae. ¿Dónde
  está la trampa?") y la respuesta está en la cuenta: el primer fotograma muestra `? kg … = ? J` y luego se rellena.
  La descripción explica el mecanismo por puntos y pide "Comenta tu respuesta 👇" → comentarios.
- **Cómo hacerlo aquí** (100 % alcanzable con Remotion, sin 3D ni GPU):
  - Composición nueva `Plate` (lámina): un solo SVG 1080×1920, `t` en bucle (`(frame/fps) % periodo`), todo derivado de
    una simulación sencilla por ciclo (válvulas, partículas, gráficas comparten la misma función del tiempo).
  - Fuente serif matemática OFL (Latin Modern / STIX Two) en local; fondo blanco roto, tinta gris oscura, azul para lo
    que entra y rojo para lo que sale/se pierde (encaja con nuestra regla de color).
  - Gráficas: polilínea que se dibuja con el tiempo y punto en la punta (reutilizar `linechart` de `Charts.tsx`).
  - Cuenta con incógnitas que se rellenan; sin subtítulos (no hay voz) o voz opcional mínima.

## 7. "Sketch con estética PS2" (LOW CORTISOL, dic-2026)
Sketch de humor de oficina, 51 s, 480×854 a 24 fps, #ps2aesthetic. Solo el FORMATO.
- **Es vídeo generado con IA**, no 3D renderizado: personajes y decorados coherentes entre planos, labios sincronizados,
  caras facetadas "low-poly" pero con iluminación suave y realista. La resolución y los 24 fps son los típicos de los
  generadores de vídeo.
- **Narrativa**: diálogo de 8–10 réplicas, plano/contraplano como en una serie, subtítulos blancos centrados, giro final.
- **Cómo hacerlo**:
  - (A) IA: hoja de personajes y decorados con un generador de imágenes (mismo prompt de estilo PS2), luego
    imagen→vídeo con voz y labios (Veo 3 o similar) plano a plano; montaje y subtítulos en Remotion.
  - (B) Código, PS1/PS2 "auténtico": three.js en Remotion con modelos low-poly, render a baja resolución (~320–480 px)
    escalado sin suavizar, vértices que tiemblan (snapping), texturas con deformación afín, niebla y tramado (dithering).
    Personajes: modelos y animaciones con licencia libre (p. ej. Mixamo); sin labios sincronizados finos.
