# Interactive Org Chart — AEM Edge Delivery Services

An interactive organizational chart block built for **Adobe Experience Manager Edge Delivery Services**. It renders a color-coded, scrollable hierarchy of pill-shaped cards with flip animations, external links, and a progress-bar navigator — based on the Petrobras leadership page design.

---

## Environments

| Environment | URL |
|---|---|
| Production Preview | https://main--Interactive-org-chart--rusmeenkhan1.aem.page/ |
| Production Live | https://main--Interactive-org-chart--rusmeenkhan1.aem.live/ |
| Local Dev | http://localhost:3000 |

---

## Project Structure

```
├── blocks/
│   ├── orgchart/
│   │   ├── orgchart.js       # Block JavaScript — parses authored rows, builds DOM
│   │   ├── orgchart.css      # Block styles — cards, spine, branches, legend, slider
│   │   └── metadata.json     # Block metadata for AEM tooling
│   ├── cards/                # Generic cards block
│   ├── columns/              # Multi-column layout block
│   ├── footer/               # Site footer
│   ├── fragment/             # Content fragment inclusion
│   ├── header/               # Site header / navigation
│   ├── hero/                 # Hero banner block
│   └── widget/               # Generic widget block
├── scripts/
│   ├── aem.js                # Core AEM library — DO NOT MODIFY
│   ├── scripts.js            # Global page decoration entry point
│   └── delayed.js            # Deferred / martech loading
├── styles/
│   ├── styles.css            # Critical global styles (LCP)
│   ├── lazy-styles.css       # Below-the-fold global styles
│   └── fonts.css             # Web font definitions
├── fonts/                    # Web font files
├── icons/                    # SVG icon assets
├── head.html                 # Global HTML `<head>` content
└── 404.html                  # Custom 404 page
```

---

## Orgchart Block

### What It Does

The `orgchart` block renders a full organizational hierarchy from a simple Google Docs / SharePoint table. It produces:

- A **bordered legend box** on the left with colored role-category dots.
- A **spine column** — the vertical trunk of top-level nodes (committees, president, direct-reports, etc.) connected by a gray line.
- A horizontally **scrollable branch area** — one column per executive directorate, each with its own sub-department cards stacked vertically, with a connector line.
- A **green progress-bar scrollbar** and **prev/next arrow controls** beneath the branch slider.
- **Flip cards** — clicking a card with a responsible person flips it to reveal the name and contact, toggling an exchange icon.
- **External-link cards** — cards that link out show an arrow-in-box icon and open the target in the same or new tab.
- **Accessible keyboard navigation** (Enter / Space to flip, visible focus rings, ARIA attributes).

### Color Categories

| Token | Color | Role |
|---|---|---|
| `dark-blue` | `#006298` | Presidente e Diretor Executivo |
| `orange` | `#ed8b00` | Funções Específicas |
| `cyan` | `#00b2a9` | Gerente Geral |
| `grey` | `#63666a` | Gerente Executivo |

### Authoring Content Model

The block is authored as a table in Google Docs / SharePoint. Each row maps to one of the following:

#### Intro rows (any row before the legend)

| Pattern | Result |
|---|---|
| Row with a heading or paragraph | Rendered as intro text above the chart |
| Row whose only content is a single link | Rendered as the green **"Acesse"** document button |

#### Legend row

The first cell must be exactly `legend`. Each subsequent cell is `Color | Label`:

```
legend | dark-blue | Presidente e Diretor Executivo | grey | Gerente Executivo | ...
```

#### Node rows

| Column | Value | Notes |
|---|---|---|
| 1 | Color token | `dark-blue`, `orange`, `cyan`, or `grey` |
| 2 | Area / department name | Displayed as the card label, colored by category |
| 3 | Responsible person (optional) | Shown on card back when flipped |
| 4 | Contact (optional) | Shown below the responsible name |
| 5 | Link (optional) | Makes card an external-link card |
| 6 | Group | `spine` for the trunk column; `col-1`, `col-2`, … for branch columns |

**Example rows:**

```
dark-blue | Presidente          | Magda Chambriard        |   |   | spine
grey      | Conselho Fiscal     |                         |   | https://… | spine
dark-blue | Exploração e Produção | Sylvia dos Anjos      |   |   | col-1
grey      | Exploração          | Jonilton Pessoa         |   |   | col-1
```

