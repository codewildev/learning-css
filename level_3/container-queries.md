# 🧩 MÓDULO 25 — Container Queries

> Una de las mejores adiciones recientes al CSS. Hasta ahora, lo "responsive" miraba el tamaño de la **pantalla**. Las container queries hacen que un componente se adapte al tamaño de **su contenedor**, sin importar la pantalla. Es un cambio de mentalidad que vuelve tus componentes verdaderamente inteligentes e independientes. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. El problema de las media queries"] --> B["2. Que son las container queries"]
    B --> C["3. Como se usan (2 pasos)"]
    C --> D["4. Responsive por componente"]
    D --> E["5. Layouts inteligentes"]
```

> **Nota tranquilizadora:** las container queries (de tamaño) están soportadas en todos los navegadores modernos desde 2023 y son **listas para producción en 2026**, sin necesitar trucos. Puedes usarlas ya. ✅

---

## 1. 🤔 El problema de las media queries

Recuerda las media queries (Módulo 8): adaptan el diseño según el ancho de la **pantalla**. Funcionan genial para la estructura general de la página. Pero tienen un punto ciego.

Imagina una **tarjeta** que pones en dos sitios: en una barra lateral estrecha y en el área principal ancha. Con media queries, la tarjeta solo sabe el tamaño de la _pantalla_, no del _hueco_ donde está metida. Así que en una pantalla grande, **ambas** tarjetas se ven "anchas"... aunque una esté en una columna estrechísima. Resultado: se ve mal apretada.

```mermaid
flowchart TD
    A["Media query: mira el tamano de la PANTALLA"] --> B["Problema: el componente no sabe el tamano de SU hueco"]
    B --> C["La misma tarjeta se ve mal en una columna estrecha de pantalla grande"]
```

### La metáfora del termostato de toda la casa 🌡️

Una media query es como **un solo termostato para toda la casa**: ajusta según la temperatura general, pero no sabe que la cocina está ardiendo y el sótano helado. Trata a todas las habitaciones igual. Lo que necesitamos es un termostato **por habitación**. Eso son las container queries.

---

## 2. 💡 ¿Qué son las container queries?

Una **container query** adapta un componente según el tamaño de **su contenedor** (el hueco donde vive), no de la pantalla. El componente se vuelve **consciente de su propio espacio** y se adapta a él, esté donde esté.

```mermaid
flowchart LR
    A["Media query: responde a la PANTALLA"]
    B["Container query: responde al CONTENEDOR del componente"]
```

### La metáfora del camaleón 🦎

Un camaleón cambia de color según **el entorno inmediato** donde está, no según el clima general del país. Ponlo en una hoja verde y se vuelve verde; en una rama marrón, marrón. Un componente con container queries es un camaleón: se adapta al **hueco concreto** donde lo pongas. La misma tarjeta se ve compacta en una columna estrecha y amplia en una ancha, **automáticamente**.

> **El cambio de mentalidad:** dejas de pensar "¿qué tamaño tiene la pantalla?" y empiezas a pensar "¿qué tamaño tiene el espacio donde vive este componente?". Esto hace que tus componentes sean **reutilizables de verdad**: los pones en cualquier hueco y se ven bien solos. Es la culminación de la idea de componente del Módulo 15. 🧩

---

## 3. 🛠️ Cómo se usan (en 2 pasos)

Igual que Flexbox o Grid, hay un **contenedor** y reglas que responden a él. Son dos pasos:

### Paso 1: declarar el contenedor

Le dices a un elemento "tú eres un contenedor que se puede consultar" con `container-type`:

```css
.envoltorio-tarjeta {
  container-type: inline-size;   /* vigila el ANCHO de este contenedor */
}
```

`inline-size` significa "responde al ancho". Es el valor que usarás casi siempre.

### Paso 2: escribir la query con `@container`

Ahora escribes estilos que se aplican según el ancho **del contenedor**, no de la pantalla:

```css
/* Cuando el CONTENEDOR mida 400px o mas: */
@container (min-width: 400px) {
  .tarjeta {
    display: flex;   /* en horizontal cuando hay espacio */
  }
}
```

```mermaid
flowchart TD
    A["Paso 1: container-type: inline-size en el contenedor"]
    B["Paso 2: @container (min-width: ...) con los estilos"]
    A --> C["El componente responde al ancho de SU contenedor"]
    B --> C
```

> **¡La sintaxis te suena!** `@container (min-width: 400px)` es casi idéntica a `@media (min-width: 400px)` del Módulo 8. La diferencia es **a qué mira**: `@media` mira la pantalla, `@container` mira el contenedor. Si ya sabes media queries, ya sabes container queries. 🎯

> **Tip profesional (verificado):** si tienes contenedores anidados, dales nombre con `container-name` para que la query apunte al correcto y evitar confusiones. Y usa `inline-size` (ancho), no `size`, salvo casos especiales: es lo recomendado.

---

## 4. 🃏 Responsive por componente

Aquí está el corazón del módulo. "Responsive por componente" significa que **cada componente lleva su propia lógica de adaptación incorporada**, y se ve bien en cualquier contexto sin que tú lo retoques.

### Ejemplo: una tarjeta que se adapta a su hueco

```css
.envoltorio-tarjeta {
  container-type: inline-size;
}

/* Por defecto (contenedor estrecho): apilada en vertical */
.tarjeta {
  display: block;
}

