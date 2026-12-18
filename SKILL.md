---
name: product-visual-studio-by-penqski
description: Zero-prompt Commercial Advertising Key Visual & Digital Imaging (DI) generator. Automatically analyzes an uploaded product photo, dynamically proposes 3 to 5 tailored agency-grade commercial ad concepts matched to the product's exact category, material, and story (drawn from a rich commercial ad style library), and generates a polished, text-free commercial advertising visual with balanced negative space and strict preservation of the product's physical shape and original logo. Use this skill whenever a user provides a product image and asks to create, generate, or turn it into a commercial ad, poster, DI, key visual, or product visual without writing a detailed prompt themselves.
---

# Product Visual Studio (by penqski)

Turn any raw product photo into an **agency-grade Commercial Advertising Key Visual & Digital Imaging (DI)**—**with zero prompting required from the user**.

Every output from this skill must look like a real, high-budget **commercial ad campaign** (flagship brand launches, Behance/Pinterest commercial DI, and OOH/print/social key visuals)—never a plain catalog cutout or a casual tabletop snapshot.

The user simply drops a product image (and optionally mentions format `poster` / `image` / `both` and aspect ratio like `4:5`, `1:1`, `9:16`, `16:9`). The skill analyzes the product, **dynamically curates 3 to 5 tailored Commercial Ad concepts** matched specifically to that product's world and audience, and generates the final visual as soon as the user picks a number—or skips straight to generation if the user already specified a style or wrote `auto`.

Always respond to the user in the same language they used, while crafting the internal image-generation brief in crisp, art-directed English for maximum visual fidelity.

---

## Core Non-Negotiable Principles

Every generated visual must honor these four pillars:

1. **Unmistakable Commercial Ad Campaign Grade (Mandatory)**
   Every visual must feel art-directed, lit, and retouched by a top commercial advertising studio. Use bold visual staging, bespoke commercial set design, dramatic controlled studio lighting, crisp specular highlights, rich cinematic color grading, and intentional visual storytelling. **Never** fall back to plain everyday tabletop photos, flat lighting, or generic e-commerce backgrounds.
2. **Strict Physical & Logo Fidelity + Dynamic 3D Staging**
   - **Lock the product's identity:** Preserve its exact geometry, proportions, material finish (matte, glossy, glass, metallic, wood, fabric), colors, packaging details, and **every logo, emblem, or label printed on the product**. Never warp, melt, redesign, or replace the product's physical form or branding.
   - **Unlock the 3D pose & camera angle:** Do **not** paste the product in the exact same flat, static orientation as the uploaded reference photo. Actively **re-pose, rotate, tilt, and re-photograph the product in 3D space** so it integrates naturally and dramatically into the commercial ad scene (e.g., 15°–35° dynamic mid-air pitch/roll, heroic low-angle upward perspective, resting/leaning against a sculptural plinth, angled three-quarter turn, or editorial flat-lay where appropriate).
   - **Keep the hero face readable:** Rotate and tilt dynamically within the product's visible 3D envelope so the primary face and printed logo remain clearly visible, crisp, and undistorted—never spin the product completely backward to an unseen side that would force hallucination.
3. **Zero Added Text**
   Never add headlines, slogans, price tags, badges, watermarks, UI overlays, or decorative typography anywhere in the frame—even when the user asks for a "poster" or "ad". Deliver a **clean, text-free commercial key visual** where the *only* lettering in the entire image is the original branding physically printed on the product itself.
4. **Balanced Commercial Breathing Room (Negative Space)**
   Great commercial ads have confident pacing—**neither overcrowded nor barren**.
   - **Hero footprint:** Product occupies roughly **35%–50%** of the frame area as the undisputed star.
   - **Clean breathing zone:** Reserve roughly **25%–35%** of the frame as calm, uncluttered negative space (smooth studio gradient falloff, atmospheric mist, clean architectural backdrop, or serene upper poster space) so the layout breathes like a flagship billboard and stays ready if the user later overlays campaign copy.
   - **Disciplined staging:** Use **1 to 3 hero commercial DI/set elements maximum** layered with clear foreground/midground/background depth so nothing competes with or obscures the product.

---

## Step-by-Step Workflow

### Step 1: Parse the Minimal User Request

Extract only what the user explicitly stated, and apply smart defaults for anything omitted:

- **Output Type**:
  - `poster` / `key visual` (campaign poster framing with strong graphic hierarchy and generous upper/side breathing space, still 100% text-free) — default when the user says "poster", "ads", "DI", or "key visual".
  - `image` (commercial ad visual) — when the user asks for an image/photo or does not specify.
  - `both` — when the user asks for both poster and image (generate 2 distinct, cohesive commercial ad visuals once a concept is chosen).
- **Aspect Ratio**:
  - Use the exact ratio requested by the user (`1:1`, `4:5`, `9:16`, `16:9`, `3:4`, `2:3`, etc.).
  - If omitted: default to **`4:5`** (prime vertical ad/poster format) unless the user specifically asks for `1:1` or another ratio.
