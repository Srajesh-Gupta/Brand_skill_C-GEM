# C-GEM Asset Inventory

Paths relative to this skill folder (`brand_skill/`). Filenames below are the **exact files shipped in `assets/`** — verified against disk. Where a colourway or cut is documented in the brand book but not present here, it is called out as *not shipped* — request it from the design team rather than guessing a path.

## Logo cut system

The brand book documents **six cuts** — Stacked, Logomark, Horizontal, Horizontal Alternative, Textmark, and Brushmark. Each cut except Textmark and Brushmark is designed to ship in four colourways: Full Colour (white/light bg only), Black (light tonal bg), White (dark/photographic bg), Inverse (leaf-green bg). Not every colourway is in this folder yet — see the file list.

### Files shipped in `assets/logos/`

**Stacked** (primary mark — brushmark arc above wordmark):
- `stacked-full-colour-crop.png`, `stacked-black.png`, `stacked-white.png`, `stacked-inverse.png`
- *Not shipped:* an uncropped `stacked-full-colour.png` (only the `-crop` variant is present).

**Horizontal** (brushmark left, wordmark right — nav bars, headers):
- `horizontal-full-colour.png`, `horizontal-black.png`, `horizontal-white.png`, `horizontal-inverse.png`

**Horizontal Alternative** (square-format variant — co-branding, certificates):
- `horizontal-var-full-colour.png`, `horizontal-var-black.png`, `horizontal-var-white.png`, `horizontal-var-inverse.png`

**Logomark** (compact brushmark + wordmark — app icons, favicons, square crops):
- `logomark-full-colour.png` (tight square), `logomark-alt.png` (wide crop)
- *Not shipped:* `logomark-alt-2` (mid crop), and black/white/inverse colourways — request from the design team before use on dark backgrounds.

**Textmark** (wordmark only, no arc — running text, footnotes below ~16px): `Textmark.png` (note the capital T). Never use as a primary logo.

**Brushmark** (standalone identity element): `assets/logo-brushmark.png` — one level above `logos/`, which is where `colors_and_type.css`'s `.brushmark-bg` helper and the templates expect it. When embedding in a standalone HTML file, base64-embed it to avoid a broken relative path.

Three sanctioned brushmark roles: section/hero watermark (6–10% opacity, `.brushmark-bg` helper defaults to 7%), centred voice anchor (up to 12–14% on paper-tonal), inline cap-height mark. Always green, never recoloured or cropped.

Rules: clear space = half cap-height of "C-GEM" minimum. Min 80px digital / 18mm print. Never recolour the brushmark. Full Colour only on white/light bg — use White or Inverse on coloured, patterned, or photographic backgrounds. Never crop, stretch, skew, or rotate.

## Illustrations

`assets/illustrations/` (all .png): `ambassador-sketch` (flagship — the Ambassador Coin motif), `female-farmer-sketch`, `corner-decoration`, `handhold`, `landing-hero`, `negotiate`, `onboard`. Loose warm sketch style. Use at borders, section breaks, beside pull-quotes.

## Photography

`assets/photography/` (all .jpg): `aerial-landscape`, `community-session`, `farmer-field-school`, `field-aerial-rows`, `field-close-crop`, `field-farmer-seedlings`, `field-harvest`, `field-work`.

The interactive brand book (`brand_book/assets/photography/`) catalogues a larger, differently-named set (paddy-transplanting, women-cotton-celebration, nursery-seedlings, groundnut-harvest, cotton-grower-couple, and more). Those are a separate copy and are **not shipped in this skill folder** — reference them only when building against the brand-book copy.

Farmers as protagonists — working, deciding, leading. Natural light, warm-neutral. Text overlay: dark scrim max 55% opacity, never a solid colour block. Public-facing use requires documented consent; caption identifiable individuals with district and year (e.g. *Bundelkhand, Madhya Pradesh · 2024*).

## Fonts

`assets/fonts/` (woff2 variable fonts): `geist-normal-100_900__1_`, `geist-mono-normal-100_900`, `newsreader-italic-200_800`, `space-grotesk-normal-300_700`, `jetbrains-mono-normal-100_800`, `noto-sans-devanagari-normal-100_900`.

CDN fallbacks (Google Fonts):
- Geist: `https://fonts.googleapis.com/css2?family=Geist:wght@100..900`
- Newsreader Italic: `https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@1,6..72,200..800`
- Space Grotesk: `https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300..700`
- JetBrains Mono: `https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@100..800`
- Noto Sans Devanagari: `https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@100..900`
