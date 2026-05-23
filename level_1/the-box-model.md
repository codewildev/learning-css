# 🧩 MÓDULO 3 — El Modelo de Caja

> Este es **el concepto más importante de todo CSS**. Si lo entiendes bien, todo lo demás se vuelve fácil. Vamos despacio, con muchas metáforas y dibujos. Tranquilo, es más sencillo de lo que suena. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. La gran idea: todo es una caja"] --> B["2. width y height"]
    B --> C["3. padding (relleno interior)"]
    C --> D["4. border (el borde)"]
    D --> E["5. margin (espacio exterior)"]
    E --> F["6. box-sizing: border-box"]
    F --> G["7. Reset CSS basico"]
```

---

## 1. 📦 La gran idea: TODO es una caja

Antes de ver propiedades, quédate con esta frase:

> En una página web, **absolutamente todo es una caja rectangular**.

Un título, un párrafo, una imagen, un botón, un menú... todos son cajas, aunque no veas sus bordes. El navegador piensa en rectángulos.

```mermaid
flowchart TD
    A["Pagina web"] --> B["Caja: titulo"]
    A --> C["Caja: parrafo"]
    A --> D["Caja: imagen"]
    A --> E["Caja: boton"]
```

Y cada caja tiene **4 capas**, como un regalo envuelto. De adentro hacia afuera:

```mermaid
flowchart TD
    A["MARGIN - espacio exterior, separa de otras cajas"] --> B["BORDER - el borde de la caja"]
    B --> C["PADDING - relleno interior, aire alrededor del contenido"]
    C --> D["CONTENT - el contenido real: texto o imagen"]
```

### La metáfora del cuadro en la pared 🖼️

Imagina un cuadro colgado:

- **Content** → la foto en sí.
- **Padding** → el _passe-partout_, ese borde blanco entre la foto y el marco.
- **Border** → el marco de madera.
- **Margin** → la distancia entre ese cuadro y el cuadro de al lado.

Guarda esta imagen en tu cabeza. La usaremos en todo el módulo.

---

## 2. 📐 `width` y `height`

Controlan el **tamaño del contenido** de la caja: su ancho y su alto.

```css
.caja {
  width: 300px;   /* ancho */
  height: 150px;  /* alto */
}
```

- `width` = qué tan **ancha** (de lado a lado).
- `height` = qué tan **alta** (de arriba a abajo).

```mermaid
flowchart LR
    A["width: 300px - ancho, de lado a lado"]
    B["height: 150px - alto, de arriba a abajo"]
```

> **Sobre los porcentajes:** además de píxeles (`px`), puedes usar `%`. `width: 50%` significa "la mitad del ancho disponible". Útil para diseños que se adaptan, pero por ahora quédate con `px` para entender mejor.

---

## 3. 🛏️ `padding` — el relleno interior

`padding` es el **espacio DENTRO de la caja**, entre el contenido y el borde. Es el "aire" interno que evita que el texto quede pegado al filo.

```css
.caja {
  padding: 20px;
}
```

Esto añade 20px de relleno en los **cuatro lados** del contenido.

### La metáfora del sofá 🛋️

Piensa en el relleno de un cojín o un sofá: el padding es lo que hace que te sientes cómodo y no sobre la madera dura. Un botón sin padding tiene el texto apretado contra el borde; con padding, el texto "respira".

```mermaid
flowchart LR
    A["Sin padding: TEXTO pegado al borde, apretado"]
    B["Con padding: TEXTO con aire alrededor, comodo"]
```

### Controlar cada lado

Puedes dar valores distintos a cada lado:

```css
.caja {
  padding-top: 10px;     /* arriba */
  padding-right: 20px;   /* derecha */
  padding-bottom: 10px;  /* abajo */
  padding-left: 20px;    /* izquierda */
}
```

O en una sola línea (atajo, en orden: arriba, derecha, abajo, izquierda — como las agujas del reloj):

```css
.caja { padding: 10px 20px 10px 20px; }
```

> **Recuerda:** padding empuja hacia **ADENTRO**. Aleja el contenido del borde. Más padding = más aire interno = caja más "gordita".

---

## 4. 🔲 `border` — el borde

`border` es la **línea que rodea la caja**, justo entre el padding y el margin. Es el "marco".

Necesita tres datos: **grosor**, **estilo** y **color**.

```css
.caja {
  border: 2px solid black;
}
```

Se lee: borde de `2px` de grosor, estilo `solid` (sólido), color `black`.

```mermaid
flowchart LR
    A["border: 2px solid black"] --> B["2px = grosor"]
    A --> C["solid = estilo de linea"]
    A --> D["black = color"]
