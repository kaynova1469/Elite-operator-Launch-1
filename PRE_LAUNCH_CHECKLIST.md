# Pre-Launch Checklist ✓

Before deploying your Elite Operator Protocol site to production, review these important items:

## 🔐 Payment Configuration

**CRITICAL - UPDATE PAYSTACK KEY**

Your site currently uses a **TEST** Paystack key. Before accepting real payments:

1. **Get your production key:**
   - Login to your Paystack dashboard: https://dashboard.paystack.com
   - Navigate to Settings → API Keys & Webhooks
   - Copy your **Live Public Key** (starts with `pk_live_...`)

2. **Update in your HTML file:**
   - Open `dist/index.html`
   - Find line 1384: `const PAYSTACK_PUBLIC_KEY = 'pk_test_...'`
   - Replace with: `const PAYSTACK_PUBLIC_KEY = 'pk_live_YOUR_KEY_HERE'`

3. **Test the payment flow** on your staging site before going live

**Current Configuration:**
```javascript
const PAYSTACK_PUBLIC_KEY = 'pk_test_8200965d3326536146c348d20c30c41fc929a653';  // ⚠️ TEST KEY
const COURSE_PRICE_GHS = 11042;  // ~$699 USD
const CALL_PRICE_GHS   = 2370;   // ~$150 USD
```

## 📧 Form Configuration

Your Formspree endpoints are already configured:
- ✅ Application form: `https://formspree.io/f/mnjbggak`
- ✅ Newsletter/Email list: `https://formspree.io/f/xvzbwwod`

**Action Required:**
- Verify these forms are working by submitting test entries
- Check your Formspree dashboard for submissions
- Set up email notifications in Formspree if desired

## 🌐 Domain & SSL

After deployment:
- [ ] Add custom domain in Cloudflare dashboard
- [ ] Wait for SSL certificate (usually 1-5 minutes)
- [ ] Test HTTPS access
- [ ] Update any marketing materials with final URL

## 🎨 Content Review

Before launch, review:
- [ ] All images load correctly
- [ ] Video embeds work (if any)
- [ ] All links point to correct destinations
- [ ] Contact information is accurate
- [ ] Pricing is correct (currently $699 for course, $150 for call)

## 📊 Analytics (Optional)

Consider adding:
- [ ] Google Analytics
- [ ] Cloudflare Web Analytics (free, privacy-friendly)
- [ ] Facebook Pixel (if running ads)
- [ ] Conversion tracking

You can add these by editing `dist/index.html` and inserting tracking scripts in the `<head>` section.

## 🔍 SEO Basics

Current SEO elements in place:
- ✅ Page title: "Elite Operator Protocol — Dr. Raymond Bayor"
- ✅ Meta description present
- ✅ Responsive viewport meta tag

Optional improvements:
- [ ] Add Open Graph tags for social sharing
- [ ] Add Twitter Card tags
- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Business Profile

## 🚀 Deployment Steps

1. **First deployment:**
   ```bash
   # Option A: Via Wrangler CLI
   npm install
   npx wrangler login
   npm run deploy

   # Option B: Via Cloudflare Dashboard
   # Push to Git → Connect in dashboard → Deploy
   ```

2. **Verify deployment:**
   - Visit your .pages.dev URL
   - Test payment flow (with test card if using test key)
   - Submit a test form
   - Check mobile responsiveness

3. **Go live:**
   - Switch to production Paystack key
   - Redeploy
   - Test with small real payment
   - Monitor for any issues

## ⚠️ Common Issues

**Payment not working?**
- Check if Paystack key is correct
- Verify browser console for errors
- Ensure customer's card is supported by Paystack

**Forms not submitting?**
- Check Formspree endpoint URLs
- Verify email addresses are valid format
- Check browser console for CORS errors

**Site not loading?**
- Verify dist folder contains index.html
- Check Cloudflare build logs
- Ensure no JavaScript errors in console

## 📞 Support Resources

- **Paystack Support**: https://support.paystack.com
- **Formspree Support**: https://help.formspree.io
- **Cloudflare Pages Docs**: https://developers.cloudflare.com/pages

---

## Quick Launch Command

When ready to deploy:

```bash
npm run deploy
```

That's it! Your site will be live in under a minute. 🎉
