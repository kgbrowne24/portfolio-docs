---
title: "Sample 2: Docs-as-Code Site"
sidebar_position: 2
description: "How this portfolio is built with Markdown, Git, and Docusaurus on GitHub Pages."
---
## About This Sample

A working documentation site demonstrating a docs-as-code approach to authoring, organizing, versioning, and publishing technical content.

**Audience:** Hiring managers and documentation teams.

**Skills demonstrated:** Docs-as-code, documentation management, version control, and static site publishing.

**Tools:** Markdown/MDX, Docusaurus, Git, GitHub, and GitHub Pages.

[View the GitHub repository](https://github.com/kgbrowne24/portfolio-docs).

**Source:** [github.com/kgbrowne24/portfolio-docs](https://github.com/kgbrowne24/portfolio-docs)


## Repository layout

```
portfolio-docs/
├── docs/
│   ├── assets/
│   │   ├── Kelly-Browne-Resume-dec.pdf
│   │   ├── Kelly-Browne-Resume-rev.pdf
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
│   ├── data-ingestion-workflow.png
│   ├── step-1-connect-to-the-data.png
│   ├── step-2-Build-a-chart-of-sales-over-time.png
│   ├── step-3-Build-a-chart-of-sales-by-region.png
│   ├── step-4-Build-the-dashboard.png
│   └── step-5-Save-and-publish.png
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
- I publish the site with `GIT_USER=kgbrowne24 `npm run deploy`.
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

## Sample page with front matter (excerpt)

```markdown
---
title: "Sample 1: Build Your First Dashboard in Tableau Public"
sidebar_position: 1
description: A help center guide for new Tableau Public users, from a CSV file to a published dashboard, with no software to install.
---
import stepOne from '@site/static/img/step-1-connect-to-the-data.png';
import stepTwo from '@site/static/img/step-2-Build-a-chart-of-sales-over-time.png';
import stepThree from '@site/static/img/step-3-Build-a-chart-of-sales-by-region.png';
import stepFour from '@site/static/img/step-4-Build-the-dashboard.png';
import stepFive from '@site/static/img/step-5-Save-and-publish.png';

## About This Sample

**Objective:** Show how I write task-based help content that takes a new user from a data file to a finished dashboard in a business intelligence tool.

**Audience:** New Tableau Public users with no prior experience

**Goal:** Build and publish a two-chart dashboard in about 20 minutes

**Tools:** Tableau Public web authoring (free, runs in a browser) and a small sample CSV file

**Tested with:** Tableau Public web authoring, November 2026.
```

## Example pull request description

**Title:** Add screenshots and alt text to Sample 1

**What changed:** Added a screenshot to each step of the Tableau Public guide, with descriptive alt text for each image.

**Why:** Screenshots show readers what to expect at each step, and alt text makes the guide accessible to screen reader users.

**How to review:** Run `npm start`, open Sample 1, and confirm each screenshot appears under its step and its alt text describes what it shows.