<p align="center">
  <img src="https://raw.githubusercontent.com/open-mercato/open-mercato/main/apps/mercato/public/open-mercato.svg" alt="Open Mercato logo" width="120" />
</p>

# Open Mercato Ready Apps

[![Docs](https://img.shields.io/badge/docs-openmercato.com-1F7AE0.svg)](https://docs.openmercato.com/)
[![Core Repo](https://img.shields.io/badge/core-open--mercato-24292F.svg)](https://github.com/open-mercato/open-mercato)

Awesome list of standalone apps built with [Open Mercato](https://github.com/open-mercato/open-mercato).

This repo is just a list. No app code here, only links to ready app repositories you can explore, clone, and use as a starting point.

Use this list when you want to:

- find real apps built with Open Mercato
- bootstrap one of them into a new local project
- see how a full Open Mercato app is put together

## Fetch An App

Pick repo URL from list below and pass it to `create-mercato-app`:

```bash
npx create-mercato-app my-app --app-url <github-url>
```

Example:

```bash
npx create-mercato-app my-prm --app-url https://github.com/open-mercato/ready-app-oss-prm
```

CLI will bootstrap a new local app from that repository

## Apps

| App | Description | Repository |
|-----|-------------|--------|
| PRM | Open-source partner relationship management for software vendors running agency ecosystems. Tracks contribution, pipeline, and won-business KPIs to drive tiers and lead distribution. | [open-mercato/ready-app-oss-prm](https://github.com/open-mercato/ready-app-oss-prm) |
| Make to Order | Make-to-order manufacturing for highly configurable products, with versioned business rules that can be edited, tested, and published at runtime without redeployment. | [nght-tech/make-to-order](https://github.com/nght-tech/make-to-order) |

## Specs

If you want to propose a new ready app before the repository exists, add a spec in `specs/`.

Use this naming format for every spec:

```text
YYYY-MM-DD-<ready-app-name>
```

## Apps In Queue

Apps that already have a spec and are ready to be implemented

| App | Spec | Status |
|-----|------|--------|
| _No apps in queue yet_ | - | - |

## Add Yours

If you built an Open Mercato app and want it on this list, open a pull request with:

- the repository URL
- a one-sentence description
