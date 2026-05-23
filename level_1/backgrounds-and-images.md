# 🧩 MÓDULO 5 — Fondos e Imágenes

> Vamos a vestir la página con **imágenes de fondo, fotos bien encuadradas, esquinas suaves y sombras elegantes**. Aquí es donde una página empieza a verse _profesional_. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: FONDOS"] --> B["background-image, background-size, background-position"]
    C["Parte 2: IMAGENES"] --> D["object-fit, object-position"]
    E["Parte 3: BORDES Y SOMBRAS"] --> F["border-radius, box-shadow"]
```

---

# 🖼️ PARTE 1 — Fondos

Un "fondo" es una imagen que se coloca **detrás** del contenido de una caja. Como el papel tapiz de una pared: tú pones los muebles (el texto) encima.

## 1. 🌄 `background-image`

Pone una imagen como fondo de un elemento.

```css
.cabecera {
  background-image: url("paisaje.jpg");
}
```

La imagen se coloca detrás de todo lo que haya dentro de `.cabecera`.

### La metáfora del papel tapiz 🧱

`background-image` es empapelar una pared. La pared es tu caja; el papel tapiz es la imagen. El texto y los botones se colocan _encima_ de ese papel.

> **Detalle importante:** la ruta de la imagen va dentro de `url("...")`. Puede ser un archivo tuyo (`url("foto.jpg")`) o una dirección de internet.

> **El problema que verás:** por defecto, si la imagen es más pequeña que la caja, se **repite** como mosaico (se "azuleja"). Y si es más grande, se recorta. Para controlar eso existen las dos propiedades siguientes. 👇

---

## 2. 📐 `background-size`

Controla **qué tan grande** se ve la imagen de fondo dentro de la caja. Dos valores estrella:

```css
.cabecera {
  background-image: url("paisaje.jpg");
  background-size: cover;
}
```

- **`cover`** → la imagen se agranda hasta **cubrir toda la caja**, aunque tenga que recortar un poco los bordes. _No queda ningún hueco vacío._
- **`contain`** → la imagen se ajusta hasta **verse completa** dentro de la caja, aunque queden espacios vacíos a los lados.

```mermaid
flowchart TD
    A["background-size"] --> B["cover: llena toda la caja, recorta lo que sobra"]
    A --> C["contain: muestra la imagen entera, puede dejar huecos"]
```

### La metáfora del cuadro y el marco 🖼️

Imagina meter una foto en un marco de otro tamaño:

- **cover** = recortas la foto para que llene todo el marco sin bordes blancos (pierdes orillas).
- **contain** = metes la foto completa aunque queden franjas vacías alrededor (la ves entera).

> **¿Cuál uso?** Para fondos grandes (cabeceras, portadas), casi siempre **`cover`**: se ve lleno y elegante. **`contain`** cuando es vital ver la imagen completa (un logo, por ejemplo).

---

## 3. 🎯 `background-position`

Controla **qué parte** de la imagen se ve, es decir, hacia dónde se "encuadra".

```css
.cabecera {
  background-image: url("paisaje.jpg");
  background-size: cover;
  background-position: center;
}
```

Como `cover` recorta, esta propiedad decide _qué zona_ queda visible. `center` es la más común: centra la imagen y recorta por igual los bordes.

Valores: `center`, `top`, `bottom`, `left`, `right`, o combinaciones (`top right`).

### La metáfora de la ventana 🪟

Imagina que la caja es una ventana y la imagen es el paisaje detrás. `background-position` es **mover el paisaje** para decidir qué parte ves por la ventana: el centro, la parte de arriba, la esquina...

```mermaid
flowchart LR
    A["background-position: center - se ve la zona central"]
    B["background-position: top - se ve la parte de arriba"]
