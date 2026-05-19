# Luna Vellata — Image Prompts Guide

This document lists every image placeholder on the website, with full instructions for generating originals. Each placeholder in the HTML carries an `LV-XX` identifier (visible in the bottom-left of every placeholder block) — find that ID below to see exactly what should fill that slot.

When you generate the images, save them inside an `/images/` folder in your repo, named exactly by their ID (e.g. `LV-01.jpg`). Then in `index.html`, replace each placeholder block:

```html
<div class="img-placeholder" data-ratio="3-4">
  <span class="placeholder-label">LV-02 — Lavender Taper Set</span>
</div>
```

with:

```html
<img src="images/LV-02.jpg" alt="Lavender taper candles on stoneware tray" loading="lazy" style="width:100%; aspect-ratio:3/4; object-fit:cover; display:block;" />
```

That's the entire image-swap process. Aspect ratio is preserved automatically.

---

## Universal Style Direction (apply to every prompt)

**Aesthetic language to include in every image:** cinematic interior photography, editorial styling, quiet luxury, old-world European apartment, soft natural light, candlelit, warm neutral palette, ivory cream linen walnut antique brass, considered composition, refined restraint, atmospheric, slow living, hospitality-grade interior, boutique hotel sensibility, vintage objects, hand-thrown ceramics, heavy Belgian linen, dried herbs, pressed flowers, soft shadows, shallow depth of field, 35mm or 50mm prime lens feel, natural film grain, photographed for a publication like Cabana, Apartamento, World of Interiors, or Cereal magazine.

**Universal negative prompt (paste into every generation):**
> no text, no logos, no watermarks, no clutter, no distorted objects, no unrealistic anatomy, no oversaturation, no obvious AI artifacts, no plastic textures, no neon colors, no modern minimalist coldness, no IKEA aesthetic, no craft fair aesthetic, no farmhouse country style, no shabby chic, no boho clutter, no overhead drone style, no people facing camera, no faces in clear focus, no brand names visible, no surreal elements

