# 🎨 MÓDULO 2 — Colores y Texto

> Aquí empieza lo divertido: vamos a darle **color y voz** a la página. Aprenderás a pintar elementos y a hacer que el texto se lea bien y se vea profesional. Con metáforas, ejemplos y dibujos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. color"] --> B["2. background-color"]
    B --> C["3. Sistemas de color: HEX"]
    C --> D["4. RGB y RGBA"]
    D --> E["5. HSL"]
    E --> F["6. Tipografia basica"]
    F --> G["7. Buenas practicas: legibilidad y contraste"]
```

---

## 1. 🖋️ La propiedad `color`

`color` controla el **color del texto**. Solo eso: las letras.

```css
p {
  color: red;
}
```

Todos los párrafos tendrán letras rojas.

> **Confusión típica:** `color` NO pinta el fondo ni la caja. Solo el texto. Para el fondo se usa otra propiedad (la siguiente). Recuérdalo así: _"color = color de la tinta"_. ✍️

---

## 2. 🪣 La propiedad `background-color`

`background-color` controla el **color del fondo** de un elemento. Es la pared detrás del texto.

```css
p {
  color: white;
  background-color: navy;
}
```

Texto blanco sobre fondo azul marino.

Piensa en una hoja de papel:

- `color` → el color del **bolígrafo** con el que escribes.
- `background-color` → el color del **papel**.

```mermaid
flowchart LR
    A["background-color: el papel"] --> C["Texto final visible"]
    B["color: la tinta"] --> C
```

> **Truco que usarás siempre:** el color del texto y el del fondo deben **contrastar** (ser muy distintos) para que se lea. Tinta clara sobre papel claro = invisible. Volveremos a esto al final. 👀

---

## 🌈 ¿Cómo se "nombran" los colores? Tres idiomas

Hasta ahora usamos nombres como `red` o `navy`. Pero los nombres son limitados (solo hay unos 140). Para tener **millones** de colores, CSS ofrece tres formas de escribirlos. Son como **tres idiomas para decir el mismo color**:

```mermaid
flowchart TD
    A["Quiero un color exacto"] --> B["HEX: #ff0000"]
    A --> C["RGB: rgb(255, 0, 0)"]
    A --> D["HSL: hsl(0, 100%, 50%)"]
    B --> E["Los tres muestran el MISMO rojo"]
    C --> E
    D --> E
```

Vamos uno por uno.

---

## 3. 🔢 HEX (hexadecimal)

El más común que verás en internet. Empieza con `#` y tiene **6 caracteres** (números del 0-9 y letras de la A-F).

```css
color: #ff0000;  /* rojo */
color: #ffffff;  /* blanco */
color: #000000;  /* negro */
```

**¿Cómo se lee?** Los 6 caracteres son en realidad **3 pares**: rojo, verde y azul.

```mermaid
flowchart LR
    A["#ff0000"] --> B["ff = ROJO al maximo"]
    A --> C["00 = VERDE apagado"]
    A --> D["00 = AZUL apagado"]
```

- `00` = nada de ese color (apagado).
- `ff` = el máximo de ese color (encendido a tope).

Así, `#ff0000` es "rojo al máximo, verde apagado, azul apagado" = **rojo puro**.

> **Metáfora:** imagina tres reguladores de luz (rojo, verde, azul). HEX es escribir la posición de cada regulador en clave secreta. `ff` = perilla al máximo, `00` = perilla apagada.

> **Atajo útil:** cuando los 3 pares se repiten, puedes abreviarlo a 3 dígitos. `#ffffff` → `#fff`. `#000000` → `#000`.

---

## 4. 🎚️ RGB y RGBA

**RGB** dice lo mismo que HEX pero con **números normales del 0 al 255**, más fácil de leer para humanos.

```css
color: rgb(255, 0, 0);   /* rojo */
color: rgb(0, 0, 255);   /* azul */
```

Los tres números son, en orden: **R**ed (rojo), **G**reen (verde), **B**lue (azul).

- `0` = apagado.
- `255` = al máximo.

```mermaid
flowchart LR
    A["rgb(255, 0, 0)"] --> B["R = 255 rojo al maximo"]
    A --> C["G = 0 sin verde"]
    A --> D["B = 0 sin azul"]
```

