# 🧩 MÓDULO 4 — Display y Position

> Ahora aprenderás a **controlar cómo se comportan las cajas** y **dónde se colocan** en la pantalla. Aquí está el poder de mover cosas a tu antojo. Suena técnico, pero con metáforas lo vas a dominar. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: DISPLAY - como se comporta la caja"] --> B["block, inline, inline-block, none"]
    C["Parte 2: POSITION - donde se coloca la caja"] --> D["relative, absolute, fixed, sticky"]
    D --> E["z-index - que caja va encima de cual"]
```

---

# 🧱 PARTE 1 — Display

`display` decide **cómo se comporta una caja** respecto a las demás: si ocupa toda la fila, si convive con otras en línea, o si desaparece.

## La gran diferencia: ¿la caja "empuja" o "convive"?

Hay dos comportamientos base que debes entender primero:

```mermaid
flowchart TD
    A["Tipos de comportamiento"] --> B["BLOCK: ocupa toda la fila, empuja a los demas abajo"]
    A --> C["INLINE: convive en la misma linea, como palabras en una frase"]
```

---

## 1. 📥 `display: block`

Un elemento **block** ocupa **toda la fila disponible** y empuja a lo siguiente hacia abajo. Es "acaparador": no deja que nadie se ponga a su lado.

```css
div { display: block; }
```

### La metáfora del párrafo 📄

Piensa en los párrafos de un texto: cada uno empieza en una línea nueva y ocupa todo el ancho. No puedes poner dos párrafos lado a lado naturalmente. Eso es **block**.

```mermaid
flowchart TD
    A["Caja block 1 - ocupa toda la fila"]
    B["Caja block 2 - ocupa toda la fila"]
    C["Caja block 3 - ocupa toda la fila"]
```

Elementos que son block por defecto: `div`, `p`, `h1`, `section`. Aceptan `width`, `height`, `margin` y `padding` sin problemas.

---

## 2. 📝 `display: inline`

Un elemento **inline** solo ocupa **el espacio que necesita** y **convive en la misma línea** con otros. Es como una palabra dentro de una frase.

```css
span { display: inline; }
```

### La metáfora de las palabras 💬

Las palabras de esta frase van una al lado de otra, fluyendo en la misma línea hasta que se acaba el espacio. Eso es **inline**: no rompe la línea, se acomoda al lado.

```mermaid
flowchart LR
    A["palabra"] --- B["palabra"] --- C["palabra"] --- D["palabra"]
```

Elementos inline por defecto: `span`, `a` (enlaces), `strong`, `em`.

> **Limitación importante:** un elemento inline **NO acepta** `width` ni `height`. Es como una palabra: ocupa lo que ocupa su contenido, no puedes estirarla a la fuerza. Esto frustra a muchos principiantes. La solución es el siguiente tipo. 👇

---

## 3. 🎯 `display: inline-block`

Es el **híbrido perfecto**: convive en la misma línea (como inline) PERO sí acepta `width`, `height`, `padding` y `margin` (como block).

```css
.boton { display: inline-block; }
```

### La metáfora de los botones lado a lado 🔘🔘

Imagina dos botones que quieres uno al lado del otro, pero con un tamaño y relleno específicos. Inline-block te da ambas cosas: están en línea **y** puedes darles dimensiones.

```mermaid
flowchart LR
    A["Boton con tamano propio"] --- B["Boton con tamano propio"] --- C["Boton con tamano propio"]
