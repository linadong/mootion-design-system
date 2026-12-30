# Mootion 3.0 — Design System & Agentic Pattern Kit

A **human- and AI-agent-readable** reference design system for **Mootion 3.0**, extracted from production Figma variables and extended with Agentic UI patterns used in multi-agent video creation (**AutoFlow**).

- **Live Portfolio Showcase**: [linadong.design](https://linadong.design)
- **Author**: Lina Dong (Product Design Lead, Mootion · 2022–2025)
- **Core Stack**: `Poppins` (400 / 500 / 600), `#3021D9` Brand Purple, `#F7F7F7` Neutral Canvas, `999px` Full-Pill Actions, Muted Editorial Semantic States (`#1F6B4B` / `#8F5B14` / `#A63A32`).

---

## Visual Overview

### 01 · Foundations (Colors, Poppins Typography Scale, Spacers, Radii & Elevation)
![Mootion 3.0 Design System — Foundations](./assets/ds-01-foundations.png)

### 02 · Agentic Pattern Library (Multi-Agent Interaction Specimens)
![Mootion 3.0 Design System — Agentic Pattern Library](./assets/ds-02-agentic-pattern-library.png)

---

## Repository Structure

```text
mootion-design-system/
├── DESIGN.md                  # Human & AI Coding Agent readable specification
├── tokens/
│   ├── tokens.css             # Framework-agnostic CSS Custom Properties
│   ├── tokens.json            # W3C-style JSON design tokens
│   └── tailwind.config.js     # Tailwind CSS semantic theme configuration
├── assets/
│   ├── ds-01-foundations.png
│   └── ds-02-agentic-pattern-library.png
└── LICENSE
```

---

## Using This Design System

### For Frontend Developers
1. **CSS Variables**: Import [`tokens/tokens.css`](./tokens/tokens.css) in your root stylesheet and reference variables such as `var(--mootion-bg-brand)` or `var(--mootion-shadow-3)`.
2. **Tailwind CSS**: Extend your theme with [`tokens/tailwind.config.js`](./tokens/tailwind.config.js).
3. **Typography**: Load **Poppins** with weights `400`, `500`, and `600` only (no `700 Bold`), and apply `font-variant-numeric: tabular-nums` to all credit balances, timers, and scene durations.

### For AI Coding Agents (Cursor / Antigravity / Claude Code / Codex)
Point your agent to [`DESIGN.md`](./DESIGN.md) as the single source of truth before generating or iterating on UI:
- Enforces exact Figma color variables, `Poppins` 400/500/600 weight discipline, and `999px` full-pill buttons.
- Encodes **Agentic UI safety & recovery rules**: Safe-Default countdowns (never auto-charge high-credit actions), non-destructive inline parameter overrides, and 0-credit per-scene failure retries.

---

## License

MIT © 2026 Lina Dong. Reference design tokens and concept patterns published for portfolio and educational use.
