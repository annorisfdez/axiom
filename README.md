<div align="center">
  <a href="https://annorisfdez.github.io/axiom/">
    <img src="./axiom/logo.svg" alt="AXIOM® Logo" width="220" />
  </a>

  <h1>AXIOM® — 106 Battle-Tested AI Agent Skills</h1>

  <p>
    <strong>An interactive Next.js 15 catalog and structured engineering skill library featuring 106 composable <code>SKILL.md</code> workflows (68 Engineering · 28 Productivity · 10 Dependencies) built for Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, and Cursor.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/axiom/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Faxiom-5B2EFF?style=for-the-badge&labelColor=0E0D14" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/axiom">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Faxiom-D9FF66?style=for-the-badge&labelColor=0E0D14" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Total%20Skills-106-5B2EFF?style=for-the-badge&labelColor=0E0D14" alt="106 Skills" />
    <img src="https://img.shields.io/badge/Engineering-68-0F6E56?style=for-the-badge&labelColor=0E0D14" alt="68 Engineering" />
    <img src="https://img.shields.io/badge/Productivity-28-FF5E4D?style=for-the-badge&labelColor=0E0D14" alt="28 Productivity" />
    <img src="https://img.shields.io/badge/Dependencies-10-D9FF66?style=for-the-badge&labelColor=0E0D14" alt="10 Dependencies" />
    <img src="https://img.shields.io/badge/Next.js-15-0E0D14?style=for-the-badge&logo=nextdotjs&logoColor=F7F5F0" alt="Next.js 15" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/axiom/">
    <img src="./axiom/axiom-preview.gif" alt="AXIOM® interactive 106-skill explorer preview" width="100%" />
  </a>
  <br />
  <sub><em>Live interactive explorer — <a href="https://annorisfdez.github.io/axiom/">browse all 106 skills online</a>.</em></sub>
</div>

---

## What It Does

**AXIOM®** pairs a structured library of **106 AI agent engineering skills** with an interactive **Next.js 15** explorer deployed on GitHub Pages. Each skill is categorized as **User-Invoked** or **Model-Invoked** across three pillars—**68 Engineering**, **28 Productivity**, and **10 Dependencies**—covering specs, ticket graphs, TDD loops, root-cause debugging, OWASP audits, database migrations, ADRs, supply-chain checks, and release workflows for **Claude Code, Codex, Gemini CLI, GitHub Copilot, and Cursor**.

---

## What Problem It Solves

Unstructured "vibe coding" causes AI agents to misunderstand requirements, invent inconsistent terminology, skip verification steps, and create brittle architecture. **AXIOM®** solves this through **4 core engineering pillars**: alignment before code (`/grill-with-docs`), ubiquitous domain language (`GLOSSARY.md`), tight red-green-refactor verification loops (`/tdd` + `/diagnosing-bugs`), and anti-entropy review discipline (`/codebase-design` + `/code-review`).

---

## Who It's For

- **Software engineers and tech leads** standardizing repeatable workflows across AI coding agents instead of re-prompting from scratch.
- **Engineering teams** adopting **Claude Code**, **OpenAI Codex**, **Gemini CLI**, **Copilot**, or **Cursor** with shared domain specs and review checklists.
- **Solo founders and builders** looking to move quickly while preserving test coverage, security boundaries, and clean module architecture.

---

## Key Features

- **106 Searchable & Copy-Ready Skills:** Organized into **68 Engineering**, **28 Productivity**, and **10 Dependencies** skills with clear `USER-INVOKED` and `MODEL-INVOKED` mode badges.
- **Multi-Agent 1-Click Install Switcher:** Interactive CLI install panel tailored for **Claude Code**, **Codex**, **Gemini CLI**, **GitHub Copilot**, and `npx skills`.
- **Smart Skill Router (`/ask-axiom`):** Helps engineers pick the exact workflow command for requirements grilling, debugging, profiling, refactoring, or dependency triage.
- **4 Engineering Pillar Framework:** Emphasizes Alignment Before Code, Ubiquitous Domain Language (`GLOSSARY.md`), Verification Loops, and Anti-Entropy Architecture.
- **Kinetic Explorer UI:** Built with **Next.js 15**, smooth scrolling, crisp dark visual hierarchy, and instant category filtering with one-click command copy and detail views.
- **Documented Plugin Architecture:** Full breakdown of the User-Invoked vs. Model-Invoked execution model and `lib/skillsData.js` schema in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Explorer Framework** | Next.js 15 (static export to GitHub Pages) |
| **Skill Format** | Composable `SKILL.md` specs (`USER-INVOKED` & `MODEL-INVOKED`) |
| **Supported Agents** | Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, Cursor, Windsurf |
| **Catalog Schema** | Typed `lib/skillsData.js` registry (`68` Eng · `28` Prod · `10` Deps) |
| **Visual Assets** | Bespoke SVG brand mark, dark editorial banners & pillar visuals |
| **Hosting** | GitHub Pages (static deployment via `gh-pages`) |

