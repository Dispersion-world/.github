# .github

Organization-wide defaults for Dispersion-world: the public profile, issue and PR templates, and the map of
repositories.

## Repositories

| Repository | Purpose | Released as |
| --- | --- | --- |
| `studio-context` | Shared AI context: policies, standards, agents, skills, hooks, evals | Tags `v1.x`; plugin marketplace `dispersion-studio` |
| `studio-kit` | Shared components | `@dispersion-world/*` npm packages on GitHub Packages |
| `product-template` | Template every release starts from | GitHub template repository |
| `game-template` | Template for games outside the web release process, built around a Game Design Document | GitHub template repository |
| `workflows` | Reusable CI/CD and agent-run workflows | Tags `v1`, `v1.x` |
| `infra` | AWS Organization, accounts, shared services, Terraform modules | Module tags `modules/<name>/vX.Y.Z` |
| `site` | Catalog site and creator door at dispersion.agency | Deploys like a release |
| `release-<slug>` | One product each | Staging on merge, production on approval |

## Repository topics

Stage and type live in topics, so release repos are never renamed: `stage-prototype`, `stage-live`, `stage-sunset`;
`type-game`, `type-skill`, `type-template`, `type-sports`. The catalog lists repos with `stage-live`.
