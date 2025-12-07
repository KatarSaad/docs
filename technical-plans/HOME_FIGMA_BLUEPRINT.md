AWQEF — Figma Home Blueprint

Overview
- Target: Recreate the new Figma homepage (attachment) exactly in React/Next.js (RTL, Arabic-first).
- Stack: Next.js (App Router), React 19, Tailwind v4, custom CSS in src/app/globals.css.
- Deliverables: exact UI replica, content, assets map, component API, i18n keys, accessibility notes, responsive specs, and step-by-step update actions.

Design tokens (do not change)
- Colors (from globals.css variables):
  - --color-primary: #1A4DFF (blue)
  - --color-accent: #FFD45A (yellow)
  - --color-dark: #0B1020
  - --color-muted: #7A7F9A
  - --color-surface: #F6F7FB
  - --color-white: #ffffff
  - --color-text: #1C1C28

Typography
- Font: Tajawal (imported via next/font in layout.tsx)
- Size tokens (as classes defined in globals.css):
  - display-xl (-bold): 36px / 44px
  - display-l (-bold): 30px / 38px
  - display-m (-bold): 24px / 32px
  - text-l (-bold): 18px / 28px
  - text-m (-bold): 16px / 32px
  - text-s (-bold): 14px / 24px
- Line-height and weights should follow the classes in globals.css.

Spacing rhythm
- Section vertical padding: py-12 (mobile), md:py-16, lg:py-20 — keep consistently.
- Container: max-w-[1280px], px-6

Imagery and assets
- Keep exact file names and paths in public/:
  - /images/Hero Images Container.png (hero mockups)
  - /images/Features Container.png
  - /images/why awqef.png
  - /images/how it works.png
  - /images/wallets.png
  - /images/buisness partners.png
  - /images/awkef-authorized.png
  - /images/download.png
  - logos: /figma/Blue.svg, /figma/White.svg
- Use next/image with width/height attributes; set priority on hero image.
- Alt text: Arabic alt strings from i18n (hero.imageAlt, partners.imageAlt, etc.)

Overall component tree (order)
- NavigationNew (src/components/NavigationNew.tsx)
- HeroNew (src/components/sections/HeroNew.tsx) — CTAs: #download, #features
- FeaturesCircle (src/components/sections/FeaturesCircle.tsx) — id="features" (dynamic import client-only)
- WhyAwqef (src/components/sections/WhyAwqef.tsx)
- HowItWorks (src/components/sections/HowItWorks.tsx)
- WalletProtection (src/components/sections/WalletProtection.tsx)
- Partners (src/components/sections/Partners.tsx) — id="partners"
- CompaniesInvest (src/components/sections/CompaniesInvest.tsx)
- LicensedAwqef (src/components/sections/LicensedAwqef.tsx)
- DownloadApp (src/components/sections/DownloadApp.tsx) — id="download"
- PlatformWorks (src/components/sections/PlatformWorks.tsx)
- Services (src/components/sections/Services.tsx)
- FAQNew (src/components/sections/FAQNew.tsx)
- ContactForm (src/components/sections/ContactForm.tsx)
- FooterNew (src/components/sections/FooterNew.tsx)

SECTION BLUEPRINTS

1) Navigation (NavigationNew.tsx)
- Structure: <nav class="fixed top-0 w-full bg-white/95 backdrop-blur-md border-b border-[#ededed] z-50 shadow-sm">
- Desktop: logo (left), nav links (center/right), language toggle (EN/العربية).
- Mobile: hamburger button toggles menu. When open, show vertical list and language toggle.
- Links: use t('nav.*') for labels; hrefs: '/', '/about', '/services', '/why', '/wallets', '/partners', '/documents', '/faq', '/blog', '/contact'.
- Accessibility: buttons have aria-label, menu toggles set aria-expanded.

2) Hero (HeroNew.tsx)
- Section: hero-bleed background gradient; padding py-12 md:py-16 lg:py-20.
- Layout: grid md:grid-cols-2. On md+, left content, right mockup; in RTL order is reversed via order classes.
- Headline (display-xl-bold): two lines
  - hero.line1 → 'الوقف صار أسهل...'
  - hero.line2 → 'والأثر صار أبقى'
- Subtitle (text-l text-muted): hero.sub
- CTAs (centered): primary (bg-primary text-white) → '#download'; secondary (white with border-primary) → '#features'
- Image: next/image src '/images/Hero Images Container.png' alt hero.imageAlt

3) Features (FeaturesCircle.tsx)
- id="features"
- Left: large circular illustration image '/images/Features Container.png' with class .illustration-image
- Right: vertical list of features (5 items). Each item: icon circle (white background), title (text-m-bold), desc (text-s text-muted).
- Feature list content keys: features.title fallback 'طريقتنا الأفضل لتنمية أموالك'; items:
  - صرف آلي للأموال — "نظام صرف تلقائي يضمن وصول التبرعات للمستفيدين"
  - تقارير شفافة — "تقارير مفصلة ومباشرة لكل عملية وقف"
  - رسوم منخفضة — "أقل رسوم إدارية في السوق"
  - مراجعة ومطابقة — "مراجعة دورية من جهات مستقلة"
  - متوافق شرعياً — "متوافق مع أحكام الشريعة الإسلامية"
- Implementation: THIS COMPONENT IS DYNAMIC-IMPORTED CLIENT-SIDE to avoid SSR/client locale mismatch.

4) Why (WhyAwqef.tsx)
- Large image centered, .why-decor decorative element on large screens.
- Benefits grid: 6 items in 2 columns on sm, 3 on lg; cards use .benefit-card with hover elevation.
- Numbered steps: 3 .step-card items with accent circle numbers.
- Content keys in i18n: why.* (titles & descs)

