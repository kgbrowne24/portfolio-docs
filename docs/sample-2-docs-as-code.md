---
title: "Sample 2: Docs-as-Code Site"
sidebar_position: 2
description: How this portfolio is built with Markdown, Git, pull requests, and Docusaurus on GitHub Pages.
---

## About This Sample

**Objective:** Demonstrate how a docs-as-code workflow supports collaborative documentation development, version control, and consistent publishing.

**Audience:** Hiring managers and engineers reviewing my workflow. <br />

**What it shows:** Markdown authoring, Git branches and pull requests, and a static site built with Docusaurus.

**Approach:** Built this portfolio site with Markdown, Git, GitHub, and Docusaurus, and documented how it's set up. Each page is a Markdown file in a Git repository. I preview changes locally and publish them to GitHub Pages.

**Key documentation decisions:**
- Used Markdown to keep documentation portable, readable, and easy to maintain.
- Organized documentation within a Docusaurus site to demonstrate structured navigation and publishing.
- Showed how Git branches and pull requests can support collaborative review.
- Applied consistent formatting and content organization to improve maintainability.
- Used GitHub to make the documentation source accessible alongside the published site.

**Skills demonstrated:** Docs-as-code, Markdown/MDX, Git, GitHub, Docusaurus, documentation maintenance, and technical collaboration.

**Source:** [github.com/kgbrowne24/portfolio-docs](https://github.com/kgbrowne24/portfolio-docs)


## Repository layout

```
portfolio-docs/
├── docs/
│   ├── assets/
│   │   └── coffee-sales.csv
│   ├── intro.md
│   ├── sample-1-tableau-public-dashboard.md
│   ├── sample-2-docs-as-code.md
│   ├── sample-3-wifi-troubleshooting.md
│   ├── sample-4-git-basics-training.md
│   ├── sample-5-content-audit-information-architecture-case-study.md
│   └── sample-6-meridian-api-integration-guide.md
├── src/
│   └── css/
├── static/img/
│   	├── data-ingestion-workflow.png
│   	├── step-1-connect-to-the-data.png
│   	├── step-2-Build-a-chart-of-sales-over-time.png
│   	├── step-3-Build-a-chart-of-sales-by-region.png
│   	└── step-4-Build-the-dashboard.png
├── docusaurus.config.js
├── sidebars.js
├── README.md
└── package.json
```

## README.md

```markdown
# Kelly Browne | Documentation Portfolio

Writing samples for technical documentation, help center content, and training.

## View the site

https://kgbrowne24.github.io/portfolio-docs/

## Run it locally

1. Install a current LTS version of Node.js.
2. Clone this repository and run `npm install`.
3. Run `npm start`. The site opens at http://localhost:3000/portfolio-docs/.

## How I work

- Each sample is a Markdown file in `docs/`.
- I edit Markdown files locally, preview with npm start, and publish with Git.
- I publish the site with `GIT_USER=kgbrowne24 npm run deploy`.
```

## Site configuration (excerpt)

```js
// docusaurus.config.js (excerpt)
const config = {
  title: 'Kelly Browne | Documentation Portfolio',
  url: 'https://kgbrowne24.github.io',
  baseUrl: '/portfolio-docs/',
  organizationName: 'kgbrowne24',
  projectName: 'portfolio-docs',
  trailingSlash: false,
  onBrokenLinks: 'throw',

  presets: [
    [
      'classic',
      {
        docs: {
          sidebarPath: './sidebars.js',
          routeBasePath: '/',
        },
        blog: false,
      },
    ],
  ],
};

export default config;
```

## Sample page with front matter

```markdown
---
id: wifi-no-internet
title: Wi-Fi is connected but there is no internet
sidebar_position: 1
description: Steps to restore internet access when your device shows Wi-Fi connected.
---

Your device shows a Wi-Fi connection, but pages won't load.

:::tip
Check whether other devices have the same problem first. It tells you whether the issue is your device or your network.
:::
```
## Example pull request description

**Title:** Add Wi-Fi troubleshooting articles

**What changed:** Added three troubleshooting articles to `docs/` and linked them in the sidebar.

**Why:** Gives readers self-service steps for the most common home network problems.

**How to review:** Run `npm start`, open the Wi-Fi section, and follow each procedure. Confirm that every step is accurate and that no links are broken.