# Eternallite Theme — Working Notes

## Design source (canonical reference)

Toate secțiunile noi se construiesc plecând de la fișierele JSX din `_design-reference/pdp/`. Înainte de a construi orice secțiune Liquid:

1. Identifică componenta JSX corespunzătoare în `_design-reference/pdp/pdp-sections.jsx` (sau alt fișier relevant).
2. Citește componenta și componentele shared pe care le folosește (`Placeholder`, `AddToBag`, `GhostPill`, `Eyebrow`, `H2`, `Section`, `Icon.*` etc. din `pdp-chrome.jsx`).
3. Mapează exact: eyebrow text, heading text, layout (grid template columns/rows, gap), background colors, padding, border-radius, aspect ratios, font sizes, font weights, letter-spacing, line-height, tones (cream/light/dark).
4. Construiește Liquid-ul cu toate valorile expuse în `{% schema %}` (zero hardcoded), păstrând fidel layout-ul și tipografia din JSX.
5. Stilurile de placeholder pentru imagini neselectate trebuie să imite vizual componenta `Placeholder` din `pdp-chrome.jsx` (label uppercase mic, title centrat, caption opțional, fundal cream sau light).

### Mapare componente JSX → secțiuni Liquid

| JSX component (în `pdp-sections.jsx`) | Secțiune Liquid |
|---|---|
| `HeroSection` | `el-home-hero.liquid` |
| `PillarsSection` | `el-home-pillars.liquid` |
| `DaySection` | `el-home-day.liquid` |
| `IngredientsSection` | `el-home-ingredients.liquid` |
| `ProductDetailSection` | `el-home-object.liquid` |
| `ScienceSection` | `el-home-approach.liquid` |
| `InUseSection` | `el-home-in-use.liquid` |
| `RitualSection` | `el-home-ritual.liquid` *(de construit)* |
| `TestimonialsSection` | `el-home-testimonials.liquid` *(de construit)* |
| `FAQSection` | `el-home-faq.liquid` *(de construit)* |
| `FinalCTA` | `el-home-cta.liquid` *(de construit, înlocuiește `el-cta` vechi)* |

## PDP design source v2 (canonical for /products/* pages)

Pentru toate secțiunile `el-product-*` care construiesc pagina de produs (template `product.json`), referința de design EXCLUSIVĂ este:

`_design-reference/pdp/v2/Product_Page_v2.html`

**NOTA:** `_design-reference/pdp/Product_Page.html` (versiunea v1, fără sufix) este designul **HOMEPAGE-ULUI** (mapat la secțiunile `el-home-*`). NU se folosește pentru PDP — păstrat doar pentru istoric.

### Mapare componente JSX din v2 → secțiuni Liquid

| JSX component (în Product_Page_v2.html) | Secțiune Liquid |
|---|---|
| `NavBar` | folosește header global (`layout/theme.liquid`) |
| `BuyBar` (mobile sticky bottom) | component intern al `el-product-hero.liquid` |
| `Breadcrumbs` | `el-product-breadcrumbs.liquid` *(de construit)* |
| `Gallery` + `BuyModule` (hero split) | `el-product-hero.liquid` *(de construit, cea mai mare)* |
| `DescriptionBand` | `el-product-description.liquid` *(de construit)* |
| `AccordionPanel` | `el-product-accordion.liquid` *(de construit)* |
| `FinalCta` | `el-product-cta.liquid` *(de construit, distinct de `el-home-cta`)* |

### Reguli critice de mapping dynamic la conversie Liquid

Tot ce e date despre produs trebuie să vină din obiectul Liquid `product`, nu hardcoded. Schema secțiunii expune doar copy decorativ (eyebrow, taglines, descrieri statice, labels).

| Hardcoded JSX | → Liquid dynamic |
|---|---|
| `"Cognitive Reserve."` | `{{ product.title }}` |
| `"£19.99"` | `{{ product.price \| money }}` |
| `"£50.00"` (strikethrough) | `{{ product.compare_at_price \| money }}` *(afișat doar dacă `compare_at_price > price`)* |
| `"Save 60%"` | calculat live: `(compare_at_price - price) / compare_at_price × 100`, rounded. Pill afișat doar dacă `compare_at_price > price`. |
| `"SALE"` pill | afișat doar dacă `product.compare_at_price > product.price` |
| `"ETERNAL-STORE"` | `{{ product.vendor }}` |
| `"Crafted for those who demand more."` | `section.settings.tagline` |
| Stars + `"4.9 / 5"` + `"247 reviews"` | fallback în cascadă: `product.metafields.reviews.rating_value` → `section.settings.rating_value`. La fel pentru count. (Integrare app de reviews ulterior.) |
| `"Tax included. Shipping calculated at checkout."` | `section.settings.tax_line` |
| Description block (lead + body + 4 benefits) | `section.settings.lead`, `section.settings.body`, plus 4 `benefit` blocks repetabile |
| Trust cells (Shipping / Tested / British / Returns) | blocks repetabile cu icon picker (select din SVG inline disponibile) |
| Accordion 3 panels | blocks repetabile cu `title` + `content` (richtext) |
| CTA links (`product.url`, `/cart/add`, `/pages/X`) | settings de tip `url` editabile din Theme Customize |

## About page design source

Pentru toate secțiunile `el-about-*` care construiesc pagina `/pages/about-us`, referința de design EXCLUSIVĂ este:

`_design-reference/about/About_Us.html`

### Mapare componente JSX → secțiuni Liquid

