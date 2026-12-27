# Comparative Study of Six Major Design Systems

This reference synthesizes and compares the foundations of six industry-leading design systems studied to build the `ui-design-system` skill:

1. **Apple Human Interface Guidelines (HIG):** `https://developer.apple.com/design/human-interface-guidelines/`
2. **Material Design 3 (M3):** `https://m3.material.io/foundations/layout/layout-overview/overview`
3. **Microsoft Fluent 2:** `https://fluent2.microsoft.design/layout`
4. **IBM Carbon Design System:** `https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview`
5. **Atlassian Design System (ADS):** `https://atlassian.design/foundations/spacing`
6. **Ant Design:** `https://ant.design/docs/spec/layout`

---

## 1. Master Comparison Matrix

| Dimension | Apple HIG *(Primary A11y/UX)* | Material Design 3 | Microsoft Fluent 2 | IBM Carbon | Atlassian (ADS) | Ant Design |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Core Philosophy** | Clarity, deference, depth; platform-native ergonomics | Adaptive across screens & foldables; expressive personal UI | Cross-platform productivity; calm & cohesive fluency | Modular precision (2x Grid); Productive vs. Expressive split | Token-driven enterprise collaboration; layout primitives | High-density enterprise apps; natural & certain layouts |
| **Base Spacing Unit** | `pt` (4pt / 8pt geometric rhythm) | `8dp` baseline (`4dp` nested/dense) | `4px` base unit (+ `2, 6, 10` nudges) | `8px` mini unit (`2, 4, 8` multiples) | `8px` base unit (`space.100 = 8px`) | `8px` base unit (`4px` micro; `8/16/24` tiers) |
| **Spacing Scale Values (px/pt/dp)** | Organic 4/8 multiples; system margins & safe areas | 4/8dp scale; `16dp` compact / `24dp` medium+ margins & pane gaps | `2, 4, 6, 8, 10, 12, 16, 20, 24, 32+` (XXS–XXXL + Nudge tokens) | `2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160` (`$spacing-01`–`13`) | `0, 2, 4, 6, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80` (`space.0`–`1000`) | Small `8`, Medium `16`, Large `24`; gutters `16 + 8n` (`16, 24, 32, 40`) |
| **Grid Columns** | Adaptive Auto Layout / SwiftUI stacks & safe areas | `4` (Compact), `8` (Medium), `12` (Expanded+) | Fluid column/gutter/margin regions per size class | 2x Grid: `4` (`sm`), `8` (`md`), `16` (`lg`/`xlg`/`max`) | `12` columns (desktop) + primitives (`Box`, `Stack`, `Inline`, `Grid`) | `24`-column Flexbox grid (`<Row>` / `<Col span={1..24}>`) |
| **Grid Gutter Modes** | Context-adaptive | `16dp`–`24dp` pane & column spacing | Fixed or flexible per breakpoint | Wide (`32px`), Narrow (`16px`), Condensed (`1px`) | Token-driven gutters aligned to `8px` scale | Static or responsive object `{ xs: 8, sm: 16, md: 24, lg: 32 }` |
| **Breakpoints** | Compact vs. Regular horizontal/vertical size classes | Compact `<600`, Medium `600–839`, Expanded `840–1199`, Large `1200–1599`, XL `1600+` (`dp`) | Small `320–479`, Med `480–639`, Large `640–1023`, XL `1024–1365`, XXL `1366–1919`, XXXL `1920+` | `sm <672`, `md 672–1055`, `lg 1056–1311`, `xlg 1312–1583`, `max ≥1584` | `xxs 0`, `xs 480`, `sm 768`, `md 1024`, `lg 1440`, `xl+` (`rem` queries) | `xs <576`, `sm ≥576`, `md ≥768`, `lg ≥992`, `xl ≥1200`, `xxl ≥1600`, `xxxl ≥1920` |
| **Default Body Type** | iOS `17pt/22pt` (SF Pro); macOS `13pt` | Body Large `16sp/24sp`, Body Med `14sp/20sp` | Body 1 `14px/20px` (Segoe UI Variable), Body 2 `16px/22px` | Body 01 `14px` (Productive), Body 02 `16px` (Expressive; IBM Plex) | `font.body` `14px/20px`; `font.body.large` `16px/24px` (Atlassian Sans) | `14px` base / `22px` line-height (`~1.57×`) |
| **Type Scale Structure** | 11 semantic styles (`Large Title 34` down to `Caption 2 11`), 12 Dynamic Type steps | 5 roles × 3 sizes (Display `57/45/36`, Headline `32/28/24`, Title `22/16/14`, Body `16/14/12`, Label `14/12/11`) | Strict ramp (`Display` → `LargeTitle` → `Title 1–3` → `Subtitle` → `Body` → `Caption 1–2`); sentence case | Two type sets: Productive (`-01`, fixed headings) & Expressive (`-02`, responsive headings); floor `12px` | Composite `font.*` tokens (`heading.xxlarge 32/36` down to `heading.xxsmall 12/16`, `body.small 12/16`) | Logarithmic modular scale (`H1 38, H2 30, H3 24, H4 20, H5 16, Body 14, SM 12`) |
| **Touch Target Minimum** | **44×44pt** (iOS/iPadOS); invisible hit padding if icon is smaller | **48×48dp** minimum touch target | WCAG / platform-native touch targets | WCAG AA interactive target compliance | WCAG AA interactive target compliance | Desktop-first compact controls; mobile adapts |
| **Accessibility Standouts** | Dynamic Type (200%+), Contrast (4.5:1 / 3:1 + Increase Contrast), Reduce Motion, Differentiate Without Color, VoiceOver, Safe Areas | `sp` font scaling, 48dp targets, fold-aware panes | Explicit **320px** small breakpoint supporting **400% browser zoom** (WCAG reflow) | Clear density separation without sacrificing contrast or focus | Semantic multi-mode tokens (Light, Dark, High Contrast) | Predictable tabular legibility and generous body line-height (`22px` for `14px`) |