**Color palette to enforce:** ivory (#F5EFE6), cream (#EFE7DA), walnut brown (#3D2E22), antique brass gold (#B89968), warm candle amber (#D4B888), soft taupe (#A89684). No bright, saturated, or cool colors.

**Lens / lighting defaults unless specified otherwise:** 50mm equivalent, f/2.8–f/4, eye-level or slightly below, single soft natural light source from a window (left or right), late afternoon golden hour, or candlelit interior at dusk. Soft falling shadows. Slight haze.

---

## HOMEPAGE IMAGES (LV-01 through LV-21)

### LV-01 — Hero (Homepage)
- **Aspect ratio:** 21:9 (cinematic letterbox, hero banner)
- **Where:** Top of the homepage, full-bleed hero
- **Scene:** A candlelit dining table in an old-world apartment at dusk. Long Belgian linen runner. Three tapers in graduated heights. A single low ceramic vessel with dried herbs. A vintage stoneware bowl. Bare olivewood table beneath. Tall arched window in the background, slightly out of focus, filtering soft golden hour light.
- **Camera angle:** Low-eye-level, slightly side-on (3/4 view), looking down the length of the table.
- **Lighting:** Window light from camera-right, warm candlelight from foreground tapers. Deep ambient shadows in background corners.
- **Composition notes:** Generous negative space at top and bottom. Strong horizontal line of the runner.
- **Mood:** Cinematic, mysterious, on the verge of a slow dinner. The moment before guests arrive.
- **Materials:** Heavy linen, beeswax, hand-thrown ceramic, olivewood, dried lavender.
- **Prompt:**
> Cinematic editorial interior photograph of a candlelit old-world dining table at dusk. Heavy ivory Belgian linen runner draped down a bare olivewood table. Three slim ivory taper candles of graduated heights, lit, soft warm flames. A low hand-thrown stoneware vessel holding dried lavender and rosemary. A small vintage ceramic bowl. Tall arched window in the soft background, golden hour light filtering through linen curtains. Warm walnut wood and ivory linen palette. Shot on 50mm lens, f/2.8, shallow depth of field. Quiet luxury, World of Interiors editorial. Soft shadows, warm amber candlelight, natural film grain. 21:9 cinematic crop.

---

### LV-02 — Lavender Taper Set
- **Aspect ratio:** 3:4 (portrait)
- **Scene:** A pair of slim hand-dipped pale violet tapers laid diagonally on a soft natural linen surface. A few sprigs of fresh lavender beside them. Soft, very pale beige background.
- **Lighting:** Single soft window light from upper left. Quiet shadows.
- **Composition:** Object centered, generous negative space above. Linen texture visible.
- **Prompt:**
> Editorial still life of a pair of slim pale violet hand-dipped taper candles, unlit, laid diagonally across a soft ivory Belgian linen surface, with two sprigs of fresh lavender beside them. Photographed from above at slight 3/4 angle, single soft window light from upper left, warm ivory background, soft shadows, refined product photography, Cabana magazine style, 3:4 portrait crop.

---

### LV-03 — Rose Petal Pillar
- **Aspect ratio:** 3:4
- **Scene:** A single soft ivory pillar candle with visible pressed pale pink rose petals suspended inside the wax, sitting on a cream linen-draped pedestal. A few loose dried rose petals scattered nearby.
- **Lighting:** Soft diffuse window light, very gentle, no harsh shadow.
- **Prompt:**
> Editorial still life of a single ivory pillar candle with pressed pale pink rose petals visibly embedded in the wax, standing on a cream linen-draped low pedestal. Loose dried rose petals scattered at base. Soft diffuse window light, neutral ivory background, quiet luxury aesthetic. 50mm lens, f/3.5. 3:4 portrait crop.

---

### LV-04 — The Vellata Botanical (Signature Candle)
- **Aspect ratio:** 3:4
- **Scene:** A sculptural pillar candle in soft beige wax, embedded with dried herbs — bay leaf, thyme, small sprigs of rosemary. Set on a dark walnut wood plinth. A vintage cut-glass dish in soft focus background.
- **Mood:** Most refined, the signature object.
- **Prompt:**
> Editorial product photograph of a sculptural beige botanical pillar candle with embedded dried bay leaves, thyme sprigs, and rosemary, set on a dark walnut wood plinth. A vintage cut-glass dish softly out of focus in background. Warm directional window light from the right, deep refined shadows, antique brass tones, quiet luxury still life, Cereal magazine aesthetic. 50mm lens. 3:4 crop.

---

### LV-05 — Evening Herb Candle
- **Aspect ratio:** 3:4
- **Scene:** A short, wide pillar candle in cream wax with dried thyme and rosemary pressed against the inner wall, sitting on an old kitchen counter beside a small ceramic mortar and pestle.
- **Prompt:**
> Editorial still life of a short cream pillar candle with dried thyme and rosemary visible against the wax's inner wall, sitting on a worn pale stone kitchen counter beside a small unglazed ceramic mortar and pestle. Soft afternoon window light, warm shadows, old-world kitchen feeling, refined and quiet. 3:4 portrait crop.

---

## Featured Candle / Shop Candle Card (reusable formula for LV-S01 to LV-S06)

For any of the smaller candle product cards, follow this template — swap the product description:

> Editorial product still life of [product description], on a soft ivory linen surface with a low-key warm beige background. Single soft window light from upper left, refined shadows, quiet luxury aesthetic, Apartamento magazine, 50mm lens, 3:4 portrait crop. No text, no logos, no clutter, no oversaturation.

Product descriptions for each:
- **LV-S01 Lavender Taper Set:** "Six slim pale violet hand-dipped taper candles laid in a fan, with fresh lavender sprigs"
- **LV-S02 Rose Petal Pillar:** "A single ivory pillar candle with pressed pale pink rose petals embedded in the wax, dried rose petals scattered nearby"
- **LV-S03 The Vellata Botanical (signature):** "A sculptural beige pillar candle with embedded dried bay leaves, thyme, and rosemary, on a dark walnut plinth"
- **LV-S04 Evening Herb Candle:** "A short cream pillar candle with dried thyme and rosemary pressed inside the wax, on worn pale stone"
- **LV-S05 Soft Flame Dinner Set:** "Four ivory taper candles in graduated heights, unlit, laid diagonally on a heavy ivory linen runner"
- **LV-S06 Garden Herb Votive:** "A small votive candle with hand-picked dried garden herbs visible in the soft white wax, on an aged ceramic saucer"

---

### LV-06 — Carved Wood Tray (Curated Objects section)
- **Aspect ratio:** 3:2 (landscape)
- **Scene:** A long hand-carved olivewood tray laid on a stonewashed linen runner. A single small pillar candle and a sprig of dried lavender on the tray. Walnut wood console table beneath. Soft cream wall background.
- **Prompt:**
> Editorial interior still life of a long hand-carved olivewood tray with subtle grain, resting on a stonewashed pale linen runner over a walnut wood console table. A single beige pillar candle and a dried lavender sprig on the tray. Soft cream wall in background, diffuse late afternoon window light from the right, refined shadows, World of Interiors aesthetic. 50mm lens, f/4. 3:2 landscape crop.

---

### LV-07 — Hand-Thrown Stoneware Vessel
- **Aspect ratio:** 3:4
- **Scene:** A tall, slightly asymmetrical hand-thrown stoneware vessel in warm beige clay, holding three or four tall dried stems (wheat, palm, or dried protea). Set on a low walnut shelf against a textured ivory plaster wall.
- **Prompt:**
> Editorial still life of a tall hand-thrown asymmetrical stoneware vessel in warm beige clay, holding three or four tall dried wheat and palm stems, set on a low walnut wood shelf against a textured ivory plaster wall. Soft directional window light from the left, quiet shadows, refined quiet luxury, Cabana magazine style. 50mm lens. 3:4 crop.

---

### LV-08 — Brass Candle Holders, Pair
- **Aspect ratio:** 4:5
- **Scene:** A pair of antique patinated brass candle holders with slim ivory tapers (one slightly lit), sitting on a marble fireplace mantel. Soft cream-painted wall behind.
- **Prompt:**
> Editorial still life of a pair of antique patinated brass candle holders holding slim ivory tapers (one gently lit with a soft amber flame), set on a worn pale marble fireplace mantel. Soft cream painted wall behind, late afternoon window light from camera-right, refined warm shadows, quiet luxury interior, hospitality magazine aesthetic. 50mm lens. 4:5 portrait crop.

---

### LV-09 — Linen Table Runner (with stems)
- **Aspect ratio:** 3:2
- **Scene:** A heavy stonewashed Belgian linen runner draped down a long olivewood dining table. Small ceramic vessel with a single olive branch. Two unlit ivory tapers in brass holders. Visible texture of linen.
- **Prompt:**
> Editorial overhead-3/4 photograph of a heavy stonewashed ivory Belgian linen runner draped down a long olivewood dining table. A small hand-thrown ceramic vessel holds a single fresh olive branch. Two unlit ivory taper candles in patinated brass holders flank the vessel. Visible woven linen texture. Soft window light from camera-left, refined and quiet, World of Interiors editorial. 50mm lens, f/3.5. 3:2 crop.

---

### LV-10 — Shells, Stones, Glassware (composition)
- **Aspect ratio:** 16:9
- **Scene:** A horizontal still-life composition of found objects: three small pale stones, two weathered seashells, a small cut-glass tumbler, a piece of driftwood, a tiny brass dish. Arranged on raw linen with generous negative space.
- **Prompt:**
> Editorial still life composition of curated found objects arranged on a raw natural linen surface: three small pale river stones, two weathered seashells, a small vintage cut-glass tumbler, a small piece of driftwood, a tiny patinated brass dish. Generous negative space, refined composition, soft diffuse window light from above and left, warm ivory background, quiet luxury, museum-like restraint. 16:9 landscape crop.

---

### LV-11 — Styled Dining Room Vignette (Services block)
- **Aspect ratio:** 3:4
- **Scene:** A wider interior view of a styled dining nook — round olivewood table, two woven rattan chairs, white-painted plaster wall, antique gilt mirror reflecting candlelight, lit tapers, a low ceramic vessel with dried branches. Quiet, atmospheric.
- **Prompt:**
> Cinematic interior photograph of a styled old-world dining nook at dusk. Round olivewood table, two woven rattan dining chairs, soft white plaster wall. An antique gilt-framed mirror reflects warm candlelight. Three lit ivory tapers on the table, a low hand-thrown ceramic vessel with dried branches. Soft directional candlelight, warm amber tones, refined editorial, Apartamento magazine style. 35mm lens, f/2.8. 3:4 portrait crop.

---

### LV-12 — Open House Bundle
- **Aspect ratio:** 4:3
- **Scene:** A flat-lay top-down composition of the bundle: one beige pillar candle, a folded heavy ivory linen runner, a small carved walnut tray, a hand-thrown stoneware vessel. Arranged on a cream linen background.
- **Prompt:**
> Editorial top-down flat-lay still life of a curated home staging bundle: one beige pillar candle, a folded heavy ivory Belgian linen runner, a small hand-carved walnut tray, a hand-thrown beige stoneware vessel. Arranged with refined negative space on a cream linen background. Soft diffuse window light, very quiet refined shadows, museum-like styling. 4:3 landscape crop.

---

### LV-13 — Hotel Suite Bundle
- **Aspect ratio:** 4:3
- **Scene:** Composed on a bedside table — small votive candle, a hand-thrown ceramic carafe with a single glass tumbler, a folded linen napkin, a small leather-bound notebook, a sprig of dried herb.
- **Prompt:**
> Editorial still life of a boutique hotel bedside-table vignette. A small lit votive candle, a hand-thrown beige ceramic water carafe with a single cut-glass tumbler beside it, a folded ivory linen napkin, a small leather-bound notebook, a sprig of dried thyme. Composed on a walnut bedside surface against a cream linen-textured wall. Warm candlelight, soft window glow, refined hospitality editorial, Cereal magazine aesthetic. 4:3 crop.

---

### LV-14 — Dinner Table Bundle
- **Aspect ratio:** 4:3
- **Scene:** A close styled section of a long dinner table: three tapers (two lit), a folded napkin, a small ceramic vessel with rosemary, a heavy linen napkin.
- **Prompt:**
> Editorial close-up of a styled long dinner table. Three slim ivory taper candles (two lit), a folded heavy ivory linen napkin, a small hand-thrown ceramic vessel with a fresh rosemary sprig. Visible olivewood table surface. Soft warm candlelight, late dusk window light from the side, refined editorial, World of Interiors. 50mm lens, f/2.8. 4:3 crop.

---

### LV-15 — Candlelight Bundle
- **Aspect ratio:** 4:3
- **Scene:** Three botanical candles in graduated heights — a short herb votive, a mid-height rose pillar, a tall botanical pillar — arranged on a low carved walnut tray. All lit, atmospheric.
- **Prompt:**
> Editorial still life of three botanical candles in graduated heights — a short cream herb votive, a medium ivory rose petal pillar, a tall beige botanical pillar — arranged on a low hand-carved walnut tray. All three candles lit, soft warm amber flames, deep refined shadows. Set against a textured cream plaster wall. Single window-light source from camera-left. Cinematic, atmospheric, Cabana editorial. 4:3 crop.

---

### LV-16 — Entryway Bundle
- **Aspect ratio:** 4:3
- **Scene:** A small entryway console — carved tray with a single candle, a small hand-thrown ceramic bowl holding keys, a folded linen runner over the console edge, a small vintage mirror above (out of focus).
- **Prompt:**
> Editorial photograph of a styled entryway console table. A small hand-carved walnut tray holding a single unlit beige pillar candle, a small hand-thrown ceramic bowl with weathered brass keys, a folded ivory linen runner draped over the console edge. A small antique mirror, out of focus, in upper background. Soft directional window light from the right, refined quiet shadows, old-world apartment feeling. 4:3 landscape crop.

---

### LV-17 — Linen & Table Bundle
- **Aspect ratio:** 4:3
- **Scene:** A composed group of Belgian linens (folded napkins, runner) and three hand-thrown ceramic pieces — a small bowl, a small dish, a tall vessel — arranged on a worn pale stone surface.
- **Prompt:**
> Editorial composition of folded heavy Belgian linens — three folded ivory napkins, one folded runner — and three pieces of hand-thrown beige ceramic pottery: a small bowl, a small dish, a tall asymmetrical vessel. Arranged with generous negative space on a worn pale stone surface. Soft diffuse window light from above-left, quiet refined shadows, museum-like still life. 4:3 crop.

---

### LV-18 — On Candlelight (Journal)
- **Aspect ratio:** 4:3
- **Scene:** A single lit ivory taper candle in an antique brass holder, photographed close, against a deep walnut-toned blurred background. Warm amber flame.
- **Prompt:**
> Editorial close-up of a single lit slim ivory taper candle in an antique patinated brass holder, photographed against a deeply blurred warm walnut interior background. Soft warm amber flame, deep refined shadows, intimate atmospheric mood, cinematic editorial, Apartamento magazine style. 50mm lens, f/1.8. 4:3 crop.

---

### LV-19 — Staging Notes (Journal)
- **Aspect ratio:** 4:3
- **Scene:** A staged living room corner — a single ivory linen armchair, a low walnut side table with a lit candle and a small stack of books, a tall sculptural ceramic floor vessel with dried palm.
- **Prompt:**
> Editorial interior photograph of a refined staged living room corner: a single ivory linen-upholstered armchair, a low walnut wood side table holding a lit beige pillar candle and a small stack of cloth-bound vintage books, a tall sculptural ceramic floor vessel with dried palm fronds. Soft pale plaster wall behind. Late afternoon window light from camera-left, deep quiet shadows, hospitality-grade interior, Cereal magazine. 35mm lens. 4:3 crop.

---

### LV-20 — Old-World Tables (Journal)
- **Aspect ratio:** 4:3
- **Scene:** A long old-world dinner table after a meal — half-finished glasses of wine, scattered napkins, a fallen candle, a few stems of herbs. The aftermath of a slow evening.
- **Prompt:**
> Editorial cinematic photograph of an old-world dinner table after the meal has ended, in low candlelight. Half-finished cut-glass wineglasses, soft scattered ivory linen napkins, a single fallen taper candle, two sprigs of fresh rosemary, an empty patinated brass candle holder. Olivewood table surface. Single low ambient candlelight from out of frame, deep warm amber shadows, atmospheric melancholy, World of Interiors editorial. 50mm lens, f/2.8. 4:3 crop.

---

### LV-21 — Studio Portrait / Atelier (About teaser)
- **Aspect ratio:** 4:5
- **Scene:** A wider interior view of a working studio — a long worktable covered in heavy linen, half-finished candles, drying herbs hanging from a wooden rod, a vintage chair, soft natural light from a tall window. No person, or a person turned away, hands only.
- **Prompt:**
> Editorial interior photograph of a quiet working atelier. A long worktable covered with heavy ivory Belgian linen, half-finished pillar candles, small bundles of drying lavender and rosemary hanging from a wooden rod above, a single antique wooden chair, a hand-thrown ceramic bowl with herbs. Tall arched window with soft sheer curtains, late afternoon golden light flooding in. No person visible in frame, or only hands resting on the worktable from above. Refined, quiet, hospitality-grade studio. 35mm lens, f/3.5. 4:5 portrait crop.

---

## STYLING & STAGING PAGE (LV-22 through LV-26)

### LV-22 — Styled Hotel Suite (Styling Hero)
- **Aspect ratio:** 21:9 (cinematic)
- **Scene:** A wider view of a boutique hotel suite — an unmade bed in heavy ivory linens, a bedside table with a lit candle, an antique armchair, soft natural window light, a folded linen throw, a vintage mirror.
- **Prompt:**
> Cinematic editorial interior photograph of a boutique hotel suite in old-world style. An unmade bed in heavy ivory Belgian linen, a walnut wood bedside table with a lit beige pillar candle and a small ceramic carafe, a single antique upholstered armchair, a folded linen throw at the foot of the bed, an antique gilt-framed mirror on the wall. Tall window with sheer curtains, soft golden hour light flooding the room, refined shadows, hospitality magazine editorial, Cereal aesthetic. 35mm lens, f/3.5. 21:9 cinematic crop.

---

### LV-23 — Townhouse Living Room (Selected Work)
- **Aspect ratio:** 3:2
- **Scene:** A styled living room — soft ivory sofa, low walnut coffee table with a curated tray of candles and a stoneware vessel, tall ceramic floor vessel with dried palm, antique rug, big window with sheer curtains.
- **Prompt:**
> Editorial interior photograph of a styled townhouse living room. Soft ivory linen-upholstered sofa, low walnut wood coffee table with a curated tray holding two lit candles and a hand-thrown stoneware vessel, tall sculptural ceramic floor vessel holding dried palm fronds in the corner, antique faded oriental rug on dark wood floor. Large window with soft sheer linen curtains. Soft natural late afternoon light, warm refined shadows, World of Interiors editorial. 35mm lens. 3:2 landscape crop.

---

### LV-24 — Hotel Suite (Selected Work)
- **Aspect ratio:** 3:4
- **Scene:** A close, vertical composition of a boutique hotel bedside vignette — lit candle, ceramic carafe, single glass, folded napkin, small book.
- **Prompt:**
> Editorial vertical still life of a styled boutique hotel bedside vignette. A lit small beige pillar candle, a hand-thrown ceramic carafe, a single cut-glass tumbler, a folded ivory linen napkin, a small cloth-bound leather book. Walnut bedside table surface, soft cream plaster wall behind. Warm candlelight, soft side window light, refined hospitality editorial. 50mm lens. 3:4 portrait crop.

---

### LV-25 — Private Dinner (Selected Work)
- **Aspect ratio:** 4:5
- **Scene:** A wider view of a styled private dinner table — six chairs, full table setting, multiple candles lit, dim atmospheric light, intimate.
- **Prompt:**
> Cinematic editorial photograph of a styled private dinner table set for six. Heavy ivory Belgian linen runner, six ivory linen napkins folded, eight slim ivory taper candles in patinated brass holders all lit, a low hand-thrown ceramic vessel with dried rosemary, fresh greens. Antique wooden dining chairs. Dim warm room, single window glow at far end, soft dusk light. Atmospheric, intimate, refined, World of Interiors. 35mm lens, f/2.8. 4:5 portrait crop.

---

### LV-26 — Restaurant Bar (Selected Work)
- **Aspect ratio:** 3:2
- **Scene:** A styled restaurant bar shelf — neat rows of vintage glassware, a small lit candle, a single ceramic vessel with fresh herbs, warm wood shelving, soft pendant light above.
- **Prompt:**
> Editorial interior photograph of a styled boutique restaurant bar. Walnut wood shelving with neat rows of vintage cut-glass tumblers and small carafes, a small lit beige candle on the bar surface, a single hand-thrown ceramic vessel holding fresh rosemary. Warm pendant lighting above, soft ambient candlelight. Refined hospitality editorial, Apartamento magazine aesthetic. 35mm lens. 3:2 landscape crop.

---

## JOURNAL PAGE (LV-27 through LV-33)

### LV-27 — Feature Essay Image (On the Hour Before Dinner)
- **Aspect ratio:** 4:3
- **Scene:** A near-empty dining room before guests arrive — set table, lit candles, single bowl of olives, sunlight just turning amber.
- **Prompt:**
> Cinematic editorial photograph of a dining room in the hour before dinner. Long olivewood table set with ivory linen runner, four lit ivory taper candles in brass holders, four place settings with folded linen napkins and vintage cut-glass tumblers, a small ceramic bowl of olives at center. Tall arched windows in soft background showing dusk turning amber. Atmospheric, anticipatory, refined, World of Interiors. 35mm lens. 4:3 landscape crop.

---

### LV-28 — Candlelight Theatre
- **Aspect ratio:** 4:3
- **Scene:** Same direction as LV-18 but pulled back slightly — multiple candles at different distances.
- **Prompt:**
> Editorial cinematic photograph of three lit ivory taper candles at varying distances from camera, all in patinated brass holders, deep walnut interior background blurred soft. Warm amber flames, refined shadows, intimate atmospheric mood. 50mm lens, f/2. 4:3 crop.

---

### LV-29 — Staging Notes (Journal)
- **Aspect ratio:** 4:3
- **Scene:** A staged real-estate listing entryway — empty, immaculate, atmospheric.
- **Prompt:**
> Editorial interior photograph of a staged luxury apartment entryway, professionally styled. A walnut wood console table with a hand-carved tray holding a single beige pillar candle and a small ceramic dish, a heavy folded ivory linen runner over the console, an antique gilt-framed mirror above. Soft pale plaster walls, dark wood floor with antique rug edge visible. Soft natural window light from camera-right, refined quiet shadows, hospitality-grade interior. 35mm lens. 4:3 crop.

---

### LV-30 — Old-World Tables (Journal)
- **Aspect ratio:** 4:3
- Same direction as LV-20, but earlier in the meal — wine glasses full, candles fresh.
- **Prompt:**
> Editorial cinematic photograph of an old-world dinner table at the start of the meal in candlelight. Full cut-glass wineglasses, folded ivory linen napkins, slim ivory tapers in brass holders all freshly lit, hand-thrown ceramic vessels with fresh herbs and a single sprig of olive. Olivewood table surface. Soft warm candlelight, late dusk window light, atmospheric anticipation, World of Interiors editorial. 4:3 crop.

---

### LV-31 — On Linen
- **Aspect ratio:** 4:3
- **Scene:** Detail close-up of heavy linen folds and weave, with a single brass thimble or a sprig of dried herb resting on it.
- **Prompt:**
> Editorial close-up macro of heavy stonewashed ivory Belgian linen folded in soft architectural folds, with a single small patinated brass thimble and a sprig of dried lavender resting on the surface. Soft diffuse window light from above, visible woven texture, refined museum still life. 100mm macro feel, f/4. 4:3 crop.

---

### LV-32 — Apartment Tour (West Village)
- **Aspect ratio:** 4:3
- **Scene:** A wider view of a quiet New York apartment living room with refined old-world styling.
- **Prompt:**
> Editorial interior photograph of a styled West Village apartment living room. Soft ivory linen sofa, low walnut coffee table with curated objects, tall ceramic floor vessel with dried palm, antique rug, original wood floors, tall windows with sheer curtains overlooking soft pre-war Manhattan brownstones. Late afternoon golden light, refined and quiet, Apartamento editorial. 35mm lens. 4:3 crop.

---

### LV-33 — Sourcing Diary
- **Aspect ratio:** 4:3
- **Scene:** A flat-lay of recently sourced vintage objects — three pieces of patinated brass, one stone, one old bowl, on raw linen.
- **Prompt:**
> Editorial top-down flat-lay still life of recently sourced vintage objects: three pieces of patinated antique brass (a small bowl, a thimble, a small dish), a single weathered pale river stone, a single small hand-thrown beige ceramic bowl. Arranged on raw natural linen with generous negative space, soft diffuse window light, refined museum styling. 4:3 crop.

---

## ABOUT PAGE (LV-34)

### LV-34 — Founder / Studio Portrait
- **Aspect ratio:** 16:9
- **Scene:** A wide editorial portrait of the studio — a person standing partially turned away or in profile near a window, holding a candle or a piece of linen. Atmospheric. The point is the studio, not the person's face.
- **Prompt:**
> Editorial cinematic portrait of a studio interior. A person in soft ivory linen clothing stands in profile beside a tall arched window, half-turned away from the camera, gently holding a single unlit beige pillar candle. The atelier extends behind — a long worktable with heavy linen, half-finished candles, drying herbs hanging from a wooden rod, a single antique wooden chair. Soft golden hour light streaming through sheer curtains. Refined, atmospheric, quiet luxury studio editorial, no face in clear focus. 35mm lens, f/3.5. 16:9 cinematic crop.

---

## SHOP PAGE PRODUCT IMAGES (LV-S01 through LV-S30)

These are the shop catalog product cards. The candle prompts (LV-S01–S06) follow the formula given at the top of this document. For the other categories, follow the same minimalist still-life formula — single object, soft window light, ivory linen background, generous negative space, 3:4 portrait crop unless noted.

**Home Decor (3:4 portrait, still life on linen):**
- LV-S07 — Olivewood Tray: long carved olivewood tray with visible grain
- LV-S08 — Brass Holders: pair of antique patinated brass candle holders with tapers
- LV-S09 — Vintage Stoneware Bowl: a single asymmetrical hand-thrown stoneware bowl with patina
- LV-S10 — Cut-Glass Decanter: a vintage cut-glass crystal decanter, soft refractions
- LV-S11 — Sculptural Walnut Object: a small abstract carved walnut wood sculpture
- LV-S12 — Stone & Shell Set: composition of three pale river stones, two weathered shells, one piece of driftwood

**Linens (3:4 portrait, folded fabric studies):**
- LV-S13 — Belgian Linen Runner: folded heavy stonewashed natural-toned linen runner
- LV-S14 — Stonewashed Napkin Set: six folded ivory linen napkins in a soft stack
- LV-S15 — Ivory Linen Tablecloth: a folded large ivory linen tablecloth with visible weave
- LV-S16 — Heavy Linen Throw: a folded heavy washed linen throw in oat tones

**Vintage Finds (3:4 portrait, single-object editorial):**
- LV-S17 — Patinated Brass Bowl: a single patinated brass bowl with aged surface
- LV-S18 — Old Gilt Wall Mirror: an antique gilt-framed mirror leaning against a cream plaster wall
- LV-S19 — Vintage Crystal Decanter: an antique crystal decanter with stopper
- LV-S20 — Small Carved Pedestal: a small antique carved wooden pedestal

**Vintage Clothing (2:3 portrait, soft cinematic):**
- LV-S21 — Vintage Silk Slip: an ivory vintage silk slip on a wooden hanger against pale plaster, soft natural light, atmospheric
- LV-S22 — Linen Day Dress: a vintage ivory linen day dress on a wooden hanger, soft window light, refined
- LV-S23 — Weighted Wool Coat: a vintage oat-toned heavy wool coat on a wooden hanger, atmospheric old-world

**Curated Bundles (4:3 landscape, composed group still lifes):**
- LV-S24 through LV-S30 — follow the same direction as LV-12 through LV-17, with each bundle composed as a flat-lay or vignette on cream linen.

---

## How to Generate

**Midjourney v6 / v7:**
Paste the prompt, append `--ar 21:9` (or 3:4, 4:3 etc. matching the aspect ratio above), then add `--style raw --s 100`. Use `--no` flag for the negative prompt list.

**Flux (Replicate / fal.ai):**
Use the prompt as-is. Aspect ratio is a separate parameter on the platform.

**DALL-E / Sora:**
Paste the prompt, add a sentence at the end: "Render in [3:4 portrait / 4:3 landscape / 16:9 widescreen / 21:9 cinematic] aspect ratio."

**Use the negative prompt** (from the top of this document) for every image. It is the single most important step in keeping the work from feeling AI-generated.

---

## A Final Note on Cohesion

The most important thing in this image library is **cohesion across the site**, not any single perfect image. Generate at least three variations of each image and select the one that best matches the rest of the library — same warm palette, same light direction, same softness of shadow. A reader should feel they are walking through a single cinematic world, not a gallery of unrelated scenes.

When you're ready, drop the images into `/images/` in the repo root with the matching `LV-XX.jpg` filename, then swap each `<div class="img-placeholder">...</div>` block in `index.html` for the corresponding `<img>` tag. The site will hold its layout exactly.
