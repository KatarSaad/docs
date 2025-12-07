# Home Page - Complete Documentation

## Page Structure Overview
**File:** `src/app/page.tsx`

The home page consists of 6 main sections rendered in order:
1. Navigation (Header)
2. Hero Section
3. Stats Section
4. Features Section
5. FAQ Section
6. Footer Section

---

## 1. NAVIGATION SECTION
**Component:** `src/components/Navigation.tsx`

### Description
Fixed header navigation bar with logo, menu links, and mobile responsive hamburger menu.

### Images Used
- **Logo:** `/figma/Blue.svg` (120x40px)
  - Blue version of AWQEF logo
  - Used in desktop/mobile navigation

### Text Content
- **Navigation Links:**
  - "Home" - Links to `/`
  - "About" - Links to `/about`
  - "FAQ" - Links to `/faq`
- **CTA Button:** "Contact"

### Components & Features
- Fixed positioning (`fixed top-0`)
- White background with backdrop blur (`bg-white/95 backdrop-blur-sm`)
- Border bottom (`border-b border-neutral-200`)
- Responsive hamburger menu for mobile (Menu/X icons from lucide-react)
- Z-index 50 for layering
- Max width container: 7xl (1280px)

### Styling
- Height: 64px (h-16)
- Padding: responsive (px-4 sm:px-6 lg:px-8)
- Desktop: horizontal menu with space-x-8
- Mobile: collapsible vertical menu
- Primary button: blue background (primary-500) with hover effect

---

## 2. HERO SECTION
**Component:** `src/components/sections/Hero.tsx`

### Description
Main landing section with headline, description, CTA buttons, and dashboard preview image. Features gradient background and animation effects.

### Images Used
- **Dashboard Preview:** `/figma/Group-1.png` (600x400px)
  - Shows AWQEF dashboard interface
  - Displayed in white card with shadow
  - Rounded corners (rounded-lg)

### Text Content
- **Main Heading (Arabic):** "أوقف الثمانية"
- **Brand Name:** "AWQEF CAPITAL" (in primary-500 blue color)
- **Description:** "Leading investment solutions with innovative financial strategies for sustainable growth and prosperity."
- **CTA Buttons:**
  - Primary: "Get Started" (solid blue button)
  - Secondary: "Learn More" (outlined blue button)

### Components & Features
- Framer Motion animations:
  - Text content: fade in + slide up (opacity 0→1, y 20→0, duration 0.6s)
  - Image: fade in + scale (opacity 0→1, scale 0.8→1, duration 0.6s, delay 0.2s)
- Two-column grid layout (lg:grid-cols-2)
- Minimum full-screen height (min-h-screen)
- Gradient background: from-primary-50 to-white (top-left to bottom-right)
- Padding top: pt-16 (to account for fixed navigation)

### Styling
- Typography:
  - H1: text-display-md (mobile) / text-display-lg (desktop), font-bold
  - Body: text-body-xl, text-neutral-600
- Buttons:
  - Primary: bg-primary-500, hover:bg-primary-600, white text
  - Secondary: border-2 border-primary-500, hover fills with primary-500
  - Both: px-8 py-4, rounded-xl, font-semibold
- Image container: white background, rounded-2xl, shadow-2xl, padding p-8

---

## 3. STATS SECTION
**Component:** `src/components/sections/Stats.tsx`

### Description
Statistics banner showcasing key metrics in a 4-column grid with animation on scroll.

### Images Used
- **None** (text-only section)

### Text Content
Four stat cards with numbers and labels:
1. **"500M+"** - "Assets Under Management"
2. **"1000+"** - "Satisfied Clients"
3. **"15+"** - "Years Experience"
4. **"24/7"** - "Support Available"

### Components & Features
- Framer Motion scroll animations:
  - Each stat fades in + slides up on viewport entry
  - Staggered delay: index * 0.1s
  - viewport={{ once: true }} - animates only once
- Grid layout: 2 columns (mobile) / 4 columns (desktop)
- Full-width blue background (bg-primary-500)

### Styling
- Section padding: py-16
- Background: primary-500 (blue)
- Numbers: text-3xl (mobile) / text-4xl (desktop), font-bold, secondary-500 (yellow)
- Labels: text-primary-100, text-sm (mobile) / text-base (desktop)
- Text alignment: center
- Gap between items: gap-8

---

## 4. FEATURES SECTION
**Component:** `src/components/sections/Features.tsx`

### Description
Service offerings displayed in a 2-column grid with images, titles, and descriptions. Each card has hover effects.

### Images Used
Four feature images from `/figma/`:
1. **Group-2.png** - Investment Solutions (400x250px)
2. **Group-3.png** - Capital Management (400x250px)
3. **Group-4.png** - Financial Advisory (400x250px)
4. **Group-5.png** - Risk Assessment (400x250px)

### Text Content
**Section Header:**
- **Title:** "Our Services"
- **Subtitle:** "Comprehensive financial solutions designed to help you achieve your investment objectives."

**Feature Cards:**
1. **Investment Solutions**
   - "Comprehensive investment strategies tailored to your financial goals."
   
