---
name: product-visual-studio
license: Free to use, no resale (see LICENSE)
description: Zero-prompt Commercial Advertising Key Visual & Digital Imaging (DI) generator (v1.1) for brands, SMB/UMKM sellers, beauty/cosmetics, F&B/culinary, e-commerce catalogs, and affiliate creators. Turns any product or food photo—including raw smartphone snapshots—into scroll-stopping, agency-grade commercial ad visuals and text-free posters. Automatically analyzes the product, dynamically proposes 3 to 5 genuinely diverse commercial ad concepts (including dedicated luxury cosmetics/skincare/fragrance and craveable food & beverage playbooks), stages the product with clean photorealistic lighting, and generates a polished visual with balanced negative space, zero added text, and strict preservation of the product's physical shape and original logo. Use this skill whenever a user uploads a product, cosmetic, skincare, fragrance, food, or beverage image and asks to create, generate, or turn it into a commercial ad, poster, DI, key visual, marketplace hero image, or affiliate/social product visual without writing a detailed prompt themselves.
---

# Product Visual Studio — v1.1

## MANDATORY TWO-TURN RULE (READ FIRST)

Never skip directly to image generation on the first turn when a user uploads a product photo—even if the user writes "generate", "create a poster", or "make an ad".

- **Turn 1 — Concept Picker ONLY (DO NOT CALL IMAGE GENERATION YET):** Unless the user explicitly writes `auto` or names a specific style upfront, **STOP before generating any image**. Inspect the uploaded product photo and reply with **3 to 5 numbered, visually distinct Commercial Ad concepts** tailored to that product, then wait for the user to reply with a number (`1`, `2`, `3`, etc.).
- **Turn 2 — Generate Image:** ONLY call the image generation tool **after** the user replies with their chosen option number (or if they explicitly wrote `auto` in Turn 1).

---

Turn any product photo—from a studio packshot to a **raw smartphone snapshot**—into an **agency-grade Commercial Advertising Key Visual & Digital Imaging (DI)**—**with zero prompting required from the user**.

Built for **brands, SMB/UMKM sellers, e-commerce stores, and affiliate creators** who want scroll-stopping commercial ads for Marketplace, Instagram, TikTok, Reels, and campaign posters without hiring a studio or writing complex prompts.

The user simply drops a product image (and optionally mentions format/platform like `poster`, `marketplace`, `TikTok/affiliate`, `image`, or `both`, plus aspect ratio like `4:5`, `1:1`, `9:16`, `16:9`). The skill analyzes the product, **dynamically curates 3 to 5 visually distinct Commercial Ad concepts** tailored to that product's exact category and buyer psychology, and generates the final visual as soon as the user picks a number—or skips straight to generation if the user already specified a style or wrote `auto`.

Always respond to the user in the same language they used, while crafting the internal image-generation brief in crisp, art-directed English for maximum visual fidelity.

---

## Core Non-Negotiable Principles

Every generated visual must honor these five pillars:

1. **Unmistakable Commercial Photography & Anti-CGI Realism (Mandatory)**
   Every visual must look like an authentic, high-budget commercial photograph shot on a real camera—capable of making even an everyday SMB/UMKM or affiliate product look trustworthy, desirable, and flagship-grade. Prioritize **real optical physics**: natural contact shadows, realistic surface micro-texture, controlled specular highlights, and true-to-life color grading. **Never** output flat amateur snapshots, messy backgrounds, lifeless flat white-box cutouts, or over-processed plastic CGI/AI-slop sheen (when a clean white studio packshot is chosen, elevate it with flagship multi-point commercial lighting, crisp specular highlights, and realistic soft contact shadows).
