# Requirements completion register — prompting-pro-automation

| Field | Value |
|---|---|
| Repository | [Souravsuvro/prompting-pro-automation](https://github.com/Souravsuvro/prompting-pro-automation) |
| Default branch | `main` |
| Visibility | public |
| Primary language | - |
| Last push seen | 2026-04-27 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Empty repository. No brief. Do not scaffold an automation product.

- **Live:** None.
- **Host:** None. Do not create a Vercel or Netlify project for this repo in an agent session.
- **Stack evidence:** No commits before this documentation commit.

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- None yet (empty repository). This commit creates the default branch.

Bot or publish branches (left untouched on purpose):

- None.

## Register

### REQ-EMP-001 — No invented product

- **Status:** `NOT_STARTED`
- **Priority:** P0
- **Statement:** Application code shall not be added until a short spec exists in this register: who it is for, what done means, and what must never be built.
- **Rationale:** Empty repository. No brief. Do not scaffold an automation product.
- **Acceptance:**
  - [x] GitHub contents API returned an empty repository or no application tree
  - [ ] Spec not written by the owner
- **Evidence:** GitHub contents API, 2026-12-27.
- **Stop rule:** Do not run a framework scaffolder into this repo.

### REQ-EMP-002 — Name collisions

- **Status:** `OPEN`
- **Priority:** P0
- **Statement:** If another repository already covers this name (portfolio, Velora, Wix), extend that repository instead of starting a twin.
- **Rationale:** The owner already has portfolio and Wix repos.
- **Acceptance:**
  - [x] Portfolio index lists the active homes for those products
- **Evidence:** docs/engineering/PORTFOLIO-INDEX.md in Souravsuvro/Souravsuvro.
- **Stop rule:** Do not create a parallel app under a similar name.

### REQ-EMP-003 — Secrets

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** This placeholder shall contain no credentials.
- **Rationale:** Empty repos get `.env` files from agents trying to be helpful.
- **Acceptance:**
  - [x] This commit is markdown only
- **Evidence:** This commit.
- **Stop rule:** Do not add `.env`.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
