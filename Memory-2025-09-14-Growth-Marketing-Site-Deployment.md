# Memory: Growth Marketing Site Deployment - September 14, 2025

## Summary
Worked on deploying a standalone growth marketing site to blue.flippi.ai/story. Removed Growth dashboard from main app and created public-facing marketing pages.

## Key Actions

### 1. Removed Growth Dashboard from Main App
- Removed Growth button and GrowthDashboard component
- Added Blog button that connects to growth content
- Blog page initially tried to use localhost:3003 (only works locally)

### 2. Created Standalone Growth Service
- Main file: `growth.js` runs on port 3003
- Created `growth-service/` directory with:
  - `package.json` for dependencies
  - `start.sh` script to run service
- Fixed database path warnings

### 3. Built Marketing Site UI
- Created public marketing pages in `growth-ui/public/`
  - Homepage with blog post grid
  - Individual blog post pages
  - Professional design with gradients and CTAs
- Changed route from `/blog` to `/story` per user request
- Marketing site title: "Flippi Story"

### 4. DevOps Configuration
- Created `deploy-growth-service.sh` deployment script
- Created GitHub Actions workflow `deploy-develop-with-growth.yml`
- Configured nginx to proxy:
  - `/story` → localhost:3003 (marketing site)
  - `/api/growth` → localhost:3003 (API)
  - `/growth` → localhost:3003 (admin dashboard)

### 5. Deployment Issues Encountered
- Initial deployment workflow had wrong server IP (157.245.142.145 instead of 137.184.24.201)
- Growth API endpoints work (integrated into main backend)
- Marketing site at `/story` still shows main app (nginx not configured yet)
- Growth service not running as standalone on blue server

## Technical Details

### Growth Service Architecture
```
growth.js                    # Express server on port 3003
growth-ui/
├── public/                  # Marketing site pages
│   ├── index.html          # Homepage
│   └── blog-post.html      # Post template
├── assets/
│   ├── public-style.css    # Marketing styles
│   └── public-script.js    # Client JS
└── index.html              # Admin dashboard
```

### Routes Configuration
- `/story` - Public marketing homepage
- `/story/:id` - Individual blog posts
- `/api/growth/*` - API endpoints
- `/growth` - Admin dashboard

### Environment Variables Needed
- `OPENAI_API_KEY` - For AI content generation
- `FEEDBACK_DB_PATH` - Database location
- `GROWTH_PORT` - Service port (3003)

## Current Status

### ✅ Completed
- Growth service code deployed to GitHub
- Main app updated (Blog button works)
- Growth API endpoints accessible
- DevOps scripts created

### ❌ Pending
- Growth service not running on blue server
- Nginx configuration not applied
- `/story` route still serves main app
- OPENAI_API_KEY needs to be added to GitHub Secrets

## Deployment Commands

```bash
# Local testing
cd growth-service
./start.sh

# Access locally
http://localhost:3003/story

# Deployment (automatic via GitHub Actions)
git push origin develop
```

## Important Notes

1. **GitHub Workflow Restrictions** - Cannot modify .github/workflows/ files via OAuth/API
2. **Two-part System**:
   - Main backend has growth API routes integrated
   - Standalone growth service needed for marketing site
3. **Blog vs Story** - Changed from `/blog` to `/story` for branding

## Next Steps

1. Ensure growth service starts on blue server with PM2
2. Apply nginx configuration to proxy `/story`
3. Add OPENAI_API_KEY to GitHub Secrets
4. Verify marketing site accessible at https://blue.flippi.ai/story

## Session End Note
User indicated autocompact was approaching. Marketing site deployment in progress but not yet fully functional on blue environment.

[[Home]] | [[Growth-Platform]] | [[Deployment-Guide]]