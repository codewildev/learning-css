# 🧩 MÓDULO 12 — Variables CSS y Dark Mode

> Aquí aprendes uno de los superpoderes del CSS moderno: **guardar valores en variables** para reutilizarlos por todas partes. Cambias un solo lugar y se actualiza todo. Y como regalo, harás un **modo oscuro** que se activa solo. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Que son las variables CSS"] --> B["2. Como crearlas y usarlas"]
    B --> C["3. Scope - donde vive cada variable"]
    C --> D["4. Fallback - el valor de respaldo"]
    D --> E["5. Dark Mode con prefers-color-scheme"]
```

---

## 🤔 Primero: ¿qué problema resuelven las variables?

Imagina que usas el mismo azul (`#2563eb`) en 40 lugares de tu CSS: botones, enlaces, títulos, bordes... Un día tu jefe dice "cámbialo a verde". Tendrías que buscar y reemplazar **40 veces**, rezando por no olvidar ninguno. 😱

Las **variables CSS** resuelven esto: guardas el color **una vez** con un nombre, y lo usas por referencia. Para cambiarlo, editas **un solo lugar**.

### La metáfora del interruptor central 🎛️

Es como tener todas las luces de la casa conectadas a **un solo interruptor maestro**. En vez de apagar 40 lámparas una por una, mueves un interruptor y todas cambian a la vez. Las variables son ese interruptor central de tu diseño.

> Esto encaja con el objetivo del Nivel 2: **reutilización**. Escribir un valor una vez y usarlo en mil sitios. Es la diferencia entre copiar-pegar (frágil) y tener un sistema (sólido). ♻️

---

## 1. 🏷️ ¿Qué es una variable CSS?

Una variable es un **valor con nombre** que guardas para reutilizar. Piensa en una etiqueta: en vez de repetir el valor, usas su nombre.

### La metáfora del frasco etiquetado 🫙

Imagina frascos en una cocina con etiquetas: "azúcar", "sal", "café". No describes el contenido cada vez; dices el nombre del frasco. Una variable CSS es eso: un frasco etiquetado que guarda un color, un tamaño, lo que sea. Dices su nombre y CSS sabe qué hay dentro.

---

## 2. ✍️ Cómo crearlas y usarlas

Son dos pasos: **declarar** (crear el frasco) y **usar** (sacar su contenido).

### Declarar una variable

Se hace dentro de un selector, con el prefijo `--` (dos guiones):

```css
:root {
  --color-principal: #2563eb;
  --espaciado: 16px;
}
```

- **`:root`** → es el selector que representa **toda la página** (la raíz). Variables declaradas aquí están disponibles en _todo_ el sitio. Es el lugar habitual para las variables globales.
- **`--color-principal`** → el nombre de la variable. Siempre empieza con `--`.
- **`#2563eb`** → el valor guardado.

### Usar una variable

Con la función `var()`:

```css
.boton {
  background-color: var(--color-principal);
  padding: var(--espaciado);
}
```

`var(--color-principal)` significa "trae lo que está guardado en esa variable".

```mermaid
flowchart LR
    A[":root define --color-principal: azul"] --> B["var(--color-principal) lo usa en el boton"]
    A --> C["var(--color-principal) lo usa en el enlace"]
    A --> D["Cambias el valor UNA vez = cambian todos"]
```

> **El momento mágico:** cambia `--color-principal` a verde en `:root`, y **todos** los elementos que lo usan se vuelven verdes al instante. Un solo cambio, efecto global. Ese es todo el punto. 🪄

---

## 3. 🌐 Scope — dónde vive cada variable

"Scope" (alcance) significa **en qué parte de la página existe** una variable. Hay dos casos:

```mermaid
flowchart TD
    A["Scope de una variable"] --> B["Global: en :root, disponible en TODA la pagina"]
    A --> C["Local: en un selector, solo dentro de ESE elemento y sus hijos"]
```

### Variables globales (en `:root`)

Declaradas en `:root`, viven en toda la página. Cualquier elemento las puede usar.

```css
:root {
  --color-texto: #333;   /* disponible en todos lados */
}
```

### Variables locales (en un selector)

Declaradas dentro de un selector específico, solo existen **dentro de ese elemento y sus hijos**.

```css
.tarjeta {
  --color-fondo: white;            /* solo vive dentro de .tarjeta */
  background-color: var(--color-fondo);
}
```

Fuera de `.tarjeta`, esa variable no existe.

### La metáfora de la casa y las habitaciones 🏠

- Una variable **global** (`:root`) es como una **regla de toda la casa**: "en esta casa no se fuma". Aplica en todas las habitaciones.
- Una variable **local** es como una **regla de una sola habitación**: "en mi cuarto se guardan los zapatos en la puerta". Solo aplica ahí dentro.

> **Por qué importa el scope:** te permite tener un valor general para todo el sitio, pero **sobrescribirlo** en una zona concreta cuando lo necesites. Por ejemplo, un color de fondo general, pero distinto dentro de una tarjeta especial. Flexibilidad ordenada. ✅

---

## 4. 🛟 Fallback — el valor de respaldo

¿Qué pasa si usas una variable que **no existe** o no se definió? Para evitar que algo se rompa, `var()` acepta un **segundo valor**: un respaldo (_fallback_).

```css
.boton {
  background-color: var(--color-principal, blue);
}
```

Esto dice: _"usa `--color-principal`; pero si no existe, usa `blue`"_.