```

Estilos comunes: `solid` (línea continua), `dashed` (guiones), `dotted` (puntos).

### Bonus: esquinas redondeadas

```css
.caja {
  border: 2px solid black;
  border-radius: 12px;   /* redondea las esquinas */
}
```

`border-radius` es lo que da ese aspecto suave y moderno a botones y tarjetas. Más número = esquinas más redondas.

> **Metáfora:** el border es el marco del cuadro. Puede ser fino o grueso, de línea continua o punteada, de cualquier color. Y con `border-radius` le limas las esquinas.

---

## 5. 🌫️ `margin` — el espacio exterior

`margin` es el **espacio FUERA de la caja**, lo que la separa de las cajas vecinas. Es el "espacio personal" de cada elemento.

```css
.caja {
  margin: 30px;
}
```

Esto deja 30px de aire alrededor de la caja, separándola de lo que tenga al lado.

### La metáfora del espacio personal 🧍↔️🧍

Imagina personas en una fila. El margin es la distancia que cada una mantiene con las de al lado. Sin margin, las cajas se pegan unas a otras (incómodo); con margin, hay espacio para respirar entre ellas.

```mermaid
flowchart LR
    A["Caja 1"] --- M["margin: espacio entre ambas"] --- B["Caja 2"]
```

### Igual que padding, controlas cada lado

```css
.caja {
  margin-top: 20px;
  margin-bottom: 20px;
}
```

### El truco para centrar horizontalmente

```css
.caja {
  width: 300px;
  margin: 0 auto;   /* arriba/abajo 0, izquierda/derecha automatico */
}
```

`margin: 0 auto` centra una caja horizontalmente. El `auto` reparte el espacio sobrante por igual a ambos lados. Un clásico que usarás mucho.

> **La confusión más famosa de CSS: ¿padding o margin?**
> 
> - **padding** empuja hacia **ADENTRO** → aire _dentro_ de la caja (entre contenido y borde).
> - **margin** empuja hacia **AFUERA** → aire _fuera_ de la caja (entre la caja y sus vecinas).
> 
> Regla mnemotécnica: **P**adding = **P**or dentro. **M**argin = **M**ás afuera.

```mermaid
flowchart LR
    A["margin: aire FUERA"] --> B["border"]
    B --> C["padding: aire DENTRO"]
    C --> D["contenido"]
