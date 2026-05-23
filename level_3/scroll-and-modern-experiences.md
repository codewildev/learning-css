# 🧩 MÓDULO 22 — Scroll y Experiencias Modernas

> El scroll (desplazarse por la página) es la acción que más repite cualquier usuario. Aquí aprenderás a **controlarlo y pulirlo**: desplazamiento suave, secciones que se "encajan" solas, y barras de scroll personalizadas. Detalles invisibles que hacen que un sitio se sienta de calidad. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Smooth scroll - desplazamiento suave"] --> B["2. Scroll snapping - secciones que encajan"]
    B --> C["3. Custom scrollbars - barras a tu estilo"]
```

> **Lo mejor:** todo esto se hace con **puro CSS**, sin programación. Antes, efectos así requerían JavaScript; hoy son unas líneas de CSS. ✨

---

## 🤔 Primero: ¿por qué cuidar el scroll?

El scroll es tan común que **pasa desapercibido**... hasta que se siente mal. Un salto brusco al hacer clic en un enlace, una galería que se detiene a la mitad de una imagen, una barra de scroll fea que rompe el diseño. Pulir el scroll es de esos detalles que el usuario no nota conscientemente, pero que hacen que todo se sienta _bien hecho_.

### La metáfora del viaje en coche 🚗

Un mal scroll es como un coche con la suspensión rota: cada bache se siente, los frenazos son bruscos, el viaje incomoda. Un buen scroll es un coche de lujo: arranca y frena suave, se detiene justo donde debe, el viaje es placentero. Tú vas a ser ese buen conductor.

---

## 1. 🌊 Smooth scroll — desplazamiento suave

Por defecto, cuando haces clic en un enlace que lleva a otra parte de la página (como un menú "Ir a contacto"), el navegador **salta de golpe** ahí. Brusco. `scroll-behavior: smooth` hace que se **deslice suavemente** en su lugar.

```css
html {
  scroll-behavior: smooth;
}
```

¡Esa sola línea! Ahora todos los saltos dentro de la página se vuelven deslizamientos suaves y elegantes.

### La metáfora del ascensor vs las escaleras 🛗

Sin smooth scroll, ir a una sección es como **teletransportarse**: parpadeas y ya estás ahí, sin saber cómo. Con smooth scroll, es como un **ascensor con buen motor**: ves el recorrido, entiendes hacia dónde te moviste, y llegas con suavidad. La orientación del usuario mejora muchísimo.

```mermaid
flowchart LR
    A["Clic en 'Ir a contacto'"] --> B["Sin smooth: salto instantaneo, desorienta"]
    A --> C["Con smooth: deslizamiento suave, se entiende el recorrido"]
```

> **Útil sobre todo para:** menús de navegación que llevan a secciones de la misma página, botones de "volver arriba", índices internos. Cualquier salto interno se beneficia.

> **Recuerda la accesibilidad (Módulo 14):** algunas personas se marean con el movimiento. El navegador suele respetar la preferencia de "reducir movimiento" automáticamente con smooth scroll, pero tenlo presente: el movimiento siempre debe poder reducirse. ♿

---

## 2. 🧲 Scroll snapping — secciones que encajan solas

El **scroll snapping** hace que el scroll **se detenga en puntos exactos** en vez de pararse en cualquier lado. Imagina una galería horizontal de imágenes: sin snap, se queda a la mitad de dos fotos; con snap, "encaja" perfectamente en cada foto. O secciones a pantalla completa que se acomodan solas al desplazarte.

Necesita **dos partes**: una orden en el contenedor (el que tiene scroll) y otra en los hijos (los que deben encajar).

### En el contenedor: `scroll-snap-type`

```css
.galeria {
  overflow-x: auto;               /* permite scroll horizontal */
  scroll-snap-type: x mandatory;  /* encaja en el eje X, obligatorio */
}
```

- `x` o `y` = el eje (horizontal o vertical).
- `mandatory` = siempre encaja (obligatorio). `proximity` = encaja solo si estás cerca.

### En los hijos: `scroll-snap-align`

```css
.galeria__item {
  scroll-snap-align: center;   /* cada item se centra al encajar */
}
```

- `center`, `start` o `end` = dónde se alinea cada elemento al encajar.

```mermaid
flowchart TD
    A["Contenedor: scroll-snap-type (define eje y si es obligatorio)"]
    B["Hijos: scroll-snap-align (define donde encaja cada uno)"]
    A --> C["Resultado: el scroll se detiene SIEMPRE en un punto limpio"]
    B --> C
