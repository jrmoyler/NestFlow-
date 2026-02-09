# NestFlow - Deployment Guide

## Live Application

**Production URL:** [https://nest-flow.vercel.app](https://nest-flow.vercel.app)

## Deployment Platforms

NestFlow is configured for multiple deployment platforms. Choose the one that best fits your needs:

### 1. Vercel (Recommended)

Vercel provides the best experience for Vite applications with automatic deployments.

**Setup:**
1. Install Vercel CLI: `npm install -g vercel`
2. Login: `vercel login`
3. Deploy: `vercel`
4. For production: `vercel --prod`

**Configuration:** `vercel.json`

**Features:**
- Automatic HTTPS
- Global CDN
- Preview deployments for pull requests
- Instant rollbacks
- Environment variable management

### 2. Netlify

Netlify is another excellent option with similar features.

**Setup:**
1. Install Netlify CLI: `npm install -g netlify-cli`
2. Login: `netlify login`
3. Deploy: `netlify deploy`
4. For production: `netlify deploy --prod`

**Configuration:** `netlify.toml`

**Features:**
- Automatic HTTPS
- Global CDN
- Branch deployments
- Form handling
- Serverless functions support

### 3. GitHub Pages

For simple static hosting directly from your repository.

**Setup:**
1. Update `vite.config.ts` base path to match your repo name
2. Build: `npm run build`
3. Deploy to `gh-pages` branch:
   ```bash
   npm install -g gh-pages
   gh-pages -d dist
   ```

### 4. Cloudflare Pages

Fast global deployment with Cloudflare's edge network.

**Setup:**
1. Connect your GitHub repository at [pages.cloudflare.com](https://pages.cloudflare.com)
2. Set build command: `npm run build`
3. Set output directory: `dist`
4. Deploy

## Environment Variables

If deploying with backend integration, configure these environment variables:

```env
VITE_API_URL=https://your-api-url.com
VITE_GEMINI_API_KEY=your-gemini-api-key
VITE_SOCKET_URL=wss://your-websocket-url.com
```

**Note:** Environment variables in Vite must be prefixed with `VITE_` to be accessible in the client.

## CI/CD Pipeline

### GitHub Actions (Optional)

Create `.github/workflows/deploy.yml` for automatic deployments:

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

## Build Output

- **Output Directory:** `dist/`
- **Build Command:** `npm run build`
- **Dev Command:** `npm run dev`
- **Preview Command:** `npm run preview`

## Performance Optimization

The production build includes:
- ✅ Code splitting
- ✅ Tree shaking
- ✅ Minification
- ✅ Asset optimization
- ✅ Modern ES2022 output

## Monitoring

Consider adding these services for production monitoring:
- **Error Tracking:** Sentry, Rollbar
- **Analytics:** Google Analytics, Plausible
- **Performance:** Lighthouse CI, WebPageTest
- **Uptime:** UptimeRobot, Pingdom

## Custom Domain

### Vercel
1. Go to project settings
2. Add your domain under "Domains"
3. Update DNS records as instructed

### Netlify
1. Go to site settings
2. Add custom domain
3. Update DNS records (A record or CNAME)

## Troubleshooting

### Build Fails
- Check Node version (requires Node 18+)
- Verify all dependencies: `npm install`
- Clear cache: `rm -rf node_modules dist && npm install`

### Routing Issues
- Ensure redirects are configured for SPA routing
- Check `vercel.json` or `netlify.toml` rewrites

### Environment Variables Not Working
- Ensure variables are prefixed with `VITE_`
- Rebuild after adding new variables
- Check platform-specific env var settings

## Support

For deployment issues:
- Vercel: [vercel.com/docs](https://vercel.com/docs)
- Netlify: [docs.netlify.com](https://docs.netlify.com)
- Vite: [vitejs.dev/guide](https://vitejs.dev/guide)
