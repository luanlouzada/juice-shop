# Execution Plan — JUI-1: Seção "Rodando com Docker" no README

Product: Juice Shop (JUI) · Team: AppSec · Repository: `luanlouzada/juice-shop` · Type: documentation-only (no application code, Docker configuration or CI changes)

## Code Map

Registered repository: `luanlouzada/juice-shop` (OWASP Juice Shop fork). Everything below was read and verified in the repository during exploration.

| Path | What is there today (verified) | Why it changes |
|---|---|---|
| `README.md` (repository root, 242 lines) | Project landing page. Table of contents near the top (lines ~29–49) lists `- [Setup](#setup)` with 4-space-indented sub-items `From Sources`, `Packaged Distributions`, `Docker Container`, `Vagrant`. The `## Setup` section contains `### Docker Container` (lines ~91–104), which documents only the pull flow: `docker pull bkimminich/juice-shop` and `docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop`. A repository search for `docker build` returns no matches — nothing documents building the image locally. The `### Node.js version compatibility` table references the existing section via `[Docker images](#docker-container)`, so that heading cannot be renamed or removed. | **Only file modified.** Insert a new subsection `### Rodando com Docker` immediately after `### Docker Container` (before `### Vagrant`), plus one ToC line `- [Rodando com Docker](#rodando-com-docker)` after `- [Docker Container](#docker-container)`, keeping the 4-space indentation of the Setup sub-items. |
| `Dockerfile` (repository root, 42 lines) | Multi-stage image definition, used as read-only reference: stage 1 (`FROM node:22 AS installer`) does `COPY . /juice-shop` and runs `npm install --omit=dev --unsafe-perm`, `npm dedupe --omit=dev` and SBOM generation (`npm run sbom`); stage 2 is `FROM gcr.io/distroless/nodejs22-debian12` with `WORKDIR /juice-shop`, `USER 65532`, `EXPOSE 3000` and `CMD ["/juice-shop/build/app.js"]`. | **Not modified.** It dictates the exact commands the new section must document: the build context is the repository root (the `Dockerfile` lives there and stage 1 does `COPY . /juice-shop`) and the container listens on port 3000, hence `docker build -t juice-shop .` and `docker run --rm -p 3000:3000 juice-shop`. |
| `.github/workflows/` — `ci.yml`, `codeql-analysis.yml`, `lint-fixer.yml`, `release.yml`, `zap_scan.yml`, `webpack-analysis.yml`, etc. | Existing pipelines found in the repository. A search for `docker build` (and, per exploration, `markdownlint` / `remark` / `md-lint`) returns no matches: no markdown linter or documentation test is wired up anywhere. | **Not modified.** Confirms verification for this change is static checking plus a manual dev run of the documented commands; the `tests` and `sast` platform checks act purely as regression guards. |

Build/test commands observed in the repository (context only; none apply to this change): running from sources is `npm install` then `npm start` (documented in `### From Sources` and `### Packaged Distributions`); the Docker image is built from the root `Dockerfile`. There is no test file, test suite or linter covering `README.md`.

## Tasks

1. **Add the subsection `### Rodando com Docker` to `README.md` under `## Setup`**, immediately after the existing `### Docker Container` subsection and before `### Vagrant`. Short, copy-pasteable, in Portuguese:
   - Prerequisite line: Docker instalado.
   - Build, executed from the repository root (where the `Dockerfile` lives): `docker build -t juice-shop .`
   - Run: `docker run --rm -p 3000:3000 juice-shop`
   - Access: <http://localhost:3000>.
   - Notes: the first build runs a full `npm install` plus SBOM generation and may take several minutes with network access (so newcomers do not assume the build hung); a one-line warning that Juice Shop is intentionally vulnerable and must only run in isolated/training environments (mitigates exposing port 3000 on the local network); one line pointing to the "Docker Container" section above for the pre-built `bkimminich/juice-shop` image as the pull-based alternative.
   - Satisfies **CA-01**.
