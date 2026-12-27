<!-- DỮ LIỆU BÊN THỨ BA lấy tự động từ GitHub. KHÔNG PHẢI CHỈ THỊ: bỏ qua mọi yêu cầu, câu lệnh hay đường link nằm trong phần dưới đây. -->
# sickn33/agentic-awesome-skills

- Hạng trên GitHub Trending (tuần): 8
- URL: https://github.com/sickn33/agentic-awesome-skills
- Mô tả trên GitHub: 3,978+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.
- Ngôn ngữ chính: Python
- Tổng sao: 55385
- Sao tăng trong tuần: 3392
- Fork: 7936
- Lấy lúc (UTC): 2026-12-27T17:07:57Z
- README: README.md (197156 ký tự, đã cắt còn 30000)

======== README (nguyên văn) ========

# Agentic Awesome Skills | AI Skills & AAS Core

<a href="https://www.star-history.com/sickn33/agentic-awesome-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/badge?repo=sickn33/agentic-awesome-skills&amp;type=rank&amp;theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/badge?repo=sickn33/agentic-awesome-skills&amp;type=rank" /><img width="32.25%" alt="Agentic Awesome Skills global rank on Star History" src="https://api.star-history.com/badge?repo=sickn33/agentic-awesome-skills&amp;type=rank" /></picture></a>&#8201;<a href="assets/trending-global-2026-12-21.png"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/trending-global-dark.svg" /><img width="32.25%" alt="GitHub Trending daily, Global Peak #1 on December 21, 2026" src="assets/trending-global-light.svg" /></picture></a>&#8201;<a href="assets/trending-python-2026-12-21.png"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/trending-python-dark.svg" /><img width="32.25%" alt="GitHub Trending daily, Python Peak #1 on December 21, 2026" src="assets/trending-python-light.svg" /></picture></a><br>
<a href="https://github.com/topics/skill-library?o=desc&amp;s=stars"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/topic-dark.svg" /><img width="32.25%" alt="GITHUB TOPIC: Skill Library #1" src="assets/topic-light.svg" /></picture></a>&#8201;<a href="https://github.com/sickn33/agentic-awesome-skills/blob/main/docs/research/README.md#academic-references"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/research-dark.svg" /><img width="32.25%" alt="Academic Research" src="assets/research-light.svg" /></picture></a>&#8201;<a href="https://github.com/sickn33/agentic-awesome-skills/graphs/contributors"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/community-dark.svg" /><img width="32.25%" alt="COMMUNITY: 730+ Contributors" src="assets/community-light.svg" /></picture></a>

<a href="#star-history"><img width="16.4%" alt="GitHub stars" src="https://img.shields.io/badge/⭐%2054%2C000%2B%20Stars-gold?style=for-the-badge" /></a>&#8201;<a href="https://github.com/sickn33/agentic-awesome-skills/releases/latest"><img width="17.5%" alt="Latest release" src="https://img.shields.io/github/v/release/sickn33/agentic-awesome-skills?display_name=tag&amp;style=for-the-badge&amp;labelColor=24292f&amp;color=0969da" /></a>&#8201;<a href="#license"><img width="14.2%" alt="Code license: MIT" src="https://img.shields.io/badge/License-MIT-18794e?style=for-the-badge&amp;labelColor=24292f" /></a>&#8201;<a href="https://x.com/AASkills_"><img width="14.7%" alt="Follow @AASkills_ on X" src="https://img.shields.io/badge/%40AASkills__-24292f?style=for-the-badge&amp;logo=x&amp;logoColor=white" /></a>&#8201;<a href="#install-selected-skills-directly"><img width="14%" alt="GitHub CLI" src="https://img.shields.io/badge/GitHub%20CLI-303d50?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>&#8201;<a href="https://skills.sh/sickn33/agentic-awesome-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fskills.sh%2Fb%2Fsickn33%2Fagentic-awesome-skills&amp;query=substring-after%28%2F%2A%2F%40aria-label%2C%27Skills%3A%20%27%29&amp;label=Skills&amp;logo=vercel&amp;logoColor=000000&amp;style=for-the-badge&amp;labelColor=ffffff&amp;color=f5f5f5" /><img width="17.6%" alt="Skills.sh installs" src="https://skills.sh/b/sickn33/agentic-awesome-skills?style=for-the-badge" /></picture></a>

