# Landing Page Design System

> Extracted from live marketerhire.com and marketerhire.com/mh1 (March 2026).
> This is the canonical reference for landing page generation. Both brands share a Webflow foundation
> but diverge on color palette, mood, and component styling.

## Brand Selection

| Brand | Use When | Mood |
|-------|----------|------|
| **MarketerHire** (parent) | Talent marketplace pages, role pages, pricing, general marketing | Professional, warm, light, approachable |
| **MH-1** (sub-brand) | AI marketing product, demos, capability showcases, ABM pages | Technical, bold, dark-capable, futuristic |

---

## Shared Foundation

### Typography

```css
/* Both brands use Work Sans from Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Work+Sans:wght@300;400;500;600;700;800;900&display=swap');

body { font-family: 'Work Sans', sans-serif; }
```

| Element | Size | Weight | Line Height | Letter Spacing |
|---------|------|--------|-------------|----------------|
| H1 | 62px (3.9rem) | 700 | 1.1 | -0.05em |
| H2 | 48-64px (3-4rem) | 700 | 1.1 | -0.05em |
| H3 | 28-32px (1.75-2rem) | 600 | 1.3 | -0.02em |
| Body | 16px (1rem) | 400 | 1.5 | normal |
| Body large | 18-20px (1.125-1.25rem) | 400 | 1.6 | normal |
| Label/tag | 12-14px (0.75-0.875rem) | 600 | 1.4 | 0.05em |
| Nav link | 16px | 500 | 1.5 | normal |

### Layout

```css
/* Max content width */
.container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }

/* Section vertical rhythm */
section { padding: 80px 0; }  /* Desktop */
section { padding: 48px 0; }  /* Mobile */

/* Responsive breakpoints (Tailwind convention) */
/* sm: 640px, md: 768px, lg: 1024px, xl: 1280px */
```

### Shared CSS Variables

```css
:root {
  /* Neutrals */
  --gray: #f8f8f8;
  --black: #141414;
  --white: white;
  --true-black: black;
  --darker-grey: #8d8d8d;
  --50-black: #00000080;

  /* Brand colors (both brands) */
  --primary-1: #6affdd;        /* Teal / Aqua */
  --primary-2: #ff44fe;        /* Magenta (close to brand pink) */
  --primary-3: yellow;         /* Yellow accent */
  --ff52e5-orchid: #ff52e5;    /* Brand Pink — primary action color */
  --fcde3d: #fcde3d;           /* Brand Yellow — accent only, never CTAs */
  --aqua: #6bfcdc;             /* Teal accent */

  /* Extended palette */
  --mh-purple: #440177;
  --light-pink: #ffe1ff;
  --light-purple: #e1dff9;
  --ghost-white: #f0effc;
  --ghost-white-2: #f7f6fe;
  --honeydew: #eafff7;
  --light-green: #eafff7;
  --mint-cream: #ecfbf5;
  --green: #00645e;
  --760064-purple: #760064;
  --1b0030-midnight-blue: #1b0030;

  /* Semantic */
  --danger: #da2424;
  --warning: #ff9f1c;
}
```

---

## MarketerHire Brand (Light Theme)

### Color Palette

| Role | Hex | Usage |
|------|-----|-------|
| Background | `#FFFFFF` | Page background |
| Surface | `#F8F8F8` | Card backgrounds, alternating sections |
| Text primary | `#141414` | Headlines, body text |
| Text secondary | `rgb(67, 67, 67)` | Subheadings |
| Text muted | `#8d8d8d` | Captions, labels |
| Action (CTA) | `#FF52E5` | Buttons, links, emphasis |
| Accent | `#FCDE3D` | Stars, highlights, logo crossbar — NOT for CTAs |
| Teal | `#6BFFDC` | Rarely used, available for variety |

### Button Styles