2. **Capital Management**
   - "Expert capital management services for optimal portfolio performance."
   
3. **Financial Advisory**
   - "Professional financial advisory services for informed decision making."
   
4. **Risk Assessment**
   - "Advanced risk assessment and mitigation strategies for secure investments."

### Components & Features
- Framer Motion animations:
  - Header: fade in + slide up on scroll
  - Cards: staggered fade in + slide up (delay: index * 0.1s)
  - viewport={{ once: true }}
- Grid layout: 1 column (mobile) / 2 columns (desktop)
- Hover effect: shadow-xl on card hover
- Image aspect ratio: h-48, object-cover

### Styling
- Section: py-20, bg-white
- Header:
  - Title: text-display-md, font-bold, text-neutral-900
  - Subtitle: text-body-xl, text-neutral-600, max-w-3xl centered
  - Margin bottom: mb-16
- Cards:
  - Background: neutral-50
  - Rounded: rounded-2xl
  - Padding: p-8
  - Transition: transition-all
- Images: rounded-xl, mb-6
- Card title: text-heading-h3, font-bold, text-neutral-900, mb-4
- Card description: text-body-md, text-neutral-600

---

## 5. FAQ SECTION
**Component:** `src/components/sections/FAQ.tsx`

### Description
Accordion-style FAQ section with expandable/collapsible question-answer pairs. Interactive chevron icons indicate open/closed state.

### Images Used
- **None** (text-only section)
- **Icon:** ChevronDown from lucide-react (rotates 180° when open)

### Text Content
**Section Header:**
- **Title:** "Frequently Asked Questions"
- **Subtitle:** "Find answers to common questions about our services and investment process."

**FAQ Items (5 questions):**

1. **Q:** "What is AWQEF Capital?"
   **A:** "AWQEF Capital is a leading investment firm providing comprehensive financial solutions and capital management services."

2. **Q:** "How do I start investing with AWQEF?"
   **A:** "Contact our team to schedule a consultation. We'll assess your financial goals and create a customized investment strategy."

3. **Q:** "What types of investments do you offer?"
   **A:** "We offer a diverse range of investment options including equities, bonds, real estate, and alternative investments."

4. **Q:** "Is my investment secure with AWQEF?"
   **A:** "Yes, we employ advanced risk management strategies and comply with all regulatory requirements to ensure investment security."

5. **Q:** "What are your fees and charges?"
   **A:** "Our fee structure is transparent and competitive. Contact us for detailed information about our pricing model."

### Components & Features
- React useState hook for managing open/closed state
- Framer Motion scroll animations:
  - Header: fade in + slide up
  - Each FAQ item: staggered fade in + slide up (delay: index * 0.1s)
- Click handler toggles accordion open/closed
- Chevron icon rotates 180° when expanded
- Only one FAQ can be open at a time (clicking new one closes previous)

### Styling
- Section: py-20, bg-neutral-50
- Container: max-w-4xl (narrower than other sections)
- Header:
  - Title: text-display-md, font-bold, text-neutral-900, mb-4
  - Subtitle: text-body-xl, text-neutral-600
  - Margin bottom: mb-16
- FAQ items:
  - Background: white
  - Rounded: rounded-xl
  - Shadow: shadow-sm
  - Spacing: space-y-4
- Button:
  - Full width, text-left
  - Padding: px-6 py-4
  - Hover: bg-neutral-50
  - Flex layout with space-between
- Question: text-heading-h4, font-semibold, text-neutral-900
- Answer: text-body-md, text-neutral-600, px-6 pb-4
- Icon: w-5 h-5, text-neutral-500, transition-transform

---

## 6. FOOTER SECTION
**Component:** `src/components/sections/Footer.tsx`

### Description
Dark footer with logo, company description, navigation links, and contact information in a 4-column grid.

### Images Used
- **Logo:** `/figma/White.svg` (120x40px)
  - White version of AWQEF logo
  - Used on dark background

### Text Content
**Column 1-2 (Company Info):**
- **Logo:** White AWQEF logo
- **Description:** "AWQEF Capital - Leading investment solutions with innovative financial strategies for sustainable growth."
- **Copyright:** "© 2024 AWQEF Capital. All rights reserved."

**Column 3 (Quick Links):**
- **Heading:** "Quick Links"
- Links:
  - "Home" → `/`
  - "About" → `/about`
  - "FAQ" → `/faq`

**Column 4 (Contact):**
- **Heading:** "Contact"
- **Email:** info@awqef.com
- **Phone:** +966 11 123 4567
- **Location:** Riyadh, Saudi Arabia

### Components & Features
- Next.js Link components for navigation
- Next.js Image component for logo
- 4-column grid (responsive: stacks on mobile)
- Company info spans 2 columns (col-span-2)

### Styling
- Background: bg-neutral-900 (dark)
- Text: white
- Padding: py-16
- Grid: md:grid-cols-4, gap-8
- Logo: h-8 w-auto, mb-4
- Description: text-neutral-300, max-w-md, mb-4
- Copyright: text-sm, text-neutral-400
- Headings: font-semibold, mb-4
- Links: text-neutral-300, hover:text-white, space-y-2
- Contact info: text-neutral-300, space-y-2

