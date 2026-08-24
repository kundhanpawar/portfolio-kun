# Quick Reference Guide

## 🚀 Start Here

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build
```

---

## 📂 Project Structure at a Glance

```
portfolio-kun/
├── 📄 index.html           ← Main entry point (Vite)
├── 📄 package.json         ← Dependencies & scripts
├── 📄 tailwind.config.js   ← Tailwind CSS config
├── 📄 vite.config.js       ← Vite config
├── 📁 src/
│   ├── 📄 main.jsx         ← React entry point
│   ├── 📄 App.jsx          ← Main app component
│   ├── 📄 App.css          ← Custom animations
│   ├── 📄 index.css        ← Global styles
│   └── 📁 components/
│       ├── Hero.jsx        ← Hero section
│       ├── About.jsx       ← About section
│       ├── Projects.jsx    ← Projects section
│       ├── Certifications.jsx  ← Certs section
│       └── Contact.jsx     ← Contact section
└── 📁 public/
    └── 📄 index.html       ← Fallback HTML
```

---

## 🎨 Component Overview

| Component | Purpose | Key Features |
|-----------|---------|--------------|
| **Hero** | Introduction | Profile, name, social links |
| **About** | Professional info | Skills, highlights |
| **Projects** | Work showcase | Project cards, tech tags |
| **Certifications** | Achievements | Cert cards, stats |
| **Contact** | Get in touch | Form, contact info, footer |

---

## 🔧 Quick Customization

### Change Name
**File:** `src/components/Hero.jsx`
```jsx
<h1>YOUR NAME HERE</h1>
```

### Add Project
**File:** `src/components/Projects.jsx`
```jsx
const projects = [
  // Add new project object here
]
```

### Update Contact Email
**File:** `src/components/Contact.jsx`
```jsx
href="mailto:your-email@example.com"
```

### Change Colors
**File:** `tailwind.config.js`
```js
theme: {
  extend: {
    colors: {
      // Update colors here
    }
  }
}
```

---

## 📱 Responsive Classes (Tailwind)

- `md:` - Medium screens (≥768px)
- `lg:` - Large screens (≥1024px)
- `sm:` - Small screens (≥640px)

**Example:**
```jsx
<div className="text-sm md:text-lg lg:text-xl">
  Responsive text
</div>
```

---

## 🎯 Key Files to Edit

1. **Hero.jsx** - Name, tagline, social links
2. **About.jsx** - Biography, skills
3. **Projects.jsx** - Your projects
4. **Certifications.jsx** - Your certifications
5. **Contact.jsx** - Contact info
6. **tailwind.config.js** - Colors, fonts

---

## 💾 Dependencies Installed

```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-icons": "^4.12.0",
  "tailwindcss": "^3.3.0",
  "vite": "^5.0.0",
  "postcss": "^8.4.24"
}
```

---

## 🎨 Color Palette

**Primary Colors:**
- Blue: `#3b82f6` (Blue-600)
- Purple: `#a855f7` (Purple-600)
- Pink: `#ec4899` (Pink-600)

**Background Colors:**
- Dark: `#111827` (Gray-900)
- Medium: `#1f2937` (Gray-800)
- Light: `#374151` (Gray-700)

**Text Colors:**
- Primary: `#f3f4f6` (Gray-100)
- Secondary: `#d1d5db` (Gray-300)
- Muted: `#9ca3af` (Gray-400)

---

## 🚀 Useful Commands

```bash
# Development
npm start          # Start dev server
npm run dev        # Alternative start

# Production
npm run build      # Build for production
npm run preview    # Preview production build

# Maintenance
npm install        # Install dependencies
npm update         # Update dependencies
npm run lint       # Run linter (if configured)
```

---

## 📖 Available Icons (react-icons/fa)

Common icons used:
- `FaLinkedin` - LinkedIn
- `FaGithub` - GitHub
- `FaEnvelope` - Email
- `FaPhone` - Phone
- `FaTrophy` - Trophy
- `FaCertificate` - Certificate
- `FaBars` - Menu
- `FaTimes` - Close
- `FaExternalLinkAlt` - External link
- `FaPaperPlane` - Send

**Docs:** https://react-icons.github.io/react-icons/

---

## 🔗 Useful Links

- React: https://react.dev
- Tailwind: https://tailwindcss.com
- Vite: https://vitejs.dev
- React Icons: https://react-icons.github.io
- Vercel Deploy: https://vercel.com
- Netlify Deploy: https://netlify.com

---

## 🐛 Common Issues & Solutions

**Issue:** Icons not showing
- **Fix:** `npm install react-icons`

**Issue:** Tailwind styles not applying
- **Fix:** Check `tailwind.config.js` content paths

**Issue:** Port 3000 already in use
- **Fix:** Change port in `vite.config.js`

**Issue:** Node modules too large
- **Fix:** Run `npm ci` instead of `npm install`

---

## 📊 File Size Guide

Expected sizes:
- `node_modules/`: ~500MB
- `dist/` (production build): ~200KB
- `src/` code: ~20KB

---

## ✅ Pre-Deployment Checklist

- [ ] All personal info updated
- [ ] All links working (LinkedIn, GitHub, Email)
- [ ] Contact form configured
- [ ] Images optimized
- [ ] Mobile responsive tested
- [ ] Links tested in all sections
- [ ] Built successfully (`npm run build`)
- [ ] No console errors
- [ ] No ESLint warnings

---

## 🌐 Deployment Quick Links

**Vercel:**
```bash
npm install -g vercel
vercel
```

**Netlify:** Drag & drop `dist/` folder

**GitHub Pages:** Configure in package.json + GitHub Actions

---

## 📞 Support

- Docs: See `README.md` and `SETUP_GUIDE.md`
- Issues: Check console for errors
- Contact: pawarkundhan@gmail.com

---

**Last Updated:** August 2026
**Version:** 1.0.0
**Status:** ✅ Production Ready
