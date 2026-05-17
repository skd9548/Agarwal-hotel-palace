# Agarwal Palace — Premium Hotel Website

A responsive, SEO-optimized hotel booking website for Agarwal Palace, Agra. Features:

- Responsive design with mobile-first approach
- WhatsApp integration for instant booking requests
- Gallery with original hotel photos
- JSON-LD hotel schema for search engines
- Sitemap and robots.txt for SEO

## Live Demo

[Replace with your domain once deployed]

## File Structure

```
├── index.html              # Main HTML file with hero, rooms, gallery, forms
├── JAVASCRIPT/
│   └── style.css           # External stylesheet
├── sitemap.xml             # SEO sitemap
├── robots.txt              # Search engine directives
└── README.md               # This file
```

## How to Deploy

### Option 1: Netlify (Recommended)

1. Install Netlify CLI:

   ```bash
   npm install -g netlify-cli
   ```

2. Deploy:
   ```bash
   netlify deploy --prod --dir=.
   ```

### Option 2: Vercel

1. Install Vercel CLI:

   ```bash
   npm i -g vercel
   ```

2. Deploy:
   ```bash
   vercel --prod
   ```

### Option 3: GitHub + Netlify CI/CD

1. Push to GitHub (already done)
2. Go to [Netlify](https://netlify.com) → "New site from Git"
3. Select this repo → deploy (auto-updates on every push)

## Before Deploying

- Replace `https://your-domain.example/` with your actual domain in:
  - `index.html` (JSON-LD schema and Open Graph)
  - `sitemap.xml`
  - `robots.txt`
- Update hotel address and coordinates in JSON-LD schema (index.html, lines ~30-35)

## Features

- ✅ SEO-optimized (JSON-LD, Open Graph, meta tags)
- ✅ Mobile responsive
- ✅ Hero image carousel auto-rotates
- ✅ WhatsApp booking integration
- ✅ Lazy-loaded gallery images
- ✅ Accessibility (ARIA labels, semantic HTML)

## Contact & Support

Call: +91 9548490154  
WhatsApp: [Link in site footer]

---

Generated with ❤️ — Ready for production.
