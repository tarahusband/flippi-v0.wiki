# Growth Marketing Site

## Overview

The Growth Marketing Site is a public-facing blog platform accessible at `/story` that showcases Flippi's expertise in valuations and reselling. It serves as both a content marketing tool and SEO driver.

## Architecture

### Standalone Service
- **Port**: 3003 (separate from main app on 3002)
- **Process**: PM2-managed Express server
- **Entry**: `growth.js` in project root
- **UI**: Static pages in `growth-ui/public/`

### Directory Structure
```
growth-ui/
├── public/                  # Marketing site pages
│   ├── index.html          # Homepage with blog grid
│   └── blog-post.html      # Individual post template
├── assets/
│   ├── public-style.css    # Marketing site styles
│   └── public-script.js    # Client-side JavaScript
└── index.html              # Admin dashboard
```

## Routes

### Public Routes
- `/story` - Marketing homepage with blog grid
- `/story/:id` - Individual blog post pages
- `/assets/*` - Static assets (CSS, JS, images)

### Admin Routes
- `/growth` - Admin dashboard
- `/growth/questions` - Reddit question manager
- `/api/growth/*` - API endpoints

## Deployment

### GitHub Actions Workflow
The `deploy-develop-with-growth.yml` workflow handles:
1. Main app deployment
2. Growth service deployment
3. Nginx configuration
4. Service verification

### Manual Deployment
```bash
# On server
cd /var/www/blue.flippi.ai
chmod +x scripts/deploy-growth-service.sh
./scripts/deploy-growth-service.sh
```

### Environment Variables
```bash
GROWTH_PORT=3003
FEEDBACK_DB_PATH=./data/feedback.db
OPENAI_API_KEY=sk-...
ENABLE_REDDIT_AUTOMATION=false
```

## Nginx Configuration

The growth service requires nginx proxy configuration:

```nginx
# Marketing Site
location /story {
    proxy_pass http://localhost:3003;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

# API Endpoints
location /api/growth {
    proxy_pass http://localhost:3003;
    # Same headers as above
}

# Admin Dashboard
location /growth {
    proxy_pass http://localhost:3003;
    # Same headers as above
}
```

## Content Management

### Blog Posts
- Stored in SQLite database (`valuations` table)
- Generated from Reddit questions or created manually
- SEO-optimized with meta descriptions
- Shareable URLs with slugs

### Content Types
1. **Valuation Guides** - Item-specific pricing insights
2. **Market Trends** - Industry analysis and predictions
3. **Selling Tips** - Platform-specific strategies
4. **Authentication Guides** - How to spot fakes

## Design & UX

### Visual Design
- Gradient hero sections (purple to blue)
- Card-based blog grid layout
- Responsive design for all devices
- Professional typography and spacing

### User Flow
1. Land on `/story` homepage
2. Browse blog posts or search
3. Read individual posts
4. CTA to try Flippi app
5. Convert to app user

## Troubleshooting

### Service Not Starting
```bash
# Check PM2 status
pm2 status growth-service

# View logs
pm2 logs growth-service --lines 50

# Restart service
pm2 restart growth-service
```

### Routes Not Working
1. Verify nginx configuration is applied
2. Check if port 3003 is listening
3. Test direct access: `curl http://localhost:3003/story`
4. Review nginx error logs

### Database Issues
```bash
# Check database path
ls -la /var/www/blue.flippi.ai/data/feedback.db

# Fix permissions
chmod 664 data/feedback.db
chown www-data:www-data data/feedback.db
```

## Performance

### Optimization
- Static asset caching headers
- Gzip compression enabled
- Minimal JavaScript for fast loads
- Lazy loading for images

### Monitoring
- PM2 metrics for process health
- Nginx access logs for traffic
- Google Analytics for user behavior
- Search Console for SEO performance

## Future Enhancements

### Planned Features
- Newsletter signup integration
- Social media sharing buttons
- Related posts recommendations
- Author profiles and bios
- Comment system for engagement

### Technical Improvements
- CDN integration for assets
- Redis caching for content
- A/B testing framework
- Advanced analytics tracking

## Related Documentation

- [[Growth-Platform]] - Full growth system overview
- [[Deployment-Guide]] - General deployment procedures
- [[PM2-Process-Management]] - Process management details
- [[Nginx-Configuration]] - Server configuration

[[Home]] | [[Admin Dashboard]] | [[Development-Workflow]]