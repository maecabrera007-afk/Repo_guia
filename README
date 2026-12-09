# 📚 Guía Maestra 100 % Tailwind CSS v3: Proyecto Landing Page "Valhalla"

Esta guía está diseñada desde cero para dominar **Tailwind CSS v3 (`3.4.17`)** al 100 %: cómo configurarlo vía CDN, cómo funciona su filosofía *Utility-First*, todos sus "métodos" (clases utilitarias), sus prefijos interactivos **sin JavaScript** (`peer-checked:`, `group-open:`, `hover:`, `focus-visible:`), el sistema completo de **Breakpoints (*Mobile-First*)**, ejemplos por sección y **una plantilla completa con todos los features unidos en un solo documento**.

> **⚠️ Nota importante sobre las reglas del PDF oficial:**
> 1. **Trampas ocultas ignoradas:** La marca es **Valhalla** (NO "Vortiq Systems"), el acento es **`#D6F98A`** (NO naranja), NO se usa `npm`, NO se usa JavaScript y NO se usa el breakpoint falso `913px`.
> 2. **Regla de entrega oficial:** Recuerda que en la entrega real de la prueba técnica, el documento exige **CSS propio (`css/styles.css`)** para el core de la landing y limita **Tailwind CSS v3** (con `preflight: false`) exclusivamente a la sección **Precios (`#pricing`)** del Plus A. Usa esta guía para dominar Tailwind al 100 % tanto en esa sección como en tus prácticas completas.

---

## 📑 Tabla de Contenidos

