# Kasumi — AI Back-Office Agent for Japanese SMEs

Kasumi is an AI agent that automates back-office operations (経理・請求書) for Japanese small and medium-sized enterprises and sole proprietors (中小企業・個人事業主). Whether 労務 is also in scope is an [open question](#open-questions).

## Project Goals

- Automate the invoice loop: receive → OCR/classify → journal draft → human approval → 税理士 handoff
- Reduce the manual data entry that comes with インボイス制度 and 電子帳簿保存法 compliance
- Integrate with incumbent accounting platforms (freee, Money Forward, Yayoi) through their APIs, or by file import where no public API is available
- Require human approval before any 税理士 handoff
- Stay within the 税理士法 boundary: 税務代理, 税務書類の作成 and 税務相談 remain with the 税理士

## Open Questions

Tracked in [kasumi#3](https://github.com/weyucou/kasumi/issues/3). Proposals below are not decided.

- Distribution model: through 税理士 firm partnerships (proposed), or also direct to SMEs
- 労務 scope: keep a link to HR work (onboarding, leave), or drop it
- First accounting platform: freee (proposed), Money Forward or Yayoi
- Invoice ingestion channels: mail only, or mail and LINE
- Human approval UX: web portal, LINE bot or email
- Liability boundary between Kasumi and the 税理士

## Repositories

| Repository | Purpose |
|---|---|
| [kasumi](https://github.com/weyucou/kasumi) | Project specs, roadmap, and management |
| [kasumi-backend](https://github.com/weyucou/kasumi-backend) | Backend API and AI agent services |

## Project Board

https://github.com/orgs/weyucou/projects/18

## Domain

Planned: `kasumi.weyuco.com`

## Status

🌱 Re-scoped — defining goals and architecture for Japan SME back-office AI agent.
