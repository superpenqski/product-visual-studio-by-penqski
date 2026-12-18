# product-visual-studio-by-penqski

Zero-prompt **Commercial Ads & Digital Imaging (DI)** skill for generating studio-grade product visuals and text-free campaign posters.

Simply upload a product photo—the skill automatically analyzes the product, proposes **3 commercial advertising concepts** (*Hero Commercial DI*, *Luxury Editorial Ad*, or *Surreal Concept Ad*), and generates a polished commercial key visual as soon as you reply `1`, `2`, or `3`.

## Key Features

- **Commercial Ad Campaign Grade** — Every output is art-directed to look like a real commercial ad campaign (Digital Imaging, bespoke sculptural sets, dramatic studio lighting, and cinematic color grading)—never a plain catalog cutout or casual tabletop snapshot.
- **100% Product & Logo Fidelity** — Preserves the exact physical silhouette, proportions, materials, colors, and original printed logo/label on the product without distortion.
- **Zero Added Text** — Pure, text-free commercial visuals with no added headlines, taglines, badges, or watermarks.
- **Balanced Breathing Room** — Disciplined negative space and framing so the composition feels airy, balanced, and ready for campaign use.

---

## Installation

### Quick Install (1-Line CLI — Antigravity, Gemini CLI, Claude Code, Cursor, Codex)

Install directly from GitHub with a single command:

```bash
npx skills add superpenqski/product-visual-studio-by-penqski -g -y
```

### Gemini Web / App (One-Time Gem Setup)

If you use [Gemini](https://gemini.google.com) in the browser (where CLI commands cannot run):

1. Open **Gem manager** → **New Gem** → name it `Product Visual Studio`.
2. Paste [`SKILL.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/product-visual-studio-by-penqski/SKILL.md) into **Instructions**.
3. *(Optional)* Upload [`thematic-presets.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/product-visual-studio-by-penqski/references/thematic-presets.md) to **Knowledge / Files** and click **Save**.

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