```css
/* Primary CTA — Pink */
.btn-primary {
  background-color: #FF52E5;
  color: white;
  font-weight: 600;
  font-size: 16px;
  padding: 12px 24px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
}
.btn-primary:hover {
  opacity: 0.9;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(255, 82, 229, 0.3);
}

/* Secondary CTA — Outlined */
.btn-secondary {
  background: transparent;
  color: #141414;
  font-weight: 500;
  font-size: 16px;
  padding: 12px 24px;
  border-radius: 8px;
  border: 1.5px solid #141414;
  cursor: pointer;
}

/* Ghost CTA — Text only */
.btn-ghost {
  background: transparent;
  color: #FF52E5;
  font-weight: 500;
  padding: 8px 16px;
  border: none;
}
```

### Card Patterns

```css
/* Standard card */
.card {
  background: white;
  border-radius: 12px;
  padding: 32px;
  border: 1px solid #f0f0f0;
}

/* Elevated card */
.card-elevated {
  background: white;
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06);
}

/* Feature card with gradient border */
.card-feature {
  background: white;
  border-radius: 16px;
  padding: 32px;
  border: 1px solid transparent;
  background-clip: padding-box;
  position: relative;
}
```

### Section Patterns

```html
<!-- Hero: centered, large headline, stats bar below -->
<section style="padding: 120px 0 80px; text-align: center;">
  <h1><!-- Large headline, max 8 words --></h1>
  <p><!-- 1-2 sentence subhead --></p>
  <a class="btn-primary"><!-- CTA text --></a>
  <p class="caption">Month-to-month. Cancel anytime.</p>
  <!-- Stats bar: 3-4 proof numbers -->
  <div class="stats-bar">
    <div><strong>6,000+</strong><span>Happy Customers</span></div>
    <div><strong>95%</strong><span>Trial-to-Hire</span></div>
    <div><strong>48hrs</strong><span>First Match</span></div>
  </div>
</section>

<!-- Feature section: heading + 2-3 cards in grid -->
<section style="background: #f8f8f8;">
  <h2><!-- Section headline --></h2>
  <div class="grid grid-3"><!-- 3-column card grid --></div>
</section>

<!-- Social proof: quote block -->
<section>
  <blockquote>"Quote text here"</blockquote>
  <cite>Name, Title, Company</cite>
</section>

<!-- Pricing: single card, centered -->
<section>
  <h2><!-- Pricing headline --></h2>
  <div class="pricing-card"><!-- Price, features, CTA --></div>
</section>

<!-- FAQ: accordion style -->
<section>
  <h2><!-- FAQ headline --></h2>
  <div class="faq-list"><!-- Question/answer pairs --></div>
</section>

<!-- Final CTA: full-width, bold headline + button -->
<section style="text-align: center;">
  <h2><!-- Aspirational close --></h2>
  <a class="btn-primary"><!-- CTA --></a>
</section>
```

### Logo

**IMPORTANT: Use this exact URL in BOTH the nav header AND the footer. Do not use any other URL or text fallback.**

```html
<!-- Light background (USE THIS — canonical CDN URL for nav AND footer) -->
<img src="https://cdn.prod.website-files.com/5ec70e2719e95acb889006a3/63bdb49e64e30aef66616690_MH-full-logo-lockup-horizontal-on-white%20(2).png" alt="MarketerHire" style="height:28px;" />

<!-- Local fallback files -->
<!-- creative/productmedia/logos/mh-logo-horizontal-on-white.png -->
<!-- creative/productmedia/logos/mh-logo-horizontal-on-black.png -->
```

### Nav Pattern

```html
<nav style="position: sticky; top: 0; background: rgba(255,255,255,0.95); backdrop-filter: blur(8px); z-index: 50; padding: 16px 0; border-bottom: 1px solid #f0f0f0;">
  <div class="container" style="display: flex; justify-content: space-between; align-items: center;">
    <a href="/"><img src="..." alt="MarketerHire" style="height: 28px;" /></a>
    <div style="display: flex; gap: 32px; align-items: center;">
      <!-- Nav links -->
      <a class="btn-primary" href="/get-started"><!-- CTA --></a>
    </div>
  </div>
</nav>
```

