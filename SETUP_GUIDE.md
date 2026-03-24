# 📱 My Cupboard PWA — Setup Guide

## What you get
- ✅ Installable on your phone (works like a real app)
- ✅ Works offline
- ✅ Syncs across all devices via YOUR Google Drive
- ✅ Only you can access your data
- ✅ Free forever

---

## STEP 1 — Host the app on GitHub Pages (5 minutes, free)

### 1.1 Create a GitHub account
Go to https://github.com and sign up (free).

### 1.2 Create a new repository
1. Click the **+** button → "New repository"
2. Name it: `my-cupboard`
3. Set it to **Public** ← important for free hosting
4. Click **Create repository**

### 1.3 Upload your files
1. Click **"uploading an existing file"** link
2. Drag and drop ALL these files:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder (with icon-192.png and icon-512.png)
3. Click **Commit changes**

### 1.4 Enable GitHub Pages
1. Go to your repo → **Settings** tab
2. Scroll down to **Pages** section
3. Under "Source", select **main** branch → **/ (root)**
4. Click **Save**
5. Wait 2 minutes, then your app is live at:
   `https://YOUR-USERNAME.github.io/my-cupboard`

---

## STEP 2 — Set up Google Drive Sync (10 minutes)

### 2.1 Get a Google OAuth Client ID
1. Go to https://console.cloud.google.com
2. Create a new project (call it "My Cupboard")
3. Go to **APIs & Services** → **Enable APIs**
4. Search and enable **Google Drive API**
5. Go to **APIs & Services** → **Credentials**
6. Click **Create Credentials** → **OAuth 2.0 Client ID**
7. Application type: **Web application**
8. Name: My Cupboard
9. Under **Authorized JavaScript origins**, add:
   `https://YOUR-USERNAME.github.io`
10. Click **Create** → Copy the **Client ID**

### 2.2 Set up OAuth consent screen
1. Go to **OAuth consent screen**
2. Choose **External** user type
3. Fill in app name: "My Cupboard"
4. Add your Gmail as a test user
5. Save

### 2.3 Add your Client ID to the app
1. Open `index.html` in a text editor (Notepad is fine)
2. Find this line (near the top of the `<script>` section):
   ```
   const GOOGLE_CLIENT_ID = 'YOUR_CLIENT_ID.apps.googleusercontent.com';
   ```
3. Replace `YOUR_CLIENT_ID` with the Client ID you copied
4. Save the file
5. Re-upload `index.html` to GitHub (same way as before)

---

## STEP 3 — Install on your phone

### Android (Chrome):
1. Open Chrome → go to `https://YOUR-USERNAME.github.io/my-cupboard`
2. Tap the **3-dot menu** (top right)
3. Tap **"Add to Home Screen"**
4. Tap **Add** → Done! 🎉

### iPhone (Safari):
1. Open Safari → go to your app URL
2. Tap the **Share button** (box with arrow)
3. Scroll down → tap **"Add to Home Screen"**
4. Tap **Add** → Done! 🎉

---

## STEP 4 — Use the app
1. Open the app from your home screen
2. Tap **"Continue with Google"** → sign in
3. Your data will automatically save to your Google Drive
4. Open on any other device, sign in → data is synced!

---

## 🔒 Is my data private?
YES. Your clothes data is stored in a special **hidden "appDataFolder"** in YOUR Google Drive.
- No one else can see it
- The app cannot see any other files in your Drive
- Even if someone visits your GitHub URL, they see the app but NOT your data

---

## ❓ Need help?
If you get stuck on any step, just ask Claude and describe which step you're on!
