# 🧩 MÓDULO 8 — Responsive Básico

> Tu página debe verse bien en **todos los tamaños de pantalla**: el celular del bus, la tablet del sofá, el monitor gigante de la oficina. Eso es ser _responsive_. Aquí aprendes a lograrlo. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Que es responsive"] --> B["2. Media queries - reglas segun el tamano"]
    B --> C["3. Mobile First - empezar por el movil"]
    C --> D["4. Unidades relativas: %, vw, vh, rem"]
```

---

## 🤔 Primero: ¿qué es "responsive"?

Una página **responsive** (adaptable) es la que **se acomoda sola** al tamaño de la pantalla donde se ve. No es la misma página encogida: es una que _reorganiza_ sus piezas para verse bien en cada dispositivo.

### La metáfora del agua 💧

El agua toma la forma del recipiente: en un vaso es alta y delgada, en un plato es ancha y baja, pero siempre es la misma agua. Una página responsive hace lo mismo: el mismo contenido se "amolda" a la pantalla que lo contiene.

```mermaid
flowchart LR
    A["Mismo sitio web"] --> B["En movil: una columna, texto grande"]
    A --> C["En tablet: dos columnas"]
    A --> D["En monitor: tres columnas, mas espacio"]
```

> **Por qué importa muchísimo:** hoy la mayoría de la gente navega desde el **celular**. Una página que solo se ve bien en computadora pierde a casi todos sus visitantes. Responsive no es un lujo: es lo normal. 📱

---

## 1. 📐 Media queries — reglas según el tamaño

Una **media query** es una regla CSS que dice: _"aplica estos estilos SOLO cuando la pantalla cumpla cierta condición"_ (por ejemplo, cuando sea más angosta que cierto ancho).

```css
/* Estilos normales (para pantallas grandes) */
.caja {
  width: 50%;
}

/* Cuando la pantalla sea de 600px o menos: */
@media (max-width: 600px) {
  .caja {
    width: 100%;   /* ocupa todo el ancho en movil */
  }
}
```

Desglose de la sintaxis:

```mermaid
flowchart LR
    A["@media (max-width: 600px) { ... }"] --> B["@media = empieza una regla condicional"]
    A --> C["max-width: 600px = SOLO si la pantalla mide 600px o menos"]
    A --> D["{ ... } = los estilos que se aplican en ese caso"]
```

- **`@media`** → anuncia una regla condicional.
- **`max-width: 600px`** → la condición: "máximo 600px de ancho" (es decir, pantallas pequeñas).
- También existe **`min-width`** → "mínimo cierto ancho" (pantallas grandes).

### La metáfora del guardarropa por estación 👕🧥

Tienes ropa para distintos climas. La media query es como decir: _"si hace frío (pantalla pequeña), ponte el abrigo; si hace calor (pantalla grande), la camiseta"_. La página "se cambia de ropa" según las condiciones.

> **Los "breakpoints":** los anchos donde el diseño cambia se llaman _puntos de quiebre_. Valores comunes: ~600px (móvil), ~900px (tablet), ~1200px (escritorio). No son sagrados; cambia donde tu diseño lo necesite.

---

## 2. 📱 Mobile First — empezar por el móvil

**Mobile First** es una _filosofía_: diseñar **primero para el celular** y luego ir agrandando hacia pantallas mayores, en vez de al revés.

```mermaid
flowchart LR
    A["Mobile First: disena el movil primero"] --> B["Luego agranda hacia tablet"]
    B --> C["Luego hacia escritorio"]
```

En la práctica, escribes los estilos base pensando en móvil, y usas `min-width` para _agregar_ cosas en pantallas más grandes:

```css
/* Base: pensado para movil (una columna) */
.galeria {
  display: flex;
  flex-direction: column;
}

/* A partir de 900px: pasa a fila (pantallas grandes) */
@media (min-width: 900px) {
  .galeria {
    flex-direction: row;
  }
}
```

### La metáfora de empacar una maleta 🧳

Si empacas para un viaje ligero primero (lo esencial = móvil) y luego _agregas_ cosas si te sobra espacio (pantalla grande), nunca te falta lo importante. Al revés —empacar todo y quitar— siempre olvidas algo esencial. Por eso se empieza por lo pequeño.

> **Por qué Mobile First gana:** obliga a quedarte con **lo esencial** primero. El móvil tiene poco espacio, así que priorizas lo que importa. Luego solo _sumas_ en pantallas grandes. Resulta en diseños más limpios y rápidos.

---

## 3. 📏 Unidades relativas: el secreto del responsive

Hasta ahora usamos `px` (píxeles), que son **fijos**: `200px` siempre miden 200px, sin importar la pantalla. Eso es rígido. Para ser responsive necesitamos unidades **relativas**, que se adaptan.

### La gran idea: fijo vs relativo

```mermaid
flowchart TD
    A["px = FIJO, siempre igual, no se adapta"]
    B["%, vw, vh, rem = RELATIVOS, se adaptan al contexto"]
```

> **Metáfora general:** `px` es como dar una medida en centímetros exactos. Las unidades relativas son como decir "la mitad de la mesa" o "el alto de la habitación": el valor real cambia según el lugar, y por eso se adapta.

Veamos las cuatro.

---

### 📊 `%` (porcentaje) — relativo al PADRE

Un tamaño en `%` es relativo al **elemento que lo contiene** (su padre).

```css
.hijo {
  width: 50%;   /* la mitad del ancho de su contenedor */
}
```

Si el contenedor mide 400px, el hijo medirá 200px. Si el contenedor crece a 800px, el hijo crece a 400px. **Siempre la mitad, sea cual sea el tamaño.**

> **Metáfora:** "la mitad del plato". Si el plato es grande, tu mitad es grande; si es pequeño, tu mitad es pequeña. Relativo a lo que te contiene. 🍽️

---

### 🖥️ `vw` (viewport width) — relativo al ANCHO de la pantalla

`1vw` = el 1% del **ancho de la ventana** del navegador. `100vw` = todo el ancho de la pantalla.

```css
.banner {
  width: 100vw;   /* exactamente el ancho de la pantalla */
}
```

```mermaid
flowchart LR
    A["100vw = todo el ancho de la pantalla"]
    B["50vw = la mitad del ancho de la pantalla"]
