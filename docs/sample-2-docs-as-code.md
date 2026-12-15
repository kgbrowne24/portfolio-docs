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

Writing samples demonstrating technical documentation, content strategy, troubleshooting, and training.

**View the portfolio:** https://kgbrowne24.github.io/portfolio-docs/

My professional work is confidential, so these samples use public or fictional subjects.

## Samples

1. Help center guide: Building a dashboard in Tableau Public
2. Docs-as-code site: Building and publishing this portfolio
3. Troubleshooting knowledge base: Home Wi-Fi
4. Training module: Git basics for documentation writers
   - [Hands-on practice repository](https://github.com/kgbrowne24/git-practice)
5. Content audit and information architecture case study
6. API integration guide: Fictional data platform

## Built with

Markdown/MDX, Docusaurus, Git, GitHub, and GitHub Pages.

## How I work

- Author and maintain content in Markdown/MDX.
- Organize documentation using Docusaurus navigation and configuration.
- Preview and validate changes locally before publishing.
- Track changes using Git and GitHub.
- Publish documentation through GitHub Pages.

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

A task-based help center guide that takes new Tableau Public users from connecting to a data source to building and publishing an interactive dashboard.
```

## Example pull request description

**Title:** Add screenshots and alt text to Sample 1

**What changed:** Added a screenshot to each step of the Tableau Public guide, with descriptive alt text for each image.

**Why:** Screenshots show readers what to expect at each step, and alt text makes the guide accessible to screen reader users.

**How to review:** Run `npm start`, open Sample 1, and confirm each screenshot appears under its step and its alt text describes what it shows.

:::tip
**For hands-on practice with Git and the pull request workflow**, see [Sample 4: Git Basics](./sample-4-git-basics).
:::