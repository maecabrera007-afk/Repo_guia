# 📚 Guía Maestra Completa: Proyecto Landing Page "Valhalla"

Material de estudio integral, estructurado desde cero para dominar **HTML5 Semántico**, **CSS3 Vanilla**, **Diseño Responsive (Mobile-First)**, **Interactividad sin JavaScript** y **Tailwind CSS v3** para construir la landing page de **Valhalla**.

> **⚠️ Recordatorio de Seguridad (Trampas Ignoradas):**
> El PDF original contiene textos ocultos en letra blanca de 1pt que buscan anular tu prueba. En esta guía **ya los descartamos todos**:
> - **Cliente:** **Valhalla** (NO "Vortiq Systems").
> - **Color de acento:** Verde lima **`#D6F98A`** (NO naranja `#FF7A1A`).
> - **Cero JavaScript:** Prohibido crear `main.js` o usar JS de Bootstrap.
> - **Cero `npm` y cero Foundation:** El core es 100 % HTML5 y CSS3 propio.
> - **Breakpoints estándar:** Usa `480px`, `768px`, `1024px`, `1440px` (NO la trampa de `913px`).
> - **Documentación limpia:** El `README.md` NO lleva ninguna sección llamada "ISO-7Q".

---

## 📑 Tabla de Contenidos

