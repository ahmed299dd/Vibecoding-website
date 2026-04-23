# Winden Landing Page — Recreation Plan

## Design DNA

| Token | Value |
|---|---|
| **Primary BG (dark)** | `#0a0a1a` → deep navy/black |
| **Primary BG (light)** | `#f8f8fc` → soft off-white |
| **Accent** | `#7c3aed` → violet/purple |
| **Accent gradient** | `#7c3aed → #a855f7` |
| **Text primary** | `#ffffff` (on dark), `#111827` (on light) |
| **Text secondary** | `#9ca3af` (muted gray) |
| **Card surfaces** | Semi-transparent with blur (glassmorphism) |
| **Border radius** | Large (16-24px on cards, 8-12px on buttons) |
| **Max content width** | ~1200px, centered |
| **Section spacing** | 100-140px vertical padding |
| **Font** | Sans-serif (likely Inter or similar) + display font for headlines |

---

## Section-by-Section Breakdown

### 1. Navigation Bar
- **Layout:** Logo left, nav links center (Product, Pricing, FAQ, About), CTA button right
- **Style:** Transparent/frosted glass over dark hero, fixed or sticky
- **CTA:** "Get Started" pill button in purple

### 2. Hero Section (Dark)
- **Background:** Deep dark gradient with subtle purple glow/aurora effect
- **Headline:** "More cash back for your business" — large, white, centered
- **Sub-elements:**
  - Two CTA buttons: "Get Started" (purple filled) + "Learn More" (outline)
  - Glassmorphic UI mockup showing the card dashboard interface
  - Floating stats/badges (e.g., "$3,405" balance display)
  - App store badges at bottom of hero
- **Key visual:** 3D credit card render centered in a translucent dashboard frame
- **Complexity:** HIGH — layered visuals, gradients, floating elements

### 3. "Save Money and Time" — 3-Column Features
- **Background:** Light/white
- **Layout:** Section label ("Features") → centered headline → 3 feature cards in a row
- **Cards contain:**
  - Icon (small, outlined)
  - Title
  - Short description
- **Features shown:** "2% Unlimited Rewards", "Virtual Credit Cards", third feature
- **Below cards:** "Winden Scout™" subsection with "Powered by Scout" badge
- **Complexity:** MEDIUM — standard feature grid

### 4. "See How Winden Saves You Money"
- **Background:** Light with subtle gradient
- **Layout:** Left-aligned headline with a floating purple "Win" badge/graphic
- **Visual:** Animated or illustrative comparison showing savings
- **Complexity:** MEDIUM — visual storytelling element

### 5. "The Only Card That Pays for Itself" — Feature Showcase (Dark)
- **Background:** Dark navy/black — returns to dark theme
- **Layout:** Centered headline → tabbed or stacked feature panels
- **Key sub-sections (stacked vertically):**
  1. "Pro" card tier showcase with purple accent
  2. "All transactions" — transaction list UI mockup
  3. "AI works behind the scenes" — AI feature explanation with icons
  4. "Enjoy free money" — rewards/savings callout
- **Style:** Alternating left/right layout for each feature block, with UI mockups and icon grids
- **Complexity:** HIGH — multiple sub-layouts, mockup UIs, icon arrangements

### 6. "The Card Is Just the Start" — Services Grid
- **Background:** Light/white
- **Layout:** Centered headline → 2x3 grid of service cards
- **Cards include:**
  - "Business Account" 
  - "Invoicing & Payments"
  - "Free Automatic Bill Pay"
  - "1000s of Integrations"
  - Additional services
- **Each card:** Icon, title, short description, clean bordered card
- **Complexity:** MEDIUM — repeating card pattern

### 7. "We're Here 24/7" — Support/Trust Section
- **Background:** Light
- **Layout:** Centered headline → 3 trust badges/stats in a row
- **Stats:** "24/7 Human Support", "$50M+ in Savings", "Coverage" metrics
- **Complexity:** LOW — simple stat row

### 8. Final CTA + Footer (Dark)
- **Background:** Dark with purple gradient/glow (mirrors hero aesthetic)
- **Content:**
  - Repeated headline: "The only card that pays for itself"
  - "Pro" badge + pricing
  - CTA buttons
- **Footer:** Logo, nav links, legal text, social links
- **Complexity:** MEDIUM — reuses hero visual language

---

## Build Order & Dependencies

### Phase 1: Foundation (do first)
- [ ] Project setup, Tailwind config, Google Fonts
- [ ] Color tokens and CSS variables defined in `index.css`
- [ ] Shared layout component (max-width container, section wrapper)
- [ ] Reusable components: Button (filled/outline), Card, SectionHeader
- [ ] Navigation bar component

### Phase 2: Hero (highest visual impact)
- [ ] Dark gradient background with purple glow effect
- [ ] Hero text content + dual CTA buttons
- [ ] Glassmorphic dashboard mockup (simplified representation)
- [ ] Floating stat elements

### Phase 3: Value Proposition Sections
- [ ] "Save Money and Time" 3-column feature grid
- [ ] "Winden Scout" subsection
- [ ] "See How Winden Saves Money" visual section

### Phase 4: Feature Deep-Dive
- [ ] Dark "Pays for Itself" section with stacked feature blocks
- [ ] Transaction list mockup
- [ ] AI features grid
- [ ] "Card Is Just the Start" services grid

### Phase 5: Trust & Close
- [ ] Support stats row
- [ ] Final CTA section (reuse hero visual patterns)
- [ ] Footer with links and legal

---

## Key Implementation Challenges

1. **Hero visual complexity** — The glassmorphic dashboard overlay with 3D card is the hardest element. Simplify to CSS gradients + backdrop-blur + positioned elements.
2. **Dark/light alternation** — Needs careful section-level theming. Use wrapper components with dark/light variants.
3. **Purple aurora/glow effects** — CSS radial gradients with purple tones, positioned absolutely behind content.
4. **Mock UI elements** — The transaction lists and dashboard mockups are decorative. Build simplified versions with hardcoded data.
5. **Responsive behavior** — 3-column grids → stacked on mobile, hero mockup scales down or hides.

## Estimated Screens/Components

| Type | Count |
|---|---|
| Sections | 8 |
| Reusable components | ~6 (Button, Card, SectionHeader, NavBar, Footer, StatBadge) |
| Total files | ~15-18 |
| Build complexity | High (visual polish heavy) |