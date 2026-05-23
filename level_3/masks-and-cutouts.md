# 🧩 MÓDULO 21 — Máscaras y Recortes

> Hasta ahora todos tus elementos eran rectángulos (recuerda el modelo de caja). Aquí aprenderás a **romper esa forma**: recortar elementos en triángulos, círculos, formas onduladas, o revelar imágenes a través de siluetas. Es la herramienta para diseños que se salen del molde. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. La idea: romper el rectangulo"] --> B["2. clip-path - recortar formas"]
    B --> C["3. Mascaras CSS - revelar a traves de una silueta"]
    C --> D["4. Formas dinamicas"]
    D --> E["5. Overlays modernos"]
```

---

## 🤔 Primero: la tiranía del rectángulo

¿Te diste cuenta? Todo en CSS es un rectángulo: cajas, imágenes, botones... Es el modelo de caja del Módulo 3. Pero los diseños modernos tienen **diagonales, ondas, círculos, formas raras**. ¿Cómo se logran? Con **recortes y máscaras**.

### La metáfora de las tijeras y la plantilla ✂️

- Un **recorte** (`clip-path`) es como tomar unas tijeras y **cortar el elemento** en la forma que quieras: un triángulo, un hexágono, una onda. Lo que queda fuera del corte, desaparece.
- Una **máscara** (`mask`) es como poner una **plantilla con agujeros** sobre el elemento: solo se ve lo que asoma por los agujeros.

Suenan parecidos, pero verás la diferencia. Empecemos por el más sencillo.

---

## 2. ✂️ `clip-path` — recortar formas

`clip-path` **recorta** un elemento según una forma que tú defines. Todo lo que queda fuera de la forma se vuelve invisible.

```css
.elemento {
  clip-path: circle(50%);   /* recorta en circulo */
}
```

### Formas que puedes usar

```css
clip-path: circle(50%);                              /* circulo */
clip-path: ellipse(40% 50%);                         /* elipse/ovalo */
clip-path: polygon(50% 0%, 100% 100%, 0% 100%);      /* triangulo */
clip-path: inset(10% 20%);                           /* rectangulo recortado */
```

### La estrella: `polygon` (cualquier forma con puntos)

`polygon()` dibuja una forma uniendo **puntos** (coordenadas). Cada par de números es un punto (X% Y%), y el navegador los une con líneas rectas.

```css
clip-path: polygon(50% 0%, 100% 100%, 0% 100%);
/*          punta arriba, abajo-der, abajo-izq = triangulo */
```

### La metáfora del recorte de papel ✂️📄

Imagina una hoja con un dibujo. `polygon` es marcar puntos con lápiz y luego unirlos cortando con tijeras: la forma resultante es lo que conservas; el resto se cae. Cada coordenada es uno de esos puntos de corte.

```mermaid
flowchart TD
    A["clip-path"] --> B["circle() - circulo"]
    A --> C["ellipse() - ovalo"]
    A --> D["polygon() - cualquier forma con puntos"]
    A --> E["inset() - rectangulo recortado"]
```

> **Truco para no calcular a mano:** existen "generadores de clip-path" gratis en línea donde arrastras los puntos con el mouse y te dan el código. Nadie memoriza coordenadas; se usan herramientas visuales. Búscalas como "clip-path generator". 🛠️

> **Uso típico:** secciones con bordes diagonales (muy de moda), imágenes en hexágono o círculo, flechas, formas decorativas. Todo lo que rompe la línea recta.

---

## 3. 🎭 Máscaras CSS — revelar a través de una silueta

Una **máscara** usa una imagen (normalmente con zonas transparentes) para decidir **qué partes del elemento se ven y cuáles no**. Donde la máscara es opaca, se ve; donde es transparente, se oculta.

```css
.elemento {
  mask-image: url("forma.png");
  mask-size: cover;
}
```

### Recorte vs máscara — la diferencia

```mermaid
flowchart TD
    A["clip-path: corte con tijeras, bordes DUROS y nitidos"]
    B["mask: plantilla, permite bordes SUAVES, degradados y transparencias"]
