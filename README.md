# XILO Client Activation Prototype

Interactive prototype for XILO insurance client activation flow.

## 🚀 Quick Deploy to Vercel

### Option 1: Deploy via Vercel Dashboard (Easiest)

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: XILO activation prototype"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/xilo-activation.git
   git push -u origin main
   ```

2. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy" (Vercel auto-detects Next.js)
   - Done! 🎉

### Option 2: Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

## 🛠️ Local Development

```bash
# Install dependencies
npm install

# Run dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📦 Build for Production

```bash
npm run build
npm start
```

## 🎨 Features

- ✅ 4-step client activation modal
- ✅ Form customization (fields + branding)
- ✅ Live preview with color/message updates
- ✅ Empty state → populated client table
- ✅ "What's Next" onboarding banner
- ✅ Sticky footers on all steps
- ✅ Toast notifications
- ✅ Responsive design

## 🔧 Tech Stack

- Next.js 14 (App Router)
- React 18
- Pure CSS-in-JS (no external CSS libraries)

## 📝 Notes

- Single-page prototype
- No backend required
- All state in memory
- Design system based on XILO tokens