```

> **Combo profesional:** estas tres juntas son la receta clásica de una cabecera bonita:
> 
> ```css
> background-image: url("foto.jpg");
> background-size: cover;
> background-position: center;
> ```
> 
> Imagen que llena, sin huecos y bien encuadrada. Guárdala. ⭐

---

# 📷 PARTE 2 — Imágenes (etiqueta `<img>`)

Ojo: lo anterior era para **fondos**. Pero a veces la imagen es contenido real, puesta con la etiqueta `<img>` en el HTML. Para esas imágenes "de verdad" hay propiedades específicas.

## El problema de las imágenes deformadas 😵

Cuando le das un tamaño fijo a una imagen, suele **estirarse o aplastarse** si las proporciones no coinciden. Resultado: caras gordas o estiradas. Feo. Aquí entra `object-fit`.

## 4. 🧩 `object-fit`

Controla **cómo se ajusta una imagen `<img>`** dentro del tamaño que le diste, **sin deformarla**. Es el primo de `background-size`, pero para imágenes reales.

```css
img {
  width: 300px;
  height: 200px;
  object-fit: cover;
}
```

- **`cover`** → llena el espacio recortando lo que sobre (sin deformar).
- **`contain`** → muestra la imagen completa dentro del espacio (sin deformar, puede dejar huecos).
- **`fill`** → la estira para llenar (¡la deforma! casi nunca se quiere).

```mermaid
flowchart TD
    A["object-fit"] --> B["cover: llena sin deformar, recorta"]
    A --> C["contain: completa sin deformar, deja huecos"]
    A --> D["fill: estira y deforma - evitar"]
```

### La metáfora de la foto de perfil 👤

Piensa en subir una foto a un avatar redondo o cuadrado. Si la metieran tal cual, saldrías deforme. `object-fit: cover` recorta inteligentemente para que llenes el espacio **manteniendo tus proporciones reales**. Por eso las fotos de perfil siempre se ven bien.

> **Regla práctica:** para galerías, miniaturas y avatares con tamaño fijo, usa `object-fit: cover`. Es la solución a las imágenes deformadas, y se usa por todas partes.

---

## 5. 🎯 `object-position`

Cuando `object-fit: cover` recorta, esta propiedad decide **qué parte de la imagen conservar**. Es el gemelo de `background-position`, pero para `<img>`.

```css
img {
  object-fit: cover;
  object-position: top;   /* conserva la parte de arriba */
}
```

### La metáfora del recorte de foto ✂️

Imagina recortar una foto para que quepa en un marco. `object-position` decide **desde dónde recortas**: ¿conservas el centro?, ¿la cabeza (arriba)?, ¿los pies (abajo)? Útil, por ejemplo, para que un recorte no le corte la cara a alguien.

```mermaid
flowchart LR
    A["object-position: center - conserva el centro"]
    B["object-position: top - conserva la parte de arriba"]
```

> **Resumen de la pareja:** `object-fit` decide _cómo_ encaja la imagen; `object-position` decide _qué zona_ se queda visible. Trabajan juntas.

---

# ✨ PARTE 3 — Bordes y Sombras

Los toques finales que dan ese aire pulido y moderno.

## 6. 🔵 `border-radius`

Redondea las **esquinas** de una caja. Más número = esquinas más redondas.

```css
.tarjeta { border-radius: 12px; }
.boton   { border-radius: 8px; }
```

### El círculo perfecto

Un truco famoso: si pones `border-radius: 50%` a una caja cuadrada, ¡se vuelve un **círculo perfecto**! Por eso los avatares redondos se hacen así.

```css
.avatar {
  width: 100px;
  height: 100px;
  border-radius: 50%;   /* circulo */
}
```

```mermaid
flowchart LR
    A["border-radius: 0 - esquinas rectas"] --> B["border-radius: 12px - esquinas suaves"] --> C["border-radius: 50% - circulo"]
