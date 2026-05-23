# 🧩 MÓDULO 23 — Rendimiento CSS Profesional

> Un sitio bonito que va lento o se siente "trabado" frustra a todos. Aquí aprenderás **por qué** pasa y **cómo evitarlo**: entenderás cómo el navegador dibuja tu página y qué decisiones la hacen volar o arrastrarse. Es lo invisible que distingue el trabajo profesional. Con metáforas y ejemplos, sin miedo, aunque suene técnico. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Como dibuja el navegador (el pipeline)"] --> B["2. Reflows - recalcular posiciones"]
    B --> C["3. Repaints - volver a pintar"]
    C --> D["4. GPU rendering - la via rapida"]
    D --> E["5. contain - aislar para optimizar"]
    E --> F["6. content-visibility - no dibujar lo invisible"]
    F --> G["7. CSS critico - cargar primero lo esencial"]
```

---

## 🤔 Primero: ¿cómo dibuja el navegador tu página?

Para optimizar, primero hay que entender el proceso. Cada vez que el navegador muestra (o actualiza) la página, pasa por una **línea de montaje** de pasos:

```mermaid
flowchart LR
    A["1. Layout: calcular posicion y tamano de cada caja"] --> B["2. Paint: rellenar con colores, texto, sombras"] --> C["3. Composite: juntar las capas en la imagen final"]
```

### La metáfora de la fábrica de muebles 🏭

Imagina montar un mueble en una fábrica:

1. **Layout** = medir y planear dónde va cada pieza (la geometría).
2. **Paint** = pintar y barnizar cada pieza (el aspecto).
3. **Composite** = ensamblar las piezas en el producto final.

> **La clave del rendimiento:** cada paso cuesta tiempo, y **el primero (Layout) es el más caro**. Si haces algo que obliga a rehacer la medición de todo, el navegador trabaja muchísimo. Si solo cambias el ensamblaje final, casi no cuesta nada. Entender esto es entender la performance. 🎯

---

## 2. 📏 Reflows — recalcular posiciones (lo más caro)

Un **reflow** (también llamado "layout") ocurre cuando cambias algo que afecta la **geometría**: el tamaño o la posición de un elemento. El navegador debe **recalcular dónde va todo**, y como las cajas se afectan entre sí, el cambio puede **propagarse** a media página.

Propiedades que causan reflow (las "caras"): `width`, `height`, `margin`, `padding`, `top`, `left`, cambiar fuentes, añadir o quitar elementos.

```css
/* ❌ Animar esto causa reflow en CADA fotograma: muy costoso */
.caja:hover { width: 300px; left: 50px; }
```

### La metáfora de reorganizar una estantería 📚

Imagina una estantería llena. Si metes un libro nuevo en medio, **todos los demás se tienen que correr** para hacerle sitio. Mover una sola pieza obliga a reacomodar muchas. Eso es un reflow: caro porque su efecto se propaga.

> **Por qué importa:** un reflow en cada fotograma de una animación (60 veces por segundo) ahoga al navegador y produce ese "tirón" o stuttering. **Regla de oro:** evita animar propiedades de geometría (`width`, `top`, `margin`...).

---

## 3. 🎨 Repaints — volver a pintar (menos caro)

Un **repaint** ocurre cuando cambias algo **visual que NO afecta la geometría**: un color, un fondo, una sombra. El navegador no recalcula posiciones (no hay reflow), solo **vuelve a pintar** los píxeles afectados.

Propiedades que causan repaint sin reflow: `color`, `background-color`, `box-shadow`, `visibility`.

```css
/* Menos costoso: solo repinta, no reorganiza */
.caja:hover { background-color: blue; }
```

### La metáfora de repintar una pared 🖌️

Repintar es como cambiar el color de una pared: no mueves los muebles ni rehaces la habitación, solo pasas el rodillo. Cuesta, pero **mucho menos** que reorganizar todo el cuarto (reflow).

```mermaid
flowchart TD
    A["Reflow: recalcular geometria + repintar - CARO (la estanteria)"]
    B["Repaint: solo repintar - menos caro (la pared)"]
    C["Regla: un reflow SIEMPRE causa repaint; un repaint NO causa reflow"]
