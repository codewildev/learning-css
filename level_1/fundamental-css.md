# 🎨 NIVEL 1 — CSS Fundamental

> Una guía para personas que **nunca** han tocado código. Sin tecnicismos asustadizos, con metáforas, ejemplos y dibujos. Vamos a perderle el miedo al código juntos.

---

## 🎯 ¿Qué vamos a lograr?

Al terminar este nivel vas a entender:

- Cómo funciona CSS y para qué sirve.
- Cómo aplicar estilos a una página.
- Cómo mover y acomodar elementos.
- Cómo construir interfaces simples (botones, tarjetas, menús).

No necesitas saber nada antes de empezar. Solo curiosidad. 🙂

---

## 🧠 Primero, la idea grande: HTML vs CSS

Imagina que estás construyendo una casa.

- **HTML** son los _ladrillos y la estructura_: las paredes, las puertas, las ventanas. Define **qué** cosas existen.
- **CSS** es la _decoración_: el color de las paredes, el tamaño de las ventanas, dónde va el sofá. Define **cómo se ven** esas cosas.

```mermaid
flowchart LR
    A[🧱 HTML<br/>La estructura] --> C[🏠 Página web<br/>terminada]
    B[🎨 CSS<br/>La decoración] --> C
```

Una página con HTML pero sin CSS es como una casa en obra gris: funciona, pero es fea. CSS es lo que la hace bonita y habitable.

> **Metáfora clave:** HTML pone los huesos, CSS pone la piel y la ropa.

---

## 🍱 ¿Cómo se escribe una regla CSS?

Toda instrucción de CSS tiene la misma forma. Piensa en darle una orden a un mesero:

> "Para **la mesa 5** (a quién), quiero que el **mantel** (qué) sea **rojo** (cómo)."

En CSS eso se ve así:

```css
p {
  color: red;
}
```

Vamos por partes:

```mermaid
flowchart TD
    A["p { color: red; }"]
    A --> B["p<br/>👉 EL SELECTOR<br/>(a quién le hablo)"]
    A --> C["color<br/>👉 LA PROPIEDAD<br/>(qué quiero cambiar)"]
    A --> D["red<br/>👉 EL VALOR<br/>(cómo lo quiero)"]
```

- **Selector** (`p`): a quién le aplico el estilo (en este caso, a todos los párrafos).
- **Propiedad** (`color`): qué característica voy a cambiar.
- **Valor** (`red`): cómo lo quiero.

La propiedad y el valor van **dentro de llaves `{ }`** y se separan con **dos puntos `:`** y terminan en **punto y coma `;`**.

> **Truco para memorizar:** `propiedad: valor;` se lee como _"esto: así;"_. Color: rojo. Tamaño: grande.

---

## 🔌 ¿Cómo conecto el CSS con la página?

Hay tres formas de aplicar estilos. De la peor a la mejor práctica:

### 1. En línea (inline) — _el parche rápido_

Se escribe dentro del propio elemento HTML.

```html
<p style="color: blue;">Hola</p>
```

Es como escribir a mano una nota pegada en cada objeto. Funciona, pero se vuelve un caos si tienes muchos.

### 2. Interno — _la lista en la nevera_

Va en una sección `<style>` arriba de la página.

```html
<style>
  p { color: blue; }
</style>
```

### 3. Externo — _el manual de instrucciones_ ✅ (el recomendado)

El CSS vive en su propio archivo (ej. `estilos.css`) y la página lo "llama".

```html
<link rel="stylesheet" href="estilos.css">
```

```mermaid
flowchart LR
    H[📄 index.html] -->|link| E[🎨 estilos.css]
    E -->|aplica estilos| H
```

> **Por qué el externo es mejor:** un solo archivo de estilos puede vestir miles de páginas. Cambias un color ahí y se actualiza en todos lados. Es como tener un único guardarropa para toda la familia.

---

## 🎯 Los selectores: aprendiendo a "señalar"

Un selector es la forma de decir **a quién** quiero estilizar. Los tres más importantes:

|Selector|Símbolo|A quién apunta|Metáfora|
|---|---|---|---|
|Etiqueta|`p`, `h1`|A **todos** los de ese tipo|"Todos los que lleven camiseta roja"|
|Clase|`.aviso`|A los que tengan esa **clase**|"Todos los del grupo VIP"|
|ID|`#menu`|A **uno solo** y único|"Esa persona específica con DNI 123"|

```css
/* Todos los párrafos */
p { color: gray; }

/* Solo los elementos con class="aviso" */
.aviso { color: red; }

/* El único elemento con id="menu" */
#menu { background: black; }
```

En el HTML se vería así:

```html
<p>Texto normal y gris.</p>
<p class="aviso">¡Texto de aviso en rojo!</p>
<div id="menu">El menú negro</div>
```

> **Regla de oro:** usa **clases** casi siempre. Las clases se pueden repetir y reutilizar; los IDs son únicos y se reservan para casos especiales.

---

## 📦 El modelo de caja (Box Model): el concepto MÁS importante

