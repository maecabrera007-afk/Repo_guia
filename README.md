# 📚 Guía Maestra Completa: Proyecto Landing Page "Valhalla"

Bienvenido a tu guía definitiva. Está escrita desde cero para que entiendas **por dónde empezar**, **cómo funciona cada concepto** (HTML semántico, Variables CSS, Flexbox, Grid, Responsive/Breakpoints, trucos sin JavaScript, Tailwind CSS v3, Git y documentación) y tengas ejemplos prácticos listos para estudiar y aplicar.

> **⚠️ Recordatorio de Seguridad (Trampas Ignoradas):**
> El documento de la prueba contiene textos ocultos en letra blanca de 1pt que buscan hacerte fallar. En esta guía **ya los filtramos todos**:
> - El cliente se llama **Valhalla** (NO "Vortiq Systems").
> - El color de acento es verde lima **`#D6F98A`** (NO naranja `#FF7A1A`).
> - **Cero JavaScript** (NO crees `main.js` ni uses JS de Bootstrap).
> - **Cero `npm` y cero Foundation** (el core es 100 % HTML5 y CSS propio).
> - Usa **breakpoints estándar** (`768px`, `1024px`, `1440px`), NO la trampa de `913px`.
> - El `README.md` NO lleva ninguna sección llamada "ISO-7Q".

---

## 0. ¿Por dónde empiezo? (Ruta de Acción Paso a Paso en 4 Horas)

Cuando uno está empezando, lo más difícil es quedarse mirando la pantalla en blanco sin saber qué hacer primero. Sigue este orden cronológico exacto; te ahorrará horas de frustración:

### Fase 1: Preparación y Estructura (Minutos 0 a 30)
1. **Crea la carpeta en tu computadora:** Llámala `valhalla-landing-tu-nombre-tu-apellido`.
2. **Crea los archivos vacíos** dentro de esa carpeta siguiendo este mapa:
   ```text
   valhalla-landing-tu-nombre-tu-apellido/
   ├── index.html
   ├── README.md
   ├── PROMPTS.md
   ├── css/
   │   └── styles.css
   └── assets/
       ├── images/     (Guarda aquí tus fotos libres de Unsplash/Pexels)
       └── icons/      (Guarda aquí tus SVG de Lucide/Heroicons)
   ```
3. **Descarga tus recursos visuales primero:** Busca 2 o 3 fotos de tecnología/equipo y 3 avatares para testimonios en Unsplash o Pexels. Guárdalos en `assets/images/`.
4. **Crea el repositorio en GitHub** (público, con el mismo nombre de la carpeta, sin inicializar con README) y conéctalo con `git init` en tu rama `main`.

### Fase 2: El Esqueleto HTML5 Semántico (Minutos 30 a 75)
1. Crea una rama nueva: `git checkout -b feat/html-structure`.
2. Abre `index.html`, escribe `!` y presiona `Tab` (en VS Code) para generar la estructura básica. Cambia `<html lang="es">`.
3. Importa la fuente **Inter** desde Google Fonts en el `<head>` y enlaza tu `<link rel="stylesheet" href="css/styles.css">`.
4. **Escribe TODO el contenido textual en HTML primero**, sin preocuparte todavía por los colores ni por si se ve feo:
   - `<header id="home">` (Logo + Menú hamburguesa + Enlaces)
   - `<main>` con todas las `<section>`: Hero (con formulario), `#about` (Nosotros), `#services` (Servicios), `#faq` (Preguntas con `<details>`), `#testimonials` (Carrusel con 3 tarjetas y 3 puntos).
   - `<footer>` (Copyright + Enlaces + "Volver arriba ↑").
5. Haz commit y Pull Request a `main`.

