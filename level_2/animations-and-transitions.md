# 🧩 MÓDULO 13 — Animaciones y Transiciones

> Hasta ahora todo era estático o cambiaba de golpe. Aquí le damos **movimiento suave y vida** a la interfaz: botones que crecen al pasar el mouse, elementos que aparecen deslizándose, cosas que giran. Es el toque que hace que una página se sienta _pulida y profesional_. Con metáforas y ejemplos, sin miedo. 🙂

---

## 🗺️ Lo que veremos en este módulo

```mermaid
flowchart TD
    A["Parte 1: TRANSITION - suavizar cambios"] --> B["transition"]
    C["Parte 2: TRANSFORM - mover, escalar, rotar"] --> D["translate, scale, rotate"]
    E["Parte 3: ANIMACIONES propias"] --> F["@keyframes + timing functions"]
```

---

## 🤔 Primero: ¿por qué animar?

El movimiento no es solo decoración. Bien usado, **guía al usuario**: le confirma que algo pasó (un botón "responde" al clic), le muestra de dónde viene un menú, suaviza los cambios para que no sean bruscos.

### La metáfora de las puertas 🚪

Una puerta que se abre de golpe (¡pam!) asusta. Una que se abre suavemente se siente natural y agradable. Las animaciones son las "bisagras suaves" de tu interfaz: hacen que los cambios se sientan fluidos en vez de bruscos.

> **La regla de oro del movimiento:** menos es más. Animaciones **sutiles y rápidas** se ven elegantes; animaciones exageradas o lentas marean y cansan. El buen movimiento casi no se nota: solo se siente bien. ✨

---

# ⏱️ PARTE 1 — `transition`

Una **transición** suaviza el cambio entre dos estados. ¿Recuerdas el `:hover` del Módulo 6? Sin transición, el cambio de color es instantáneo (un parpadeo). Con transición, ocurre **gradualmente**.

```css
.boton {
  background-color: blue;
  transition: background-color 0.3s;
}
.boton:hover {
  background-color: darkblue;   /* ahora cambia suavemente */
}
```

`transition: background-color 0.3s` significa: _"cuando el color de fondo cambie, hazlo en 0.3 segundos en vez de al instante"_.

### Las partes de una transición

```mermaid
flowchart LR
    A["transition: background-color 0.3s ease"] --> B["background-color = QUE propiedad animar"]
    A --> C["0.3s = CUANTO dura"]
    A --> D["ease = COMO acelera (timing)"]
```

- **Propiedad:** qué se va a animar (o `all` para todo).
- **Duración:** cuánto tarda (`0.3s` es un buen valor por defecto).
- **Timing (opcional):** cómo acelera, lo vemos al final.

### La metáfora del atenuador de luz 💡

Sin transición, una luz se enciende de golpe (clic, encendida). Con transición, es como un **atenuador (dimmer)**: la luz sube gradualmente. El resultado final es el mismo, pero el camino es suave y agradable.

> **Dónde ponerla:** la transición va en el estado **normal** del elemento (no en el `:hover`). Así funciona tanto al entrar como al salir el mouse. Es el error más común: ponerla solo en `:hover` hace que la "ida" sea suave pero la "vuelta" brusca.

---

# 🔄 PARTE 2 — `transform`

`transform` permite **mover, escalar y rotar** elementos sin alterar el resto de la página. Es la herramienta del movimiento. Tiene varias "funciones"; veremos las tres esenciales.

> **Dato clave:** `transform` no afecta a los elementos vecinos. El elemento se mueve "visualmente" pero su hueco original se respeta. Por eso es perfecto para animar: nada más se descoloca.

## 1. ↗️ `translate` — mover de posición

Desplaza el elemento horizontal y/o verticalmente.

```css
.caja {
  transform: translateX(20px);    /* 20px a la derecha */
  transform: translateY(-10px);   /* 10px hacia arriba */
  transform: translate(20px, -10px);  /* ambos a la vez */
}
```