Esto es lo que más confunde al principio, así que vamos despacio.

**Cada elemento en una página es una caja.** Sí, _todo_: un texto, una imagen, un botón... todo es una caja rectangular, aunque no la veas.

Y cada caja tiene 4 capas, como un regalo envuelto:

```mermaid
flowchart TD
    subgraph MARGIN["🌫️ MARGIN — espacio EXTERIOR (separa de otras cajas)"]
        subgraph BORDER["🔲 BORDER — el borde de la caja"]
            subgraph PADDING["🛏️ PADDING — relleno INTERIOR (aire alrededor del contenido)"]
                CONTENT["📝 CONTENT<br/>(el contenido real:<br/>texto o imagen)"]
            end
        end
    end
```

Metáfora del **cuadro colgado en la pared**:

- **Content** → la foto.
- **Padding** → el _passe-partout_, ese margen blanco entre la foto y el marco.
- **Border** → el marco de madera.
- **Margin** → la distancia entre ese cuadro y el cuadro de al lado.

```css
.tarjeta {
  width: 200px;        /* ancho del contenido */
  padding: 20px;       /* relleno interno */
  border: 2px solid black;  /* el marco */
  margin: 30px;        /* separación con lo de afuera */
}
```

> **Confusión típica:** ¿padding o margin? Recuerda: **padding empuja hacia ADENTRO** (aleja el contenido del borde), **margin empuja hacia AFUERA** (aleja la caja de sus vecinas).

---

## 🎨 Propiedades que usarás todo el tiempo

Aquí están las herramientas básicas de tu caja de pinturas:

### Color y fondo

```css
.caja {
  color: white;            /* color del texto */
  background-color: navy;  /* color de fondo */
}
```

### Texto

```css
.titulo {
  font-size: 24px;         /* tamaño de letra */
  font-weight: bold;       /* grosor (negrita) */
  text-align: center;      /* alineación: left, center, right */
  font-family: Arial;      /* tipo de letra */
}
```

### Tamaño

```css
.bloque {
  width: 300px;    /* ancho */
  height: 150px;   /* alto */
}
```

> **Tip de colores:** puedes usar nombres (`red`, `blue`), códigos hex (`#ff0000`) o RGB (`rgb(255,0,0)`). Al principio usa nombres, es más fácil.

---

## 🚚 Mover y acomodar elementos: Flexbox

Llegamos a la parte mágica: **cómo organizar las cosas en la pantalla**. La herramienta moderna se llama **Flexbox**.

Imagina una **caja de huevos** o una **bandeja de mesero**: tú decides si los elementos van en fila, separados, centrados, al inicio o al final.

Para activarlo, le das `display: flex` al **contenedor** (la caja de afuera):

```css
.contenedor {
  display: flex;
  justify-content: center;  /* alineación horizontal */
  align-items: center;      /* alineación vertical */
  gap: 10px;                /* espacio entre elementos */
}
```

```mermaid
flowchart LR
    subgraph C["📦 .contenedor (display: flex)"]
        direction LR
        A[Caja 1] --- B[Caja 2] --- D[Caja 3]
    end
```

Las dos propiedades estrella:

- **`justify-content`** → controla el eje **horizontal** (izquierda ↔ derecha). Valores útiles: `center`, `space-between`, `flex-start`, `flex-end`.
- **`align-items`** → controla el eje **vertical** (arriba ↕ abajo).

> **El truco que todos buscan:** ¿cómo centro algo perfectamente? `display: flex; justify-content: center; align-items: center;`. Esos tres renglones centran cualquier cosa en el medio. Guárdalos como oro. 🏆

---

## 🛠️ Construyamos algo real: una tarjeta

Juntemos todo en un mini proyecto. Vamos a hacer una **tarjeta** simple (como las que ves en cualquier app).

**HTML:**

```html
<div class="tarjeta">
  <h2>Café del día</h2>
  <p>Un espresso suave y aromático.</p>
  <button class="boton">Pedir</button>
</div>
```

**CSS:**

```css
.tarjeta {
  width: 250px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 12px;      /* esquinas redondeadas */
  text-align: center;
  background-color: white;
}

.boton {
  background-color: #6f4e37;  /* color café */
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
}
```

Mira lo que aplicamos: una caja con `padding` y `border` (modelo de caja), colores de fondo y texto, esquinas redondeadas, y un botón estilizado. **Eso ya es CSS de verdad.** 🎉

---

## 🗺️ Tu mapa de progreso

```mermaid
flowchart TD
    A[1. Qué es CSS<br/>HTML vs CSS] --> B[2. Sintaxis<br/>selector + propiedad + valor]
    B --> C[3. Cómo conectarlo<br/>inline / interno / externo]
    C --> D[4. Selectores<br/>etiqueta / clase / id]
    D --> E[5. Modelo de caja<br/>margin · border · padding]
    E --> F[6. Propiedades<br/>color · texto · tamaño]
    F --> G[7. Flexbox<br/>acomodar elementos]
    G --> H[8. ✅ Construir<br/>interfaces simples]
```

