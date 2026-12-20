# product-visual-studio (v1.1)

Zero-prompt **Commercial Ads & Digital Imaging (DI)** skill for **brands, beauty/cosmetics, F&B/culinary, SMB/UMKM sellers, e-commerce catalogs, and affiliate creators**.

Compatible with **Gemini**, **ChatGPT**, **Claude**, **Antigravity**, **Cursor**, **Codex**, **Gemini CLI**, and any Agent Skills-compatible AI platform.

Simply upload any product photo—even a **raw smartphone snapshot**—and the skill automatically cleans up the staging, dynamically curates **3 to 5 visually distinct commercial ad concepts** (across bright sunlit architecture, bold color-block pop sets, kinetic ingredient/liquid motion, sculptural editorials, and surreal DI worlds), re-poses the product dynamically in 3D space, and generates a polished, text-free commercial key visual as soon as you pick a number.

## Key Features

- **Commercial Ad & Scroll-Stopping Grade** — Turns everyday SMB/UMKM, affiliate, and flagship products into agency-grade commercial ads—never plain cutouts or messy tabletop snapshots.
- **Raw Smartphone Photo Rescue** — Cleanly isolates products from casual phone photos and re-lights them naturally into bespoke commercial environments.
- **Rich Visual World Diversity (13 Core Ad Archetypes + Dedicated Beauty & F&B Playbooks)** — Never stuck on generic dark studio voids; every product gets 3 to 5 genuinely different worlds, lighting moods, and color palettes tailored to its category and buyer psychology—including a **High-Key Pure White Commercial Studio Packshot** option for clean marketplace/catalog heroes.
- **Luxury Cosmetics, Skincare & Fragrance Playbook *(New in v1.1)*** — Dedicated editorial beauty worlds including Backlit Translucent Ingredient Halo, Floating Essence Bubbles & Hydration DI, Sculptural Organic Driftwood/Botanical Levitation, Architectural Botanical Composition with Diagonal Shadow, Sun-Drenched Ingredient Bed Immersion, Viral POV "Inside-the-Bag" Portal Shot, Cream Swatch Texture Ribbons, and Frosted Fluted-Glass Vanity Refraction.
- **Food, Beverage & Culinary Playbook *(New in v1.1)*** — Dedicated craveable F&B visual worlds for both plated dishes and packaged UMKM snacks/drinks: Appetizing Glaze/Drizzle & Rising Steam, High-Speed Splash & Crunch Burst, Gravity-Defying Exploded Layering DI, Sunlit Editorial Café Tabletop, Moody Fine-Dining Chiaroscuro, Flavor-Matched Color-Block Pop, Overhead Flat-Lay, and Fresh Ingredient Immersion.
- **Dynamic 3D Staging + 100% Product & Logo Fidelity** — Actively rotates, tilts, and re-angles the product in 3D space while preserving its exact physical design, materials, colors, and original printed logo/label.
- **Zero Added Text & Balanced Breathing Room** — Pure, text-free commercial visuals with disciplined negative space—including platform-aware safe zones for **Marketplace (`1:1`)**, **Instagram/Poster (`4:5`)**, and **TikTok/Reels/Affiliate (`9:16`)**.

---

## Installation

### Option 1: Quick Install via CLI (Antigravity, Claude Code, Codex, Cursor, Gemini CLI)

Install directly from GitHub with a single command:

```bash
npx skills add superpenqski/product-visual-studio-by-penqski -g -y
```

To pull the latest updates anytime:

```bash
npx skills update -g
```

### Option 2: Upload Skill (Gemini, Claude, and Skill-Enabled Web Apps)

`SKILL.md` is placed directly in the **root (first level)** of this repository for instant upload compatibility:

1. Download this repository as a ZIP (or clone it).
2. In your AI platform's **Upload skill** menu, select the repository folder (containing `SKILL.md` at the first level and `references/`).

### Option 3: ChatGPT (Custom GPT / Projects), Meta AI & Other AI Platforms

1. Create a new **Custom GPT** or **Project** in ChatGPT—or start a fresh chat in **Meta AI** (or any AI platform that supports custom instructions / image upload).
2. Paste the contents of [`SKILL.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/SKILL.md) into **Instructions** (or as your first setup message in Meta AI).
3. *(Optional, recommended)* Upload [`references/commercial-ad-styles.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/references/commercial-ad-styles.md), [`references/cosmetics-beauty-styles.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/references/cosmetics-beauty-styles.md), and [`references/food-beverage-styles.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/references/food-beverage-styles.md) into **Knowledge / Files** and enable image generation.

---

## Usage

Attach any product photo—no detailed prompt required:

- **Marketplace hero image (auto `1:1`):**
  > `[upload product photo]` create a marketplace product visual using `product-visual-studio`

- **TikTok / Reels / Affiliate vertical visual (auto `9:16` with UI-safe space):**
  > `[upload product photo]` create an affiliate visual for TikTok using `product-visual-studio`

- **Clean pure-white studio packshot (`1:1` catalog/PDP):**
  > `[upload product photo]` create a clean white studio packshot using `product-visual-studio`

- **Campaign poster (default `4:5`):**
  > `[upload product photo]` create a poster using `product-visual-studio` in 4:5 ratio

The skill will present **3 to 5 visually distinct commercial ad concepts** for your product—reply with a number to generate (or include `auto` upfront to generate immediately).

---

## Image Generator & Model Notes

Final visual sharpness—especially preserving tiny printed label typography and complex 3D levitation—depends on the underlying image generator's reference-preservation strength:

- **Best results**: Reference-aware flagship image models (such as **Gemini Image / Nano Banana** and **GPT Image**).
- **Lighter / third-party image engines (e.g., Muse, Meta AI, or general img2img tools)**: Grounded, minimalist concepts (*High-Key Pure White Studio Packshot*, *Backlit Ingredient Halo*, *Fluted-Glass Morning Vanity*, *Sunlit Editorial Tabletop*) produce noticeably cleaner, more photorealistic output than steep mid-air levitation or heavy splash DI. v1.1 includes built-in anti-CGI realism, verbatim label transcription lock, and model-safe pose restraint to maximize consistency across platforms.
- **Micro-text & print-grade zoom tip**: v1.1 automatically scales dense-label products (such as skincare serums) slightly larger in upright/gentle angles to maximize pixel clarity on small sub-labels. For extreme 300% zoom or large-format print where 2mm fine print must be vector-sharp, combine the generated scene with a quick original-label composite in Photoshop/Canva/Figma.

---

## Repository Structure

```text
.
├── LICENSE
├── README.md
├── SKILL.md
└── references/
    ├── commercial-ad-styles.md
    ├── cosmetics-beauty-styles.md
    └── food-beverage-styles.md
```

---

## License

Free to use for personal, UMKM/SMB, brand, affiliate, and client projects—all visuals you generate are 100% yours to use commercially. Please don't resell or repackage the skill files (`SKILL.md` / `references/`) as a paid product without permission. See [LICENSE](LICENSE) for details.
