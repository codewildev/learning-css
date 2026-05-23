# 🧩 MÓDULO 16 — Debugging CSS

> Tarde o temprano algo "no funciona": un estilo no aparece, una caja se sale, un color no cambia. **Debuggear** es el arte de encontrar y arreglar esos problemas. Este módulo te vuelve **autónomo**: en vez de adivinar, sabrás _investigar_. Es quizá la habilidad más útil de todas. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Que es debuggear (y la mentalidad)"] --> B["2. DevTools - tu kit de detective"]
    B --> C["3. overflow - cuando algo se desborda"]
    C --> D["4. Especificidad - por que un estilo gana a otro"]
    D --> E["5. Estilos tachados - leer las pistas"]
    E --> F["6. Debugging visual - ver lo invisible"]
```

---

## 🤔 Primero: ¿qué es debuggear?

Un "bug" es un error o comportamiento inesperado. **Debuggear** es encontrar la causa y arreglarlo. Lo importante: en CSS, los problemas **casi nunca son misteriosos**. Hay una razón lógica, y se puede encontrar.

### La metáfora del detective 🕵️

Debuggear es ser un detective. No adivinas al azar quién fue el culpable: **buscas pistas, sigues evidencias y deduces** la causa. Un mal programador prueba cosas al azar hasta que "funciona" (y no sabe por qué). Un buen programador _investiga_ hasta entender qué pasaba. Las herramientas de este módulo son tu kit de detective.

> **El cambio de mentalidad clave:** cuando algo no funcione, no entres en pánico ni adivines a ciegas. Respira y di: _"¿qué me están diciendo las herramientas?"_. El navegador casi siempre tiene la respuesta; solo hay que saber mirar. 🔍

---

## 2. 🛠️ DevTools — tu kit de detective

Ya conociste DevTools en el Módulo 1 (la "lupa" que se abre con **F12** o clic derecho → Inspeccionar). Aquí lo usaremos a fondo, porque es **la herramienta #1 de debugging**.

Las dos zonas que más usarás:

```mermaid
flowchart LR
    A["DevTools (F12)"] --> B["Elements: el HTML, para seleccionar el elemento problematico"]
    A --> C["Styles: TODO el CSS que afecta a ese elemento"]
```

### El flujo del detective

1. **Clic derecho → Inspeccionar** sobre el elemento que falla.
2. Mira el panel **Styles**: ahí está _todo_ el CSS que se le aplica, de dónde viene cada regla, y cuáles están activas.
3. **Cambia valores en vivo** para probar hipótesis (recuerda: los cambios son temporales, no rompes nada).

> **La regla de oro del debugging CSS:** _antes de tocar tu código, inspecciona_. El 90% de los problemas se entienden con solo mirar el panel Styles del elemento que falla. No edites a ciegas tu archivo: primero observa qué está pasando de verdad. 🎯

---

## 3. 📦 `overflow` — cuando algo se desborda

Uno de los problemas más comunes: el contenido **se sale de su caja**. Texto que rebasa, una imagen demasiado grande, una barra de scroll que aparece sin querer. La propiedad `overflow` controla **qué pasa cuando el contenido no cabe**.

```css
.caja {
  overflow: hidden;   /* recorta lo que sobresale */
}
```

Valores principales:

|Valor|Qué hace|
|---|---|
|`visible`|El contenido se sale (por defecto)|
|`hidden`|Recorta lo que sobresale (se oculta)|
|`scroll`|Añade barras de scroll siempre|
|`auto`|Barras de scroll solo si hacen falta|

```mermaid
flowchart TD
    A["Contenido mas grande que la caja"] --> B["visible: se desborda y tapa lo demas"]
    A --> C["hidden: se recorta limpiamente"]
    A --> D["auto: aparece scroll para verlo todo"]
