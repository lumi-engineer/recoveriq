# RecoverIQ — B2B Loan Recovery SaaS

AI-powered loan recovery platform for B2B lenders. Built with Next.js 15, TypeScript, Tailwind CSS, and shadcn/ui.

## Quick Start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Tech Stack

- **Next.js 15** (App Router)
- **TypeScript**
- **Tailwind CSS** + **shadcn/ui**
- **Mock data layer** (ready for AWS integration)

## Pages

| Route | Description |
|-------|-------------|
| `/` | Dashboard with portfolio stats & AI recommendations |
| `/borrowers` | Borrower list and detail views |
| `/loans` | Loan portfolio with filters |
| `/recovery` | AI recovery recommendations |
| `/recovery/[id]` | Recommendation detail & review |
| `/rules` | Lender recovery rule configuration |
| `/audit-logs` | Compliance audit trail |

## Architecture

```
src/
├── app/(dashboard)/     # Route pages
├── components/          # UI & layout components
├── config/              # Navigation, AWS config
├── data/mock/           # Seed data
├── lib/                 # Utilities, labels, constants
├── services/
│   ├── interfaces/      # IDataRepository contract
│   ├── mock/            # MockDataRepository (current)
│   ├── aurora/          # Future PostgreSQL repo
│   ├── auth/            # Future Cognito auth
│   └── ai/              # Future Bedrock AI
└── types/               # Domain TypeScript interfaces
```

## Deploy to Vercel

```bash
npm run build
```

Connect your Git repository to Vercel. No environment variables required for the mock MVP.

## Future AWS Integration

Set these environment variables when connecting AWS services:

```env
# Aurora PostgreSQL
AURORA_ENABLED=true
AURORA_HOST=your-cluster.cluster-xxx.us-east-1.rds.amazonaws.com
AURORA_DATABASE=recoveriq

# Cognito
COGNITO_ENABLED=true
COGNITO_USER_POOL_ID=us-east-1_xxxxx
COGNITO_CLIENT_ID=xxxxx

# Bedrock
BEDROCK_ENABLED=true
BEDROCK_MODEL_ID=amazon.nova-pro-v1:0
```
