# 🚀 Deploy in 60 Seconds

The absolute fastest way to get your Elite Operator Protocol site live on Cloudflare Pages.

## Option 1: Wrangler CLI (Direct Upload)

```bash
# Install dependencies
npm install

# Login to Cloudflare (opens browser)
npx wrangler login

# Deploy!
npm run deploy
```

Your site will be live at: `https://[unique-id].elite-operator-protocol.pages.dev`

---

## Option 2: Git + Dashboard (Auto-Deploy)

1. **Push to Git:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_GIT_URL
   git push -u origin main
   ```

2. **Connect in Cloudflare:**
   - Go to: https://dash.cloudflare.com
   - Click: **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
   - Select your repository
   - Set output directory: `dist`
   - Click **Save and Deploy**

Done! Every push to `main` will auto-deploy.

---

## ⚠️ IMPORTANT: Before Accepting Real Payments

Your site uses a **TEST** Paystack key. To accept real money:

1. Open `dist/index.html`
2. Go to line 1384
3. Change:
   ```javascript
   const PAYSTACK_PUBLIC_KEY = 'pk_test_...'  // ❌ Test
   ```
   To:
   ```javascript
   const PAYSTACK_PUBLIC_KEY = 'pk_live_...'  // ✅ Live
   ```
4. Get your live key from: https://dashboard.paystack.com/settings/developer

Then redeploy.

---

## 📱 Test Your Site

After deployment:
- ✅ Visit the .pages.dev URL
- ✅ Click "Buy Now" and test payment (use test card with test key)
- ✅ Submit the application form
- ✅ Try on mobile

---

## 🌐 Add Custom Domain (Optional)

In Cloudflare dashboard:
1. Go to your Pages project
2. Click **Custom domains** → **Set up a custom domain**
3. Enter your domain
4. Done! SSL auto-configures in ~2 minutes

---

## 🎉 You're Live!

That's it. Your landing page is now deployed on Cloudflare's global network with:
- ✅ Free unlimited bandwidth
- ✅ Automatic HTTPS
- ✅ 99.99% uptime
- ✅ Lightning-fast global CDN

**Need more details?** See:
- [README.md](./README.md) - Full overview
- [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) - Comprehensive guide
- [PRE_LAUNCH_CHECKLIST.md](./PRE_LAUNCH_CHECKLIST.md) - Pre-launch steps