```

> **La jerarquía de costo:** reflow (carísimo) > repaint (caro) > composite (barato). Cuanto más abajo en la línea de montaje puedas quedarte, más rápido va todo.

---

## 4. ⚡ GPU rendering — la vía rápida

Aquí está el truco profesional. El paso **Composite** (ensamblar capas) puede hacerlo la **GPU** (el procesador gráfico, súper rápido para esto), **saltándose** los pasos caros de layout y paint. A esto se le llama estar "en la vía rápida".

¿Qué propiedades viajan por esta vía rápida? Principalmente **dos**: `transform` y `opacity`.

```css
/* ✅ Animar esto va por la GPU: fluido y barato */
.caja:hover { transform: scale(1.1); opacity: 0.8; }
```

### La metáfora del carril rápido de la autopista 🛣️

Las propiedades normales (width, top...) van por la **vía con semáforos** (layout y paint en cada cambio: lento). `transform` y `opacity` tienen un **carril exclusivo sin semáforos** directo a la GPU: vuelan sin detenerse en los pasos caros. Por eso las animaciones hechas con `transform` se sienten suaves como mantequilla.

```mermaid
flowchart LR
    A["Animar width/top/margin: via lenta (reflow + repaint cada frame)"]
    B["Animar transform/opacity: carril rapido a la GPU (composite)"]
```

> **La regla más importante de todo el módulo:** para animar movimiento, usa **`transform`** (en vez de `top`/`left`/`margin`); para desvanecer, usa **`opacity`**. Recuerda el Módulo 13: ya animábamos con `transform`, ¡y ahora sabes _por qué_ es lo correcto! Es la diferencia entre una animación fluida y una con tirones. 🏆

> **Bonus — `will-change`:** puedes avisar al navegador "esto va a animarse, prepárate" con `will-change: transform`. Úsalo con moderación: en exceso consume memoria. Es una herramienta de precisión, no para rociar por todos lados.

---

## 5. 📦 `contain` — aislar para optimizar

`contain` le dice al navegador: _"los cambios dentro de este elemento **no afectan** al resto de la página"_. Así, cuando algo cambia ahí dentro, el navegador solo recalcula **esa caja**, no toda la página. Limita la propagación del reflow.

```css
.tarjeta {
  contain: layout;   /* su layout interno no afecta afuera */
}
```

### La metáfora de las habitaciones con puertas 🚪

Sin `contain`, la casa es un espacio abierto: mover algo en una esquina puede desordenar todo. `contain` pone **paredes y puertas**: lo que pasa en una habitación se queda ahí. El navegador sabe que no tiene que revisar el resto de la casa cada vez que cambias algo en un cuarto. Mucho más eficiente.

> **Cuándo ayuda:** en páginas con **muchos componentes independientes** (una lista larga de tarjetas, un feed). Aislar cada uno evita que un cambio en uno obligue a recalcular todos. En proyectos grandes, marca una diferencia real. 🏗️

---

## 6. 👻 `content-visibility` — no dibujar lo invisible

Esta es una de las optimizaciones más potentes y modernas. `content-visibility: auto` le dice al navegador: _"no te molestes en dibujar este elemento hasta que esté a punto de aparecer en pantalla"_. Lo que está muy abajo, fuera de la vista, **no se renderiza** hasta que te acercas a él.

```css
.seccion {
  content-visibility: auto;
}
```

### La metáfora del bufé que se sirve por turnos 🍽️

Imagina un bufé enorme. En vez de cocinar **todos** los platos a la vez (agotador y lento), el chef cocina solo lo que los comensales están por comer, y prepara el resto **conforme se acercan a esa zona**. `content-visibility` hace eso: el navegador solo "cocina" (renderiza) lo que estás a punto de ver, ahorrando un trabajo enorme en páginas largas.

```mermaid
flowchart TD
    A["Pagina muy larga"] --> B["Sin content-visibility: dibuja TODO de golpe (lento al cargar)"]
    A --> C["Con content-visibility: dibuja solo lo visible, el resto al acercarte (rapido)"]