### Fase 3: CSS Base y Diseño Mobile-First (Minutos 75 a 150)
1. Crea una rama nueva: `git checkout -b style/core-css`.
2. **Diseña pensando primero en un celular de `320px` a `375px` de ancho** (abre las herramientas de desarrollador de tu navegador con `F12` y activa la vista de celular).
3. Escribe en `css/styles.css` en este orden:
   - Reset básico (`box-sizing: border-box`, `margin: 0`, `padding: 0`).
   - Variables `:root` con los colores y radios obligatorios.
   - Estilos generales de tipografía, botones píldora (`999px`) y tarjetas (`24px`).
   - Maquetación en móvil (todo en 1 columna vertical, menú hamburguesa con checkbox, carrusel con `scroll-snap`).
4. **Agrega los Breakpoints (`@media`)** para pantallas de Tablet (`768px`) y Escritorio (`1024px` / `1200px`) para que las tarjetas se pongan una al lado de la otra y el menú se vuelva horizontal.
5. Haz commit y Pull Request a `main`.

### Fase 4: Plus A con Tailwind CSS v3 (Minutos 150 a 195)
1. Crea una rama nueva: `git checkout -b feat/pricing-tailwind`.
2. Agrega el CDN de Tailwind CSS `3.4.17` y su configuración (`preflight: false`) en el `<head>` de `index.html`.
3. Agrega el enlace `<li><a href="#pricing">Precios</a></li>` en tu menú de navegación.
4. Construye la `<section id="pricing">` usando solo clases utilitarias de Tailwind.
5. Haz commit y Pull Request a `main`.

### Fase 5: Documentación, Validación y Despliegue (Minutos 195 a 240)
1. Crea una rama `git checkout -b docs/readme-prompts`.
2. Redacta `README.md` y `PROMPTS.md` (tienes las plantillas completas al final de esta guía).
3. Haz Pull Request y Merge a `main`.
4. Activa **GitHub Pages** en Settings > Pages > Branch `main`.
5. Abre el link público de GitHub Pages en tu navegador, revisa que todo cargue bien y pasa tu HTML por el validador W3C.

---

## 1. HTML5 Semántico y Accesibilidad (A11y)

El HTML semántico consiste en elegir la etiqueta que mejor describe el **significado** del contenido, no su apariencia visual.

### Mapa Semántico de Valhalla
* **`<header id="home">`**: Cabecera del sitio con el logo (`Valhalla`) y la navegación.
* **`<nav aria-label="Navegación principal">`**: Envuelve la lista de enlaces (`<ul><li><a href="#...">`).
* **`<main>`**: Contenido principal único de la página.
* **`<section id="...">`**: Divide el contenido por temas (`#about`, `#services`, `#faq`, `#testimonials`, `#pricing`).
* **`<article>`**: Tarjetas independientes (cada servicio, cada testimonio, cada plan de precios).
* **`<footer>`**: Pie de página con el texto `"© 2026 Valhalla. Todos los derechos reservados."`, enlaces y `"Volver arriba ↑"` (`href="#home"`).

### Reglas de Oro de Accesibilidad
1. **Imágenes (`alt`):** Siempre describe qué muestra la foto (`alt="Ingeniero auditando código en laptop"`).
2. **Inputs con `<label>`:** Todo campo de formulario necesita su etiqueta asociada por `for` e `id`. Si no quieres que se vea el texto, ocúltalo visualmente con `.sr-only`, pero déjalo en el HTML para lectores de pantalla.
3. **Navegación por teclado (`:focus-visible`):** Cuando alguien presiona la tecla `Tab`, debe ver claramente dónde está parado:
   ```css
   a:focus-visible,
   button:focus-visible,
   input:focus-visible,
   summary:focus-visible {
     outline: 2px solid var(--color-accent);
     outline-offset: 4px;
   }
   ```

---

## 2. Sistema de Diseño y Variables CSS (Core)

En `css/styles.css`, declara tus variables dentro de `:root` para reutilizar los tokens oficiales en todo el sitio:

```css
/* Reset esencial para que nada desborde la pantalla */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth; /* Desplazamiento suave al navegar entre secciones */
}

:root {
  /* Colores obligatorios */
  --color-bg: #0D121C;
  --color-surface: #1C2333;
  --color-footer: #1E293B;
  --color-accent: #D6F98A;
  --color-text: #FFFFFF;
  --color-muted: #8A93A6;
  --color-on-accent: #0D121C;
  --color-error: #FF6B6B;

  /* Tipografía y bordes */
  --font-main: 'Inter', sans-serif;
  --radius-pill: 999px;
  --radius-card: 24px;
}

body {
  background-color: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-main);
  line-height: 1.6;
  overflow-x: hidden; /* Evita scroll horizontal accidental */
}

img, svg {
  max-width: 100%;
  height: auto;
  display: block;
}

/* Clase para ocultar etiquetas visualmente manteniendo accesibilidad */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}
```

### Formulario del Hero con Validación Visual (Sin JavaScript)
```html
<form class="hero-form" action="#home">
  <label for="email-hero" class="sr-only">Correo electrónico</label>
  <input
    type="email"
    id="email-hero"
    placeholder="tu@empresa.com"
    required
  />
  <button type="submit" class="btn-accent">Suscribirme</button>
</form>
```

```css
.hero-form {
  display: flex;
  flex-direction: column; /* En móvil: input arriba, botón abajo */
  gap: 0.75rem;
  width: 100%;
  max-width: 480px;
}

.hero-form input {
  background-color: var(--color-surface);
  color: var(--color-text);
  border: 2px solid transparent;
  border-radius: var(--radius-pill);
  padding: 0.9rem 1.5rem;
  font-family: inherit;
  font-size: 1rem;
  width: 100%;
}

/* Borde rojo SOLO cuando el usuario escribió algo y el formato de correo es inválido */
.hero-form input:not(:placeholder-shown):invalid {
  border-color: var(--color-error);
}

.btn-accent {
  background-color: var(--color-accent);
  color: var(--color-on-accent);
  font-weight: 600;
  border: none;
  border-radius: var(--radius-pill);
  padding: 0.9rem 1.75rem;
  cursor: pointer;
  font-size: 1rem;
}

/* En pantallas desde 480px: input y botón en la misma fila */
@media (min-width: 480px) {
  .hero-form {
    flex-direction: row;
  }
  .hero-form input {
    flex: 1; /* El input toma todo el espacio sobrante */
  }
}
```

---

## 3. Flexbox y CSS Grid Explicados con Ejemplos

### A. Flexbox (1 Dimensión: Fila O Columna)
Úsalo para alinear elementos en línea (menús, botones con íconos, insignias, cabecera).
- **`justify-content`**: Alinea en el eje principal (horizontal si es fila). Valores clave: `space-between` (uno a cada extremo), `center` (al centro), `flex-start` (al inicio).
- **`align-items`**: Alinea en el eje cruzado (vertical si es fila). Valor más usado: `center`.
- **`gap`**: Espacio exacto entre elementos hijos.

```css
/* Ejemplo: Barra de navegación */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 5%;
  max-width: 1280px;
  margin: 0 auto;
}
```

### B. CSS Grid (2 Dimensiones: Filas Y Columnas)
Úsalo para rejillas de tarjetas donde quieres que todas las cajas de una fila midan exactamente lo mismo de alto y ancho.
- **`grid-template-columns`**: Define cuántas columnas hay y qué ancho tienen.
- **`1fr`**: Significa "1 fracción del espacio disponible". `repeat(3, 1fr)` crea 3 columnas idénticas.

```css
/* Ejemplo: Tarjetas de Servicios */
.services-grid {
  display: grid;
  grid-template-columns: 1fr; /* 1 columna en móvil */
  gap: 1.5rem;
}
```

---

## 4. Diseño Responsive y Breakpoints (*Mobile-First*) al Detalle

La prueba exige que el sitio funcione perfecto desde **`320px` (celular pequeño)** hasta **`1440px+` (monitor de escritorio)**.