```

> **Diferencia con `%`:** el `%` mira a su **padre**; `vw` mira a la **pantalla entera**, sin importar dónde esté anidado. "viewport" = la ventana visible.

---

### 📐 `vh` (viewport height) — relativo al ALTO de la pantalla

`1vh` = el 1% del **alto de la ventana**. `100vh` = toda la altura de la pantalla.

```css
.portada {
  height: 100vh;   /* ocupa toda la altura visible */
}
```

> **Uso clásico:** una sección de portada con `height: 100vh` llena exactamente la pantalla al cargar, sin importar el dispositivo. Ese efecto de "primera pantalla completa" que ves en muchos sitios modernos se hace así. 🖼️

> **Metáfora de vw/vh:** son como medir en "pantallas". `100vw` = "una pantalla de ancho", `100vh` = "una pantalla de alto". Siempre relativos a la ventana del usuario.

---

### 🔤 `rem` — relativo al tamaño de letra base

`rem` es relativo al **tamaño de fuente raíz** (el de la página, normalmente 16px por defecto).

- `1rem` = el tamaño base (normalmente 16px).
- `2rem` = el doble (32px).
- `1.5rem` = una vez y media (24px).

```css
h1 { font-size: 2rem; }      /* 32px si la base es 16 */
p  { font-size: 1rem; }      /* 16px */
.caja { padding: 1.5rem; }   /* 24px */
```

### La metáfora del termostato central 🌡️

`rem` es como un termostato central de la casa: si subes la temperatura base, **todas** las habitaciones se ajustan a la vez. Si el usuario agranda la letra base (por accesibilidad, por ejemplo), todo lo medido en `rem` crece proporcionalmente. Una sola perilla controla todo.

> **Por qué `rem` es buenísimo:** mantiene la **proporción** y respeta las preferencias del usuario. Si alguien necesita letra más grande para leer, todo tu diseño escala con elegancia. Es la unidad preferida para tamaños de texto y espaciados modernos. ♿

---

### Resumen de unidades

|Unidad|Relativa a...|Metáfora|Mejor para|
|---|---|---|---|
|`px`|Nada (fija)|Centímetros exactos|Detalles que no deben cambiar|
|`%`|Su padre|"La mitad del plato"|Anchos que se adaptan al contenedor|
|`vw`|Ancho de pantalla|"Una pantalla de ancho"|Banners, secciones a todo lo ancho|
|`vh`|Alto de pantalla|"Una pantalla de alto"|Portadas a pantalla completa|
|`rem`|Letra base|"Termostato central"|Textos y espaciados (preferido)|

---

## 🛠️ Todo junto: una galería responsive (Mobile First)

Apliquemos el módulo completo:

```css
/* BASE: pensado para movil */
.galeria {
  display: flex;
  flex-direction: column;   /* una columna en movil */
  gap: 1rem;                /* separacion en rem */
  padding: 1rem;
}

.tarjeta {
  width: 100%;              /* ocupa todo el ancho en movil */
}

/* TABLET en adelante (min-width: 768px) */
@media (min-width: 768px) {
  .galeria {
    flex-direction: row;    /* pasa a fila */
    flex-wrap: wrap;        /* permite que bajen de linea */
  }
  .tarjeta {
    width: 48%;             /* dos por fila aprox. */
  }
}

/* ESCRITORIO (min-width: 1200px) */
@media (min-width: 1200px) {
  .tarjeta {
    width: 31%;             /* tres por fila aprox. */
  }
}
```

Resultado: en el celular las tarjetas se apilan en una columna; en tablet pasan a dos por fila; en monitor grande, tres. **El mismo código se adapta a las tres pantallas.** Eso es responsive de verdad. 🎉

---

## 🧗 Filosofía del módulo

1. **Diseña para el móvil primero.** Empieza por lo esencial en pantalla pequeña y _suma_ en las grandes. Es más limpio y nunca olvidas lo importante.
2. **Relativo > fijo.** Cuanto más uses `%`, `rem`, `vw` y `vh` en vez de `px`, más natural se adaptará tu página. Reserva `px` para detalles que de verdad no deban cambiar.
3. **Prueba estirando la ventana.** El mejor laboratorio: abre tu página y arrastra el borde del navegador para hacerla más angosta y más ancha. Con **F12** incluso puedes simular distintos celulares. Ver cómo se reacomoda lo enseña todo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Responsive|La página se adapta a cada pantalla (como el agua)|
|Media query|Estilos que aplican solo en ciertos tamaños|
|`@media (max-width)`|Aplica en pantallas pequeñas o menores|
|`@media (min-width)`|Aplica de cierto ancho hacia arriba|
|Mobile First|Diseñar primero el móvil y luego agrandar|
|`%`|Relativo al padre (la mitad del plato)|
|`vw`|1% del ancho de la pantalla|
|`vh`|1% del alto de la pantalla|
|`rem`|Relativo a la letra base (termostato central)|

---

**Siguiente paso sugerido:** copia la galería responsive, ábrela en el navegador y arrastra el borde de la ventana de angosto a ancho. Verás las tarjetas pasar de una columna a dos y a tres. Luego abre **F12**, activa el modo dispositivo (el iconito de celular) y prueba cómo se ve en un iPhone o un iPad. 📱