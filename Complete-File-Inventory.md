# Complete File Inventory - Flippi.ai Repository

*Every file in the repository with its purpose and contents*

## 📁 Root Level Files

### Core Application Files
- **`README.md`** - Main project documentation, deployment guide, feature overview
- **`ARCHITECTURE.md`** - System architecture, tech stack, deployment pipeline
- **`CLAUDE.md`** - AI assistant behavior directives and project rules
- **`package.json`** - Root package configuration and scripts
- **`package-lock.json`** - Dependency lock file
- **`LICENSE`** - Software license

### Entry Points
- **`growth.js`** - Standalone growth/marketing service (port 3003)
- **`ecosystem.config.js`** - PM2 process configuration
- **`ecosystem.config.complete.js`** - Complete PM2 configuration

### Deployment & DevOps
- **`deploy-to-blue.sh`** - Manual deployment script to blue environment
- **`check_server.sh`** - Server health check script
- **`staging-workflow.yml`** - Staging deployment workflow

### Status & Memory Files
- **`current-status.md`** - Current project status
- **`fixes-needed.md`** - Known issues requiring fixes
- **`MEMORY-2025-09-03-DEPLOYMENT-FIXES.md`** - Deployment fix memory
- **`LESSONS-LEARNED.md`** - Project lessons learned

### Incident & Release Management
- **`INCIDENT-REPORT-2025-08-18.md`** - Production incident report
- **`CRITICAL-SNAPSHOT-RELEASE-006.md`** - Release documentation
- **`RELEASE_NOTES_PRODUCTION.md`** - Production release notes
- **`REGRESSION_TEST_REPORT.md`** - Test results documentation

### Feature Completion Reports
- **`PLAYCLONE_COMPLETE.md`** - PlayClone feature completion
- **`PLAYCLONE_FINAL_SUMMARY.md`** - PlayClone final summary
- **`PLAYCLONE_SESSION_SUMMARY.md`** - PlayClone session summary
- **`PLAYCLONE_TEST_REPORT.md`** - PlayClone test results
- **`RALPH_COMPLETE.md`** - Ralph feature completion
- **`RALPH_FINAL_SUMMARY.md`** - Ralph final summary
- **`RALPH_SESSION_SUMMARY_2025-09-02.md`** - Ralph session summary
- **`RALPH_SESSION_SUMMARY.md`** - Ralph session summary

### Deployment Triggers & Status
- **`DEPLOYMENT_TRIGGER.txt`** - Deployment trigger file
- **`deployment-test.txt`** - Deployment test file
- **`OAUTH_STAGING_STATUS.md`** - OAuth staging status
- **`OAUTH_TEST_RESULTS.md`** - OAuth test results
- **`OAUTH_TEST_TRIGGER.md`** - OAuth test trigger
- **`OAUTH_WORKFLOW_MISMATCH.md`** - OAuth workflow mismatch
- **`PRODUCTION_OAUTH_DEPLOYMENT.md`** - Production OAuth deployment
- **`PRODUCTION_OAUTH_READY.md`** - Production OAuth ready status
- **`STAGING_OAUTH_FIX_TRIGGER.md`** - Staging OAuth fix trigger
- **`STAGING_OAUTH_MANUAL_FIX.md`** - Staging OAuth manual fix

### Workflow & Process Files
- **`UPDATE_WORKFLOW.md`** - Workflow update documentation
- **`URGENT-FIX-LEGAL-PAGES.md`** - Urgent legal pages fix
- **`URGENT-FIX-NGINX.md`** - Urgent nginx fix
- **`TRIGGER_DEPLOYMENT.md`** - Deployment trigger
- **`TRIGGER_OAUTH_DEBUG_LOG.md`** - OAuth debug log trigger
- **`TRIGGER_OAUTH_DEPLOYMENT.md`** - OAuth deployment trigger
- **`TRIGGER_STAGING_OAUTH_FIX.md`** - Staging OAuth fix trigger

### GitHub & Issue Management
- **`github_issue_about_page.md`** - GitHub issue about page
- **`github_issue_mission_modal.md`** - GitHub issue mission modal
- **`issue-75.md`** - Specific issue documentation
- **`issues-summary.csv`** - Issues summary CSV
- **`create-issue-75.sh`** - Issue creation script