---

## MH-1 Brand (Dark Theme)

### Color Palette

| Role | Hex | Usage |
|------|-----|-------|
| Background | `#0D0D0D` | Page background |
| Surface | `#1A1A1A` | Card backgrounds |
| Surface elevated | `rgba(26, 26, 26, 0.8)` | Glass cards (with backdrop-filter) |
| Text primary | `#FFFFFF` | Headlines, body text |
| Text secondary | `#9CA3AF` | Subheadings, descriptions |
| Action (CTA) | `#FF52E5` | Buttons, glows, emphasis |
| Accent primary | `#6BFFDC` | Teal highlights, tags, secondary emphasis |
| Accent secondary | `#440177` | Purple backgrounds, gradients |
| Deep purple | `#1B0030` | Dark gradient endpoints |

### Button Styles

```css
/* Primary CTA — Pink with glow */
.btn-primary {
  background-color: #FF52E5;
  color: white;
  font-weight: 600;
  font-size: 16px;
  padding: 14px 28px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}
.btn-primary:hover {
  opacity: 0.9;
  transform: translateY(-2px);
  box-shadow: 0 0 20px rgba(255, 82, 229, 0.4);
}

/* Secondary — Teal outlined */
.btn-secondary {
  background: transparent;
  color: #6BFFDC;
  font-weight: 500;
  padding: 12px 24px;
  border-radius: 12px;
  border: 1.5px solid #6BFFDC;
}

/* Ghost — Teal text */
.btn-ghost {
  background: transparent;
  color: #6BFFDC;
  font-weight: 500;
  padding: 8px 16px;
  border: none;
}
```

### Card Patterns

```css
/* Glass card — signature MH-1 style */
.glass-card {
  background: rgba(26, 26, 26, 0.8);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 82, 229, 0.15);
  box-shadow: 0 20px 40px -10px rgba(0, 0, 0, 0.5);
  border-radius: 16px;
  padding: 32px;
}

/* Teal-bordered card */
.card-teal {
  background: #1A1A1A;
  border: 1px solid rgba(107, 255, 220, 0.2);
  border-radius: 16px;
  padding: 32px;
}

/* Gradient card */
.card-gradient {
  background: linear-gradient(135deg, #1A1A1A 0%, #1B0030 100%);
  border: 1px solid rgba(255, 82, 229, 0.1);
  border-radius: 16px;
  padding: 32px;
}
```

### Visual Effects

```css
/* Grid pattern background */
.grid-pattern {
  background-image:
    linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: 60px 60px;
}

/* Noise overlay (subtle texture) */
.noise-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  opacity: 0.05; pointer-events: none; z-index: 50;
}

/* Top glow (hero accent) */
.top-glow {
  position: absolute; top: -200px; left: 50%; transform: translateX(-50%);
  width: 1000px; height: 600px;
  background: radial-gradient(circle, rgba(255,82,229,0.12) 0%, transparent 70%);
  pointer-events: none;
}

/* Pulse glow animation */
@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 0 20px rgba(255, 82, 229, 0.2); }
  50% { box-shadow: 0 0 40px rgba(255, 82, 229, 0.4); }
}
```

### Tag/Label Styles

```css
/* MH-1 uses teal tags */
.tag {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  background: rgba(107, 255, 220, 0.1);
  color: #6BFFDC;
  border: 1px solid rgba(107, 255, 220, 0.2);
}
```

### Logo

**IMPORTANT: Use this exact URL in BOTH the nav header AND the footer. Do not use text "MH-1" as a fallback.**

