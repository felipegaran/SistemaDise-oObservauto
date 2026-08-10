# 🎨 Sistema de Diseño Unificado — ObservAuto "Clarity"

> **Versión:** 2.0 · **Codename:** Atmospheric Precision
> **Fuentes:** Stitch Exports (7), Manual de Marca, CSS Tokens, Landing Pauta, Dashboard Stats
> **Fecha:** Junio 2026

---

## 1. North Star: "Atmospheric Precision"

El sistema de diseño rechaza la rigidez industrial de templates genéricos en favor de una experiencia **editorial, high-tech** que se siente tanto **aérea como autoritativa**.

### Principios fundamentales

| Principio | Descripción |
|-----------|-------------|
| **Negative Space** | Si un layout se siente "apretado", remueve un elemento en vez de achicarlo |
| **Translucency** | Capas dinámicas de vidrio con desenfoque de 20px para separar contenido sin perder contexto |
| **No-Line Rule** | Bordes de 1px están **prohibidos** para seccionar. Usar cambios de fondo o spacing |
| **No Pure Black** | Nunca usar `#000000` para texto. Usar `on-surface: #131B2E` para armonía tonal |
| **Asymmetry** | Layouts asimétricos intencionales para romper el "look de template" |
| **Glass & Gradient** | Glassmorphism obligatorio para navegación flotante, modales y tooltips |

---

## 2. Paleta de Colores

### 2.1 Core Brand (del logo)

| Token | Hex | Uso |
|-------|-----|-----|
| `brand-blue` | `#1B3C71` | Logo, identidad primaria |
| `brand-red` | `#E43524` | Logo, acentos de alto impacto |

### 2.2 Sistema de Superficies (Tonal Architecture)

La UI se trata como una **pila física de materiales finos**. Profundidad por nested surfaces:

```
┌─────────────────────────────────────────────────┐
│ Background (#FAF8FF)          ← Base Layer      │
│  ┌───────────────────────────────────────────┐  │
│  │ Surface Container Low (#F2F3FF) ← Section │  │
│  │  ┌────────────────────────────────────┐   │  │
│  │  │ Surface Lowest (#FFFFFF) ← Cards   │   │  │
│  │  │  ┌─────────────────────────────┐   │   │  │
│  │  │  │ Surface Bright ← Interactive│   │   │  │
│  │  │  └─────────────────────────────┘   │   │  │
│  │  └────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

| Token | Hex | Rol |
|-------|-----|-----|
| `background` | `#FAF8FF` | Base de toda la página |
| `surface` | `#FAF8FF` | Superficies generales |
| `surface-bright` | `#FAF8FF` | Elementos interactivos |
| `surface-dim` | `#D2D9F4` | Estados disabled |
| `surface-container-lowest` | `#FFFFFF` | Cards con "pop" de blanco limpio |
| `surface-container-low` | `#F2F3FF` | Secciones estructurales grandes |
| `surface-container` | `#EAEDFF` | Containers intermedios |
| `surface-container-high` | `#E2E7FF` | Containers elevados |
| `surface-container-highest` | `#DAE2FD` | Elementos de mayor jerarquía |
| `surface-variant` | `#DAE2FD` | Variante para hover/active |
| `surface-tint` | `#405E95` | Tinte para bordes activos |

### 2.3 Colores Primarios

| Token | Hex | Uso |
|-------|-----|-----|
| `primary` | `#002657` | CTAs principales, ancla de marca ("Atmospheric Blue") |
| `primary-container` | `#1B3C71` | Gradientes, fondos profundos |
| `on-primary` | `#FFFFFF` | Texto sobre primary |
| `on-primary-container` | `#8BA8E4` | Texto secundario sobre primary |
| `primary-fixed` | `#D7E2FF` | Backgrounds light de primary |
| `primary-fixed-dim` | `#ACC7FF` | Variante dim |
| `inverse-primary` | `#ACC7FF` | Primary invertido (dark contexts) |

### 2.4 Colores Secundarios (Signature Red)

| Token | Hex | Uso |
|-------|-----|-----|
| `secondary` | `#B91007` | **Solo** para errores y alertas de alta prioridad |
| `secondary-container` | `#DD3020` | Container de errores |
| `on-secondary` | `#FFFFFF` | Texto sobre secondary |
| `secondary-fixed` | `#FFDAD4` | Backgrounds light de error |

