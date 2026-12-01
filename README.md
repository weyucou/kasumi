# Kasumi — AI Back-Office Agent for Japanese SMEs

Kasumi is an AI agent that automates back-office operations (経理・請求書・労務) for Japanese small and medium-sized enterprises (中小企業・個人事業主), with distribution through 税理士 firms.

## Project Goals

- Automate the full invoice loop: receive via mail/LINE → OCR/classify → journal draft → human approval → 税理士 handoff
- Reduce manual data entry burden introduced by インボイス制度 and 電子帳簿保存法 compliance
- Integrate with incumbent accounting platforms (freee, Money Forward, Yayoi) via their APIs
- Enforce a mandatory human-approval gate before any 税理士 handoff (税理士法 compliance)
- Distribute via 税理士 firm partnerships to reach the long tail of SMEs and sole proprietors (個人事業主)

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