```html
<!-- Dark background (USE THIS — canonical CDN URL for nav AND footer) -->
<img src="https://cdn.prod.website-files.com/5ec70e2719e95acb889006a3/68f2976e4f12bdcdcc3e6234_mh1%20logo%20v2.svg" alt="MH-1" style="height:28px;" />

<!-- Local fallback files -->
<!-- creative/productmedia/logos/mh1-logo-light.svg (dark bg) -->
<!-- creative/productmedia/logos/mh1-logo-dark.svg (light bg) -->
```

---

## Section Component Library

These are the reusable section patterns. Mix and match for any landing page.

### 1. Hero

| Variant | Brand | Description |
|---------|-------|-------------|
| Centered | Both | Large headline, subhead, CTA, stats bar |
| Split | MH | Headline left, image/illustration right |
| Dark billboard | MH-1 | Full-dark with grid pattern, glow effects |

### 2. Feature Grid

| Variant | Brand | Description |
|---------|-------|-------------|
| 3-column cards | Both | Icon + heading + description per card |
| Alternating rows | Both | Image left/right alternating with text |
| Bento grid | MH-1 | Asymmetric grid with glass cards |

### 3. Social Proof

| Variant | Brand | Description |
|---------|-------|-------------|
| Quote block | Both | Large quote, attribution, optional headshot |
| Logo bar | MH | Row of trust logos (Netflix, Plaid, etc.) |
| Stats row | Both | 3-4 proof numbers in a row |

### 4. How It Works

| Variant | Brand | Description |
|---------|-------|-------------|
| Numbered steps | Both | 3-4 steps with numbers, icons, descriptions |
| Tab panel | MH-1 | Tabbed interface showing different phases |
| Timeline | Both | Vertical timeline with milestones |

### 5. Pricing

| Variant | Brand | Description |
|---------|-------|-------------|
| Single card | MH-1 | One plan, feature list, CTA |
| Comparison | MH | Old way vs new way table |
| Tiered | MH | 2-3 plan cards side by side |

### 6. FAQ

| Variant | Brand | Description |
|---------|-------|-------------|
| Accordion | Both | Expandable question/answer pairs |
| Two-column | Both | Questions left, answers right |

### 7. Final CTA

| Variant | Brand | Description |
|---------|-------|-------------|
| Centered | Both | Bold headline + button + reassurance text |
| Dark banner | MH-1 | Full-width dark section with glow |

### 8. Footer

| Variant | Brand | Description |
|---------|-------|-------------|
| Standard | MH | Logo, link columns, contact info, social icons |
| Minimal | MH-1 | Logo, copyright, key links only |

---

## Proof Stack (use in any landing page)

| Stat | Value | Context |
|------|-------|---------|
| Matches | 30,000+ | successful matches |
| Trial-to-hire | 95% | trial-to-hire rate |
| Speed | 48 hours | first match |
| Customers | 6,000+ | happy customers |
| Vetting | Top 5% | vetted marketers |
| Acceptance | <5% | acceptance rate |
| Data points | 1M+ | marketing datapoints (MH-1 specific) |
| Rating | 4.8 | average rating |

## Trust Logos

Netflix, Plaid, Tinuiti, Constant Contact, MasterClass

## CTA Patterns

| Context | CTA Text |
|---------|----------|
| Universal default | Get Matched in 48 Hours |
| MH-1 default | Book Appointment |
| Premium/aspirational | Hire the world's best marketing talent |
| Urgency | Get Expert Support Now |
| Curiosity | See your vetted matches |
| Low commitment | Month-to-month. Cancel anytime. (subtext) |

---

## Deployment

Generated pages output to `creative/landing-pages/output/{slug}.html`.
Deploy to Vercel with `vercel deploy` from that directory, or serve as static HTML.

Each page is **zero-dependency** — single HTML file with:
- Tailwind CSS via CDN (`<script src="https://cdn.tailwindcss.com"></script>`)
- Work Sans via Google Fonts
- Iconify for icons (optional)
- No build step required