```

> **Cuándo usarlo:** cuando necesites varios elementos en una fila pero con control de tamaño. Lo mejor de los dos mundos.

---

## 4. 🚫 `display: none`

Hace que el elemento **desaparezca por completo**. No se ve, y además **no ocupa espacio**: es como si no existiera.

```css
.oculto { display: none; }
```

### La metáfora del invitado que no llegó 👻

`display: none` no es "una persona invisible parada en la fila" (que igual ocuparía su lugar). Es "una persona que **no vino**": no está, y los demás se acomodan como si nunca hubiera existido.

> **Dato útil:** se usa muchísimo para mostrar/ocultar cosas (menús desplegables, ventanas emergentes). Con un poco de interactividad, un elemento puede pasar de `none` a `block` y aparecer.

### Resumen de display

|Valor|Comportamiento|Acepta width/height|Metáfora|
|---|---|---|---|
|`block`|Ocupa toda la fila|✅ Sí|Párrafo|
|`inline`|Convive en línea|❌ No|Palabra|
|`inline-block`|En línea + con tamaño|✅ Sí|Botón|
|`none`|Desaparece|—|Invitado que no vino|

---

# 📍 PARTE 2 — Position

Si `display` decide _cómo se comporta_ la caja, `position` decide **dónde se coloca exactamente**. Aquí puedes mover elementos con precisión, superponerlos, fijarlos a la pantalla...

Para mover un elemento posicionado usas cuatro "tiradores": `top`, `right`, `bottom`, `left`. Indican a qué distancia de cada borde se coloca.

---

## 1. 🏠 `position: relative`

El elemento se mueve **respecto a su propia posición original**. Es el punto de partida para entender los demás.

```css
.caja {
  position: relative;
  top: 20px;
  left: 30px;
}
```

Esto mueve la caja 20px hacia abajo y 30px hacia la derecha **de donde estaba**. Lo clave: **deja su hueco original reservado**, solo se "asoma" desde ahí.

### La metáfora del escritorio 🪑

Imagina tu silla en la oficina. `relative` es deslizarla un poco a la derecha sin levantarte: te moviste respecto a tu sitio, pero ese sigue siendo _tu_ lugar (nadie más lo ocupa).

```mermaid
flowchart LR
    A["Posicion original - hueco reservado"] -.se desplaza desde aqui.-> B["Posicion nueva"]
```

> **Su superpoder oculto:** `relative` se usa muchísimo como **"ancla"** para los elementos `absolute`. Lo verás ahora.

---

## 2. 🎯 `position: absolute`

El elemento se **saca del flujo normal** (deja de reservar su hueco) y se coloca respecto a su **ancestro posicionado** más cercano (normalmente, un padre con `position: relative`).

```css
.contenedor { position: relative; }   /* el ancla */
.insignia {
  position: absolute;
  top: 10px;
  right: 10px;
}
```

Esto pega la insignia en la esquina superior derecha del contenedor.

### La metáfora del imán en la nevera 🧲

La nevera es el contenedor (`relative`). El imán (`absolute`) se pega donde tú quieras de esa nevera: arriba-izquierda, abajo-derecha... Y a diferencia de relative, **no deja hueco**: si lo quitas, nada cambia de sitio.

```mermaid
flowchart TD
    A["Contenedor con position: relative - la nevera"] --> B["Elemento absolute - el iman, pegado a una esquina"]
```

> **La regla que SIEMPRE se olvida:** para que `absolute` se posicione dentro de un contenedor, ese contenedor debe tener `position: relative`. Es la pareja más usada de CSS: padre `relative` + hijo `absolute`. Memorízala. ⭐

---

## 3. 📌 `position: fixed`

El elemento se **clava a la ventana del navegador** y **no se mueve aunque hagas scroll**. Siempre visible en el mismo punto de la pantalla.

```css
.boton-subir {
  position: fixed;
  bottom: 20px;
  right: 20px;
}
```

### La metáfora del sticker en la pantalla 🖥️

Imagina pegar una calcomanía directamente sobre el cristal de tu monitor. Aunque el contenido de la página suba y baje detrás, la calcomanía se queda clavada en el mismo sitio. Eso es **fixed**.

```mermaid
flowchart TD
    A["El contenido hace scroll - sube y baja"]
    B["Elemento fixed - clavado, siempre visible"]
```

> **Usos típicos:** barras de navegación que se quedan arriba, botones de "volver arriba", chats de ayuda en la esquina. Todo lo que debe estar _siempre_ a la vista.

---

## 4. 🧲 `position: sticky`

Un **híbrido entre relative y fixed**. El elemento se comporta normal hasta que llega a cierto punto al hacer scroll, y entonces se **"pega"** y se queda fijo.

```css
.menu {
  position: sticky;
  top: 0;
}
```

Esto hace que el menú baje normalmente con la página, pero cuando llega al borde superior, se queda pegado ahí mientras sigues bajando.

### La metáfora de la nota en el corcho 📋

Imagina bajar leyendo un tablón largo. Un encabezado de sección viaja contigo mientras lees esa sección, "pegándose" en lo alto, y se va cuando empieza la siguiente. Sticky = "te acompaño mientras te haga falta".

```mermaid
flowchart TD
    A["Antes del scroll: el menu fluye normal - como relative"] --> B["Al llegar arriba: se pega y se queda - como fixed"]