---

## 🧗 La filosofía: pierde el miedo al código

Tres ideas para acompañarte:

1. **El código no se rompe.** Equivocarte no daña nada. Borras, pruebas otra vez. Es como un cuaderno de dibujo infinito.
2. **Aprende haciendo, no memorizando.** Nadie se sabe todas las propiedades de memoria. Se buscan cuando se necesitan. Lo importante es entender los _conceptos_ (caja, selector, flex).
3. **Empieza pequeño.** Cambia un color. Luego mueve una caja. Luego centra algo. Cada pequeño "¡funcionó!" construye confianza.

> No estás aprendiendo a programar. Estás aprendiendo a **decorar**. Y eso lo puede hacer cualquiera. ✨

---

## ✅ Mini repaso final

|Concepto|En una frase|
|---|---|
|CSS|La ropa de la página web|
|Regla|`selector { propiedad: valor; }`|
|Selector|A quién le hablo (`.clase`)|
|Box Model|Todo es una caja con 4 capas|
|Padding|Aire por dentro|
|Margin|Aire por fuera|
|Flexbox|Para acomodar y centrar|

**Siguiente paso sugerido:** abre un editor online gratuito (como CodePen), copia la tarjeta de arriba y cámbiale los colores. Ese es tu primer experimento. 🚀

#  📝 Temario
| Modulo                               | Temario                                                                                                                                                                                                                                                                                                   | Pagina                                                      |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| 🧩 MÓDULO 1 — Introducción a CSS     | - Qué es CSS.<br>- Cómo CSS trabaja con HTML.<br>- Anatomía de una regla CSS.<br>- Selectores básicos.<br>- Propiedades y valores.<br>- Llaves `{}` y `;`.<br>- CSS inline, internal y external.<br>- DevTools básicos.                                                                                   | [introduction-to-css](./introduction-to-css.md)             |
| 🧩 MÓDULO 2 — Colores y Texto        | ### Temas<br><br>- `color`<br>- `background-color`<br>- HEX<br>- RGB/RGBA<br>- HSL<br><br>### Tipografía básica<br><br>- `font-size`<br>- `font-family`<br>- `font-weight`<br>- `line-height`<br>- `text-align`<br><br>### Buenas prácticas<br><br>- legibilidad,<br>- contraste,<br>- tamaños correctos. | [colors-and-text](./colors-and-text.md)                     |
| 🧩 MÓDULO 3 — El Modelo de Caja      | ### Temas<br><br>- `width`<br>- `height`<br>- `padding`<br>- `margin`<br>- `border`<br><br>### box-sizing<br><br>```<br>box-sizing: border-box;<br>```<br><br>### Reset CSS básico<br><br>```<br>* {<br>  margin: 0;<br>  padding: 0;<br>}<br>```                                                         | [the-box-model](./the-box-model.md)                         |
| 🧩 MÓDULO 4 — Display y Position     | ## Temas<br><br>### Display<br><br>- `block`<br>- `inline`<br>- `inline-block`<br>- `none`<br><br>### Position<br><br>- `relative`<br>- `absolute`<br>- `fixed`<br>- `sticky`<br><br>### z-index<br><br>- capas visuales.                                                                                 | [display-and-position](./display-and-position.md)           |
| 🧩 MÓDULO 5 — Fondos e Imágenes      | ## Temas<br><br>### Fondos<br><br>- `background-image`<br>- `background-size`<br>- `background-position`<br><br>### Imágenes<br><br>- `object-fit`<br>- `object-position`<br><br>### Bordes y sombras<br><br>- `border-radius`<br>- `box-shadow`                                                          | [backgrounds-and-images](./backgrounds-and-images.md)       |
| 🧩 MÓDULO 6 — Pseudoclases y Estados | ## Temas<br><br>- `:hover`<br>- `:focus`<br>- `:active`<br><br>### Formularios<br><br>- `:checked`<br>- `:disabled`<br><br>### Pseudoelementos<br><br>- `::before`<br>- `::after`                                                                                                                         | [pseudo-classes-and-states](./pseudo-classes-and-states.md) |
| 🧩 MÓDULO 7 — Flexbox                | ## Temas<br><br>- `display: flex`<br>- `justify-content`<br>- `align-items`<br>- `gap`<br>- dirección de ejes.                                                                                                                                                                                            | [flexbox](./flexbox.md)                                     |
| 🧩 MÓDULO 8 — Responsive Básico      | ## Temas<br><br>- Media queries.<br>- Mobile First.<br>- `%`<br>- `vw`<br>- `vh`<br>- `rem`                                                                                                                                                                                                               | [basic-responsive](./basic-responsive.md)                   |
| 🧩 MÓDULO 9 — Mini Proyectos         | ## Proyectos<br><br>- Navbar.<br>- Tarjeta responsive.<br>- Formulario.<br>- Hero section.<br>- Landing simple.                                                                                                                                                                                           | No aplica                                                   |