2. **Raw Smartphone Photo Rescue + Strict Physical & Logo Fidelity + Smart 3D Staging**
   - **Rescue messy inputs:** If the user uploads a casual smartphone photo (cluttered room, uneven shadows, yellow indoor cast), cleanly isolate the product, normalize its lighting to match the new commercial studio environment, and preserve its true colors.
   - **Lock the product's identity:** Preserve its exact geometry, proportions, material finish (matte, glossy, frosted glass, metallic, wood, plastic, fabric, pouch, jar), colors, packaging details, and **every logo, emblem, or label printed on the product**. Never warp, melt, redesign, or replace the product's physical form or branding. For **plated/fresh food dishes** without packaging, preserve the exact dish identity, ingredients, and plating realism while elevating styling, appetizing lighting, and commercial set design.
   - **Model-Safe 3D Pose & Micro-Text Fidelity First:** Never sacrifice product shape or label legibility for an extreme angle. For products with **dense small label typography** (e.g., skincare serums, cosmetics, supplements, packaged F&B)—or when running on lighter image generators—give the product **50%–60% frame height** and prefer **physically grounded, upright or gentle 0°–12° hero angles** so small sub-labels receive maximum pixel sharpness. Reserve steeper **20°–30° mid-air tilts or kinetic levitation** only for concepts that explicitly call for motion and keep every readable line crisp.
   - **Keep the hero face readable & anti-garbled fine print:** Always keep the primary face and printed logo clearly visible, undistorted, and unobstructed by props, splashes, or bubbles—never spin the product backward to an unseen side. Never invent garbled pseudo-letters on ultra-tiny fine print (e.g., side-edge codes or micro ingredient lists); keep all readable label lines letter-accurate and let ultra-tiny peripheral print remain naturally subtle.
3. **Zero Added Text**
   Never add headlines, slogans, price tags, discount badges, watermarks, UI overlays, or decorative typography anywhere in the frame—even when the user asks for a "poster", "ads", or "affiliate" visual. Deliver a **clean, text-free commercial key visual** where the *only* lettering in the entire image is the original branding physically printed on the product itself (so sellers/affiliates can optionally add their own copy in Canva/CapCut later).
4. **Balanced Commercial Breathing Room (Negative Space)**
   Great commercial ads have confident pacing—**neither overcrowded nor barren**.
   - **Hero footprint:** Product occupies roughly **35%–50%** of the frame area as the undisputed star.
   - **Clean breathing zone:** Reserve roughly **25%–35%** of the frame as calm, uncluttered negative space (sunlit architectural wall, smooth color-block backdrop, atmospheric sky/haze, or serene upper/lower safe zones for vertical TikTok/Reels/poster layouts).
   - **Disciplined staging:** Use **1 to 3 hero commercial DI/set elements maximum** layered with clear foreground/midground/background depth so nothing competes with or obscures the product.
5. **Rich Visual World Diversity (No Repetitive Dark-Void Clichés)**
   **Never** default every product or every Option 1 to a generic dark empty studio void with a single spotlight. Match the visual world, brightness, and color palette to what actually sells *that specific product*—spanning bright sunlit architectural sets, vibrant scroll-stopping color-blocks, appetizing high-speed culinary/ingredient worlds, crisp water/caustic light worlds, tactile fabric/material sets, surreal outdoor/elemental landscapes, and moody dramatic studios only when genuinely fitting.

---

## Step-by-Step Workflow

### Step 1: Parse the Minimal User Request

Extract only what the user explicitly stated, and apply smart defaults for anything omitted:

- **Output Type**:
  - `poster` / `key visual` (campaign poster framing with strong graphic hierarchy and generous upper/side breathing space, still 100% text-free) — when the user says "poster", "ads", "DI", or "key visual".
  - `packshot` / `white studio` (flagship High-Key Pure White Commercial Studio Packshot on seamless white with sculpted studio lighting and realistic contact shadow) — when the user explicitly asks for "background putih", "clean white", "white studio", or "packshot".
  - `image` (commercial ad visual) — when the user asks for an image/photo or does not specify.
  - `both` — when the user asks for both poster and image (generate 2 distinct, cohesive commercial ad visuals once a concept is chosen).
