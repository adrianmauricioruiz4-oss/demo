# DESIGN.md — Sistema de diseño

Instrucciones para aplicar la estética a toda la aplicación. **Vinculante.** Si algo no está aquí, no se inventa: se pregunta.

---

## Archivos

```
src/main/resources/static/css/design-system.css   ← hoja de estilos, no modificar sin motivo
src/main/resources/static/components.html          ← referencia visual de todas las clases
```

Cargar la fuente y la hoja en este orden en cada página:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="/css/design-system.css">
```

Antes de producción, servir Inter en local en vez de desde Google Fonts.

---

## Regla principal

**Usar las clases existentes. No escribir CSS nuevo.**

Si una pantalla parece necesitar un componente que no está en `components.html`, el orden es:

1. Componer con las clases que ya existen
2. Si de verdad no se puede, añadir la clase nueva a `design-system.css` usando solo tokens (`var(--…)`), nunca valores literales
3. Añadir un ejemplo del componente nuevo a `components.html`

Nunca estilos en línea salvo para posicionamiento puntual (`margin-top`, `max-width`).

---

## Los cinco principios

**1. Un solo botón primario por pantalla.** Todo lo demás es `.btn--secondary` o `.btn--quiet`. Si hay dos negros, la pantalla no tiene una acción clara.

**2. El estado nunca se comunica solo con color.** Cada estado lleva su forma: `.mark--dot` (trabajando), `.mark--bars` (pausa), `.mark--ring` (fuera). Siempre acompañado de texto.

**3. La separación se hace con filetes, contornos y ritmo — nunca con fondos.** Solo hay tres mecanismos permitidos:

| Mecanismo | Clase | Cuándo |
|---|---|---|
| Filete a sangre | `.divider`, `.section` | Separar secciones de una página |
| Contorno de 1px | `.panel` | Agrupar contenido relacionado |
| Filete vertical | `.metrics`, `.state`, `.notice` | Datos en paralelo y acentos de estado |

**La página es blanca. No hay fondo gris, no hay tarjetas flotantes, no hay sombras** salvo en capas realmente flotantes (`.modal`, `.toast`), que usan `--shadow-float`. El token `--wash` existe solo para el hover de fila de tabla y la tecla pulsada del teclado numérico: no usarlo como fondo de contenedor.

**4. Nada por debajo de 14px, ningún gris más claro que `--ink-3`.** Los tres tokens de texto superan 4.5:1 sobre blanco. No introducir grises nuevos.

**5. Objetivo táctil mínimo de 48px.** Todos los botones ya lo cumplen. Si se crea un control nuevo, respetarlo.

---

## Reparto de pantallas

### PWA empleado (`/app`)

Máxima simplicidad. Seis elementos por pantalla como máximo.

| Zona | Clases |
|---|---|
| Login | `.pinpad`, `.pin-display`, `.pin-dot` |
| Estado actual | `.status-block--{working\|paused\|out}` + `.status-line` + `.figure` |
| Acción | `.btn--primary.btn--hero` + `.btn--secondary.btn--block` |
| Mis fichajes | `.timeline`, `.timeline-item` |

Reglas específicas:
- La hora del reloj **no** aparece: el móvil ya la muestra.
- El número grande es el tiempo acumulado, no la hora.
- En estado `paused`, el único botón es "Volver al trabajo". Añadir la nota: *"Para fichar la salida, primero termina la pausa"*.

### Panel admin (`/admin`)

Densidad media. Puede mostrar tablas y varias métricas.

| Zona | Clases |
|---|---|
| Navegación | `.topbar` |
| Cabecera | `h2` + `.btn--primary` |
| Incidencias | `.notice--alert` con `.notice-action` |
| Métricas | `.grid-3` + `.tile` |
| Plantilla | `.table` |
| Correcciones | `.modal` + `.field` |
| Sin datos | `.empty` |

Reglas específicas:
- Las incidencias van **arriba**, antes de las métricas. Nunca escondidas en una fila de la tabla.
- Las acciones son `<button>` reales, nunca `<span>` con aspecto de botón.
- La tabla lleva `<th scope="col">`. La cabecera aparece una sola vez, no repetida por fila.
- **Cada `<td>` lleva `data-label`** con el nombre de su columna. Es lo que permite que la tabla colapse a bloques legibles por debajo de 720px.
- **Cada `<td>` necesita `data-label`.** En móvil la cabecera desaparece y ese atributo es lo único que da contexto a la celda:

```html
<td data-label="Entrada">12:04</td>
```

Sin `data-label`, en móvil se ve una columna de números sueltos sin saber qué son. Es obligatorio.

---

## Lenguaje de la interfaz

- **Frase capitalizada siempre.** "Fichar salida", no "FICHAR SALIDA" ni "Fichar Salida".
- **Verbo primero en las acciones.** "Corregir fichaje", no "Corrección de fichaje".
- **Decir qué pasa, no cómo se llama la función.** "Hacer una pausa", no "Iniciar PAUSA_INICIO".
- **Los errores explican y proponen.** "Ya existe un empleado con este NIF", no "Error de validación".
- **Sin signos de exclamación, sin "por favor", sin "correctamente".**
- **Sin emoji.** Nunca, en ninguna pantalla.

---

## Movimiento

El sistema define tres duraciones y dos curvas. Usar solo esas.

| Token | Uso |
|---|---|
| `--t-fast` (90ms) | Respuesta al pulsar. Siempre más rápida que el hover |
| `--t-base` (200ms) | Hover, cambios de color, foco |
| `--t-slow` (320ms) | Entradas de modales, avisos y confirmaciones |

Reglas:

- **Al pulsar, el elemento baja y se encoge.** Nunca al revés.
- **La pulsación responde más rápido que el hover.** Es lo que hace que se sienta inmediata.
- **Nada se mueve sin motivo.** El único bucle infinito permitido es el latido del punto de "trabajando" y los esqueletos de carga.
- **`prefers-reduced-motion` ya está respetado** en la hoja. No anularlo.

Clases de estado que se aplican por JS:

| Clase | Cuándo |
|---|---|
| `.btn--loading` | Petición en curso. Bloquea el botón |
| `.btn--confirmed` | Respuesta correcta. Quitar al terminar |
| `.pin-display--error` | PIN incorrecto |
| `.toast--leaving` | Antes de eliminar el aviso del DOM |

---

## Carga de datos

Nunca dejar una pantalla en blanco ni un spinner a pantalla completa. Usar `.skeleton` con la forma aproximada del contenido que va a llegar:

```html
<div class="skeleton skeleton--title"></div>
<div class="skeleton skeleton--figure"></div>
<div class="skeleton skeleton--row"></div>
```

---

## Movimiento

Tres duraciones y tres curvas, en tokens. No usar valores literales.

| Token | Uso |
|---|---|
| `--t-1` 110ms | Cambios de color, pulsación |
| `--t-2` 220ms | Sombras, entradas de elemento |
| `--t-3` 380ms | Modales, toasts, confirmaciones |
| `--ease` | Cambios de color y estado |
| `--ease-out` | Entradas y elevación |
| `--ease-spring` | Solo modal, toast y confirmación de fichaje |

Reglas:

- **La pulsación va más rápida que el hover** (60ms frente a 110ms). Es lo que hace que un botón se sienta físico.
- **El hover solo dentro de `@media (hover: hover)`.** En táctil los estados de hover se quedan pegados tras el toque.
- **Un único elemento animado en reposo**: el punto verde de `.status-block--working`. Nada más parpadea, gira ni se mueve solo.
- **Toda operación de red muestra estado**: `.btn--loading` en el botón, `.skeleton` en la zona de datos. Nunca una pantalla en blanco ni un botón que no responde.
- `@media (prefers-reduced-motion: reduce)` ya está implementado globalmente. No anularlo.

### Retroalimentación tras una acción

| Situación | Componente |
|---|---|
| Fichaje registrado (pantalla completa) | `.confirm` con `.confirm-check` |
| Confirmación breve | `.toast` |
| Error de validación en formulario | `.error-text` con `aria-invalid` |
| PIN incorrecto | `.pin-display--error` |
| Incidencia persistente | `.notice--alert` |

---

## Prohibiciones

No usar en ningún caso:

- Fuentes monoespaciadas
- Texto en mayúsculas con `letter-spacing` amplio
- Gradientes de color, desenfoques, brillos, sombras de colores
- Sombras fuera de los tokens `--lift-1/2/3`
- Bordes en cada elemento (solo tablas y campos de formulario)
- Colores fuera de los tokens
- Iconos ilustrativos o decorativos
- Duraciones o curvas de animación fuera de los tokens
- Animaciones en bucle salvo el latido de estado y los esqueletos
- `localStorage` o `sessionStorage`
- Frameworks CSS (Bootstrap, Tailwind). El proyecto es vanilla.

---

## Accesibilidad — mínimos no negociables

- `<html lang="es">` en todas las páginas
- Todo `<input>` con su `<label class="label" for="…">`
- Errores con `aria-invalid="true"` y `.error-text` asociado
- Avisos dinámicos con `role="status"`
- Foco visible: ya lo aporta `:focus-visible`, no anularlo nunca
- Jerarquía de encabezados sin saltos (`h1` → `h2` → `h3`)
- Botones solo de icono con `aria-label`
- La app debe ser usable entera con teclado

---

## Portabilidad

Este sistema está pensado para reutilizarse en otras aplicaciones. Por eso:

- Los tokens tienen nombres neutros (`--ink`, `--line`, `--ok`), no de dominio
- Ninguna clase menciona fichajes, jornadas ni empleados salvo `.status-block--*`
- Al arrancar un proyecto nuevo, se copia `design-system.css` tal cual y solo se cambia el contenido

Si se añade una clase específica de este dominio, marcarla con un comentario para saber que no viaja al siguiente proyecto.
