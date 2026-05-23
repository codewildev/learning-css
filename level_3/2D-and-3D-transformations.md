# 🧩 MÓDULO 20 — Transformaciones 2D y 3D

> En el Módulo 13 conociste `transform` para mover, girar y escalar en plano. Ahora vamos más allá: **inclinar elementos** y, sobre todo, darles **profundidad 3D real**, como si salieran de la pantalla hacia ti. Es de lo más impresionante de CSS. Con metáforas y dibujos, sin miedo, aunque el 3D suene intimidante. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: 2D - en el plano de la pantalla"] --> B["translate, rotate, skew"]
    C["Parte 2: 3D - con profundidad"] --> D["perspective, rotateX, rotateY, translateZ"]
```

> **Repaso rápido:** todo esto usa la propiedad `transform` (Módulo 13). La diferencia es que ahora añadimos la inclinación (`skew`) y una **tercera dimensión**: la profundidad.

---

# 📄 PARTE 1 — Transformaciones 2D

"2D" significa **dos dimensiones**: ancho y alto, el plano plano de la pantalla. Como mover una ficha sobre una mesa.

## 1. ↗️ `translate` — mover (repaso)

Ya lo viste: desplaza el elemento horizontal o verticalmente.

```css
transform: translate(30px, 10px);   /* 30px derecha, 10px abajo */
```

La ficha se desliza sobre la mesa. (Revisa el Módulo 13 si necesitas refrescarlo.)

## 2. 🌀 `rotate` — girar (repaso)

También conocido: gira el elemento en grados.

```css
transform: rotate(15deg);   /* gira 15 grados */
```

Como girar la ficha sin levantarla de la mesa.

## 3. 📐 `skew` — inclinar (¡nuevo!)

`skew` **inclina** o "sesga" el elemento, deformándolo en diagonal. Es como empujar la parte de arriba hacia un lado mientras la de abajo se queda.

```css
transform: skewX(15deg);   /* inclina en horizontal */
transform: skewY(10deg);   /* inclina en vertical */
```

### La metáfora de la caja de cartón aplastada 📦

Imagina un cuadrado de goma y empujas su lado superior hacia la derecha: deja de ser un cuadrado y se vuelve un romboide (como esos logos "en cursiva" o las formas inclinadas de banners deportivos). Eso es `skew`: tuerce el elemento manteniéndolo plano.

```mermaid
flowchart LR
    A["translate: deslizar la ficha"]
    B["rotate: girar la ficha"]
    C["skew: inclinar/sesgar la ficha"]
```

> **Uso típico:** formas dinámicas y modernas (secciones con bordes diagonales, etiquetas inclinadas, banners con "movimiento"). Un `skew` sutil da sensación de energía y dinamismo.

---

# 🎲 PARTE 2 — Transformaciones 3D

Aquí está la magia. "3D" añade una **tercera dimensión: la profundidad** (el eje Z, ¿recuerdas el `z-index` del Módulo 4?). Los elementos pueden inclinarse hacia atrás, acercarse hacia ti, girar como una puerta... salir del plano plano.

## 🔑 La pieza fundamental: `perspective`

Antes de girar nada en 3D, necesitas **perspectiva**, o el 3D no se "ve" como 3D. `perspective` define **qué tan cerca está el observador** (tú) del objeto. Sin ella, un giro 3D se ve plano y raro; con ella, se ve con profundidad real.

```css
.escena {
  perspective: 800px;   /* define la profundidad de la escena */
}
```

### La metáfora de las vías del tren 🚂

¿Sabes cómo las vías del tren parecen juntarse a lo lejos, aunque sean paralelas? Eso es la perspectiva: los objetos lejanos se ven más pequeños y "se van" hacia un punto. `perspective` le dice al navegador "simula esa profundidad". Un número **pequeño** (ej. `300px`) = efecto muy dramático y exagerado (estás muy cerca); un número **grande** (ej. `1500px`) = efecto sutil (estás lejos).

```mermaid
flowchart TD
    A["Sin perspective: el giro 3D se ve plano y antinatural"]
    B["Con perspective: el giro 3D se ve con profundidad real"]