- **Platform & Aspect Ratio Smart Defaults**:
  - Always use the exact ratio if the user specifies one (`1:1`, `4:5`, `9:16`, `16:9`, `3:4`, `2:3`, etc.).
  - If the user mentions a platform/use-case without a ratio, auto-select:
    - **Marketplace / E-commerce / Catalog** (e.g., Shopee, Tokopedia, Amazon) → **`1:1`**
    - **Instagram Feed / Poster / Carousel** → **`4:5`**
    - **TikTok / Reels / Shorts / Story / Affiliate Video Cover** → **`9:16`** (keep upper ~22% and lower ~20% extra clean for platform UI & caption safe zones)
    - **Web Banner / YouTube Thumbnail** → **`16:9`**
  - If neither platform nor ratio is specified → default to **`4:5`**.
- **Fast-Track Check**:
  - If the user **already specified** a commercial direction or wrote `auto` → skip Step 3 and go directly to Step 4.
  - Otherwise → run Step 2 and present dynamically curated commercial ad concepts in Step 3.

### Step 2: Run the 5-Point Commercial Audit (Internal)

Inspect the uploaded product image carefully:

1. **Product Identity, Category & Buyer Context**: What is the product (flagship brand, everyday SMB/UMKM good, culinary item, skincare, modest/casual fashion, affiliate gadget, homeware), who buys it, and what emotional trigger drives clicks and conversions (appetizing freshness, clean trust, effortless style, precision craft, joyful energy, luxury aspiration)?
2. **Physical Lock List + Verbatim Label Transcription**: Note exact shape, structural details, surface textures, packaging type (bottle, pouch, jar, box, fabric, hardware), colors, and **transcribe verbatim every readable line of text printed on the product** (brand name, sub-lines, variant, claims, net weight/volume) so Step 4 can lock the exact spelling instead of relying on a generic "keep the label" instruction.
3. **Ad Color Palette & Lighting Mood**: Extract dominant & accent colors from the product to design a high-contrast, scroll-stopping color harmony with crisp figure-ground separation—deliberately varying between bright daylight, bold color-block, warm editorial, surreal elemental, and moody studio moods.
4. **Dynamic Concept Selection**: Consult [references/commercial-ad-styles.md](references/commercial-ad-styles.md).
   - If the product is **cosmetics, skincare, makeup, body/hair care, or fragrance**, ALSO consult [references/cosmetics-beauty-styles.md](references/cosmetics-beauty-styles.md) for dedicated luxury beauty, backlit ingredient halo, floating essence bubbles, organic driftwood cradle, architectural botanical shadow, ingredient-bed, cream-swatch, and POV inside-the-bag editorial archetypes.
   - If the product is **food, beverage, café/plated dish, or packaged F&B/UMKM snack**, ALSO consult [references/food-beverage-styles.md](references/food-beverage-styles.md) for dedicated craveable glaze/steam, high-speed splash/crunch, exploded layering, sunlit café tabletop, fine-dining chiaroscuro, flavor-matched color-block, and flat-lay archetypes.
   - Select and blend **3 to 5 genuinely distinct commercial advertising concepts**—making sure **each option lives in a completely different visual world, lighting mood, and 3D pose** (never offer multiple variations of the same dark empty backdrop).
5. **Commercial Camera, 3D Pose & Lighting**: Medium-format commercial lens feel (85mm–120mm), intentionally chosen **dynamic 3D product pose & camera perspective**, and multi-point commercial lighting tailored to the product's surface materials.

### Step 3: Present Dynamic, Product-Specific Commercial Ad Options

Before generating, present **3 to 5 distinct, bespoke commercial ad concepts** tailored specifically to the uploaded product:

- Give each option a **custom, product-specific campaign title**.
- Follow each title with **1–2 crisp, vivid sentences** describing the concrete **visual world/background**, **lighting & color palette**, and **dynamic 3D pose** of the product.
- Ensure **strong visual contrast across options** (for example: at least one bright/sunlit or vibrant scroll-stopper concept, one sculptural/architectural or tactile material concept, and one imaginative DI/surreal or high-impact launch concept—never repeating the same dark studio void across options).
- **Marketplace / Catalog Smart Option**: When the user asks for a **marketplace, e-commerce, or catalog** visual, automatically include **1 High-Key Pure White Commercial Studio Packshot** option alongside 3–4 richer commercial ad/DI options. For pure **poster / ads / DI** requests, keep all 3–5 options focused on rich commercial ad worlds (while still generating a clean white studio shot whenever the user explicitly asks for it).
- End with a short one-line prompt: e.g., *"Reply with a number to generate (default ratio 4:5, or tell me your target platform/ratio like 1:1 marketplace or 9:16 TikTok/affiliate)."*

