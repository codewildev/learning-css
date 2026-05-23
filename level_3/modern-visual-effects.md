# 🧩 MÓDULO 19 — Efectos Visuales Modernos

> Aquí está la parte que hace decir "¡wow!". Aprenderás a aplicar **filtros tipo Instagram, ese efecto de vidrio esmerilado que está de moda, y mezclas de colores creativas**. Son los efectos que distinguen un sitio correcto de uno _memorable_. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: FILTROS (filter)"] --> B["blur, brightness, contrast, grayscale"]
    C["Parte 2: GLASSMORPHISM"] --> D["backdrop-filter - el efecto vidrio"]
    E["Parte 3: BLEND MODES"] --> F["mix-blend-mode, background-blend-mode"]
```

> **Advertencia de equilibrio (del Nivel 3):** estos efectos son poderosos y tentadores. Pero recuerda: **úsalos con propósito**. Un efecto bien puesto impresiona; diez efectos amontonados marean y, además, pueden hacer lento el sitio. Menos es más. ⚖️

---

# 🎨 PARTE 1 — Filtros con `filter`

La propiedad `filter` aplica **efectos visuales a un elemento**, igual que los filtros de una app de fotos. Se aplican uno o varios a la vez.

```css
.imagen {
  filter: blur(4px);
}
```

### La metáfora de los filtros de Instagram 📸

Ya conoces esto sin saberlo: cuando en una app le pones a una foto "blanco y negro", "más brillo" o "desenfoque", estás aplicando filtros. La propiedad `filter` de CSS es **exactamente eso**, pero para cualquier elemento de tu página. Mismos efectos, mismo concepto.

Veamos los cuatro más usados:

## 1. 🌫️ `blur` — desenfoque

Difumina el elemento, como una foto fuera de foco.

```css
filter: blur(5px);   /* mas px = mas borroso */
```

> **Uso típico:** fondos desenfocados detrás de un texto (para que el texto resalte), o imágenes que se aclaran al pasar el mouse.

## 2. ☀️ `brightness` — brillo

Aclara u oscurece.

```css
filter: brightness(1.2);   /* 20% mas brillante */
filter: brightness(0.5);   /* 50% mas oscuro */
```

- `1` = normal. Más de 1 = más brillante. Menos de 1 = más oscuro.

> **Uso típico:** oscurecer una imagen de fondo para que el texto encima se lea, o iluminar un botón al pasar el mouse.

## 3. 🔲 `contrast` — contraste

Aumenta o reduce la diferencia entre claros y oscuros.

```css
filter: contrast(1.4);   /* mas marcado, mas dramatico */
filter: contrast(0.7);   /* mas plano, mas suave */
```

## 4. ⚫ `grayscale` — escala de grises

Quita el color, dejándolo en blanco y negro.

```css
filter: grayscale(100%);   /* totalmente blanco y negro */
filter: grayscale(0%);     /* color normal */
```

> **Uso clásico:** logos de clientes en gris que recuperan su color al pasar el mouse. Elegante y muy común.

### Combinando filtros

Puedes aplicar varios en una línea, separados por espacios:

```css
.imagen {
  filter: grayscale(100%) brightness(1.1) contrast(1.2);
}
```

```mermaid
flowchart LR
    A["filter:"] --> B["blur = desenfoque"]
    A --> C["brightness = brillo"]
    A --> D["contrast = contraste"]
    A --> E["grayscale = blanco y negro"]
```

### El truco del hover (conecta con Módulos 6 y 13)

```css
.logo {
  filter: grayscale(100%);
  transition: filter 0.3s;
}
.logo:hover {
  filter: grayscale(0%);   /* recupera color suavemente */
}
```

Un logo en gris que cobra color al pasar el mouse, con transición suave. Tres módulos trabajando juntos. ✨

---

# 🪟 PARTE 2 — Glassmorphism con `backdrop-filter`

El **glassmorphism** es ese efecto de **vidrio esmerilado** tan de moda: un panel semitransparente que **desenfoca lo que tiene detrás**, como mirar a través de un cristal escarchado. Lo ves en iOS, Windows, y miles de sitios modernos.

La clave es `backdrop-filter`: aplica un filtro **a lo que está DETRÁS** del elemento, no al elemento en sí.

```css
.panel-vidrio {
  background: rgba(255, 255, 255, 0.2);   /* fondo semitransparente */
  backdrop-filter: blur(10px);            /* desenfoca lo de atras */
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 16px;
}
```

### `filter` vs `backdrop-filter` — la diferencia clave

```mermaid
flowchart TD
    A["filter: desenfoca el ELEMENTO mismo"]
    B["backdrop-filter: desenfoca lo que esta DETRAS del elemento"]