```

### La metáfora de la maleta 🧳

Tienes más ropa que espacio en la maleta. `overflow` decide qué hacer:

- `visible` = la ropa se sale y queda colgando (desordenado).
- `hidden` = cierras la maleta a la fuerza y lo que sobra se queda fuera (no se ve).
- `auto` = usas una maleta expandible con cremallera extra (scroll) para que quepa todo.

> **El bug clásico:** una barra de scroll horizontal aparece "de la nada" y no sabes por qué. Casi siempre es **algo más ancho que la pantalla** (un elemento con un `width` fijo grande, un margen negativo, etc.). DevTools te ayuda a cazarlo: el culpable suele resaltarse al inspeccionar. `overflow-x: hidden` lo tapa, pero lo ideal es encontrar _qué_ se desborda y arreglar la causa.

---

## 4. ⚖️ Especificidad — por qué un estilo le gana a otro

El bug más desconcertante: _"le puse `color: red` y sigue azul, ¡no me hace caso!"_. La causa casi siempre es la **especificidad**: cuando dos reglas chocan, el navegador sigue reglas para decidir **cuál gana**.

> La especificidad es el "peso" de un selector. El selector más específico (más "pesado") gana, sin importar el orden.

Jerarquía de peso, de menos a más:

```mermaid
flowchart LR
    A["Etiqueta (p, div) - peso bajo"] --> B["Clase (.aviso) - peso medio"] --> C["ID (#menu) - peso alto"] --> D["Estilo inline - peso muy alto"] --> E["!important - el martillo final"]
```

- Un selector de **etiqueta** (`p`) pesa poco.
- Una **clase** (`.aviso`) pesa más que una etiqueta.
- Un **ID** (`#menu`) pesa más que una clase.
- El estilo **inline** (en el HTML) pesa más todavía.
- `!important` lo gana casi todo (pero es trampa, evítalo).

### La metáfora de los rangos militares 🎖️

Las reglas CSS son como soldados dando órdenes. Si un soldado raso (etiqueta) y un general (ID) dan órdenes contradictorias, **se obedece al general**, aunque el soldado haya hablado después. La especificidad es el "rango" de cada regla; gana el de mayor rango.

### Cómo se ve en la práctica

```css
p { color: blue; }          /* peso bajo */
.texto { color: red; }      /* peso mayor: este gana */
```

```html
<p class="texto">¿De qué color soy?</p>  <!-- ROJO: la clase le gana a la etiqueta -->
```

> **Cómo lo debuggeas:** en DevTools, las reglas aparecen **ordenadas por especificidad** (la que gana, arriba). Si tu estilo "no se aplica", inspecciona el elemento y verás cuál otra regla le está ganando, y por qué. El misterio se resuelve solo al mirar. 🔍

> **El consejo profesional:** mantén la especificidad **baja y pareja**. Usa clases (no IDs ni inline para estilos), y evita `!important`. Así, cuando dos reglas choquen, gana simplemente la última escrita, que es fácil de razonar. Aquí BEM (Módulo 15) ayuda muchísimo.

---

## 5. ➖ Estilos tachados — leer las pistas

Cuando inspeccionas un elemento en DevTools, a veces ves propiedades **tachadas** (con una línea encima, como ~~esto~~). No es un error de la herramienta: es una **pista valiosísima**.

> Un estilo tachado significa: _"esta regla existía, pero **otra le ganó** y la anuló"_.

```mermaid
flowchart TD
    A["Ves una propiedad tachada en Styles"] --> B["Significa: fue sobrescrita por otra regla"]
    B --> C["Busca la regla que SI esta activa (sin tachar) arriba"]
    C --> D["Ahi esta tu respuesta de por que se ve asi"]
```

### La metáfora del borrador del editor ✏️

Imagina un manuscrito editado: ves frases tachadas con la corrección al lado. La tachadura no es basura: te muestra **qué se descartó y qué quedó**. En DevTools, un `color: blue` tachado te dice "intentaste azul, pero algo lo reemplazó". Seguir esa pista te lleva directo a la causa.

> **Cómo usarlo:** si tu estilo aparece tachado, ya sabes que **no es que no lo escribiste mal, es que otra regla le ganó** (vuelve al punto 4: especificidad). Busca la regla activa que lo sobrescribió. Los estilos tachados convierten un misterio en una pista clara. Es de lo más útil de DevTools.

---

## 6. 👁️ Debugging visual — ver lo invisible

A veces el problema es de **espacio o posición**: "¿por qué hay este hueco?", "¿por qué esta caja está más a la derecha?". El truco es **hacer visible lo invisible**: pintar los bordes de las cajas para _ver_ su estructura real.

### El truco del borde universal

```css
* {
  outline: 1px solid red;   /* dibuja un borde en TODO temporalmente */
}
```