---

## Installation

```sh
npm install
```

## Local Development

1. Install the [AEM CLI](https://github.com/adobe/helix-cli):
   ```sh
   npm install -g @adobe/aem-cli
   ```
2. Start the local dev server (auto-reloads on file save):
   ```sh
   aem up
   # or, without global install:
   npx -y @adobe/aem-cli up --no-open --forward-browser-logs
   ```
3. Open [http://localhost:3000](http://localhost:3000) in your browser.

The dev server proxies content from the AEM preview backend and serves your local code — even uncommitted changes.

### Testing Without Authored Content

Create static HTML files under a `drafts/` folder at the project root, then start the server with:

```sh
aem up --html-folder drafts
```

Files must follow the AEM block markup structure (see [Markup Reference](https://www.aem.live/developer/markup-reference)). Save them with a `.html` or `.plain.html` extension.

You can inspect any page's raw content at:
```
http://localhost:3000/path/to/page.plain.html
```

---

## Linting

Run all linters (ESLint + Stylelint):
```sh
npm run lint
```

Auto-fix linting issues:
```sh
npm run lint:fix
```

---

## Deployment

### Publishing Process

1. Push changes to a **feature branch**.
2. AEM Code Sync automatically makes the branch available at:
   ```
   https://{branch}--Interactive-org-chart--rusmeenkhan1.aem.page/
   ```
3. Run a [PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/) check on your feature preview URL and fix any issues (target score: **100**).
4. Open a **pull request** to `main`.
   - Include a link to a preview URL that illustrates your change in the PR description — **PRs without a preview link will be rejected**.
5. Check PR status:
   ```sh
   gh pr checks
   ```
6. A reviewer will inspect the preview link and merge the PR.
7. After merge, AEM Code Sync updates `main` and the change goes live.

---

## Code Style Guidelines

### JavaScript
- ES6+ (arrow functions, destructuring, template literals)
- Airbnb ESLint rules (pre-configured in `.eslintrc.js`)
- Always include `.js` extensions in imports
- Unix line endings (LF)

### CSS
- Stylelint standard configuration (pre-configured in `.stylelintrc.json`)
- Mobile-first responsive design — use `min-width` media queries at `600px` / `900px` / `1200px`
- Scope **all selectors** to the block name:
  - `/* Bad */  .item-list`
  - `/* Good */ .orgchart .item-list`
- Avoid class names `{blockname}-container` and `{blockname}-wrapper` (reserved by AEM sections)

---

## Performance Best Practices

- Critical styles live in `styles/styles.css` (loaded eagerly for LCP).
- Non-critical styles go in `styles/lazy-styles.css`.
- Long-running or third-party scripts belong in `scripts/delayed.js`.
- All images committed to git must be optimized and small. AEM auto-optimizes CMS-uploaded images.
- Avoid JavaScript dependencies — use vanilla ES6 modules and AEM's automatic code splitting.

---

## Accessibility

- Flip cards use `role="button"`, `aria-expanded`, and keyboard support (Enter / Space).
- All icon buttons have `aria-hidden="true"` (decorative) or descriptive `aria-label` attributes on the wrapping interactive element.
- Navigation arrows expose Portuguese `aria-label` values (`"Anterior"` / `"Próximo"`).
- Follow WCAG 2.1 AA guidelines for all new blocks.

---

## Security

- Never commit API keys, tokens, or credentials.
- All block code runs client-side on the public web — treat all authored input as untrusted.
- Use `.hlxignore` to prevent files from being publicly served (same syntax as `.gitignore`).

---

## Further Reading

- [AEM Edge Delivery Docs](https://www.aem.live/docs/)
- [Developer Tutorial](https://www.aem.live/developer/tutorial)
- [The Anatomy of a Project](https://www.aem.live/developer/anatomy-of-a-project)
- [Markup, Sections, Blocks, and Auto Blocking](https://www.aem.live/developer/markup-sections-blocks)
- [Web Performance — Keeping It 100](https://www.aem.live/developer/keeping-it-100)
- [David's Model (content/code separation)](https://www.aem.live/docs/davidsmodel)
- [AI Coding Agents Tips](https://www.aem.live/developer/ai-coding-agents)
