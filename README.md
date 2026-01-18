# Secure Agentic Apps - AWS re:Invent 2025 Security Recap

Interactive presentation for technical deep dive on Agent Security Architecture.

## Quick Deploy to Vercel

### Option 1: GitHub + Vercel (Recommended)

1. **Push to GitHub**
   ```bash
   # Create a new repo on GitHub, then:
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/secure-agentic-apps.git
   git push -u origin main
   ```

2. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
   - Vercel will auto-detect Vite settings
   - Click "Deploy"

3. **Done!** You'll get a URL like `https://secure-agentic-apps.vercel.app`

### Option 2: Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Follow the prompts, then you're done!
```

### Option 3: Direct Upload

1. Run `npm run build` locally
2. Go to [vercel.com/new](https://vercel.com/new)
3. Drag and drop the `dist` folder

## Local Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```

## Tech Stack

- **React 18** - UI Framework
- **Vite 5** - Build Tool
- **Tailwind CSS 3** - Styling
- **Lucide React** - Icons
- **Recharts** - Charts

## Content

- SEC313: Identity Delegation & Token Exchange
- SEC217: Agentic Remediation Workflows  
- Amazon Verified Permissions (AVP) with Cedar
- Bedrock Guardrails v2
- Threat Models & Defense Simulation

---

**Presenter:** Haien Feng  
**Event:** AWS re:Invent 2025 Security Recap
# secure-agentic-vercel
