# Push Your Website to GitHub - Step by Step

## Your GitHub Details
- **Username:** rane37069-hub
- **Email:** rane37069@gmail.com
- **Repository Name:** Eco-Recycle
- **Repository URL:** https://github.com/rane37069-hub/Eco-Recycle.git

---

## Steps to Push Your Code

### Step 1: Open PowerShell in Your Project Folder
1. Open File Explorer
2. Navigate to: `C:\Users\Gaurav\OneDrive\Desktop\Waste Management & Recycling Information Website`
3. Hold **Shift** and **Right-click** in the folder
4. Select "Open PowerShell window here" or "Open in Terminal"

### Step 2: Configure Git (One-time setup)
Copy and paste these commands one by one:

```powershell
git config --global user.name "rane37069-hub"
git config --global user.email "rane37069@gmail.com"
```

### Step 3: Initialize Git Repository
```powershell
git init
```

### Step 4: Add All Files
```powershell
git add .
```

### Step 5: Create First Commit
```powershell
git commit -m "Initial commit: Waste Management & Recycling Website"
```

### Step 6: Create Repository on GitHub
*(You already did this!)*
- Repository: **Eco-Recycle**
- URL: `https://github.com/rane37069-hub/Eco-Recycle.git`

### Step 7: Connect to GitHub Repository
Use these commands:

```powershell
git remote remove origin
git remote add origin https://github.com/rane37069-hub/Eco-Recycle.git
git branch -M main
git push -u origin main
```

**Note:** You'll be asked to login to GitHub. Use your GitHub username and password (or Personal Access Token).

### Step 8: Enable GitHub Pages
1. Go to your repository: https://github.com/rane37069-hub/waste-management-website
2. Click **"Settings"** tab
3. Click **"Pages"** in left sidebar
4. Under "Source", select **"main"** branch
5. Click **"Save"**
6. Wait 1-2 minutes

### Step 9: Access Your Live Website
Your website will be live at:
```
https://rane37069-hub.github.io/Eco-Recycle/
```

---

## Quick Reference Commands

If you make changes later and want to update:
```powershell
git add .
git commit -m "Updated website"
git push
```

---

## Troubleshooting

### If Git asks for authentication:
1. GitHub now requires Personal Access Token instead of password
2. Go to: https://github.com/settings/tokens
3. Click "Generate new token (classic)"
4. Give it a name: "Waste Management Website"
5. Select scopes: **repo** (check all repo boxes)
6. Click "Generate token"
7. **Copy the token** (you won't see it again!)
8. Use this token as your password when Git asks

### If you get "git not recognized" error:
Close and reopen PowerShell, or restart your computer.

---

## All Commands in One Block (Copy-Paste)

```powershell
# Configure Git
git config --global user.name "rane37069-hub"
git config --global user.email "rane37069@gmail.com"

# Initialize and commit
git init
git add .
git commit -m "Initial commit: Waste Management & Recycling Website"

# Link to Eco-Recycle repository
git remote remove origin
git remote add origin https://github.com/rane37069-hub/Eco-Recycle.git
git branch -M main
git push -u origin main
```

---

**Need Help?** If you encounter any errors, let me know the exact error message!
