# 🧩 MÓDULO 14 — Accesibilidad Visual

> Una página profesional no es solo bonita: es **usable por todas las personas**, incluidas las que ven distinto, navegan con teclado o usan pantalla táctil. Este módulo te enseña a no dejar a nadie afuera. Es lo que separa un trabajo "que funciona" de uno _bien hecho_. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["1. Por que importa la accesibilidad"] --> B["2. Focus visible - ver donde estas"]
    B --> C["3. Contraste - que se lea"]
    C --> D["4. Tamanos minimos - que se pueda tocar"]
    D --> E["5. Hover vs touch - mouse o dedo"]
    E --> F["6. Reduced motion - respetar el movimiento"]
```

---

## 🤔 Primero: ¿qué es la accesibilidad y por qué importa?

**Accesibilidad** (a veces escrita "a11y") significa diseñar para que **cualquier persona pueda usar tu página**, sin importar cómo vea, se mueva o navegue.

### La metáfora de la rampa 🛞

Un edificio con solo escaleras deja afuera a quien usa silla de ruedas. Una **rampa** no le quita nada a los demás (todos pueden usarla) y permite entrar a quien no podía. La accesibilidad en la web son esas rampas: pequeños cuidados que no estorban a nadie y abren la puerta a muchos.

> **No es un "extra" ni caridad:** es parte del trabajo bien hecho. Muchas personas navegan con teclado, con lectores de pantalla, con poca visión, o desde un celular bajo el sol. Diseñar pensando en ellas mejora la experiencia _para todos_. Y en muchos lugares, además, es la ley. ♿

---

## 2. 🎯 Focus visible — ver dónde estás

¿Recuerdas el `:focus` del Módulo 6? Mucha gente **navega con el teclado** (con la tecla Tab), no con el mouse: personas con discapacidad motriz, usuarios avanzados, o cuando el mouse falla. Para ellas, el indicador de foco es **esencial**: es lo único que les dice "estás aquí".

```css
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 2px;
}
```

### El error gravísimo que NO debes cometer

Muchos principiantes ven el borde de foco (ese contorno azul) y lo quitan porque "se ve feo":

```css
*:focus { outline: none; }   /* ❌ NUNCA hagas esto solo */
```

Esto deja a quien navega con teclado **completamente perdido**: es como apagarle la linterna en un cuarto oscuro. No sabe dónde está parado.

### La metáfora del cursor del cine 🎬🔦

Imagina buscar tu asiento en un cine a oscuras. El acomodador te alumbra con una linterna para que veas dónde pisar. El `:focus` es esa linterna para quien navega con teclado: le muestra exactamente dónde está. Apagarla los deja a ciegas.

```mermaid
flowchart LR
    A["Usuario presiona Tab"] --> B["El foco salta al siguiente elemento"]
    B --> C["focus visible lo resalta: el usuario VE donde esta"]
```

> **La solución correcta:** si el contorno por defecto no te gusta, **no lo elimines: cámbialo** por uno bonito con `:focus-visible`. `:focus-visible` es inteligente: muestra el contorno solo cuando se navega con teclado, no al hacer clic con mouse. Lo mejor de ambos mundos. ✅

---

## 3. 🌗 Contraste — que el texto se lea

Ya tocamos contraste en el Módulo 2, pero aquí va en serio. El **contraste** es la diferencia de luminosidad entre el texto y su fondo. Sin suficiente contraste, mucha gente simplemente **no puede leer**.

### Quién lo necesita

- Personas con baja visión.
- Cualquiera mirando el celular **bajo el sol** (¡le pasa a todos!).
- Pantallas viejas o de baja calidad.

```mermaid
flowchart LR
    A["Texto gris claro sobre blanco"] --> B["MAL: muchos no lo leen"]
    C["Texto oscuro sobre blanco"] --> D["BIEN: legible para todos"]
