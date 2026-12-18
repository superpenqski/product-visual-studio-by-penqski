# product-visual-studio-by-penqski

Zero-prompt **Commercial Ads & Digital Imaging (DI)** skill for **brands, SMB/UMKM sellers, e-commerce catalogs, and affiliate creators**.

Compatible with **Gemini**, **ChatGPT**, **Claude**, **Antigravity**, **Cursor**, **Codex**, **Gemini CLI**, and any Agent Skills-compatible AI platform.

Simply upload any product photo—even a **raw smartphone snapshot**—and the skill automatically cleans up the staging, dynamically curates **3 to 5 visually distinct commercial ad concepts** (across bright sunlit architecture, bold color-block pop sets, kinetic ingredient/liquid motion, sculptural editorials, and surreal DI worlds), re-poses the product dynamically in 3D space, and generates a polished, text-free commercial key visual as soon as you pick a number.

## Key Features

- **Commercial Ad & Scroll-Stopping Grade** — Turns everyday SMB/UMKM, affiliate, and flagship products into agency-grade commercial ads—never plain cutouts or messy tabletop snapshots.
- **Raw Smartphone Photo Rescue** — Cleanly isolates products from casual phone photos and re-lights them naturally into bespoke commercial environments.
- **Rich Visual World Diversity (12+ Ad Archetypes)** — Never stuck on generic dark studio voids; every product gets 3 to 5 genuinely different worlds, lighting moods, and color palettes tailored to its category and buyer psychology.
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

### Option 3: ChatGPT (Custom GPT / Projects) & Other AI Platforms

1. Create a new **Custom GPT** or **Project** in ChatGPT (or any AI platform with custom instructions).
2. Paste the contents of [`SKILL.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/SKILL.md) into **Instructions**.
3. *(Optional, recommended)* Upload [`references/commercial-ad-styles.md`](https://raw.githubusercontent.com/superpenqski/product-visual-studio-by-penqski/main/references/commercial-ad-styles.md) into **Knowledge / Files** and enable image generation.

---

## Usage

Attach any product photo—no detailed prompt required:

- **Marketplace hero image (auto `1:1`):**
  > `[upload product photo]` create a marketplace product visual using `product-visual-studio-by-penqski`

- **TikTok / Reels / Affiliate vertical visual (auto `9:16` with UI-safe space):**
  > `[upload product photo]` create an affiliate visual for TikTok using `product-visual-studio-by-penqski`

- **Campaign poster (default `4:5`):**
  > `[upload product photo]` create a poster using `product-visual-studio-by-penqski` in 4:5 ratio

The skill will present **3 to 5 visually distinct commercial ad concepts** for your product—reply with a number to generate (or include `auto` upfront to generate immediately).

---

## Repository Structure

```text
.
├── README.md
├── SKILL.md
└── references/
    └── commercial-ad-styles.md
```