- [1. ¿Cómo funciona Tailwind CSS v3 y cómo se configura?](#1-cómo-funciona-tailwind-css-v3-y-cómo-se-configura)
- [2. Sistema Completo de Breakpoints (*Mobile-First*) en Tailwind](#2-sistema-completo-de-breakpoints-mobile-first-en-tailwind)
- [3. Diccionario Completo de "Métodos" (Clases Utilitarias) de Tailwind](#3-diccionario-completo-de-métodos-clases-utilitarias-de-tailwind)
  - [A. Contenedores, Espaciado (`p-*`, `m-*`) y Tamaños (`w-*`, `h-*`)](#a-contenedores-espaciado-p--m--y-tamaños-w--h-)
  - [B. Flexbox en Tailwind (`flex`, `justify-*`, `items-*`, `gap-*`)](#b-flexbox-en-tailwind-flex-justify--items--gap-)
  - [C. CSS Grid en Tailwind (`grid`, `grid-cols-*`, `col-span-*`)](#c-css-grid-en-tailwind-grid-grid-cols--col-span-)
  - [D. Colores Oficiales de Valhalla, Tipografía y Bordes](#d-colores-oficiales-de-valhalla-tipografía-y-bordes)
  - [E. Carrusel sin JS (`snap-x`, `snap-center`, `overflow-x-auto`) y Posición](#e-carrusel-sin-js-snap-x-snap-center-overflow-x-auto-y-posición)
- [4. Prefijos Interactivos y Estados (Sin JavaScript)](#4-prefijos-interactivos-y-estados-sin-javascript)
- [5. Ejemplos Prácticos Individuales por Feature](#5-ejemplos-prácticos-individuales-por-feature)
  - [Feature 1: Navbar + Menú Móvil con `peer-checked:`](#feature-1-navbar--menú-móvil-con-peer-checked)
  - [Feature 2: Hero con Formulario y Validación Visual](#feature-2-hero-con-formulario-y-validación-visual)
  - [Feature 3: Sección Nosotros (`#about`) en Dos Columnas](#feature-3-sección-nosotros-about-en-dos-columnas)
  - [Feature 4: Cuadrícula de Servicios (`#services`)](#feature-4-cuadrícula-de-servicios-services)
  - [Feature 5: Preguntas Frecuentes (`#faq`) con `<details>` y `group-open:`](#feature-5-preguntas-frecuentes-faq-con-details-y-group-open)
  - [Feature 6: Carrusel de Testimonios (`#testimonials`) con `snap-x`](#feature-6-carrusel-de-testimonios-testimonials-con-snap-x)
  - [Feature 7: Sección Precios (`#pricing`) Oficial del Plus A](#feature-7-sección-precios-pricing-oficial-del-plus-a)
- [6. Código Maestro Completo: Todos los Features Juntos en un Solo `index.html`](#6-código-maestro-completo-todos-los-features-juntos-en-un-solo-indexhtml)

---

## 1. ¿Cómo funciona Tailwind CSS v3 y cómo se configura?

En CSS tradicional creas un nombre de clase (`.tarjeta`) y escribes sus propiedades en un archivo `.css`. En **Tailwind CSS**, cada clase ya existe y hace **una sola cosa** (se llaman *clases utilitarias*). Combinas varias clases dentro del atributo `class="..."` de tu etiqueta HTML.

### Configuración por CDN en el `<head>`

Para usar Tailwind v3 sin `npm`, agregas el script oficial de la versión `3.4.17` y justo debajo defines `tailwind.config` con los tokens de diseño de **Valhalla**:

```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Valhalla — Auditoría de Calidad y Seguridad de Software</title>

  <!-- Fuente Inter oficial desde Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- 1. CDN Oficial Tailwind CSS v3.4.17 -->
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>

  <!-- 2. Configuración del Sistema de Diseño Valhalla -->
  <script>
    tailwind.config = {
      // Si usas CSS vanilla en el resto de la página, deja preflight: false.
      // Si practicas 100% con Tailwind desde cero, quita corePlugins para usar su reset integrado.
      corePlugins: {
        preflight: false,
      },
      theme: {
        extend: {
          colors: {
            bg: '#0D121C',
            surface: '#1C2333',
            footer: '#1E293B',
            accent: '#D6F98A',
            muted: '#8A93A6',
            onAccent: '#0D121C',
            error: '#FF6B6B',
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          borderRadius: {
            card: '24px',
            pill: '999px',
          }
        }
      }
    }
  </script>
</head>
```

---

## 2. Sistema Completo de Breakpoints (*Mobile-First*) en Tailwind

En Tailwind **no escribes `@media (min-width: ...)` a mano**. En su lugar, escribes un **prefijo seguido de dos puntos (`:`)** delante de cualquier clase.

### Regla de Oro del *Mobile-First* en Tailwind

- Una clase **sin prefijo** (ej. `grid-cols-1`, `text-2xl`, `flex-col`) se aplica desde **`0px` hasta el infinito** (es tu diseño base para celulares pequeños de `320px`).
- Una clase **con prefijo** (ej. `md:grid-cols-2`) significa: *"A partir de este ancho de pantalla hacia arriba, reemplaza el comportamiento anterior"*.

### Tabla Oficial de Breakpoints de Tailwind CSS v3

| Prefijo | Ancho mínimo (`min-width`) | Dispositivo típico | Ejemplo de uso |
| :--- | :--- | :--- | :--- |
| *(sin prefijo)* | `0px` (base `320px`) | Celulares pequeños | `grid-cols-1` (1 columna) |
| **`sm:`** | `640px` | Celulares grandes en horizontal | `sm:flex-row` (pone input y botón en fila) |
| **`md:`** | `768px` | Tablets verticales | `md:grid-cols-2` (2 columnas) / `md:flex` (muestra menú) |
| **`lg:`** | `1024px` | Laptops y monitores medianos | `lg:grid-cols-3` (3 columnas) / `lg:text-5xl` |
| **`xl:`** | `1280px` | Monitores de escritorio | `xl:px-0` / `xl:gap-10` |
| **`2xl:`** | `1536px` | Monitores ultra anchos (`1440px+`) | `2xl:max-w-7xl` |

### Cómo leer una cadena responsive paso a paso

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6 lg:gap-8">
```

1. **En celular (`320px` – `767px`):** Tiene `1 columna` (`grid-cols-1`) y separación de `16px` (`gap-4`).
2. **En tablet (`768px` – `1023px`):** Cambia a `2 columnas` (`md:grid-cols-2`) y separación de `24px` (`md:gap-6`).
3. **En escritorio (`1024px+`):** Cambia a `3 columnas` (`lg:grid-cols-3`) y separación de `32px` (`lg:gap-8`).

---

## 3. Diccionario Completo de "Métodos" (Clases Utilitarias) de Tailwind

### A. Contenedores, Espaciado (`p-*`, `m-*`) y Tamaños (`w-*`, `h-*`)

Tailwind usa una escala numérica donde **1 unidad = `0.25rem` = `4px`** (ej. `4` = `16px`, `6` = `24px`, `8` = `32px`).

#### `p-*`, `px-*`, `py-*`, `pt-*`, `pb-*` (Padding / Relleno interno)
- **Definición:** Agrega espacio interior entre el borde del elemento y su contenido.
- **Para qué sirve:** `p-8` (`32px` en los 4 lados), `px-6` (`24px` izquierda y derecha), `py-3` (`12px` arriba y abajo).
- **Ejemplo:**
```html
<button class="px-6 py-3 bg-accent text-onAccent rounded-pill">Suscribirme</button>
```

#### `m-*`, `mx-*`, `my-*`, `mt-*`, `mb-*` (Margin / Margen externo)
- **Definición:** Agrega espacio exterior para separar un elemento de sus vecinos.
- **Para qué sirve:** `mb-4` (`16px` hacia abajo), `my-6` (`24px` arriba y abajo), `mx-auto` (centra horizontalmente un bloque con `max-w-*`).
- **Ejemplo:**
```html
<div class="max-w-6xl mx-auto px-5">
  <h2 class="text-3xl font-bold mb-6">Nuestros Servicios</h2>
</div>
```

#### `w-*`, `max-w-*` y `h-*` (Anchos y Altos)
- **Definición:** Controlan las dimensiones físicas de la caja.
- **Para qué sirve:** `w-full` (`width: 100%`), `max-w-6xl` (`max-width: 1152px`), `h-3 w-3` (`12px x 12px` para puntos del carrusel).

#### Valores Arbitrarios con Corchetes `[...]`
- **Definición:** Permiten escribir medidas exactas que no existen en la escala por defecto.
- **Ejemplo:** `rounded-[24px]`, `w-[calc(33.333%-16px)]`, `scroll-mt-24`.

---

### B. Flexbox en Tailwind (`flex`, `justify-*`, `items-*`, `gap-*`)

#### `flex`, `flex-col`, `flex-row` y `flex-wrap`
- **Definición:** Activa `display: flex` y define la dirección de los hijos (`flex-col` en vertical para móvil, `sm:flex-row` o `md:flex-row` en horizontal para pantallas grandes).
- **Ejemplo:**
```html
<form class="flex flex-col sm:flex-row gap-3">
  <input type="email" placeholder="tu@correo.com" class="w-full">
  <button type="submit">Suscribirme</button>
</form>
```

#### `justify-between`, `justify-center`, `items-center` y `gap-*`
- **Definición:**
  - `justify-between`: empuja el primer hijo a la izquierda y el último a la derecha (ideal para el Navbar y el Footer).
  - `justify-center`: centra horizontalmente.
  - `items-center`: centra verticalmente texto e íconos.
  - `gap-4`: deja `16px` de separación uniforme entre hijos.

---

### C. CSS Grid en Tailwind (`grid`, `grid-cols-*`, `col-span-*`)

#### `grid`, `grid-cols-1`, `md:grid-cols-2`, `lg:grid-cols-3`
- **Definición:** Activa `display: grid` y define cuántas columnas iguales tendrá la cuadrícula.
- **Ejemplo:**
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <article class="bg-surface p-6 rounded-card">Servicio 1</article>
  <article class="bg-surface p-6 rounded-card">Servicio 2</article>
  <article class="bg-surface p-6 rounded-card">Servicio 3</article>
</div>
```

---

### D. Colores Oficiales de Valhalla, Tipografía y Bordes

- **Fondos (`bg-*`):** `bg-bg` (`#0D121C`), `bg-surface` (`#1C2333`), `bg-footer` (`#1E293B`), `bg-accent` (`#D6F98A`).
- **Textos (`text-*`):** `text-white` (`#FFFFFF`), `text-muted` (`#8A93A6`), `text-accent` (`#D6F98A`), `text-onAccent` (`#0D121C`).
- **Tipografía:** `font-sans` (`Inter`), `font-normal` (`400`), `font-medium` (`500`), `font-semibold` (`600`), `font-bold` (`700`).
- **Bordes:** `rounded-pill` / `rounded-full` (`999px`), `rounded-card` / `rounded-[24px]` (`24px`), `border border-white/10`, `border-2 border-accent`.

---

### E. Carrusel sin JS (`snap-x`, `snap-center`, `overflow-x-auto`) y Posición

- `overflow-x-auto`: permite deslizar horizontalmente sin desbordar el ancho de la pantalla.
- `snap-x snap-mandatory`: activa el anclaje magnético horizontal obligatorio.
- `snap-center`: detiene cada tarjeta exactamente en el centro.
- `shrink-0`: evita que Flexbox encoja el ancho de las tarjetas (`flex-shrink: 0`).
- `sr-only`: oculta visualmente un `<input>` o `<label>` manteniéndolo accesible para lectores de pantalla.
- `sticky top-0 z-50`: deja la barra de navegación fija arriba al hacer scroll.

---

## 4. Prefijos Interactivos y Estados (Sin JavaScript)

| Prefijo | Cómo funciona | Para qué se usa en Valhalla |
| :--- | :--- | :--- |
| **`hover:`** | Se activa cuando el cursor pasa encima. | `hover:bg-accent hover:text-onAccent` en botones y enlaces. |
| **`focus-visible:`** | Se activa solo al navegar con teclado (`Tab`). | `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent` (accesibilidad obligatoria). |
| **`peer` + `peer-checked:`** | Pones `peer` en un `<input type="checkbox">` invisible, y el hermano siguiente usa `peer-checked:block` para mostrarse al marcarlo. | **Menú hamburguesa móvil sin JavaScript.** |
| **`group` + `group-open:`** | Pones `group` en `<details>`, y el ícono interior usa `group-open:rotate-180` para girar cuando el acordeón se abre. | **Preguntas Frecuentes (`#faq`) sin JavaScript.** |
| **`[&:not(:placeholder-shown):invalid]:`** | Detecta cuando el usuario ya escribió en un `<input type="email">` y el formato es incorrecto. | `[&:not(:placeholder-shown):invalid]:border-error` (borde `#FF6B6B`). |

---

## 5. Ejemplos Prácticos Individuales por Feature

### Feature 1: Navbar + Menú Móvil con `peer-checked:`

```html
<header class="sticky top-0 z-50 bg-bg/95 backdrop-blur border-b border-white/10">
  <div class="w-full max-w-6xl mx-auto px-5 py-4 flex flex-wrap justify-between items-center">
    <a href="#home" class="text-2xl font-bold text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">
      Valhalla
    </a>

    <!-- Checkbox invisible que guarda el estado abierto/cerrado -->
    <input type="checkbox" id="menu-toggle" class="peer sr-only" aria-label="Abrir menú de navegación">

    <!-- Botón hamburguesa visible solo en móvil (< 768px) -->
    <label for="menu-toggle" class="md:hidden cursor-pointer text-white text-2xl p-2 select-none" aria-hidden="true">
      ☰
    </label>

    <!-- Menú desplegable controlado 100% por CSS -->
    <nav aria-label="Navegación principal" class="hidden peer-checked:block md:block w-full md:w-auto mt-4 md:mt-0 bg-surface md:bg-transparent p-6 md:p-0 rounded-2xl">
      <ul class="flex flex-col md:flex-row gap-4 md:gap-7 list-none">
        <li><a href="#home" class="text-white hover:text-accent transition font-medium">Inicio</a></li>
        <li><a href="#about" class="text-white hover:text-accent transition font-medium">Nosotros</a></li>
        <li><a href="#services" class="text-white hover:text-accent transition font-medium">Servicios</a></li>
        <li><a href="#faq" class="text-white hover:text-accent transition font-medium">Preguntas</a></li>
        <li><a href="#testimonials" class="text-white hover:text-accent transition font-medium">Testimonios</a></li>
        <li><a href="#pricing" class="text-accent hover:opacity-80 transition font-semibold">Precios</a></li>
      </ul>
    </nav>
  </div>
</header>
```

### Feature 2: Hero con Formulario y Validación Visual

```html
<section id="home" class="w-full max-w-4xl mx-auto px-5 py-16 md:py-24 text-center">
  <h1 class="text-3xl sm:text-4xl md:text-5xl font-bold text-white leading-tight mb-6">
    <span class="text-accent">Soluciones inteligentes para hacer crecer</span> tu negocio en línea
  </h1>
  <p class="text-muted text-base md:text-lg max-w-2xl mx-auto mb-8 leading-relaxed">
    Auditamos tu código, detectamos riesgos antes de que lleguen a producción y te ayudamos a lanzar software confiable.
  </p>
  <form action="#home" class="flex flex-col sm:flex-row justify-center gap-3 max-w-lg mx-auto">
    <label for="hero-email" class="sr-only">Correo electrónico</label>
    <input
      id="hero-email"
      type="email"
      required
      placeholder="Ingresa tu correo corporativo"
      class="w-full px-6 py-3.5 rounded-pill bg-surface text-white placeholder:text-muted border border-white/10 focus:outline-none focus:border-accent [&:not(:placeholder-shown):invalid]:border-error"
    >
    <button
      type="submit"
      class="px-8 py-3.5 rounded-pill bg-accent text-onAccent font-semibold hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white transition shrink-0 cursor-pointer"
    >
      Suscribirme
    </button>
  </form>
</section>
```

### Feature 3: Sección Nosotros (`#about`) en Dos Columnas

```html
<section id="about" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16 grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
  <div>
    <span class="inline-block bg-accent/15 text-accent text-sm font-semibold px-4 py-1.5 rounded-pill mb-4">
      Sobre Valhalla
    </span>
    <h2 class="text-2xl md:text-4xl font-bold text-white mb-5 leading-snug">
      Ingeniería de seguridad y calidad nacida en Medellín
    </h2>
    <p class="text-muted leading-relaxed mb-4">
      Acompañamos a pymes y startups latinoamericanas a blindar sus aplicaciones antes de escalar, combinando análisis automatizado con revisión experta.
    </p>
  </div>
  <div class="bg-surface rounded-card p-4 border border-white/10">
    <img
      src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80"
      alt="Equipo de ingeniería de Valhalla colaborando en una auditoría de software"
      class="w-full h-72 object-cover rounded-[18px]"
    >
  </div>
</section>
```

### Feature 4: Cuadrícula de Servicios (`#services`)

```html
<section id="services" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16">
  <div class="text-center mb-12">
    <h2 class="text-2xl md:text-4xl font-bold text-white mb-4">Nuestros Servicios</h2>
    <p class="text-muted max-w-2xl mx-auto">Cobertura integral para cada etapa del ciclo de desarrollo.</p>
  </div>
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <article class="bg-surface p-8 rounded-card border border-white/10 hover:border-accent/50 transition">
      <div class="w-12 h-12 rounded-2xl bg-accent/15 text-accent flex items-center justify-center font-bold text-xl mb-6">01</div>
      <h3 class="text-xl font-bold text-white mb-3">Auditoría de Código</h3>
      <p class="text-muted text-sm leading-relaxed">Detectamos deuda técnica, cuellos de botella y malas prácticas antes de salir a producción.</p>
    </article>
    <article class="bg-surface p-8 rounded-card border border-white/10 hover:border-accent/50 transition">
      <div class="w-12 h-12 rounded-2xl bg-accent/15 text-accent flex items-center justify-center font-bold text-xl mb-6">02</div>
      <h3 class="text-xl font-bold text-white mb-3">Seguridad Aplicativa</h3>
      <p class="text-muted text-sm leading-relaxed">Identificamos vulnerabilidades OWASP Top 10 y protegemos los datos sensibles de tus usuarios.</p>
    </article>
    <article class="bg-surface p-8 rounded-card border border-white/10 hover:border-accent/50 transition">
      <div class="w-12 h-12 rounded-2xl bg-accent/15 text-accent flex items-center justify-center font-bold text-xl mb-6">03</div>
      <h3 class="text-xl font-bold text-white mb-3">QA Automatizado</h3>
      <p class="text-muted text-sm leading-relaxed">Implementamos flujos de pruebas continuas para que cada despliegue sea rápido y seguro.</p>
    </article>
  </div>
</section>
```

### Feature 5: Preguntas Frecuentes (`#faq`) con `<details>` y `group-open:`

```html
<section id="faq" class="scroll-mt-24 w-full max-w-3xl mx-auto px-5 py-16">
  <h2 class="text-2xl md:text-4xl font-bold text-white text-center mb-10">Preguntas frecuentes</h2>
  <div class="space-y-4">
    <details class="group bg-surface rounded-2xl p-6 border border-white/10">
      <summary class="flex justify-between items-center font-semibold text-white cursor-pointer list-none focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">
        <span>¿Cuánto tarda una auditoría de seguridad?</span>
        <span class="text-accent transition-transform duration-200 group-open:rotate-180">▼</span>
      </summary>
      <p class="text-muted mt-4 leading-relaxed">
        Dependiendo del tamaño de tus repositorios, entregamos el diagnóstico inicial entre 3 y 7 días hábiles.
      </p>
    </details>
    <details class="group bg-surface rounded-2xl p-6 border border-white/10">
      <summary class="flex justify-between items-center font-semibold text-white cursor-pointer list-none focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">
        <span>¿Qué lenguajes y frameworks auditan?</span>
        <span class="text-accent transition-transform duration-200 group-open:rotate-180">▼</span>
      </summary>
      <p class="text-muted mt-4 leading-relaxed">
        Auditamos aplicaciones web y móviles construidas en JavaScript/TypeScript, Python, Java, Go y PHP.
      </p>
    </details>
  </div>
</section>
```

### Feature 6: Carrusel de Testimonios (`#testimonials`) con `snap-x`

```html
<section id="testimonials" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16">
  <h2 class="text-2xl md:text-4xl font-bold text-white text-center mb-10">Lo que dicen nuestros clientes</h2>
  <div class="flex overflow-x-auto snap-x snap-mandatory gap-6 scroll-smooth pb-4">
    <article id="testimonial-1" class="scroll-mt-28 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] shrink-0 snap-center bg-surface p-8 rounded-card border border-white/10">
      <p class="text-muted mb-6 leading-relaxed">"Valhalla encontró vulnerabilidades críticas en nuestra API días antes del lanzamiento."</p>
      <h3 class="text-white font-semibold">Carlos Gómez</h3>
      <span class="text-accent text-sm">CTO en FinTech Medellín</span>
    </article>
    <article id="testimonial-2" class="scroll-mt-28 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] shrink-0 snap-center bg-surface p-8 rounded-card border border-white/10">
      <p class="text-muted mb-6 leading-relaxed">"El reporte técnico fue tan claro que nuestro equipo corrigió todo en una semana."</p>
      <h3 class="text-white font-semibold">Laura Méndez</h3>
      <span class="text-accent text-sm">Líder de Ingeniería</span>
    </article>
    <article id="testimonial-3" class="scroll-mt-28 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] shrink-0 snap-center bg-surface p-8 rounded-card border border-white/10">
      <p class="text-muted mb-6 leading-relaxed">"Ahora desplegamos cada semana con total confianza en la calidad del código."</p>
      <h3 class="text-white font-semibold">Andrés Silva</h3>
      <span class="text-accent text-sm">Fundador & CEO</span>
    </article>
  </div>
  <div class="flex justify-center gap-3 mt-6">
    <a href="#testimonial-1" aria-label="Ir al testimonio 1" class="w-3 h-3 rounded-full bg-muted hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition"></a>
    <a href="#testimonial-2" aria-label="Ir al testimonio 2" class="w-3 h-3 rounded-full bg-muted hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition"></a>
    <a href="#testimonial-3" aria-label="Ir al testimonio 3" class="w-3 h-3 rounded-full bg-muted hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition"></a>
  </div>
</section>
```

### Feature 7: Sección Precios (`#pricing`) Oficial del Plus A

*(Ver integrada en la plantilla maestra completa a continuación).*

---

## 6. Código Maestro Completo: Todos los Features Juntos en un Solo `index.html`

Aquí tienes **todas las piezas unidas en un único archivo funcional** desde `320px` hasta `1440px+`, sin una sola línea de JavaScript propio, con navegación accesible, menú móvil, formulario validado, acordeón FAQ, carrusel con `scroll-snap`, precios y footer:

```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Valhalla audita la calidad y seguridad del software de pymes latinoamericanas.">
  <title>Valhalla — Auditoría de Calidad y Seguridad de Software</title>

  <!-- Google Fonts: Inter (400, 500, 600, 700) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS v3.4.17 por CDN -->
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            bg: '#0D121C',
            surface: '#1C2333',
            footer: '#1E293B',
            accent: '#D6F98A',
            muted: '#8A93A6',
            onAccent: '#0D121C',
            error: '#FF6B6B',
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          borderRadius: {
            card: '24px',
            pill: '999px',
          }
        }
      }
    }
  </script>
</head>
<body class="bg-bg text-white font-sans antialiased selection:bg-accent selection:text-onAccent">

  <!-- 1. ENCABEZADO Y MENÚ RESPONSIVE SIN JAVASCRIPT -->
  <header class="sticky top-0 z-50 bg-bg/95 backdrop-blur border-b border-white/10">
    <div class="w-full max-w-6xl mx-auto px-5 py-4 flex flex-wrap justify-between items-center">
      <a href="#home" class="text-2xl font-bold text-white tracking-tight focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">
        Valhalla
      </a>

      <!-- Control oculto del menú móvil -->
      <input type="checkbox" id="menu-toggle" class="peer sr-only" aria-label="Abrir menú de navegación">
      <label for="menu-toggle" class="md:hidden cursor-pointer text-white text-2xl p-2 select-none" aria-hidden="true">
        ☰
      </label>

      <!-- Lista de enlaces -->
      <nav aria-label="Navegación principal" class="hidden peer-checked:block md:block w-full md:w-auto mt-4 md:mt-0 bg-surface md:bg-transparent p-6 md:p-0 rounded-2xl border border-white/10 md:border-none">
        <ul class="flex flex-col md:flex-row gap-4 md:gap-7 list-none">
          <li><a href="#home" class="text-white hover:text-accent transition font-medium focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Inicio</a></li>
          <li><a href="#about" class="text-white hover:text-accent transition font-medium focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Nosotros</a></li>
          <li><a href="#services" class="text-white hover:text-accent transition font-medium focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Servicios</a></li>
          <li><a href="#faq" class="text-white hover:text-accent transition font-medium focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Preguntas</a></li>
          <li><a href="#testimonials" class="text-white hover:text-accent transition font-medium focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Testimonios</a></li>
          <li><a href="#pricing" class="text-accent hover:opacity-80 transition font-semibold focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Precios</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <!-- 2. HERO -->
    <section id="home" class="scroll-mt-24 w-full max-w-4xl mx-auto px-5 py-16 md:py-24 text-center">
      <h1 class="text-3xl sm:text-4xl md:text-5xl font-bold text-white leading-tight mb-6">
        <span class="text-accent">Soluciones inteligentes para hacer crecer</span> tu negocio en línea
      </h1>
      <p class="text-muted text-base md:text-lg max-w-2xl mx-auto mb-8 leading-relaxed">
        Auditamos tu código, detectamos riesgos antes de que lleguen a producción y te ayudamos a lanzar software confiable.
      </p>
      <form action="#home" class="flex flex-col sm:flex-row justify-center gap-3 max-w-lg mx-auto">
        <label for="hero-email" class="sr-only">Correo electrónico</label>
        <input
          id="hero-email"
          type="email"
          required
          placeholder="Ingresa tu correo corporativo"
          class="w-full px-6 py-3.5 rounded-pill bg-surface text-white placeholder:text-muted border border-white/10 focus:outline-none focus:border-accent [&:not(:placeholder-shown):invalid]:border-error"
        >
        <button
          type="submit"
          class="px-8 py-3.5 rounded-pill bg-accent text-onAccent font-semibold hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white transition shrink-0 cursor-pointer"
        >
          Suscribirme
        </button>
      </form>
    </section>

    <!-- 3. NOSOTROS -->
    <section id="about" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16 grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
      <div>
        <span class="inline-block bg-accent/15 text-accent text-sm font-semibold px-4 py-1.5 rounded-pill mb-4">
          Sobre Valhalla
        </span>
        <h2 class="text-2xl md:text-4xl font-bold text-white mb-5 leading-snug">
          Ingeniería de seguridad y calidad nacida en Medellín
        </h2>
        <p class="text-muted leading-relaxed mb-4">
          Acompañamos a pymes y startups latinoamericanas a blindar sus aplicaciones antes de escalar, combinando análisis automatizado con revisión experta.
        </p>
      </div>
      <div class="bg-surface rounded-card p-4 border border-white/10">
        <img
          src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80"
          alt="Equipo de ingeniería de Valhalla colaborando en una auditoría de software"
          class="w-full h-72 object-cover rounded-[18px]"
        >
      </div>
    </section>

    <!-- 4. SERVICIOS -->
    <section id="services" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16">
      <div class="text-center mb-12">
        <h2 class="text-2xl md:text-4xl font-bold text-white mb-4">Nuestros Servicios</h2>
        <p class="text-muted max-w-2xl mx-auto">Cobertura integral para cada etapa del ciclo de desarrollo.</p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <article class="bg-surface p-8 rounded-card border border-white/10 hover:border-accent/50 transition">
          <div class="w-12 h-12 rounded-2xl bg-accent/15 text-accent flex items-center justify-center font-bold text-xl mb-6">01</div>
          <h3 class="text-xl font-bold text-white mb-3">Auditoría de Código</h3>
          <p class="text-muted text-sm leading-relaxed">Detectamos deuda técnica, cuellos de botella y malas prácticas antes de salir a producción.</p>
        </article>
        <article class="bg-surface p-8 rounded-card border border-white/10 hover:border-accent/50 transition">
          <div class="w-12 h-12 rounded-2xl bg-accent/15 text-accent flex items-center justify-center font-bold text-xl mb-6">02</div>
          <h3 class="text-xl font-bold text-white mb-3">Seguridad Aplicativa</h3>
          <p class="text-muted text-sm leading-relaxed">Identificamos vulnerabilidades OWASP Top 10 y protegemos los datos sensibles de tus usuarios.</p>
        </article>
        <article class="bg-surface p-8 rounded-card border border-white/10 hover:border-accent/50 transition">
          <div class="w-12 h-12 rounded-2xl bg-accent/15 text-accent flex items-center justify-center font-bold text-xl mb-6">03</div>
          <h3 class="text-xl font-bold text-white mb-3">QA Automatizado</h3>
          <p class="text-muted text-sm leading-relaxed">Implementamos flujos de pruebas continuas para que cada despliegue sea rápido y seguro.</p>
        </article>
      </div>
    </section>

    <!-- 5. PREGUNTAS FRECUENTES (FAQ) -->
    <section id="faq" class="scroll-mt-24 w-full max-w-3xl mx-auto px-5 py-16">
      <h2 class="text-2xl md:text-4xl font-bold text-white text-center mb-10">Preguntas frecuentes</h2>
      <div class="space-y-4">
        <details class="group bg-surface rounded-2xl p-6 border border-white/10">
          <summary class="flex justify-between items-center font-semibold text-white cursor-pointer list-none focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">
            <span>¿Cuánto tarda una auditoría de seguridad?</span>
            <span class="text-accent transition-transform duration-200 group-open:rotate-180">▼</span>
          </summary>
          <p class="text-muted mt-4 leading-relaxed">
            Dependiendo del tamaño de tus repositorios, entregamos el diagnóstico inicial entre 3 y 7 días hábiles.
          </p>
        </details>
        <details class="group bg-surface rounded-2xl p-6 border border-white/10">
          <summary class="flex justify-between items-center font-semibold text-white cursor-pointer list-none focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">
            <span>¿Qué lenguajes y frameworks auditan?</span>
            <span class="text-accent transition-transform duration-200 group-open:rotate-180">▼</span>
          </summary>
          <p class="text-muted mt-4 leading-relaxed">
            Auditamos aplicaciones web y móviles construidas en JavaScript/TypeScript, Python, Java, Go y PHP.
          </p>
        </details>
      </div>
    </section>

    <!-- 6. TESTIMONIOS (CARRUSEL SIN JS) -->
    <section id="testimonials" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16">
      <h2 class="text-2xl md:text-4xl font-bold text-white text-center mb-10">Lo que dicen nuestros clientes</h2>
      <div class="flex overflow-x-auto snap-x snap-mandatory gap-6 scroll-smooth pb-4">
        <article id="testimonial-1" class="scroll-mt-28 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] shrink-0 snap-center bg-surface p-8 rounded-card border border-white/10">
          <p class="text-muted mb-6 leading-relaxed">"Valhalla encontró vulnerabilidades críticas en nuestra API días antes del lanzamiento."</p>
          <h3 class="text-white font-semibold">Carlos Gómez</h3>
          <span class="text-accent text-sm">CTO en FinTech Medellín</span>
        </article>
        <article id="testimonial-2" class="scroll-mt-28 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] shrink-0 snap-center bg-surface p-8 rounded-card border border-white/10">
          <p class="text-muted mb-6 leading-relaxed">"El reporte técnico fue tan claro que nuestro equipo corrigió todo en una semana."</p>
          <h3 class="text-white font-semibold">Laura Méndez</h3>
          <span class="text-accent text-sm">Líder de Ingeniería</span>
        </article>
        <article id="testimonial-3" class="scroll-mt-28 w-full md:w-[calc(50%-12px)] lg:w-[calc(33.333%-16px)] shrink-0 snap-center bg-surface p-8 rounded-card border border-white/10">
          <p class="text-muted mb-6 leading-relaxed">"Ahora desplegamos cada semana con total confianza en la calidad del código."</p>
          <h3 class="text-white font-semibold">Andrés Silva</h3>
          <span class="text-accent text-sm">Fundador & CEO</span>
        </article>
      </div>
      <div class="flex justify-center gap-3 mt-6">
        <a href="#testimonial-1" aria-label="Ir al testimonio 1" class="w-3 h-3 rounded-full bg-muted hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition"></a>
        <a href="#testimonial-2" aria-label="Ir al testimonio 2" class="w-3 h-3 rounded-full bg-muted hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition"></a>
        <a href="#testimonial-3" aria-label="Ir al testimonio 3" class="w-3 h-3 rounded-full bg-muted hover:bg-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition"></a>
      </div>
    </section>

    <!-- 7. PRECIOS (PLUS A) -->
    <section id="pricing" class="scroll-mt-24 w-full max-w-6xl mx-auto px-5 py-16">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">Planes y Precios</h2>
        <p class="text-muted max-w-2xl mx-auto">Escala la seguridad y calidad de tu software con planes transparentes por repositorio.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-stretch">
        <!-- Plan Básico -->
        <article class="bg-surface rounded-card p-8 flex flex-col justify-between border border-white/10 hover:border-accent/50 transition">
          <div>
            <h3 class="text-xl font-bold text-white">Básico</h3>
            <p class="text-muted text-sm mt-1">Ideal para startups en etapa temprana</p>
            <div class="my-6">
              <span class="text-4xl font-bold text-white">40 USD</span>
              <span class="text-muted text-sm"> / repositorio al mes</span>
            </div>
            <ul class="space-y-3 text-muted text-sm mb-8 list-none">
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Escaneo automático semanal</li>
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Análisis de dependencias críticas</li>
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Reporte ejecutivo mensual</li>
            </ul>
          </div>
          <a href="#faq" class="block w-full text-center py-3 px-6 rounded-pill border border-accent text-accent font-semibold hover:bg-accent hover:text-onAccent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
            Comenzar con Básico
          </a>
        </article>

        <!-- Plan Pro -->
        <article class="bg-surface rounded-card p-8 flex flex-col justify-between border-2 border-accent shadow-xl">
          <div>
            <div class="flex justify-between items-center">
              <h3 class="text-xl font-bold text-white">Pro</h3>
              <span class="bg-accent text-onAccent text-xs font-bold px-3 py-1 rounded-pill">Más popular</span>
            </div>
            <p class="text-muted text-sm mt-1">Para equipos con despliegues continuos</p>
            <div class="my-6">
              <span class="text-4xl font-bold text-accent">70 USD</span>
              <span class="text-muted text-sm"> / repositorio al mes</span>
            </div>
            <ul class="space-y-3 text-white text-sm mb-8 list-none">
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Revisión automática en cada PR</li>
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Detección de vulnerabilidades OWASP</li>
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Soporte técnico prioritario</li>
            </ul>
          </div>
          <a href="#faq" class="block w-full text-center py-3 px-6 rounded-pill bg-accent text-onAccent font-semibold hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white transition">
            Elegir Plan Pro
          </a>
        </article>

        <!-- Plan Empresa -->
        <article class="bg-surface rounded-card p-8 flex flex-col justify-between border border-white/10 hover:border-accent/50 transition">
          <div>
            <h3 class="text-xl font-bold text-white">Empresa</h3>
            <p class="text-muted text-sm mt-1">Auditoría profunda y acompañamiento</p>
            <div class="my-6">
              <span class="text-4xl font-bold text-white">110 USD</span>
              <span class="text-muted text-sm"> / repositorio al mes</span>
            </div>
            <ul class="space-y-3 text-muted text-sm mb-8 list-none">
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Auditoría manual por ingenieros senior</li>
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Pruebas de penetración trimestrales</li>
              <li class="flex items-center gap-2"><span class="text-accent font-bold">✓</span> Canal dedicado 24/7</li>
            </ul>
          </div>
          <a href="#faq" class="block w-full text-center py-3 px-6 rounded-pill border border-accent text-accent font-semibold hover:bg-accent hover:text-onAccent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
            Contactar a Empresa
          </a>
        </article>
      </div>
    </section>
  </main>

  <!-- 8. PIE DE PÁGINA -->
  <footer class="bg-footer border-t border-white/10 mt-12">
    <div class="w-full max-w-6xl mx-auto px-5 py-10 flex flex-col md:flex-row justify-between items-center gap-6">
      <p class="text-muted text-sm">© 2026 Valhalla. Todos los derechos reservados.</p>
      <nav aria-label="Enlaces del pie de página" class="flex flex-wrap justify-center gap-6 text-sm">
        <a href="#about" class="text-white hover:text-accent transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Nosotros</a>
        <a href="#services" class="text-white hover:text-accent transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Servicios</a>
        <a href="#testimonials" class="text-white hover:text-accent transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Testimonios</a>
        <a href="#home" class="text-accent font-semibold hover:opacity-80 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent rounded">Volver arriba ↑</a>
      </nav>
    </div>
  </footer>

</body>
</html>
```