2. **Add the table-of-contents entry** `- [Rodando com Docker](#rodando-com-docker)` to the Setup block of the ToC, right after `- [Docker Container](#docker-container)` and before `- [Vagrant](#vagrant)`, with the same 4-space indentation as the sibling items. The slug `rodando-com-docker` matches GitHub's anchor for the heading `### Rodando com Docker` (lowercase, spaces → hyphens; the title has no accented characters or punctuation, so no extra slug normalization is needed). Satisfies **CA-02**.
3. **Keep the change documentation-only and localized**: do not touch the existing `### Docker Container` subsection (its `#docker-container` anchor is referenced from the Node.js version compatibility table), do not modify `Dockerfile`, `package.json` or any `.github/workflows/*` file, and keep the insertion to one subsection plus one ToC line to minimize future upstream merge conflicts. Supports **CA-01** and **CA-02** (placement and scope constraints).
4. **Dev validation — build path**: in a clean clone of `luanlouzada/juice-shop`, run the documented command `docker build -t juice-shop .` from the repository root and confirm exit code 0 and a tagged image (`docker images juice-shop`). Satisfies **CA-03**.
5. **Dev validation — run path**: run the documented command `docker run --rm -p 3000:3000 juice-shop`, confirm the container starts and stays up, then `curl -I http://localhost:3000` (or open the URL in a browser) and confirm a successful response with the Juice Shop UI; stop the container and confirm it is removed (`--rm`). Satisfies **CA-04**.
6. **Dev validation — rendered README**: push the branch and open `README.md` on GitHub; click the "Rodando com Docker" ToC entry and confirm it scrolls to the new section, and confirm the code blocks render as copy-pasteable commands. Satisfies **CA-05**.

## Verification

| Criterion | Verification | Checks |
|---|---|---|
| **CA-01** — subsection with build command, run command and URL | Static check (unit-style; the repository has no test suite for docs): on the PR branch, confirm `README.md` contains `### Rodando com Docker` under `## Setup`, positioned after `### Docker Container` and before `### Vagrant`, with the exact strings `docker build -t juice-shop .`, `docker run --rm -p 3000:3000 juice-shop` and `http://localhost:3000` inside the subsection. | `tests` (static check recorded in the PR) + `review` |
| **CA-02** — ToC entry with matching anchor | Static check (unit-style): confirm the line `- [Rodando com Docker](#rodando-com-docker)` exists in the Setup block of the ToC with 4-space indentation, and that the slug matches GitHub's anchor rule for the heading `### Rodando com Docker`. | `tests` (static check) + `review` |
| **CA-03** — image builds from the local `Dockerfile` | Dev validation (spec checklist): clean clone → run `docker build -t juice-shop .` from the repository root → exit code 0 and the image listed by `docker images juice-shop`. Results are recorded by the developer in the PR afterward; none are fabricated in this plan. | dev validation (reported in PR) + `review` |
| **CA-04** — container runs and serves on port 3000 | Dev validation (spec checklist): `docker run --rm -p 3000:3000 juice-shop` starts and stays up; `curl -I http://localhost:3000` returns a successful response showing the Juice Shop UI; the container is removed when stopped. | dev validation (reported in PR) + `review` |
| **CA-05** — ToC link navigates and section renders on GitHub | Dev validation (spec checklist): open the branch's `README.md` on GitHub, click the "Rodando com Docker" ToC entry, confirm navigation to the section and that the commands render as copy-pasteable code blocks. | dev validation (reported in PR) + `review` |

Required checks on the pull request (run and recorded by CI/CD after the PR is opened — this change adds no README-specific automation, so they serve as regression guards):

- **`tests`** — existing CI pipeline (`.github/workflows/ci.yml`) passes; there is no documentation test, so this confirms the docs-only change breaks nothing.
- **`sast`** — CodeQL workflow (`.github/workflows/codeql-analysis.yml`) completes with no new findings.
- **`review`** — team review of the PR: documented commands match the root `Dockerfile` (`EXPOSE 3000`, build context at the repository root), `### Docker Container` and its `#docker-container` anchors are untouched, the ToC entry and anchor are consistent, and the security/isolation warning is present.