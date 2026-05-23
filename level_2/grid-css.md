# 🧩 MÓDULO 10 — CSS Grid

> Si Flexbox acomoda en **una línea** (fila o columna), Grid acomoda en **dos dimensiones a la vez**: filas Y columnas. Es la herramienta definitiva para diseñar **páginas completas**. Suena potente, y lo es, pero con metáforas lo dominarás. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. display: grid - activar la cuadricula"] --> B["2. Columnas y filas"]
    B --> C["3. La unidad fr - reparto flexible"]
    C --> D["4. Areas - nombrar zonas del layout"]
    D --> E["5. Layouts complejos - paginas completas"]
```

---

## 🤔 Primero: ¿Grid o Flexbox?

Ya conoces Flexbox (Módulo 7). ¿Para qué otra herramienta? Porque resuelven cosas distintas:

```mermaid
flowchart LR
    A["FLEXBOX: una dimension - una fila O una columna"]
    B["GRID: dos dimensiones - filas Y columnas a la vez"]
```

### La metáfora clave 📊

- **Flexbox** es como **alinear cuentas en un collar**: van una tras otra en una línea.
- **Grid** es como un **tablero de ajedrez** o una **hoja de cálculo (Excel)**: tiene filas _y_ columnas, y colocas cosas en celdas exactas.

> **Regla práctica:** ¿necesitas acomodar cosas en **una sola línea** (una barra de menú, una fila de botones)? Usa **Flexbox**. ¿Necesitas una **estructura completa** con filas y columnas (la planta de toda una página)? Usa **Grid**. A menudo se usan juntos: Grid para el esqueleto general, Flexbox dentro de cada zona.

---

## 1. 🎬 `display: grid` — activar la cuadrícula

Como en Flexbox, todo empieza en el **contenedor** (el padre):

```css
.contenedor {
  display: grid;
}
```

Esto convierte la caja en una **cuadrícula**. Pero todavía no le dijimos cuántas columnas o filas queremos. Eso viene ahora.

### La metáfora del tablero 🗂️

`display: grid` es como sacar un tablero cuadriculado vacío sobre la mesa. El tablero está listo; falta dibujar las líneas que definen las casillas. Eso lo hacemos con las dos propiedades siguientes.

---

## 2. 📏 Columnas y filas

Defines la estructura con dos propiedades:

- **`grid-template-columns`** → cuántas **columnas** y de qué ancho.
- **`grid-template-rows`** → cuántas **filas** y de qué alto.

```css
.contenedor {
  display: grid;
  grid-template-columns: 200px 200px 200px;   /* 3 columnas de 200px */
}
```

Esto crea **3 columnas**, cada una de 200px de ancho. Los elementos hijos se van colocando en esas columnas automáticamente, y cuando se llenan, saltan a una nueva fila.

```mermaid
flowchart TD
    subgraph G["grid-template-columns: 200px 200px 200px"]
        A["col 1"]
        B["col 2"]
        C["col 3"]
    end
```

### La metáfora del cartón de huevos 🥚

Defines un cartón con cierto número de huecos por fila. Vas poniendo huevos y, cuando una fila se llena, sigues en la de abajo. Tú decides cuántos huecos (columnas) tiene cada fila.

> **Cuenta los valores:** la cantidad de medidas que escribes = la cantidad de columnas. `grid-template-columns: 100px 100px;` son **dos** columnas; tres valores serían tres columnas. Simple de leer una vez que lo sabes.

---

## 3. 🧮 La unidad `fr` — reparto flexible

Poner medidas fijas (`200px`) es rígido: no se adapta. Aquí entra la estrella de Grid, la unidad **`fr`** (de _fraction_, fracción).

> `fr` reparte el **espacio disponible** en fracciones. No es una medida fija: es "una parte del total".

```css
.contenedor {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;   /* 3 columnas iguales */
}
```

Esto crea 3 columnas que se reparten el ancho **en partes iguales**, y se adaptan solas si la pantalla crece o se encoge.

### Repartos desiguales

```css
grid-template-columns: 1fr 2fr 1fr;
```

Aquí la columna del medio recibe **el doble** que las otras dos. El total se divide en 4 partes (1+2+1): la del medio toma 2, las otras 1 cada una.

```mermaid
flowchart LR
    A["1fr - una parte"]
    B["2fr - dos partes, el doble de ancho"]
    C["1fr - una parte"]
```

### La metáfora del pastel 🍰

`fr` es repartir un pastel. `1fr 1fr 1fr` = tres porciones iguales. `1fr 2fr 1fr` = a uno le das una porción doble. No importa el tamaño total del pastel: las proporciones se mantienen. Si el pastel es más grande, todas las porciones crecen proporcionalmente.

> **Por qué `fr` es genial:** se adapta solo. Con `px` tendrías que recalcular para cada pantalla; con `fr`, las proporciones se mantienen automáticamente. Es responsive por naturaleza. ⭐

> **Atajo útil — `repeat()`:** en vez de escribir `1fr 1fr 1fr 1fr`, puedes escribir `repeat(4, 1fr)`. Significa "repite 1fr cuatro veces". Muy cómodo para muchas columnas.

---

## 4. 🗺️ Áreas — nombrar zonas del layout

Esta es la función más elegante de Grid. En vez de pensar en números de columna, puedes **darle un nombre a cada zona** de tu página y "dibujar" el layout como un mapa.

Se usan dos cosas: `grid-template-areas` (el mapa) y `grid-area` (a qué zona pertenece cada elemento).

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
    "cabecera cabecera"
    "menu     contenido"
    "pie      pie";
}

.cabecera  { grid-area: cabecera; }
.menu      { grid-area: menu; }
.contenido { grid-area: contenido; }
.pie       { grid-area: pie; }
```

