# 🧩 MÓDULO 1 — Introducción a CSS

> Tu primer contacto real con CSS. Vamos a desarmar cada pieza con calma, con metáforas y dibujos, para que entiendas **por dentro** cómo funciona. Sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A[1. Qué es CSS] --> B[2. CSS + HTML<br/>cómo trabajan juntos]
    B --> C[3. Anatomía de una regla]
    C --> D[4. Selectores básicos]
    D --> E[5. Propiedades y valores]
    E --> F[6. Llaves y punto y coma]
    F --> G[7. Inline, internal, external]
    G --> H[8. DevTools básicos]
```

---

## 1. 🎨 ¿Qué es CSS?

**CSS** significa _Cascading Style Sheets_ (Hojas de Estilo en Cascada). Suena complicado, pero la idea es simple:

> CSS es el lenguaje que sirve para **decir cómo se ve** una página web.

Piensa en una casa recién construida, en obra gris: paredes desnudas, sin pintar, sin muebles acomodados. Eso es una página _sin_ CSS. Funciona, pero es fea y aburrida.

CSS es el **pintor y el decorador**: elige colores, tamaños, dónde va cada cosa, qué tipo de letra usar.

```mermaid
flowchart LR
    A[🏚️ Página sin CSS<br/>texto plano, blanco y negro] -->|aplicamos CSS| B[🏡 Página con CSS<br/>colores, orden, diseño]
```

> **¿Y la palabra "cascada"?** Significa que los estilos _caen_ de arriba hacia abajo, como agua, y a veces unos pisan a otros. No te preocupes por esto ahora; lo entenderás más adelante. Solo quédate con: _CSS = el vestuario de la web_.

---

## 2. 🤝 ¿Cómo trabaja CSS con HTML?

Para entender esto necesitas conocer a su compañero: **HTML**.

- **HTML** = la **estructura**. Pone los elementos: títulos, párrafos, imágenes, botones. Responde a _"¿qué hay?"_
- **CSS** = el **estilo**. Decide cómo se ven esos elementos. Responde a _"¿cómo se ve?"_

Son un equipo inseparable, como un esqueleto y la piel:

```mermaid
flowchart LR
    A[🧱 HTML<br/>'Aquí hay un título'] --> C[🌐 Lo que ve<br/>el usuario]
    B[🎨 CSS<br/>'El título es azul y grande'] --> C
```

**Ejemplo concreto.** Esto es HTML solo:

```html
<h1>Bienvenido</h1>
```

Se ve como un texto negro, grande y aburrido.

Ahora le sumamos CSS:

```css
h1 {
  color: blue;
  text-align: center;
}
```

Y de repente ese mismo título es **azul y está centrado**. El HTML no cambió: solo cambió su _vestimenta_.

> **Metáfora clave:** HTML escribe la frase; CSS decide la fuente, el color y dónde colocarla en la página.

---

## 3. 🔬 Anatomía de una regla CSS

Una "regla" es una orden de estilo completa. Toda regla tiene la **misma forma**, siempre. Una vez que la entiendes, entiendes el 80% de CSS.

```css
h1 {
  color: blue;
}
```

Vamos a abrirla como un reloj para ver sus piezas:

```mermaid
flowchart TD
    R["REGLA COMPLETA"] --> S["🎯 SELECTOR<br/>h1<br/>(a quién le hablo)"]
    R --> BL["{ } LLAVES<br/>(contienen las órdenes)"]
    BL --> D["📋 DECLARACIÓN<br/>color: blue;"]
    D --> P["PROPIEDAD<br/>color<br/>(qué cambio)"]
    D --> V["VALOR<br/>blue<br/>(cómo lo quiero)"]
```

En palabras de mesero:

> "Para **el título** (selector), quiero que el **color** (propiedad) sea **azul** (valor)."

Las partes:

- **Selector** → a quién le aplico el estilo.
- **Declaración** → la orden completa (`color: blue;`). Una regla puede tener varias.
- **Propiedad** → qué característica cambio.
- **Valor** → cómo la quiero.

> **Truco mental:** lee `propiedad: valor;` como _"esto: así."_ → color: azul. tamaño: grande. fondo: blanco.

---

## 4. 🎯 Selectores básicos

El selector responde a la pregunta **"¿a quién le hablo?"**. Hay tres formas fundamentales de señalar:

|Tipo|Cómo se escribe|A quién apunta|Metáfora|
|---|---|---|---|
|**Etiqueta**|`p`|A **todos** los de ese tipo|"¡Todos los de camiseta roja, paso al frente!"|
|**Clase**|`.destacado`|A los que tienen esa clase|"Los del grupo VIP"|
|**ID**|`#cabecera`|A **uno solo**, único|"La persona del asiento 1A"|