Esto le pone un contorno rojo a **cada elemento** de la página. De repente _ves_ todas las cajas: sus tamaños, dónde empieza y termina cada una, qué está empujando qué. Cuando termines de investigar, lo quitas.

```mermaid
flowchart LR
    A["Sin bordes: no ves por que hay un hueco raro"] --> B["Con el borde universal: VES la caja que causa el espacio"]
```

### La metáfora de la luz negra 🔦

En las películas de detectives usan una luz especial para revelar huellas y manchas invisibles a simple vista. El borde universal es esa luz negra para tu layout: revela las cajas que estaban ahí, invisibles, causando el problema. Una vez que las _ves_, la solución suele ser obvia.

> **Aún mejor — DevTools lo hace solo:** al inspeccionar un elemento, DevTools **pinta el modelo de caja** (Módulo 3) con colores: el contenido, el padding (verde), el border, y el margin (naranja). Pasa el mouse sobre un elemento en el panel Elements y verás sus capas resaltadas en la página. Es debugging visual sin escribir nada. Para Flexbox y Grid, además, dibuja las líneas de la cuadrícula. 🎨

---

## 🛠️ Todo junto: resolviendo un bug paso a paso

Imagina: _"mi botón debería ser verde pero se ve gris, y además aparece una barra de scroll horizontal rara"_. Así lo resuelve un detective:

```
1. Clic derecho en el botón → Inspeccionar.
2. En Styles, veo "background: green" TACHADO. ¡Pista!
   → Arriba hay una regla activa "#barra .boton { background: gray }".
   → El ID (#barra) le gana a mi clase. Eso es especificidad (punto 4).
   → Solucion: bajar la especificidad o ajustar mi selector.
3. Para el scroll horizontal: inspecciono y, al pasar el mouse por los
   elementos, uno se resalta MAS ANCHO que la pantalla.
   → Tiene un "width: 110vw". Ahi esta el desborde (overflow, punto 3).
   → Solucion: corregir ese ancho.
```

Ningún misterio: solo **observación y lógica**. Eso es debuggear. Y fíjate cómo cada herramienta del módulo entró en juego. 🎉

---

## 🧗 Filosofía del módulo

1. **No adivines: investiga.** La diferencia entre frustrarte horas y resolver en minutos es mirar las herramientas en vez de cambiar cosas al azar.
2. **El navegador te habla.** Estilos tachados, especificidad ordenada, el modelo de caja pintado... DevTools te está _diciendo_ qué pasa. Aprende a escucharlo.
3. **Reproduce, aísla, arregla.** Encuentra cuándo pasa el bug, aísla el elemento culpable (con inspección o bordes), y entonces arregla. En ese orden.
4. **Cada bug enseña.** Resolver un problema y _entender por qué_ pasaba te hace mejor para siempre. Los bugs no son fracasos: son tus mejores maestros. 💪

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Debuggear|Investigar la causa de un problema (ser detective)|
|DevTools (F12)|Tu kit: inspecciona antes de tocar el código|
|`overflow`|Qué pasa cuando el contenido no cabe (la maleta)|
|Especificidad|Qué regla gana cuando chocan (los rangos militares)|
|Jerarquía de peso|etiqueta < clase < ID < inline < !important|
|Estilos tachados|Una regla que fue sobrescrita (una pista, no un error)|
|Borde universal|`* { outline: 1px solid red }` para ver las cajas|
|Modelo de caja en DevTools|Pinta padding y margin con colores|

---

**Siguiente paso sugerido:** abre una página tuya (o cualquiera), presiona **F12** e inspecciona un elemento. Busca alguna propiedad **tachada** en el panel Styles y deduce qué regla la sobrescribió. Luego, en la consola, pega `document.querySelectorAll('*').forEach(e => e.style.outline = '1px solid red')` y mira aparecer todas las cajas. Acabas de hacer debugging visual de verdad. 🕵️

---

> 🎓 **¡Has llegado al final del recorrido de CSS!** Del Nivel 1 (las piezas) al Nivel 2 (construir como profesional), ahora tienes las herramientas _y_ la mentalidad: sabes escribir CSS, organizarlo, hacerlo accesible y responsive, animarlo... y, cuando algo falle, sabes investigarlo sin miedo. El código nunca volverá a asustarte. 🚀