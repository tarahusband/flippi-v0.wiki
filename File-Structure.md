# File Structure Guide - Product Owner Perspective

*Understanding what each folder does and why it matters for business operations*

## 🏗️ Core Application Structure

### `/backend/` - The Engine Room
**Business Impact**: This is where all user-facing functionality lives
- **`server.js`** - Main application server (the heart of Flippi)
- **`routes/`** - API endpoints that power the mobile app and web interface
- **`services/`** - Business logic for price scanning, user management, authentication
- **`database/`** - Data storage and retrieval logic
- **`middleware/`** - Security and authentication layers
- **`models/`** - Data structure definitions

### `/mobile-app/` - User Interface
**Business Impact**: This is what customers actually see and use
- **`src/`** - React Native code for the mobile app
- **`web/`** - Web version of the app (accessible via browser)
- **`public/`** - Static assets (images, icons, legal pages)

### `/growth-backend/` - Marketing Engine
**Business Impact**: Powers our content marketing and SEO strategy
- **`growth/`** - Reddit monitoring and content generation
- **`routes/`** - Marketing API endpoints
- **`database.js`** - Marketing data storage

### `/growth-ui/` - Marketing Website
**Business Impact**: The public-facing marketing site (blue.flippi.ai/story)
- **`index.html`** - Marketing site homepage
- **`assets/`** - Marketing site styling and JavaScript

## 🔧 Infrastructure & DevOps

### `/scripts/` - Automation Hub
**Business Impact**: Reduces manual work and deployment errors
- **160+ scripts** for deployment, nginx configuration, troubleshooting
- **Critical for**: Zero-downtime deployments, server management, issue resolution

### `/.github/workflows/` - Automated Deployment
**Business Impact**: Ensures consistent, reliable deployments
- **`deploy-develop-oauth.yml`** - Deploys to blue.flippi.ai (development)
- **`deploy-staging.yml`** - Deploys to green.flippi.ai (testing)
- **`deploy-production.yml`** - Deploys to app.flippi.ai (live users)

### `/infra-nginx/` - Web Server Configuration ⭐ **RECOMMENDED**
**Business Impact**: Controls how users access the application
- **`sites/`** - Nginx configurations for each environment
- **`deploy-nginx.sh`** - Automated nginx deployment script
- **`restore-nginx.sh`** - Emergency rollback capability

### `/deployment/` - Docker Configuration (Legacy)
**Business Impact**: Alternative deployment method (currently unused)
- **`docker-compose.yml`** - Docker setup for production
- **`docker-compose-new.yml`** - Updated Docker configuration
- **`nginx.conf`** - Nginx config for Docker deployment
- **Status**: Legacy - not used in current PM2-based deployment

### `/bin/` - Development Tools
**Business Impact**: Improves developer productivity
- **`claude-boot.sh`** - AI assistant initialization script
- **Purpose**: Ensures proper project context for AI development sessions

## 📊 Data & Analytics

### `/data/` - User Data Storage
**Business Impact**: Contains valuable user feedback and usage data
- **`feedback.db`** - SQLite database with user feedback
- **Critical for**: Product improvements, user satisfaction tracking

### `/backend/data/` - Application Data
**Business Impact**: Contains pricing data and business logic
- **JSON files** with pricing algorithms and market data

## 🧪 Testing & Quality Assurance

### `/test/` - Single Test File
**Business Impact**: Ensures core functionality works correctly
- **`test-visual-replica-detection.js`** - Tests AI image analysis accuracy

### `/tests/` - Test Suite
**Business Impact**: Prevents regressions and deployment failures
- **`test-oauth.js`** - Google OAuth login testing
- **`test-fotoflip-luxe.js`** - Premium photo processing testing
- **`test-growth-routes.js`** - Marketing site route testing
- **`nginx-growth-routes.test.sh`** - Nginx configuration validation

## 📁 Legacy & Archive Directories

### `/frontend/` - Unused React App
**Business Impact**: Dead code taking up space
- **Status**: Legacy - replaced by `/mobile-app/`
- **Recommendation**: DELETE - not used in current architecture

### `/shared/` - Empty Directory
**Business Impact**: Confusing empty directory
- **Status**: Empty - no files
- **Recommendation**: DELETE - serves no purpose

### `/price-scanner-app/` - Nested Empty Directory
**Business Impact**: Confusing nested structure
- **Status**: Empty nested directory
- **Recommendation**: DELETE - redundant nesting

## 📚 Documentation & Knowledge

### `/wiki-content/` & `/wiki-repo/` - Team Knowledge Base
**Business Impact**: Reduces onboarding time and prevents knowledge loss
- **40+ documentation files** covering processes, troubleshooting, architecture
- **Critical for**: Team efficiency, incident response, knowledge transfer