---

## Live Demo

Explore all 106 skills interactively here: **[https://annorisfdez.github.io/axiom/](https://annorisfdez.github.io/axiom/)**

**What to try:**
1. Open the **1-Click Install panel** and toggle between **Claude Code**, **Codex**, **Gemini CLI**, **Copilot**, and **`npx skills`** to copy the install command.
2. Browse the **4 Engineering Pillars** to see how alignment, domain glossaries, TDD, and architecture reviews fit together.
3. Scroll into the **106 Skills Explorer** to filter cards by category, inspect `USER-INVOKED` vs. `MODEL-INVOKED` badges, and click **Copy** or **Details** on any skill.

---

## How to Install & Run Locally

### Option 1 — Run the deployed interactive explorer locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/axiom.git
cd axiom
npx serve .
```

### Option 2 — Run the Next.js 15 development environment (when working with full source)

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser to browse and iterate on the explorer. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for plugin manifest and skill catalog documentation.

---

## Key Screenshots

### Live Explorer Walkthrough

| Desktop Hero (`1440×900`) | 1-Click Install Switcher & Pillars |
| :---: | :---: |
| <img src="./screenshots/01-hero.png" alt="AXIOM Desktop Hero" width="420" /> | <img src="./screenshots/02-mid-top.png" alt="AXIOM Install Switcher and Engineering Pillars" width="420" /> |

| 106 Skills Explorer Grid | Footer Overview |
| :---: | :---: |
| <img src="./screenshots/03-mid-bottom.png" alt="AXIOM 106 Skills Explorer Grid" width="420" /> | <img src="./screenshots/04-footer.png" alt="AXIOM Footer" width="420" /> |

<div align="center">
  <p><strong>Mobile View (<code>390×844</code>)</strong></p>
  <img src="./screenshots/05-mobile.png" alt="AXIOM Mobile Hero" width="280" />
</div>

### Brand & Architectural Visuals

| Dark Showcase Banner (`banner-dark.png`) | Engineering Pillars (`pillar-visual.png`) |
| :---: | :---: |
| <img src="./axiom/banner-dark.png" alt="AXIOM Dark Banner" width="420" /> | <img src="./axiom/pillar-visual.png" alt="AXIOM Engineering Pillars Visual" width="420" /> |

| Hero Artwork (`hero-axiom.png`) | System Architecture (`architecture-visual.png`) |
| :---: | :---: |
| <img src="./axiom/hero-axiom.png" alt="AXIOM Hero Artwork" width="420" /> | <img src="./axiom/architecture-visual.png" alt="AXIOM Architecture Visual" width="420" /> |

---

## What I Learned Building It

- **Categorizing agent invocation modes:** Separating `USER-INVOKED` slash commands from `MODEL-INVOKED` background primitives keeps developer control explicit and predictable.
- **Designing scannable catalog UX:** With 106 entries, tight descriptions, color-coded pillar chips, and instant copy buttons matter far more than long prose blocks.
- **Cross-agent portability:** Authoring skills around plain Markdown specifications lets the same workflow transfer cleanly between Claude Code, Codex, Gemini CLI, Copilot, and Cursor.
- **Clean static publishing:** Exporting the Next.js 15 explorer cleanly for GitHub Pages keeps discovery fast and zero-friction.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages with the full 106-skill interactive catalog, technical architecture guide in [`ARCHITECTURE.md`](./ARCHITECTURE.md), and visual assets under `./axiom/`.

**Planned improvements:**
- **Side-by-side workflow chains** showing recommended sequences (e.g., `/grill-with-docs → /to-spec → /to-tickets → /implement-spec`).
- **Tag-based multi-filter search** across language ecosystems, security, performance, and testing.
- **Exportable custom skill bundles** so teams can pick a starter subset of commands for their repository.
- **Versioned changelogs per skill** highlighting prompt and guardrail refinements over time.