```

### La metáfora del marcador sobre papeles 🖍️

Escribir con marcador amarillo sobre papel blanco: tú que lo escribiste quizá lo adivinas, pero para otros es invisible. Ahora con marcador negro: cualquiera lo lee, de lejos, con mala luz, sin esfuerzo. El contraste es asegurar que tu texto sea ese marcador negro.

> **La regla concreta (WCAG):** existe un estándar internacional que mide el contraste. Para texto normal se recomienda una proporción de al menos **4.5:1**. No tienes que calcularlo a mano: hay verificadores de contraste gratis en línea y **DevTools (F12) te lo muestra** al inspeccionar un texto. Si te avisa que el contraste es bajo, súbelo. 📏

> **Truco práctico:** evita el gris clarito para texto importante. Y no te fíes solo de tu monitor (suele ser bueno): lo que tú ves nítido, otros con peor pantalla o vista no lo ven.

---

## 4. 👆 Tamaños mínimos — que se pueda tocar

En un celular, los botones y enlaces se tocan **con el dedo**, no con la precisión de un cursor. Si son muy pequeños, la gente falla, toca el botón equivocado, se frustra.

La recomendación: las zonas tocables deben medir al menos **44x44 píxeles** (aprox. el tamaño de la yema de un dedo).

```css
.boton {
  min-height: 44px;
  min-width: 44px;
  padding: 12px 20px;
}
```

### La metáfora de los botones del ascensor 🛗

Imagina botones de ascensor del tamaño de una cabeza de alfiler: imposible acertar, sobre todo con prisa o si tu pulso no es firme. Los botones reales son grandes y separados a propósito. Tus botones táctiles deben ser igual: **grandes y con espacio entre ellos** para que el dedo no falle.

```mermaid
flowchart LR
    A["Boton diminuto"] --> B["Dificil de tocar, se falla"]
    C["Boton de 44px o mas"] --> D["Facil de tocar, sin errores"]
```

> **Bonus — espacio entre objetivos:** además del tamaño, deja **separación** entre botones (con `gap` o `margin`). Dos botones grandes pero pegados siguen causando toques erróneos. Tamaño _y_ aire.

---

## 5. 🖱️ Hover vs touch — mouse o dedo

Aquí hay una trampa que atrapa a muchos. El `:hover` (Módulo 6) **solo existe con un mouse**. En una pantalla táctil **no hay "pasar por encima"**: o tocas, o no tocas. No hay estado intermedio.

```mermaid
flowchart TD
    A["Computadora con mouse"] --> B["Hay :hover: el cursor pasa por encima"]
    C["Celular o tablet tactil"] --> D["NO hay hover: solo toque directo"]
```

### El problema

Si pones información **importante** que solo aparece con `:hover` (un menú, un texto clave, un botón oculto), los usuarios de móvil **nunca la verán**. Quedó escondida tras un gesto que en sus pantallas no existe.

### La metáfora del timbre que no suena 🔔

Es como poner un timbre que solo funciona si pasas la mano cerca sin tocarlo. Para quien tiene esa tecnología, genial. Pero quien solo puede _tocar_ el timbre, se queda en la puerta sin poder llamar. No lo dejes afuera.

> **La regla:** el `:hover` debe ser una **mejora opcional**, nunca la única forma de acceder a algo. Si algo es importante, debe verse o alcanzarse **también con un toque/clic directo**. El hover añade un detalle agradable en escritorio; jamás esconde lo esencial.

> **Cómo distinguirlos:** existe `@media (hover: hover)` para aplicar efectos hover **solo** en dispositivos que de verdad tienen mouse, evitando comportamientos raros en táctiles. Útil para los efectos puramente decorativos.

---

## 6. 🎢 Reduced motion — respetar a quien le molesta el movimiento

¿Recuerdas las animaciones del Módulo 13? Para algunas personas, el movimiento en pantalla causa **mareo, náuseas o dolor de cabeza** (por trastornos vestibulares, migrañas, etc.). El movimiento que a ti te encanta, a ellas las enferma.

Por suerte, muchos sistemas tienen una opción de "reducir movimiento", y CSS puede **detectarla y respetarla**:

```css
/* Animaciones normales para quien las disfruta */
.tarjeta {
  transition: transform 0.3s ease;
}