### Selector de etiqueta

Apunta a todos los elementos de un tipo:

```css
p { color: gray; }   /* TODOS los párrafos serán grises */
```

### Selector de clase (el que más usarás) ⭐

Apunta a los que tienen un `class` específico. Lleva un **punto** delante:

```css
.destacado { color: red; }
```

```html
<p class="destacado">Este sí es rojo</p>
<p>Este no</p>
```

### Selector de ID

Apunta a **un único** elemento. Lleva una **almohadilla** `#` delante:

```css
#cabecera { background: black; }
```

```html
<div id="cabecera">Solo yo soy negro</div>
```

```mermaid
flowchart TD
    A[¿A quién aplico el estilo?] --> B{¿Cuántos?}
    B -->|A todos los de un tipo| C[Etiqueta<br/>p, h1, div]
    B -->|A un grupo reutilizable| D[Clase .nombre<br/>⭐ la favorita]
    B -->|A uno solo y único| E[ID #nombre]
```

> **Regla de oro:** usa **clases** casi siempre. Se pueden repetir y reutilizar. Los IDs son únicos, resérvalos para casos muy específicos.

---

## 5. 🎚️ Propiedades y valores

Si el selector es _"a quién"_, la **propiedad** es _"qué le cambio"_ y el **valor** es _"cómo lo dejo"_.

Piensa en una mesa de control con perillas: cada perilla (propiedad) controla algo, y la giras a una posición (valor).

```css
h1 {
  color: blue;        /* perilla del color → posición azul */
  font-size: 32px;    /* perilla del tamaño → posición 32 píxeles */
  text-align: center; /* perilla de alineación → posición centro */
}
```

Algunas propiedades que verás todo el tiempo:

|Propiedad|Qué controla|Ejemplo de valor|
|---|---|---|
|`color`|Color del texto|`red`, `#333`, `blue`|
|`background-color`|Color de fondo|`white`, `navy`|
|`font-size`|Tamaño de letra|`16px`, `24px`|
|`text-align`|Alineación del texto|`left`, `center`, `right`|
|`width`|Ancho|`200px`, `50%`|

**Sobre los valores:** muchos llevan una unidad. La más común es `px` (píxeles), que son los puntitos de la pantalla. `font-size: 24px` = letra de 24 puntitos de alto.

> **No tienes que memorizar las propiedades.** Nadie lo hace. Se buscan cuando se necesitan. Lo importante es entender el _patrón_: `propiedad: valor;`.

---

## 6. 🧱 Las llaves `{}` y el punto y coma `;`

Estos símbolos son la **puntuación** de CSS. Igual que en español usamos comas y puntos, en CSS usamos llaves y punto y coma. Si los olvidas, el navegador "no te entiende".

### Las llaves `{ }` → la cajita de órdenes

Todo lo que quieres aplicar a un selector va **dentro** de las llaves. Son como las paredes de una caja: lo que está adentro pertenece a ese selector.

```css
h1 {        /* ← se abre la caja */
  color: blue;
}           /* ← se cierra la caja */
```

### El punto y coma `;` → el "punto final" de cada orden

Cada declaración **termina** en punto y coma. Es como el punto al final de una oración: le dice al navegador _"esta orden terminó, viene la siguiente"_.

```css
h1 {
  color: blue;       /* ← termina una orden */
  font-size: 32px;   /* ← termina otra orden */
}
```

```mermaid
flowchart LR
    A["selector"] --> B["{ abre"]
    B --> C["propiedad: valor ;"]
    C --> D["propiedad: valor ;"]
    D --> E["} cierra"]
```

> **Error de principiante #1:** olvidar el punto y coma. Si un estilo "no funciona", revisa primero si falta un `;`. Pasa muchísimo, incluso a los expertos. No es grave: lo agregas y listo. ✅

---

## 7. 🔌 CSS inline, internal y external

Hay **tres lugares** donde puedes escribir CSS. Van de "parche rápido" a "forma profesional".

### 1️⃣ Inline (en línea) — _la nota pegada_

Se escribe dentro del propio elemento, con el atributo `style`.

