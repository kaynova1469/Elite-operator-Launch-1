# Elite Operator Protocol — Cloudflare Pages Deployment

Landing page for **Elite Operator Protocol** by Dr. Raymond Bayor, ready for deployment on Cloudflare Pages.

## 🚀 Quick Deploy

### Method 1: Cloudflare Dashboard (Recommended)
1. Push this project to a Git repository (GitHub, GitLab, or Bitbucket)
2. Go to https://dash.cloudflare.com
3. Navigate to **Workers & Pages** → **Create application** → **Pages**
4. Connect your Git repository
5. Configure:
   - **Project name**: `elite-operator-protocol` (or your preference)
   - **Production branch**: `main`
   - **Build command**: Leave empty
   - **Build output directory**: `dist`
6. Click **Save and Deploy**
7. Your site will be live at `https://elite-operator-protocol.pages.dev`

### Method 2: Wrangler CLI (Direct Deploy)
```bash
# Install dependencies
npm install

# Login to Cloudflare
npx wrangler login

# Deploy
npm run deploy
```

## 📦 What's Included

### Main Site
- **`dist/index.html`** - Complete Elite Operator Protocol landing page with:
  - Paystack payment integration for course ($699) and strategy calls ($150)
  - Formspree form integrations
  - Responsive design with custom animations
  - All CSS and JavaScript embedded (no external dependencies except fonts and payment SDK)

### Configuration Files
- ✅ `wrangler.toml` - Cloudflare configuration
- ✅ `package.json` - Deployment scripts
- ✅ `.gitignore` - Git ignore rules
- ✅ `dist/_headers` - Security headers and caching rules
- ✅ `dist/_redirects` - URL redirect configuration

### CI/CD
- ✅ `.github/workflows/deploy.yml` - GitHub Actions for automatic deployment

## 🔧 Important Notes

### Payment Integration
The site uses **Paystack** (Ghana-based payments):
- Test public key is currently configured
- **Before going live**: Replace with production key in `index.html` (line 1384)
- Current prices: Course = 11,042 GHS (~$699 USD), Strategy Call = 2,370 GHS (~$150 USD)

### Form Integrations
The site uses **Formspree** for:
- Application form
- Newsletter signup
- Email list capture

Current endpoints are configured in the HTML. Forms will work immediately.

### External Dependencies
- Google Fonts (Cormorant Garamond & Montserrat)
- Paystack SDK (loaded from CDN)
- Formspree API

All dependencies load from CDNs - no additional setup required.

## 🌐 Custom Domain

After deployment, add your custom domain:

1. In Cloudflare dashboard → Your Pages project → **Custom domains**
2. Click **Set up a custom domain**
3. Enter your domain (e.g., `eliteoperator.com`)
4. SSL certificate provisions automatically (1-5 minutes)

## 📚 Full Documentation

See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for comprehensive instructions on:
- Detailed deployment steps
- Environment variables
- GitHub Actions setup
- Troubleshooting

## ⚡ Next Steps

1. ✅ Files are ready - just deploy!
2. Update Paystack key to production before going live
3. (Optional) Set up custom domain
4. (Optional) Enable GitHub Actions for auto-deployment

---

Ready to deploy in under 2 minutes! 🚀
