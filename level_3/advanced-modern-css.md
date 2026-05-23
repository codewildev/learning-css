# 🧩 MÓDULO 18 — CSS Moderno Avanzado

> Bienvenido a lo más nuevo del lenguaje. Aquí verás técnicas que hace pocos años eran imposibles o requerían trucos complicados, y que hoy resuelves con elegancia. Son las herramientas que usan los profesionales en 2026. Con metáforas y ejemplos, sin miedo, aunque suenen avanzadas. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: NUEVOS SELECTORES"] --> B[":is() y :where() - agrupar selectores"]
    A --> C[":has() - el selector padre, antes imposible"]
    D["Parte 2: NUEVAS APIs"] --> E["@layer - ordenar la cascada"]
    D --> F["@scope - limitar el alcance"]
    D --> G["Nesting nativo - anidar reglas"]
```

> **Nota tranquilizadora:** todo lo de este módulo ya funciona en los navegadores modernos (Chrome, Firefox, Safari, Edge) a fecha de 2026. No es "del futuro": es el presente. Puedes usarlo. ✅

---

# 🎯 PARTE 1 — Nuevos selectores

## 1. 🎁 `:is()` y `:where()` — agrupar selectores

¿Recuerdas cuando para estilizar varios títulos había que escribir esto?

```css
header h1, header h2, header h3 {
  color: navy;
}
```

Repetitivo. `:is()` permite **agrupar** y escribirlo más corto:

```css
header :is(h1, h2, h3) {
  color: navy;
}
```

Significa: "cualquier `h1`, `h2` **o** `h3` dentro de header". Más limpio y fácil de mantener.

### La metáfora de la lista de invitados 📋

`:is(h1, h2, h3)` es como decir _"si eres cualquiera de esta lista, pasa"_. En vez de nombrar a cada invitado en una frase aparte, das una sola lista y todos los que están en ella aplican.

### ¿Y `:where()`? El gemelo sin peso

`:where()` hace **exactamente lo mismo** que `:is()`, con una diferencia crucial: **no añade especificidad** (peso, del Módulo 16). Su peso es **cero**.

```mermaid
flowchart LR
    A[":is(...) - agrupa Y aporta peso del selector mas fuerte"]
    B[":where(...) - agrupa pero con peso CERO, facil de sobrescribir"]
```

> **¿Cuándo usar cada uno?** Usa `:where()` cuando quieras estilos **base, fáciles de sobrescribir** después (ideal para resets y librerías). Usa `:is()` cuando quieras que el peso cuente normalmente. Esa diferencia de especificidad es justo el problema que aprendiste a debuggear en el Módulo 16: `:where()` te da control total sobre él.

---

## 2. 🪄 `:has()` — el "selector padre" que era imposible

Este es **el más revolucionario**. Durante 20 años, CSS solo podía mirar "hacia abajo" (estilar hijos según el padre), nunca "hacia arriba". `:has()` lo cambió todo: permite estilizar un elemento **según lo que contiene**.

```css
.tarjeta:has(img) {
  padding: 0;   /* estilo distinto SOLO si la tarjeta tiene una imagen */
}
```

Se lee: _"una `.tarjeta` **que tenga** una `img` dentro"_. ¡El padre reacciona a su hijo!

### La metáfora del padre que reacciona 👨‍👧

Antes, en CSS, los padres no podían "ver" a sus hijos. `:has()` les da esa visión: _"si esta caja **tiene** una imagen dentro, trátala distinto"_. Es como un padre que cambia de actitud según lo que trae su hijo en la mochila.

```mermaid
flowchart TD
    A["Tradicional: el padre define, los hijos heredan (hacia abajo)"]
    B[":has(): el padre reacciona segun sus hijos (hacia arriba)"]
```

### Ejemplos de su poder

```css
/* Un formulario que resalta si tiene un campo con error */
form:has(input:invalid) { border: 2px solid red; }