```

> **Diferencia con fixed:** `fixed` está clavado _desde siempre_; `sticky` solo se pega _cuando llegas a su punto_ y suele soltarse al salir de su sección. Sticky es más "educado".

### Resumen de position

|Valor|Se mueve respecto a...|¿Reserva su hueco?|¿Sigue el scroll?|Metáfora|
|---|---|---|---|---|
|`relative`|Su posición original|✅ Sí|Sí (normal)|Deslizar la silla|
|`absolute`|Su ancestro `relative`|❌ No|Sí (normal)|Imán en la nevera|
|`fixed`|La ventana|❌ No|❌ No, fijo|Sticker en la pantalla|
|`sticky`|Su posición, luego se pega|✅ Sí|Se pega al llegar|Nota que te acompaña|

---

# 🃏 z-index — las capas visuales

Cuando los elementos se superponen (gracias a position), surge una pregunta: **¿cuál va encima de cuál?** Eso lo decide `z-index`.

```css
.caja-de-atras { z-index: 1; }
.caja-de-adelante { z-index: 10; }
```

**Número más alto = más al frente.** La caja con z-index 10 tapa a la de z-index 1.

### La metáfora de las cartas en una mesa 🃏

Imagina cartas apiladas sobre una mesa. La que está arriba del montón tapa a las de abajo. `z-index` es decidir el orden del montón: la carta con número más alto queda encima de las demás.

```mermaid
flowchart TD
    A["z-index: 30 - la mas al frente, encima de todo"]
    B["z-index: 20 - en medio"]
    C["z-index: 10 - la mas atras, debajo de todo"]
```

> **Pensar en 3 ejes:** la pantalla tiene ancho (eje X), alto (eje Y) y... profundidad (eje Z). `z-index` controla ese eje Z, el de "qué tan cerca de tu cara" está cada caja. Por eso la "z".

> **Requisito clave:** `z-index` solo funciona en elementos que tienen `position` (relative, absolute, fixed o sticky). En un elemento sin posicionar, no hace nada. Si tu z-index "no funciona", revisa primero que el elemento tenga `position`. ✅

---

## 🛠️ Todo junto: una tarjeta con insignia

Apliquemos display + position + z-index:

```css
.tarjeta {
  position: relative;       /* el ancla para lo de adentro */
  width: 250px;
  padding: 20px;
  border: 1px solid #ddd;
}

.insignia {
  position: absolute;       /* se pega a la tarjeta */
  top: -10px;
  right: -10px;
  background: red;
  color: white;
  padding: 5px 10px;
  border-radius: 12px;
  z-index: 5;               /* por encima del contenido */
}
```

Resultado: una tarjeta con una insignia roja ("¡Nuevo!") asomando en la esquina, por encima del resto. Padre `relative`, hijo `absolute`, z-index para asegurar que quede al frente. **Ese es el patrón profesional más común.** 🎉

---

## 🧗 Filosofía del módulo

1. **Display y position son cosas distintas.** Display = _cómo se comporta_ la caja entre las demás. Position = _dónde se coloca_ exactamente. No los mezcles.
2. **La pareja relative + absolute es oro.** Padre relative, hijo absolute. La usarás en insignias, etiquetas, tooltips... Memorízala desde ya.
3. **Experimenta en DevTools (F12).** Cambia `position` y los valores `top/left` en vivo y mira cómo salta el elemento. Verlo moverse en tiempo real es la mejor manera de entenderlo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`display: block`|Ocupa toda la fila (párrafo)|
|`display: inline`|Convive en línea, sin tamaño propio (palabra)|
|`display: inline-block`|En línea + con tamaño (botón)|
|`display: none`|Desaparece y no deja hueco|
|`position: relative`|Se mueve desde su sitio, lo conserva|
|`position: absolute`|Se pega a su padre `relative` (imán)|
|`position: fixed`|Clavado a la pantalla, ignora el scroll|
|`position: sticky`|Se pega al llegar a su punto|
|`z-index`|Quién va encima de quién (necesita position)|

---

**Siguiente paso sugerido:** copia la tarjeta con insignia, ábrela en el navegador y, con **F12**, cambia el `z-index` de la insignia a `-1`. Verás cómo se esconde detrás de la tarjeta. Luego prueba mover la barra de navegación entre `fixed` y `sticky` y haz scroll para sentir la diferencia. 📍