---

## 2. Where the Systems Agree (Universal Best Practices)

1. **8px Primary Spatial Rhythm:** Five of six systems explicitly anchor on `8px` (`8dp`/`8pt`), and Fluent 2's `4px` base cleanly nests inside `8px`.
2. **Semantic Abstraction Over Raw Values:** Every modern system forbids scattering raw pixel values or hex colors in components, preferring semantic tokens (`font.body`, `--space-4`, Dynamic Type roles).
3. **Adaptive Layout Over Device-Specific Hacks:** All six favor breakpoint/size-class rules and structural primitives (panes, grids, stacks) over hardcoding widths for specific device models.
4. **Dual-Tone Spacing & Typography:** Tighter spacing + `14px` body serve high-density productivity tools (Carbon Productive, Atlassian, Fluent 2, Ant); generous spacing + `16px–17px` body serve consumer, mobile, and editorial experiences (Apple HIG iOS, Material 3, Carbon Expressive).
5. **Contrast & Scaling as Foundations:** Every system converges on WCAG AA (`4.5:1` / `3:1`) and user-controlled text scaling.

---

## 3. Where the Systems Conflict (And How Our Skill Resolves Them)

| Conflict Area | Why Naive Mixing Fails | Skill Resolution |
| :--- | :--- | :--- |
| **Spacing Nudge Values** (`6px`, `10px`, `20px`) | Fluent 2 (`6, 10, 20`) and Atlassian (`6, 20`) add half-step nudges that Carbon (`2, 4, 8, 12, 16, 24, 32...`) and Ant (`8, 16, 24`) omit. Mixing both creates inconsistent `10px` vs `12px` and `20px` vs `24px` gaps across components. | **Strict single scale:** `0, 2*, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96` (`px`). Map host-framework aliases onto this locked scale by default; zero `6/10/20` nudges unless an existing codebase strictly mandates an immutable third-party token runtime (e.g., `@atlaskit/tokens` or Fluent UI React v9), documented in `DESIGN_PROFILE.md` with zero unified-scale mixing. |
| **Token Naming Collisions** | `100` means `8px` in Atlassian/M3, `$spacing-03` means `8px` in Carbon, `S` means `8px` in Fluent 2. | Use transparent, scale-indexed CSS tokens (`--space-1 = 4px`, `--space-2 = 8px`, `--space-4 = 16px`, `--space-6 = 24px`) paired with semantic aliases (`--gap-stack`, `--pad-card`). |
| **Grid Column Counts** (`12` vs `16` vs `24`) | Mixing 12-col and 16-col or 24-col grids on the same page breaks vertical alignment lines. | Default to **`4 / 8 / 12`** columns (Material 3 / Atlassian / standard web). Allow opting into **`16`** (Carbon) or **`24`** (Ant) *project-wide* for enterprise dashboards, never mixed on the same layout. |
| **Base Body Size** (`14px` vs `16px` vs `17pt`) | Mixing `14px` and `16px` body copy randomly across screens makes typography feel broken and inconsistent. | Pick **one** mode per project: `Productive` (`14px/20px`), `Standard` (`16px/24px`), `Expressive` (`16–18px`), or `Apple Native` (`17pt` Dynamic Type). |
| **Touch Target Size** (`44pt` vs `48dp` vs desktop `32px`) | Desktop enterprise bars shrink buttons to `28–32px`, causing mobile mis-taps. | Enforce Apple HIG's **44×44px** floor on all touch/hybrid interfaces (`48×48px` for mobile-first/Android), permitting `32px` visual height strictly for pointer-only dense desktop views. |
| **Breakpoint Thresholds** | M3 (`600/840/1200/1600`), Fluent (`480/640/1024/1366/1920`), Carbon (`672/1056/1312/1584`), Ant (`576/768/992/1200/1600`) all break at slightly different widths. | Standardize on M3's clean semantic window size classes (`600 / 840 / 1200 / 1600px`) plus Fluent 2's **`320px` minimum reflow floor**. |

---

## 4. What Each System Contributes to Our Unified Skill

- **Apple HIG (Primary Authority):** Usability philosophy (clarity, deference, depth, forgiveness), accessibility baseline (contrast, Dynamic Type, Reduce Motion, Differentiate Without Color, VoiceOver/keyboard, 44pt targets, safe areas).
- **Material Design 3:** Window Size Classes (`Compact → Extra-Large`), Canonical Layouts (`List-Detail`, `Supporting Pane`, `Feed`), `4/8/12` column scaling, `48dp` mobile touch target upgrade.
- **Microsoft Fluent 2:** Explicit `320px` minimum viewport support (400% zoom WCAG reflow), baseline-aligned vertical rhythm, sentence-case UI copy convention.
- **IBM Carbon:** Strict `2/4/8` spacing scale without odd nudges, Productive vs. Expressive dual mode concept, Wide / Narrow / Condensed grid gutter modes, stepping up/down the *same* spacing scale across breakpoints.
- **Atlassian Design System:** Composite typography tokens (size + line-height + weight bundled), semantic multi-mode theming (Light / Dark / High Contrast), compositional layout primitives (`Box`, `Stack`, `Inline`, `Grid`).
- **Ant Design:** Enterprise workspace shell structures (top-bottom, left-right, top-left-right), structured horizontal/vertical responsive gutters, high-density tabular legibility.