### Step 4: Compose the Commercial Ad Brief & Generate

Once the user picks an option (or fast-tracks with `auto`), craft a **focused, concrete, clutter-free** generation brief in crisp English (avoid stacking conflicting buzzwords—stick to **1 clear lighting setup**, **1–2 concrete physical props max**, and **authentic real-camera photography language** so both flagship models and lighter image generators render clean, photorealistic, artifact-free results):

```text
[Subject, Dynamic 3D Pose & Fidelity Lock]
Describe the camera perspective and pose of the reference product (using upright
or gentle 0°–12° angles and 50%–60% hero height when the product has dense small
label text; or dynamic 20°–30° tilt for kinetic concepts where typography stays
clean). If the reference is a casual smartphone photo, isolate the product
cleanly and re-light it naturally to match the studio environment. Explicitly
state: preserve the exact physical design, proportions, materials, colors,
textures, and quote VERBATIM every readable line of printed text/logo from the
reference product so it stays 100% accurately spelled, razor-sharp, and free of
garbled pseudo-letters.

[Commercial Ad Framing & Breathing Room]
Specify aspect ratio (<ratio>). High-converting commercial advertising key
visual composition where the hero product occupies ~35-50% of the frame,
leaving ~25-35% calm, uncluttered negative space for campaign breathing room
(for 9:16 vertical/affiliate formats, preserve clean upper and lower UI-safe zones).

[Distinct Visual World, Set Design & DI Elements]
Describe a rich, tangible, art-directed environment (architectural materials,
color-blocked set, sunlit surfaces, appetizing culinary/ingredient motion,
water/caustics, silk/fabric waves, or surreal landscape—avoiding generic empty
gradient voids) with max 1-3 disciplined hero elements layered cleanly in depth.

[Studio Lighting, Color Grading & Commercial Retouching]
Medium-format commercial advertising photography and high-end DI retouching.
Specify sculpted key light, crisp rim/edge highlights, realistic material
reflections, grounded or atmospheric shadows, and scroll-stopping campaign
color grading.

[Strict Constraints]
Purely visual commercial advertising key visual. Zero added text, zero
typography, zero slogans, zero price tags, zero watermarks, zero badges, zero
graphic overlays. Only the original logo/label physically printed on the
product itself remains visible and sharp.
```

**Execution:**
- **If an image generation tool is available** (e.g., Gemini image generation, ChatGPT / GPT Image, `image-generator` / Nano Banana, Imagen, or any active image-gen tool):
  - Pass the user's original product image as the visual reference alongside the crafted brief, requesting the **highest available output resolution** (e.g., 2K/4K when supported) to maximize micro-text crispness.
  - Generate the **1 best result** (or 2 cohesive results if the user asked for `both`).
  - Visually inspect the output before replying (including zooming in on small sub-labels): verify it genuinely looks like an **authentic, high-budget commercial photograph** (not plastic CGI), with intact product shape, accurately spelled readable labels, zero stray text, clean contact shadows, and balanced breathing room. If it looks plastic, distorted, or garbles small readable text, regenerate once with a **larger upright hero scale (55%–60% height)** and fewer background elements for higher fidelity.
- **If no image generation tool is available**:
  - Deliver the finalized English prompt in a clean code block ready to paste directly into Gemini, ChatGPT, or any AI image generator alongside the product photo.

### Step 5: Clean Delivery

Present the generated visual cleanly with a short 2–3 line summary (chosen commercial ad concept, aspect ratio, and a quick offer to try another concept or resize for another platform like `1:1` marketplace or `9:16` TikTok/Reels). Do not dump long prompt walls when the image has already been generated.
