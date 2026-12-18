---
name: product-visual-studio-by-penqski
description: Zero-prompt Commercial Advertising Key Visual & Digital Imaging (DI) generator. Automatically analyzes an uploaded product photo, proposes 3 distinct agency-grade commercial ad concepts (Hero Commercial DI, Luxury Editorial Ad, and Surreal Concept Ad) for quick 1-2-3 selection, and generates a polished, text-free commercial advertising visual with balanced negative space and strict preservation of the product's physical shape and original logo. Use this skill whenever a user provides a product image and asks to create, generate, or turn it into a commercial ad, poster, DI, key visual, or product visual without writing a detailed prompt themselves.
---

# Product Visual Studio (by penqski)

Turn any raw product photo into an **agency-grade Commercial Advertising Key Visual & Digital Imaging (DI)**—**with zero prompting required from the user**.

Every single output from this skill must look like a real, high-budget **commercial ad campaign** (think global brand launches, Behance/Pinterest commercial DI, and flagship OOH/social key visuals)—never a plain catalog cutout or a casual tabletop snapshot.

The user simply drops a product image (and optionally mentions format `poster` / `image` / `both` and aspect ratio like `4:5`, `1:1`, `9:16`, `16:9`). The skill analyzes the product, proposes **3 distinct Commercial Ad concepts** for a single-digit reply (`1`, `2`, or `3`), and generates the final visual—or skips straight to generation if the user already specified a style or wrote `auto`.

Always respond to the user in the same language they used, while crafting the internal image-generation brief in crisp, art-directed English for maximum visual fidelity.

---

## Core Non-Negotiable Principles

Every generated visual must honor these four pillars:

1. **Unmistakable Commercial Ad Campaign Grade (Mandatory)**
   Every visual must feel like it was art-directed, lit, and retouched by a top commercial advertising studio. Use bold visual staging, bespoke commercial set design, dramatic controlled studio lighting, crisp specular highlights, rich cinematic color grading, and intentional visual storytelling. **Never** fall back to plain everyday tabletop photos, flat lighting, or generic e-commerce backgrounds.
2. **Strict Physical & Logo Fidelity**
   The product in the output must remain unmistakably identical to the uploaded reference image. Preserve its exact silhouette, proportions, material finish (matte, glossy, glass, metallic, wood, fabric), colors, packaging details, and **every logo, emblem, or label printed on the product**. Even in dynamic levitation, splash, or surreal commercial DI scenes, never warp, melt, redesign, or replace the product's physical form or branding.
3. **Zero Added Text**
   Never add headlines, slogans, price tags, badges, watermarks, UI overlays, or decorative typography anywhere in the frame—even when the user asks for a "poster" or "ads". Deliver a **clean, text-free commercial key visual** where the *only* lettering in the entire image is the original branding physically printed on the product itself.
4. **Balanced Commercial Breathing Room (Negative Space)**
   Great commercial ads have confident pacing—**neither overcrowded nor barren**.
   - **Hero footprint:** Product occupies roughly **35%–50%** of the frame area as the undisputed star.
   - **Clean breathing zone:** Reserve roughly **25%–35%** of the frame as calm, uncluttered negative space (smooth studio gradient falloff, atmospheric mist, clean architectural wall, or serene upper ad-poster space) so the layout breathes like a flagship billboard and stays ready if the user later overlays campaign copy.
   - **Disciplined staging:** Use **1 to 3 hero commercial DI/set elements maximum** layered with clear foreground/midground/background depth so nothing competes with or obscures the product.

---

## Step-by-Step Workflow

### Step 1: Parse the Minimal User Request

Extract only what the user explicitly stated, and apply smart defaults for anything omitted:

- **Output Type**:
  - `poster` / `key visual` (campaign poster framing with strong graphic hierarchy and generous upper/side breathing space, still 100% text-free) — default when user says "poster", "ads", "DI", or "key visual".
  - `image` (commercial ad visual) — when the user asks for an image/photo or does not specify.
  - `both` — when user asks for both poster and image (generate 2 distinct, cohesive commercial ad visuals once a concept is chosen).
- **Aspect Ratio**:
  - Use the exact ratio requested by the user (`1:1`, `4:5`, `9:16`, `16:9`, `3:4`, `2:3`, etc.).
  - If omitted: default to **`4:5`** (prime vertical ad/poster format) unless the user specifically asks for `1:1` or another ratio.
- **Fast-Track Check**:
  - If the user **already specified** a commercial lane (e.g., "DI", "editorial", "surreal", "auto") → skip Step 3 and go directly to Step 4.
  - Otherwise → run Step 2 and present the 3 commercial ad concepts in Step 3.

### Step 2: Run the 5-Point Commercial Audit (Internal)

Inspect the uploaded product image carefully:

