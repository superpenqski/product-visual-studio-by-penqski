# product-visual-studio-by-penqski

Zero-prompt **Commercial Ads & Digital Imaging (DI)** skill for generating studio-grade product visuals and text-free campaign posters.

Simply upload a product photo—the skill automatically analyzes the product, dynamically curates **3 to 5 tailored commercial advertising concepts** drawn from a 12-style Commercial Ad & DI library matched to your product's exact category and story, and generates a polished commercial key visual as soon as you pick a number.

## Key Features

- **Commercial Ad Campaign Grade** — Every output is art-directed to look like a real commercial ad campaign (Digital Imaging, kinetic freeze-motion, sculptural architectural sets, caustic light refraction, surreal scale, dramatic studio lighting)—never a plain catalog cutout or casual tabletop snapshot.
- **Context-Adaptive Concepts (12+ Ad Archetypes)** — Never locked to the same 3 repetitive templates; dynamically selects and blends concepts matched specifically to your product's category, material, and audience.
- **100% Product & Logo Fidelity** — Preserves the exact physical silhouette, proportions, materials, colors, and original printed logo/label on the product without distortion.
- **Zero Added Text** — Pure, text-free commercial visuals with no added headlines, taglines, badges, or watermarks.
- **Balanced Breathing Room** — Disciplined negative space and framing so the composition feels airy, balanced, and ready for campaign use.

---

## Installation

### Option 1: Quick Install via CLI (Antigravity, Gemini CLI, Claude Code, Cursor, Codex)

Install directly from GitHub with a single command:

```bash
npx skills add superpenqski/product-visual-studio-by-penqski -g -y
```

### Option 2: Gemini Upload Skill (Web / App)

`SKILL.md` is placed directly in the **root (first level)** of this repository for instant compatibility with Gemini's **Upload skill** feature:

1. Download this repository as a ZIP (or clone it).
2. In Gemini → **Upload skill**, select the repository folder (containing `SKILL.md` at the first level and `references/`).

---

## Usage

Attach a product photo—no detailed prompt required:

- **Generate a campaign poster (default 4:5 ratio):**
  > `[upload product photo]` create a poster using `product-visual-studio-by-penqski` in 4:5 ratio

- **Generate a product ad visual with a specific ratio:**
  > `[upload product photo]` generate a product image using `product-visual-studio-by-penqski` in 1:1 ratio

- **Generate both poster and image:**
  > `[upload product photo]` create both a poster and a product image using `product-visual-studio-by-penqski` in 9:16 ratio

The skill will present **3 to 5 tailored commercial ad concepts** for your product—reply with a number to generate (or include `auto` upfront to generate immediately).

---

## Repository Structure

```text
.
├── README.md
├── SKILL.md
└── references/
    └── commercial-ad-styles.md
```