```

> **Dónde ponerla:** la `perspective` va en el **contenedor padre** (la "escena"), y los giros 3D van en los **hijos**. El padre crea el espacio 3D; los hijos se mueven dentro de él. Como un escenario (padre) donde actúan los objetos (hijos).

## 4. 🔄 `rotateX` — girar sobre el eje horizontal

Gira el elemento como si lo inclinaras **hacia adelante o hacia atrás**, sobre un eje horizontal que lo atraviesa.

```css
transform: rotateX(45deg);
```

### La metáfora de la tapa del portátil 💻

`rotateX` es como abrir y cerrar la tapa de una laptop: el borde superior se inclina hacia atrás (alejándose) mientras el inferior se queda. El elemento se "acuesta" hacia atrás.

## 5. 🚪 `rotateY` — girar sobre el eje vertical

Gira el elemento como una **puerta** sobre sus bisagras verticales.

```css
transform: rotateY(45deg);
```

### La metáfora de la puerta 🚪

`rotateY` es abrir una puerta: un lado se acerca a ti y el otro se aleja, girando sobre el eje vertical. Es la base del clásico efecto "voltear tarjeta" (card flip) para mostrar el reverso.

## 6. 🎯 `translateZ` — acercar o alejar

Mueve el elemento **hacia ti o lejos de ti** en profundidad (el eje Z).

```css
transform: translateZ(50px);    /* se acerca, parece mas grande */
transform: translateZ(-50px);   /* se aleja, parece mas pequeño */
```

### La metáfora del ascensor de profundidad 🛗

Si `translateX` mueve a los lados y `translateY` arriba/abajo, `translateZ` mueve en la dirección que entra y sale de la pantalla: hacia tu cara o hacia el fondo. (Solo funciona de verdad si hay `perspective` en el padre.)

```mermaid
flowchart TD
    A["rotateX: inclinar adelante/atras (tapa de laptop)"]
    B["rotateY: girar como puerta (card flip)"]
    C["translateZ: acercar/alejar (eje de profundidad)"]
```

---

## 🃏 El ejemplo estrella: voltear una tarjeta (card flip)

El efecto 3D más famoso y útil: una tarjeta que se voltea para mostrar su reverso. Junta casi todo el módulo:

```css
.escena {
  perspective: 1000px;          /* la escena 3D */
}

.tarjeta {
  position: relative;
  transition: transform 0.6s;   /* giro suave (Modulo 13) */
  transform-style: preserve-3d; /* mantiene el 3D en los hijos */
}

.escena:hover .tarjeta {
  transform: rotateY(180deg);   /* al pasar el mouse, se voltea */
}

.cara, .reverso {
  position: absolute;
  backface-visibility: hidden;  /* oculta la cara de atras */
}

.reverso {
  transform: rotateY(180deg);   /* el reverso empieza volteado */
}
```

Resultado: al pasar el mouse, la tarjeta gira sobre su eje vertical (como una carta que volteas) y muestra su reverso. Dos propiedades nuevas aparecen aquí: `transform-style: preserve-3d` (mantiene la profundidad en los elementos hijos) y `backface-visibility: hidden` (oculta la parte trasera para que no se vea al revés). **Ese es el efecto 3D más usado de la web.** 🎉

---

## 🧗 Filosofía del módulo

1. **`perspective` primero, siempre.** Sin ella, el 3D no parece 3D. Es el ingrediente que muchos olvidan y luego no entienden por qué su efecto se ve plano.
2. **Padre = escena, hijos = actores.** La perspectiva va en el contenedor; las rotaciones, en los elementos de dentro. Recuerda esta división.
3. **3D con elegancia, no por exhibir.** Un card flip o un sutil `rotateX` al pasar el mouse impresionan. Una página entera girando en 3D marea. Igual que en el Módulo 19: el efecto sirve al diseño.
4. **Experimenta en DevTools (F12).** Cambia los grados y la `perspective` en vivo: ver cómo un `300px` exagera y un `1500px` suaviza enseña la perspectiva mejor que mil palabras. 🔍

> **Bonus de accesibilidad (Módulo 14):** las transformaciones 3D pueden marear a personas sensibles al movimiento. Respeta `prefers-reduced-motion` para reducirlas o quitarlas cuando se pida. El cuidado profesional no se olvida ni en los efectos más vistosos. ♿

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`translate`|Mover en el plano (2D)|
|`rotate`|Girar en el plano (2D)|
|`skew`|Inclinar / sesgar el elemento (2D)|
|`perspective`|Define la profundidad de la escena (¡imprescindible para 3D!)|
|`rotateX`|Inclinar adelante/atrás (tapa de laptop)|
|`rotateY`|Girar como una puerta (card flip)|
|`translateZ`|Acercar/alejar en profundidad|
|`transform-style: preserve-3d`|Mantiene el 3D en los elementos hijos|
|`backface-visibility: hidden`|Oculta la cara trasera de un elemento|

---

**Siguiente paso sugerido:** copia el efecto card flip, ábrelo en el navegador y pásale el mouse para ver la tarjeta voltear. Luego, con **F12**, cambia la `perspective` de `1000px` a `300px` y nota cómo el giro se vuelve mucho más dramático. Después prueba un `skew(-10deg)` en una etiqueta y descubre el look dinámico que da. 🎲