| JSX component (în About_Us.html) | Secțiune Liquid |
|---|---|
| `Breadcrumbs` | `el-page-breadcrumbs.liquid` *(REUTILIZABIL pentru toate paginile statice — distinct de `el-product-breadcrumbs`)* |
| `ManifestoHero` | `el-about-hero.liquid` |
| `Philosophy` | `el-about-philosophy.liquid` *(3 blocks `principle`)* |
| `Reviewer` | `el-about-reviewer.liquid` |
| `Operations` | `el-about-operations.liquid` *(4 blocks `operation_item` cu icon picker)* |
| `Invitation` | `el-about-invitation.liquid` |
| `Letters` | `el-about-letters.liquid` |

## Legacy section cleanup (2026-04-29)

Audit confirmat zero referințe live (template-uri JSON + `{% section %}` calls + `config/`):
deleted `sections/el-hero.liquid`, `sections/el-benefits.liquid`, `sections/el-ingredients.liquid`.
Backup pull al temei live înainte de delete: `_backup-live-29apr/`.

Schimbări însoțitoare:
- `sections/el-home-hero.liquid` — schema settings `video_desktop_url` și `video_mobile_url`
  nu mai au `default` hardcoded către `cdn.shopify.com/videos/...`. Key-ul `default` a fost
  scos complet (NU `"default": ""` — Shopify respinge empty string pentru `text` settings).
- Logica Liquid `{% if section.settings.video_desktop_url != blank %}` deja gestiona corect
  cazul „no video" — nicio modificare la randare.

Secțiuni legacy ÎNCĂ ACTIVE (de rescris în v3 ulterior):
- `sections/el-quiz.liquid` — folosit la `templates/page.quiz.json`, servește pagina
  `/pages/find-your-formula`. Conține 1 imagine hardcoded (`'quiz-hero.jpg' | asset_url`).
- `sections/el-collection.liquid` — design legacy.
- `sections/el-about.liquid` — design legacy, dar `templates/page.about.json` folosește
  acum noile secțiuni `el-about-*` (deci `el-about.liquid` e neatribuit, candidat la delete
  după verificare separată).
- `sections/el-cart-main.liquid`, `sections/el-product-main.liquid`, `sections/el-cta.liquid`,
  `sections/el-features.liquid`, `sections/el-list-collections.liquid`, etc. — verifică
  reference status înainte de orice altă acțiune.

## Backup convention

**Toate fișierele backup pentru această temă se păstrează la rădăcina proiectului
sub `_backups/`, mirroring structura originală a folder-ului.**

Format path: `_backups/<original-folder>/<filename>.backup-YYYY-MM-DD`

Exemple:
- `sections/foo.liquid` → `_backups/sections/foo.liquid.backup-2026-04-29`
- `templates/page.contact.json` → `_backups/templates/page.contact.json.backup-2026-04-29`
- `snippets/icon-x.liquid` → `_backups/snippets/icon-x.liquid.backup-2026-04-29`

**De ce NU în `sections/_backups/` (sau orice subfolder al `sections/`, `snippets/`, etc.):**
Shopify CLI watcher-ul include recursiv directoarele temei și încearcă să sincronizeze
ORICE fișier din ele. Backups au extensii non-standard (`.backup-DATE`) → CLI respinge
cu `contains illegal characters`. Sync-ul intră în stare degradată cu erori repetate.

**De ce `_backups/` la root e safe:**
Top-level directoarele NU sunt în watch-list-ul CLI default (la fel cum
`_backup-live-29apr/` și `_design-reference/` rulează liniștit fără rule explicit
în `.shopifyignore`). Backup-urile rămân local pentru rollback, neîncărcate pe live/dev.

**Comandă rollback generică:**
```bash
cp _backups/<folder>/<filename>.backup-YYYY-MM-DD <folder>/<filename>
```

## Schema lessons

- Pentru `type: "text"`, `type: "url"`, `type: "image_picker"` etc., **NU** seta
  `"default": ""`. Shopify CLI respinge cu `Invalid schema: setting default can't be blank`,
  sync-ul către cloud eșuează, iar dev server-ul răspunde 500 pe toate paginile până la fix.
  Pentru „no default", omite key-ul `default` complet.

## Build rules

### Block defaults în JSON templates

Presetul cu blocks default NU se auto-aplică când o secțiune e adăugată prin `templates/*.json` — se aplică doar prin Theme Customize UI. Pentru secțiunile activate via JSON, trebuie adăugate explicit `"blocks"` + `"block_order"` în template, cu cheile și settings-urile copy-uite din preset. Aplicabil tuturor secțiunilor cu blocks repetabile.

**Simptom**: secțiunea randează doar header-ul (eyebrow + heading), iar `<div class="...__grid">` și toate articolele/cardurile lipsesc din HTML — pentru că `{%- if section.blocks.size > 0 -%}` returnează false. Vizual pare „stacked" sau „missing".

**Fix**: în `templates/index.json` (sau alt template), adaugă pentru fiecare block-cu-default un key explicit:

```json
"section-key": {
  "type": "el-home-...",
  "blocks": {
    "block_id_1": { "type": "block-type", "settings": { ... } },
    "block_id_2": { "type": "block-type", "settings": { ... } }
  },
  "block_order": [ "block_id_1", "block_id_2" ],
  "settings": {}
}
```

Cheile blocks (ex: `tm_1`, `scene_1`) sunt arbitrare dar trebuie să match-uiască între `blocks` și `block_order`. Settings-urile per block urmează schema secțiunii — câmpurile lipsă fall-back la default-urile din schema. Nu inventa câmpuri care nu există în schema block-ului.

**Aplicabil la**: `el-home-pillars` (pillar), `el-home-day` (moment), `el-home-ingredients` (ingredient), `el-home-object` (feature), `el-home-approach` (phase), `el-home-hero` (stat), `el-home-in-use` (scene), `el-home-testimonials` (testimonial), și orice secțiune viitoare cu `"blocks"` în schema (ex: `el-home-faq`).
