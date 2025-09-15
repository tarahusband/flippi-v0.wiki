# Memory: Backend 502 Issues - September 15, 2025

## Summary
Backend returning 502 errors preventing blue.flippi.ai from loading. Multiple issues found with OAuth routes, PM2 configuration, and environment variables.

## Root Causes Identified

### 1. Missing Auth Routes (server.js:891)
- OAuth routes were never imported in server.js
- Added: `const authRoutes = require('./routes/auth'); app.use('/', authRoutes);`

### 2. OPENAI_API_KEY Not Configured
- Backend exits if missing (server.js:61): `process.exit(1)`
- apply-oauth-credentials.sh:24-26 - Script exited early if OAuth existed, never adding OPENAI_API_KEY
- Fixed to check/add OPENAI_API_KEY separately

### 3. PM2 Configuration Issues
- Workflow used invalid flag: `pm2 start backend/server.js --env-file /var/www/shared/.env`
- PM2 doesn't have --env-file flag
- ecosystem.config.js:7-13 missing OPENAI_API_KEY in env section

### 4. Wrong Growth Service Port
- nginx config routing /story to port 3002 instead of 3003
- Fixed in infra-nginx/sites/flippi-blue.conf:73-75

## Environment Setup
- Server: 137.184.24.201 (new server from September migration)
- Shared env: `/var/www/shared/.env`
- Backend expects: `../../shared/.env` relative path (server.js:16)
- PM2 process name: `dev-backend`

## Alternative Approach Found
Other engineer's workflow uses:
- Self-hosted runner on blue server
- PM2 env variables: `pm2 set GOOGLE_CLIENT_ID "$GOOGLE_CLIENT_ID"`
- ecosystem.config.js for PM2 startup
- No shared .env file dependency

## Current Status
- Multiple fixes applied
- Deployment running with corrected PM2 configuration
- Using ecosystem.config.js with OPENAI_API_KEY

## Lessons Learned
1. Check all required environment variables in ecosystem.config.js
2. Verify auth routes are imported
3. Don't assume PM2 flags exist - check documentation
4. Early exit conditions in scripts can skip critical updates

[[Home]] | [[Deployment-Guide]] | [[Troubleshooting]]