# Sponsor Leaderboard Visual Wiki

Sponsorus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  DIR["Verified Sponsor Directory (A to Z)"] --> REG["Core-Register UI (Zero keeper art beside logos)"]
  DOLLARS["Past-Year Amount Sponsored ($)"] --> QUAD["2D Proof x World Impact Karma Quadrant"]
  KARMA["7-Criteria World Impact Karma (C=3.0, m=10, 24m decay)"] --> QUAD
  QUAD --> MCP["Sponsorus MCP (2026-07-28 + 2025-06-18)"]
```

## Wiki pages

| Page | Covers |
| --- | --- |
| [Home](Home.md) | Repository overview, Core-Register UI standard, and Project Board #40 navigation |
| [Dual-Pillar Scoring](Dual-Pillar-Scoring.md) | Past-year verified Amount Sponsored (`$`) and 7-criteria World Impact Karma math |
| [Sponsorus MCP](Sponsorus-MCP.md) | Dual-spec `2026-07-28` (`server/discover`) and `2025-06-18` (`initialize`), stdio, and OIDC `server.json` |

## Work Routing & Board #40

| Priority / State | Item | Target |
| --- | --- | --- |
| `Todo` (`P1`) | `#11` Expand verified Colorado sponsor directory beyond initial `14` organizations | [Issue `#11`](https://github.com/Colorado-Startups/sponsor-leaderboard/issues/11) |
| `Todo` (`P2`) | `#10` Publish live Sponsorus D1 Impact Karma (`N >= 5` quorum, `m = 10`, `24m` decay) | [Issue `#10`](https://github.com/Colorado-Startups/sponsor-leaderboard/issues/10) |
| `Todo` (`P2`) | `#9` Run March 2027 verified 3-year Community Sponsor Dollars intake -> April reveal | [Issue `#9`](https://github.com/Colorado-Startups/sponsor-leaderboard/issues/9) |
| `Done` | `Track 12B` Verified `13/14` sponsor street addresses (ClearPivot Centennial `aero-plateau` in `PR #18`) + live D1 `/sponsor-leaderboard/nominate/` | [PR `#18`](https://github.com/Colorado-Startups/sponsor-leaderboard/pull/18) |
| `Done` | `#12` (`PR #17`), `S9a`-`S9c` (`14` sponsors, `leaderbeard` pin, `/sponsor-leaderboard/`, `/mcp/sponsorus`) | [Board `#40`](https://github.com/orgs/Colorado-Startups/projects/40) |

## Architecture boundaries

| Layer | Runtime | Public boundary |
| --- | --- | --- |
| Directory & Validator (`scripts/`, `data/`) | Node 24 strict TypeScript | `14` verified sponsors (`13/14` street-geocoded); first-party HTTPS URLs only |
| Edge Runtime (`worker/`) | Cloudflare Workers + D1 | Core-Register HTML UI, JSON feeds, and Streamable HTTP `/mcp` |
| MCP Bridge (`mcp/`) | Pure TypeScript (`core.ts`, `stdio-server.ts`) | Read-only tools with AI agent disclosure in every response |