/* Una galeria que cambia si NO tiene imagenes */
.galeria:not(:has(img)) { display: none; }
```

> **Por qué es tan importante:** `:has()` resuelve cosas que **antes solo eran posibles con programación** (JavaScript). Ahora, con puro CSS, puedes reaccionar a la estructura del contenido. Es probablemente la adición más poderosa al CSS de la última década. 🚀

---

# 🏗️ PARTE 2 — Nuevas APIs

## 3. 📚 `@layer` — ordenar la cascada

Recuerda la especificidad del Módulo 16: a veces es difícil controlar **qué regla gana**, sobre todo mezclando tu CSS con el de librerías externas. `@layer` (capas de cascada) te deja **definir el orden de prioridad** de grupos enteros de estilos, _por encima_ de la especificidad.

```css
@layer reset, base, componentes, utilidades;

@layer base {
  a { color: blue; }
}
@layer utilidades {
  .texto-rojo { color: red; }
}
```

La primera línea declara el **orden de las capas**. Las capas declaradas **después** ganan a las anteriores, sin importar la especificidad interna. Aquí `utilidades` siempre gana a `base`.

### La metáfora de las capas de pintura 🎨

Imagina pintar una pared por capas: primero la base, luego los detalles, luego los retoques finales. Cada capa nueva va **encima** de la anterior. `@layer` es eso: defines el orden de las capas y las de arriba cubren a las de abajo, de forma predecible y ordenada.

```mermaid
flowchart TD
    A["@layer reset (la mas debil)"] --> B["@layer base"] --> C["@layer componentes"] --> D["@layer utilidades (la mas fuerte, gana)"]
```

> **Por qué es oro para proyectos grandes:** acabas con las guerras de especificidad y los `!important`. En vez de pelear, organizas: "los estilos de utilidad siempre ganan a los de base". Limpio, predecible, profesional. Es arquitectura pura (conecta con el Módulo 15). 🏛️

---

## 4. 🔒 `@scope` — limitar el alcance de los estilos

`@scope` permite que un grupo de estilos aplique **solo dentro de cierta zona** del HTML, sin escaparse al resto de la página. Resuelve el viejo problema de los estilos que "se filtran" donde no quieres.

```css
@scope (.tarjeta) {
  img { border-radius: 12px; }   /* solo afecta a imgs DENTRO de .tarjeta */
}
```

Las `img` fuera de `.tarjeta` no se tocan. Incluso puedes poner un límite inferior:

```css
@scope (.tarjeta) to (.pie) {
  /* aplica dentro de .tarjeta, pero se DETIENE al llegar a .pie */
}
```

### La metáfora de la habitación con reglas propias 🚪

`@scope` es como una habitación con sus propias reglas que **no salen de ahí**: "en este cuarto, las imágenes van redondeadas". Lo que pase fuera del cuarto no se ve afectado. El `to (...)` es como decir "estas reglas aplican hasta el armario, no dentro de él".

```mermaid
flowchart TD
    A["@scope (.tarjeta) - aqui empiezan las reglas"] --> B["Aplica a todo lo de adentro"]
    B --> C["to (.pie) - aqui se detienen, opcional"]
