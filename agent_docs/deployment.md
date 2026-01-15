# Deployment Guide

## Overview

- **Frontend (web)**: Vercel
- **Backend (api)**: Railway
- **Database**: MongoDB Atlas
- **Cache**: Redis (Railway or Upstash)

## Environments

| Environment | Frontend             | Backend                  | Database        |
| ----------- | -------------------- | ------------------------ | --------------- |
| Development | localhost:3000       | localhost:4000           | localhost:27017 |
| Staging     | staging.schoolos.app | api-staging.schoolos.app | Atlas (staging) |
| Production  | \*.schoolos.app      | api.schoolos.app         | Atlas (prod)    |

## Environment Variables

### Frontend (.env.local)

```bash
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key

# OAuth providers
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

### Backend (.env)

```bash
NODE_ENV=development
PORT=4000
API_URL=http://localhost:4000

# Database
MONGODB_URI=mongodb://localhost:27017/schoolos
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=your-jwt-secret
JWT_EXPIRES_IN=24h

# External services
ANTHROPIC_API_KEY=sk-ant-...
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
SENDGRID_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
```

## CI/CD Pipeline

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "pnpm"
      - run: pnpm install
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test

  deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Vercel (Staging)
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

## Vercel Configuration

### vercel.json

```json
{
  "buildCommand": "pnpm build",
  "outputDirectory": "apps/web/.next",
  "framework": "nextjs",
  "regions": ["bom1"],
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://api.schoolos.app/api/:path*"
    }
  ]
}
```

### Wildcard Subdomains

1. Add domain `schoolos.app` in Vercel
2. Enable wildcard: `*.schoolos.app`
3. Configure DNS with wildcard A/CNAME record

## Railway Configuration

### railway.json

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS",
    "buildCommand": "pnpm build --filter=api"
  },
  "deploy": {
    "startCommand": "pnpm start --filter=api",
    "healthcheckPath": "/health",
    "restartPolicyType": "ON_FAILURE"
  }
}
```

## Database Migrations

```bash
# Run migrations before deploy
pnpm db:migrate:up

# Rollback if needed
pnpm db:migrate:down
```

## Health Checks

### API Health Endpoint

```typescript
// GET /health
{
  "status": "healthy",
  "version": "1.0.0",
  "database": "connected",
  "redis": "connected",
  "uptime": 123456
}
```

## Monitoring

### Error Tracking (Sentry)

```typescript
// apps/api/src/index.ts
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});
```

### Logging

```typescript
// Structured logging with Pino
const logger = pino({
  level: process.env.LOG_LEVEL || "info",
  transport: {
    target: "pino-pretty",
    options: { colorize: true },
  },
});
```

## Rollback

### Vercel

```bash
# List deployments
vercel ls

# Rollback to previous
vercel rollback [deployment-url]
```

### Railway

- Use Railway dashboard to redeploy previous version
- Or use Git revert and push

## Scaling

### Vercel

- Automatic scaling with Edge Functions
- Configure regions for latency optimization

### Railway

- Horizontal scaling: Increase replica count
- Vertical scaling: Increase memory/CPU limits

## SSL/TLS

- Automatic SSL via Vercel for frontend
- Automatic SSL via Railway for API
- Custom domains require DNS verification
