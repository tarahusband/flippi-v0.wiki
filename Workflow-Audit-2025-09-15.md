# Workflow Audit - September 15, 2025

## Overview
Audit of all deployment workflows in `.github/workflows/` that deploy to the develop branch.

## Active Workflows (Triggering on develop)

### 1. deploy-develop-clean.yml
- **Created**: Sep 3, 10:44
- **Status**: ACTIVE
- **Triggers**: Push to develop branch
- **Target**: blue.flippi.ai (137.184.24.201)

**What it does:**
1. Creates a clean deployment package locally
2. Builds a tarball with all necessary files
3. Transfers via SCP (not git pull)
4. Backs up existing frontend
5. Extracts and deploys new code
6. Runs PM2 restart
7. Applies SSL fixes
8. Verifies deployment

**Special Features:**
- Most professional approach
- Clean room deployment
- No git operations on server
- Includes backup strategy
- Comprehensive verification

**Missing:**
- Growth service deployment
- OAuth configuration

---

### 2. deploy-develop-oauth.yml  
- **Created**: Sep 4, 09:56
- **Status**: ACTIVE
- **Triggers**: Push to develop branch
- **Target**: blue.flippi.ai (137.184.24.201)

**What it does:**
1. Git reset and pull on server
2. Install dependencies
3. Build frontend with Expo
4. Restart PM2 services
5. Apply OAuth credentials fix
6. Test OAuth endpoints

**Special Features:**
- OAuth-specific fixes via `apply-oauth-credentials.sh`
- OAuth endpoint testing
- Google OAuth configuration

**Missing:**
- Growth service deployment
- Clean deployment approach

---

### 3. deploy-develop-with-growth.yml
- **Created**: Sep 14, 22:15 (NEWEST)
- **Status**: ACTIVE
- **Triggers**: Push to develop branch
- **Target**: blue.flippi.ai (137.184.24.201)

**What it does:**
1. Deploy main app (git pull approach)
2. Install dependencies
3. Build frontend
4. Restart PM2 services
5. Deploy growth service separately
6. Verify both main app and growth endpoints

**Special Features:**
- Deploys growth marketing site
- Uses OPENAI_API_KEY secret
- Verifies /story and /api/growth routes
- Two-step deployment process

**Missing:**
- OAuth fixes
- Clean deployment approach
- SSL fixes

---

## Disabled Workflows

### 4. deploy-develop-fixed.yml.disabled
- **Created**: Sep 3, 14:53
- **Status**: DISABLED
- **Triggers**: Would trigger on develop
- **Target**: blue.flippi.ai (137.184.24.201)

**What it did:**
- Basic git-based deployment
- Growth routes configuration
- Simple static file serving

**Why disabled:** Superseded by other workflows

---

### 5. deploy-develop.yml.disabled
- **Created**: Sep 3, 10:07 (OLDEST)
- **Status**: DISABLED
- **Triggers**: Would trigger on develop
- **Target**: OLD IP (157.245.142.145) ⚠️

**What it did:**
- Legacy deployment with extensive debugging
- Many nginx troubleshooting scripts
- Old server configuration

**Why disabled:** Uses wrong server IP

---

## Problems Identified

### 1. Multiple Active Workflows
- 3 workflows actively deploying to same environment
- No concurrency control
- Last deployment wins (unpredictable)

### 2. Feature Fragmentation
- OAuth fixes only in oauth workflow
- Growth service only in growth workflow
- Clean deployment only in clean workflow
- No single complete workflow

### 3. Deployment Approach Inconsistency
- Clean workflow: SCP transfer
- OAuth/Growth workflows: Git pull on server
- Different verification methods

### 4. Missing Concurrency Groups
```yaml
# None of the workflows have this:
concurrency:
  group: blue-deployment
  cancel-in-progress: true
```

## Recommendations

### Option 1: Create One Unified Workflow
Combine best features:
- Clean deployment from `deploy-develop-clean.yml`
- OAuth fixes from `deploy-develop-oauth.yml`
- Growth service from `deploy-develop-with-growth.yml`

### Option 2: Add Concurrency Control
Add to all active workflows:
```yaml
concurrency:
  group: blue-deployment
  cancel-in-progress: false  # Queue instead of cancel
```

### Option 3: Conditional Workflows
Use path filters to run specific workflows:
```yaml
on:
  push:
    branches: [develop]
    paths:
      - 'growth/**'  # Only run for growth changes
```

## Immediate Actions Needed

1. **Disable competing workflows** to stop race conditions
2. **Choose primary workflow** to enhance
3. **Add concurrency control** to prevent overlaps
4. **Consolidate features** into chosen workflow

## Workflow Comparison Matrix

| Feature | Clean | OAuth | Growth |
|---------|-------|-------|--------|
| Clean deployment | ✅ | ❌ | ❌ |
| OAuth fixes | ❌ | ✅ | ❌ |
| Growth service | ❌ | ❌ | ✅ |
| SSL fixes | ✅ | ❌ | ❌ |
| Backup strategy | ✅ | ❌ | ❌ |
| Git operations on server | ❌ | ✅ | ✅ |
| Verification steps | ✅ | ✅ | ✅ |

## Conclusion

The current setup with 3 active workflows is causing deployment races and unpredictable behavior. Each workflow has unique features that should be consolidated into a single, comprehensive deployment workflow.

[[Home]] | [[Deployment-Guide]] | [[GitHub-Actions-Details]]