```

### La metáfora de limar esquinas 🪚

Imagina una mesa de madera con esquinas puntiagudas. `border-radius` es pasar la lija para suavizarlas. Un poco de lija = esquinas redonditas; mucha lija = se vuelve redonda del todo.

> **Por qué importa:** las esquinas redondeadas se sienten más amables y modernas. Casi todo el diseño actual (botones, tarjetas, fotos) las usa.

---

## 7. 🌑 `box-shadow`

Añade una **sombra** a la caja, dándole sensación de **profundidad**, como si flotara sobre la página.

```css
.tarjeta {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
```

Esos cuatro valores son, en orden:

```mermaid
flowchart TD
    A["box-shadow: 0 4px 12px rgba(0,0,0,0.15)"] --> B["0 = desplazamiento horizontal (X)"]
    A --> C["4px = desplazamiento vertical (Y), hacia abajo"]
    A --> D["12px = desenfoque (blur), que tan difusa"]
    A --> E["rgba(...) = color y transparencia de la sombra"]
```

- **1º (X)**: cuánto se mueve la sombra a los lados (`0` = centrada).
- **2º (Y)**: cuánto hacia abajo (`4px` = sombra ligera bajo la caja).
- **3º (blur)**: qué tan difusa (más px = más suave y esparcida).
- **4º (color)**: el color, casi siempre negro con transparencia (`rgba`) para que sea sutil.

### La metáfora del objeto bajo el sol ☀️

Pon un objeto bajo una lámpara: proyecta una sombra. Si lo levantas, la sombra se aleja y se difumina (parece flotar más alto). `box-shadow` simula eso: una sombra suave hace que la tarjeta parezca elevarse del papel.

> **Secreto del diseño profesional:** sombras **sutiles**. Nada de negro puro y duro. Una sombra suave y semitransparente (`rgba(0,0,0,0.1)` a `0.2`) se ve elegante; una sombra negra y dura se ve aficionada. Menos es más. 🎩

---

## 🛠️ Todo junto: una tarjeta moderna con imagen

Apliquemos el módulo completo:

```css
.tarjeta {
  width: 280px;
  border-radius: 16px;                        /* esquinas suaves */
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);    /* sombra elegante */
  overflow: hidden;                            /* recorta lo que sobresale */
}

.tarjeta img {
  width: 100%;
  height: 180px;
  object-fit: cover;          /* foto bien encuadrada, sin deformar */
  object-position: center;
}

.avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;         /* foto de perfil redonda */
  object-fit: cover;
}
```

Resultado: una tarjeta con esquinas redondeadas, sombra que la hace flotar, una imagen superior perfectamente encuadrada y un avatar redondo impecable. **Esto ya se ve como una app real.** 🎉

> **Bonus — `overflow: hidden`:** lo añadimos para que la imagen respete las esquinas redondeadas de la tarjeta. Sin él, las esquinas de la foto sobresaldrían cuadradas. Es el truco que une `border-radius` con imágenes dentro.

---

## 🧗 Filosofía del módulo

1. **Fondo vs imagen son dos mundos.** `background-image` (+ size + position) es para **fondos**. `object-fit` (+ position) es para imágenes `<img>` reales. La lógica es gemela, pero no los confundas.
2. **`cover` es tu mejor amigo.** Tanto en fondos como en imágenes, `cover` evita huecos y deformaciones. Si dudas, empieza por ahí.
3. **Sutileza en sombras y esquinas.** El buen diseño es discreto: esquinas suaves y sombras ligeras. Experimenta los valores en DevTools (F12) hasta que se vea "natural". 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`background-image`|Imagen de fondo (papel tapiz)|
|`background-size: cover`|Llena la caja sin huecos (recorta)|
|`background-size: contain`|Muestra la imagen entera (deja huecos)|
|`background-position`|Qué zona del fondo se ve (la ventana)|
|`object-fit: cover`|Imagen `<img>` ajustada sin deformar|
|`object-position`|Qué parte de la `<img>` conservar|
|`border-radius`|Esquinas redondeadas (50% = círculo)|
|`box-shadow`|Sombra para dar profundidad (sutil)|
|`overflow: hidden`|Recorta lo que sobresale de la caja|

---

**Siguiente paso sugerido:** copia la tarjeta moderna, ponle una foto cualquiera y, con **F12**, juega con `object-position` (prueba `top`, `bottom`, `center`) para ver cómo cambia el recorte. Luego sube y baja el `blur` del `box-shadow` y observa cómo la tarjeta parece flotar más o menos. ✨