```

> **El gran beneficio:** estilos verdaderamente **aislados** sin tener que inventar nombres únicos para todo (como hace BEM). Cada componente puede tener sus estilos sin miedo a afectar a otros. Es modularidad real, nativa del navegador. 🧩

> **Nota:** `@scope` es de las funciones más nuevas; ya funciona en los navegadores modernos de 2026, aunque algún detalle fino de su comportamiento aún se está afinando entre navegadores. Para lo cotidiano, es perfectamente usable.

---

## 5. 🪆 Nesting nativo — anidar reglas

Esta es la favorita del día a día. El **nesting** (anidamiento) permite escribir reglas **dentro de otras**, reflejando la estructura de tu HTML. Antes requería una herramienta externa (Sass); ahora es **nativo de CSS**.

### Antes (repetitivo):

```css
.tarjeta { padding: 20px; }
.tarjeta .titulo { font-size: 1.5rem; }
.tarjeta .titulo:hover { color: blue; }
```

### Ahora (anidado, todo agrupado):

```css
.tarjeta {
  padding: 20px;

  .titulo {
    font-size: 1.5rem;

    &:hover {
      color: blue;
    }
  }
}
```

Todo lo relacionado con `.tarjeta` vive **dentro** de `.tarjeta`. El símbolo `&` se refiere "al elemento actual" (aquí, `.titulo`).

### La metáfora de las muñecas rusas (matrioskas) 🪆

El nesting es como las muñecas rusas: cada regla puede contener otras dentro, reflejando la jerarquía. Abres `.tarjeta` y dentro encuentras todo lo suyo, ordenado por niveles. La estructura del CSS _imita_ la del HTML, y eso lo hace muy fácil de leer.

```mermaid
flowchart TD
    A[".tarjeta { ... }"] --> B[".titulo (anidado dentro)"]
    B --> C["&:hover (anidado dentro del titulo)"]
```

> **El consejo profesional:** no anides **demasiado**. Más de 3 niveles de profundidad genera selectores largos, frágiles y difíciles de sobrescribir (¡vuelve el fantasma de la especificidad del Módulo 16!). Anida para _agrupar con claridad_ (estados, modificadores), no para copiar todo tu árbol HTML. Poco y ordenado. ✅

---

## 🛠️ Todo junto: un componente con CSS moderno

Apliquemos varias técnicas a la vez:

```css
@layer componentes {
  .tarjeta {
    padding: 20px;
    border-radius: 12px;

    /* nesting: el titulo vive dentro */
    .titulo {
      font-size: 1.25rem;
      &:hover { color: var(--color-primario); }
    }

    /* :has() - si la tarjeta tiene imagen, sin padding arriba */
    &:has(img) {
      padding-top: 0;
    }

    /* :is() para agrupar los encabezados internos */
    :is(h2, h3, h4) {
      margin-bottom: 8px;
    }
  }
}
```

Resultado: un componente que usa capas para el orden, anidamiento para la legibilidad, `:has()` para reaccionar a su contenido y `:is()` para agrupar. **Esto es CSS de 2026: expresivo, ordenado y potente.** 🎉

---

## 🧗 Filosofía del módulo

1. **CSS hace hoy lo que ayer pedía JavaScript.** `:has()` y compañía han hecho el lenguaje mucho más poderoso. Antes de recurrir a programación, pregúntate si CSS moderno ya lo resuelve.
2. **Estas herramientas son para _ordenar_, no para presumir.** `@layer`, `@scope` y el nesting existen para que proyectos grandes sean manejables. Úsalas con propósito, no por moda.
3. **El nesting con moderación.** Es lo más cómodo del módulo, pero también lo más fácil de abusar. Pocos niveles, siempre.
4. **Experimenta en DevTools (F12).** Los navegadores modernos ya muestran capas, scope y reglas anidadas en el inspector. Velo funcionar en vivo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`:is(a, b, c)`|Agrupa selectores; aporta peso normal|
|`:where(a, b, c)`|Agrupa selectores; peso CERO (fácil de sobrescribir)|
|`:has(x)`|Estiliza un elemento según lo que contiene (el padre reacciona)|
|`@layer`|Define el orden de prioridad de grupos de estilos (capas)|
|`@scope`|Limita estilos a una zona del HTML (la habitación)|
|Nesting nativo|Anidar reglas dentro de otras (muñecas rusas)|
|`&`|Se refiere al elemento actual en el nesting|
|Regla del nesting|No más de ~3 niveles de profundidad|

---

**Siguiente paso sugerido:** copia el componente con CSS moderno, ábrelo en el navegador y prueba `:has()` añadiendo y quitando una `<img>` dentro de la tarjeta: verás cómo cambia sola. Luego, con **F12**, busca cómo el inspector muestra las reglas anidadas y la capa `@layer`. Estás escribiendo el CSS más actual que existe. 🚀