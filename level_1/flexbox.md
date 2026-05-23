# 🧩 MÓDULO 7 — Flexbox

> Llegamos a una de las herramientas **más poderosas y queridas** de CSS. Flexbox sirve para **acomodar elementos** fácilmente: alinearlos, centrarlos, repartirlos. Lo que antes era un dolor de cabeza, ahora son tres líneas. Con metáforas y dibujos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. display: flex - activar el modo"] --> B["2. Direccion de ejes - la idea clave"]
    B --> C["3. justify-content - reparto en el eje principal"]
    C --> D["4. align-items - alineacion en el eje cruzado"]
    D --> E["5. gap - espacio entre elementos"]
```

---

## 🤔 Primero: ¿qué problema resuelve Flexbox?

Antes de Flexbox, **centrar una caja o poner cosas en fila** era sorprendentemente difícil en CSS (¡existían chistes sobre lo doloroso que era centrar algo!). Flexbox llegó a arreglarlo.

> **Flexbox** es un sistema para **acomodar elementos dentro de un contenedor**: en fila o columna, centrados, separados, alineados... con muy poco código.

### La metáfora de la bandeja del mesero 🍽️

Imagina un mesero con una bandeja (el **contenedor**) llevando vasos (los **elementos**). El mesero puede acomodar los vasos: todos a la izquierda, repartidos por igual, centrados, pegados al borde... Flexbox te da ese control sobre cómo se distribuyen las cosas en la bandeja.

```mermaid
flowchart LR
    subgraph Bandeja["Contenedor flex - la bandeja"]
        direction LR
        A["vaso"] --- B["vaso"] --- C["vaso"]
    end
```

---

## 1. 🎬 `display: flex` — activar el modo flex

Todo empieza activando Flexbox en el **contenedor** (la caja que envuelve a los elementos que quieres acomodar).

```css
.contenedor {
  display: flex;
}
```

En cuanto pones esto, ocurre algo mágico: **los elementos de adentro se ponen en fila**, uno al lado del otro, automáticamente.

```mermaid
flowchart TD
    A["Sin flex: los hijos se apilan uno debajo de otro"]
    B["Con display: flex: los hijos se ponen en fila, lado a lado"]
```

> **Concepto fundamental — padre e hijos:**
> 
> - El **contenedor** (padre) es quien lleva `display: flex`.
> - Los **elementos hijos** (lo que está dentro) se acomodan según tus órdenes.
> 
> Tú le das las órdenes al **padre**, y él organiza a los **hijos**. Como el mesero (padre) que decide cómo van los vasos (hijos) en la bandeja.

---

## 2. 🧭 Dirección de ejes — LA idea clave de Flexbox

Esto es lo más importante del módulo. Si lo entiendes, Flexbox entero tiene sentido. Si no, todo se siente confuso. Vamos despacio.

Flexbox trabaja con **dos ejes** (dos direcciones):

- **Eje principal (main axis):** la dirección en la que se alinean los elementos. Por defecto es **horizontal** (→).
- **Eje cruzado (cross axis):** el eje perpendicular al principal. Por defecto es **vertical** (↕).

```mermaid
flowchart TD
    A["Eje principal (horizontal por defecto) - hacia donde fluyen los elementos"]
    B["Eje cruzado (vertical por defecto) - perpendicular al principal"]
```

### La metáfora de la cinta transportadora 🏭

Imagina una cinta transportadora de fábrica. Las cajas avanzan a lo largo de la cinta: esa dirección de avance es el **eje principal**. El ancho de la cinta (de borde a borde) es el **eje cruzado**.

### El giro importante: `flex-direction`

Por defecto los elementos van en **fila** (`row`, horizontal). Pero puedes girar todo a **columna**:

```css
.contenedor {
  display: flex;
  flex-direction: column;   /* ahora van en vertical */
}
```

**Cuando cambias a `column`, los ejes también giran:** el eje principal pasa a ser vertical y el cruzado horizontal.

```mermaid
flowchart LR
    A["flex-direction: row (defecto) - eje principal HORIZONTAL"]
    B["flex-direction: column - eje principal VERTICAL"]
```

> **Por qué esto importa tanto:** las dos propiedades que veremos (`justify-content` y `align-items`) trabajan **según los ejes**. Si no sabes hacia dónde apunta cada eje, no sabrás cuál propiedad usar. Guarda esto: **justify = eje principal, align = eje cruzado**. Lo repetiremos. ⭐

---

## 3. ↔️ `justify-content` — repartir en el eje PRINCIPAL

Controla cómo se distribuyen los elementos **a lo largo del eje principal** (horizontal por defecto).

```css
.contenedor {
  display: flex;
  justify-content: center;
}
```

Valores más usados:

|Valor|Qué hace|Metáfora|
|---|---|---|
|`flex-start`|Todos al inicio (izquierda)|Pegados a la pared izquierda|
|`center`|Todos al centro|En el medio de la sala|
|`flex-end`|Todos al final (derecha)|Pegados a la pared derecha|
|`space-between`|Repartidos, pegados a los extremos|Personas separadas al máximo|
|`space-around`|Repartidos con espacio alrededor|Cada uno con su burbuja de aire|

```mermaid
flowchart TD
    A["flex-start: [x x x . . . . . .]"]
    B["center:      [. . . x x x . . .]"]
    C["flex-end:    [. . . . . . x x x]"]
    D["space-between: [x . . . x . . . x]"]
