# 🧩 MÓDULO 26 — SVG y CSS

> Los **SVG** son imágenes especiales que CSS puede colorear y animar directamente. Son los iconos nítidos que ves en toda app moderna, los gráficos que se mueven, los logos que cobran vida. Aquí aprendes a controlarlos con CSS. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Que es un SVG (y por que es especial)"] --> B["2. fill - el color de relleno"]
    B --> C["3. stroke - el color del trazo"]
    C --> D["4. Animar SVG"]
    D --> E["5. Iconografia moderna"]
```

---

## 1. 🎨 ¿Qué es un SVG y por qué es especial?

**SVG** significa _Scalable Vector Graphics_ (Gráficos Vectoriales Escalables). La diferencia con una foto normal (JPG, PNG) es **enorme**:

- Una foto normal está hecha de **píxeles** (puntitos de color). Si la agrandas, se ve **pixelada y borrosa**.
- Un SVG está hecho de **instrucciones matemáticas** ("dibuja una línea de aquí a allá, un círculo de este radio"). Por eso se puede agrandar **infinitamente sin perder nitidez**.

```mermaid
flowchart LR
    A["Foto normal (pixeles): al agrandar se ve borrosa"]
    B["SVG (matematicas): al agrandar se ve perfecto a cualquier tamano"]
```

### La metáfora de la receta vs la foto del plato 🍰

Una foto de un pastel es de tamaño fijo: si la estiras, se ve pixelada. Un SVG es como **la receta** del pastel: con las instrucciones puedes hacerlo del tamaño que quieras, siempre perfecto. La receta (matemáticas) se adapta; la foto (píxeles) no.

> **Lo mágico para nosotros:** como el SVG son instrucciones de dibujo _dentro_ del HTML, **CSS puede entrar y modificarlo**: cambiar sus colores, animarlo, reaccionar al hover. Una foto normal no permite eso; un SVG sí. Es una imagen "viva". ✨

> **Dónde los ves:** casi todos los iconos de las apps modernas son SVG (la lupa de buscar, el corazón de "me gusta", el menú hamburguesa). Nítidos en cualquier pantalla, coloreables, animables. Por eso reinan hoy.

---

## 2. 🪣 `fill` — el color de relleno

En el mundo SVG, **no se usa `color` ni `background`** como en el resto de CSS. Se usan dos propiedades propias. La primera es `fill`: el **color que rellena** una forma (el "interior" de un icono).

```css
.icono {
  fill: #2563eb;   /* rellena el icono de azul */
}
```

### La metáfora del libro para colorear 🖍️

Imagina un dibujo de contorno en un libro para colorear. `fill` es **pintar el interior** de las figuras con tu crayón. El relleno es todo lo que queda _dentro_ de las líneas.

> **El truco más útil:** un mismo icono SVG puede cambiar de color con solo CSS. Un icono de corazón gris que se vuelve rojo al hacer clic, o iconos que combinan con tu tema, todo con `fill`. No necesitas mil versiones del icono en distintos colores: uno solo, y CSS lo pinta. 🎯

---

## 3. ✏️ `stroke` — el color del trazo

`stroke` es el **color de la línea/contorno** de una forma (el "borde" del dibujo). Mientras `fill` pinta el interior, `stroke` pinta las líneas.

```css
.icono {
  fill: none;            /* sin relleno interior */
  stroke: #2563eb;       /* el contorno es azul */
  stroke-width: 2px;     /* grosor de la linea */
}
```

### La metáfora del rotulador sobre el contorno ✒️

Si `fill` es colorear el interior, `stroke` es **repasar las líneas del dibujo con un rotulador**. Puedes elegir su color (`stroke`) y su grosor (`stroke-width`). Muchos iconos modernos son solo trazo, sin relleno: líneas limpias y elegantes (el estilo "outline" tan de moda).

```mermaid
flowchart LR
    A["fill: el INTERIOR de la forma (colorear dentro)"]
    B["stroke: el CONTORNO de la forma (repasar las lineas)"]
```

> **Los dos estilos de iconos:** los iconos "rellenos" (solid) usan `fill`; los iconos "de línea" (outline) usan `stroke` con `fill: none`. Ambos estilos son populares; ahora sabes cómo se controla cada uno. Y con CSS puedes incluso cambiar de uno a otro. ✅

---

## 4. 🎬 Animar SVG

Aquí está la diversión. Como el SVG vive en el HTML, puedes animarlo con **todo lo que ya sabes**: `transition`, `transform`, `@keyframes` (Módulo 13). Y además, sus propiedades especiales (`fill`, `stroke`) también se animan.

### Ejemplo: un icono que reacciona al hover

```css
.icono {
  fill: #94a3b8;            /* gris en reposo */
  transition: fill 0.3s, transform 0.3s;
}
.icono:hover {
  fill: #ef4444;           /* rojo al pasar el mouse */
  transform: scale(1.2);   /* y crece un poco */
}
```

### El truco estrella: dibujar un trazo (efecto "se escribe solo") ✍️

Un efecto espectacular y famoso: una línea SVG que parece **dibujarse sola**, como si una mano invisible la trazara. Se logra animando dos propiedades especiales del trazo:

```css
.linea {
  stroke-dasharray: 300;        /* longitud total del trazo */
  stroke-dashoffset: 300;       /* empieza "oculto" */
  animation: dibujar 2s forwards;
}
@keyframes dibujar {
  to { stroke-dashoffset: 0; }  /* se revela progresivamente */
}
```

### La metáfora del marcador mágico 🖊️

`stroke-dasharray` y `stroke-dashoffset` funcionan como tapar un trazo y luego destaparlo poco a poco: parece que un marcador invisible va dibujando la línea en tiempo real. Es el efecto de "firma que se escribe sola" o el contorno de un logo que se traza al cargar la página. Impresiona muchísimo y es puro CSS.

```mermaid
flowchart LR
    A["stroke-dashoffset alto: el trazo esta oculto"] --> B["...animacion..."] --> C["stroke-dashoffset 0: el trazo se ha 'dibujado' completo"]
