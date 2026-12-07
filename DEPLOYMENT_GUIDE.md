# WalletApp - Complete Setup & Deployment Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Local Development Setup](#local-development-setup)
3. [Supabase Configuration](#supabase-configuration)
4. [Deployment Options](#deployment-options)
5. [Environment Variables](#environment-variables)
6. [Troubleshooting](#troubleshooting)
7. [Performance & Security](#performance--security)

---

## Prerequisites

Before starting, ensure you have:
- **Node.js** v18+ ([download](https://nodejs.org))
- **npm** or **yarn** package manager
- **Git** (for version control)
- **Supabase account** ([create free account](https://supabase.com))
- Modern web browser (Chrome, Firefox, Safari, Edge)

Verify installation:
```bash
node --version  # Should be v18+
npm --version   # Should be v9+
git --version   # Any recent version
```

---

## Local Development Setup

### Step 1: Clone/Extract Project
```bash
# If using git
git clone <your-repo-url>
cd walletapp

# Or extract from zip
unzip walletapp.zip
cd walletapp
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Create Environment File
Create `.env` file in project root:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key_here
```

### Step 4: Run Development Server
```bash
npm run dev
```

Access at `http://localhost:5173`

### Step 5: Build for Production
```bash
npm run build
```

Output files will be in `dist/` directory.

---

## Supabase Configuration

### Creating a Supabase Project

1. **Go to** https://supabase.com/dashboard
2. **Click** "New Project"
3. **Fill in:**
   - Project name: `walletapp`
   - Database password: (save this!)
   - Region: Choose closest to you
4. **Wait** 2-3 minutes for provisioning

### Getting Your Credentials

1. **Project Settings** → **API**
2. **Copy:**
   - `Project URL` → `VITE_SUPABASE_URL`
   - `anon public` key → `VITE_SUPABASE_ANON_KEY`
3. **Save** in `.env` file

### Setting Up Database Tables

The database schema includes:
- `users` - User profiles
- `accounts` - Bank/payment accounts
- `transactions` - Income/expense records
- `budgets` - Budget allocations
- `goals` - Savings goals

All tables have Row-Level Security (RLS) enabled for data protection.

**Tables are created automatically** when users first sign up. Alternatively, run setup scripts if provided.

---

## Deployment Options

### Option 1: Vercel (Recommended - Free)

**Best for:** Production apps with auto-scaling

1. **Go to** https://vercel.com
2. **Sign up** with GitHub/GitLab/Bitbucket
3. **Click** "New Project"
4. **Import repository** or connect folder
5. **Set build settings:**
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. **Add Environment Variables:**
   - Click "Environment Variables"
   - Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`
7. **Deploy!**

**Domain:** Auto-generated or connect custom domain
**Cost:** Free tier includes 100GB bandwidth/month

---

### Option 2: Netlify (Free)

**Best for:** Simple deployments with great DX

1. **Go to** https://netlify.com
2. **Sign up** with GitHub/GitLab
3. **Click** "Add new site" → "Import an existing project"
4. **Connect repository**
5. **Configure settings:**
   - Build command: `npm run build`
   - Publish directory: `dist`
6. **Set Environment Variables:**
   - Site settings → Build & deploy → Environment
   - Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`
7. **Deploy!**

**Domain:** Free .netlify.app subdomain
**Cost:** Free tier with generous limits

---

### Option 3: GitHub Pages (Free)

**Best for:** Static hosting

1. **Create repository** on GitHub
2. **Push code** to repository
3. **Go to** Settings → Pages
4. **Select** "GitHub Actions"
5. **Create** `.github/workflows/deploy.yml`:

```yaml
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

6. **Push to main branch**

**Domain:** `username.github.io/walletapp`
**Cost:** Free

---

### Option 4: Railway (Free Credits)

**Best for:** Backend-heavy apps

1. **Go to** https://railway.app
2. **Sign up** with GitHub
3. **Create new project** → "Deploy from GitHub repo"
4. **Select repository**
5. **Railway detects** build automatically
6. **Add environment variables** in Railway dashboard
7. **Deploys automatically**

**Domain:** Auto-generated Railway domain
**Cost:** $5/month free credits (usually enough)

---

### Option 5: Self-Hosted (Advanced)

**Requirements:**
- VPS (DigitalOcean, Linode, AWS, etc.)
- Node.js server (PM2, Forever, or Systemd)
- Nginx or Apache reverse proxy
- SSL certificate (Let's Encrypt free)

**Basic setup:**
```bash
# SSH into server
ssh user@your-server.com

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install nodejs

# Clone repository
git clone your-repo
cd walletapp
npm install

# Build
npm run build

# Install PM2 (process manager)
sudo npm install -g pm2

# Start app
pm2 start "npm run preview" --name walletapp

# Configure Nginx reverse proxy
sudo apt install nginx
# Edit /etc/nginx/sites-enabled/default
```

---

## Environment Variables

### Required Variables
```env
# Supabase
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIs...
```

### Optional Variables
```env
# Analytics (if using)
VITE_ANALYTICS_ID=your_analytics_id

# Feature flags
VITE_ENABLE_EXPORT=true
VITE_ENABLE_REPORTS=true
```

### Important Notes
- Variables prefixed with `VITE_` are exposed to frontend (safe for public keys)
- Never include secret keys in frontend code
- Use `.env.local` for local development (not committed to git)
- Use deployment platform's env var settings for production

---

## Troubleshooting

### Issue: "Missing environment variables"
**Solution:**
- Check `.env` file exists in project root
- Verify `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are set
- Restart dev server: `npm run dev`
- Rebuild: `npm run build`

### Issue: "Cannot connect to Supabase"
**Solution:**
- Verify Supabase project is active
- Check URL format: `https://[project-id].supabase.co`
- Ensure CORS is enabled in Supabase
- Test connection in browser console:
```javascript
import { createClient } from '@supabase/supabase-js'
const supabase = createClient(url, key)
supabase.auth.getSession().then(console.log)
```

### Issue: "Authentication fails"
**Solution:**
- Verify email is valid format
- Check password is 6+ characters
- Ensure Supabase email provider is enabled
- Check RLS policies allow access

### Issue: "Build fails"
**Solution:**
- Delete `node_modules` and `package-lock.json`
- Run `npm install` again
- Check TypeScript errors: `npm run typecheck`
- Review build output for specific errors

### Issue: "Data not persisting"
**Solution:**
- Check Supabase connection is working
- Verify RLS policies allow INSERT/UPDATE
- Check browser console for 403 errors
- Ensure authenticated user owns the data

---

## Performance & Security

### Performance Optimization

1. **Image Optimization**
   - Use modern formats (WebP)
   - Compress before uploading
   - Use CDN for static assets

2. **Code Splitting**
   - Vite automatically handles this
   - Dynamic imports for large features
   - Lazy load components

3. **Caching Strategy**
   - Browser caching for static assets
   - Service worker for offline support
   - Cache API responses strategically

### Security Best Practices

1. **Never commit secrets**
   ```bash
   # Add to .gitignore
   .env
   .env.local
   .env.*.local
   ```

2. **Use environment variables**
   - All API keys via env vars
   - Different keys for dev/prod
   - Rotate keys regularly

3. **Enable RLS**
   - All tables must have RLS enabled
   - Verify policies restrict access properly
   - Test with unauthenticated users

4. **HTTPS Required**
   - All production deployments use HTTPS
   - Redirect HTTP to HTTPS
   - Update API endpoints to use HTTPS

5. **Rate Limiting**
   - Implement on backend
   - Prevent brute force attacks
   - Monitor for suspicious activity

6. **Data Validation**
   - Validate on both client and server
   - Sanitize user inputs
   - Use type checking (TypeScript)

---

## Post-Deployment Checklist

- [ ] Environment variables configured correctly
- [ ] Supabase project URL and keys updated
- [ ] Database tables created and RLS enabled
- [ ] SSL/HTTPS certificate valid
- [ ] Custom domain configured (if using)
- [ ] Email verification working
- [ ] Backups configured in Supabase
- [ ] Error logging enabled
- [ ] Performance monitored
- [ ] Security headers configured

---

## Additional Resources

- **Supabase Docs:** https://supabase.com/docs
- **Vite Docs:** https://vitejs.dev
- **React Docs:** https://react.dev
- **Tailwind CSS:** https://tailwindcss.com
- **Vercel Docs:** https://vercel.com/docs
- **Netlify Docs:** https://docs.netlify.com

---

## Support

For issues:
1. Check Supabase status: https://status.supabase.com
2. Review browser console for errors
3. Check deployment platform logs
4. Verify environment variables are set
5. Consult documentation links above

**Questions?** Refer to the SETUP_INSTRUCTIONS.md for quick reference or check source code documentation.
