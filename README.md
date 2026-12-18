# product-visual-studio-by-penqski

Zero-prompt **Commercial Ads & Digital Imaging (DI)** skill for generating studio-grade product visuals and text-free campaign posters.

Simply upload a product photo—the skill automatically analyzes the product, proposes **3 commercial advertising concepts** (*Hero Commercial DI*, *Luxury Editorial Ad*, or *Surreal Concept Ad*), and generates a polished commercial key visual as soon as you reply `1`, `2`, or `3`.

## Key Features

- **Commercial Ad Campaign Grade** — Every output is art-directed to look like a real commercial ad campaign (Digital Imaging, bespoke sculptural sets, dramatic studio lighting, and cinematic color grading)—never a plain catalog cutout or casual tabletop snapshot.
- **100% Product & Logo Fidelity** — Preserves the exact physical silhouette, proportions, materials, colors, and original printed logo/label on the product without distortion.
- **Zero Added Text** — Pure, text-free commercial visuals with no added headlines, taglines, badges, or watermarks.
- **Balanced Breathing Room** — Disciplined negative space and framing so the composition feels airy, balanced, and ready for campaign use.

---

## Installation & Setup

### Option 1: Gemini Web / App (Recommended via Gemini Gem — One-Time Setup)

1. Open [Gemini](https://gemini.google.com) → **Gem manager** → **New Gem**.
2. Name it `Product Visual Studio`.
3. Copy the contents of [`product-visual-studio-by-penqski/SKILL.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/product-visual-studio-by-penqski/SKILL.md) and paste it into **Instructions**.
4. *(Optional, recommended)* Upload [`product-visual-studio-by-penqski/references/thematic-presets.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/product-visual-studio-by-penqski/references/thematic-presets.md) into the Gem's **Knowledge / Files** section.
5. Click **Save**.

From then on, simply open the Gem, upload a product photo, and type `poster 4:5` (or `image 1:1`) — pick `1`, `2`, or `3` to generate.

### Option 2: AI Coding Agents & CLI (Antigravity, Gemini CLI, Claude Code, etc.)

Clone this repository and copy the `product-visual-studio-by-penqski` folder into your agent's skills directory (e.g., `~/.agents/skills/`, `~/.gemini/config/skills/`, or `.claude/skills/`):

```bash
git clone https://github.com/superpenqski/product-visual-studio-by-penqski.git
cp -r product-visual-studio-by-penqski/product-visual-studio-by-penqski ~/.agents/skills/
```

## Usage

Attach a product photo—no detailed prompt required:

- **Generate a campaign poster (default 4:5 ratio):**
  > `[upload product photo]` create a poster using the `product-visual-studio-by-penqski` skill in 4:5 ratio

- **Generate a product ad visual with a specific ratio:**
  > `[upload product photo]` generate a product image using the `product-visual-studio-by-penqski` skill in 1:1 ratio

- **Generate both poster and image:**
  > `[upload product photo]` create both a poster and a product image using `product-visual-studio-by-penqski` in 9:16 ratio

The skill will present **3 tailored commercial ad concepts** for your product—reply `1`, `2`, or `3` to generate (or include `auto` upfront to generate immediately).

---

## Repository Structure

```text
.
├── README.md
└── product-visual-studio-by-penqski/
    ├── SKILL.md
    └── references/
        └── thematic-presets.md
```