/* Si el usuario pidio reducir movimiento, las quitamos o suavizamos */
@media (prefers-reduced-motion: reduce) {
  .tarjeta {
    transition: none;
  }
  * {
    animation: none !important;
  }
}
```

```mermaid
flowchart TD
    A["El usuario configuro su dispositivo..."] --> B["Movimiento normal: animaciones completas"]
    A --> C["Reducir movimiento: animaciones quitadas o suavizadas"]
```

### La metáfora del volumen 🔊

Igual que bajas el volumen cuando alguien tiene jaqueca, `prefers-reduced-motion` "baja el volumen" del movimiento para quien lo necesita. No eliminas la fiesta para todos: solo la ajustas para quien te lo pide.

> **Por qué es de nivel profesional:** respetar esta preferencia es discreto pero revela cuidado real por las personas. Cuesta unas pocas líneas y puede ahorrarle un mal rato a alguien. Los buenos productos lo incluyen siempre. 💙

---

## 🛠️ Todo junto: componentes accesibles

Apliquemos el módulo completo:

```css
.boton {
  min-height: 44px;                       /* tocable con el dedo */
  padding: 12px 24px;
  background-color: #1d4ed8;
  color: #ffffff;                          /* alto contraste con el azul */
  border: none;
  border-radius: 8px;
  transition: background-color 0.2s ease;
}

/* hover solo donde hay mouse, y como mejora, no como necesidad */
@media (hover: hover) {
  .boton:hover {
    background-color: #1e40af;
  }
}

/* foco visible y claro para quien usa teclado */
.boton:focus-visible {
  outline: 3px solid #93c5fd;
  outline-offset: 2px;
}

/* respeto a quien prefiere menos movimiento */
@media (prefers-reduced-motion: reduce) {
  .boton { transition: none; }
}
```

Resultado: un botón que **cualquiera** puede usar bien: con el dedo (tamaño 44px), con el teclado (foco visible), con buena legibilidad (contraste alto), con hover solo donde tiene sentido, y sin movimiento para quien lo pidió. **Eso es un componente verdaderamente profesional.** 🎉

---

## 🧗 Filosofía del módulo

1. **Accesible = mejor para todos.** Estas prácticas no son solo "para personas con discapacidad". Botones grandes, buen contraste y foco claro hacen tu página mejor para _cualquiera_, en cualquier situación.
2. **Nunca quites el foco sin reemplazarlo.** Es el error más dañino y el más común. Si no te gusta el contorno, estilízalo; no lo apagues.
3. **El hover no es para todos.** Lo importante debe alcanzarse con un toque directo. El hover es la guinda, no el pastel.
4. **Pruébalo de verdad.** Navega tu página **solo con la tecla Tab** (sin tocar el mouse) y verás de inmediato si el foco se entiende. Mira el contraste con **F12**. Cambia tu sistema a "reducir movimiento". Vivir la experiencia enseña más que cualquier teoría. 🔍

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|Accesibilidad|Que todos puedan usar tu página (la rampa)|
|`:focus-visible`|El foco visible para quien usa teclado (la linterna)|
|No quitar `outline`|Estilízalo, nunca lo elimines a secas|
|Contraste|Texto y fondo bien distintos (mínimo 4.5:1)|
|Tamaños mínimos|Zonas tocables de al menos 44x44px|
|Hover vs touch|El hover no existe en táctil; no escondas lo importante|
|`@media (hover: hover)`|Aplica hover solo donde hay mouse|
|`prefers-reduced-motion`|Reduce animaciones para quien lo necesita|

---

**Siguiente paso sugerido:** abre cualquier página que hayas hecho y **guarda el mouse**: navega solo con la tecla **Tab**. ¿Ves claramente dónde estás en cada salto? Si no, ahí tienes trabajo. Luego, con **F12**, inspecciona un texto y revisa el indicador de contraste. Estas dos pruebas de un minuto revelan casi todos los problemas de accesibilidad. ♿