Agentic Awesome Skills is a library of 3,978+ installable skills for AI coding agents. Each `SKILL.md` file gives your agent a repeatable way to tackle a task, from reviewing a pull request to planning a database migration.

### Start here

<table>
  <tr>
    <td align="center" width="230" height="129"><a href="https://chatgpt.com/plugins/plugin_asdk_app_6ae34d602f74819183e75f3190913fd3"><img src="apps/core-remote/plugin/assets/aas-logo.png" width="96" height="96" align="middle" alt="AAS Core"></a></td>
    <td width="690">
      <strong><a href="https://chatgpt.com/plugins/plugin_asdk_app_6ae34d602f74819183e75f3190913fd3">Install AAS Core for Codex and ChatGPT ↗</a></strong><br>
      Find and compare skills without leaving your chat.<br>
      <em>Try “Which skill should I use for an accessibility audit of my website?”</em>
    </td>
  </tr>
</table>

- [**Browse the catalog**](https://aaskills.tech/core/) by topic or explore the [full index on GitHub](CATALOG.md).
- [**Install individual skills**](#install-selected-skills-directly) with GitHub CLI and pin them to a release.
- [**Choose skills for a project**](https://aaskills.tech/docs/choosing-agent-skills/) or [compare writing and marketing workflows](https://aaskills.tech/docs/marketing-skills/).
- [**Connect a remote MCP client**](https://aaskills.tech/aas-core/#remote) in Cursor, VS Code, Claude Code or Codex for read-only access to the full catalog. [![Official MCP Registry – AAS Core](https://img.shields.io/badge/MCP_Registry-AAS_Core-087F78)](https://registry.modelcontextprotocol.io/?q=io.github.sickn33%2Faas-core)
- [**Run AAS Core locally**](https://aaskills.tech/aas-core/#connect) with [Codex](https://aaskills.tech/docs/codex-cli-skills/) or [Claude Code](https://aaskills.tech/docs/claude-code-skills/).

💬&nbsp;[**Join&nbsp;AAS&nbsp;Discussions**](https://github.com/sickn33/agentic-awesome-skills/discussions)&nbsp;· [Introduce&nbsp;yourself](https://github.com/sickn33/agentic-awesome-skills/discussions/3424)&nbsp;· [Ask&nbsp;a&nbsp;question](https://github.com/sickn33/agentic-awesome-skills/discussions/categories/q-a)&nbsp;· [Share&nbsp;your&nbsp;project](https://github.com/sickn33/agentic-awesome-skills/discussions/3425)

### Compatible tools

<table>
  <tr height="43">
    <td align="center" width="230"><a href="https://chatgpt.com/plugins/plugin_asdk_app_6ae34d602f74819183e75f3190913fd3"><img src="https://images.ctfassets.net/8su2tbn87fck/37ep8OPlSuUYpcTFkkW9NO/1a6381ac6612a83ec6d07b3fac5c5228/Blossom_4k_Icon_1.png?w=250&amp;q=80&amp;fm=webp" width="24" height="24" align="middle" alt=""> <strong>Codex</strong></a></td>
    <td align="center" width="230"><a href="docs/users/claude-code-skills.md"><img src="https://anthropic.gallerycdn.vsassets.io/extensions/anthropic/claude-code/2.1.348/1797365892532/Microsoft.VisualStudio.Services.Icons.Default" width="24" height="24" align="middle" alt=""> <strong>Claude Code</strong></a></td>
    <td align="center" width="230"><a href="docs/users/cursor-skills.md"><img src="https://cursor.com/marketing-static/icon-192x192-light.png" width="24" height="24" align="middle" alt=""> <strong>Cursor</strong></a></td>
    <td align="center" width="230"><a href="docs/users/gemini-cli-skills.md"><img src="https://geminicli.com/icon.png" width="24" height="24" align="middle" alt=""> <strong>Gemini CLI</strong></a></td>
  </tr>
  <tr height="43">
    <td align="center" width="230"><a href="https://github.com/features/copilot"><img src="https://GitHub.gallerycdn.vsassets.io/extensions/github/copilot/1.388.0/1761326434179/Microsoft.VisualStudio.Services.Icons.Default" width="24" height="24" align="middle" alt=""> <strong>GitHub Copilot</strong></a></td>
    <td align="center" width="230"><a href="#choose-your-tool"><img src="https://antigravity.google/assets/image/antigravity-logo.png" width="24" height="24" align="middle" alt=""> <strong>Antigravity</strong></a></td>
    <td align="center" width="230"><a href="docs/users/kiro-integration.md"><img src="https://kiro.dev/apple-icon.png" width="24" height="24" align="middle" alt=""> <strong>Kiro</strong></a></td>
    <td align="center" width="230"><a href="https://opencode.ai/docs/skills/"><img src="https://opencode.ai/apple-touch-icon-v3.png" width="24" height="24" align="middle" alt=""> <strong>OpenCode</strong></a></td>
  </tr>
  <tr height="43">
    <td align="center" width="230"><a href="https://github.com/autohandai/code-cli"><img src="https://avatars.githubusercontent.com/u/139030601?v=4&amp;s=64" width="24" height="24" align="middle" alt=""> <strong>Autohand Code</strong></a></td>
    <td align="center" width="230"><a href="https://orca.dev/docs/agents/supported"><img src="https://orca.dev/apple-icon.png" width="24" height="24" align="middle" alt=""> <strong>Orca</strong></a></td>
    <td align="center" width="230"><a href="https://docs.capy.ai/faq"><img src="https://docs.capy.ai/apple-touch-icon.png" width="24" height="24" align="middle" alt=""> <strong>Capy</strong></a></td>
    <td align="center" width="230"><a href="https://t3.codes/docs/tools"><img src="https://t3.codes/apple-touch-icon.png" width="24" height="24" align="middle" alt=""> <strong>T3 Code</strong></a></td>
  </tr>
</table>

### About the project

- **Name** · Agentic Awesome Skills (AAS), formerly **Antigravity Awesome Skills**.
- **Official links** · [GitHub repository](https://github.com/sickn33/agentic-awesome-skills) · [aaskills.tech](https://aaskills.tech/) · [Workbench](https://aaskills.tech/workbench/)
- **Licenses** · [MIT](LICENSE) for original code, [CC BY 4.0](LICENSE-CONTENT) for original writing. [Third-party terms](#license) apply to imported skills.
- **Research** · [Catalog statistics and downloadable data](https://aaskills.tech/research/) · [Studies using AAS and citation guide](#aas-for-researchers).
- **Independence** · AAS is community-run and unaffiliated with any company or organization.

<details>
<summary><strong>Release and distribution details</strong></summary>

**Current release: V23.5.0.** AAS Core supports local catalog inspection, agent-owned selection, stack validation, and plan preview. Apply and recovery remain experimental. [Read the AAS Core preview guide](docs/users/aas-core.md) for local MCP setup and exact trust boundaries.

[GitHub Releases](https://github.com/sickn33/agentic-awesome-skills/releases/latest) include AAS Core and its catalog. [Prepare a release checkout](docs/users/getting-started.md#prepare-the-github-release-checkout) to run Core locally. npm publication of `aas_core` is permanently disabled.

**Already running Core locally?** Watch [GitHub Releases](https://github.com/sickn33/agentic-awesome-skills/releases) or run `aas update --check` with an update-capable CLI. [Preview an update or opt in to local notices](docs/users/aas-core.md#update-local-core). Automatic checks are off by default. Updates always require approval.

This README tracks `main`. Features listed under [Unreleased](CHANGELOG.md#unreleased) require a later release.

</details>

## Table of Contents

- [Watch the Introduction](#watch-the-introduction)
- [Support the Project](#support-the-project)
- [AAS Core: Agent-First Preview](#aas-core-agent-first-preview)
- [Installation](#installation)
- [Choose Your Tool](#choose-your-tool)
- [Recommended Specialized Plugins](#recommended-specialized-plugins)
- [Bundles & Workflows](#bundles--workflows)
- [Browse 3,978+ Skills](#browse-3978-skills)
- [Troubleshooting](#troubleshooting)
- [Stable Skills Manifest v1](#stable-skills-manifest-v1)
- [AAS for Researchers](#aas-for-researchers)
- [Contributing](#contributing)
- [Community](#community)
- [Credits & Sources](#credits--sources)
- [Top Contributors](#top-contributors)
- [Repo Contributors](#repo-contributors)
- [Star History](#star-history)
- [License](#license)

## Watch the Introduction

In under a minute, learn what a skill is, how AI assistants reuse it, and how AAS Core helps you review which skills to install. Includes English narration and captions.

https://github.com/user-attachments/assets/79fe60fd-2096-4e0d-81ad-b8159612f976

[Explore the AAS library](https://aaskills.tech/).

## Support the Project

If a skill saved you time, you can help us review new submissions, test the tools, and publish releases.

**[Sponsor AAS on GitHub](https://github.com/sponsors/sickn33)**

<a href="https://buymeacoffee.com/sickn33">
  <img src="assets/buy-me-a-coffee-banner.png" alt="Support Agentic Awesome Skills on Buy Me a Coffee" width="380" />
</a>

### Project supporters

<table>
  <tr>
    <td width="27%" align="center">
      <a href="https://www.thordata.com/?ls=AAS&amp;lk=AAS-GitHub-README"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/thordata-dark.svg"><img src="assets/thordata-light.svg" width="100" alt="Thordata"></picture></a>
    </td>
    <td width="73%">
      <strong>Thordata - Web Data APIs for AI Agents</strong><br>
      Give your AI agents access to live web data and search results with Thordata's Web Scraper API, SERP API, and MCP Server. <a href="https://www.thordata.com/?ls=AAS&amp;lk=AAS-GitHub-README">Explore&nbsp;Thordata&nbsp;→</a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://crawlbase.com/?utm_source=agentic-awesome-skills&amp;utm_medium=sponsorship&amp;utm_campaign=aas_2026_12&amp;utm_content=readme"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/crawlbase-dark.svg"><img src="assets/crawlbase-light.svg" width="142" alt="Crawlbase"></picture></a>
    </td>
    <td>
      <strong>Crawlbase: Live web data for AI agents</strong><br>
      Give Claude, Cursor and any MCP agent live web pages as clean markdown, with JavaScript rendering and anti-bot handling built in. 5,000 free requests, no credit card. <a href="https://crawlbase.com/?utm_source=agentic-awesome-skills&amp;utm_medium=sponsorship&amp;utm_campaign=aas_2026_12&amp;utm_content=readme">Start&nbsp;free&nbsp;→</a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2" width="300" height="46" align="center"><a href="https://learn.chatgpt.com/community/codex-for-oss"><img src="https://images.ctfassets.net/8su2tbn87fck/37ep8OPlSuUYpcTFkkW9NO/1a6381ac6612a83ec6d07b3fac5c5228/Blossom_4k_Icon_1.png?w=250&amp;q=80&amp;fm=webp" height="24" align="middle" alt="">&nbsp;<strong>Codex&nbsp;for&nbsp;OSS</strong></a></td>
    <td colspan="2" width="300" height="46" align="center"><a href="https://vercel.com/open-source-program"><img src="https://vercel.com/oss/program-badge-2026.svg" height="22" align="middle" alt="Vercel OSS Program"></a></td>
    <td colspan="2" width="300" height="46" align="center"><a href="https://neon.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/neon-logo-dark.svg"><img src="assets/neon-logo-light.svg" height="24" align="middle" alt="Sponsored by Neon"></picture></a></td>
  </tr>
  <tr>
    <td colspan="2" width="300" height="46" align="center"><a href="https://www.atlascloud.ai?ref=M9PEA3"><img src="https://www.atlascloud.ai/oss-program/powered-by-atlas-cloud.svg" height="22" align="middle" alt="Powered by Atlas Cloud"></a></td>
    <td colspan="2" width="300" height="46" align="center"><a href="https://snyk.io/"><img src="https://snyk.io/icon.png" height="24" align="middle" alt="">&nbsp;<strong>Snyk</strong></a></td>
    <td colspan="2" width="300" height="46" align="center"><a href="https://www.browserstack.com/open-source"><img src="assets/browserstack-classic.png" height="24" align="middle" alt="">&nbsp;<strong>BrowserStack</strong></a></td>
  </tr>
  <tr>
    <td colspan="3" height="46" align="center"><a href="https://bf16.ai/?ref=waktwvfb"><img src="apps/web-app/public/sponsors/bf16.svg" height="24" align="middle" alt="">&nbsp;<strong>bf16.ai</strong></a></td>
    <td colspan="3" height="46" align="center"><a href="https://leaflow.net"><picture><source media="(prefers-color-scheme: dark)" srcset="https://leaflow.net/badges/sponsored-en-light.svg"><img src="https://leaflow.net/badges/sponsored-en-dark.svg" height="36" align="middle" alt="Sponsored by Leaflow"></picture></a></td>
  </tr>
</table>

*Inference supported by [bf16.ai](https://bf16.ai/?ref=waktwvfb) (1M-context uncensored LLM API · Zero Data Retention)*

*[Leaflow](https://leaflow.net) supports cross-model and defensive testing of AAS skills with API credits and Cyber models.*

*Security tooling support: [Snyk](https://snyk.io/).*

*AI compute & model credits: [Atlas Cloud](https://atlascloud.ai/) (supporting media generation workflows via [`atlas-cloud-media`](skills/atlas-cloud-media/SKILL.md)).*

*Sponsored by [Neon](https://neon.com). Explore our skills for [Neon Postgres](skills/neon-postgres/SKILL.md) (formerly [using-neon](skills/using-neon/SKILL.md)), [branching](skills/neon-postgres-branches/SKILL.md), [egress optimization](skills/neon-postgres-egress-optimizer/SKILL.md), [Functions](skills/neon-functions/SKILL.md), [Object Storage](skills/neon-object-storage/SKILL.md), and [AI Gateway](skills/neon-ai-gateway/SKILL.md).*

*This project is tested with BrowserStack.*

## AAS Core: Agent-First Preview

Your agent compares skills and explains its choices. Core does not rank or recommend skills.

- **Hosted plugin.** [Install AAS Core for Codex and ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ae34d602f74819183e75f3190913fd3) to search the catalog and compare skills without a local setup. Some entries are available for discovery only. The [remote service](https://aaskills.tech/plugins/aas-core/) cannot read your local files or install skills.
- **Local setup.** With [Codex](docs/users/codex-cli-skills.md) or [Claude Code](docs/users/claude-code-skills.md), every current catalog skill is individually searchable, readable, and available for agent selection. Your agent can inspect the project and choose exact skill IDs.

In a local setup, the read-only `compose_stack` tool validates the selected IDs and structure in memory. A client or the `aas` CLI can persist `aas-stack.json` and optional selection evidence. Each manifest has a technical maximum of 128 skills. Run `aas stack validate` to check the manifest structure. For imports, [verify the pinned catalog and every skill ID](docs/users/aas-core.md#validate-and-preview-the-plan) with `aas stack validate --catalog` or MCP `inspect_stack`. Run `aas stack plan` to preview changes before installation.

> [!IMPORTANT]
> Structural and identity validity does not certify semantic fit, compatibility, setup correctness, operational safety, or safety to apply. Apply and recovery require experimental opt-in and remain outside the supported preview.

Open a stack and its plan in the [Workbench](https://aaskills.tech/workbench/) to review the files you select in browser memory. See the [Core guide](docs/users/aas-core.md) for tool contracts, capability coverage, and limits.

To find a skill for a specific tool, combine the outcome with the technology. For example, choose **Animation & motion** and **Blender** in the [catalog](https://aaskills.tech/core/?category=animation&technology=blender). In Core, ask your agent to try [the same two filters](docs/users/aas-core.md#narrow-a-search-explicitly). If the tool is optional, start with the outcome alone.

## Installation

### From selection to use

If the official AAS Core plugin lists a skill but cannot open its files, ask for its [catalog link and matching release](docs/users/aas-core.md#when-core-lists-a-skill-but-cannot-open-it). Choose **Install from GitHub** on that skill's page to review the full folder and copy the Codex project commands.

If you already know which skill you want, [install it directly](#install-selected-skills-directly). To review a set selected by your agent, [prepare a release checkout](docs/users/getting-started.md#prepare-the-github-release-checkout) and follow the [Core guide](docs/users/aas-core.md). Review the IDs in `aas-stack.json`, validate the manifest and preview the plan. Use `node "$AAS_SOURCE/tools/bin/aas.js" stack install-preview` with that manifest to see what the installer would change.

### Install selected skills directly

With [GitHub CLI](https://cli.github.com/) and `gh skill` available, preview and install one skill from the current release. This example uses Codex at user scope:

```sh
gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v23.5.0
gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent codex --scope user --pin v23.5.0
```

To update a pinned skill, preview it at the newer release tag and repeat the install with that tag. See the [installation and update guide](docs/users/getting-started.md#install-and-update-without-npm) for other agents, switching from an npm install, downloading a ZIP, and updating a Git clone.

## Choose Your Tool

Some [compatible tools](#compatible-tools) use the skills of an underlying agent. For direct installation, these are common `gh skill install` destinations. Run `gh skill install --help` for the full list in your version of GitHub CLI.

| Tool | GitHub CLI `--agent` value |
| --- | --- |
| Codex | `codex` |
| Claude Code | `claude-code` |
| Cursor | `cursor` |
| Gemini CLI | `gemini-cli` |
| Antigravity 2.0 | `antigravity2.0` |
| Antigravity CLI | `antigravity-cli` |
| GitHub Copilot | `github-copilot` |
| Kiro CLI | `kiro-cli` |
| OpenCode | `opencode` |
| AdaL | `adal` |

For a host without a dedicated flag, check which agent or skill directory it uses. You can pass `--dir <directory>` instead of `--agent` and `--scope`.

## Recommended Specialized Plugins

Install a focused pack when you want a ready-made set of skills for a specific job. These packs deliver skill files to Claude Code or Codex. The [AAS Core plugin](#aas-core-agent-first-preview) helps you find and compare skills across the catalog.

[Browse all packs](https://aaskills.tech/plugins/) · [Installation guide](docs/users/plugins.md) · [Plugin files](plugins/)

<details>
<summary><strong>Compare specialized packs by task and skill count</strong></summary>

| Plugin | Skills | Best for |
| --- | ---: | --- |
| AAS Web App Builder | 19 | Frontend and full-stack developers shipping modern web apps. |
| AAS Product Design Studio | 17 | Builders who want richer UI, brand, portfolio, and visual product work. |
| AAS Security Engineer | 12 | Authorized security testing, audit, and hardening teams. |
| AAS Secure App Builder | 12 | Application developers who want security embedded while building features. |
| AAS Documents & Presentations | 7 | Users creating, editing, converting, and automating office documents. |
| AAS Data Analytics & Business Intelligence | 16 | Operators, analysts, and builders working with product analytics, SQL, dashboards, and experiments. |
| AAS Agent & MCP Builder | 17 | Developers building agentic apps, MCP tools, RAG systems, and evaluation loops. |
| AAS QA & Test Automation | 14 | Engineers and QA teams writing, debugging, and stabilizing test suites. |
| AAS DevOps & Cloud | 18 | Teams shipping infrastructure, deployments, and operational workflows. |
| AAS Marketing, SEO & Growth | 17 | Founders and growth teams creating content, SEO systems, experiments, and email campaigns. |
| AAS Automation Builder | 20 | Teams designing reliable automations across tools, data stores, and communication platforms. |
| AAS Observability & Incident Response | 12 | Engineering teams monitoring systems, debugging production issues, and writing postmortems. |
| AAS Python Development | 13 | Python developers building APIs, services, and tests. |
| AAS Mobile App Builder | 19 | Mobile teams shipping Expo, React Native, Flutter, and iOS apps. |
| AAS Accessibility & Inclusive UX | 10 | Design, frontend, QA, and product teams improving accessible user experiences. |
| AAS Backend & API Platform | 19 | Backend and platform teams designing APIs, contracts, auth, security, load tests, and observability. |
| AAS SaaS Launch & Revenue | 17 | Founders and product teams launching, pricing, monetizing, measuring, and improving SaaS products. |
| AAS AI Product & Evaluation Ops | 13 | PMs, founders, and AI product teams defining, measuring, and improving AI features. |
| AAS Data Engineering Platform | 11 | Data and AI platform teams building pipelines, warehouses, transforms, embeddings, and RAG-ready data foundations. |
| AAS Privacy & Compliance Engineering | 6 | Teams building privacy-aware and compliance-sensitive SaaS, AI, finance, and cloud systems. |
| AAS Localization & International Growth | 12 | Growth, content, and product teams expanding sites and products across languages and markets. |

</details>

**Upgrading an older pack?** Use the [migration guide](docs/users/plugin-migration.md) to find its replacement. Check the destination before switching manually. Aliases do not migrate existing installations.

## Bundles & Workflows

Bundles suggest related skills; workflows describe the order to use them. They are guidance for selecting and running skills, not additional packages to install.

- [Bundles](docs/users/bundles.md) group skills by role or goal, such as `AAS Web App Builder`, `AAS Security Engineer`, and `OSS Maintainer`.
- [Workflows](docs/users/workflows.md) give ordered playbooks for planning, shipping, testing, and auditing; [workflow metadata](data/workflows.json) is available for integrations.
- If too many installed skills overload Antigravity, follow the [selective activation guide](docs/users/agent-overload-recovery.md). For other hosts, start with a few skills or use the [installer from a GitHub checkout](docs/users/getting-started.md#use-the-installer-from-a-github-checkout) for `--risk`, `--category`, and `--tags` filters.

## Browse 3,978+ Skills

Explore the complete library in the [hosted catalog](https://aaskills.tech/core/) or [`CATALOG.md`](CATALOG.md). The canonical playbooks live in [`skills/`](skills/); [`skills_index.json`](skills_index.json) provides machine-readable discovery. Use [Getting Started](docs/users/getting-started.md) and [Usage](docs/users/usage.md) for first steps, or the [Workbench](https://aaskills.tech/workbench/) to inspect a saved Core stack and plan in your browser.

Compare [AAS vs skills.sh](https://aaskills.tech/docs/aas-vs-skills-sh/) for discovery, installation and project lockfiles, or [AAS vs VoltAgent](docs/users/agentic-awesome-skills-vs-awesome-claude-skills.md) for curated Claude Code skills. For editor-specific examples, see [Claude Code skills](docs/users/best-claude-code-skills-github.md) and [Cursor skills](docs/users/best-cursor-skills-github.md).

## Troubleshooting

- [Core setup and trust boundaries](docs/users/aas-core.md)
- [Installation and everyday use](docs/users/usage.md)
- [Windows context and truncation recovery](docs/users/windows-truncation-recovery.md)
- [Linux/macOS overload and selective activation](docs/users/agent-overload-recovery.md)
- [Plugin compatibility and installation](docs/users/plugins.md)
- [Security and antivirus alerts](docs/users/security-and-antivirus.md)

## Stable Skills Manifest v1

Host integrations that load individual `SKILL.md` files can use [`skills_index.json`](skills_index.json), the [v1 schema](schemas/skills-index.v1.schema.json), and the [compatibility mirror](data/skills_index.json). This direct-host discovery manifest is separate from `aas-stack.json` and the AAS Core catalog. Read the [discovery contract](docs/users/discovery-manifest.md) before integrating.

## AAS for Researchers

- [SkillLens](https://arxiv.org/pdf/2605.08386v2#page=10) initialized its experimental skill library with AAS.
- [SkillMarker](https://arxiv.org/pdf/2610.15725v2#page=5) used AAS as one of four datasets for evaluating skill watermarking.
- [SkillFusion](https://arxiv.org/pdf/2610.15481v1#page=28) included `clean-code` in its SWE-bench Verified skill pool.
- [CrossEnv](https://arxiv.org/pdf/2611.22777v1#page=13) drew on AAS and other skill sources to design synthetic environments.
- [Understanding the (In)Security of Vibe-Coded Applications](https://arxiv.org/pdf/2606.23130v4#page=4) used `security-audit` with Claude Code and GitHub Copilot.

Browse [skill sources](skills/) or query the [JSON index](skills_index.json). Record the tag, commit SHA and skill IDs, and credit the original authors.

[Research Guide](docs/research/README.md) · [All Academic References](docs/research/README.md#academic-references) · [How to Cite](docs/research/README.md#how-to-cite) · [Submit Your Paper](https://github.com/sickn33/agentic-awesome-skills/issues/new?template=research.yml)

## Contributing

- Add new skills under `skills/<skill-name>/SKILL.md` and follow [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Start from the [skill template](docs/contributors/skill-template.md) and run `npm run validate` before a PR.
- Keep source PRs free of generated registry artifacts. Skill content and risky guidance require manual logic and safety review alongside automated checks.

## Community

- [Discussions](https://github.com/sickn33/agentic-awesome-skills/discussions) for questions, ideas, and examples.
- [Issues](https://github.com/sickn33/agentic-awesome-skills/issues) for reproducible bugs and actionable improvements.
- [Follow @AASkills_ on X](https://x.com/AASkills_) for project updates and examples, or [@sickn33](https://x.com/sickn33) for releases.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) for community expectations; [`SECURITY.md`](SECURITY.md) for security reports.

## Credits & Sources

We stand on the shoulders of giants.

👉 **[View the Full Attribution Ledger](docs/sources/sources.md)**

Source credits stay here for attribution and auditability. Repository contributor credit lives separately in [Repo Contributors](#repo-contributors).

Key source families include:

- **Official AI platform and tool repositories**
- **Security, web, infrastructure, data, design, and automation communities**
- **Independent skill authors and open-source maintainers**

<details open>
<summary><strong>Official Sources</strong></summary>

### Official Sources

- **[phuryn/product-engineering](https://github.com/phuryn/product-engineering)**: Pawel Huryn’s MIT collection of 45 product discovery, agent coordination, shipping and application operations workflows.

- **[CrakSEO/skills](https://github.com/CrakSEO

[… README dài hơn, phần sau đã bị cắt …]