> [!CAUTION]
> El rojo es un **"laser pointer"** — usarlo con extrema moderación. Solo para errores, alertas o CTAs de máxima prioridad.

### 2.5 Colores Terciarios (Gold/Amber)

| Token | Hex | Uso |
|-------|-----|-----|
| `tertiary` | `#755B00` | Acentos dorados |
| `tertiary-container` | `#D3A600` | Badges, highlights |
| `tertiary-fixed` | `#FFDF91` | Backgrounds cálidos |
| `tertiary-fixed-dim` | `#F1C02B` | Yellow vibrante |

### 2.6 Texto y Bordes

| Token | Hex | Uso |
|-------|-----|-----|
| `on-surface` | `#131B2E` | Texto principal (NUNCA usar #000000) |
| `on-background` | `#131B2E` | Texto sobre background |
| `on-surface-variant` | `#43474F` | Texto secundario, labels |
| `outline` | `#747780` | Bordes funcionales (inputs) |
| `outline-variant` | `#C4C6D1` | Ghost borders (al 15% opacity) |
| `inverse-surface` | `#283044` | Fondos oscuros (footer, navs dark) |
| `inverse-on-surface` | `#EEF0FF` | Texto sobre fondos oscuros |

### 2.7 Errores

| Token | Hex | Uso |
|-------|-----|-----|
| `error` | `#BA1A1A` | Estados de error |
| `on-error` | `#FFFFFF` | Texto sobre error |
| `error-container` | `#FFDAD6` | Background de error |
| `on-error-container` | `#93000A` | Texto en error container |

### 2.8 Paleta Extendida del Logo (40 colores)

Estos colores provienen de los caracteres del logo OBSERVAUTO y se usan **exclusivamente** para ilustraciones, infografías y decoración:

```css
/* Principales (del logotipo) */
--logo-O1:  #000000;  --logo-B2:  #1F4087;  --logo-S3:  #092A63;
--logo-E4:  #F9C833;  --logo-R5:  #AE3676;  --logo-V6:  #1A3C71;
--logo-A7:  #DB3B30;  --logo-U8:  #362211;  --logo-T9:  #425887;
--logo-O10: #000000;

/* Secundarios */
--logo-S11: #FFFFFF;  --logo-S12: #A2195B;  --logo-S13: #120D0B;
--logo-S14: #FFFFFF;  --logo-S15: #193264;  --logo-S16: #120D0B;
--logo-S17: #D11D1D;  --logo-S18: #4A5D88;  --logo-S19: #9B1B5F;
--logo-S20: #FBC02D;

/* Terciarios */
--logo-T21: #1D3567;  --logo-T22: #1A1310;  --logo-T23: #E41F1F;
--logo-T24: #51638D;  --logo-T25: #A81B61;  --logo-T26: #FCC233;
--logo-T27: #8A1515;  --logo-T28: #F69D8F;  --logo-T29: #1F6069;
--logo-T30: #2D1D71;  --logo-T31: #7E5F1C;  --logo-T32: #677421;
--logo-T33: #6F1E31;  --logo-T34: #247331;  --logo-T35: #701C63;
--logo-T36: #0B1115;  --logo-T37: #190C19;  --logo-T38: #0C1A11;
--logo-T39: #D81B60;  --logo-T40: #E68224;
```

---

## 3. Tipografía: "Editorial Authority"

### Principio
Pairing: **geometría moderna** (Plus Jakarta Sans) + **precisión utilitaria** (Inter).

### Escala tipográfica

| Token | Font | Weight | Size | Line Height | Tracking | Uso |
|-------|------|--------|------|-------------|----------|-----|
| `display-lg` | Plus Jakarta Sans | 800 | 3.5rem (56px) | 1.1 | -0.02em | Hero headlines |
| `display-md` | Plus Jakarta Sans | 700 | 2.5rem (40px) | 1.2 | -0.02em | Títulos de sección |
| `headline-lg` | Plus Jakarta Sans | 700 | 2rem (32px) | 1.3 | -0.01em | Sub-secciones |
| `headline-md` | Plus Jakarta Sans | 600 | 1.75rem (28px) | 1.3 | normal | Card títulos |
| `headline-sm` | Plus Jakarta Sans | 600 | 1.5rem (24px) | 1.4 | normal | Subtítulos |
| `title-lg` | Inter | 700 | 1.25rem (20px) | 1.4 | normal | Datos/KPIs |
| `title-md` | Inter | 600 | 1rem (16px) | 1.5 | 0.01em | Labels prominentes |
| `body-lg` | Inter | 400 | 1rem (16px) | 1.6 | normal | Texto principal |
| `body-md` | Inter | 400 | 0.875rem (14px) | 1.5 | normal | Texto secundario |
| `label-lg` | Inter | 600 | 0.875rem (14px) | 1.4 | 0.02em | Labels, botones |
| `label-md` | Inter | 500 | 0.75rem (12px) | 1.3 | 0.04em | Captions, metadata |

### Reglas tipográficas

- **Títulos Display:** Tracking apretado (-0.02em) para que se sienta "locked in"
- **Textos Body:** Siempre left-aligned. Nunca center-align en párrafos largos
- **Jerarquía Dato/Valor:** `title-lg` (Inter Bold) para el número + `label-md` en `on-surface-variant` para la etiqueta
- **Google Fonts import:**
```html
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

---

## 4. Elevación y Profundidad

### Principio: Tonal Layering, NOT Drop Shadows

| Nivel | Método | Ejemplo |
|-------|--------|---------|
| **Nivel 0** | `background` (#FAF8FF) | Página base |
| **Nivel 1** | `surface-container-low` (#F2F3FF) | Secciones |
| **Nivel 2** | `surface-container-lowest` (#FFFFFF) | Cards |
| **Nivel 3** | `surface-container-highest` (#DAE2FD) | Elementos destacados |
| **Floating** | Glass + Ghost Border | Modales, tooltips |

### Sombras Ambientales (solo para elementos flotantes)

```css
/* Sombra suave — modales y dropdowns */
.shadow-ambient {
  box-shadow: 0 8px 60px rgba(19, 27, 46, 0.06);
}

/* Sombra mínima — cards elevadas */
.shadow-subtle {
  box-shadow: 0 4px 30px rgba(19, 27, 46, 0.04);
}
```

> [!WARNING]
> Nunca usar negro puro en sombras. El color base de sombra es `on-surface` (#131B2E) tintado, con opacidad entre 4%–8%.

### Ghost Border (borde fantasma)

```css
.ghost-border {
  border: 1px solid rgba(196, 198, 209, 0.15);
}
```

---

## 5. Glassmorphism ("Atmospheric Glass")

### Implementación estándar

```css
.glass {
  background: rgba(255, 255, 255, 0.70);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

/* Glass Tiles (para data viz) */
.glass-tile {
  background: rgba(255, 255, 255, 0.60);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-top: 1px solid rgba(196, 198, 209, 0.15); /* light catch */
}
```

### Gradient Signature

```css
.primary-gradient {
  background: linear-gradient(135deg, #002657 0%, #1B3C71 100%);
}

/* Variante hero con teal accent */
.hero-gradient {
  background: linear-gradient(135deg, #002657 0%, #1B3C71 60%, #1F6069 100%);
}
```

---

## 6. Componentes

### 6.1 Botones

| Variante | Background | Texto | Border | Radius |
|----------|-----------|-------|--------|--------|
| **Primary** | Gradient (`primary` → `primary-container`) | `on-primary` (#FFF) | Ninguno | `1.5rem` (xl) |
| **Secondary** | `surface-container-highest` (#DAE2FD) | `primary` (#002657) | Ninguno | `0.75rem` |
| **Tertiary/Ghost** | Transparente | `primary` (#002657) | Ninguno | `0.75rem` |
| **Danger** | `secondary` (#B91007) | `on-secondary` (#FFF) | Ninguno | `1.5rem` |

### 6.2 Cards

- **Sin dividers** — separar items con 24–32px de padding vertical
- **Agrupación** — usar `surface-container-low` para agrupar items en un "visual pod"
- **Bordes** — solo Ghost Borders cuando sea absolutamente necesario

### 6.3 Inputs

- **Default:** `surface-container-highest` background, sin borde, radius md
- **Active:** 2px Ghost Border usando `surface-tint` al 40% opacity + glow interno sutil
- **Error:** Texto en `secondary`, background tint `secondary-container`

### 6.4 Navigation

- **Items:** Inter 500, color `on-surface-variant`, padding 0.5rem 1rem, radius lg
- **Hover:** Background `surface-container-low`, color `primary`
- **Active:** Gradient fill primary, texto blanco, con checkmark icon

---

## 7. Spacing & Grid

| Token | Value | Uso |
|-------|-------|-----|
| `space-xs` | 4px | Micro gaps |
| `space-sm` | 8px | Tight gaps |
| `space-md` | 16px | Default padding |
| `space-lg` | 24px | Card padding |
| `space-xl` | 32px | Section gaps |
| `space-2xl` | 48px | Major sections |
| `space-3xl` | 64px | Hero spacing |
| `space-4xl` | 96px | Full-screen sections |

---

## 8. Border Radius

| Token | Value | Uso |
|-------|-------|-----|
| `radius-sm` | 4px | Small elements |
| `radius-md` | 8px | Inputs, tags |
| `radius-lg` | 12px | Cards, containers |
| `radius-xl` | 16px | Large cards |
| `radius-2xl` | 24px | Botones primary, modales |
| `radius-full` | 9999px | Pills, avatares |

---

## 9. Iconografía

- **Set:** Material Symbols Outlined (Google)
- **Specs:** 1.5pt trazos, rellenos variables
- **Import:**
```html
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet">
```

---

## 10. Footer Estándar (v1.4.12)

> **Fuente:** `observauto-child/footer.php` + `template-parts/footer-slogan.php` del servidor de producción Oracle Cloud.
> **Archivos de referencia:** [footer-code/](file:///Users/felipegaran/Desktop/Sistema%20de%20dise%C3%B1o%20Observauto/footer-code)

### 10.1 Estructura (4 Columnas → 1 Columna en móvil)

| Columna | Desktop | Mobile |
|---------|---------|--------|
| **Col 1: Brand** | Logo + Slogan animado + Brief + Social icons (4x fila) | Logo reducido (28px) + slogan 13px + social 32px |
| **Col 2: Menu 1** | Título + links visibles | **Acordeón** colapsable con ícono +/− |
| **Col 3: Menu 2** | Título + links visibles | **Acordeón** colapsable con ícono +/− |
| **Col 4: Newsletter** | Texto + email input + botón SUSCRIBIRSE | **Acordeón** colapsable con ícono +/− |
| **Tags bar** | Flex wrap, gap 6px, chips con hover rojo | Chips más pequeños (10px, padding 3px 8px) |
| **Bottom** | Flex row: © + Legal links ← → Timestamp + Versión | Flex column, left-aligned |

### 10.2 Slogan Slider Animado

Palabras que rotan con animación `translateY`:

```html
<!-- SLOGAN SLIDER DINÁMICO (V5 - Clean Header/Footer Era) -->
<div class="observauto-slogan-wrapper">
    <span class="slogan-static">Observemos más</span>
    <div class="slogan-dynamic-container" id="slogan-container">
        <span class="slogan-word active">autos</span>
        <span class="slogan-word">motos</span>
        <span class="slogan-word">buses</span>
        <span class="slogan-word">camiones</span>
        <span class="slogan-word">noticias</span>
    </div>
    <span class="slogan-static">juntos</span>
</div>
```

```css
.observauto-slogan-wrapper {
  display: flex;
  align-items: baseline;
  gap: 5px;
  font-size: 14px;
  color: #64748b;
}

.slogan-dynamic-container {
  position: relative;
  display: inline-block;
  overflow: hidden;
  height: 1.3em;
  vertical-align: baseline;
}

.slogan-word {
  display: block;
  position: absolute;
  top: 0; left: 0;
  opacity: 0;
  transform: translateY(100%);
  transition: all 0.4s ease;
  font-weight: 700;
  color: var(--oa-red, #e43524);
}

.slogan-word.active {
  opacity: 1;
  transform: translateY(0);
  position: relative; /* Takes space for width */
}

.slogan-word.exit {
  opacity: 0;
  transform: translateY(-100%);
}
```

### 10.3 Footer HTML Estructura (adaptado de PHP a HTML puro)

```html
<footer class="oa-footer">
  <div class="container">
    <!-- 4 Columnas -->
    <div class="oa-footer__main">

      <!-- Col 1: Brand -->
      <div class="oa-footer__col-brand">
        <img src="logo.svg" alt="Observauto" class="oa-footer__logo">
        <div class="oa-footer__slogan">
          <!-- Slogan Slider aquí -->
        </div>
        <p class="oa-footer__brief">Observauto es el medio automotriz líder en América Latina, especializado en análisis, noticias y contenido exclusivo sobre la industria automotriz.</p>
        <div class="oa-footer__social">
          <div class="oa-footer__social-list">
            <a href="#" aria-label="Facebook"><!-- SVG --></a>
            <a href="#" aria-label="Twitter"><!-- SVG --></a>
            <a href="#" aria-label="YouTube"><!-- SVG --></a>
            <a href="#" aria-label="Instagram"><!-- SVG --></a>
          </div>
        </div>
      </div>

      <!-- Col 2: Menu 1 (Acordeón en móvil) -->
      <div class="oa-footer__col oa-footer__col--accordion">
        <h4 class="oa-footer__title oa-footer__accordion-trigger">
          Menu 1<span class="oa-footer__accordion-icon">+</span>
        </h4>
        <div class="oa-footer__accordion-content">
          <ul class="oa-footer__list">
            <li><a href="#">link 1</a></li>
            <li><a href="#">link 2</a></li>
            <li><a href="#">link 3</a></li>
          </ul>
        </div>
      </div>

      <!-- Col 3: Menu 2 (Acordeón en móvil) -->
      <div class="oa-footer__col oa-footer__col--accordion">
        <h4 class="oa-footer__title oa-footer__accordion-trigger">
          Menu 2<span class="oa-footer__accordion-icon">+</span>
        </h4>
        <div class="oa-footer__accordion-content">
          <ul class="oa-footer__list">
            <li><a href="#">link 1</a></li>
            <li><a href="#">link 2</a></li>
            <li><a href="#">link 3</a></li>
          </ul>
        </div>
      </div>

      <!-- Col 4: Newsletter (Acordeón en móvil) -->
      <div class="oa-footer__col oa-footer__col-newsletter oa-footer__col--accordion">
        <h4 class="oa-footer__title oa-footer__accordion-trigger">
          Newsletter<span class="oa-footer__accordion-icon">+</span>
        </h4>
        <div class="oa-footer__accordion-content">
          <p class="oa-footer__newsletter-text">Suscríbete para recibir las últimas noticias automotrices</p>
          <form class="oa-footer__newsletter-form">
            <input type="email" placeholder="Tu correo electrónico" class="oa-footer__newsletter-input">
            <button type="submit" class="oa-footer__newsletter-button">Suscribirse</button>
          </form>
        </div>
      </div>

    </div>

    <!-- Tags Cloud -->
    <div class="oa-footer__tags">
      <a href="#" class="oa-footer__tag">movilidad sostenible</a>
      <a href="#" class="oa-footer__tag">vehículos eléctricos</a>
      <a href="#" class="oa-footer__tag">Colombia</a>
      <!-- ...más tags... -->
    </div>

    <!-- Bottom: Copyright + Legal + Timestamp -->
    <div class="oa-footer__bottom">
      <div class="oa-footer__bottom-inner">
        <div class="oa-footer__legal">
          <span>© 2026 Observauto</span>
          <a href="/terminos">Términos y Condiciones de Uso</a>
          <a href="/privacidad">Política de Privacidad</a>
          <a href="/cookies">cookies</a>
        </div>
        <div class="oa-footer__timestamp">
          Última carga: 8 de abril de 2026, 12:52 am | OVAO v1.4.64
        </div>
      </div>
    </div>

  </div>
</footer>
```

### 10.4 CSS del Footer (Desktop)

```css
.oa-footer {
  background: #ffffff;
  padding: 40px 0 0;
  font-family: 'Inter', sans-serif;
  color: #1b2745;
}

.oa-footer__main {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1.5fr;
  gap: 40px;
  padding-bottom: 20px;
}

.oa-footer__col-brand img {
  height: 32px;
  object-fit: contain;
  margin-bottom: 12px;
}

.oa-footer__title {
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  color: #1b2745;
  margin-bottom: 18px;
  letter-spacing: 0.05em;
}

.oa-footer__list { list-style: none; padding: 0; margin: 0; }
.oa-footer__list li { margin-bottom: 10px; }
.oa-footer__list a {
  text-decoration: none;
  color: #64748b;
  font-size: 14px;
  transition: color 0.2s;
}
.oa-footer__list a:hover { color: var(--oa-red, #e43524); }

.oa-footer__brief {
  font-size: 13px;
  line-height: 1.6;
  color: #64748b;
  margin: 8px 0;
  max-width: 280px;
}

/* Social Icons */
.oa-footer__social-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  list-style: none;
  margin: 0; padding: 0;
  max-width: 180px;
}

.oa-footer__social-list a {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px; height: 36px;
  border-radius: 50%;
  background: #f1f5f9;
  color: #64748b;
  transition: all 0.3s ease;
  text-decoration: none;
}

.oa-footer__social-list a:hover {
  background: var(--oa-red, #e43524);
  color: #fff;
  transform: translateY(-2px);
}

/* Tags Cloud */
.oa-footer__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  padding: 20px 0;
  border-top: 1px solid #eee;
}

.oa-footer__tag {
  display: inline-block;
  padding: 4px 10px;
  font-size: 11px;
  font-weight: 500;
  color: #64748b;
  background: #f8fafc;
  border-radius: 12px;
  text-decoration: none;
  transition: all 0.2s ease;
  border: 1px solid #e2e8f0;
}

.oa-footer__tag:hover {
  background: var(--oa-red, #e43524);
  color: #fff;
  border-color: var(--oa-red, #e43524);
  transform: translateY(-1px);
}

/* Bottom Bar */
.oa-footer__bottom {
  border-top: 1px solid rgba(0, 0, 0, 0.06);
  padding: 20px 0;
}

.oa-footer__bottom-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  color: #94a3b8;
}

/* Newsletter */
.oa-footer__newsletter-input {
  padding: 12px 16px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 6px;
  font-size: 14px;
  font-family: inherit;
  transition: border-color 0.2s;
  background: #fff;
}

.oa-footer__newsletter-input:focus {
  outline: none;
  border-color: var(--oa-red, #e43524);
}

.oa-footer__newsletter-button {
  padding: 12px 24px;
  background: var(--oa-red, #e43524);
  color: #fff;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.3s ease;
}

.oa-footer__newsletter-button:hover {
  background: #b50102;
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(215, 1, 2, 0.3);
}
```

### 10.5 CSS del Footer (Mobile — Acordeón ≤768px)

```css
@media (max-width: 768px) {
  .oa-footer { padding: 15px 0 0; }

  .oa-footer__main {
    grid-template-columns: 1fr;
    gap: 0;
    padding-bottom: 0;
  }

  /* Brand column */
  .oa-footer__col-brand { padding-bottom: 15px; }
  .oa-footer__col-brand img { height: 28px; margin-bottom: 8px; }
  .oa-footer__slogan { font-size: 13px; margin-bottom: 6px; }
  .oa-footer__brief { font-size: 12px; margin: 6px 0; }
  .oa-footer__social-list { margin-top: 6px; justify-content: flex-start; }
  .oa-footer__social-list a { width: 32px; height: 32px; }

  /* Acordeón: cada sección colapsable */
  .oa-footer__col--accordion {
    border-top: 1px solid #f0f0f0;
    padding: 12px 0;
  }

  .oa-footer__title { font-size: 12px; margin: 0; padding: 0; }
  .oa-footer__accordion-icon { display: block; font-size: 18px; }

  .oa-footer__accordion-content {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease;
  }

  .oa-footer__col--accordion.is-open .oa-footer__accordion-content {
    max-height: 400px;
    padding-top: 10px;
    padding-bottom: 5px;
  }

  /* Tags y Bottom más compactos */
  .oa-footer__tags { padding: 12px 0; border-top: 1px solid #f0f0f0; }
  .oa-footer__tag { font-size: 10px; padding: 3px 8px; }
  .oa-footer__bottom { padding: 12px 0; }
  .oa-footer__bottom-inner { flex-direction: column; align-items: flex-start; gap: 8px; }
}

/* Tablet intermedio */
@media (max-width: 991px) {
  .oa-footer__main { grid-template-columns: 1fr 1fr; gap: 30px; }
}
```

### 10.6 JavaScript del Acordeón

```javascript
// Accordion toggle para footer mobile
document.querySelectorAll('.oa-footer__accordion-trigger').forEach(trigger => {
  trigger.addEventListener('click', () => {
    const col = trigger.closest('.oa-footer__col--accordion');
    const icon = trigger.querySelector('.oa-footer__accordion-icon');
    col.classList.toggle('is-open');
    icon.textContent = col.classList.contains('is-open') ? '−' : '+';
  });
});

// Slogan word rotation
const container = document.getElementById('slogan-container');
if (container) {
  const words = container.querySelectorAll('.slogan-word');
  let current = 0;
  setInterval(() => {
    words[current].classList.remove('active');
    words[current].classList.add('exit');
    setTimeout(() => words[current].classList.remove('exit'), 400);
    current = (current + 1) % words.length;
    words[current].classList.add('active');
  }, 2500);
}
```

---

## 11. Logo

| Variante | Uso |
|----------|-----|
| **Full horizontal** | Headers, hero sections |
| **Icon** | Favicons, avatares |
| **Web** | `https://observauto.com/wp-content/uploads/2023/11/Logo-Observauto-800x100-1.webp` |

### Reglas
- Fondos oscuros → logo en blanco
- Fondos claros → logo en colores originales (azul + rojo)
- Espacio de respeto mínimo: altura del logo × 1.5

---

## 12. Do's and Don'ts

### ✅ DO

- Usar layouts asimétricos para romper la monotonía
- Priorizar white space — si se siente apretado, remover un elemento
- Usar `secondary` (#B91007) **solo** para errores o alertas críticas
- Usar gradientes de `primary` → `primary-container` para CTAs premium
- Mantener texto editorial (left-aligned) para legibilidad profesional

### ❌ DON'T

- **Nunca** usar `#000000` para texto — usar `on-surface` (#131B2E)
- **Nunca** usar drop shadows con alta opacidad
- **Nunca** usar bordes de 1px para seccionar contenido
- **Nunca** center-align texto largo de body
- **Nunca** usar colores planos genéricos (plain red, plain blue)

---

## 13. CSS Variables (Copy-Paste Ready)

```css
:root {
  /* === SURFACES === */
  --background: #FAF8FF;
  --surface: #FAF8FF;
  --surface-bright: #FAF8FF;
  --surface-dim: #D2D9F4;
  --surface-container-lowest: #FFFFFF;
  --surface-container-low: #F2F3FF;
  --surface-container: #EAEDFF;
  --surface-container-high: #E2E7FF;
  --surface-container-highest: #DAE2FD;
  --surface-variant: #DAE2FD;
  --surface-tint: #405E95;

  /* === PRIMARY === */
  --primary: #002657;
  --primary-container: #1B3C71;
  --on-primary: #FFFFFF;
  --on-primary-container: #8BA8E4;
  --primary-fixed: #D7E2FF;
  --inverse-primary: #ACC7FF;

  /* === SECONDARY (RED — USAR CON MODERACIÓN) === */
  --secondary: #B91007;
  --secondary-container: #DD3020;
  --on-secondary: #FFFFFF;
  --secondary-fixed: #FFDAD4;

  /* === TERTIARY (GOLD) === */
  --tertiary: #755B00;
  --tertiary-container: #D3A600;
  --tertiary-fixed: #FFDF91;

  /* === TEXT === */
  --on-surface: #131B2E;
  --on-background: #131B2E;
  --on-surface-variant: #43474F;
  --outline: #747780;
  --outline-variant: #C4C6D1;

  /* === INVERSE === */
  --inverse-surface: #283044;
  --inverse-on-surface: #EEF0FF;

  /* === ERROR === */
  --error: #BA1A1A;
  --on-error: #FFFFFF;
  --error-container: #FFDAD6;

  /* === BRAND === */
  --brand-blue: #1B3C71;
  --brand-red: #E43524;

  /* === TYPOGRAPHY === */
  --font-display: 'Plus Jakarta Sans', sans-serif;
  --font-body: 'Inter', sans-serif;

  /* === SPACING === */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 3rem;
  --space-3xl: 4rem;
  --space-4xl: 6rem;

  /* === RADIUS === */
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-xl: 1rem;
  --radius-2xl: 1.5rem;
  --radius-full: 9999px;
}
```

---

> [!TIP]
> Este documento es la **fuente única de verdad** para todo lo que construyamos en `mediakit.observauto.com`. Cualquier decisión de diseño que no esté aquí debe consultarse antes de implementarse.