```

### La metáfora del estacionamiento 🅿️

Imagina autos en una calle horizontal. `justify-content` decide dónde se estacionan a lo largo de la calle: todos al principio, al final, en el centro, o repartidos equitativamente.

> **`space-between` es muy útil:** empuja el primer elemento a la izquierda y el último a la derecha, repartiendo el resto en medio. Perfecto para barras de navegación (logo a la izquierda, menú a la derecha).

---

## 4. ↕️ `align-items` — alinear en el eje CRUZADO

Controla cómo se alinean los elementos **en el eje cruzado** (vertical por defecto).

```css
.contenedor {
  display: flex;
  align-items: center;
}
```

Valores más usados:

|Valor|Qué hace|
|---|---|
|`flex-start`|Alineados arriba|
|`center`|Centrados verticalmente|
|`flex-end`|Alineados abajo|
|`stretch`|Estirados para llenar la altura (por defecto)|

```mermaid
flowchart LR
    A["align-items: flex-start - pegados arriba"]
    B["align-items: center - centrados en vertical"]
    C["align-items: flex-end - pegados abajo"]
```

### La metáfora de las personas en un ascensor 🛗

Si `justify-content` decide _cuánto se separan de lado a lado_, `align-items` decide _a qué altura están_: ¿de pie tocando el techo (arriba), flotando en medio (centro), o sentados en el suelo (abajo)?

> **La distinción clave (otra vez):**
> 
> - **`justify-content`** → eje **principal** (horizontal por defecto) → reparto **de lado a lado**.
> - **`align-items`** → eje **cruzado** (vertical por defecto) → alineación **arriba/abajo**.

---

## 🏆 El truco más buscado: centrar PERFECTAMENTE

Esto es lo que casi todo el mundo busca cuando aprende CSS: **centrar algo justo en el medio**, horizontal y vertical. Con Flexbox son tres líneas:

```css
.contenedor {
  display: flex;
  justify-content: center;   /* centro horizontal */
  align-items: center;       /* centro vertical */
}
```

```mermaid
flowchart TD
    subgraph C["Contenedor flex"]
        X["Elemento centrado perfectamente"]
    end
```

> **Guárdalo como oro.** Estas tres líneas centran cualquier cosa en el medio exacto de su contenedor. Es, sin exagerar, uno de los fragmentos de CSS más usados del mundo. 🥇

---

## 5. 📏 `gap` — espacio entre elementos

Crea **espacio uniforme entre los elementos** de un contenedor flex. Limpio y sin complicaciones.

```css
.contenedor {
  display: flex;
  gap: 16px;   /* 16px de separacion entre cada elemento */
}
```

### La metáfora de las sillas en una fila 🪑

`gap` es como decidir cuánto espacio dejas entre silla y silla. Un solo número y todas quedan separadas por igual, sin tener que calcular márgenes uno por uno.

> **Por qué es genial:** antes había que poner `margin` a cada elemento y hacer malabares para que el primero o el último no quedaran descuadrados. `gap` resuelve todo con una línea: solo separa _entre_ elementos, no en los bordes. Mucho más limpio. ✨

```mermaid
flowchart LR
    A["elemento"] --- G1["gap"] --- B["elemento"] --- G2["gap"] --- C["elemento"]
```

---

## 🛠️ Todo junto: una barra de navegación

Apliquemos el módulo completo en algo real, una barra de navegación (logo a un lado, enlaces al otro):

```css
.navbar {
  display: flex;                    /* activa flex */
  justify-content: space-between;   /* logo a la izq, menu a la der */
  align-items: center;              /* todo alineado a la misma altura */
  padding: 16px 32px;
}

.menu {
  display: flex;     /* los enlaces tambien en fila */
  gap: 24px;         /* separados de forma uniforme */
}
```

Resultado: una barra donde el logo queda pegado a la izquierda, los enlaces agrupados a la derecha y separados entre sí, y todo verticalmente centrado. **Esa es la estructura de casi cualquier barra de navegación en internet.** 🎉

---

## 🧗 Filosofía del módulo

1. **Todo gira en torno a los ejes.** Si recuerdas que `justify-content` actúa en el eje principal y `align-items` en el cruzado, dominas Flexbox. Repítelo hasta que sea automático.
2. **El padre manda.** `display: flex` va en el contenedor, no en los hijos. Tú ordenas al padre y él acomoda a los hijos.
3. **Experimenta sin miedo en DevTools (F12).** Cambia `justify-content` y `align-items` en vivo y mira cómo saltan los elementos. Flexbox se entiende _viéndolo_ moverse, no memorizándolo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`display: flex`|Activa flex en el contenedor (padre)|
|Eje principal|Por defecto horizontal (donde fluyen)|
|Eje cruzado|Perpendicular (vertical por defecto)|
|`flex-direction: row`|Elementos en fila (defecto)|
|`flex-direction: column`|Elementos en columna (giran los ejes)|
|`justify-content`|Reparto en el eje **principal** (lado a lado)|
|`align-items`|Alineación en el eje **cruzado** (arriba/abajo)|
|Centrar todo|`justify-content: center` + `align-items: center`|
|`gap`|Espacio uniforme entre elementos|

---

**Siguiente paso sugerido:** copia la barra de navegación, ábrela en el navegador y, con **F12**, cambia `justify-content` entre `space-between`, `center` y `flex-start`. Verás los elementos reordenarse al instante. Luego prueba `flex-direction: column` y observa cómo justify y align intercambian sus direcciones: ahí entenderás de verdad los ejes. 🧭