### Product & Launch
- **`product-hunt-launch.md`** - Product Hunt launch documentation
- **`FOTOFLIP-DEPLOYMENT-CHECKLIST.md`** - FotoFlip deployment checklist
- **`DEVOPS-RELEASE-CHECKLIST.md`** - DevOps release checklist

### Log Files
- **`playclone.log`** - PlayClone execution log
- **`ralph.log`** - Ralph execution log
- **`release-002-rollback-info.txt`** - Release rollback information

### Test Files
- **`test-chrome-debug.html`** - Chrome debugging test
- **`test-chrome.html`** - Chrome test
- **`test-fotoflip-integration.js`** - FotoFlip integration test
- **`test-growth.js`** - Growth service test
- **`test-image-extraction.js`** - Image extraction test
- **`test-reddit-api.js`** - Reddit API test

### Third Party
- **`THIRD-PARTY-LICENSES.md`** - Third party license information

### Change Log
- **`CHANGELOG.md`** - Project change log

## 📁 Backend Directory (`/backend/`)

### Core Server Files
- **`server.js`** - Main Express.js server (1076 lines) - Core API server
- **`server.js.backup`** - Backup of main server file
- **`server-minimal-safe.js`** - Minimal safe server version
- **`server-with-auth.js`** - Server with authentication enabled
- **`database.js`** - Database initialization and schema setup

### Configuration & Setup
- **`package.json`** - Backend dependencies and scripts
- **`package-lock.json`** - Backend dependency lock file
- **`Dockerfile`** - Docker configuration for backend
- **`requirements.txt`** - Python requirements (legacy)
- **`setup-oauth-env.js`** - OAuth environment setup
- **`setupLegalPages.js`** - Legal pages setup script

### Documentation
- **`README.md`** - Backend documentation and API guide
- **`API.md`** - API endpoint documentation
- **`README-API-KEY.md`** - API key setup instructions
- **`TESTING.md`** - Backend testing documentation
- **`BACKEND_TEST_PLAN.md`** - Comprehensive backend test plan
- **`BACKEND_TEST_PLAN_V01.md`** - Simplified backend test plan v0.1

### Log Files
- **`server.log`** - Server execution log
- **`server2.log`** - Secondary server log

### Data Files
- **`data/sample-valuation.json`** - Sample valuation data for testing

### Database Files
- **`database/automationSchema.js`** - Automation database schema
- **`database/valuationSchema.js`** - Valuation database schema

### Middleware Files
- **`middleware/bodyParser.js`** - Request body parsing middleware
- **`middleware/security.js`** - Security middleware

### Models
- **`models/`** - Data model definitions (1 file)

### Routes (21 files)
- **`routes/auth.js`** - Authentication routes
- **`routes/payment.js`** - Payment processing routes
- **`routes/analytics.js`** - Analytics routes
- **`routes/admin.js`** - Admin dashboard routes
- **`routes/feedback.js`** - User feedback routes
- **`routes/deploy.js`** - Deployment routes
- **`routes/growth.js`** - Growth service routes (legacy)
- **`routes/growthAdmin.js`** - Growth admin routes (legacy)
- **`routes/growthAnalytics.js`** - Growth analytics routes (legacy)
- **`routes/analyticsExport.js`** - Analytics export routes (legacy)
- **`routes/automation.js`** - Automation routes (legacy)
- **`routes/automationAdmin.js`** - Automation admin routes (legacy)
- **`routes/automationDashboard.js`** - Automation dashboard routes (legacy)
- **And 8 more route files...**

### Services (10 files)
- **`services/`** - Business logic services (10 files)

### Scripts
- **`scripts/`** - Backend utility scripts (2 files)

### Utils
- **`utils/`** - Utility functions (2 files)

### Growth (Legacy)
- **`growth/`** - Legacy growth service files (2 files)

### Migrations
- **`migrations/`** - Database migration files (1 file)

### Automation
- **`startAutomation.js`** - Automation startup script

## 📁 Mobile App Directory (`/mobile-app/`)