```

- `clip-path` da bordes **nítidos** (corte limpio).
- `mask` permite bordes **suaves, difuminados y graduales** (porque la máscara puede tener transparencias parciales).

### La metáfora del esténcil de grafiti 🎨

Una máscara es como un **esténcil** (plantilla) de grafiti: pones la plantilla sobre la pared y rocías pintura. Solo aparece pintura donde la plantilla tiene huecos. La forma del esténcil decide la forma del resultado. Y si la plantilla tiene zonas semitransparentes, el efecto se difumina suavemente.

### Truco potente: máscara con degradado

Puedes usar un degradado como máscara para hacer que algo **se desvanezca**:

```css
.imagen {
  mask-image: linear-gradient(to bottom, black, transparent);
  /* la imagen se desvanece de arriba (visible) hacia abajo (invisible) */
}
```

Esto crea ese efecto elegante de imágenes que se "funden" con el fondo en un borde. Muy usado en secciones modernas.

> **Cuándo elegir cuál:** ¿necesitas una forma geométrica de bordes nítidos (triángulo, hexágono)? Usa **`clip-path`**. ¿Necesitas un desvanecimiento suave o una silueta compleja? Usa **`mask`**. Cada uno brilla en lo suyo. ✅

---

## 4. 🔷 Formas dinámicas

"Dinámicas" significa formas que **reaccionan o cambian**: una sección cuyo borde diagonal se adapta al ancho, una forma que se transforma al pasar el mouse, recortes que se animan.

### Combinando con porcentajes (responsive)

Como `clip-path` usa porcentajes, las formas se **adaptan solas** al tamaño del elemento:

```css
.seccion {
  clip-path: polygon(0 0, 100% 0, 100% 90%, 0 100%);
  /* borde inferior diagonal que se mantiene proporcional en cualquier ancho */
}
```

Esto da una sección con la base inclidada que se ve bien en móvil y en escritorio sin retocar nada.

### Animando recortes (conecta con Módulo 13)

`clip-path` se puede animar con `transition`:

```css
.boton {
  clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);  /* rectangulo */
  transition: clip-path 0.4s ease;
}
.boton:hover {
  clip-path: polygon(5% 0, 100% 0, 95% 100%, 0 100%);  /* se inclina */
}
```

### La metáfora de la plastilina 🎨

Las formas dinámicas son como plastilina: no son rígidas, se moldean y cambian. Con porcentajes se adaptan al espacio; con transiciones, se transforman ante una acción. La forma deja de ser fija y cobra vida.

> **De moda:** las secciones con separadores diagonales u ondulados (en vez de líneas rectas horizontales) son una marca del diseño web actual. `clip-path` es como se hacen. 🌊

---

## 5. 🎬 Overlays modernos

Un **overlay** es una capa que se pone **encima** de otra cosa, normalmente una imagen, para mejorar la legibilidad o dar estilo. El caso clásico: texto blanco sobre una foto que, sin overlay, no se leería.

### El overlay básico: una capa oscura

```css
.hero {
  position: relative;
  background-image: url("foto.jpg");
}
.hero::before {
  content: "";
  position: absolute;
  inset: 0;                                    /* cubre todo (Modulo 4) */
  background: rgba(0, 0, 0, 0.5);              /* capa oscura semitransparente */
}
```

Esto pone una capa oscura sobre la foto, haciendo que el texto encima se lea perfectamente. Usa el `::before` del Módulo 6 y el posicionamiento del Módulo 4.

### Overlays con degradado (más elegante)

```css
.hero::before {
  background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
  /* oscuro abajo (donde va el texto), transparente arriba */
}
```

Este degradado oscurece solo la parte de abajo, donde suele ir el texto, dejando ver la foto arriba. Es el overlay que usan casi todos los sitios profesionales con foto y texto.

```mermaid
flowchart TD
    A["Foto de fondo"] --> C["Resultado: texto legible sobre foto bonita"]
    B["Overlay (capa oscura o degradado encima)"] --> C
    D["Texto encima del overlay"] --> C
```

### La metáfora de las gafas de sol 🕶️

Un overlay es como ponerle gafas de sol a una foto demasiado brillante: atenúa lo de atrás lo justo para que **lo de adelante (el texto) destaque** sin tener que esconder la imagen. La foto sigue ahí, solo que "calmada" para que el contenido principal mande.

> **El error a evitar:** texto directamente sobre una foto sin overlay. A veces se lee (si la foto es oscura justo ahí), pero en cuanto la foto cambia o tiene zonas claras, el texto desaparece. El overlay garantiza legibilidad **siempre**, sin importar la imagen. Es un detalle profesional clave. ✅

---

## 🛠️ Todo junto: una sección hero con forma y overlay

Apliquemos varias técnicas:

```css
.hero {
  position: relative;
  background-image: url("paisaje.jpg");
  background-size: cover;
  padding: 100px 40px;
  clip-path: polygon(0 0, 100% 0, 100% 92%, 0 100%);  /* base diagonal */
}

.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.7), rgba(0,0,0,0.2));
  clip-path: polygon(0 0, 100% 0, 100% 92%, 0 100%);  /* mismo recorte */
}

.hero__contenido {
  position: relative;   /* por encima del overlay */
  color: white;
}
```

Resultado: una sección hero con la base recortada en diagonal (moderna), un overlay con degradado que garantiza que el texto blanco se lea, y el contenido por encima de todo. **Eso es diseño web actual que rompe el molde rectangular.** 🎉

---

## 🧗 Filosofía del módulo

1. **El rectángulo es el punto de partida, no la cárcel.** Recortes y máscaras te liberan de la caja. Úsalo para dar personalidad, pero sin perder la legibilidad ni la usabilidad.
2. **`clip-path` para formas nítidas, `mask` para suaves.** Elegir la herramienta correcta te ahorra peleas. Forma geométrica dura → clip-path. Desvanecido o silueta → mask.
3. **El overlay no es opcional con texto sobre fotos.** Es la diferencia entre un texto que siempre se lee y uno que desaparece según la imagen. Detalle pequeño, impacto grande.
4. **Usa generadores visuales.** Para `clip-path` y degradados, no calcules a mano: arrastra puntos en una herramienta online y copia el código. Trabaja inteligente. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`clip-path`|Recorta el elemento en una forma (las tijeras)|
|`polygon()`|Cualquier forma uniendo puntos (X% Y%)|
|`circle()` / `ellipse()`|Recorte circular / ovalado|
|`mask`|Revela el elemento a través de una silueta (el esténcil)|
|clip-path vs mask|Nítido (clip) vs suave/degradado (mask)|
|Formas dinámicas|Recortes que se adaptan o animan (la plastilina)|
|Overlay|Capa encima de una foto para legibilidad (las gafas de sol)|
|`inset: 0`|Hace que una capa cubra todo el contenedor|

---

**Siguiente paso sugerido:** copia la sección hero, ponle una foto y observa la base diagonal. Luego busca un "clip-path generator" en línea, arrastra los puntos para crear una forma tuya, copia el código y pruébalo. Por último, con **F12**, anima un `clip-path` en `:hover` y mira la forma transformarse. Acabas de romper la tiranía del rectángulo. ✂️