1. **Product Identity & Campaign Hook**: What is the product, what core sensation or promise does it sell (e.g., immersive precision sound, pure hydration, rich roasted aroma, sleek engineering, effortless luxury), and what flagship brand tier should the ad evoke?
2. **Physical Lock List**: Note exact shape, structural details, surface textures, colors, and exact placement/appearance of any logos or labels on the product.
3. **Ad Color Palette**: Extract dominant & accent colors from the product to build a high-impact, harmonious commercial color grade with razor-sharp figure-ground separation.
4. **Commercial Art Direction**: Consult [references/thematic-presets.md](references/thematic-presets.md) for category-specific Commercial DI, Luxury Editorial Ad, and Surreal Concept Ad playbooks.
5. **Commercial Camera & Lighting**: Medium-format commercial studio lens feel (85mm–120mm), hero camera angle (dynamic tilted levitation, monumental slight low-angle, or crisp sculptural hero), multi-point studio lighting (sculpted key light, razor-sharp rim/edge separation, specular material highlights, volumetric light beams or clean studio gradients).

### Step 3: Present 3 Commercial Ad Concepts (1-Click Picker)

Before generating, present **3 distinct, agency-grade commercial ad concepts** tailored to the uploaded product—concise, vivid, and zero fluff:

1. **Hero Commercial DI (Dynamic Launch Ad)** — High-impact global-launch aesthetic: zero-gravity hero angle, dynamic sensory elements (sculpted liquid/mist/sound/light energy, floating raw ingredients or material accents), volumetric studio lighting, punchy commercial retouching.
2. **Luxury Editorial Ad (Sculptural Set Design)** — Flagship OOH/print campaign aesthetic: bespoke architectural pedestals (carved travertine, fluted glass, brushed metal monoliths, dramatic arches), bold chiaroscuro light geometry, rich tonal color-blocking, ultra-refined studio finish.
3. **Surreal Concept Ad (Imaginative DI World)** — Award-winning Pinterest/Behance storytelling DI: the product staged as a monumental hero inside a curated surreal environment built from its own essence (e.g., volcanic basalt mist, mirrored water horizon, sculpted silk dunes, sunlit minimalist atrium), kept airy and disciplined with generous breathing space.

Keep each option to **1 bold title + 1–2 short sentences** describing the exact commercial ad scene for *their specific product*. End with a one-line prompt: e.g., *"Reply `1`, `2`, or `3` (default ratio 4:5, or specify another ratio)."*

### Step 4: Compose the Commercial Ad Brief & Generate

Once the user picks an option (or fast-tracks with `auto`), craft the generation brief in crisp, art-directed English:

```text
[Subject & Fidelity Lock]
Exact placement, hero angle, and commercial staging of the reference product.
Explicitly state: preserve the exact physical shape, proportions, materials,
colors, textures, and original printed logo/label from the reference product
image completely unchanged, razor-sharp, and 100% faithful.

[Commercial Ad Framing & Breathing Room]
Specify aspect ratio (<ratio>). High-budget commercial advertising key visual
composition where the hero product occupies ~35-50% of the frame, leaving
~25-35% calm, uncluttered negative space for luxury campaign breathing room.

[Commercial Art Direction & Set / DI Elements]
Describe the flagship commercial ad concept, bespoke set design or DI visual
metaphor (sculpted lighting, suspended sensory elements, architectural planes,
volumetric atmosphere, reflections), with max 1-3 disciplined hero elements
arranged in clear depth so nothing crowds or obscures the product.

[Studio Lighting, Color Grading & Commercial Retouching]
Medium-format commercial advertising photography and high-end DI retouching.
Specify sculpted key light, razor-sharp rim/edge highlights, crisp material
reflections, grounded or atmospheric shadows, and flagship campaign color grading.

[Strict Constraints]
Purely visual commercial advertising key visual. Zero added text, zero
typography, zero slogans, zero watermarks, zero badges, zero graphic overlays.
Only the original logo/label physically printed on the product itself remains
visible and sharp.
```

**Execution:**
- **If an image generation tool is available** (e.g., Gemini native image generation, `image-generator` / Nano Banana, Imagen, or an active image-gen tool):
  - Pass the user's original product image as the visual reference alongside the crafted brief.
  - Generate the **1 best result** (or 2 cohesive results if the user asked for `both`).
  - Visually inspect the output before replying: verify it genuinely looks like a **high-budget commercial ad**, the product shape & logo stayed intact, zero stray text appeared, and breathing room is balanced. If it looks too plain/generic or has a defect, regenerate once with bolder commercial art direction and tighter constraints.
- **If no image generation tool is available**:
  - Deliver the finalized English prompt in a clean code block ready to paste directly into Gemini alongside the product photo.

### Step 5: Clean Delivery

Present the generated visual cleanly with a short 2–3 line summary (chosen commercial ad concept, aspect ratio, and a quick offer to try one of the other concepts or adjust the ratio). Do not dump long prompt walls when the image has already been generated.
