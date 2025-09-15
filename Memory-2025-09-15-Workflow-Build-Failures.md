# Memory: Workflow Build Failures - September 15, 2025

## Summary
Blue.flippi.ai showing "Loading flippi.ai..." due to failed builds. Multiple attempts to fix workflow created more issues.

## Root Cause
Build succeeds but files disappear because workflow changes directory mid-process.

### Key Issue Found
- Build runs in `/var/www/blue.flippi.ai/mobile-app`
- Creates files in `dist/` 
- Line 161: `cd /var/www/blue.flippi.ai` changes directory
- All subsequent dist/ references point to wrong location
- Files "disappear" - they're in mobile-app/dist but workflow looks in root/dist

## Failed Attempts (What NOT to do)
1. Added complex diagnostics - created syntax errors
2. Created fallback HTML - wrong approach 
3. Multiple heredoc attempts - YAML syntax failures
4. Added/removed retry logic - circular changes
5. Changed build commands without understanding issue

## Errors Introduced
- Heredoc syntax: `<<EOF` breaks YAML 
- JSON syntax in YAML: `permissions: {contents: read}`
- Duplicate nginx configuration sections
- Variable expansion issues with quoted heredocs

## Final Solution
Replaced entire workflow with clean version that:
- Stays in correct directory during build
- Uses `npm ci` instead of `npm install`
- No complex diagnostics
- Simple printf instead of heredoc
- Proper YAML syntax

## Lessons Learned
1. **Identify root cause first** - Build worked, directory context was wrong
2. **Don't add complexity** - Simple workflows are better
3. **Test syntax before pushing** - YAML is strict
4. **One change at a time** - Not multiple "fixes"
5. **Read logs carefully** - Build succeeded, files existed

## Working Workflow Structure
```yaml
name: Deploy Development (OAuth + Clean + Growth)
on:
  push:
    branches: [develop]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: blue-deployment-${{ github.ref }}
  cancel-in-progress: false
```

Key: Build in mobile-app, stay there for file operations, use absolute paths for PM2.

[[Home]] | [[Deployment-Guide]] | [[Troubleshooting]]