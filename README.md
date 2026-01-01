# Music Learning Platform
────────────────────────────────────────

A modern, interactive music education platform built with
Next.js, React, TypeScript, and Tailwind CSS.  
Discover premium music courses, attend live webinars, and
learn directly from experienced instructors — all in one place.

────────────────────────────────────────
## Key Features
────────────────────────────────────────

### Responsive Design  
- Mobile-first layout with a seamless experience across all screen sizes.

### Featured Music Courses  
- Premium courses displayed with rich details and smooth hover interactions.

### Webinar System  
- Dedicated section for upcoming and recorded live music sessions.

### Instructor Profiles  
- Instructor avatars with interactive tooltips for quick insights.

### Modern UI & Animations  
- Custom card hover effects, motion-based transitions, and clean layouts.

### Animated Backgrounds  
- Wavy SVG animations and gradient effects for visual depth.

### High Performance  
- Powered by Next.js 15 and Turbopack for lightning-fast builds.

### Accessibility First  
- Semantic HTML and WCAG-compliant components.

────────────────────────────────────────
### Tech Stack
────────────────────────────────────────

• Framework: Next.js 15 (App Router)  
• Language: TypeScript  
• Styling: Tailwind CSS v4  
• Animations: Framer Motion  
• Bundler: Turbopack  
• Package Manager: npm  

────────────────────────────────────────
## Project Structure
────────────────────────────────────────

src/
├── app/
│   ├── layout.tsx        # Root layout
│   ├── page.tsx          # Home page
│   ├── globals.css       # Global styles
│   ├── courses/          # Courses page
│   ├── webinars/         # Webinars page
│   └── contact/          # Contact page
│
├── components/
│   ├── Navbar.tsx
│   ├── HeroSection.tsx
│   ├── FeaturedCourses.tsx
│   ├── FeaturedWebinars.tsx
│   ├── Instructor*.tsx
│   ├── MovingCards.tsx
│   ├── Footer.tsx
│   └── ui/
│       ├── card-hover-effect.tsx
│       ├── moving-border.tsx
│       ├── infinite-moving-cards.tsx
│       ├── sticky-scroll-reveal.tsx
│       └── wavy-background.tsx
│
├── data/
│   └── music_courses.json
├── lib/
│   └── utils.ts
├── utils/
│   ├── cn.ts
│   └── interpolate.mjs

────────────────────────────────────────
## Getting Started
────────────────────────────────────────

Prerequisites:
• Node.js >= 18
• npm / yarn / pnpm

Installation:
git clone <repository-url>
cd musicnextjs
npm install

Development:
npm run dev
→ http://localhost:3000

Production:
npm run build
npm start

────────────────────────────────────────
## Available Routes
────────────────────────────────────────

/           → Home (Hero + Featured Courses)
/courses    → All music courses
/webinars   → Live & upcoming webinars
/contact    → Contact form & details

────────────────────────────────────────
## Content Management
────────────────────────────────────────

Course data is stored in:
src/data/music_courses.json

Easily update or add new courses without touching UI code.

────────────────────────────────────────
## Deployment
────────────────────────────────────────

Recommended: Vercel

• Push code to GitHub  
• Import repository into Vercel  
• Deploy instantly with previews & CI/CD  

Manual:
npm run build
npm start

────────────────────────────────────────
## Performance Optimizations
────────────────────────────────────────

✔ Next.js Image Optimization  
✔ Font Optimization (next/font)  
✔ Code Splitting & Lazy Loading  
✔ Tailwind CSS minimal bundle  
✔ Turbopack for fast builds  

────────────────────────────────────────
## Browser Support
────────────────────────────────────────

• Chrome (latest)
• Firefox (latest)
• Safari (latest)
• Edge (latest)

────────────────────────────────────────
📜 License
────────────────────────────────────────

MIT License — Open Source & Free to Use

────────────────────────────────────────
📞 Support
────────────────────────────────────────

• Contact Page: /contact  
• Email: contact@musicplatform.com  
• GitHub Issues

────────────────────────────────────────

Built with ❤️ using Next.js & Tailwind CSS