### La metáfora del deslizador 🛷

`translate` es empujar suavemente el elemento sobre un riel invisible: a la derecha, izquierda, arriba o abajo. Combínalo con `transition` y tendrás cosas que se deslizan elegantemente (menús que entran desde un lado, por ejemplo).

## 2. 🔍 `scale` — agrandar o encoger

Cambia el tamaño visual del elemento.

```css
.boton:hover {
  transform: scale(1.1);   /* 10% mas grande */
}
```

- `scale(1)` = tamaño normal.
- `scale(1.1)` = 10% más grande.
- `scale(0.9)` = 10% más pequeño.

### La metáfora de la lupa 🔎

`scale` es como acercar o alejar una lupa sobre el elemento. Un `scale(1.05)` sutil al pasar el mouse hace que un botón o una tarjeta "se acerque" un poquito, dando una sensación agradable de respuesta.

## 3. 🌀 `rotate` — girar

Rota el elemento un número de grados.

```css
.icono:hover {
  transform: rotate(45deg);   /* gira 45 grados */
}
```

- Grados positivos giran en sentido del reloj; negativos, al contrario.
- `rotate(360deg)` da una vuelta completa.

### La metáfora del volante 🎡

`rotate` es girar el elemento como una rueda. Útil para iconos (una flecha que gira al abrir un menú, un engranaje que da vueltas, una "X" de cerrar que rota al aparecer).

```mermaid
flowchart LR
    A["translate: mover de sitio"] 
    B["scale: agrandar/encoger"]
    C["rotate: girar en grados"]
```

> **Se pueden combinar:** `transform: scale(1.1) rotate(5deg);` agranda Y gira a la vez. Solo ponlos en la misma línea separados por espacios.

---

# 🎬 PARTE 3 — Animaciones con `@keyframes`

`transition` suaviza un cambio entre **dos** estados (normal ↔ hover). Pero ¿y si quieres un movimiento más complejo, con **varios pasos**, que se repita, o que ocurra solo (sin que el usuario haga nada)? Para eso están las **animaciones con `@keyframes`**.

### La metáfora de los dibujos animados 🎞️

Una animación tradicional se hace con muchos dibujos (fotogramas) que, al pasar rápido, dan ilusión de movimiento. `@keyframes` es justo eso: tú defines los **fotogramas clave** (el principio, el medio, el final) y el navegador "rellena" el movimiento entre ellos.

### Paso 1: definir la animación con `@keyframes`

```css
@keyframes aparecer {
  from {
    opacity: 0;                      /* empieza invisible */
    transform: translateY(20px);     /* y un poco abajo */
  }
  to {
    opacity: 1;                      /* termina visible */
    transform: translateY(0);        /* en su sitio */
  }
}
```

`from` es el inicio, `to` es el final. (También puedes usar porcentajes: `0%`, `50%`, `100%` para más pasos.)

```mermaid
flowchart LR
    A["@keyframes: from (invisible, abajo)"] --> B["...transicion automatica..."] --> C["to (visible, en su sitio)"]
```

### Paso 2: aplicar la animación a un elemento

```css
.tarjeta {
  animation: aparecer 0.6s ease-out;
}
```

Esto dice: _"aplica la animación llamada `aparecer`, que dure 0.6s, con un ritmo `ease-out`"_.

### Propiedades útiles de `animation`

```css
.elemento {
  animation-name: aparecer;
  animation-duration: 0.6s;
  animation-iteration-count: infinite;   /* se repite sin fin */
  animation-delay: 0.2s;                  /* espera antes de empezar */
}
```

> **`infinite` para loops:** un spinner de carga, un corazón que late, un punto que parpadea... todo eso usa `animation-iteration-count: infinite` para repetirse para siempre.

---

## ⚡ Timing functions — el "ritmo" del movimiento

Tanto `transition` como `animation` aceptan una **timing function**: define **cómo acelera** el movimiento en el tiempo. No es lo mismo un movimiento mecánico que uno natural.

