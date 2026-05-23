# 🧩 MÓDULO 6 — Pseudoclases y Estados

> Hasta ahora la página era _estática_. En este módulo aprenderás a hacer que **reaccione**: que un botón cambie al pasar el mouse, que un campo se ilumine al escribir... ¡le damos vida a la interfaz! Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: ESTADOS de interaccion"] --> B[":hover, :focus, :active"]
    C["Parte 2: Pseudoclases de FORMULARIO"] --> D[":checked, :disabled"]
    E["Parte 3: PSEUDOELEMENTOS"] --> F["::before, ::after"]
```

---

## 🤔 Primero: ¿qué es una "pseudoclase"?

La palabra suena rara, pero la idea es simple.

> Una **pseudoclase** aplica estilos cuando un elemento está en un **estado especial**: cuando lo tocas, cuando está seleccionado, cuando está desactivado...

Se escriben con **dos puntos** `:` seguidos del nombre del estado.

### La metáfora del semáforo 🚦

Un elemento es como una persona que cambia de humor. Normalmente está "tranquila", pero cuando pasa algo (la tocas, la activas) cambia de estado y _reacciona_. Las pseudoclases son las reglas de "cómo se ve cuando está en cada humor".

```mermaid
flowchart LR
    A["Boton en estado normal"] -->|pasas el mouse| B["Boton en estado :hover"]
    B -->|haces clic| C["Boton en estado :active"]
```

---

# 🖱️ PARTE 1 — Estados de interacción

Estos tres estados responden a lo que el usuario **hace** con el mouse y el teclado.

## 1. 👆 `:hover` — al pasar el mouse por encima

Aplica estilos cuando el cursor está **encima** del elemento (sin hacer clic). Es el rey de la interactividad.

```css
.boton {
  background-color: blue;
}
.boton:hover {
  background-color: darkblue;   /* se oscurece al pasar el mouse */
}
```

### La metáfora del timbre 🔔

`:hover` es como acercar el dedo a un timbre sin llegar a pulsarlo: el botón "sabe" que estás cerca y reacciona iluminándose, como diciendo _"sí, soy pulsable, adelante"_.

> **Por qué importa:** el `:hover` le dice al usuario _"esto se puede tocar"_. Sin él, los botones se sienten muertos. Es el primer truco de interactividad que todos aprenden.

> **Nota:** en pantallas táctiles (móviles) no hay mouse, así que `:hover` casi no aplica ahí. Está pensado para computadoras con cursor.

---

## 2. 🎯 `:focus` — cuando el elemento está "enfocado"

Aplica estilos cuando un elemento está **seleccionado y listo para recibir entrada**, típicamente un campo de texto donde vas a escribir, o un botón seleccionado con la tecla Tab.

```css
input:focus {
  border-color: blue;
  outline: 2px solid lightblue;
}
```

### La metáfora del micrófono encendido 🎤

`:focus` es como tener el micrófono activo: ese campo es el que está "escuchando" tu teclado en este momento. Resaltarlo le avisa al usuario _"aquí es donde estás escribiendo ahora"_.

```mermaid
flowchart LR
    A["Campo en reposo - borde gris"] -->|haces clic dentro| B["Campo en :focus - borde azul, resaltado"]
```

> **Importante para la accesibilidad:** muchas personas navegan con el teclado (tecla Tab) en vez del mouse. El `:focus` les muestra dónde están parados. Nunca lo elimines del todo: es clave para que todos puedan usar tu página. ♿

---

## 3. 👇 `:active` — en el momento exacto del clic

Aplica estilos en el **instante** en que presionas el elemento (mientras el botón del mouse está hundido). Dura solo ese momentito.

```css
.boton:active {
  transform: scale(0.96);   /* se encoge un poco al presionar */
}
```

### La metáfora del botón físico 🔘

`:active` imita un botón real: cuando lo presionas, se hunde un poquito. Ese pequeño encogimiento le da al usuario la sensación física de _"clic registrado"_. Satisfactorio y natural.

### Los tres estados en orden

```mermaid
flowchart LR
    A[":hover - el mouse esta encima"] --> B[":active - lo estas presionando AHORA"] --> C[":focus - quedo seleccionado"]
```

> **Cómo conviven:** un botón puede pasar por los tres en segundos: pasas el mouse (`:hover`), lo presionas (`:active`), y queda enfocado (`:focus`). Cada uno aporta su pequeña señal visual.

---

# ☑️ PARTE 2 — Pseudoclases de formulario

Estas reaccionan al **estado de elementos de formulario** (casillas, campos, botones).

## 4. ✅ `:checked` — cuando una casilla está marcada

Aplica estilos a una casilla (checkbox) o botón de radio cuando está **seleccionado**.

```css
input:checked {
  /* estilos cuando esta marcado */
}
```

### La metáfora del interruptor 💡

`:checked` distingue entre "apagado" y "encendido". Una casilla sin marcar es el interruptor abajo; marcada, es el interruptor arriba. Puedes hacer que se vea distinta en cada posición.

```mermaid
flowchart LR
    A["Casilla normal - sin marcar"] -->|el usuario la marca| B["Casilla :checked - marcada, resaltada"]
