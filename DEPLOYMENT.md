# Deployment Notes

## Project Status
- **Repository**: https://github.com/aztres/site_calendar
- **Local Path**: `D:\projects\site_calendar`
- **Status**: Repository created and code pushed successfully
- **Date**: January 3, 2026

## Next Steps: Deploy to Production

This Next.js booking system needs to be deployed to a live environment to be accessible online.

### Recommended: Vercel (Best for Next.js)

**Why Vercel?**
- Built by the Next.js team
- Zero configuration required
- Supports all Next.js features including API routes
- Free tier with automatic HTTPS
- Automatic deployments on git push
- Built-in CI/CD

**Deployment Steps:**

1. Go to https://vercel.com
2. Sign up or login with your GitHub account
3. Click "Add New Project"
4. Import the `aztres/site_calendar` repository
5. Vercel will auto-detect Next.js configuration
6. Click "Deploy"
7. Your site will be live at: `site-calendar.vercel.app` (or similar)

**Time to deploy**: ~1-2 minutes

---

### Alternative: Netlify

**Deployment Steps:**

1. Go to https://netlify.com
2. Sign up or login with GitHub
3. Click "Add new site" → "Import an existing project"
4. Select the `aztres/site_calendar` repository
5. Configure build settings:
   - Build command: `npm run build`
   - Publish directory: `.next`
6. Deploy

---

### Alternative: GitHub Pages (Static Export Only)

⚠️ **Warning**: GitHub Pages only supports static sites. Your API routes won't work.

If you need static export:

1. Modify `next.config.mjs`:
```javascript
const nextConfig = {
  output: 'export',
  images: {
    unoptimized: true
  }
}
```

2. Build: `npm run build`
3. Deploy the `out` folder to GitHub Pages

⚠️ **Not recommended** for this project since it uses API routes for booking functionality.

---

## Environment Variables (if needed)

Before deploying, set up any required environment variables:

- Database connection strings
- API keys
- Email service credentials
- etc.

These can be configured in your deployment platform's dashboard.

---

## Post-Deployment Checklist

- [ ] Test all pages load correctly
- [ ] Test booking form submission
- [ ] Verify API routes are working
- [ ] Test admin panel functionality
- [ ] Configure custom domain (optional)
- [ ] Set up monitoring/analytics

---

## Local Development

To run locally:
```bash
cd D:\projects\site_calendar
npm install
npm run dev
```

Access at: http://localhost:3000