### ¿Y la "A" de RGBA?

La **A** significa **Alpha** = **transparencia**. Se añade un cuarto número del `0` al `1`:

- `1` = totalmente sólido (opaco).
- `0` = totalmente transparente (invisible).
- `0.5` = medio transparente (se ve lo de atrás).

```css
background-color: rgba(255, 0, 0, 0.5);  /* rojo a medias, semitransparente */
```

> **Metáfora del alpha:** piensa en papel celofán de color. `rgba(...,1)` es cartulina sólida; `rgba(...,0.5)` es celofán que deja ver lo que hay detrás. Útil para fondos translúcidos.

---

## 5. 🎡 HSL

**HSL** es el idioma más **intuitivo para humanos** porque describe el color como lo pensamos: "un azul claro y vivo". Sus tres valores son:

- **H** = _Hue_ (tono): la posición en la rueda de colores, de `0` a `360` grados. (0 = rojo, 120 = verde, 240 = azul).
- **S** = _Saturation_ (saturación): qué tan vivo o apagado, de `0%` a `100%`.
- **L** = _Lightness_ (luminosidad): qué tan claro u oscuro, de `0%` (negro) a `100%` (blanco).

```css
color: hsl(0, 100%, 50%);    /* rojo puro */
color: hsl(240, 100%, 50%);  /* azul puro */
```

```mermaid
flowchart LR
    A["hsl(0, 100%, 50%)"] --> B["H = 0 tono rojo"]
    A --> C["S = 100% bien vivo"]
    A --> D["L = 50% ni claro ni oscuro"]
```

> **Por qué HSL es genial:** ¿quieres el mismo color pero más claro? Solo subes la **L**. ¿Más apagado? Bajas la **S**. Con HEX o RGB tendrías que recalcular todo. HSL es como tener perillas separadas para "qué color", "qué tan vivo" y "qué tan claro".

### Resumen de los tres idiomas

|Sistema|Ejemplo (rojo)|Mejor para|
|---|---|---|
|HEX|`#ff0000`|Copiar/pegar, lo más común|
|RGB/RGBA|`rgb(255,0,0)`|Cuando necesitas transparencia (RGBA)|
|HSL|`hsl(0,100%,50%)`|Ajustar tonos a mano fácilmente|

> **¿Cuál usar?** Al principio, **HEX** (lo verás en todos lados). Cuando necesites transparencia, **RGBA**. Cuando quieras jugar con variaciones de un color, **HSL**. No hay uno "correcto": son tres formas de decir lo mismo.

---

## 6. ✍️ Tipografía básica

Ahora vamos a controlar **cómo se ve el texto**. Cinco propiedades clave.

### `font-size` — el tamaño de la letra

```css
p { font-size: 16px; }
h1 { font-size: 32px; }
```

Se mide normalmente en `px` (píxeles). Más número = letra más grande.

> **Dato útil:** el tamaño cómodo para leer un párrafo en pantalla ronda los **16px**. Más pequeño cansa la vista.

### `font-family` — el tipo de letra

```css
p { font-family: Arial, sans-serif; }
```

Es elegir la "personalidad" de la letra. Hay dos grandes familias:

- **Serif** (con "patitas" decorativas, como Times): aspecto clásico, formal.
- **Sans-serif** (sin patitas, como Arial): aspecto limpio, moderno. La favorita en pantallas.

> **¿Por qué se ponen varias separadas por coma?** `font-family: Arial, sans-serif;` significa: _"usa Arial; si no está disponible, usa cualquier sans-serif"_. Es un plan B. Como decir "tráeme Coca-Cola; si no hay, cualquier refresco de cola".

### `font-weight` — el grosor (negrita)

```css
p { font-weight: normal; }   /* texto normal */
h1 { font-weight: bold; }    /* negrita */
```

También acepta números: `400` es normal, `700` es negrita. Más número = más grueso.

### `line-height` — el espacio entre líneas

Controla qué tan separadas están las líneas de un párrafo, **verticalmente**.

```css
p { line-height: 1.5; }
```

El `1.5` significa "una vez y media la altura de la letra".

> **Metáfora:** es como el interlineado de Word. Líneas muy pegadas (`1`) cansan y se ven apretadas; un `1.5` o `1.6` da "aire" y se lee mucho mejor. Piensa en respirar entre renglones. 🌬️