---

## ADDITIONAL IMAGES IN /public/images/ FOLDER
(Not currently used in home page but available)

1. **AR.png** - Augmented Reality related image
2. **Background.png** - Background graphic
3. **Features Container (1).png** - Alternative features layout
4. **Features Container.png** - Features layout design
5. **Hero Images Container.png** - Hero section design reference
6. **Home.png** - Full home page design mockup
7. **OTP security.png** - Security/authentication visual
8. **Partners Container.png** - Partners section design

---

## ADDITIONAL IMAGES IN /public/figma/ FOLDER
(Not currently used in home page but available)

1. **About.png** - About page design
2. **Black.svg** - Black logo variant
3. **Blue on yellow.png** - Logo color variant
4. **Blue.svg** - Blue logo (USED in Navigation)
5. **Colors.png** - Color palette reference
6. **FAQ - All answers.png** - FAQ page design
7. **Group-1.png** - Dashboard preview (USED in Hero)
8. **Group-2.png** - Investment Solutions (USED in Features)
9. **Group-3.png** - Capital Management (USED in Features)
10. **Group-4.png** - Financial Advisory (USED in Features)
11. **Group-5.png** - Risk Assessment (USED in Features)
12. **Group-6.png** - Additional feature graphic
13. **Group-7.png** - Additional feature graphic
14. **Group-8.png** - Additional feature graphic
15. **Group.png** - Generic group graphic
16. **Home.png** - Home page design mockup
17. **image 1.png** - Generic image asset
18. **Typography.png** - Typography reference
19. **White.svg** - White logo (USED in Footer)
20. **Yellow on blue.png** - Logo color variant
21. **Yellow.svg** - Yellow logo variant

---

## DESIGN SYSTEM & STYLING

### Color Palette
- **Primary (Blue):** primary-50, primary-100, primary-500, primary-600
- **Secondary (Yellow):** secondary-500
- **Neutral:** neutral-50, neutral-200, neutral-300, neutral-400, neutral-600, neutral-700, neutral-900
- **White/Transparent:** white, white/95

### Typography Scale
- **Display:** text-display-md, text-display-lg
- **Headings:** text-heading-h3, text-heading-h4
- **Body:** text-body-md, text-body-xl

### Spacing
- **Section Padding:** py-16, py-20
- **Container:** max-w-4xl, max-w-7xl
- **Gaps:** gap-4, gap-8, gap-12

### Border Radius
- **Small:** rounded-lg
- **Medium:** rounded-xl
- **Large:** rounded-2xl

### Shadows
- **Small:** shadow-sm
- **Large:** shadow-xl
- **Extra Large:** shadow-2xl

### Animations (Framer Motion)
- **Fade In:** opacity: 0 → 1
- **Slide Up:** y: 20 → 0
- **Scale:** scale: 0.8 → 1
- **Duration:** 0.6s
- **Stagger Delay:** index * 0.1s

---

## TECHNICAL STACK

### Framework & Libraries
- **Next.js** (App Router)
- **React** (Client components)
- **TypeScript**
- **Framer Motion** (animations)
- **Lucide React** (icons)
- **Tailwind CSS** (styling)

### Image Optimization
- Next.js Image component for automatic optimization
- Responsive sizing
- Lazy loading

### Performance Features
- Client-side rendering with "use client"
- Viewport-based animations (once: true)
- Fixed navigation with backdrop blur
- Optimized images with Next.js Image

---

## FILE STRUCTURE SUMMARY

```
src/
├── app/
│   ├── page.tsx (Main home page - imports all sections)
│   └── layout.tsx
├── components/
│   ├── Navigation.tsx (Header navigation)
│   └── sections/
│       ├── Hero.tsx (Section 1)
│       ├── Stats.tsx (Section 2)
│       ├── Features.tsx (Section 3)
│       ├── FAQ.tsx (Section 4)
│       └── Footer.tsx (Section 5)
public/
├── figma/ (Design assets - 21 files)
│   ├── Blue.svg (Navigation logo)
│   ├── White.svg (Footer logo)
│   ├── Group-1.png (Hero dashboard)
│   ├── Group-2.png (Feature 1)
│   ├── Group-3.png (Feature 2)
│   ├── Group-4.png (Feature 3)
│   └── Group-5.png (Feature 4)
└── images/ (Additional assets - 8 files, unused)
```

---

## RESPONSIVE BREAKPOINTS

- **Mobile:** Default (< 640px)
- **Tablet:** sm: (≥ 640px)
- **Desktop:** md: (≥ 768px), lg: (≥ 1024px)

### Responsive Behaviors
- Navigation: Hamburger menu on mobile, horizontal on desktop
- Hero: Stacked on mobile, 2-column on lg
- Stats: 2 columns on mobile, 4 on md
- Features: 1 column on mobile, 2 on md
- Footer: Stacked on mobile, 4 columns on md

---

**End of Documentation**
