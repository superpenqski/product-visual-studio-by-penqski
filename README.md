# product-visual-studio-by-penqski

Zero-prompt **Commercial Ads & Digital Imaging (DI)** skill for generating studio-grade product visuals and text-free campaign posters.

Compatible with **Gemini**, **ChatGPT**, **Claude**, **Antigravity**, **Cursor**, **Codex**, **Gemini CLI**, and any Agent Skills-compatible AI platform.

Simply upload a product photo—the skill automatically analyzes the product, dynamically curates **3 to 5 tailored commercial advertising concepts** drawn from a 12-style Commercial Ad & DI library matched to your product's exact category and story, and generates a polished commercial key visual as soon as you pick a number.

## Key Features

- **Commercial Ad Campaign Grade** — Every output is art-directed to look like a real commercial ad campaign (Digital Imaging, kinetic freeze-motion, sculptural architectural sets, caustic light refraction, surreal scale, dramatic studio lighting)—never a plain catalog cutout or casual tabletop snapshot.
- **Context-Adaptive Concepts (12+ Ad Archetypes)** — Never locked to the same 3 repetitive templates; dynamically selects and blends concepts matched specifically to your product's category, material, and audience.
- **100% Product & Logo Fidelity** — Preserves the exact physical silhouette, proportions, materials, colors, and original printed logo/label on the product without distortion.
- **Zero Added Text** — Pure, text-free commercial visuals with no added headlines, taglines, badges, or watermarks.
- **Balanced Breathing Room** — Disciplined negative space and framing so the composition feels airy, balanced, and ready for campaign use.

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

### Option 3: ChatGPT (Custom GPT / Projects) & Other AI Platforms

1. Create a new **Custom GPT** or **Project** in ChatGPT (or any AI platform with custom instructions).
2. Paste the contents of [`SKILL.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/SKILL.md) into **Instructions**.
3. *(Optional, recommended)* Upload [`references/commercial-ad-styles.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/references/commercial-ad-styles.md) into **Knowledge / Files** and enable image generation.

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
