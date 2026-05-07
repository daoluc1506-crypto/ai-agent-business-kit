# Deployment Troubleshooting

Common Vercel deployment errors and their fixes, plus a pre/post-deployment quality checklist.

## Common Errors

### Error: "404 Not Found"

**Cause:** Missing `index.html` file at project root
**Fix:** Ensure main file is named exactly `index.html` (lowercase)

```bash
# Check file name
ls
# Should show: index.html (not Index.html or home.html)
```

### Error: "Build Failed"

**Cause:** A build command was configured, but project is static HTML
**Fix:** Remove build settings

1. Go to Project Settings → General
2. Build Command: Leave empty
3. Output Directory: `.`
4. Install Command: Leave empty
5. Redeploy

### Error: "DNS Not Propagating"

**Cause:** DNS changes need time to spread globally
**Fix:**
- Wait up to 24-48 hours
- Check https://dnschecker.org for propagation status
- Verify DNS records match Vercel requirements (see [custom-domain-and-dns-setup.md](custom-domain-and-dns-setup.md))
- Contact domain registrar support if stuck after 48 hours

### Error: "Images Not Loading"

**Cause:** Incorrect file paths (absolute paths, wrong case)
**Fix:** Use relative paths

```html
<!-- Wrong -->
<img src="/Users/admin/project/image.jpg">
<img src="C:\project\image.jpg">

<!-- Correct -->
<img src="./assets/images/hero.jpg">
<img src="assets/images/hero.jpg">
```

### Error: "Site Loads Locally But Not on Vercel"

**Cause:** Case-sensitive file paths on Linux (Vercel's runtime)
**Fix:** Match exact file names everywhere

```html
<!-- Local Windows: Works with any case -->
<img src="Assets/Images/Hero.jpg">

<!-- Vercel Linux: Case-sensitive — must match folder/file exactly -->
<img src="assets/images/hero.jpg">
```

### Error: "Function Invocation Timed Out"

**Cause:** Serverless function exceeded execution limit (10s on free tier)
**Fix:**
- Reduce function complexity
- Move heavy work to client side
- Upgrade to Pro tier for 60s limit

### Error: "Deployment Stuck on 'Queued'"

**Cause:** Vercel platform issue or account limit reached
**Fix:**
- Check https://vercel-status.com
- Cancel and redeploy: `vercel --force`
- Verify monthly bandwidth/build minutes not exceeded

## Diagnostic Commands

```bash
# View recent deployment logs
vercel logs

# View specific deployment
vercel logs [deployment-url]

# List all deployments
vercel list

# Inspect a specific deployment
vercel inspect [deployment-url]
```

## Pre-Deployment Checklist

- [ ] `index.html` exists in root directory
- [ ] All file paths use relative URLs
- [ ] File names use lowercase and hyphens
- [ ] Images compressed (< 500KB each)
- [ ] No hardcoded localhost URLs
- [ ] External scripts use HTTPS
- [ ] Meta tags present (title, description, og:image)
- [ ] No API keys committed to source code
- [ ] `vercel.json` configured if needed (rewrites, headers, redirects)

## Post-Deployment Checklist

- [ ] Site loads at .vercel.app URL
- [ ] Mobile responsive (test on phone, not just DevTools)
- [ ] All internal links working
- [ ] All images loading correctly
- [ ] Forms submit correctly
- [ ] Payment buttons functional (test transaction with small amount)
- [ ] SSL certificate active (green lock icon)
- [ ] Custom domain connected (if applicable)
- [ ] 404 page customized (if relevant)

## Performance Targets

- [ ] Page load time < 3 seconds (TTFB + content paint)
- [ ] Lighthouse score > 90 (Performance, Accessibility, Best Practices, SEO)
- [ ] No console errors in browser DevTools
- [ ] No mixed-content warnings (HTTPS only)

## Verification Commands

```bash
# Check SSL certificate
curl -I https://your-site.vercel.app

# Test page load time
curl -o /dev/null -s -w '%{time_total}\n' https://your-site.vercel.app

# Test from different region (use online tools)
# https://tools.pingdom.com or https://www.webpagetest.org
```

## Where to Get More Help

- Deployment errors: https://vercel.com/docs/errors
- DNS configuration: https://vercel.com/docs/custom-domains
- Build configuration: https://vercel.com/docs/build-step
- Community: https://github.com/vercel/vercel/discussions
- Status page: https://vercel-status.com
- Support email: support@vercel.com