### Core Application Files
- **`App.js`** - Main React Native application (150+ lines)
- **`App.fallback.js`** - Fallback app version
- **`package.json`** - Frontend dependencies and scripts
- **`app.json`** - Expo app configuration
- **`Dockerfile`** - Docker configuration for frontend

### Documentation
- **`README.md`** - Mobile app documentation
- **`FRONTEND_TEST_PLAN.md`** - Frontend test plan
- **`FRONTEND_TEST_PLAN_V01.md`** - Simplified frontend test plan
- **`BRANDING_IMPLEMENTATION.md`** - Branding implementation guide

### Configuration
- **`.gitignore`** - Git ignore rules for mobile app
- **`index.web.js`** - Web entry point
- **`web-styles.css`** - Web-specific styles

### Components
- **`components/`** - React components (multiple files)

### Screens
- **`screens/`** - App screens (multiple files)

### Services
- **`services/`** - Frontend services (multiple files)

### Theme
- **`theme/`** - Brand colors and styling (multiple files)

### Assets
- **`assets/`** - Images, fonts, and static assets

### Licenses
- **`licenses/README.md`** - License information

### Build Output
- **`dist/`** - Built web application (generated)

## 📁 Growth Service Directories

### Active Growth Service
- **`growth-backend/`** - Current growth service backend
  - **`growth/contentGenerator.js`** - AI content generation
  - **`database.js`** - Growth service database
  - **`utils/logger.js`** - Growth service logging

- **`growth-ui/`** - Marketing website
  - **`index.html`** - Marketing site homepage
  - **`assets/`** - Marketing site assets (4 files)
  - **`public/`** - Public marketing assets (2 files)

### Legacy Growth Services (Archive Candidates)
- **`Growth-Archive/`** - Old growth code (entire directory)
- **`growth-service/`** - Duplicate growth service (3 files)

## 📁 Infrastructure & DevOps

### Scripts Directory (`/scripts/` - 160 files)
**Categories of scripts:**
- **Deployment Scripts** - Server deployment automation
- **Nginx Scripts** - Web server configuration
- **OAuth Scripts** - Authentication setup
- **Growth Scripts** - Marketing service management
- **Testing Scripts** - Automated testing
- **Maintenance Scripts** - Server maintenance
- **Troubleshooting Scripts** - Issue resolution

### GitHub Actions (`/.github/workflows/`)
- **`deploy-develop-oauth.yml`** - Development deployment with OAuth
- **`deploy-develop-clean.yml`** - Clean development deployment
- **`deploy-develop-fixed.yml.disabled`** - Disabled deployment workflow
- **`deploy-develop.yml.disabled`** - Disabled deployment workflow

### Nginx Configurations (Multiple Directories)
- **`/nginx/`** - Legacy nginx configs (5 files)
- **`/nginx-configs/`** - Duplicate nginx configs (5 files)
- **`/nginx-templates/`** - Nginx templates (3 files)
- **`/infra-nginx/`** - **RECOMMENDED** nginx management (6 files)

### Deployment Configuration
- **`/deployment/`** - Docker deployment configs (3 files)
  - **`docker-compose.yml`** - Docker compose configuration
  - **`docker-compose-new.yml`** - Updated Docker compose
  - **`nginx.conf`** - Docker nginx configuration

## 📁 Documentation Directories

### Wiki Content (`/wiki-content/` - 32 files)
**Complete documentation set including:**
- **`Home.md`** - Wiki homepage
- **`_Sidebar.md`** - Navigation structure
- **`Architecture.md`** - System architecture
- **`API-Documentation.md`** - API reference
- **`Deployment-Guide.md`** - Deployment instructions
- **`Working-with-Claude.md`** - AI assistant guide
- **`Growth-Platform.md`** - Growth service documentation
- **`Tech-Stack.md`** - Technology overview
- **`Troubleshooting.md`** - Issue resolution guide
- **And 23 more documentation files...**

### Wiki Repository (`/wiki-repo/` - 42 files)
**Mirror of wiki content ready for GitHub upload:**
- Same structure as `/wiki-content/`
- Includes additional memory and audit files
- Ready for push to GitHub wiki