### `/docs/` - Technical Documentation
**Business Impact**: Enables faster development and fewer bugs
- **95+ technical documents** including API specs, deployment guides, troubleshooting

## 🚨 Critical Issues Identified

### 1. **Nginx Configuration Chaos**
**Problem**: Multiple nginx configurations competing with each other
- **`/nginx/`** - Old nginx configs (5 files)
- **`/nginx-configs/`** - Duplicate configs (5 files)  
- **`/nginx-templates/`** - Template configs (3 files)
- **`/infra-nginx/`** - New centralized approach (3 files)

**Business Impact**: Deployment failures, OAuth login issues, user access problems

### 2. **Growth Service Fragmentation**
**Problem**: Growth/marketing code scattered across multiple locations
- **`/growth-backend/`** - Active growth service
- **`/growth-ui/`** - Marketing website
- **`/Growth-Archive/`** - Old growth code (should be removed)
- **`/growth-service/`** - Duplicate growth service
- **`/backend/growth/`** - Legacy growth code (should be removed)

**Business Impact**: Confusion, deployment conflicts, maintenance overhead

### 3. **Documentation Bloat**
**Problem**: Excessive documentation files with overlapping content
- **95+ files in `/docs/`**
- **40+ files in `/wiki-repo/`**
- **Multiple memory files** with similar content

**Business Impact**: Information overload, difficulty finding relevant docs

## 📋 Archive Recommendations

### 🗑️ **High Priority Archives**

#### Nginx Configuration Cleanup
```
DELETE: /nginx/ (5 files) - Use /infra-nginx/ instead
DELETE: /nginx-configs/ (5 files) - Duplicates of infra-nginx
DELETE: /nginx-templates/ (3 files) - Use infra-nginx templates
KEEP: /infra-nginx/ (centralized, well-documented)
```

#### Growth Service Cleanup
```
DELETE: /Growth-Archive/ (entire directory) - Old code
DELETE: /growth-service/ (entire directory) - Duplicate service
DELETE: /backend/growth/ (2 files) - Legacy code moved to growth-backend
KEEP: /growth-backend/ + /growth-ui/ (current active code)
```

#### Legacy Application Cleanup
```
DELETE: /frontend/ (entire directory) - Unused React app
DELETE: /shared/ (empty directory) - Serves no purpose
DELETE: /price-scanner-app/ (empty nested directory) - Confusing structure
DELETE: /deployment/ (3 files) - Docker configs not used in PM2 deployment
```

#### Test File Consolidation
```
CONSOLIDATE: /test/ + /tests/ into single /tests/ directory
KEEP: All test files (they prevent regressions)
ORGANIZE: Group by test type (oauth, growth, nginx, etc.)
```

#### Documentation Consolidation
```
ARCHIVE: /docs/ (keep only essential files)
CONSOLIDATE: Multiple memory files into single timeline
KEEP: /wiki-repo/ (well-organized knowledge base)
```

### 🗑️ **Medium Priority Archives**

#### Legacy Files
```
DELETE: /FlippiGitHub2/ - Old repository backup
DELETE: /flippigithub-clean/ - Cleanup attempt
DELETE: /price-scanner-app/ - Empty nested directory
DELETE: /frontend/ - Unused React app (using mobile-app instead)
```

#### Log Files
```
DELETE: *.log files (playclone.log, ralph.log, server.log, server2.log)
DELETE: /Troubleshooting screenshots/ (5 PNG files)
```

#### Trigger Files
```
DELETE: TRIGGER_*.md files (deployment triggers)
DELETE: OAUTH_*.md files (OAuth status files)
DELETE: *_STATUS.md files (status files)
```

## 🎯 **Immediate Action Items**

### 1. **Fix Nginx Workflow Conflicts**
- **Consolidate** all nginx configs into `/infra-nginx/`
- **Update** GitHub Actions workflows to use only `/infra-nginx/`
- **Remove** competing nginx directories

### 2. **Clean Growth Service**
- **Archive** `/Growth-Archive/` and `/growth-service/`
- **Remove** `/backend/growth/` legacy code
- **Document** the single growth service architecture

### 3. **Documentation Audit**
- **Merge** duplicate memory files
- **Archive** outdated documentation
- **Create** single source of truth for each topic

## 💡 **Business Benefits of Cleanup**

1. **Faster Deployments** - No more nginx conflicts
2. **Reduced Maintenance** - Single growth service to manage
3. **Better Team Efficiency** - Clear documentation structure
4. **Lower Risk** - Fewer moving parts to break
5. **Easier Onboarding** - New team members can find information quickly

---

*This cleanup will transform Flippi from a complex, fragmented codebase into a clean, maintainable system that scales with business growth.*