```

> **El impacto:** en páginas largas (artículos, listas infinitas, documentación), la carga inicial puede acelerarse **drásticamente**. Es de las mejoras más fáciles y efectivas que existen hoy. (Verificado: bien soportada en los navegadores modernos de 2026.)

> **Tip práctico:** combínala con `contain-intrinsic-size` para reservar un alto aproximado a lo no dibujado, y así la barra de scroll no "salta" raro. Es el complemento natural.

---

## 7. 🎯 CSS crítico — cargar primero lo esencial

El **CSS crítico** es una estrategia: cargar **primero** los estilos de lo que el usuario ve **al instante** (la parte superior de la página, "above the fold"), y dejar el resto del CSS para después. Así la página se ve lista **antes**, aunque el resto siga cargando.

### La metáfora del escenario de teatro 🎭

Cuando se abre el telón, el público solo ve el frente del escenario. No hace falta tener listo cada detalle del fondo o de los actos siguientes: solo lo de la primera escena. El CSS crítico es montar **primero la primera escena** (lo que se ve al abrir) para que la función empiece ya, y preparar el resto entre bambalinas mientras tanto.

```mermaid
flowchart LR
    A["Carga la pagina"] --> B["CSS critico: estilos de lo visible al instante"] --> C["La pagina se VE lista rapido"]
    C --> D["Despues: el resto del CSS carga sin que el usuario espere"]
```

> **Por qué importa:** la **primera impresión de velocidad** es clave. Un usuario que ve contenido con estilo en menos de un segundo siente el sitio rápido, aunque por detrás siga cargando. Es percepción de velocidad, y vale oro. ⚡

> **Nota:** implementar CSS crítico suele apoyarse en herramientas de construcción (build tools) que lo extraen automáticamente. Como concepto, lo importante es entender la estrategia: **prioriza lo visible**.

---

## 🛠️ Todo junto: principios de un CSS rápido

No hay un único "ejemplo de código", sino **decisiones** que se aplican en todo el proyecto:

```css
/* ✅ Animaciones por la GPU (transform/opacity), no geometria */
.boton {
  transition: transform 0.2s, opacity 0.2s;
}
.boton:hover {
  transform: translateY(-2px);   /* NO usar top: -2px */
}

/* ✅ Aislar componentes repetidos para limitar reflows */
.tarjeta-feed {
  contain: layout style;
}

/* ✅ No renderizar secciones largas fuera de pantalla */
.seccion-larga {
  content-visibility: auto;
  contain-intrinsic-size: 0 500px;   /* alto estimado */
}
```

Resultado: animaciones fluidas (GPU), componentes que no se estorban (contain), y páginas largas que cargan rápido (content-visibility). **Eso es CSS que no solo se ve bien: se siente rápido.** 🎉

---

## 🧗 Filosofía del módulo

1. **Entiende la línea de montaje.** Layout (caro) → Paint (medio) → Composite (barato). Cada decisión de animación debería buscar quedarse lo más abajo posible.
2. **`transform` y `opacity` son tus campeones.** Para mover y desvanecer, son la vía rápida a la GPU. Es la regla de oro de las animaciones fluidas.
3. **No hagas trabajar al navegador de más.** `contain` aísla, `content-visibility` evita dibujar lo invisible, el CSS crítico prioriza. Todo se reduce a: _no calcules lo que no hace falta ahora_.
4. **Mide, no adivines.** DevTools (F12) tiene una pestaña de **Performance** que graba y te muestra los reflows (barras de layout) y repaints. Si algo va lento, ahí ves la causa real. Medir es de profesionales. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Reflow (layout)|Recalcular geometría: lo más caro (la estantería)|
|Repaint|Volver a pintar sin mover nada: menos caro (la pared)|
|Composite|Ensamblar capas: barato, lo hace la GPU|
|GPU rendering|`transform` y `opacity` van por la vía rápida|
|Regla de oro|Anima con `transform`/`opacity`, no con `width`/`top`|
|`contain`|Aísla un elemento para limitar reflows (las puertas)|
|`content-visibility: auto`|No dibuja lo que está fuera de pantalla (el bufé)|
|CSS crítico|Cargar primero los estilos de lo visible (el telón)|

---

**Siguiente paso sugerido:** abre una página tuya, presiona **F12** y ve a la pestaña **Performance**. Graba mientras haces scroll o pasas el mouse por animaciones. Verás barras moradas (layout/reflow) y verdes (paint). Si una animación genera muchas barras, cámbiala a `transform` y vuelve a grabar: verás cómo desaparecen. Acabas de medir y optimizar como un profesional. ⚡