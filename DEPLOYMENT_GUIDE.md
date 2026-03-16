# CloudSignal — Deployment Guide

## TL;DR

Deploy this site for **$0/month** using GitHub Pages.  
Custom domain: ~$15 AUD/year (optional but recommended).  
Total ongoing cost: **free to ~$1.25/month**.

---

## Option 1: GitHub Pages (Recommended — Free)

GitHub Pages hosts static HTML sites directly from a repository. No server, no build step, no cost.

### Steps

**1. Create a GitHub account**  
If you don't have one: https://github.com

**2. Create a new repository**
- Go to github.com → New repository
- Name it: `cloudsignal` (or your preferred name)
- Set to **Public** (required for free GitHub Pages)
- Don't initialise with README

**3. Upload your files**
```
Your repository structure:
/
└── index.html        ← the website file
```

Upload via the GitHub web UI (drag and drop) or via Git:
```bash
git init
git add index.html
git commit -m "Initial site launch"
git remote add origin https://github.com/YOURUSERNAME/cloudsignal.git
git push -u origin main
```

**4. Enable GitHub Pages**
- Go to repository → Settings → Pages
- Source: "Deploy from a branch"
- Branch: `main` / `/ (root)`
- Save

**5. Your site will be live at:**
```
https://YOURUSERNAME.github.io/cloudsignal/
```
(Allow 2–5 minutes for first deployment)

### Adding a Custom Domain (Optional)

A custom domain makes the site shareable and professional:

**Recommended domain registrars (AUS-friendly):**
- [Namecheap](https://namecheap.com) — ~$12 USD/year for `.com`
- [Crazy Domains](https://crazydomains.com.au) — AUD pricing
- [Cloudflare Registrar](https://cloudflare.com/products/registrar/) — cost price, no markup

**Domain ideas:**
- `cloudsignal.blog`
- `cloudsignal.io`  
- `sfmcinsights.com`
- `yourname-sfmc.com`

**Connecting your domain to GitHub Pages:**
1. In your domain registrar, add a CNAME record:
   - Name: `www`
   - Value: `YOURUSERNAME.github.io`
2. In GitHub Pages settings, enter your custom domain
3. Enable "Enforce HTTPS" (free SSL via Let's Encrypt)

---

## Option 2: Netlify (Free tier, more features)

Netlify offers a generous free tier with form handling and deploy previews.

### Steps
1. Go to [netlify.com](https://netlify.com) → Sign up (free)
2. Drag and drop your project folder onto the Netlify dashboard
3. Site is instantly live at a random `*.netlify.app` URL
4. Optionally add a custom domain in Site Settings

### Netlify advantages over GitHub Pages:
- Form submissions work natively (your newsletter form can collect emails!)
- Deploy previews for changes
- Slightly faster global CDN
- Custom redirects and headers via `netlify.toml`

**Free tier limits:** 100GB bandwidth/month, 300 build minutes/month — more than enough for a blog.

---

## Option 3: Cloudflare Pages (Free, fastest CDN)

[Cloudflare Pages](https://pages.cloudflare.com) deploys from a GitHub repository and serves from Cloudflare's global network — the fastest free option for an Australian-based site with a global audience.

1. Connect GitHub account to Cloudflare Pages
2. Select your repository
3. No build command needed (static HTML)
4. Deploy

---

## Cost Summary

| Option | Monthly Cost | Custom Domain | SSL | Forms |
|--------|-------------|--------------|-----|-------|
| GitHub Pages | $0 | +~$1.25 AUD/mo | ✅ Free | ❌ |
| Netlify | $0 | +~$1.25 AUD/mo | ✅ Free | ✅ Built-in |
| Cloudflare Pages | $0 | +~$1.25 AUD/mo | ✅ Free | ❌ (Workers req.) |

**Recommendation:** Start with GitHub Pages for simplicity. Move to Netlify if you want the newsletter form to actually collect emails.

---

## Handling the Newsletter Form

The site's newsletter form uses a simple HTML input. To make it functional without a backend:

### Option A: Netlify Forms (Free up to 100 submissions/month)
Add `netlify` attribute to the form element:
```html
<form name="newsletter" method="POST" data-netlify="true">
  <input type="email" name="email" placeholder="your@email.com">
  <button type="submit">Subscribe →</button>
</form>
```
Submissions appear in your Netlify dashboard. Free up to 100/month.

### Option B: Buttondown (Free up to 100 subscribers)
[Buttondown](https://buttondown.email) is a clean newsletter tool favoured by technical writers.
- Replace the form action with your Buttondown embed URL
- Free for first 100 subscribers, $9 USD/month after

### Option C: Mailchimp embedded form
Use a Mailchimp embedded form. Free up to 500 subscribers.

---

## Adding New Blog Posts

To add a new post to the site:

1. Open `index.html` in any text editor
2. Add a new post card in the blog grid section (copy an existing `.post-card` block and update the content)
3. Add a new `<div class="post-page">` section at the bottom with the full post content
4. Add a new `data-category` attribute to the card matching `engagement`, `growth`, or `data`
5. Link the card's `onclick` to the new post ID
6. Save and push to GitHub → site updates automatically

---

## Performance & SEO

The site is already optimised for performance:
- No JavaScript frameworks (vanilla JS only)
- Fonts loaded via Google Fonts with `display=swap`
- No tracking scripts (add Google Analytics or Plausible if desired)
- No images (all visual content is CSS/HTML — no image loading)

**Basic SEO additions to consider:**
- Update the `<meta name="description">` for each post
- Add Open Graph tags for social sharing previews
- Add Google Search Console verification tag
- Submit your sitemap (create a `sitemap.xml` with your post URLs)

---

## Salesforce Personalisation Testing

This site is also designed as a personalisation sandbox. To add SFMC-style personalisation:

1. **CloudPage integration:** Host a CloudPage that sets cookies or writes to localStorage based on SFMC contact data, then use that data to personalise content on this site.
2. **Einstein Recommendations widget:** Embed an Einstein Recommendations JS snippet to test real-time product recommendations.
3. **Interaction Studio / Personalization:** Add the Evergage beacon to this site and configure campaigns in the Personalization UI — the site's simple structure makes it a clean test canvas.

---

## Maintenance

| Task | Frequency |
|------|-----------|
| Publish new post | Monthly minimum |
| Review/update old posts | Quarterly |
| Check broken links | Quarterly |
| Review analytics | Monthly |

The site is static HTML — there are no updates, patches, or dependencies to manage.