```html
<p style="color: blue;">Hola</p>
```

Es como pegarle una nota adhesiva a cada objeto. Rápido, pero si tienes 100 párrafos, tienes 100 notas. Un caos. 😵

### 2️⃣ Internal (interno) — _la lista en la cocina_

Va dentro de una etiqueta `<style>` en la cabecera de la página.

```html
<style>
  p { color: blue; }
</style>
```

Mejor: una sola lista para toda la página. Pero solo sirve para _esa_ página.

### 3️⃣ External (externo) — _el manual compartido_ ✅ EL RECOMENDADO

El CSS vive en su propio archivo (ej. `estilos.css`) y la página lo invita con un `<link>`.

```html
<link rel="stylesheet" href="estilos.css">
```

```mermaid
flowchart TD
    subgraph EXT["✅ Externo (recomendado)"]
        H1[pagina1.html] --> CSS[estilos.css]
        H2[pagina2.html] --> CSS
        H3[pagina3.html] --> CSS
    end
```

> **¿Por qué el externo gana?** Un solo archivo viste **muchas** páginas a la vez. Cambias un color ahí y se actualiza en todo el sitio. Es como tener un único guardarropa para toda la familia: ordenas una vez, sirve para todos.

|Tipo|Dónde vive|Cuándo usarlo|
|---|---|---|
|Inline|En el elemento|Casi nunca (solo pruebas rápidas)|
|Internal|En `<style>`|Páginas pequeñas o ejemplos|
|External|Archivo `.css`|**Siempre que puedas** ⭐|

---

## 8. 🛠️ DevTools básicos: tu lupa mágica

Los **DevTools** (Herramientas de Desarrollador) vienen _gratis dentro de tu navegador_. Son como una **lupa de rayos X**: te dejan ver y tocar el CSS de cualquier página, incluso las tuyas, para entender qué está pasando.

### Cómo abrirlos

- **Clic derecho** sobre cualquier elemento → **"Inspeccionar"**.
- O presiona la tecla **`F12`**.

### Qué verás

Se abre un panel (normalmente al lado o abajo) dividido en dos zonas clave:

```mermaid
flowchart LR
    A[🖱️ Clic derecho<br/>Inspeccionar] --> B[Panel DevTools]
    B --> C[📄 Elements<br/>el HTML de la página]
    B --> D[🎨 Styles<br/>el CSS aplicado]
```

- **Elements**: muestra la estructura HTML. Al pasar el mouse, resalta cada elemento en la página.
- **Styles**: muestra **todo el CSS** que afecta al elemento que seleccionaste.

### Lo más útil para empezar

Puedes **cambiar estilos en vivo** sin tocar tu archivo. Haces clic en un valor (por ejemplo `color: blue`), lo cambias a `red`, y ¡ves el cambio al instante!

> **Tranquilidad total:** los cambios en DevTools son **temporales**. Se borran al recargar la página. Es un laboratorio de pruebas seguro: experimenta sin miedo, no rompes nada. 🧪

> **Para qué te servirá:** cuando un estilo "no funcione", DevTools te dirá por qué. Es la herramienta #1 para _aprender_ observando y para _resolver_ problemas.

---

## 🧗 Filosofía del módulo: pierde el miedo

1. **No memorices, entiende patrones.** Toda regla es `selector { propiedad: valor; }`. Si entiendes eso, entiendes CSS.
2. **El código no se rompe.** Equivocarte es parte del proceso. Borras, pruebas, sigues. DevTools es tu red de seguridad.
3. **Mira el CSS de otros.** Abre DevTools en tu página favorita y curiosea. Aprender mirando es totalmente válido.

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|CSS|El lenguaje que viste la web|
|CSS + HTML|HTML es la estructura, CSS el estilo|
|Regla|`selector { propiedad: valor; }`|
|Selector|A quién le hablo (etiqueta, `.clase`, `#id`)|
|Propiedad : valor|"Qué cambio : cómo lo quiero"|
|`{ }`|Caja que agrupa las órdenes|
|`;`|El punto final de cada orden|
|Inline / Internal / External|Tres lugares para el CSS (usa external)|
|DevTools|La lupa para ver y probar CSS (tecla F12)|

---

**Siguiente paso sugerido:** abre cualquier página web, presiona **F12**, busca un texto en la pestaña _Styles_ y cámbiale el `color`. Acabas de tocar CSS por primera vez. 🚀