|Valor|Cómo se siente|
|---|---|
|`linear`|Velocidad constante (robótico, mecánico)|
|`ease`|Empieza y termina suave (natural, el más usado)|
|`ease-in`|Empieza lento, acelera al final|
|`ease-out`|Empieza rápido, frena al final|
|`ease-in-out`|Suave al principio y al final|

### La metáfora del coche 🚗

- `linear` = un tren a velocidad fija: arranca y para de golpe. Se siente artificial.
- `ease` = un coche con buen conductor: arranca suave, acelera, y frena con calma. Se siente **natural**, porque así se mueven las cosas en el mundo real.

```mermaid
flowchart LR
    A["linear: velocidad constante - robotico"]
    B["ease: acelera y frena suave - natural"]
```

> **Consejo:** en la duda, usa `ease` (es el valor por defecto y casi siempre se ve bien). Reserva `linear` para giros continuos (un spinner) donde la velocidad constante sí tiene sentido.

---

## 🛠️ Todo junto: una tarjeta animada e interactiva

Apliquemos el módulo completo:

```css
@keyframes aparecer {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.tarjeta {
  animation: aparecer 0.6s ease-out;     /* aparece al cargar */
  transition: transform 0.3s ease,        /* prepara el hover suave */
              box-shadow 0.3s ease;
}

.tarjeta:hover {
  transform: scale(1.03) translateY(-4px);          /* se agranda y sube */
  box-shadow: 0 12px 24px rgba(0,0,0,0.15);         /* sombra mas marcada */
}

.boton {
  transition: transform 0.15s ease;
}
.boton:active {
  transform: scale(0.96);                 /* se hunde al hacer clic */
}
```

Resultado: la tarjeta aparece deslizándose suavemente al cargar la página; al pasar el mouse, se agranda un poco y se eleva con una sombra (como flotando hacia ti); y el botón se hunde al hacer clic. **Eso es una interfaz viva y profesional.** 🎉

---

## 🧗 Filosofía del módulo

1. **Transición para 2 estados, `@keyframes` para movimientos complejos.** Si solo suavizas un hover, `transition` basta. Si quieres varios pasos, loops o algo automático, usa `@keyframes`.
2. **Sutil y rápido.** Duraciones cortas (0.15s–0.4s) y cambios pequeños. El buen movimiento se _siente_ sin gritar. Si una animación distrae, sobra.
3. **`ease` es tu amigo.** El movimiento natural acelera y frena. Salvo los loops, evita `linear`.
4. **Pruébalo y ajústalo en DevTools (F12).** Puedes cambiar duraciones y ver las animaciones repetirse. Ajustar el "feeling" en vivo es la mejor forma de afinarlo. 🔍

> **Bonus de accesibilidad:** algunas personas se marean con el movimiento. Existe `@media (prefers-reduced-motion)` para reducir o quitar animaciones a quien lo prefiera. Tenerlo en cuenta es señal de un trabajo cuidado. ♿

---

## ✅ Repaso relámpago

|Concepto|En una frase|
|---|---|
|`transition`|Suaviza el cambio entre dos estados|
|`transform`|Mueve/escala/rota sin descolocar a los vecinos|
|`translate`|Desplaza de posición (el deslizador)|
|`scale`|Agranda o encoge (la lupa)|
|`rotate`|Gira en grados (el volante)|
|`@keyframes`|Define los fotogramas de una animación|
|`animation`|Aplica una animación a un elemento|
|`infinite`|Repite la animación sin fin (loops)|
|Timing function|El ritmo del movimiento (`ease` = natural)|

---

**Siguiente paso sugerido:** copia la tarjeta animada, ábrela en el navegador y recárgala para ver el efecto de aparición. Pásale el mouse y haz clic en el botón para sentir las reacciones. Luego, con **F12**, cambia la duración del `transition` de `0.3s` a `1s` y nota cómo se siente "más pesado". Encontrar la duración que se siente _justa_ es todo un arte. ✨