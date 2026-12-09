# 📚 Guía Maestra Completa: Proyecto Landing Page "Valhalla"

Esta guía reúne **ambos enfoques** para que domines el proyecto al 100 % y cumplas estrictamente con todas las reglas oficiales de la prueba técnica:

1. **Parte 1 (El Core Oficial — 100 % HTML5 Semántico + CSS3 Vanilla):** El código completo de `index.html` y `css/styles.css` con todas las secciones unidas (Navbar con menú móvil sin JS, Hero con validación, Nosotros, Servicios, FAQ con `<details>`, Carrusel con `scroll-snap` y Footer), más la sección `#pricing` del Plus A integrada de forma segura con Tailwind v3 (`preflight: false`).
2. **Parte 2 (Referencia 100 % Tailwind CSS v3):** El diccionario detallado de utilidades, breakpoints (`sm:`, `md:`, `lg:`, `xl:`, `2xl:`), prefijos interactivos (`peer-checked:`, `group-open:`) y la versión practicada exclusivamente con Tailwind.

> **⚠️ Recordatorio de reglas oficiales (Trampas ocultas ignoradas):**
> * La marca es **Valhalla** (NO "Vortiq Systems").
> * El color de acento es **`#D6F98A`** (NO naranja `#FF7A1A`).
> * **Cero JavaScript propio**, **cero `npm`** y **cero frameworks en el core**.
> * Breakpoints estándar *Mobile-First* (`480px`, `768px`, `1024px`, `1440px`), ignorando la trampa del `913px`.

---

## 📑 Tabla de Contenidos