/* Si el contenedor es ancho: imagen y texto lado a lado */
@container (min-width: 400px) {
  .tarjeta {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: 1rem;
  }
}
```

La **misma** tarjeta:

- En una barra lateral estrecha → se apila en vertical (imagen arriba, texto abajo).
- En el área principal ancha → se pone horizontal (imagen al lado del texto).

¡Y tú no escribiste nada específico para cada sitio! La tarjeta **se adapta sola** a donde la pongas. 🪄

```mermaid
flowchart TD
    A["La MISMA tarjeta"] --> B["En columna estrecha: apilada vertical"]
    A --> C["En area ancha: horizontal lado a lado"]
```

> **Por qué esto es revolucionario:** antes, un componente reutilizable no podía saber en qué tipo de hueco caería, así que o se veía mal en algunos sitios o tenías que crear variantes manuales. Ahora **construyes el componente una vez, con su inteligencia dentro, y funciona en cualquier lado**. Es el sueño de la reutilización hecho realidad. ♻️

> **Unidades de contenedor:** existen unidades como `cqw` (1% del ancho del contenedor), parecidas a `vw` pero relativas al contenedor en vez de la pantalla. Útiles para tipografía y espaciados que escalan con el hueco del componente, no con la ventana.

---

## 5. 🧠 Layouts inteligentes

Combinando container queries con lo que ya sabes (Grid, Flexbox, componentes), construyes **layouts inteligentes**: estructuras donde cada pieza se acomoda sola según el espacio que le toca, creando diseños que se reorganizan con elegancia sin esfuerzo manual.

### La división de trabajo perfecta

La estrategia profesional en 2026 **no es elegir** entre media y container queries, sino **usar cada una para lo suyo**:

```mermaid
flowchart TD
    A["Estrategia moderna"] --> B["MEDIA queries: estructura GENERAL de la pagina (cuantas columnas, layout global)"]
    A --> C["CONTAINER queries: adaptacion de cada COMPONENTE dentro de esa estructura"]
```

- **Media queries** → decisiones a nivel de **página**: ¿cuántas columnas tiene el layout general?, ¿se muestra la barra lateral?
- **Container queries** → decisiones a nivel de **componente**: ¿cómo se acomoda esta tarjeta en el hueco que le tocó?

### La metáfora del edificio y los inquilinos 🏢

Las media queries son el **arquitecto del edificio**: deciden cuántos pisos, dónde van las paredes maestras, la estructura general. Las container queries son **cada inquilino** decorando su apartamento según el tamaño que le tocó: el del estudio pequeño aprovecha distinto que el del ático amplio. El edificio (media queries) define el marco; cada inquilino (container queries) se adapta a su espacio. Juntos, todo encaja. 🏗️

> **El resultado:** layouts que "simplemente funcionan". Mueves un componente de un sitio a otro y se ve bien sin tocar nada. Añades una columna y las tarjetas se reacomodan solas. Eso es un layout inteligente: la lógica de adaptación vive en cada pieza, no en un montón de reglas globales frágiles. 🧠

---

## 🛠️ Todo junto: una tarjeta universal

Apliquemos el módulo en un componente que funciona en cualquier hueco:

```css
/* El contenedor vigila su ancho */
.col {
  container-type: inline-size;
}

/* Tarjeta base: compacta (para huecos estrechos) */
.tarjeta {
  display: block;
  padding: 1rem;
  border-radius: 12px;
}
.tarjeta__img { width: 100%; }

/* Cuando el contenedor da espacio (>= 450px): se expande */
@container (min-width: 450px) {
  .tarjeta {
    display: grid;
    grid-template-columns: 150px 1fr;
    gap: 1.25rem;
    align-items: center;
  }
  .tarjeta__img { width: 150px; }
}
```

```html
<div class="col"><div class="tarjeta">...</div></div>  <!-- se adapta a esta columna -->
```

Resultado: una sola tarjeta que se ve perfecta tanto en una barra lateral estrecha como en una sección ancha, adaptándose ella sola al espacio. La pones donde quieras y "simplemente funciona". **Eso es un componente verdaderamente inteligente y reutilizable.** 🎉

---

## 🧗 Filosofía del módulo

1. **Piensa en el contenedor, no en la pantalla.** Es el cambio de mentalidad clave. Un componente debe preguntarse "¿cuánto espacio tengo aquí?", no "¿qué tan grande es la pantalla?".
2. **Media y container queries son socias, no rivales.** Media para la estructura de la página; container para los componentes dentro. Usa cada una donde brilla.
3. **Construye una vez, usa en cualquier hueco.** El gran premio: componentes con su inteligencia incorporada que funcionan en cualquier contexto. La reutilización definitiva.
4. **Experimenta en DevTools (F12).** Cambia el ancho del contenedor (no de la ventana) y mira el componente reaccionar. Ver una tarjeta transformarse al estrechar su columna lo deja todo claro. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Media query|Responde al tamaño de la pantalla (el termostato de la casa)|
|Container query|Responde al tamaño del contenedor (el camaleón)|
|`container-type: inline-size`|Declara un contenedor consultable (vigila su ancho)|
|`@container (min-width: ...)`|Estilos según el ancho del contenedor|
|`container-name`|Nombra contenedores para apuntar al correcto|
|`cqw`, `cqh`|Unidades relativas al contenedor (como vw/vh pero del hueco)|
|Responsive por componente|Cada pieza lleva su adaptación incorporada|
|Estrategia 2026|Media para la página + container para los componentes|

---

**Siguiente paso sugerido:** copia la tarjeta universal, ponla en dos columnas de distinto ancho (una estrecha y una ancha) y observa cómo la misma tarjeta se ve diferente en cada una, sin tocar su código. Luego, con **F12**, arrastra el ancho de la columna contenedora y mira la tarjeta pasar de vertical a horizontal al cruzar el umbral. Acabas de hacer responsive de verdad moderno. 🦎