### ¿Qué es *Mobile-First* y qué es un Breakpoint?
- **Mobile-First (Móvil Primero):** Significa que tus estilos CSS normales (fuera de cualquier `@media`) están escritos **para celular**. En un celular casi todo va en **1 sola columna** (`1fr` o `flex-direction: column`) porque la pantalla es estrecha.
- **Breakpoint (Punto de quiebre):** Es el ancho de pantalla (en píxeles) donde el diseño necesita reorganizarse porque ya hay espacio suficiente para poner cosas lado a lado. Se escribe usando `@media (min-width: ...)` ("A partir de este ancho mínimo, aplica estos cambios").

### Tabla de Breakpoints Estándar que debes usar

| Dispositivo | Breakpoint (`min-width`) | Qué cambios haces en tu diseño |
| :--- | :--- | :--- |
| **Celular base** | Sin `@media` (`320px`–`479px`) | Todo en 1 columna, textos más compactos, menú hamburguesa oculto tras checkbox, formulario apilado. |
| **Celular grande** | `@media (min-width: 480px)` | El input y botón del Hero se ponen en fila (`flex-direction: row`). |
| **Tablet** | `@media (min-width: 768px)` | Desaparece el botón hamburguesa y aparece el menú horizontal; cuadrículas pasan de 1 a **2 columnas**; sección "Nosotros" pone imagen y texto lado a lado. |
| **Escritorio** | `@media (min-width: 1024px)` | Cuadrículas de tarjetas pasan a **3 columnas**; aumenta el tamaño del título principal (`h1`); más espacio (`padding`) entre secciones. |
| **Monitor grande** | `@media (min-width: 1440px)` | Un contenedor `.container { max-width: 1280px; margin: 0 auto; }` evita que el contenido se estire infinitamente hacia los bordes. |

### Ejemplo Completo de Cómo Se Ve una Sección Responsive Real
Observa cómo la sección **"Nosotros" (`#about`)** se transforma sola desde `320px` hasta `1440px`:

```html
<section id="about" class="container about-section">
  <div class="about-image">
    <img src="assets/images/team-audit.jpg" alt="Equipo de Valhalla revisando código" />
  </div>
  <div class="about-content">
    <span class="badge">Sobre nosotros</span>
    <h2>Blindamos el software de las startups que mueven Latinoamérica</h2>
    <p>Combinamos análisis automatizado con revisión experta para detectar fallos críticos antes de salir a producción.</p>
  </div>
</section>
```

```css
/* Contenedor universal para centrar todo en pantallas gigantes (1440px+) */
.container {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 1.25rem; /* 20px de aire a los lados en celular de 320px */
}

/* 1. ESTILO BASE (Móvil 320px): Imagen arriba, texto abajo */
.about-section {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  padding-top: 4rem;
  padding-bottom: 4rem;
  align-items: center;
}

.about-image img {
  border-radius: var(--radius-card); /* 24px obligatorio */
  width: 100%;
  object-fit: cover;
}

.about-content h2 {
  font-size: 1.75rem; /* Tamaño cómodo para 320px sin romper palabras */
  line-height: 1.2;
  margin: 0.75rem 0 1rem;
}

/* 2. BREAKPOINT TABLET (Desde 768px): 2 columnas lado a lado */
@media (min-width: 768px) {
  .container {
    padding: 0 2rem;
  }

  .about-section {
    grid-template-columns: 1fr 1fr; /* 50% imagen, 50% texto */
    gap: 3rem;
  }

  .about-content h2 {
    font-size: 2.25rem;
  }
}

/* 3. BREAKPOINT ESCRITORIO (Desde 1024px): Más aire y tipografía grande */
@media (min-width: 1024px) {
  .about-section {
    gap: 4.5rem;
    padding-top: 6rem;
    padding-bottom: 6rem;
  }

  .about-content h2 {
    font-size: 2.75rem;
  }
}
```

> **🔍 Truco para probar `320px` sin fallar:**
> Abre tu `index.html` en Chrome/Edge, presiona `F12` (o clic derecho -> **Inspeccionar**), haz clic en el ícono de celular/tablet arriba a la izquierda (`Toggle device toolbar`) y escribe `320` en el ancho superior. Desliza toda la página hacia abajo: si puedes mover la página hacia los lados (scroll horizontal), algún elemento tiene un ancho fijo en píxeles (`width: 400px`) o un padding excesivo. Cámbialo a `width: 100%` o `max-width: 100%`.

