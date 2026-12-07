# Android Studio Setup Guide - Smart Spend

## ✅ All Errors Fixed

The following issues have been resolved:
- ✅ **Build errors** - Fixed missing `@babel/runtime` dependency
- ✅ **CreateProcess error=2** - Removed hardcoded JDK path
- ✅ **Gradle version mismatch** - Downgraded to stable version 8.2
- ✅ **Android SDK compatibility** - Set to API 35
- ✅ **Network fetch issues** - Added cleartext traffic support

---

## 🚀 How to Run the App in Android Studio

### Step 1: Open the Project
```powershell
npx cap open android
```

This will automatically launch Android Studio with your project loaded.

### Step 2: Wait for Gradle Sync
- Look at the **bottom status bar** in Android Studio
- Wait for "Gradle Sync" to complete (usually 1-3 minutes first time)
- If you see any errors, go to **Build** → **Clean Project**, then **Build** → **Rebuild Project**

### Step 3: Select Your Device
- At the top center of Android Studio, you'll see a device dropdown
- Options:
  - **Physical Device**: Connect your phone via USB (enable USB Debugging in Developer Options)
  - **Emulator**: Click the dropdown → **Device Manager** → Create a new virtual device

### Step 4: Run the App
- Click the **Green Play Button** (▶️) at the top right
- Or press `Shift + F10`
- The app will install and launch on your device

---

## 🔧 Troubleshooting "Failed to Fetch" Error

The "Failed to fetch" error typically means the app cannot connect to Supabase. Here's how to fix it:

### Solution 1: Check Internet Connection
1. **On Emulator**: Make sure your PC has internet access
2. **On Physical Device**: 
   - Ensure WiFi/Mobile Data is enabled
   - Try opening a browser on the device to confirm connectivity

### Solution 2: Verify Supabase Credentials
Your Supabase credentials are configured in `.env`:
```
VITE_SUPABASE_URL=https://xiuxilekfnuoaudfueoi.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Test if Supabase is accessible:**
1. Open your browser
2. Visit: `https://xiuxilekfnuoaudfueoi.supabase.co`
3. You should see a Supabase response (not an error page)

### Solution 3: Check Android Network Permissions
I've already added these to `AndroidManifest.xml`:
- ✅ `INTERNET` permission
- ✅ `ACCESS_NETWORK_STATE` permission
- ✅ `usesCleartextTraffic="true"` (allows HTTP if needed)

### Solution 4: Rebuild After Changes
Whenever you modify code, you MUST rebuild:
```powershell
npm run build
npx cap sync android
```
Then in Android Studio: **Build** → **Rebuild Project**

### Solution 5: Check Logcat for Detailed Errors
1. In Android Studio, open **Logcat** (bottom panel)
2. Filter by: `com.smartspend.com`
3. Look for red error messages
4. Common errors:
   - `ERR_CLEARTEXT_NOT_PERMITTED` → Already fixed with `usesCleartextTraffic`
   - `Network request failed` → Check internet connection
   - `401 Unauthorized` → Check Supabase credentials

---

## 📱 Testing the App

### First Launch
1. The app will show a **Login/Signup** screen
2. Create a new account with:
   - Email
   - Password
   - Full Name
3. After signup, you'll be logged in automatically

### Features to Test
- ✅ **Dashboard** - View financial health score and pie charts
- ✅ **Transactions** - Add income/expenses
- ✅ **Budgets** - Set category budgets
- ✅ **Analytics** - View spending trends
- ✅ **Predictions** - AI-driven insights and recommendations
- ✅ **Investments** - Track investment portfolio

---

## 🔄 Development Workflow

### Making Code Changes
1. Edit files in `src/` folder
2. Run build command:
   ```powershell
   npm run build && npx cap sync android
   ```
3. In Android Studio: Click **Run** (▶️) again

### Viewing Console Logs
- **Browser Console**: Open DevTools in Chrome/Edge
- **Android Logcat**: In Android Studio → Logcat panel
- **App Crash Logs**: Check the red error overlay on the device

---

## 🐛 Common Issues & Fixes

### Issue: "App keeps crashing on startup"
**Fix:**
1. Open Logcat in Android Studio
2. Look for the error message
3. Most common: Missing environment variables
4. Verify `.env` file exists and has correct values

### Issue: "Gradle build failed"
**Fix:**
1. **Build** → **Clean Project**
2. **Build** → **Rebuild Project**
3. If still failing, delete `android/.gradle` folder
4. Restart Android Studio

### Issue: "Device not showing in dropdown"
**Fix:**
- **Physical Device**: 
  1. Enable Developer Options (tap Build Number 7 times in Settings → About Phone)
  2. Enable USB Debugging
  3. Reconnect USB cable
- **Emulator**: Create one via **Device Manager**

### Issue: "White screen after login"
**Fix:**
1. Check Logcat for errors
2. Verify Supabase connection
3. Clear app data: Settings → Apps → Smart Spend → Clear Data

---

## 📊 App Architecture

### Frontend (React + TypeScript)
- **UI Framework**: React with Tailwind CSS
- **Charts**: Recharts library
- **State**: React Context API
- **Routing**: React Router

### Backend (Supabase)
- **Database**: PostgreSQL with Row Level Security
- **Authentication**: Email/Password + Phone OTP
- **Real-time**: Supabase Realtime subscriptions

### Mobile (Capacitor)
- **Bridge**: Capacitor 8.x
- **Platform**: Android (can extend to iOS)
- **WebView**: Chromium-based

---

## 🎯 Next Steps

1. **Test all features** on your device
2. **Report any bugs** you encounter
3. **Customize** the app (colors, categories, etc.)
4. **Deploy** to Google Play Store (requires signing key)

---

## 📞 Need Help?

If you're still seeing "Failed to fetch":
1. Share the **Logcat output** (filter by your app)
2. Confirm your **Supabase project status** (is it paused/deleted?)
3. Test the app in a **web browser** first: `npm run dev`

The app is now fully configured and ready to use! 🎉
