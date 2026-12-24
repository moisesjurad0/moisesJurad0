# Profile README: design overview

## Goals

- A profile page that explains in five seconds who I am, what I build and where to look next.
- Zero third-party runtime dependencies in the page.

## Non-goals

- Live visitor counters, streaks or trophies.
- Private-contribution statistics.

## Requirements

- R1: The README links to the portfolio, CV and the pinned projects.
- R2: Exactly one generated profile card, readable in light and dark mode.
- R3: The card is refreshed automatically at least daily without a personal access token.
- R4: Decisions are recorded as ADRs under `docs/adr/`.

## Architecture

```mermaid
flowchart LR
  A[schedule / manual dispatch] --> B[profile-card.yml]
  B --> C[profile-card action<br/>light + dark]
  C --> D[card/card-*.svg]
  D --> E[commit to main]
  E --> F[README picture element]
```

## Interfaces

- Workflow: `.github/workflows/profile-card.yml`, permission `contents: write`, secret `GITHUB_TOKEN` (automatic), configuration in `profile-card.toml`.
- Output: `card/card-light.svg`, `card/card-dark.svg`, referenced relatively from `README.md`.

## Failure modes

- Action fails or API rate limit: the run fails, nothing is written and the previous SVGs stay in place, so the README keeps rendering.
- Upstream change: the action is pinned to a release tag (see ADR 0002).

## Test strategy

Trigger the workflow manually, check the run is green, and request the raw SVG URLs (expect HTTP 200).
