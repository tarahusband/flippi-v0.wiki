# Deployment Guide

## 🚀 How It Works

```
Developer pushes → GitHub Actions → Auto-deploy
```

## Branch Mapping
- `develop` → blue.flippi.ai
- `staging` → green.flippi.ai
- `master` → app.flippi.ai

## Key Principles
1. **No manual deployments** - Everything through GitHub Actions
2. **No SSH edits** - All changes via Git  
3. **Build locally** - Push to server
4. **Test before claiming success**

## Deploy Commands
```bash
# Work in FlippiMaster directory
cd /Users/flippi/Documents/FlippiMaster/price-scanner-app

# Make changes, then:
git add .
git commit -m "feat: your change"
git push origin develop
```

## Workflow Files
- `.github/workflows/deploy-develop.yml` → Blue (main app only)
- `.github/workflows/deploy-develop-with-growth.yml` → Blue (main app + growth service)
- `.github/workflows/deploy-staging.yml` → Green
- `.github/workflows/deploy-production.yml` → Production

## Growth Service Deployment
The Growth Marketing Site requires additional deployment steps:

1. **Automatic Deployment** (via GitHub Actions)
   - Push to `develop` branch
   - `deploy-develop-with-growth.yml` workflow runs
   - Deploys both main app and growth service

2. **Manual Deployment** (if needed)
   ```bash
   # On server
   cd /var/www/blue.flippi.ai
   ./scripts/deploy-growth-service.sh
   ```

3. **Verify Deployment**
   - Main app: https://blue.flippi.ai
   - Marketing site: https://blue.flippi.ai/story
   - Growth API: https://blue.flippi.ai/api/growth/status

[[GitHub-Actions-Details]] | [[Growth-Marketing-Site]]