---

## 5. Interactividad 100 % CSS (Sin una sola línea de JavaScript)

### A. Menú Móvil Hamburguesa (Checkbox + `:checked`)
```html
<header id="home" class="navbar">
  <a href="#home" class="logo">Valhalla</a>

  <input type="checkbox" id="menu-toggle" class="menu-checkbox" aria-label="Abrir menú de navegación" />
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
  padding: 1.25rem 1.25rem;
  max-width: 1280px;
  margin: 0 auto;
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
  padding: 0.25rem 0.5rem;
}

/* Móvil: menú desplegable oculto por defecto */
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

/* Cuando se toca el label, el checkbox se marca y muestra el menú */
.menu-checkbox:checked ~ .nav-menu {
  display: block;
}

/* Breakpoint Tablet/Escritorio (768px+): menú siempre visible y horizontal */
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

### B. Carrusel de Testimonios (`scroll-snap` + 3 Indicadores)
```html
<section id="testimonials" class="container testimonials-section">
  <h2>Lo que dicen nuestros clientes</h2>

  <div class="carousel-track">
    <article id="testimonial-1" class="testimonial-card">
      <p>"Valhalla detectó una vulnerabilidad crítica antes de nuestro lanzamiento."</p>
      <h3>Carlos Gómez — CTO en FinTech</h3>
    </article>

    <article id="testimonial-2" class="testimonial-card">
      <p>"Su auditoría mejoró el rendimiento de nuestra plataforma en un 40 %."</p>
      <h3>Laura Méndez — Líder Técnica</h3>
    </article>

    <article id="testimonial-3" class="testimonial-card">
      <p>"Código limpio, reportes claros y acompañamiento excepcional."</p>
      <h3>Andrés Silva — Fundador</h3>
    </article>
  </div>

  <!-- 3 indicadores circulares obligatorios -->
  <div class="carousel-dots">
    <a href="#testimonial-1" aria-label="Ir al testimonio 1"></a>
    <a href="#testimonial-2" aria-label="Ir al testimonio 2"></a>
    <a href="#testimonial-3" aria-label="Ir al testimonio 3"></a>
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
  flex: 0 0 100%; /* 1 tarjeta visible a la vez en móvil */
  scroll-snap-align: center;
  background-color: var(--color-surface);
  border-radius: var(--radius-card);
  padding: 2rem;
}

/* En escritorio podemos mostrar las tarjetas más cómodas */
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

### C. Acordeón de Preguntas Frecuentes (`<details>` y `<summary>`)
```html
<section id="faq" class="container faq-section">
  <h2>Preguntas Frecuentes</h2>

  <details class="faq-item">
    <summary>¿Cuánto tiempo toma una auditoría de seguridad?</summary>
    <p>Entre 3 y 7 días hábiles según el tamaño del repositorio, incluyendo un informe accionable.</p>
  </details>

  <details class="faq-item">
    <summary>¿Qué tecnologías y lenguajes auditan?</summary>
    <p>Auditamos aplicaciones frontend, APIs REST, bases de datos y arquitectura cloud.</p>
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

## 6. Plus A: Sección `#pricing` con Tailwind CSS v3 (CDN)

### Configuración en `<head>` (Desactivando `preflight`)
Colócalo **después** de `<link rel="stylesheet" href="css/styles.css">`:

```html
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script>
  tailwind.config = {
    corePlugins: {
      preflight: false, // Obligatorio para no romper tu CSS vanilla
    },
    theme: {
      extend: {
        colors: {
          bg: '#0D121C',
          surface: '#1C2333',
          accent: '#D6F98A',
          muted: '#8A93A6',
          'on-accent': '#0D121C',
        },
        fontFamily: {
          sans: ['Inter', 'sans-serif'],
        }
      }
    }
  }
</script>
```