### `text-align` — la alineación

Dónde se pega el texto horizontalmente.

```css
p { text-align: left; }      /* izquierda (por defecto) */
h1 { text-align: center; }   /* centrado */
```

Valores: `left`, `center`, `right`, `justify`.

```mermaid
flowchart TD
    A["Tipografia basica"] --> B["font-size: tamano"]
    A --> C["font-family: tipo de letra"]
    A --> D["font-weight: grosor"]
    A --> E["line-height: espacio entre lineas"]
    A --> F["text-align: alineacion"]
```

### Ejemplo juntando todo

```css
.parrafo {
  font-family: Arial, sans-serif;
  font-size: 16px;
  font-weight: normal;
  line-height: 1.6;
  text-align: left;
  color: #333;
}
```

Esto produce un párrafo limpio, cómodo y profesional. Es prácticamente la receta estándar de la web.

---

## 7. ✅ Buenas prácticas: que se lea bien

Saber poner colores y texto es una cosa. Hacer que se **lea cómodamente** es lo que separa a un principiante de alguien con buen ojo. Tres reglas:

### 📖 Legibilidad

Que el texto se pueda leer **sin esfuerzo**. Para lograrlo:

- Tamaño suficiente (≈16px en párrafos).
- Buen `line-height` (1.5–1.6).
- No usar tipos de letra raros o muy decorativos para textos largos.

### 🌗 Contraste

La diferencia entre el texto y el fondo. **Es la regla más importante.**

```mermaid
flowchart LR
    A["Texto gris claro sobre fondo blanco"] --> B["MAL: cuesta leer"]
    C["Texto oscuro sobre fondo claro"] --> D["BIEN: se lee facil"]
```

> **Metáfora:** imagina escribir con lápiz amarillo sobre papel blanco. Técnicamente escribiste algo, pero nadie lo ve. El contraste es asegurarte de que la tinta y el papel sean _bien distintos_ en claridad.

Combinaciones seguras: texto oscuro (`#333`, no `#000` puro que cansa) sobre fondo claro, o texto claro sobre fondo oscuro.

### 📏 Tamaños correctos

Crea una **jerarquía**: los títulos grandes, el texto normal mediano, las notas pequeñas. Así el ojo sabe qué es importante.

```css
h1 { font-size: 32px; }   /* título principal: grande */
h2 { font-size: 24px; }   /* subtítulo: mediano-grande */
p  { font-size: 16px; }   /* texto: cómodo */
small { font-size: 12px; } /* notas: pequeño */
```

> **Metáfora de la jerarquía:** un periódico. El titular es enorme, el subtítulo mediano, la noticia normal y la letra chica al pie. El tamaño guía al lector sobre qué leer primero. 📰

---

## 🧗 Filosofía del módulo

1. **Los tres idiomas de color dicen lo mismo.** No te abrumes: HEX, RGB y HSL son tres maneras de escribir el mismo color. Aprende HEX primero, el resto vendrá solo.
2. **El contraste manda.** Antes que un color "bonito", busca un color _legible_. Lo bonito que no se lee, no sirve.
3. **Experimenta en DevTools.** ¿Recuerdas la lupa del Módulo 1? Cambia colores y tamaños en vivo con F12 y observa qué se ve mejor. Aprender mirando es válido.

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`color`|Color del texto (la tinta)|
|`background-color`|Color del fondo (el papel)|
|HEX|Color en clave: `#ff0000`|
|RGB|Color con números 0-255: `rgb(255,0,0)`|
|RGBA|RGB + transparencia (la A, de 0 a 1)|
|HSL|Color por tono, saturación y luz|
|`font-size`|Tamaño de letra (≈16px ideal)|
|`font-family`|Tipo de letra (con plan B)|
|`font-weight`|Grosor / negrita|
|`line-height`|Espacio entre líneas (1.5–1.6)|
|`text-align`|Alineación del texto|
|Contraste|Texto y fondo bien distintos = legible|

---

**Siguiente paso sugerido:** toma el ejemplo del párrafo limpio de arriba, pégalo en tu editor y juega con el `color` usando HEX, luego RGBA con transparencia, y por último HSL subiendo y bajando la luminosidad. Mira cómo cambia. 🎨