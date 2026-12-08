# AdProof: free setup guide, from domain to live site

This folder is a complete static website. It needs no server, database or build step, so it can be hosted for ₹0.

```
adproof-site/
├── index.html    ← the whole site (landing page + working ad checker)
├── 404.html      ← "page not found" page
├── favicon.svg   ← browser tab icon
├── robots.txt    ← tells Google it may index the site
├── sitemap.xml   ← list of pages for Google
├── _headers      ← security headers (used by Cloudflare Pages / Netlify)
└── README.md     ← this guide
```

**Total cost of the stack below: ₹0.**

| Need | Free service |
|---|---|
| Code storage | GitHub |
| Hosting + SSL | Cloudflare Pages (or Netlify / GitHub Pages) |
| Domain | Free subdomain (`yourname.pages.dev`), or a free domain (see Step 1) |
| DNS | Cloudflare (free plan) |
| Contact form | Web3Forms |
| Email address on your domain | Cloudflare Email Routing (forwards to Gmail) |
| Analytics | Cloudflare Web Analytics |
| Google search listing | Google Search Console |

---

## Step 0: Rename the brand (optional, 5 min)

"AdProof" is a placeholder name. Before choosing it, search Google and the Indian trademark registry (ipindiaonline.gov.in) to make sure no one else uses it.
To rename, open `index.html` in any text editor (VS Code, or even Notepad), use Find & Replace on `AdProof`, and do the same in `404.html`.

Lines marked `<!-- CHANGE -->` in `index.html` also need your details: your domain and email.

---

## Step 1: Get a domain

Paid domains (`.com`, `.in`) are never truly free. Pick one of these options:

### Option A: Free subdomain from your host (recommended to start)
Cloudflare Pages gives you `adproof.pages.dev` automatically in Step 3. It's instant, has free SSL and never expires. **Do nothing now; you get it in Step 3.**

### Option B: Free full domain
- **DigitalPlat FreeDomain** (github.com/DigitalPlatDev/FreeDomain): free names such as `adproof.dpdns.org`. Sign up, register a name, then set its nameservers to Cloudflare (Step 4).
- **EU.org** (nic.eu.org): free `adproof.eu.org`. Manual approval can take weeks or months.
- **GitHub Student Developer Pack** (education.github.com/pack): if you're a student with a college email, it has included a free 1-year domain (for example `.me` via Namecheap or `.tech` via get.tech).

> Free-domain offers change often. Check each site's current terms before relying on it. Freenom (.tk/.ml) no longer works.

### Option C: Cheap paid domain (when you're ready)
A `.in` or `.com` usually costs about ₹500–1,000 per year at Cloudflare Registrar, Namecheap, Hostinger or GoDaddy. Cloudflare Registrar sells at cost with no markup on renewals.

---

## Step 2: Put the code on GitHub (10 min)

1. Create a free account at **github.com**.
2. Click **+ → New repository**. Name it `adproof-site`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in **all the files from this folder** (not the folder itself), and click **Commit changes**.

Or with Git installed:
```bash
cd adproof-site
git init
git add .
git commit -m "First version of AdProof site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/adproof-site.git
git push -u origin main
```

---

## Step 3: Deploy on Cloudflare Pages (10 min)

1. Create a free account at **dash.cloudflare.com**.
2. Go to **Workers & Pages → Create → Pages → Connect to Git**.
3. Authorise GitHub and select the `adproof-site` repository.
4. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
5. Click **Save and Deploy**.

In about a minute your site is live at `https://adproof-site.pages.dev` (you can change the project name for a nicer URL).
**Every time you push a change to GitHub, the site updates automatically.**

### Alternatives (also free)
- **Netlify Drop**: go to app.netlify.com/drop and drag this folder onto the page. It goes live instantly at `something.netlify.app`. This is the easiest option, with no GitHub needed.
- **GitHub Pages**: in your repo, go to **Settings → Pages → Source: Deploy from branch → main / root → Save**. The site goes live at `YOUR_USERNAME.github.io/adproof-site`. Note that the `_headers` file is ignored there.

---

## Step 4: Connect your own domain (only if you did Option B or C)

1. In Cloudflare, go to **Add a domain**, enter your domain, and pick the **Free** plan.
2. Cloudflare shows two nameservers (for example `ana.ns.cloudflare.com`). Go to where you registered the domain (DigitalPlat, EU.org, Namecheap…) and replace its nameservers with these two.
3. Wait until Cloudflare says the domain is **Active**. This takes minutes to 24 hours.
4. Go to **Workers & Pages → your project → Custom domains → Set up a custom domain**, enter `yourdomain.com`, and confirm. Add `www.yourdomain.com` too.
5. SSL (https) is issued automatically and is free.

Then update your real domain in these places and push again:
- `index.html`: the `canonical` and `og:url` lines
- `robots.txt`
- `sitemap.xml`

---

## Step 5: Turn on the contact form (5 min)

1. Go to **web3forms.com** and enter the email where you want to receive messages. They email you an **access key**.
2. In `index.html`, find `YOUR_WEB3FORMS_ACCESS_KEY` and paste your key in its place.
3. Push to GitHub. Submissions now arrive in your inbox. The free plan covers a generous monthly limit; check their site for the current number.

---

## Step 6: Free email on your domain (needs your own domain)

Go to **Cloudflare → your domain → Email → Email Routing → Enable**. Create `hello@yourdomain.com` and forward it to your Gmail.
To *send* as that address from Gmail, use **Gmail → Settings → Accounts → Send mail as**. This needs an SMTP server, so many people use their Gmail address for replies at first.

---

## Step 7: Analytics and Google listing (10 min)

- **Analytics**: go to **Cloudflare → Analytics & Logs → Web Analytics → Add a site**. For Pages projects you can switch it on with one click under the project's **Metrics** tab. It's free, cookie-free and needs no consent banner.
- **Google Search Console** (search.google.com/search-console): add your site, verify it (with your own domain on Cloudflare, use the DNS TXT method), then go to **Sitemaps** and submit `sitemap.xml`. Google usually starts showing the site within a few days to a few weeks.

---

## Updating the site later
Edit the files, then either upload them to GitHub through the web page or run `git add . && git commit -m "update" && git push`. Cloudflare redeploys automatically.

## Checklist
- [ ] Brand name checked and replaced
- [ ] Code on GitHub
- [ ] Live on Cloudflare Pages
- [ ] Custom domain connected (optional)
- [ ] Domain updated in index.html, robots.txt, sitemap.xml
- [ ] Web3Forms key added and test message received
- [ ] Web Analytics on
- [ ] Sitemap submitted to Google Search Console

## Important note about the ad checker
The checker uses common, well-known rules (character limits, capitals, punctuation, risky claims, URL hygiene). It doesn't connect to Google, Meta, LinkedIn or X, and can't guarantee approval. The site already says this in its FAQ. Character limits can change, so check each platform's official ad specs from time to time. They're defined at the top of the `<script>` in `index.html` (`const PLATFORMS`).