¡Mira esas comillas! Estás **literalmente dibujando** la estructura de la página con palabras:

```mermaid
flowchart TD
    A["cabecera (ocupa las 2 columnas)"]
    B["menu"] 
    C["contenido"]
    D["pie (ocupa las 2 columnas)"]
    A --> B
    A --> C
    B --> D
    C --> D
```

### La metáfora del plano arquitectónico 🏠

`grid-template-areas` es como el plano de una casa donde escribes en cada cuarto su función: "cocina", "sala", "baño". Repetir un nombre en celdas contiguas (como `"cabecera cabecera"`) hace que esa zona **se extienda** por varias columnas, como una sala que ocupa todo el ancho.

> **Por qué es maravilloso:** lees el CSS y _ves_ la forma de la página directamente en el código. Y reorganizar el layout es tan fácil como reescribir el mapa de palabras. Es la forma más intuitiva de estructurar páginas que existe en CSS.

---

## 5. 🏗️ Layouts complejos — páginas completas

Ahora juntamos todo para crear la estructura clásica de un sitio web completo: cabecera arriba, menú lateral, contenido principal y pie de página.

```css
.pagina {
  display: grid;
  grid-template-columns: 240px 1fr;       /* menu fijo + contenido flexible */
  grid-template-rows: auto 1fr auto;      /* cabecera, cuerpo, pie */
  grid-template-areas:
    "cabecera cabecera"
    "menu     contenido"
    "pie      pie";
  min-height: 100vh;                       /* ocupa toda la pantalla de alto */
  gap: 16px;
}

.cabecera  { grid-area: cabecera; }
.menu      { grid-area: menu; }
.contenido { grid-area: contenido; }
.pie       { grid-area: pie; }
```

Resultado: una página profesional completa. La cabecera y el pie ocupan todo el ancho; en medio, un menú lateral fijo de 240px y un área de contenido que se adapta al resto. **Esta es, literalmente, la estructura de incontables aplicaciones y sitios reales.** 🎉

```mermaid
flowchart TD
    A["CABECERA - todo el ancho"]
    B["MENU lateral - 240px"]
    C["CONTENIDO - el resto, flexible (1fr)"]
    D["PIE - todo el ancho"]
    A --> B
    A --> C
    B --> D
    C --> D
```

> **Grid + Flexbox juntos:** lo más común en proyectos reales es usar **Grid para el esqueleto** de la página (como este ejemplo) y **Flexbox dentro** de cada zona (por ejemplo, para alinear los elementos del menú o de la cabecera). No compiten: se complementan. 🤝

> **Bonus responsive:** combinando con lo del Módulo 8, en móvil puedes reescribir las áreas para que todo se apile en una columna. Así el mismo Grid sirve para escritorio y celular cambiando solo el "mapa".

---

## 🧗 Filosofía del módulo

1. **Grid es para dos dimensiones.** Cuando pienses "necesito filas Y columnas a la vez" o "voy a estructurar la página entera", piensa en Grid. Para una sola línea, Flexbox.
2. **`fr` antes que `px`.** La fracción se adapta sola y mantiene proporciones. Úsala como primera opción para repartir espacio.
3. **Las áreas son tu superpoder.** Dibujar el layout con nombres hace que el código sea legible y fácil de cambiar. Es de lo más satisfactorio de CSS moderno.
4. **Experimenta en DevTools (F12).** Los navegadores tienen un inspector de Grid que **dibuja las líneas y las áreas** sobre la página. Actívalo y verás tu cuadrícula con tus propios ojos. Es buenísimo para entender. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Grid vs Flexbox|Grid = 2D (filas y columnas); Flexbox = 1D (una línea)|
|`display: grid`|Activa la cuadrícula en el contenedor|
|`grid-template-columns`|Define las columnas (cuántas y de qué ancho)|
|`grid-template-rows`|Define las filas|
|`fr`|Reparte el espacio en fracciones (el pastel)|
|`repeat(3, 1fr)`|Atajo para "1fr 1fr 1fr"|
|`grid-template-areas`|Dibuja el layout con nombres (el plano)|
|`grid-area`|Asigna cada elemento a una zona nombrada|
|`gap`|Espacio entre celdas (igual que en Flexbox)|

---

**Siguiente paso sugerido:** copia el layout de página completa, ábrelo en el navegador y, con **F12**, busca el inspector de Grid (aparece un botoncito "grid" junto al elemento). Actívalo para ver las líneas de la cuadrícula dibujadas. Luego cambia `grid-template-columns` de `240px 1fr` a `1fr 1fr` y mira cómo se reorganiza todo. 🗂️