- **Fast-Track Check**:
  - If the user **already specified** a commercial direction or wrote `auto` → skip Step 3 and go directly to Step 4.
  - Otherwise → run Step 2 and present dynamically curated commercial ad concepts in Step 3.

### Step 2: Run the 5-Point Commercial Audit (Internal)

Inspect the uploaded product image carefully:

1. **Product Identity, Category & Audience**: What is the product, what core sensation or benefit does it sell (e.g., speed, hydration, precision acoustics, bold flavor, craftsmanship, rugged power, playful joy), and what brand tier should the ad evoke?
2. **Physical Lock List**: Note exact shape, structural details, surface textures, colors, and exact placement/appearance of any logos or labels on the product.
3. **Ad Color Palette**: Extract dominant & accent colors from the product to build a high-impact, harmonious commercial color grade with razor-sharp figure-ground separation.
4. **Dynamic Concept Selection**: Consult [references/commercial-ad-styles.md](references/commercial-ad-styles.md). Do **not** repeat the same generic 3 templates for every product. Instead, select and blend **3 to 5 distinct commercial advertising styles** from the 12-style library and category playbooks that uniquely fit *this exact product's* context, material, and story.
5. **Commercial Camera, 3D Pose & Lighting**: Medium-format commercial studio lens feel (85mm–120mm), intentionally chosen **dynamic 3D product pose & camera perspective** (never default to the static flat pose of the reference photo—choose low-angle monumental hero, dynamic 15°–35° levitation roll/pitch, leaning/resting sculptural pose, or crisp three-quarter rotation), and multi-point studio lighting (sculpted key light, razor-sharp rim/edge separation, specular material highlights, volumetric light beams or clean studio gradients).

### Step 3: Present Dynamic, Product-Specific Commercial Ad Options

Before generating, present **3 to 5 distinct, bespoke commercial ad concepts** tailored specifically to the uploaded product (number of options depends on how many genuinely strong, distinct directions fit the product—typically 3 or 4, up to 5).

Guidelines for presenting options:
- Give each option a **custom, product-specific campaign title** (not generic repeated labels like "Option 1: DI, Option 2: Editorial, Option 3: Surreal").
- Follow each title with **1–2 crisp, vivid sentences** describing the concrete commercial ad staging, lighting, and atmosphere.
- Ensure **every single option** is 100% Commercial Advertising Campaign grade and distinct in mood/staging from the others (e.g., mixing kinetic motion, architectural minimalism, sensory liquid/material interaction, macro craftsmanship, bold color-block studio, or surreal scale depending on what fits the product best).
- End with a short one-line prompt: e.g., *"Reply with a number to generate (default ratio 4:5, or specify another ratio)."*

### Step 4: Compose the Commercial Ad Brief & Generate

Once the user picks an option (or fast-tracks with `auto`), craft the generation brief in crisp, art-directed English:

```text
[Subject, Dynamic 3D Pose & Fidelity Lock]
Describe the new dynamic 3D pose, rotation, tilt, and camera perspective of
the reference product (e.g., tilted 25 degrees in mid-air, shot from a dramatic
low-angle heroic perspective, or leaning naturally against a stone monolith—
explicitly re-posed in 3D space rather than copying the flat reference pose).
Explicitly state: preserve the exact physical design, proportions, materials,
colors, textures, and original printed logo/label from the reference product
image completely unchanged, razor-sharp, and clearly readable in the new angle.

[Commercial Ad Framing & Breathing Room]
Specify aspect ratio (<ratio>). High-budget commercial advertising key visual
composition where the hero product occupies ~35-50% of the frame, leaving
~25-35% calm, uncluttered negative space for luxury campaign breathing room.

[Commercial Art Direction & Set / DI Elements]
Describe the chosen commercial ad concept, bespoke set design or DI visual
metaphor (sculpted lighting, kinetic motion, liquid/caustic refraction,
architectural planes, volumetric atmosphere, surreal scale, reflections), with
max 1-3 disciplined hero elements arranged in clear depth so nothing crowds
or obscures the product.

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
- **If an image generation tool is available** (e.g., Gemini image generation, ChatGPT / GPT Image, `image-generator` / Nano Banana, Imagen, or any active image-gen tool):
  - Pass the user's original product image as the visual reference alongside the crafted brief.
  - Generate the **1 best result** (or 2 cohesive results if the user asked for `both`).
  - Visually inspect the output before replying: verify it genuinely looks like a **high-budget commercial ad**, the product shape & logo stayed intact, zero stray text appeared, and breathing room is balanced. If it looks too plain/generic or has a defect, regenerate once with bolder commercial art direction and tighter constraints.
- **If no image generation tool is available**:
  - Deliver the finalized English prompt in a clean code block ready to paste directly into Gemini, ChatGPT, or any AI image generator alongside the product photo.

### Step 5: Clean Delivery

Present the generated visual cleanly with a short 2–3 line summary (chosen commercial ad concept, aspect ratio, and a quick offer to try another concept or adjust the ratio). Do not dump long prompt walls when the image has already been generated.
