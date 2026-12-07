# WalletApp - Advanced Personal Finance Manager

## Files Available

### 1. WalletApp-Web.zip (130 KB)
Complete web application ready to deploy. Contains:
- Production build in `dist/` folder
- Full source code in `src/` folder
- All configuration files

## Quick Start - Web Version

### Option A: Deploy to Vercel (Recommended)
1. Extract WalletApp-Web.zip
2. Go to vercel.com and sign up
3. Click "New Project" → Import Git Repository (or connect your folder)
4. Set build command: `npm run build`
5. Set output directory: `dist`
6. Deploy!

### Option B: Deploy to Netlify
1. Extract WalletApp-Web.zip
2. Drag and drop the `dist` folder to Netlify
3. Done! Your site is live

### Option C: Local Development
```bash
# Extract the zip file
unzip WalletApp-Web.zip
cd project

# Install dependencies
npm install

# Set up environment variables
# Create .env file with:
# VITE_SUPABASE_URL=your_supabase_url
# VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Setup Instructions

### 1. Create Supabase Project
- Go to https://supabase.com
- Create new project
- Copy your project URL and anon key
- Create `.env` file with these values

### 2. Configure Database & Auth
- Run the migration SQL in Supabase SQL Editor.
- **CRITICAL for Mobile (Password Reset):**
  1. Go to **Authentication** -> **URL Configuration**.
  2. Add `smartspend://update-password` to the **Redirect URLs** list.
  3. Ensure your **Site URL** is set correctly (or use `http://localhost` for dev).
  4. Without this, password reset links will fail in the browser instead of opening the app.

### 3. Test the App
- Create account with email and password
- Add transactions, budgets, and goals
- View analytics and reports

## Features

### Core Features
- User authentication (email/password)
- Multiple account management
- Transaction tracking (income/expense)
- Budget creation and tracking
- Savings goals management
- Analytics and spending patterns
- Data export

### Advanced Features
- Category-wise spending analysis
- Monthly/yearly reports
- Budget alerts
- Goal progress tracking
- Multi-currency support
- Account balance management

## Technology Stack
- React 18 with TypeScript
- Tailwind CSS for styling
- Supabase for backend
- Vite for build tooling
- Lucide React for icons

## Security Features
- Row-level security on all database tables
- Secure authentication with Supabase
- Encrypted data storage
- Session management
- User data privacy controls

## Mobile Access
This web app is fully responsive and works on:
- Desktop browsers
- Tablets
- Smartphones
- Can be installed as PWA (install button in browser)

## APK for Android
For native Android app:
1. Extract the zip file
2. Install Android Studio and Android SDK
3. Run: `npx cap add android`
4. Run: `npx cap build android`
5. Open in Android Studio and build APK

## Troubleshooting

### "Missing Supabase environment variables"
- Create `.env` file in project root
- Add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
- Restart dev server

### Authentication not working
- Check Supabase connection
- Verify email is valid
- Check password is at least 6 characters

### Transactions not saving
- Check Supabase database connection
- Verify RLS policies are enabled
- Check browser console for errors

## Support
For issues or questions, check the source code documentation
or consult the Supabase documentation at https://supabase.com/docs

## License
Built for advanced personal finance management
