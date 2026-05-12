# Vipin Vinitha — Portfolio

Premium personal portfolio built with React + Vite + TypeScript + Tailwind CSS + Framer Motion.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
vipin-portfolio/
├── public/
│   ├── favicon.svg
│   └── resume/
│       └── Vipin_Vinitha_US_Startup_Sniper_Resume.pdf   ← Place your PDF here
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── Hero.tsx
│   │   ├── ProofStrip.tsx
│   │   ├── About.tsx
│   │   ├── PilotXShowcase.tsx
│   │   ├── ExperienceTimeline.tsx
│   │   ├── Skills.tsx
│   │   ├── CaseStudies.tsx
│   │   ├── Articles.tsx
│   │   ├── ContactCTA.tsx
│   │   └── Footer.tsx
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── .github/
│   └── workflows/
│       └── deploy.yml      ← GitHub Actions auto-deploy
├── vite.config.ts           ← base: '/vipin-portfolio/'
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

## 📄 Adding Your Resume PDF

Place your resume at:
```
public/resume/Vipin_Vinitha_US_Startup_Sniper_Resume.pdf
```

It will be served at `/vipin-portfolio/resume/Vipin_Vinitha_US_Startup_Sniper_Resume.pdf` and the Download Resume button will work automatically.

## 🌐 GitHub Pages Deployment

### Option 1: Automatic (GitHub Actions — Recommended)

1. Push this repository to GitHub as `vipin-portfolio`
2. Go to **Settings → Pages**
3. Under **Source**, select **GitHub Actions**
4. Push to `main` — the workflow auto-deploys

Your site will be live at:
```
https://<your-github-username>.github.io/vipin-portfolio/
```

### Option 2: Manual Deploy

```bash
npm install gh-pages --save-dev
npm run build
npx gh-pages -d dist
```

## 🔧 Changing the Base Path (if repo name changes)

If you rename the repository, update `vite.config.ts`:

```ts
export default defineConfig({
  plugins: [react()],
  base: '/YOUR-NEW-REPO-NAME/',   // ← change this
})
```

Also update these references in `index.html`:
```html
<link rel="icon" href="/YOUR-NEW-REPO-NAME/favicon.svg" />
```

And in `Navbar.tsx` and `ContactCTA.tsx`, update the resume download href:
```tsx
href="/YOUR-NEW-REPO-NAME/resume/Vipin_Vinitha_US_Startup_Sniper_Resume.pdf"
```

## 📦 Tech Stack

| Tool | Purpose |
|------|---------|
| React 18 | UI framework |
| Vite 5 | Build tool |
| TypeScript | Type safety |
| Tailwind CSS 3 | Utility-first styling |
| Framer Motion 11 | Animations |
| Lucide React | Icons |

## ✏️ Customization

- **Colors**: Edit `tailwind.config.js` and CSS variables in `index.css`
- **Content**: Each component is self-contained — edit text directly
- **Sections**: Add/remove sections in `App.tsx`
- **Fonts**: Change Google Fonts import in `index.html` and `font-family` in `tailwind.config.js`