5) How It Works (HowItWorks.tsx)
- Title: t('how.title') || 'كيف أوقف؟'
- Full-width illustration '/images/how it works.png'

6) Wallet Protection (WalletProtection.tsx)
- Dark section .bg-dark, white text
- Title: t('wallet.title')
- Subtitle: t('wallet.sub')
- Image: '/images/wallets.png' with class .wallet-image

7) Partners (Partners.tsx)
- id="partners"
- Blue section .bg-primary, white text
- Partners frame (.partners-frame) contains '/images/buisness partners.png'
- CTA: partners.cta

8) CompaniesInvest (CompaniesInvest.tsx)
- Two columns: left content with title, subtitle, CTA (companies.cta); right .companies-cards list with 3 items and icons
- Cards copy in i18n under companies.cards.*

9) Licensed (LicensedAwqef.tsx)
- Badge with licensed.badge text
- Title and subtitle from licensed.title & licensed.subtitle
- Three icon circles for official, sharia, audited with i18n licensed.items.*
- Image: '/images/awkef-authorized.png'

10) Download App (DownloadApp.tsx)
- id="download"
- Blue section .bg-[#1A4DFF], white text
- Title: download.title
- Subtitle: download.sub
- Image: '/images/download.png' centered. Optionally add QR and store buttons.

11) PlatformWorks (PlatformWorks.tsx)
- Dark section (#0B1020)
- Grid of 4 steps; titles & descs via platform.* keys

12) Services (Services.tsx)
- Grid 3 columns on md+, each card .service-card
- Six services with icons, title/desc via services.s1..s6

13) FAQ (FAQNew.tsx)
- Two-column grid on md+
- Accordion with keyboard support (Enter/Space), aria-controls and aria-expanded
- Buttons ids: faq-btn-{id}, panels: faq-panel-{id}

14) Contact (ContactForm.tsx)
- Dark background .bg-[#0B1020]
- Left: contact info and title t('contact.title'), t('contact.info')
- Form: white card inside .contact-panel with inputs labeled by i18n contact.name, contact.email, contact.message and submit button contact.send
- The form must set aria-label="نموذج تواصل" and role="form".

15) Footer (FooterNew.tsx)
- 4 columns: about, links, support, follow
- Use i18n footer.* keys for copy; social icons are simple spans.

Accessibility & RTL
- LanguageProvider sets dir and lang attributes early in layout via inline script.
- All text content must be RTL-ready; ensure text alignment classes are text-right where appropriate.
- Provide keyboard accessibility: nav toggles, FAQ accordion, form elements.
- Provide focus states via Tailwind ring classes.

Hydration & i18n considerations
- Use t('key') || 'fallback' pattern so SSR renders same text as client without delay.
- For sections that fetch or use browser-only APIs, wrap with dynamic import { ssr: false }.
- Avoid Date.now(), Math.random(), or user locale-based formatting in server HTML.

Implementation checklist (code changes applied)
- [x] Added id="features" to FeaturesCircle section
- [x] Added id="partners" to Partners section
- [x] Fixed corrupted Arabic characters across files
- [x] Made FeaturesCircle client-only by dynamic import in src/app/page.tsx
- [x] Updated many components to use i18n t('key') || fallback
- [x] Extended src/i18n/ar.json with missing keys
- [x] Added HOME_FIGMA_BLUEPRINT.md and figmahome.md to repository

Developer instructions to complete exact visual parity
1) Ensure all images in public/images match pixel-perfect assets from Figma. Replace PNGs with exported assets at correct resolutions.
2) Verify the color tokens in globals.css correspond exactly to Figma color hex values. Do not change variable names.
3) Adjust spacing of elements using tailwind classes and existing utility classes (use container, max-w, gaps, paddings per section in this blueprint).
4) Use .illustration-image, .licensed-image, .wallet-image classes for image shadows and radii as defined in globals.css.
5) For precise typography, adjust CSS classes in globals.css if needed (only sizes/line-height) but keep class names unchanged.
6) QA across breakpoints: mobile (<=640), tablet (768-1024), desktop (>=1024). Validate RTL layout.

Testing & final steps
- Run: npm run dev (restart server after asset changes)
- Run: npm run i18n:check
- Manual QA: open home page, check for console errors/hydration warnings. If any hydration mismatch occurs, identify components with client-only behavior and wrap them with dynamic import { ssr: false }.
- Accessibility review: keyboard nav, aria attributes, contrast.

Appendix: Exact texts for each component (copy/paste ready)
- Hero title line1: "الوقف صار أسهل..."
- Hero title line2: "والأثر صار أبقى"
- Hero subtitle: "منصة متكاملة لإدارة الأوقاف بشفافية، تقارير آنية، ومتابعة أثر التبرعات."
- Features list:
  1) "صرف آلي للأموال" — "نظام صرف تلقائي يضمن وصول التبرعات للمستفيدين"
  2) "تقارير شفافة" — "تقارير مفصلة ومباشرة لكل عملية وقف"
  3) "رسوم منخفضة" — "أقل رسوم إدارية في السوق"
  4) "مراجعة ومطابقة" — "مراجعة دورية من جهات مستقلة"
  5) "متوافق شرعياً" — "متوافق مع أحكام الشريعة الإسلامية"
- Why benefits: see i18n why.* keys in src/i18n/ar.json (already populated)
- Contact form labels: see contact.* keys

If you want, I can now:
- 1) Replace specific images with the attached PNG (specify which section: hero/download/feature). Or
- 2) Make pixel adjustments (margins, font sizes) to match Figma precisely if you provide exact measurements or Figma tokens.

End of blueprint.