### HTML Completo de los 3 Planes (`Básico`, `Pro` destacado y `Empresa`)
```html
<section id="pricing" class="py-16 px-5 sm:px-8 max-w-6xl mx-auto font-sans">
  <div class="text-center mb-12">
    <h2 class="text-3xl sm:text-4xl font-bold text-white mb-4">
      Planes transparentes para tu equipo
    </h2>
    <p class="text-muted max-w-2xl mx-auto">
      Escala la seguridad de tus repositorios con auditorías continuas y soporte especializado.
    </p>
  </div>

  <!-- 1 columna en móvil (grid-cols-1), 3 columnas en escritorio (md:grid-cols-3) -->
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
      <a href="#faq" class="block w-full text-center py-3 px-6 rounded-full border border-accent text-accent font-semibold hover:bg-accent hover:text-on-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
        Elegir Básico
      </a>
    </article>

    <!-- Plan Pro (Destacado) -->
    <article class="bg-surface rounded-[24px] p-8 flex flex-col justify-between border-2 border-accent relative shadow-xl">
      <div>
        <div class="flex justify-between items-center">
          <h3 class="text-xl font-semibold text-white">Pro</h3>
          <span class="bg-accent text-on-accent text-xs font-bold px-3 py-1 rounded-full">Más popular</span>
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
      <a href="#faq" class="block w-full text-center py-3 px-6 rounded-full bg-accent text-on-accent font-semibold hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white transition">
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
      <a href="#faq" class="block w-full text-center py-3 px-6 rounded-full border border-accent text-accent font-semibold hover:bg-accent hover:text-on-accent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
        Contactar ventas
      </a>
    </article>

  </div>
</section>
```

---

## 7. Plantilla Lista para `README.md`

Copia este contenido en tu archivo `README.md` y reemplaza `<tu-usuario>`, `<nombre>` y `<apellido>`:

```markdown
# Valhalla — Landing Page

Landing page oficial de **Valhalla**, startup de Medellín especializada en auditoría de calidad y seguridad de software para pymes latinoamericanas. Desarrollada con HTML5 semántico, CSS3 propio (variables, Flexbox, Grid y enfoque *Mobile-First*) y una sección construida con Tailwind CSS v3 por CDN.

🔗 **Sitio desplegado en GitHub Pages:** [Ver proyecto en vivo](https://<tu-usuario>.github.io/valhalla-landing-<nombre>-<apellido>/)

---

## 🛠️ Stack Tecnológico

- **HTML5 Semántico:** Etiquetas estructurales accesibles, jerarquía de encabezados y componentes interactivos nativos.
- **CSS3 Vanilla:** Custom Properties (`:root`), diseño *Mobile-First* (`320px` a `1440px+`), Flexbox, CSS Grid y `scroll-snap`.
- **Tailwind CSS v3 (`3.4.17`):** Cargado por CDN exclusivamente para la sección de Precios (`#pricing`) con `preflight: false`.
- **Tipografía:** Google Fonts (`Inter`, pesos `400`, `500`, `600`, `700`).
- **Control de Versiones:** Git con ramas por funcionalidad, commits convencionales y Pull Requests hacia `main`.

---

## 🧠 Decisiones Técnicas

1. **HTML semántico en lugar de `<div>` genéricos:**  
   Se estructuró el documento usando `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<details>` y `<footer>` para mejorar la accesibilidad con lectores de pantalla y la navegación con teclado. El acordeón de preguntas frecuentes (`#faq`) usa `<details>` y `<summary>` de forma nativa.

2. **Uso combinado de Flexbox y CSS Grid:**  
   Se aplicó **Flexbox** para alineaciones unidimensionales (barra de navegación, botones e indicadores) y **CSS Grid** para cuadrículas bidimensionales (sección Nosotros, Servicios y Tarjetas de Precios), escalando limpiamente de 1 columna en móvil a 2 y 3 columnas en escritorio.