```

> **Recuerda la performance (Módulo 23):** anima `transform` y `opacity` cuando puedas (van por la GPU). Los `fill`, `stroke` y el dibujo de trazos son efectos visuales geniales, pero úsalos con medida, sobre todo si hay muchos a la vez.

---

## 5. ⭐ Iconografía moderna

La **iconografía** es el uso de iconos en una interfaz. Hoy los iconos son casi siempre SVG, por todo lo que viste: nítidos, ligeros, coloreables y animables. Saber manejarlos es esencial para interfaces profesionales.

### Por qué SVG ganó como icono

```mermaid
flowchart TD
    A["Iconos SVG"] --> B["Nitidos en cualquier pantalla (hasta en alta resolucion)"]
    A --> C["Ligeros (pesan poco, cargan rapido)"]
    A --> D["Coloreables y animables con CSS"]
    A --> E["Un solo archivo sirve para todos los tamanos y colores"]
```

### La metáfora del juego de llaves universal 🔧

Antes, tener iconos era como cargar una caja distinta de herramientas para cada tarea (un PNG por cada tamaño y color: pesado y rígido). Un icono SVG es como una **llave universal ajustable**: una sola pieza que sirve para todo, se adapta al tamaño y color que necesites. Más ligero, más flexible.

### En la práctica

Existen **librerías de iconos SVG** gratuitas (colecciones de cientos de iconos listos) que copias a tu proyecto y coloreas/animas con CSS. No tienes que dibujarlos tú: tomas el que necesitas y lo controlas con lo aprendido.

```css
/* Un sistema de iconos coherente con variables (Modulo 12) */
.icono {
  width: 24px;
  height: 24px;
  fill: var(--color-icono);
  transition: fill 0.2s, transform 0.2s;
}
.icono:hover {
  fill: var(--color-primario);
  transform: scale(1.1);
}
```

> **El detalle profesional:** iconos consistentes (mismo tamaño, mismo grosor de trazo, misma lógica de color y hover) hacen que una interfaz se sienta cuidada y unificada. Un set de iconos coherente es parte del design system (Módulo 24). Pequeños, pero marcan la diferencia. 🎯

---

## 🛠️ Todo junto: un icono de "me gusta" interactivo

Apliquemos el módulo en un icono de corazón que reacciona:

```css
.corazon {
  width: 32px;
  height: 32px;
  fill: none;                /* empieza vacio (solo contorno) */
  stroke: #ef4444;           /* contorno rojo */
  stroke-width: 2px;
  cursor: pointer;
  transition: fill 0.3s, transform 0.2s;
}

/* Al pasar el mouse: crece un poco */
.corazon:hover {
  transform: scale(1.15);
}

/* Cuando esta "activado" (con la clase .activo): se rellena */
.corazon.activo {
  fill: #ef4444;             /* se llena de rojo */
}
```

Resultado: un corazón de contorno que crece al pasar el mouse y se rellena de rojo al activarse, con transiciones suaves. El típico botón de "me gusta" de cualquier app, hecho con SVG y CSS. **Eso es iconografía moderna y viva.** 🎉

---

## 🧗 Filosofía del módulo

1. **SVG es una imagen "viva".** A diferencia de una foto, CSS puede entrar y cambiarle colores y animarla. Aprovecha esa flexibilidad: un solo SVG hace el trabajo de muchas imágenes.
2. **`fill` para el interior, `stroke` para el contorno.** Son las dos propiedades clave del mundo SVG. Olvida `color` y `background` aquí: tienen sus propias reglas.
3. **Anima con lo que ya sabes.** `transition`, `transform` y `@keyframes` funcionan igual en SVG. Solo sumas las propiedades especiales del trazo para efectos como el "dibujo automático".
4. **Consistencia en los iconos.** Un set coherente (tamaño, trazo, color, hover) eleva toda la interfaz. Es parte de pensar como diseñador de sistemas. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|SVG|Imagen vectorial (instrucciones, no píxeles): nítida a cualquier tamaño|
|Foto vs SVG|Foto se pixela al agrandar; SVG no (la receta vs la foto)|
|`fill`|Color del interior de la forma (colorear dentro)|
|`stroke`|Color del contorno/línea (repasar las líneas)|
|`stroke-width`|Grosor del trazo|
|Animar SVG|Con transition/transform/@keyframes, igual que siempre|
|`stroke-dasharray` / `stroke-dashoffset`|Efecto "el trazo se dibuja solo" (el marcador mágico)|
|Iconografía moderna|Iconos SVG: nítidos, ligeros, coloreables (la llave universal)|

---

**Siguiente paso sugerido:** busca una librería de iconos SVG gratuita en línea, copia un icono (un corazón, una estrella) a tu página y cámbiale el `fill` con CSS. Luego añade un `:hover` que lo agrande y cambie de color. Por último, si te animas, prueba el efecto `stroke-dashoffset` en una línea para verla dibujarse sola. Acabas de darle vida a un gráfico. ✨