```

---

## 6. 🎯 `box-sizing: border-box` — el arreglo que salva vidas

Aquí viene un problema que confunde a TODOS al principio. Préstale atención porque tiene una solución mágica de una sola línea.

### El problema

Por defecto, el navegador calcula el tamaño de forma **rara**. Mira esto:

```css
.caja {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

Tú pensarías que la caja mide 200px de ancho, ¿verdad? **Pues no.** Por defecto, el navegador le **suma** el padding y el border al width:

```
200 (width) + 20 + 20 (padding) + 5 + 5 (border) = 250px reales 😱
```

¡La caja terminó midiendo 250px aunque pediste 200! Es como pedir una caja de 200 y que te la entreguen más grande porque le pegaron el relleno y el marco _por fuera_.

```mermaid
flowchart TD
    A["Pediste width: 200px"] --> B["Navegador suma padding y border"]
    B --> C["Caja real: 250px - mas grande de lo que querias"]
```

### La solución

Le dices al navegador: _"el width que pido ya INCLUYE el padding y el border"_. Eso se hace con:

```css
.caja {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

Ahora la caja mide **exactamente 200px**. El padding y el border se acomodan _por dentro_, sin agrandarla.

```mermaid
flowchart TD
    A["Pediste width: 200px"] --> B["box-sizing: border-box"]
    B --> C["Caja real: 200px exactos - como pediste"]
```

> **Metáfora:** sin `border-box`, pides una pizza de 30cm y te la traen de 35 porque midieron sin contar la orilla. Con `border-box`, los 30cm son 30cm, orilla incluida. Lo que pides es lo que recibes. 🍕

> **Recomendación de oro:** casi todos los proyectos profesionales activan `border-box` para _todos_ los elementos. Lo verás en el reset, justo abajo. Es prácticamente obligatorio.

---

## 7. 🧹 Reset CSS básico

Cada navegador trae sus **propios estilos por defecto**: márgenes invisibles, rellenos que no pediste, tamaños distintos. Esto hace que tu página se vea diferente en cada navegador. Molesto, ¿no?

El **Reset CSS** es ponerlo todo "a cero" para empezar desde un lienzo limpio que tú controlas.

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

Desglose:

- **`*`** → el selector universal. Significa **"TODOS los elementos"**. Como decir "esto aplica a absolutamente todo".
- **`margin: 0`** → quita los márgenes que el navegador pone por su cuenta.
- **`padding: 0`** → quita los rellenos por defecto.
- **`box-sizing: border-box`** → activa el arreglo del punto 6 para todo el sitio.

```mermaid
flowchart LR
    A["Estilos por defecto del navegador - desordenados"] --> B["Aplicas el Reset"]
    B --> C["Lienzo limpio - tu controlas todo"]
```

> **Metáfora:** es como recibir un apartamento de alquiler con muebles viejos que no elegiste. El reset es **vaciar el apartamento** para decorarlo a tu gusto desde cero, sin sorpresas heredadas.

> **Cuándo usarlo:** ponlo siempre **al inicio** de tu archivo CSS, antes de cualquier otra regla. Es la primera línea de casi todo proyecto.

---

## 🛠️ Todo junto: una tarjeta bien construida

Apliquemos el módulo completo:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.tarjeta {
  width: 280px;
  padding: 24px;            /* aire interno */
  border: 1px solid #ddd;   /* marco sutil */
  border-radius: 12px;      /* esquinas suaves */
  margin: 20px auto;        /* separada y centrada */
}
```

Mira lo que hiciste: reseteaste todo, controlaste el tamaño con `border-box` (así 280px son 280px de verdad), diste aire con padding, marco con border, esquinas redondeadas, y centraste con margin. **Eso es dominar el modelo de caja.** 🎉

---

## 🧗 Filosofía del módulo

1. **Todo es una caja.** Si te trabas en cualquier diseño, vuelve a esta idea: ¿qué caja es?, ¿cuánto padding?, ¿cuánto margin? Casi todo se resuelve ahí.
2. **padding adentro, margin afuera.** La confusión más común tiene una solución simple: repítelo hasta que sea automático.
3. **Usa DevTools (F12) para VER las cajas.** En la pestaña de estilos, DevTools dibuja las 4 capas con colores. Verás el padding y el margin pintados. Es la mejor forma de entenderlo: viéndolo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Todo es una caja|Cada elemento es un rectángulo con 4 capas|
|`width` / `height`|Ancho y alto del contenido|
|`padding`|Aire DENTRO (contenido ↔ borde)|
|`border`|El marco: grosor, estilo, color|
|`border-radius`|Esquinas redondeadas|
|`margin`|Aire FUERA (caja ↔ vecinas)|
|`margin: 0 auto`|Centra la caja horizontalmente|
|`box-sizing: border-box`|El width incluye padding y border|
|`*`|Selector universal: todos los elementos|
|Reset CSS|Poner todo a cero para un lienzo limpio|

---

**Siguiente paso sugerido:** copia la tarjeta de arriba, ábrela en el navegador y presiona **F12**. Pasa el mouse sobre `.tarjeta` en DevTools y observa cómo te dibuja el padding (verde) y el margin (naranja). Ver las capas con tus ojos lo cambia todo. 📦