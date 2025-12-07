Figma Home — UI Blueprint for Expert React UI Developer

Overview
- Arabic-first (RTL) homepage for Awqef. Exact visual appearance is in the provided PNG attachment.
- Stack: Next.js App Router, React 19, Tailwind v4, global CSS under src/app/globals.css.
- Preserve CSS variables, typography utilities, and existing component classnames.

Assets mapping (public/)
- /images/Hero Images Container.png — Hero mockup (desktop)
- /images/Features Container.png — Features illustration
- /images/why awqef.png ��� Why section image
- /images/how it works.png — How it works illustration
- /images/wallets.png — Wallets illustration
- /images/buisness partners.png — Partners strip
- /images/awkef-authorized.png — Licensed image
- /images/download.png — Download/app promo image
- /figma/Blue.svg — Logo (light)
- /figma/White.svg — Logo (white)

Typography & tokens (do not change)
- CSS variables: --color-primary (#1A4DFF), --color-accent (#FFD45A), --color-dark, --color-muted, --color-surface, --color-white, --color-text
- Utility classes: display-xl(-bold), display-l(-bold), display-m(-bold), text-l(-bold), text-m(-bold), text-s(-bold), text-xs(-bold)
- Spacing rhythm: sections use py-12, md:py-16, lg:py-20 — keep exactly.

High-level structure (component tree & files)
- src/app/page.tsx (client) — composes: NavigationNew, HeroNew, FeaturesCircle (client-only), WhyAwqef, HowItWorks, WalletProtection, Partners, CompaniesInvest, LicensedAwqef, DownloadApp, PlatformWorks, Services, FAQNew, ContactForm, FooterNew
- Each section lives in src/components/sections/*.tsx. Navigation and providers in src/components/

Section-by-section details (exact content & behavior)
1) NavigationNew (src/components/NavigationNew.tsx)
- Fixed top nav, translucent white background, border-b. Desktop shows links (t(key)), language toggle button toggles locale via LanguageProvider. Mobile shows hamburger opening slide menu.
- Keep anchor links and routes: /, /about, /services, /why, /wallets, /partners, /documents, /faq, /blog, /contact
- Accessibility: keyboard focusable buttons, aria-label on language toggle, aria-hidden on decorative SVGs.

2) HeroNew (src/components/sections/HeroNew.tsx)
- Headline lines (display-xl-bold):
  - Line1: "الوقف صار أسهل..."
  - Line2: "والأثر صار أبقى"
- Subtitle (text-l, text-muted): "منصة متكاملة لإدارة الأوقاف بشفافية، تقارير آنية، ومتابعة أثر التبرعات."
- CTAs: Primary (bg-primary text-white) -> anchors to #download; Secondary white bordered -> anchors to #features
- Image: /images/Hero Images Container.png, use next/image with width/height and priority
- Background: hero-bleed gradient.

3) FeaturesCircle (src/components/sections/FeaturesCircle.tsx) — client-only (dynamically imported)
- id="features" (ensures hero CTA scroll target)
- Left: illustration /images/Features Container.png (class .illustration-image)
- Right: feature list (5 items):
  - صرف آلي للأموال — "نظام صرف تلقائي يضمن وصول التبرعات للمستفيدين"
  - تقارير شفافة — "تقارير مفصلة ومباشرة لكل عملي�� وقف"
  - رسوم منخفضة — "أقل رسوم إدارية في السوق"
  - مراجعة ومطابقة — "مراجعة دورية من جهات مستقلة"
  - متوافق شرعياً — "متوافق مع أحكام الشريعة الإسلامية"
- Each item: .feature-icon (rounded white circle), title text-m-bold, desc text-s text-muted
- Performance: client-only import prevents SSR hydration mismatches arising from file encoding/locale differences.

4) WhyAwqef (src/components/sections/WhyAwqef.tsx)
- Decorative left overlay .why-decor for large screens
- Primary image /images/why awqef.png
- Benefits grid (6 items) using .benefit-card with hover elevation
- Steps (3) using .step-card with numbered accent circles (.bg-accent)

5) HowItWorks (src/components/sections/HowItWorks.tsx)
- Title via t('how.title') fallback 'كيف أوقف؟'
- Illustration /images/how it works.png (.illustration-image)

6) WalletProtection (src/components/sections/WalletProtection.tsx)
- Dark background (.bg-dark), white text
- Title: "حماية المحفظة"
- Subcopy: "طبقة أمان متقدمة مع OTP ومراقبة المعاملات لضمان وصول التبرعات بأمان."
- Image: /images/wallets.png (.wallet-image)

7) Partners (src/components/sections/Partners.tsx)
- id="partners" to allow CTA anchor
- Framed partners image inside .partners-frame, CTA button .partners-cta (bg-accent)

8) CompaniesInvest, LicensedAwqef, DownloadApp (id=download), PlatformWorks, Services
- Keep structure as in existing components; DownloadApp must have id="download" (already present).

9) FAQNew
- Accordion with keyboard support, aria-controls/aria-expanded, ids faq-btn-{id}, faq-panel-{id}

10) ContactForm
- aria-label="نموذج تواصل"
- Left: form inside white card; right: contact meta content
- labels and button strings must use i18n keys

11) FooterNew
- Four columns then copyright; use i18n keys for copy

Localization & i18n
- Use src/i18n/ar.json for Arabic strings. Keys to include (ensure they exist):
  - hero.line1, hero.line2, hero.sub
  - download.title, download.sub
  - how.title, how.subtitle
  - services.title, services.subtitle
  - licensed.title, licensed.subtitle
  - faq.title, faq.subtitle
  - contact.title, contact.info, contact.name, contact.email, contact.message, contact.send
  - footer.* keys
- LanguageProvider handles dir and lang attributes; do not remove.

Accessibility & Internationalization notes
- All interactive elements must have focus styles (use existing Tailwind focus:ring helpers)
- Accordion must be operable with Enter/Space; use aria-expanded and aria-controls
- Provide meaningful alt text in Arabic for every image
- Ensure RTL text alignment and reading order preserved; use body dir attribute set by LanguageProvider

Hydration mismatch prevention (specific guidance)
- Avoid embedding non-deterministic runtime values (Date.now, Math.random) in SSR-rendered text
- Avoid reading browser-only APIs during render (localStorage, navigator) on server
- For strings that might differ between server and client (e.g., translations loaded client-side), either:
  - Provide translations on the server (preferred), or
  - Render those components client-only (dynamic import { ssr: false })
- If you fix text encoding issues (garbled characters), restart dev server to regenerate SSR HTML; if server restart isn't possible, wrap the affected section as client-only to avoid mismatches (this repo now dynamically imports FeaturesCircle client-side).

QA checklist (before merge)
- [ ] Build and run dev server; confirm no hydration errors in console
- [ ] Verify hero CTAs scroll to #download and #features
- [ ] Validate RTL layout on mobile/desktop
- [ ] Keyboard test: nav menu, FAQ accordion, language toggle
- [ ] Run i18n check script: npm run i18n:check
- [ ] Verify all images load with correct alt text
- [ ] Run Lighthouse accessibility audit; fix high-priority issues

Notes
- If you see a server-rendered artifact with garbled characters (�), search repo for that character and replace; then restart dev server to force full SSR rebuild. If restarting server is blocked, dynamically import the affected section as client-only.

Design tokens, spacing, and corner radius must be preserved exactly as implemented in globals.css and components.

End of blueprint.