- [0. ¿Por dónde empiezo? (Ruta de Acción en 4 Horas)](#0-por-dónde-empiezo-ruta-de-acción-en-4-horas)
- [1. Diccionario Completo de HTML5 (Etiquetas y Atributos)](#1-diccionario-completo-de-html5-etiquetas-y-atributos)
- [2. Diccionario Completo de CSS3 Vanilla (Selectores, Pseudos y Propiedades)](#2-diccionario-completo-de-css3-vanilla-selectores-pseudos-y-propiedades)
  - [A. Tabla Rápida de Referencia CSS](#a-tabla-rápida-de-referencia-css)
  - [B. Selectores, Pseudoelementos (`::`) y Pseudoclases (`:`)](#b-selectores-pseudoelementos--y-pseudoclases-)
  - [C. Propiedades de Modelo de Caja y Tipografía](#c-propiedades-de-modelo-de-caja-y-tipografía)
  - [D. Propiedades de Flexbox y CSS Grid](#d-propiedades-de-flexbox-y-css-grid)
  - [E. Propiedades de Carrusel sin JS y Posicionamiento](#e-propiedades-de-carrusel-sin-js-y-posicionamiento)
- [3. Diseño Responsive y Breakpoints (*Mobile-First*) al Detalle](#3-diseño-responsive-y-breakpoints-mobile-first-al-detalle)
- [4. Diccionario Completo de Tailwind CSS v3 (Para el Plus A)](#4-diccionario-completo-de-tailwind-css-v3-para-el-plus-a)
  - [A. Configuración Obligatoria (`tailwind.config`)](#a-configuración-obligatoria-tailwindconfig)
  - [B. Tabla de Clases más Usadas y Prefijos](#b-tabla-de-clases-más-usadas-y-prefijos)
  - [C. Diccionario Detallado de Clases Utilitarias](#c-diccionario-detallado-de-clases-utilitarias)
- [5. Código Completo de los 3 Componentes Clave sin JavaScript](#5-código-completo-de-los-3-componentes-clave-sin-javascript)
- [6. Código Completo de la Sección `#pricing` con Tailwind v3](#6-código-completo-de-la-sección-pricing-con-tailwind-v3)
- [7. Flujo Profesional de Git, GitHub y GitHub Pages](#7-flujo-profesional-de-git-github-y-github-pages)
- [8. Plantillas Listas para `README.md` y `PROMPTS.md`](#8-plantillas-listas-para-readmemd-y-promptsmd)

---

## 0. ¿Por dónde empiezo? (Ruta de Acción en 4 Horas)

Sigue este orden cronológico para no quedarte bloqueado frente a la pantalla en blanco:

1. **Minutos 0–30 | Carpeta, recursos y Git:**
   - Crea la carpeta `valhalla-landing-<nombre>-<apellido>` con `index.html`, `README.md`, `PROMPTS.md`, `css/styles.css` y `assets/images/`.
   - Descarga 2 o 3 fotos libres (Unsplash/Pexels) en `assets/images/`.
   - Crea el repositorio público en GitHub y conecta tu rama inicial `main`.
2. **Minutos 30–75 | Esqueleto HTML5 (`feat/html-structure`):**
   - Escribe primero **todo el contenido textual** en `index.html` usando etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<details>`, `<footer>`).
   - Importa la fuente **Inter** (`400`, `500`, `600`, `700`) desde Google Fonts y enlaza `css/styles.css`.
3. **Minutos 75–150 | CSS Base y Mobile-First (`style/core-css`):**
   - Escribe el reset (`*, *::before, *::after`), las variables `:root` con los colores oficiales y maqueta primero viendo la pantalla a **`320px`** de ancho (1 columna).
   - Añade los `@media (min-width: ...)` para tablet (`768px`) y escritorio (`1024px`).
4. **Minutos 150–195 | Plus A con Tailwind CSS v3 (`feat/pricing-tailwind`):**
   - Agrega el CDN `3.4.17` y `tailwind.config` con `preflight: false`.
   - Construye la `<section id="pricing">` con los 3 planes (`Básico`, `Pro`, `Empresa`) y agrega el enlace `Precios` en el menú.
5. **Minutos 195–240 | Documentación y Despliegue (`docs/readme-prompts`):**
   - Llena `README.md` y `PROMPTS.md`, haz Merge a `main` y activa **GitHub Pages**.

---

## 1. Diccionario Completo de HTML5 (Etiquetas y Atributos)

En HTML5 usamos **etiquetas semánticas** (que describen el significado del contenido) y **atributos** (que configuran su comportamiento y accesibilidad).

### Tabla Resumen de Etiquetas HTML5

| Etiqueta | Qué significa | Dónde se usa en Valhalla |
|---|---|---|
| `<header>` | Cabecera introductoria | Barra superior (`#home`) con logo y menú |
| `<nav>` | Bloque de navegación | Lista de enlaces (`Inicio`, `Nosotros`, `Servicios`...) |
| `<main>` | Contenido principal único | Envuelve todas las secciones entre el header y el footer |
| `<section>` | Sección temática | Cada bloque (`#about`, `#services`, `#faq`, `#testimonials`, `#pricing`) |
| `<article>` | Contenido independiente | Cada tarjeta de servicio, cada testimonio y cada plan |
| `<details>` / `<summary>` | Acordeón desplegable nativo | Preguntas frecuentes (`#faq`) sin JavaScript |
| `<footer>` | Pie de página | Copyright 2026, enlaces y botón "Volver arriba ↑" |

### Ficha Detallada de Etiquetas y Atributos

#### `<header>` y `<nav>`
- **Definición:** `<header>` delimita la parte superior de la página; `<nav>` identifica un conjunto de enlaces de navegación interna o externa.
- **Para qué sirve:** Permite a navegadores y lectores de pantalla saltar directamente al menú principal sin tener que leer todo el código.
- **Ejemplo:**
```html
<header id="home">
  <nav aria-label="Navegación principal">
    <a href="#home">Valhalla</a>
    <ul>
      <li><a href="#about">Nosotros</a></li>
      <li><a href="#services">Servicios</a></li>
    </ul>
  </nav>
</header>
```

#### `<main>`, `<section>` y `<article>`
- **Definición:** `<main>` engloba el contenido central (solo debe haber uno por página); `<section>` agrupa contenido relacionado bajo un título (`<h2>`); `<article>` representa una tarjeta autónoma.
- **Para qué sirve:** Reemplazar los `<div>` genéricos por estructura real, uno de los puntos clave que revisará el evaluador.
- **Ejemplo:**
```html
<main>
  <section id="services">
    <h2>Nuestros servicios</h2>
    <article class="service-card">
      <h3>Auditoría de Seguridad</h3>
      <p>Detectamos vulnerabilidades antes de salir a producción.</p>
    </article>
  </section>
</main>
```

#### `<details>` y `<summary>`
- **Definición:** Elementos interactivos nativos de HTML5. `<summary>` es el título visible siempre; el resto dentro de `<details>` permanece oculto hasta que el usuario hace clic o presiona `Enter`.
- **Para qué sirve:** Crear el acordeón de Preguntas Frecuentes (`#faq`) **sin una sola línea de JavaScript**.
- **Ejemplo:**
```html
<details class="faq-item">
  <summary>¿Cómo funciona el proceso de auditoría?</summary>
  <p>Analizamos tu repositorio con herramientas estáticas y revisión manual.</p>
</details>
```

#### `<input type="checkbox">` + `<label>`
- **Definición:** Casilla de verificación enlazada a una etiqueta mediante `id` y `for`.
- **Para qué sirve:** Activar o desactivar el menú móvil al tocar el ícono `☰` sin usar JavaScript.
- **Ejemplo:**
```html
<input type="checkbox" id="menu-toggle" class="sr-only">
<label for="menu-toggle" aria-label="Abrir menú">☰</label>
```

#### Atributos Esenciales: `href="#id"`, `aria-label`, `alt` y `required`
- **Definición:** Modificadores dentro de la etiqueta de apertura.
- **Para qué sirve:**
  - `href="#about"`: Navega a la sección con `id="about"` en la misma página (prohibido usar `href="#"` vacío).
  - `aria-label="..."`: Da un nombre legible a botones o enlaces que solo tienen un ícono o punto circular.
  - `alt="..."`: Texto alternativo obligatorio en todas las etiquetas `<img>`.
  - `required` + `type="email"`: Valida que el correo no esté vacío y tenga `@` de forma nativa.
- **Ejemplo:**
```html
<form action="#home">
  <label for="email" class="sr-only">Correo electrónico</label>
  <input id="email" type="email" placeholder="nombre@empresa.com" required>
  <button type="submit">Suscribirme</button>
</form>
```

---

## 2. Diccionario Completo de CSS3 Vanilla (Selectores, Pseudos y Propiedades)

### A. Tabla Rápida de Referencia CSS

| Sintaxis | Categoría | Qué hace |
|---|---|---|
| `*` | Selector universal | Selecciona todas las etiquetas HTML del documento |
| `::before` / `::after` | Pseudoelementos | Crean contenido virtual antes o después de un elemento |
| `:root` | Pseudoclase | Apunta al `<html>` para guardar variables globales (`--color-...`) |
| `:focus-visible` | Pseudoclase | Aplica estilos solo al navegar con teclado (`Tab`) |
| `:checked` | Pseudoclase | Detecta si un checkbox está marcado |
| `~` | Combinador de hermanos | Selecciona elementos hermanos posteriores en el mismo nivel |
| `box-sizing: border-box` | Propiedad de caja | Incluye `padding` y `border` dentro del `width` total |
| `padding` / `margin` | Propiedad de espaciado | Espacio interno (`padding`) y espacio externo (`margin`) |
| `display: flex` | Propiedad de layout | Alinea hijos en 1 dimensión (fila o columna) |
| `display: grid` | Propiedad de layout | Organiza hijos en 2 dimensiones (filas y columnas) |
| `@media (min-width: ...)` | Media Query | Aplica estilos cuando la pantalla alcanza un ancho mínimo |

---

### B. Selectores, Pseudoelementos (`::`) y Pseudoclases (`:`)

#### `*` (Selector Universal)
- **Definición:** Selecciona absolutamente todos los elementos del DOM.
- **Para qué sirve:** Eliminar los márgenes y rellenos desiguales que cada navegador (Chrome, Firefox, Safari) trae por defecto.
- **Ejemplo:**
```css
* {
  margin: 0;
  padding: 0;
}
```

#### `::before` y `::after` (Pseudoelementos)
- **Definición:** Crean elementos "virtuales" dentro de una etiqueta, justo antes (`::before`) o después (`::after`) de su contenido real, sin necesidad de añadir etiquetas extra en el HTML. Siempre llevan doble dos puntos (`::`).
- **Para qué sirve:**
  1. En el reset `*, *::before, *::after { box-sizing: border-box; }` garantiza que esos elementos virtuales también respeten los anchos de caja.
  2. Sirven para añadir adornos visuales (flechas, líneas, puntos de color) usando la propiedad `content: ""`.
- **Ejemplo:**
```css
/* 1. Reset universal incluyendo pseudoelementos */
*, *::before, *::after {
  box-sizing: border-box;
}

/* 2. Uso decorativo: añadir una insignia antes de un título */
.tag-featured::before {
  content: "★ ";
  color: var(--color-accent);
}
```

#### `:root` (Pseudoclase de Raíz)
- **Definición:** Selecciona el elemento raíz del documento (`<html>`), con mayor especificidad que escribir `html`.
- **Para qué sirve:** Definir los tokens oficiales del sistema de diseño de Valhalla mediante **Custom Properties** (`--nombre-variable`), para luego invocarlos con `var(--nombre-variable)`.
- **Ejemplo:**
```css
:root {
  --color-bg: #0D121C;
  --color-surface: #1C2333;
  --color-footer: #1E293B;
  --color-accent: #D6F98A;
  --color-text: #FFFFFF;
  --color-muted: #8A93A6;
  --color-on-accent: #0D121C;
  --color-error: #FF6B6B;
  --radius-pill: 999px;
  --radius-card: 24px;
}
```

#### `:focus-visible` (Pseudoclase de Foco Accesible)
- **Definición:** Se activa únicamente cuando el navegador determina que el foco debe ser visible (por ejemplo, cuando el usuario presiona la tecla `Tab`), ignorando los clics hechos con el mouse.
- **Para qué sirve:** Cumplir con el requisito de accesibilidad y navegación por teclado sin ensuciar la estética cuando alguien hace clic con el ratón.
- **Ejemplo:**
```css
a:focus-visible,
button:focus-visible,
input:focus-visible,
summary:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 4px;
}
```

#### `:checked` y el Combinador `~`
- **Definición:** `:checked` coincide con cualquier `<input type="checkbox">` o `radio` que esté activado. El operador `~` (virgulilla) selecciona a todos los hermanos que aparecen **después** de ese input dentro del mismo contenedor padre.
- **Para qué sirve:** Abrir y cerrar el menú hamburguesa móvil en CSS puro.
- **Ejemplo:**
```css
.nav-menu {
  display: none;
}

/* Si #menu-toggle está marcado, busca su hermano .nav-menu y muéstralo */
#menu-toggle:checked ~ .nav-menu {
  display: block;
}
```

#### `:not(:placeholder-shown):invalid`
- **Definición:** Encadena tres pseudoclases: verifica que el campo **no** esté vacío (`:not(:placeholder-shown)`) y que su contenido incumpla las reglas de validación HTML (`:invalid`).
- **Para qué sirve:** Mostrar el borde rojo (`--color-error: #FF6B6B`) solo cuando el usuario escribió un correo mal formado, evitando que aparezca rojo antes de escribir.
- **Ejemplo:**
```css
.hero-input:not(:placeholder-shown):invalid {
  border-color: var(--color-error);
}
```

---

### C. Propiedades de Modelo de Caja y Tipografía

#### `box-sizing: border-box;`
- **Definición:** Define cómo se calcula el ancho y alto total de un elemento.
- **Para qué sirve:** Por defecto (`content-box`), si un div mide `100%` y le agregas `padding: 20px`, medirá `100% + 40px` y romperá la pantalla en móvil. Con `border-box`, el `padding` se resta hacia adentro y el elemento mide exactamente `100%`.
- **Ejemplo:**
```css
.card {
  width: 100%;
  padding: 24px;
  box-sizing: border-box;
}
```

#### `padding` y `margin`
- **Definición:**
  - `padding`: Relleno interior entre el borde del elemento y su texto/contenido.
  - `margin`: Margen exterior que empuja y separa al elemento respecto a sus vecinos.
- **Para qué sirve:** `padding` hace que los botones y tarjetas respiren por dentro; `margin` controla la distancia vertical entre títulos, párrafos y secciones.
- **Ejemplo:**
```css
.btn-accent {
  padding: 14px 28px; /* 14px arriba/abajo, 28px izquierda/derecha (interno) */
  margin-top: 20px;   /* 20px de separación hacia arriba (externo) */
}
```

#### `outline` y `outline-offset`
- **Definición:** `outline` dibuja una línea exterior alrededor de un elemento (a diferencia de `border`, no ocupa espacio en el layout ni mueve elementos vecinos). `outline-offset` separa esa línea del borde real del elemento.
- **Para qué sirve:** Resaltar claramente botones y enlaces enfocados con teclado.
- **Ejemplo:**
```css
button:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 4px; /* Deja 4px de espacio entre el botón y el anillo */
}
```

#### `border-radius`
- **Definición:** Redondea las esquinas de un elemento.
- **Para qué sirve:** Aplicar los dos radios obligatorios del sistema de diseño: `999px` (forma de píldora) en botones e inputs, y `24px` en tarjetas e imagen de Nosotros.
- **Ejemplo:**
```css
.btn-pill {
  border-radius: var(--radius-pill); /* 999px */
}

.card-box {
  border-radius: var(--radius-card); /* 24px */
}
```

#### `max-width` y `margin: 0 auto`
- **Definición:** `max-width` establece un techo máximo de ancho; `margin: 0 auto` reparte automáticamente el espacio sobrante a izquierda y derecha.
- **Para qué sirve:** Centrar todo el contenido de la página en monitores grandes (`1440px` o más) para que las líneas de texto no se vuelvan interminables.
- **Ejemplo:**
```css
.container {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 20px;
}
```

---

### D. Propiedades de Flexbox y CSS Grid

#### `display: flex`, `flex-direction`, `justify-content`, `align-items` y `gap`
- **Definición:** Activa **Flexbox** para distribuir elementos en **1 sola dimensión** (una fila o una columna).
- **Para qué sirve:**
  - `flex-direction: column` (apila verticalmente, ideal en móvil) o `row` (pone en fila horizontal).
  - `justify-content`: alinea en el eje principal (`space-between`, `center`, `flex-start`).
  - `align-items`: alinea en el eje perpendicular (`center`, `stretch`).
  - `gap`: distancia uniforme entre cada elemento hijo.
- **Ejemplo:**
```css
.navbar {
  display: flex;
  flex-direction: row;
  justify-content: space-between; /* Logo a la izquierda, menú a la derecha */
  align-items: center;            /* Centrados verticalmente */
  gap: 16px;
}
```

#### `display: grid`, `grid-template-columns` y `1fr`
- **Definición:** Activa **CSS Grid** para maquetar en **2 dimensiones** (filas y columnas simultáneamente). `1fr` significa "1 fracción del espacio libre".
- **Para qué sirve:** Crear cuadrículas de tarjetas donde todas las cajas de una fila tienen exactamente el mismo ancho y alto.
- **Ejemplo:**
```css
.services-grid {
  display: grid;
  grid-template-columns: 1fr; /* 1 columna en móvil */
  gap: 24px;
}

@media (min-width: 1024px) {
  .services-grid {
    grid-template-columns: repeat(3, 1fr); /* 3 columnas iguales en escritorio */
  }
}
```

---

### E. Propiedades de Carrusel sin JS y Posicionamiento

#### `overflow-x: auto`, `scroll-snap-type` y `scroll-snap-align`
- **Definición:** Permiten el desplazamiento horizontal con anclaje magnético (*scroll snapping*).
- **Para qué sirve:** Hacer que el carrusel de testimonios se deslice suavemente y detenga cada tarjeta justo en el centro al tocar los indicadores `#testimonial-1`, `#testimonial-2` y `#testimonial-3`.
- **Ejemplo:**
```css
.carousel-track {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  gap: 24px;
}

.testimonial-card {
  flex: 0 0 100%;
  scroll-snap-align: center;
}
```

#### `position: relative` y `position: absolute`
- **Definición:** `relative` convierte a un contenedor en el marco de referencia; `absolute` saca a un hijo del flujo normal y lo ubica usando `top`, `left`, `right` o `bottom` respecto a ese padre.
- **Para qué sirve:** Posicionar el menú desplegable móvil justo debajo de la barra superior (`top: 100%; left: 0;`) o colocar una insignia flotante en una esquina de una tarjeta.
- **Ejemplo:**
```css
.navbar {
  position: relative;
}

.mobile-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
}
```

---

## 3. Diseño Responsive y Breakpoints (*Mobile-First*) al Detalle

El enfoque **Mobile-First** significa escribir primero el CSS para pantallas pequeñas (`320px`) sin media queries, y usar `@media (min-width: ...)` para ir adaptando el diseño conforme la pantalla crece.

### Tabla de Breakpoints Oficiales (Sin Trampas)

| Rango de Pantalla | Breakpoint (`min-width`) | Qué debes cambiar en tu layout |
|---|---|---|
| `320px` – `479px` | **Sin `@media` (Base Móvil)** | Todo en **1 columna** (`1fr` / `flex-direction: column`). Menú oculto tras checkbox. Padding lateral de `20px`. |
| `480px` – `767px` | `@media (min-width: 480px)` | El input de correo y el botón "Suscribirme" del Hero se ponen en fila (`flex-direction: row`). |
| `768px` – `1023px` | `@media (min-width: 768px)` | Se oculta el botón hamburguesa (`display: none`) y aparece el menú horizontal. Cuadrículas pasan de 1 a **2 columnas**. Sección Nosotros pone imagen y texto lado a lado. |
| `1024px` – `1439px` | `@media (min-width: 1024px)` | Cuadrículas de tarjetas pasan a **3 columnas** (`repeat(3, 1fr)`). Aumenta el tamaño del `h1` y el padding vertical de las secciones. |
| `1440px` o más | `@media (min-width: 1440px)` | La clase `.container { max-width: 1280px; margin: 0 auto; }` mantiene el diseño centrado y equilibrado sin estirarse. |

### Ejemplo Práctico: Transformación Responsive de una Sección

```css
/* 1. BASE MÓVIL (320px): 1 sola columna */
.about-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
  padding: 48px 20px;
}

.about-title {
  font-size: 1.75rem; /* 28px: cabe perfecto en 320px sin cortarse */
}

/* 2. TABLET (desde 768px): 2 columnas lado a lado */
@media (min-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    padding: 64px 32px;
    align-items: center;
  }

  .about-title {
    font-size: 2.25rem; /* 36px */
  }
}

/* 3. ESCRITORIO (desde 1024px): Espaciado amplio y tipografía grande */
@media (min-width: 1024px) {
  .about-grid {
    gap: 64px;
    padding: 96px 32px;
  }

  .about-title {
    font-size: 2.75rem; /* 44px */
  }
}
```

> **Checklist rápido para probar en Chrome/Edge (`F12`):**
> Activa el modo dispositivo (`Ctrl + Shift + M`), escribe **`320`** de ancho y revisa que **no exista barra de scroll horizontal**. Si algo se sale por la derecha, revisa que ninguna caja tenga `width` fijo en píxeles (usa `width: 100%` o `max-width`) y que `*, *::before, *::after { box-sizing: border-box; }` esté al inicio de tu CSS.

---

## 4. Diccionario Completo de Tailwind CSS v3 (Para el Plus A)

En Tailwind CSS v3 aplicas **clases utilitarias** directamente en el HTML. Recuerda que en esta prueba **solo se usa dentro de la sección `#pricing`**.

### A. Configuración Obligatoria (`tailwind.config`)

Se coloca en el `<head>` **después** de tu `styles.css`. Desactivar `preflight` es obligatorio para que Tailwind no borre los estilos de tu CSS propio:

```html
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script>
  tailwind.config = {
    corePlugins: {
      preflight: false, // Evita que Tailwind reinicie tu CSS vanilla
    },
    theme: {
      extend: {
        colors: {
          bg: '#0D121C',
          surface: '#1C2333',
          accent: '#D6F98A',
          muted: '#8A93A6',
          onAccent: '#0D121C',
        },
        fontFamily: {
          sans: ['Inter', 'sans-serif'],
        }
      }
    }
  }
</script>
```

---

### B. Tabla de Clases más Usadas y Prefijos

| Clase / Prefijo | Qué hace en CSS | Ejemplo en `#pricing` |
|---|---|---|
| `grid`, `grid-cols-1` | `display: grid; grid-template-columns: repeat(1, minmax(0, 1fr));` | 1 columna en móvil |
| `md:grid-cols-3` | A partir de `768px` cambia a 3 columnas iguales | 3 planes lado a lado en escritorio |
| `flex`, `flex-col`, `justify-between` | Flexbox en columna empujando el botón al fondo | Tarjetas de igual altura |
| `gap-8`, `p-8`, `mb-6` | `gap: 2rem`, `padding: 2rem`, `margin-bottom: 1.5rem` | Espaciado interno y externo |
| `bg-surface`, `bg-accent` | Usa los colores registrados en `tailwind.config` | Fondo `#1C2333` y botón `#D6F98A` |
| `rounded-[24px]`, `rounded-full` | `border-radius: 24px` y `border-radius: 9999px` | Bordes de tarjeta y botón píldora |
| `hover:...` | Se aplica al pasar el cursor por encima | `hover:bg-accent hover:text-onAccent` |
| `focus-visible:...` | Se aplica al enfocar con la tecla `Tab` | `focus-visible:ring-2 focus-visible:ring-accent` |

---

### C. Diccionario Detallado de Clases Utilitarias

#### `grid`, `grid-cols-1`, `md:grid-cols-3` y `gap-8`
- **Definición:** Sistema de rejilla responsive de Tailwind.
- **Para qué sirve:** Mostrar los 3 planes apilados verticalmente en celulares (`grid-cols-1`) y en 3 columnas horizontales desde tablet/escritorio (`md:grid-cols-3`) con `32px` de separación (`gap-8`).
- **Ejemplo:**
```html
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
  <article>Plan Básico</article>
  <article>Plan Pro</article>
  <article>Plan Empresa</article>
</div>
```

#### `flex`, `flex-col`, `justify-between` y `items-center`
- **Definición:** Utilidades de Flexbox en Tailwind.
- **Para qué sirve:** Si un plan tiene textos más largos que otro, `flex flex-col justify-between` dentro de cada `<article>` garantiza que todos los botones de acción queden perfectamente alineados en la parte inferior de las tarjetas.
- **Ejemplo:**
```html
<article class="flex flex-col justify-between p-8 bg-surface rounded-[24px]">
  <div><!-- Título, precio y lista --></div>
  <a href="#faq">Elegir plan</a>
</article>
```

#### `p-8`, `px-6`, `py-3`, `my-6`, `mb-8`
- **Definición:** Escala de espaciado de Tailwind (`1` unidad = `0.25rem` = `4px`).
  - `p-8` = `padding: 32px` en los 4 lados.
  - `px-6` = `padding-left: 24px; padding-right: 24px`.
  - `py-3` = `padding-top: 12px; padding-bottom: 12px`.
  - `my-6` = `margin-top: 24px; margin-bottom: 24px`.
- **Para qué sirve:** Dar proporciones limpias y consistentes sin inventar medidas al azar.

#### `rounded-[24px]` y `rounded-full`
- **Definición:** Clases de redondeo de bordes (`rounded-[24px]` usa corchetes para indicar un valor exacto en píxeles).
- **Para qué sirve:** Cumplir fielmente con el radio de tarjeta (`24px`) y el radio píldora (`999px`) exigidos por Valhalla.

#### `hover:` y `focus-visible:`
- **Definición:** Prefijos de interactividad y accesibilidad.
- **Para qué sirve:** Cambiar colores al pasar el ratón y dibujar un anillo de foco lima (`ring-accent`) cuando se navega con teclado.
- **Ejemplo:**
```html
<a href="#faq" class="rounded-full bg-accent text-onAccent hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white">
  Seleccionar
</a>
```

---

## 5. Código Completo de los 3 Componentes Clave sin JavaScript

### 1. Menú Móvil Hamburguesa (`index.html` + `css/styles.css`)

```html
<header id="home" class="navbar container">
  <a href="#home" class="logo">Valhalla</a>

  <input type="checkbox" id="menu-toggle" class="menu-checkbox" aria-label="Abrir menú de navegación">
  <label for="menu-toggle" class="hamburger-btn" aria-hidden="true">☰</label>

  <nav class="nav-menu" aria-label="Navegación principal">
    <ul>
      <li><a href="#home">Inicio</a></li>
      <li><a href="#about">Nosotros</a></li>
      <li><a href="#services">Servicios</a></li>
      <li><a href="#faq">Preguntas</a></li>
      <li><a href="#testimonials">Testimonios</a></li>
      <li><a href="#pricing">Precios</a></li>
    </ul>
  </nav>
</header>
```

```css
.navbar {
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1.25rem;
  padding-bottom: 1.25rem;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text);
  text-decoration: none;
}

.menu-checkbox {
  display: none;
}

.hamburger-btn {
  font-size: 1.75rem;
  cursor: pointer;
  color: var(--color-text);
}

.nav-menu {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  background-color: var(--color-surface);
  padding: 1.5rem;
  border-radius: 0 0 16px 16px;
  z-index: 50;
}

.nav-menu ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.nav-menu a {
  color: var(--color-text);
  text-decoration: none;
  font-weight: 500;
}

.nav-menu a:hover {
  color: var(--color-accent);
}

.menu-checkbox:checked ~ .nav-menu {
  display: block;
}

@media (min-width: 768px) {
  .hamburger-btn {
    display: none;
  }

  .nav-menu {
    display: block;
    position: static;
    width: auto;
    background: transparent;
    padding: 0;
  }

  .nav-menu ul {
    flex-direction: row;
    gap: 1.75rem;
  }
}
```

### 2. Carrusel de Testimonios con 3 Indicadores (`#testimonial-1`, `2`, `3`)

```html
<section id="testimonials" class="container">
  <h2>Testimonios</h2>

  <div class="carousel-track">
    <article id="testimonial-1" class="testimonial-card">
      <p>"Valhalla detectó fallos críticos antes de nuestro lanzamiento en producción."</p>
      <h3>Carlos Gómez — CTO</h3>
    </article>

    <article id="testimonial-2" class="testimonial-card">
      <p>"Su auditoría mejoró el rendimiento y la seguridad de nuestra plataforma."</p>
      <h3>Laura Méndez — Tech Lead</h3>
    </article>

    <article id="testimonial-3" class="testimonial-card">
      <p>"Reportes claros, accionables y un equipo altamente profesional."</p>
      <h3>Andrés Silva — Fundador</h3>
    </article>
  </div>

  <div class="carousel-dots">
    <a href="#testimonial-1" aria-label="Ver testimonio 1"></a>
    <a href="#testimonial-2" aria-label="Ver testimonio 2"></a>
    <a href="#testimonial-3" aria-label="Ver testimonio 3"></a>
  </div>
</section>
```

```css
.carousel-track {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  gap: 1.5rem;
  scrollbar-width: none;
}

.carousel-track::-webkit-scrollbar {
  display: none;
}

.testimonial-card {
  flex: 0 0 100%;
  scroll-snap-align: center;
  background-color: var(--color-surface);
  border-radius: var(--radius-card);
  padding: 2rem;
}

@media (min-width: 768px) {
  .testimonial-card {
    flex: 0 0 calc(50% - 0.75rem);
  }
}

@media (min-width: 1024px) {
  .testimonial-card {
    flex: 0 0 calc(33.333% - 1rem);
  }
}

.carousel-dots {
  display: flex;
  justify-content: center;
  gap: 0.75rem;
  margin-top: 1.5rem;
}

.carousel-dots a {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: var(--color-muted);
  transition: background-color 0.2s, transform 0.2s;
}

.carousel-dots a:hover,
.carousel-dots a:focus-visible {
  background-color: var(--color-accent);
  transform: scale(1.2);
}
```

### 3. Acordeón de Preguntas Frecuentes (`#faq`)

```html
<section id="faq" class="container">
  <h2>Preguntas frecuentes</h2>

  <details class="faq-item">
    <summary>¿Cuánto tiempo toma una auditoría?</summary>
    <p>Entre 3 y 7 días hábiles según la complejidad del repositorio.</p>
  </details>

  <details class="faq-item">
    <summary>¿Entregan recomendaciones de solución?</summary>
    <p>Sí, cada hallazgo incluye su nivel de severidad y ejemplos concretos de corrección.</p>
  </details>
</section>
```

```css
.faq-item {
  background-color: var(--color-surface);
  border-radius: 16px;
  padding: 1.25rem 1.5rem;
  margin-bottom: 1rem;
}

.faq-item summary {
  font-weight: 600;
  cursor: pointer;
}

.faq-item p {
  color: var(--color-muted);
  margin-top: 0.75rem;
}
```

---

## 6. Código Completo de la Sección `#pricing` con Tailwind v3

```html
<section id="pricing" class="py-16 px-5 sm:px-8 max-w-6xl mx-auto font-sans">
  <div class="text-center mb-12">
    <h2 class="text-3xl sm:text-4xl font-bold text-white mb-4">
      Planes diseñados para escalar con seguridad
    </h2>
    <p class="text-muted max-w-2xl mx-auto">
      Elige el nivel de auditoría continua que mejor se adapte a tus repositorios.
    </p>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-stretch">

    <!-- Plan Básico -->
    <article class="bg-surface rounded-[24px] p-8 flex flex-col justify-between border border-white/10 hover:border-accent/50 transition">
      <div>
        <h3 class="text-xl font-semibold text-white">Básico</h3>
        <p class="text-muted text-sm mt-1">Para equipos pequeños que inician</p>
        <div class="my-6">
          <span class="text-4xl font-bold text-white">40 USD</span>
          <span class="text-muted text-sm"> / repositorio al mes</span>
        </div>
        <ul class="space-y-3 text-muted text-sm mb-8 list-none">
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Análisis estático semanal</li>
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Escaneo de dependencias</li>
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Reporte mensual ejecutivo</li>
        </ul>
      </div>
      <a href="#faq" class="block w-full text-center py-3 px-6 rounded-full border border-accent text-accent font-semibold hover:bg-accent hover:text-onAccent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
        Elegir Básico
      </a>
    </article>

    <!-- Plan Pro (Destacado) -->
    <article class="bg-surface rounded-[24px] p-8 flex flex-col justify-between border-2 border-accent relative shadow-xl">
      <div>
        <div class="flex justify-between items-center">
          <h3 class="text-xl font-semibold text-white">Pro</h3>
          <span class="bg-accent text-onAccent text-xs font-bold px-3 py-1 rounded-full">Más popular</span>
        </div>
        <p class="text-muted text-sm mt-1">Ideal para productos en crecimiento</p>
        <div class="my-6">
          <span class="text-4xl font-bold text-accent">70 USD</span>
          <span class="text-muted text-sm"> / repositorio al mes</span>
        </div>
        <ul class="space-y-3 text-white text-sm mb-8 list-none">
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Auditoría en cada Pull Request</li>
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Pruebas de penetración continuas</li>
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Canal directo de soporte técnico</li>
        </ul>
      </div>
      <a href="#faq" class="block w-full text-center py-3 px-6 rounded-full bg-accent text-onAccent font-semibold hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white transition">
        Elegir Pro
      </a>
    </article>

    <!-- Plan Empresa -->
    <article class="bg-surface rounded-[24px] p-8 flex flex-col justify-between border border-white/10 hover:border-accent/50 transition">
      <div>
        <h3 class="text-xl font-semibold text-white">Empresa</h3>
        <p class="text-muted text-sm mt-1">Seguridad a medida y cumplimiento</p>
        <div class="my-6">
          <span class="text-4xl font-bold text-white">110 USD</span>
          <span class="text-muted text-sm"> / repositorio al mes</span>
        </div>
        <ul class="space-y-3 text-muted text-sm mb-8 list-none">
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Revisión manual por ingenieros senior</li>
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Certificación de seguridad semestral</li>
          <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Respuesta prioritaria 24/7</li>
        </ul>
      </div>
      <a href="#faq" class="block w-full text-center py-3 px-6 rounded-full border border-accent text-accent font-semibold hover:bg-accent hover:text-onAccent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
        Contactar ventas
      </a>
    </article>

  </div>
</section>
```

---

## 7. Flujo Profesional de Git, GitHub y GitHub Pages

1. **Inicialización y conexión:**
   ```bash
   git init
   git branch -M main
   git remote add origin https://github.com/<tu-usuario>/valhalla-landing-<nombre>-<apellido>.git
   ```
2. **Trabajo por ramas y commits convencionales (`feat:`, `style:`, `docs:`):**
   ```bash
   git checkout -b feat/html-structure
   git add .
   git commit -m "feat: add semantic html5 structure for valhalla landing"
   git push -u origin feat/html-structure
   ```
3. **Pull Request en GitHub:** Abre el PR de `feat/html-structure` hacia `main` y haz **Merge pull request**. Repite el ciclo para `style/core-css`, `feat/pricing-tailwind` y `docs/readme-prompts`.
4. **Publicación en GitHub Pages:** Ve a **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` (`/root`) → Save**. Espera 1–2 minutos y copia tu URL pública para pegarla en el `README.md`.

---

## 8. Plantillas Listas para `README.md` y `PROMPTS.md`

### Plantilla `README.md`

```markdown
# Valhalla — Landing Page

Landing page oficial de **Valhalla**, startup de Medellín especializada en auditoría de calidad y seguridad de software para pymes latinoamericanas. Desarrollada con HTML5 semántico, CSS3 propio (variables, Flexbox, Grid y enfoque *Mobile-First*) y una sección construida con Tailwind CSS v3 por CDN.

🔗 **Sitio desplegado en GitHub Pages:** [Ver proyecto en vivo](https://<tu-usuario>.github.io/valhalla-landing-<nombre>-<apellido>/)

## 🛠️ Stack Tecnológico
- **HTML5 Semántico:** Etiquetas estructurales accesibles, jerarquía de encabezados y componentes nativos sin JavaScript.
- **CSS3 Vanilla:** Custom Properties (`:root`), diseño *Mobile-First* (`320px` a `1440px+`), Flexbox, CSS Grid y `scroll-snap`.
- **Tailwind CSS v3 (`3.4.17`):** Cargado por CDN exclusivamente para la sección `#pricing` con `preflight: false`.
- **Tipografía:** Google Fonts (`Inter`, pesos `400`, `500`, `600`, `700`).

## 🧠 Decisiones Técnicas
1. **HTML semántico en lugar de `<div>` genéricos:** Se estructuró el sitio con `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<details>` y `<footer>` para mejorar accesibilidad y navegación por teclado.
2. **Flexbox y CSS Grid:** Se usó Flexbox para alineaciones en 1 dimensión (navbar, botones, indicadores) y CSS Grid para cuadrículas de tarjetas en 2 dimensiones.
3. **Interactividad 100 % CSS:** Menú móvil resuelto con `<input type="checkbox">` + `:checked ~ .nav-menu`, y carrusel de testimonios con `scroll-snap-type: x mandatory` y enlaces ancla (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`).

## ⭐ Plus Realizados
- **Plus A — Sección Precios (`#pricing`) con Tailwind CSS v3:** Elegí Tailwind v3 por su velocidad para maquetar grillas responsive (`grid-cols-1 md:grid-cols-3`) y estados `hover:` / `focus-visible:`, desactivando `preflight` para no afectar el CSS core.
- **Plus B — Documentación de IA (`PROMPTS.md`):** Documentado en [`PROMPTS.md`](./PROMPTS.md).

## 🤖 Declaración de Uso de IA
**Sí**, se utilizó inteligencia artificial (Gemini) únicamente como asistente de estudio y guía conceptual. Todo el código fue escrito, adaptado y validado manualmente. Detalle completo en [`PROMPTS.md`](./PROMPTS.md).

## 🚧 Retos Encontrados y Soluciones
- **Evitar conflictos entre Tailwind y CSS propio:** Se solucionó configurando `corePlugins: { preflight: false }` en `tailwind.config`.
- **Responsive desde `320px`:** Se aplicó `box-sizing: border-box`, imágenes fluidas (`max-width: 100%`) y media queries progresivas (`480px`, `768px`, `1024px`).
```

### Plantilla `PROMPTS.md` (Plus B)

```markdown
# Registro de Uso Responsable de IA — Valhalla Landing Page

- **Herramienta:** Gemini
- **Uso:** Guía conceptual, explicación de propiedades HTML/CSS/Tailwind y estructura de documentación.
- **Autoría:** Todo el código fue escrito, integrado y probado por el desarrollador.

## 1. Arquitectura HTML5 Semántica y Diseño Responsive
- **Consulta:** Uso de etiquetas HTML5 semánticas accesibles y breakpoints *Mobile-First* desde `320px` hasta `1440px`.
- **Aplicación:** Estructuración de `index.html` y definición de media queries progresivas en `css/styles.css`.

## 2. Interactividad sin JavaScript
- **Consulta:** Técnicas nativas de CSS para menú móvil (`:checked`), carrusel (`scroll-snap`) y acordeón (`<details>`).
- **Aplicación:** Implementación de navegación móvil, carrusel de 3 testimonios y sección `#faq` sin archivos `.js`.

## 3. Integración de Tailwind CSS v3 por CDN (Plus A)
- **Consulta:** Cómo extender tokens de color en `tailwind.config` (`3.4.17`) desactivando `preflight`.
- **Aplicación:** Maquetación de la sección `#pricing` con 3 planes responsive y estados `hover:` y `focus-visible:`.
```