* [Parte 1: Solución Oficial 100 % HTML5 + CSS3 Vanilla (Con Plus A)](#parte-1-solución-oficial-100--html5--css3-vanilla-con-plus-a)
  * [1. Estructura de Carpetas del Repositorio](#1-estructura-de-carpetas-del-repositorio)
  * [2. Archivo Maestro `index.html` Completo](#2-archivo-maestro-indexhtml-completo)
  * [3. Archivo Maestro `css/styles.css` Completo (Mobile-First)](#3-archivo-maestro-cssstylescss-completo-mobile-first)
* [Parte 2: Guía de Estudio 100 % Tailwind CSS v3](#parte-2-guía-de-estudio-100--tailwind-css-v3)
  * [4. Sistema de Breakpoints en Tailwind](#4-sistema-de-breakpoints-en-tailwind)
  * [5. Diccionario de Clases Utilitarias y Prefijos sin JS](#5-diccionario-de-clases-utilitarias-y-prefijos-sin-js)

---

# Parte 1: Solución Oficial 100 % HTML5 + CSS3 Vanilla (Con Plus A)

Esta es la arquitectura exacta que pide la rúbrica: el núcleo de la página estilizado con **CSS propio (`css/styles.css`)** usando variables, Flexbox y Grid, y únicamente la sección `#pricing` construida con **Tailwind CSS v3 (`3.4.17`)** desactivando `preflight`.

## 1. Estructura de Carpetas del Repositorio

```text
valhalla-landing-<nombre>-<apellido>/
├── index.html          # Página única con HTML5 semántico
├── css/
│   └── styles.css      # Estilos vanilla propios (Variables, Flexbox, Grid, Responsive)
├── assets/
│   ├── images/         # Fotos optimizadas (ej. about-team.jpg)
│   └── icons/          # Íconos SVG libres (Lucide o Heroicons)
├── README.md           # Documentación técnica y decisiones
└── PROMPTS.md          # Registro transparente de consultas de IA
```

## 2. Archivo Maestro `index.html` Completo

Incluye **todos los features unidos**: encabezado fijo con menú hamburguesa controlado por `:checked`, Hero con validación nativa de correo, Nosotros en 2 columnas, Servicios en Grid, Preguntas Frecuentes nativas con `<details>`, Carrusel de Testimonios por anclas (`#testimonial-1`, `2`, `3`), Precios en Tailwind v3 y Pie de página con "Volver arriba ↑".

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Valhalla audita la calidad y seguridad del software de pymes latinoamericanas.">
  <title>Valhalla — Auditoría de Calidad y Seguridad de Software</title>

  <!-- Google Fonts: Inter (400, 500, 600, 700) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- CSS Vanilla Propio (Core) -->
  <link rel="stylesheet" href="css/styles.css">

  <!-- Plus A: Tailwind CSS v3.4.17 por CDN (con preflight desactivado para no romper styles.css) -->
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script>
    tailwind.config = {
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
<body>

  <!-- 1. ENCABEZADO Y MENÚ RESPONSIVE SIN JAVASCRIPT -->
  <header class="site-header">
    <div class="container header-inner">
      <a href="#home" class="brand-logo">Valhalla</a>

      <!-- Checkbox invisible para controlar el menú móvil con CSS -->
      <input type="checkbox" id="menu-toggle" class="menu-checkbox" aria-label="Abrir menú de navegación">
      <label for="menu-toggle" class="menu-button" aria-hidden="true">☰</label>

      <nav class="main-nav" aria-label="Navegación principal">
        <ul class="nav-list">
          <li><a href="#home" class="nav-link">Inicio</a></li>
          <li><a href="#about" class="nav-link">Nosotros</a></li>
          <li><a href="#services" class="nav-link">Servicios</a></li>
          <li><a href="#faq" class="nav-link">Preguntas</a></li>
          <li><a href="#testimonials" class="nav-link">Testimonios</a></li>
          <li><a href="#pricing" class="nav-link nav-link-accent">Precios</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <!-- 2. HERO -->
    <section id="home" class="hero-section">
      <div class="container hero-inner">
        <h1 class="hero-title">
          <span class="text-accent">Soluciones inteligentes para hacer crecer</span> tu negocio en línea
        </h1>
        <p class="hero-description">
          Auditamos tu código, detectamos riesgos antes de que lleguen a producción y te ayudamos a lanzar software confiable.
        </p>
        <form action="#home" class="hero-form">
          <label for="hero-email" class="sr-only">Correo electrónico</label>
          <input
            id="hero-email"
            type="email"
            class="hero-input"
            placeholder="Ingresa tu correo corporativo"
            required
          >
          <button type="submit" class="btn-primary">Suscribirme</button>
        </form>
      </div>
    </section>

    <!-- 3. NOSOTROS -->
    <section id="about" class="section-block">
      <div class="container about-grid">
        <div class="about-content">
          <span class="badge-pill">Sobre Valhalla</span>
          <h2 class="section-title">Ingeniería de seguridad y calidad nacida en Medellín</h2>
          <p class="section-text">
            Acompañamos a pymes y startups latinoamericanas a blindar sus aplicaciones antes de escalar, combinando análisis automatizado con revisión experta.
          </p>
        </div>
        <div class="about-media">
          <img
            src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80"
            alt="Equipo de ingeniería de Valhalla colaborando en una auditoría de software"
            class="about-image"
          >
        </div>
      </div>
    </section>

    <!-- 4. SERVICIOS -->
    <section id="services" class="section-block">
      <div class="container">
        <header class="section-header">
          <h2 class="section-title">Nuestros Servicios</h2>
          <p class="section-subtitle">Cobertura integral para cada etapa del ciclo de desarrollo.</p>
        </header>

        <div class="services-grid">
          <article class="surface-card">
            <span class="service-number">01</span>
            <h3 class="card-title">Auditoría de Código</h3>
            <p class="card-text">Detectamos deuda técnica, cuellos de botella y malas prácticas antes de salir a producción.</p>
          </article>

          <article class="surface-card">
            <span class="service-number">02</span>
            <h3 class="card-title">Seguridad Aplicativa</h3>
            <p class="card-text">Identificamos vulnerabilidades OWASP Top 10 y protegemos los datos sensibles de tus usuarios.</p>
          </article>

          <article class="surface-card">
            <span class="service-number">03</span>
            <h3 class="card-title">QA Automatizado</h3>
            <p class="card-text">Implementamos flujos de pruebas continuas para que cada despliegue sea rápido y seguro.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- 5. PREGUNTAS FRECUENTES (FAQ SIN JAVASCRIPT) -->
    <section id="faq" class="section-block">
      <div class="container faq-container">
        <header class="section-header">
          <h2 class="section-title">Preguntas frecuentes</h2>
        </header>

        <div class="faq-list">
          <details class="faq-item">
            <summary class="faq-question">
              <span>¿Cuánto tarda una auditoría de seguridad?</span>
              <span class="faq-icon" aria-hidden="true">▼</span>
            </summary>
            <p class="faq-answer">
              Dependiendo del tamaño de tus repositorios, entregamos el diagnóstico inicial entre 3 y 7 días hábiles.
            </p>
          </details>

          <details class="faq-item">
            <summary class="faq-question">
              <span>¿Qué lenguajes y frameworks auditan?</span>
              <span class="faq-icon" aria-hidden="true">▼</span>
            </summary>
            <p class="faq-answer">
              Auditamos aplicaciones web y móviles construidas en JavaScript/TypeScript, Python, Java, Go y PHP.
            </p>
          </details>
        </div>
      </div>
    </section>

    <!-- 6. TESTIMONIOS (CARRUSEL SIN JAVASCRIPT) -->
    <section id="testimonials" class="section-block">
      <div class="container">
        <header class="section-header">
          <h2 class="section-title">Lo que dicen nuestros clientes</h2>
        </header>

        <div class="carousel-track">
          <article id="testimonial-1" class="surface-card testimonial-card">
            <p class="card-text">"Valhalla encontró vulnerabilidades críticas en nuestra API días antes del lanzamiento."</p>
            <h3 class="author-name">Carlos Gómez</h3>
            <span class="author-role">CTO en FinTech Medellín</span>
          </article>

          <article id="testimonial-2" class="surface-card testimonial-card">
            <p class="card-text">"El reporte técnico fue tan claro que nuestro equipo corrigió todo en una semana."</p>
            <h3 class="author-name">Laura Méndez</h3>
            <span class="author-role">Líder de Ingeniería</span>
          </article>

          <article id="testimonial-3" class="surface-card testimonial-card">
            <p class="card-text">"Ahora desplegamos cada semana con total confianza en la calidad del código."</p>
            <h3 class="author-name">Andrés Silva</h3>
            <span class="author-role">Fundador &amp; CEO</span>
          </article>
        </div>

        <div class="carousel-dots">
          <a href="#testimonial-1" class="carousel-dot" aria-label="Ir al testimonio 1"></a>
          <a href="#testimonial-2" class="carousel-dot" aria-label="Ir al testimonio 2"></a>
          <a href="#testimonial-3" class="carousel-dot" aria-label="Ir al testimonio 3"></a>
        </div>
      </div>
    </section>

    <!-- 7. PRECIOS (PLUS A CON TAILWIND CSS V3) -->
    <section id="pricing" class="scroll-mt-24 w-full max-w-[1140px] mx-auto px-5 py-16">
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
          <a href="#faq" class="block w-full text-center py-3 px-6 rounded-pill border border-accent text-accent font-semibold no-underline hover:bg-accent hover:text-onAccent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
            Comenzar con Básico
          </a>
        </article>

        <!-- Plan Pro -->
        <article class="bg-surface rounded-card p-8 flex flex-col justify-between border-2 border-accent">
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
          <a href="#faq" class="block w-full text-center py-3 px-6 rounded-pill bg-accent text-onAccent font-semibold no-underline hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white transition">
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
          <a href="#faq" class="block w-full text-center py-3 px-6 rounded-pill border border-accent text-accent font-semibold no-underline hover:bg-accent hover:text-onAccent focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-accent transition">
            Contactar a Empresa
          </a>
        </article>
      </div>
    </section>
  </main>

  <!-- 8. PIE DE PÁGINA -->
  <footer class="site-footer">
    <div class="container footer-inner">
      <p class="footer-copy">© 2026 Valhalla. Todos los derechos reservados.</p>
      <nav class="footer-nav" aria-label="Enlaces del pie de página">
        <a href="#about" class="footer-link">Nosotros</a>
        <a href="#services" class="footer-link">Servicios</a>
        <a href="#testimonials" class="footer-link">Testimonios</a>
        <a href="#home" class="footer-link footer-top-link">Volver arriba ↑</a>
      </nav>
    </div>
  </footer>

</body>
</html>
```

## 3. Archivo Maestro `css/styles.css` Completo (Mobile-First)

Este archivo contiene **todo el CSS vanilla** del core: tokens oficiales en `:root`, reset con `box-sizing`, accesibilidad `:focus-visible`, menú hamburguesa con `:checked`, validación de formulario con `:not(:placeholder-shown):invalid`, acordeón FAQ, carrusel horizontal con `scroll-snap` y las *Media Queries* oficiales (`480px`, `768px`, `1024px`).

```css
/* ==========================================================================
   1. TOKENS OFICIALES DEL SISTEMA DE DISEÑO VALHALLA
   ========================================================================== */
:root {
  --color-bg: #0D121C;
  --color-surface: #1C2333;
  --color-footer: #1E293B;
  --color-accent: #D6F98A;
  --color-text: #FFFFFF;
  --color-muted: #8A93A6;
  --color-on-accent: #0D121C;
  --color-error: #FF6B6B;

  --font-main: 'Inter', sans-serif;
  --radius-pill: 999px;
  --radius-card: 24px;
}

/* ==========================================================================
   2. RESET BASE Y ACCESIBILIDAD
   ========================================================================== */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background-color: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-main);
  line-height: 1.6;
  overflow-x: hidden;
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
  text-decoration: none;
}

ul {
  list-style: none;
}

/* Foco visible obligatorio para navegación con teclado */
a:focus-visible,
button:focus-visible,
input:focus-visible,
summary:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 4px;
}

/* Ocultar visualmente elementos manteniendo lectura en lectores de pantalla */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
}

/* Contenedor principal reutilizable */
.container {
  width: 100%;
  max-width: 1140px;
  margin: 0 auto;
  padding: 0 20px;
}

.section-block {
  padding: 64px 0;
  scroll-margin-top: 80px;
}

.section-header {
  text-align: center;
  margin-bottom: 40px;
}

.section-title {
  font-size: 1.75rem;
  font-weight: 700;
  line-height: 1.25;
  margin-bottom: 12px;
}

.section-subtitle,
.section-text {
  color: var(--color-muted);
  max-width: 620px;
  margin: 0 auto;
}

.text-accent {
  color: var(--color-accent);
}

.surface-card {
  background-color: var(--color-surface);
  border-radius: var(--radius-card);
  padding: 28px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* ==========================================================================
   3. ENCABEZADO Y MENÚ MÓVIL SIN JAVASCRIPT (:checked)
   ========================================================================== */
.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background-color: rgba(13, 18, 28, 0.95);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.header-inner {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  padding-top: 16px;
  padding-bottom: 16px;
}

.brand-logo {
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.menu-checkbox {
  display: none;
}

.menu-button {
  font-size: 1.5rem;
  cursor: pointer;
  padding: 4px 8px;
  user-select: none;
}

.main-nav {
  display: none;
  width: 100%;
  margin-top: 16px;
  background-color: var(--color-surface);
  padding: 20px;
  border-radius: 16px;
}

/* Cuando se marca el checkbox, se despliega el menú móvil */
.menu-checkbox:checked ~ .main-nav {
  display: block;
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.nav-link {
  font-weight: 500;
  transition: color 0.2s ease;
}

.nav-link:hover {
  color: var(--color-accent);
}

.nav-link-accent {
  color: var(--color-accent);
  font-weight: 600;
}

/* ==========================================================================
   4. HERO Y FORMULARIO VALIDADO SIN JS
   ========================================================================== */
.hero-section {
  padding: 64px 0 80px;
  text-align: center;
}

.hero-inner {
  max-width: 820px;
}

.hero-title {
  font-size: 2rem;
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: 20px;
}

.hero-description {
  color: var(--color-muted);
  font-size: 1rem;
  max-width: 600px;
  margin: 0 auto 32px;
}

.hero-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 500px;
  margin: 0 auto;
}

.hero-input {
  width: 100%;
  padding: 14px 24px;
  border-radius: var(--radius-pill);
  border: 1px solid rgba(255, 255, 255, 0.12);
  background-color: var(--color-surface);
  color: var(--color-text);
  font-family: inherit;
  font-size: 0.95rem;
}

.hero-input::placeholder {
  color: var(--color-muted);
}

.hero-input:focus {
  outline: none;
  border-color: var(--color-accent);
}

/* Estado de error solo cuando el usuario escribe un correo inválido */
.hero-input:not(:placeholder-shown):invalid {
  border-color: var(--color-error);
}

.btn-primary {
  padding: 14px 28px;
  border-radius: var(--radius-pill);
  border: none;
  background-color: var(--color-accent);
  color: var(--color-on-accent);
  font-family: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.btn-primary:hover {
  opacity: 0.9;
}

/* ==========================================================================
   5. SECCIÓN NOSOTROS (ABOUT)
   ========================================================================== */
.about-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 32px;
  align-items: center;
}

.about-content .section-text {
  margin: 0;
}

.badge-pill {
  display: inline-block;
  background-color: rgba(214, 249, 138, 0.15);
  color: var(--color-accent);
  font-size: 0.85rem;
  font-weight: 600;
  padding: 6px 16px;
  border-radius: var(--radius-pill);
  margin-bottom: 16px;
}

.about-media {
  background-color: var(--color-surface);
  padding: 16px;
  border-radius: var(--radius-card);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.about-image {
  width: 100%;
  height: 280px;
  object-fit: cover;
  border-radius: 16px;
}

/* ==========================================================================
   6. SERVICIOS (GRID)
   ========================================================================== */
.services-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
}

.service-number {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background-color: rgba(214, 249, 138, 0.15);
  color: var(--color-accent);
  font-weight: 700;
  margin-bottom: 20px;
}

.card-title {
  font-size: 1.2rem;
  font-weight: 700;
  margin-bottom: 10px;
}

.card-text {
  color: var(--color-muted);
  font-size: 0.95rem;
}

/* ==========================================================================
   7. PREGUNTAS FRECUENTES (ACORDEÓN NATIVO SIN JS)
   ========================================================================== */
.faq-container {
  max-width: 760px;
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.faq-item {
  background-color: var(--color-surface);
  border-radius: 16px;
  padding: 20px 24px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
  cursor: pointer;
  list-style: none;
}

.faq-question::-webkit-details-marker {
  display: none;
}

.faq-icon {
  color: var(--color-accent);
  transition: transform 0.2s ease;
}

.faq-item[open] .faq-icon {
  transform: rotate(180deg);
}

.faq-answer {
  color: var(--color-muted);
  margin-top: 14px;
  font-size: 0.95rem;
}

/* ==========================================================================
   8. CARRUSEL DE TESTIMONIOS SIN JAVASCRIPT (SCROLL-SNAP)
   ========================================================================== */
.carousel-track {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  gap: 24px;
  padding-bottom: 12px;
}

.testimonial-card {
  min-width: 100%;
  scroll-snap-align: center;
  scroll-margin-top: 110px;
}

.author-name {
  font-size: 1rem;
  font-weight: 600;
  margin-top: 20px;
}

.author-role {
  color: var(--color-accent);
  font-size: 0.85rem;
}

.carousel-dots {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-top: 20px;
}

.carousel-dot {
  width: 12px;
  height: 12px;
  border-radius: var(--radius-pill);
  background-color: var(--color-muted);
  transition: background-color 0.2s ease;
}

.carousel-dot:hover {
  background-color: var(--color-accent);
}

/* ==========================================================================
   9. PIE DE PÁGINA (FOOTER)
   ========================================================================== */
.site-footer {
  background-color: var(--color-footer);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  margin-top: 48px;
}

.footer-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding-top: 36px;
  padding-bottom: 36px;
  text-align: center;
}

.footer-copy {
  color: var(--color-muted);
  font-size: 0.875rem;
}

.footer-nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 24px;
  font-size: 0.9rem;
}

.footer-link:hover {
  color: var(--color-accent);
}

.footer-top-link {
  color: var(--color-accent);
  font-weight: 600;
}

/* ==========================================================================
   10. MEDIA QUERIES (MOBILE-FIRST: 480px, 768px, 1024px)
   ========================================================================== */

/* Celulares grandes en horizontal (480px+) */
@media (min-width: 480px) {
  .hero-form {
    flex-direction: row;
  }

  .btn-primary {
    flex-shrink: 0;
  }
}

/* Tablets (768px+) */
@media (min-width: 768px) {
  .menu-button {
    display: none;
  }

  .main-nav {
    display: block;
    width: auto;
    margin-top: 0;
    background-color: transparent;
    padding: 0;
  }

  .nav-list {
    flex-direction: row;
    gap: 28px;
  }

  .hero-title {
    font-size: 2.75rem;
  }

  .section-title {
    font-size: 2.25rem;
  }

  .services-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .testimonial-card {
    min-width: calc(50% - 12px);
  }

  .footer-inner {
    flex-direction: row;
    justify-content: space-between;
    text-align: left;
  }
}

/* Escritorio / Laptops (1024px+) */
@media (min-width: 1024px) {
  .hero-title {
    font-size: 3.25rem;
  }

  .about-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 48px;
  }

  .services-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .testimonial-card {
    min-width: calc(33.333% - 16px);
  }
}
```

---

# Parte 2: Guía de Estudio 100 % Tailwind CSS v3

Si deseas repasar cómo se construye cada utilidad en Tailwind CSS v3 (por ejemplo, para dominar la sección `#pricing` del Plus A), aquí tienes el resumen técnico:

## 4. Sistema de Breakpoints en Tailwind

| Prefijo | Ancho mínimo (`min-width`) | Dispositivo típico | Equivalente en CSS Vanilla |
| :--- | :--- | :--- | :--- |
| *(sin prefijo)* | `0px` (base `320px`) | Celulares pequeños | Estilos base fuera de `@media` |
| **`sm:`** | `640px` | Celulares grandes | `@media (min-width: 640px)` |
| **`md:`** | `768px` | Tablets verticales | `@media (min-width: 768px)` |
| **`lg:`** | `1024px` | Laptops y monitores | `@media (min-width: 1024px)` |
| **`xl:`** | `1280px` | Monitores de escritorio | `@media (min-width: 1280px)` |
| **`2xl:`** | `1536px` | Pantallas anchas (`1440px+`) | `@media (min-width: 1536px)` |

## 5. Diccionario de Clases Utilitarias y Prefijos sin JS

* **Espaciado (`1 unidad = 4px`):** `p-8` (`padding: 32px`), `px-5` (`padding-left/right: 20px`), `py-16` (`padding-top/bottom: 64px`), `mb-4` (`margin-bottom: 16px`), `mx-auto` (`margin: 0 auto`).
* **Flexbox y Grid:** `flex`, `flex-col`, `md:flex-row`, `justify-between`, `items-center`, `gap-8`, `grid`, `grid-cols-1`, `md:grid-cols-3`.
* **Tokens Valhalla en `tailwind.config`:** `bg-bg` (`#0D121C`), `bg-surface` (`#1C2333`), `bg-accent` (`#D6F98A`), `text-muted` (`#8A93A6`), `text-onAccent` (`#0D121C`), `rounded-card` (`24px`), `rounded-pill` (`999px`).
* **Prefijos interactivos sin JS:**
  * `hover:bg-accent`: cambia el fondo al pasar el ratón.
  * `focus-visible:ring-2 focus-visible:ring-accent`: resalta el foco al navegar con la tecla `Tab`.
  * `peer` + `peer-checked:block`: abre un menú móvil cuando un `<input type="checkbox">` hermano está marcado.
  * `group` + `group-open:rotate-180`: gira un ícono dentro de `<details>` cuando el acordeón está abierto.