```

> **Truco famoso:** combinando `:checked` con otros selectores se pueden crear interruptores tipo "switch", menús desplegables y pestañas **sin nada de programación**, solo con CSS. Es uno de los trucos más ingeniosos del lenguaje.

---

## 5. 🚫 `:disabled` — cuando un elemento está desactivado

Aplica estilos a un campo o botón que está **deshabilitado** (no se puede usar).

```css
button:disabled {
  background-color: gray;
  cursor: not-allowed;   /* el cursor muestra "prohibido" */
}
```

### La metáfora del cartel de "cerrado" 🚪

`:disabled` es como la puerta de una tienda con el cartel de "cerrado": ahí está, la ves, pero no puedes entrar. Lo normal es mostrarlo en gris y apagado, para que el usuario entienda _"esto no está disponible ahora"_.

> **Cuándo se ve:** un botón de "Enviar" que sigue gris hasta que llenas el formulario, por ejemplo. Atenuarlo comunica claramente que aún no se puede usar.

---

# 💫 PARTE 3 — Pseudoelementos

Aquí cambia un poco la cosa. Un **pseudoelemento** no reacciona a un estado: **crea contenido nuevo** que no existe en el HTML, usando solo CSS.

> Ojo a la diferencia de escritura: las pseudoclases usan **un** dos puntos (`:hover`), los pseudoelementos usan **dos** (`::before`). Es la pista para distinguirlos.

## 6 y 7. ✨ `::before` y `::after`

Insertan contenido **antes** o **después** del contenido real de un elemento, sin tocar el HTML.

```css
.precio::before {
  content: "$";    /* agrega un signo de dolar antes */
}
```

```css
.enlace::after {
  content: " →";   /* agrega una flecha despues */
}
```

> **Obligatorio:** siempre necesitan la propiedad `content`, aunque esté vacía (`content: ""`). Sin ella, no aparecen. Es su requisito de nacimiento.

### La metáfora de la decoración del pastel 🎂

El pastel es tu elemento (el contenido real). `::before` y `::after` son la **decoración añadida**: una velita al frente, una cereza encima. No cambian el pastel, le agregan adornos a los lados.

```mermaid
flowchart LR
    A["::before - adorno ANTES"] --> B["Contenido real del elemento"] --> C["::after - adorno DESPUES"]
```

### Para qué se usan de verdad

No es solo agregar texto. Se usan para **decoraciones visuales**: comillas decorativas, iconos, líneas, formas, badges... cosas que son pura decoración y no merecen ensuciar el HTML.

```css
.titulo::after {
  content: "";
  display: block;
  width: 50px;
  height: 4px;
  background: red;     /* una linea roja decorativa bajo el titulo */
}
```

> **La gran ventaja:** mantienen el HTML **limpio**. Toda la decoración vive en el CSS, donde pertenece. El HTML guarda solo el contenido importante; los adornos los pone CSS por su cuenta.

---

## 🛠️ Todo junto: un botón vivo y un campo reactivo

Apliquemos el módulo completo:

```css
.boton {
  background-color: #2563eb;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;     /* suaviza los cambios */
}

.boton:hover {
  background-color: #1d4ed8;   /* mas oscuro al pasar el mouse */
}

.boton:active {
  transform: scale(0.96);      /* se hunde al presionar */
}

.boton:disabled {
  background-color: gray;
  cursor: not-allowed;         /* gris y bloqueado */
}

input:focus {
  border-color: #2563eb;
  outline: 2px solid #bfdbfe;  /* se ilumina al escribir */
}
```

Resultado: un botón que se oscurece al pasar el mouse, se hunde al hacer clic y se apaga si está deshabilitado; y un campo que se ilumina al escribir en él. **Eso es una interfaz que se siente viva.** 🎉

> **Bonus — `transition`:** ese `transition: all 0.2s` hace que los cambios de estado ocurran _suavemente_ en vez de golpe seco. Es el detalle que separa lo amateur de lo pulido. Lo verás a fondo más adelante, pero quédate con que suaviza los `:hover` y `:active`.

---

## 🧗 Filosofía del módulo

1. **Los estados dan vida.** Una interfaz sin `:hover` ni `:focus` se siente muerta. Estos pequeños cambios visuales hacen que el usuario _sienta_ que la página responde.
2. **Un dos puntos vs dos.** Pseudoclase = estado (`:hover`). Pseudoelemento = contenido nuevo (`::before`). El número de dos puntos te dice cuál es.
3. **Pruébalo moviendo el mouse.** A diferencia de otros módulos, aquí el mejor laboratorio es tu propio cursor: aplica un `:hover`, abre la página y pasa el mouse. La reacción inmediata es la mejor manera de entenderlo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Pseudoclase|Estilo según el estado (un `:`)|
|`:hover`|Al pasar el mouse por encima|
|`:focus`|Cuando el campo está seleccionado (escribiendo)|
|`:active`|En el instante del clic (se hunde)|
|`:checked`|Cuando la casilla está marcada|
|`:disabled`|Cuando el elemento está desactivado (gris)|
|Pseudoelemento|Crea contenido nuevo (dos `::`)|
|`::before`|Adorno antes del contenido|
|`::after`|Adorno después del contenido|
|`content`|Obligatorio en before/after|

---

**Siguiente paso sugerido:** copia el botón vivo, ábrelo en el navegador y pásale el mouse, haz clic, y mira las reacciones. Luego, con **F12**, agrégale un `::after` con `content: " 🚀"` y observa cómo aparece el cohete sin que tú tocaras el HTML. ✨