```mermaid
flowchart TD
    A["var(--color-principal, blue)"] --> B["Si la variable existe: usa su valor"]
    A --> C["Si NO existe: usa blue (el respaldo)"]
```

### La metáfora del plan B 🎒

El fallback es como salir de casa con un paraguas en la mochila por si llueve. Esperas que haga sol (la variable existe), pero si llueve (no existe), tienes el respaldo listo. Tu diseño nunca queda "a la intemperie" sin estilo.

> **Cuándo es útil:** en proyectos grandes, o cuando no estás 100% seguro de que una variable esté definida. El fallback evita sorpresas feas. Es una red de seguridad barata.

---

## 5. 🌙 Dark Mode con `prefers-color-scheme`

Ahora la parte divertida. Muchos usuarios prefieren el **modo oscuro** (fondos oscuros, texto claro) para descansar la vista. ¿Cómo detectamos qué prefiere cada quien?

Con una media query especial: **`prefers-color-scheme`**. Detecta si el usuario tiene su dispositivo configurado en modo claro u oscuro, y aplica estilos en consecuencia.

```css
/* Estilos base: modo claro */
:root {
  --fondo: white;
  --texto: #1a1a1a;
}

/* Si el usuario prefiere modo oscuro: */
@media (prefers-color-scheme: dark) {
  :root {
    --fondo: #1a1a1a;
    --texto: #f5f5f5;
  }
}

/* El resto del CSS usa las variables y funciona en ambos modos */
body {
  background-color: var(--fondo);
  color: var(--texto);
}
```

```mermaid
flowchart TD
    A["El sistema del usuario esta en..."] --> B["Modo claro: fondo blanco, texto oscuro"]
    A --> C["Modo oscuro: fondo oscuro, texto claro"]
    B --> D["Las variables cambian, el resto del CSS no se toca"]
    C --> D
```

### La magia de combinar variables + dark mode

¿Ves lo elegante que es? **No reescribes todo tu CSS** para el modo oscuro. Solo **cambias los valores de las variables** dentro de la media query. Todo lo demás (botones, tarjetas, textos) ya usa esas variables, así que se adapta solo.

### La metáfora de las gafas de sol 🕶️

Las variables son como ponerle a tu casa unas luces regulables. `prefers-color-scheme` detecta si es de día o de noche y ajusta la intensidad. La casa (tu HTML) no cambia ni un mueble: solo cambia la _iluminación_. Mismo diseño, dos ambientes.

> **Por qué esto es nivel profesional:** un sitio que respeta la preferencia de modo oscuro del usuario se siente cuidado y moderno. Y gracias a las variables, lograrlo cuesta apenas unas líneas. Es el ejemplo perfecto de por qué las variables valen tanto la pena. 🌗

---

## 🛠️ Todo junto: un sistema de color con dark mode

Apliquemos el módulo completo:

```css
:root {
  --color-principal: #2563eb;
  --fondo: #ffffff;
  --texto: #1a1a1a;
  --tarjeta: #f3f4f6;
  --espaciado: 16px;
  --radio: 12px;
}

@media (prefers-color-scheme: dark) {
  :root {
    --fondo: #111827;
    --texto: #f9fafb;
    --tarjeta: #1f2937;
  }
}

body {
  background-color: var(--fondo);
  color: var(--texto);
}

.tarjeta {
  background-color: var(--tarjeta, #eee);   /* con fallback */
  padding: var(--espaciado);
  border-radius: var(--radio);
}

.boton {
  background-color: var(--color-principal);
  color: white;
  padding: var(--espaciado);
  border-radius: var(--radio);
}
```

Resultado: un sistema de diseño completo donde los colores, espaciados y bordes viven en variables. Cambia automáticamente a modo oscuro según el usuario, y para reajustar cualquier valor del sitio entero solo tocas una línea en `:root`. **Eso es construir como profesional.** 🎉

---

## 🧗 Filosofía del módulo

1. **Define una vez, usa mil veces.** Cada valor que repitas (colores, espaciados, radios) es candidato a ser variable. Tu yo del futuro te lo agradecerá cuando tengas que cambiar algo.
2. **`:root` es tu panel de control.** Pon ahí las variables globales del sitio. Es el lugar donde "vive" la identidad visual de tu proyecto.
3. **El dark mode casi se hace solo.** Con variables bien puestas, el modo oscuro son unas pocas líneas. Es la recompensa de haber organizado bien.
4. **Pruébalo cambiando tu sistema.** Cambia tu computadora o celular a modo oscuro y recarga la página: verás el cambio en vivo. Con **F12** también puedes simularlo. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Variable CSS|Un valor con nombre, reutilizable (`--nombre`)|
|`:root`|La raíz: variables globales para toda la página|
|`var(--nombre)`|Trae el valor guardado en la variable|
|Scope global|Variable en `:root`, vive en todo el sitio|
|Scope local|Variable en un selector, vive solo ahí dentro|
|Fallback|Valor de respaldo: `var(--x, respaldo)`|
|`prefers-color-scheme`|Detecta si el usuario quiere modo claro u oscuro|
|Dark mode + variables|Solo cambias las variables, no todo el CSS|

---

**Siguiente paso sugerido:** copia el sistema de color completo, ábrelo en el navegador y cambia tu sistema operativo a modo oscuro (o usa **F12** para simularlo). Verás la página transformarse sola. Luego cambia `--color-principal` a otro color en `:root` y observa cómo botones y acentos cambian todos a la vez. 🌙