```

### La metáfora de los imanes en la nevera 🧲

Sin snap, una nota se queda donde la sueltes en la nevera, torcida y a medias. Con snap, es como si la nevera tuviera **imanes en posiciones fijas**: sueltes donde sueltes, la nota "salta" y se acomoda en el punto exacto. El scroll snapping pone esos imanes en tu página.

> **Usos típicos:** carruseles y galerías horizontales (cada imagen encaja), presentaciones de secciones a pantalla completa (cada `100vh` encaja al desplazarte), pestañas tipo app móvil. Da esa sensación "app" tan pulida.

> **Consejo (verificado):** usa `mandatory` con cuidado. Si tu contenido es más alto que la pantalla, forzar el encaje puede impedir leer partes. Para contenido largo, `proximity` suele ser más amable. Y prueba en varios navegadores: el comportamiento del snap puede variar un poco entre ellos.

---

## 3. 🎨 Custom scrollbars — barras de scroll a tu estilo

La barra de scroll por defecto es funcional, pero a veces choca con un diseño cuidado (sobre todo en temas oscuros, donde una barra gris clara desentona). CSS permite **personalizarla**.

### La forma moderna y estándar

```css
.contenedor {
  scrollbar-width: thin;            /* delgada (o 'auto', o 'none' para ocultar) */
  scrollbar-color: #888 #f0f0f0;    /* color del 'pulgar' y del 'riel' */
}
```

- `scrollbar-width`: `auto`, `thin`, o `none` (oculta la barra).
- `scrollbar-color`: dos colores — el del **pulgar** (la parte que arrastras) y el del **riel** (el fondo).

### La metáfora del control de volumen 🎚️

Una barra de scroll es como el deslizador de volumen de un equipo: tiene el **riel** (la ranura por donde corre) y el **pulgar** (la perilla que mueves). Personalizarla es como elegir el color de la ranura y de la perilla para que combinen con tu equipo. Pequeño detalle, gran coherencia visual.

```mermaid
flowchart LR
    A["scrollbar-width: que tan delgada"] 
    B["scrollbar-color: color del pulgar y del riel"]
```

> **Ocultar la barra (con cuidado):** `scrollbar-width: none` la oculta por completo, dejando el scroll funcional pero invisible. Útil en carruseles donde la barra estorba. **Pero ojo:** no ocultes la barra en contenido largo, o el usuario no sabrá que puede desplazarse. La barra también _comunica_. ⚠️

> **Nota de compatibilidad:** `scrollbar-width` y `scrollbar-color` son el estándar moderno y funcionan en los navegadores actuales. Existe también una sintaxis más antigua y detallada con `::-webkit-scrollbar` (que permite estilizar cada parte con más detalle en navegadores basados en Chrome/Safari). Para la mayoría de casos, las dos propiedades estándar bastan y son más simples.

---

## 🛠️ Todo junto: un carrusel horizontal con snap

Apliquemos el módulo en un carrusel de imágenes que encaja y se ve pulido:

```css
html {
  scroll-behavior: smooth;          /* suavidad general */
}

.carrusel {
  display: flex;                     /* items en fila (Modulo 7) */
  gap: 1rem;
  overflow-x: auto;                  /* scroll horizontal */
  scroll-snap-type: x mandatory;     /* encaja en cada item */
  scrollbar-width: thin;             /* barra delgada */
  scrollbar-color: #888 transparent; /* discreta */
  padding: 1rem;
}

.carrusel__item {
  flex: 0 0 80%;                     /* cada item ocupa 80% del ancho */
  scroll-snap-align: center;         /* se centra al encajar */
  border-radius: 12px;
}
```

Resultado: un carrusel donde deslizas y cada imagen **encaja centrada** sola, con desplazamiento suave y una barra de scroll discreta que combina con el diseño. Sin una sola línea de JavaScript. **Eso es una experiencia de scroll moderna y pulida.** 🎉

---

## 🧗 Filosofía del módulo

1. **El scroll es experiencia, no solo función.** Pulirlo es de esos detalles invisibles que separan un sitio amateur de uno profesional. El usuario no lo nota, pero lo _siente_.
2. **CSS hace hoy lo que pedía JavaScript.** Smooth scroll, snapping y barras personalizadas son puro CSS. Aprovéchalo antes de complicarte con código.
3. **No ocultes lo que comunica.** Una barra de scroll dice "hay más abajo". Ocultarla en contenido largo confunde. Personalízala, pero no la hagas desaparecer donde haga falta.
4. **Prueba con el mouse y el dedo.** Haz scroll de verdad, en computadora y en móvil. El snapping y el smooth se _sienten_, así que pruébalos como lo haría un usuario real. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`scroll-behavior: smooth`|Desplazamiento suave en saltos internos (el ascensor)|
|Scroll snapping|El scroll se detiene en puntos exactos (los imanes)|
|`scroll-snap-type`|En el contenedor: define eje y si es obligatorio|
|`scroll-snap-align`|En los hijos: dónde encaja cada uno|
|`mandatory` vs `proximity`|Encaje obligatorio vs solo si estás cerca|
|`scrollbar-width`|Grosor de la barra (`thin`, `auto`, `none`)|
|`scrollbar-color`|Color del pulgar y del riel|
|Ocultar barra|`scrollbar-width: none` (con cuidado en contenido largo)|

---

**Siguiente paso sugerido:** copia el carrusel, llénalo de imágenes y deslízalo: siente cómo cada una encaja centrada sola. Cambia `scroll-snap-type` de `mandatory` a `proximity` y nota la diferencia. Luego añade `scroll-behavior: smooth` a una página con un menú de secciones y haz clic en los enlaces para ver el deslizamiento suave. Todo sin JavaScript. 🌊