### Technical Documentation (`/docs/` - 95 files)
**Comprehensive technical documentation:**
- **`TECHNICAL-GUIDE.md`** - Complete technical guide
- **`DOCUMENTATION-INDEX.md`** - Documentation index
- **`DEVELOPMENT-GUIDE.md`** - Development instructions
- **Multiple ticket and issue files**
- **Troubleshooting guides**
- **API documentation**
- **And 90+ more technical files...**

## 📁 Testing & Quality Assurance

### Test Directories
- **`/test/`** - Single test file
  - **`test-visual-replica-detection.js`** - AI image analysis testing

- **`/tests/`** - Test suite (4 files)
  - **`test-oauth.js`** - OAuth login testing
  - **`test-fotoflip-luxe.js`** - Premium photo processing testing
  - **`test-growth-routes.js`** - Marketing site route testing
  - **`nginx-growth-routes.test.sh`** - Nginx configuration validation

## 📁 Data & Analytics

### Data Storage
- **`/data/feedback.db`** - SQLite database with user feedback
- **`/backend/data/sample-valuation.json`** - Sample valuation data

## 📁 Legacy & Archive Candidates

### Empty/Unused Directories
- **`/shared/`** - Empty directory (DELETE)
- **`/price-scanner-app/`** - Empty nested directory (DELETE)
- **`/frontend/`** - Unused React app (DELETE)

### Legacy Repository Backups
- **`/FlippiGitHub2/`** - Old repository backup (DELETE)
- **`/flippigithub-clean/`** - Cleanup attempt (DELETE)

### Troubleshooting Assets
- **`/Troubleshooting screenshots/`** - Debug screenshots (5 PNG files)

### Ticket Management
- **`/tickets/`** - Ticket documentation (1 file)

## 📁 Development Tools

### Bin Directory
- **`/bin/claude-boot.sh`** - AI assistant initialization script

## 📊 File Count Summary

| Directory | File Count | Status |
|-----------|------------|--------|
| Root Level | 50+ files | Active |
| `/backend/` | 50+ files | Active |
| `/mobile-app/` | 80+ files | Active |
| `/scripts/` | 160 files | Active |
| `/wiki-content/` | 32 files | Active |
| `/wiki-repo/` | 42 files | Active |
| `/docs/` | 95 files | Active |
| `/nginx/` | 5 files | **ARCHIVE** |
| `/nginx-configs/` | 5 files | **ARCHIVE** |
| `/nginx-templates/` | 3 files | **ARCHIVE** |
| `/deployment/` | 3 files | **ARCHIVE** |
| `/Growth-Archive/` | Multiple | **ARCHIVE** |
| `/growth-service/` | 3 files | **ARCHIVE** |
| `/frontend/` | 3 files | **ARCHIVE** |
| `/shared/` | 0 files | **DELETE** |
| `/price-scanner-app/` | 0 files | **DELETE** |

## 🎯 Archive Recommendations

### **High Priority Archives** (Immediate)
1. **Nginx Chaos** - Consolidate to `/infra-nginx/` only
2. **Growth Service Duplicates** - Keep only `/growth-backend/` + `/growth-ui/`
3. **Legacy Docker Configs** - Remove `/deployment/` directory
4. **Unused React App** - Remove `/frontend/` directory
5. **Empty Directories** - Remove `/shared/` and `/price-scanner-app/`

### **Medium Priority Archives** (Next Phase)
1. **Documentation Consolidation** - Merge duplicate docs
2. **Memory File Consolidation** - Create single timeline
3. **Legacy Repository Backups** - Remove old backups

### **Keep & Organize** (Active)
1. **Core Application** - `/backend/`, `/mobile-app/`
2. **Active Growth Service** - `/growth-backend/`, `/growth-ui/`
3. **Infrastructure** - `/scripts/`, `/infra-nginx/`, `/.github/workflows/`
4. **Documentation** - `/wiki-repo/` (single source of truth)
5. **Testing** - Consolidate `/test/` + `/tests/` into single directory

---

*This inventory represents every file in the Flippi.ai repository with business impact analysis and cleanup recommendations.*