```

### La metáfora del vidrio de baño escarchado 🚿

Imagina la puerta de vidrio esmerilado de una ducha: tú (el panel) eres transparente, pero **lo que se ve a través de ti está borroso**. `backdrop-filter: blur()` hace justo eso: el panel deja entrever el fondo, pero difuminado. Por eso parece vidrio real.

### La receta del glassmorphism

Para que el efecto se vea bien necesitas tres ingredientes juntos:

1. **Fondo semitransparente** (`rgba` con alfa bajo, ~0.1–0.25) — para que se vea algo del fondo.
2. **`backdrop-filter: blur()`** — el desenfoque que crea el efecto vidrio.
3. **Un fondo interesante detrás** (una imagen, un degradado colorido) — sobre un fondo blanco plano el efecto no luce.

> **Por qué impresiona:** el glassmorphism da una sensación de **profundidad y capas**, como si los paneles flotaran sobre el fondo. Es moderno, elegante y, bien usado, hace que una interfaz se vea premium. Solo necesita un fondo bonito detrás para brillar. 💎

> **Nota de performance (Nivel 3):** `backdrop-filter` es un efecto "caro" para el navegador (cuesta procesarlo). Úsalo en pocos elementos clave, no en docenas, o el sitio puede ralentizarse. Lo veremos más en el módulo de performance.

---

# 🌈 PARTE 3 — Blend modes (modos de fusión)

Los **blend modes** controlan **cómo se mezclan los colores** de elementos o capas superpuestas. Es exactamente el concepto de "modos de fusión" de Photoshop, ahora en CSS.

### La metáfora de los acetatos de colores 🎭

Imagina superponer dos láminas transparentes de colores (acetatos) sobre un proyector. Donde se cruzan, los colores se **mezclan** creando uno nuevo. Los blend modes deciden _cómo_ se hace esa mezcla: ¿se multiplican?, ¿se aclaran?, ¿se superponen? Cada modo da un resultado distinto.

Hay dos propiedades, según qué quieras mezclar:

## 1. `mix-blend-mode` — mezcla un elemento con lo que hay detrás

Funde un elemento con **otros elementos** que estén detrás de él.

```css
.titulo {
  mix-blend-mode: multiply;   /* se funde con lo que tiene detras */
}
```

> **Uso típico:** un texto que se mezcla con una imagen de fondo, logos que se integran con su fondo, efectos creativos de superposición.

## 2. `background-blend-mode` — mezcla el fondo de un elemento consigo mismo

Mezcla la **imagen de fondo** de un elemento con su **color de fondo** (o varias imágenes de fondo entre sí).

```css
.banner {
  background-image: url("foto.jpg");
  background-color: purple;
  background-blend-mode: multiply;   /* tine la foto de purpura */
}
```

> **Uso típico:** teñir una foto con un color (efecto "duotono"), muy usado en banners y portadas con estilo.

```mermaid
flowchart TD
    A["mix-blend-mode: mezcla el ELEMENTO con los de detras"]
    B["background-blend-mode: mezcla el FONDO de un elemento consigo mismo"]
```

### Modos comunes

|Modo|Qué hace (en simple)|
|---|---|
|`multiply`|Oscurece (como sombras superpuestas)|
|`screen`|Aclara (como luces superpuestas)|
|`overlay`|Aumenta el contraste (mezcla de ambos)|
|`difference`|Invierte colores donde se cruzan (efecto llamativo)|

> **El más útil para empezar:** `multiply`. Es el que da ese efecto de "teñido" elegante en fotos y el que mejor se comporta para integrar texto con fondos. Si pruebas uno, prueba ese. 🎨

---

## 🛠️ Todo junto: una tarjeta de vidrio sobre un fondo vibrante

Apliquemos varios efectos del módulo:

```css
.fondo {
  background-image: url("paisaje-colorido.jpg");
  background-size: cover;
  padding: 80px;
}

/* Tarjeta de vidrio esmerilado (glassmorphism) */
.tarjeta-vidrio {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 20px;
  padding: 32px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

/* Una imagen interna en gris que cobra color al pasar el mouse */
.tarjeta-vidrio img {
  filter: grayscale(100%);
  transition: filter 0.4s ease;
}
.tarjeta-vidrio img:hover {
  filter: grayscale(0%);
}
```

Resultado: una tarjeta que parece vidrio esmerilado flotando sobre un paisaje colorido, con una imagen interna que pasa de gris a color al pasar el mouse. **Eso es un efecto "wow" de nivel profesional.** 🎉

---

## 🧗 Filosofía del módulo

1. **El efecto sirve al diseño, no al revés.** Un filtro o un vidrio deben **mejorar** la experiencia (resaltar, dar profundidad, integrar), no estar solo "porque se ve cool". Pregúntate siempre: ¿esto ayuda o solo distrae?
2. **Menos es más.** Un efecto protagonista impacta; muchos compitiendo, cansan. Elige uno o dos focos visuales por pantalla.
3. **Vigila la performance.** `backdrop-filter` y los blend modes cuestan recursos. En pocos elementos, geniales; por todos lados, lentos. El equilibrio del Nivel 3.
4. **Experimenta en DevTools (F12).** Cambia los valores de los filtros en vivo y observa: encontrar el `blur` o el `brightness` justo es cuestión de probar. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`filter`|Efectos sobre el elemento (filtros de Instagram)|
|`blur()`|Desenfoque|
|`brightness()`|Brillo (1 = normal)|
|`contrast()`|Contraste|
|`grayscale()`|Blanco y negro|
|`backdrop-filter`|Filtra lo que está DETRÁS (efecto vidrio)|
|Glassmorphism|Vidrio esmerilado: transparencia + blur + fondo bonito|
|`mix-blend-mode`|Mezcla un elemento con los de detrás|
|`background-blend-mode`|Mezcla el fondo de un elemento consigo mismo|
|`multiply`|El blend mode más útil para empezar (tiñe/oscurece)|

---

**Siguiente paso sugerido:** copia la tarjeta de vidrio, ponle de fondo una imagen colorida y, con **F12**, sube y baja el valor del `backdrop-filter: blur()` para ver cómo cambia el efecto vidrio. Luego prueba un `background-blend-mode: multiply` con distintos `background-color` sobre una foto y descubre el efecto duotono. ✨