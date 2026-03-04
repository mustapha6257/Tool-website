# 🛠️ ToolKit Pro — Full-Stack Bilingual Tools Website

A production-ready, SEO-optimized, bilingual (EN/AR) online tools website built with Next.js 14, Tailwind CSS, and designed for Google AdSense monetization.

---

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Run development server
npm run dev

# 3. Open http://localhost:3000
# → Redirects to /en (default language)
```

---

## 📁 Project Structure

```
src/
├── app/
│   ├── [lang]/                    # Dynamic language routing
│   │   ├── layout.tsx             # Per-language layout (fonts, dir, hreflang)
│   │   ├── page.tsx               # Homepage
│   │   ├── pdf-compressor/        # Tool page
│   │   ├── image-to-pdf/
│   │   ├── jpg-to-png/
│   │   ├── gpa-calculator/
│   │   ├── loan-calculator/
│   │   ├── about/
│   │   ├── contact/
│   │   ├── privacy/
│   │   └── terms/
│   ├── api/
│   │   └── compress-pdf/          # Server-side PDF processing
│   ├── sitemap.ts                 # Auto-generated sitemap.xml
│   └── robots.ts                  # robots.txt
│
├── components/
│   ├── layout/
│   │   ├── Header.tsx             # Sticky header + language switcher
│   │   ├── Footer.tsx             # Footer with links
│   │   ├── Breadcrumb.tsx         # With JSON-LD schema
│   │   └── ToolPageLayout.tsx     # Shared tool page wrapper
│   ├── tools/
│   │   ├── PdfCompressor.tsx      # PDF compression UI
│   │   ├── ImageToPdf.tsx         # Image → PDF UI
│   │   ├── JpgToPng.tsx           # JPG → PNG UI (client-side Canvas)
│   │   ├── GpaCalculator.tsx      # GPA calculator (4.0 + 5.0 scales)
│   │   ├── LoanCalculator.tsx     # Loan + amortization calculator
│   │   └── RelatedTools.tsx       # Internal linking component
│   └── ads/
│       ├── AdSenseScript.tsx      # AdSense <script> injection
│       ├── AdBanner.tsx           # Horizontal banner ads
│       └── AdSidebar.tsx          # Sticky sidebar ads
│
├── i18n/
│   ├── index.ts                   # i18n utilities + tool registry
│   └── locales/
│       ├── en.ts                  # All English strings
│       └── ar.ts                  # All Arabic strings
│
└── lib/
    └── toolMeta.ts                # Tool icons, colors, SEO content (400-600w)
```

---

## 🌍 Adding a New Language

1. Create `src/i18n/locales/[lang].ts` (copy `en.ts` as template)
2. Add to `dictionaries` object in `src/i18n/index.ts`
3. Add `{ lang: '[lang]' }` to all `generateStaticParams()` functions
4. Update `next.config.js` redirects if needed

---

## 🛠️ Adding a New Tool

1. **Add slug** to `TOOL_SLUGS` in `src/i18n/index.ts`
2. **Add translations** to `en.ts` and `ar.ts`
3. **Add metadata** (icon, color, SEO content) to `src/lib/toolMeta.ts`
4. **Create tool component** in `src/components/tools/YourTool.tsx`
5. **Create page** at `src/app/[lang]/your-tool/page.tsx`

That's it! The Header, Footer, Sitemap, and RelatedTools all update automatically.

---

## 💰 Setting Up Google AdSense

1. Sign up at https://adsense.google.com
2. Add your site and get your **Publisher ID** (`ca-pub-XXXXXXXXXXXXXXXX`)
3. Replace in `src/components/ads/AdSenseScript.tsx`:
   ```typescript
   const PUBLISHER_ID = 'ca-pub-YOUR_ACTUAL_ID'
   ```
4. Create Ad Units in your AdSense dashboard for:
   - `tool-{slug}-top` (Header banner - 728×90)
   - `tool-{slug}-mid` (In-content - responsive)
   - `tool-{slug}-sidebar` (Sidebar - 300×250)
   - `homepage-top`, `homepage-mid`, `homepage-sidebar`
5. Replace the `data-ad-slot` placeholders in `AdBanner.tsx` and `AdSidebar.tsx`

> ⚠️ AdSense ads only render in production. In development you'll see placeholder boxes.

---

## 🚀 Deployment (Vercel — Recommended)

```bash
# 1. Push to GitHub
git init && git add . && git commit -m "Initial commit"
git remote add origin https://github.com/you/toolkitpro.git
git push -u origin main

# 2. Import project at vercel.com
# 3. Set environment variables:
#    ILOVEPDF_PUBLIC_KEY=your_key (optional, for PDF compression)
#    ILOVEPDF_SECRET_KEY=your_key
# 4. Deploy!
```

### Alternative: Netlify
```bash
npm run build
# Upload .next folder to Netlify
```

---

## 🔧 PDF Compression — Production Setup

The PDF compressor needs a backend service for real compression. Options:

| Option | Cost | Compression | Setup |
|--------|------|-------------|-------|
| **ilovepdf API** | ~$15/mo | Excellent | 10 min |
| **pdf-lib** (npm) | Free | Basic | 5 min |
| **Ghostscript** (VPS) | VPS cost | Excellent | Complex |

**ilovepdf setup** (recommended):
```bash
npm install @ilovepdf/ilovepdf-nodejs
```
Then uncomment the ilovepdf code in `src/app/api/compress-pdf/route.ts`.

---

## 📈 SEO Checklist

- [x] Server-side rendered pages (Next.js SSR)
- [x] Unique `<title>` + `<meta description>` per page per language
- [x] `hreflang` alternate links
- [x] JSON-LD structured data (WebApplication, BreadcrumbList, WebSite)
- [x] Auto-generated `sitemap.xml`
- [x] `robots.txt`
- [x] Internal linking via RelatedTools
- [x] Breadcrumb navigation
- [x] Mobile-first responsive design
- [x] Security headers
- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Analytics (add to layout.tsx)

---

## 🔒 Security

- Files are never stored permanently
- Security headers added via `next.config.js`
- API routes validate file type and size
- No user data collected without consent

---

## 📞 Support

Built with ❤️ for Arabic + English audiences.
Questions? Contact: your-email@example.com