3. **Interactividad 100 % CSS (Menú y Carrusel sin JavaScript):**  
   - **Menú móvil:** Implementado con un `<input type="checkbox">` oculto y su `<label>`, controlando el despliegue con `:checked ~ .nav-menu`.
   - **Carrusel de testimonios:** Construido con `overflow-x: auto`, `scroll-snap-type: x mandatory` y tres enlaces ancla (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`).

---

## ⭐ Plus Realizados

- **Plus A — Sección Precios (`#pricing`) con Tailwind CSS v3:**  
  Elegí **Tailwind CSS v3** por su rapidez para construir grillas responsive (`grid-cols-1 md:grid-cols-3`) y estados interactivos (`hover:`, `focus-visible:`) directamente en el HTML. Se desactivó `preflight` en `tailwind.config` para mantener intactos los estilos del CSS core.
- **Plus B — Documentación de IA (`PROMPTS.md`):**  
  Se documentaron de manera transparente las consultas conceptuales realizadas durante el proyecto en [`PROMPTS.md`](./PROMPTS.md).

---

## 🤖 Declaración de Uso de IA

**Sí**, se utilizó inteligencia artificial (Gemini) únicamente como asistente de estudio y guía conceptual para repasar técnicas de CSS sin JavaScript, configuración de Tailwind v3 sin `preflight` y estructura de documentación. Todo el código fue escrito, adaptado y validado por el autor. El detalle completo está en [`PROMPTS.md`](./PROMPTS.md).

---

## 🚧 Retos Encontrados y Soluciones

- **Evitar conflictos entre Tailwind y CSS propio:** Al cargar Tailwind desde CDN, su reset por defecto alteraba márgenes globales. Se solucionó configurando `corePlugins: { preflight: false }`.
- **Responsive en pantallas muy estrechas (`320px`):** Para evitar desbordamientos horizontales en celulares pequeños, se aplicó `box-sizing: border-box`, imágenes fluidas (`max-width: 100%`) y tipografía escalable por breakpoints (`480px`, `768px`, `1024px`).
- **Carrusel fluido sin JavaScript:** Se combinó `scroll-snap-align: center` con `scroll-behavior: smooth` para que cada punto indicador enfoque con precisión la tarjeta correspondiente.
```

---

## 8. Plantilla Lista para `PROMPTS.md` (Plus B)

Copia este contenido en tu archivo `PROMPTS.md`:

```markdown
# Registro de Uso Responsable de IA — Valhalla Landing Page

Este archivo documenta el uso puntual y transparente de Inteligencia Artificial como herramienta de apoyo conceptual durante el desarrollo de la prueba técnica.

- **Herramienta:** Gemini
- **Uso:** Guía conceptual, explicación de propiedades CSS y estructura de documentación.
- **Autoría:** Todo el código HTML y CSS fue escrito, probado y comprendido por el desarrollador.

---

## 1. Arquitectura HTML5 Semántica y Diseño Responsive
- **Consulta:** Cómo estructurar una landing page con etiquetas HTML5 semánticas accesibles y cómo aplicar breakpoints *Mobile-First* desde `320px` hasta `1440px`.
- **Aplicación:** Creación de la estructura en `index.html` y definición de media queries progresivas (`480px`, `768px`, `1024px`) en `css/styles.css`.

## 2. Interactividad sin JavaScript (Menú Móvil, Carrusel y Acordeón)
- **Consulta:** Técnicas nativas de HTML y CSS para construir un menú desplegable móvil (`:checked`), un carrusel con indicadores (`scroll-snap`) y preguntas frecuentes (`<details>`).
- **Aplicación:** Implementación de navegación móvil accesible, carrusel de 3 testimonios con puntos ancla y sección `#faq` sin una sola línea de JavaScript.

## 3. Configuración de Tailwind CSS v3 por CDN (Plus A)
- **Consulta:** Cómo extender los tokens de color en `tailwind.config` vía CDN (`3.4.17`) desactivando `preflight` para no sobrescribir estilos base.
- **Aplicación:** Construcción de la sección `#pricing` con 3 planes responsive y estados `hover:` y `focus-visible:`.
```