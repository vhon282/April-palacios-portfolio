# 🚀 Step-by-Step Guide: Copy Portfolio to GitHub

This guide will walk you through copying your portfolio website to GitHub and making it live on the internet.

## 📋 Prerequisites

Before starting, make sure you have:
- [ ] A GitHub account (create one at https://github.com if you don't have one)
- [ ] Git installed on your computer
- [ ] All portfolio files in a folder on your computer

## 🔧 Step 1: Install Git (if not already installed)

### Windows:
1. Download Git from https://git-scm.com/download/win
2. Run the installer with default settings
3. Open "Git Bash" from Start menu

### Mac:
1. Open Terminal
2. Type: `git --version`
3. If not installed, it will prompt you to install

### Linux:
```bash
sudo apt update
sudo apt install git
```

## 🌐 Step 2: Create GitHub Repository

1. **Go to GitHub.com and sign in**
2. **Click the "+" icon** in the top right corner
3. **Select "New repository"**
4. **Fill in repository details:**
   - Repository name: `april-palacios-portfolio`
   - Description: `Professional IT Specialist Portfolio Website`
   - Make it **Public** (required for free GitHub Pages)
   - **DO NOT** check "Add a README file" (we already have one)
   - **DO NOT** add .gitignore or license (we have these too)
5. **Click "Create repository"**

## 📁 Step 3: Prepare Your Local Files

1. **Open Terminal/Command Prompt/Git Bash**
2. **Navigate to your portfolio folder:**
   ```bash
   cd /path/to/your/portfolio/folder
   # Example: cd C:\Users\YourName\Desktop\april-portfolio
   ```
3. **Verify all files are present:**
   ```bash
   ls -la
   # You should see: index.html, styles.css, script.js, etc.
   ```

## 🔄 Step 4: Initialize Git and Upload to GitHub

### Copy and paste these commands one by one:

1. **Initialize Git repository:**
   ```bash
   git init
   ```

2. **Add all files:**
   ```bash
   git add .
   ```

3. **Create first commit:**
   ```bash
   git commit -m "Initial commit: Complete portfolio website with futuristic theme"
   ```

4. **Set main branch:**
   ```bash
   git branch -M main
   ```

5. **Connect to your GitHub repository:**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/april-palacios-portfolio.git
   ```
   **⚠️ IMPORTANT:** Replace `YOUR_USERNAME` with your actual GitHub username!

6. **Push to GitHub:**
   ```bash
   git push -u origin main
   ```

### 🔐 If prompted for credentials:
- **Username:** Your GitHub username
- **Password:** Your GitHub personal access token (not your regular password)

## 🔑 Step 5: Create Personal Access Token (if needed)

If GitHub asks for a password:

1. **Go to GitHub.com → Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. **Click "Generate new token (classic)"**
3. **Set expiration:** 90 days or No expiration
4. **Select scopes:** Check "repo" (full control of private repositories)
5. **Click "Generate token"**
6. **Copy the token** (you won't see it again!)
7. **Use this token as your password** when Git asks

## 🌐 Step 6: Enable GitHub Pages

1. **Go to your repository on GitHub**
2. **Click "Settings" tab** (in your repository, not your profile)
3. **Scroll down to "Pages" section** (left sidebar)
4. **Under "Source":**
   - Select "Deploy from a branch"
   - Choose "main" branch
   - Select "/ (root)" folder
5. **Click "Save"**
6. **Wait 2-5 minutes** for deployment

## 🎉 Step 7: Access Your Live Website

Your website will be available at:
```
https://YOUR_USERNAME.github.io/april-palacios-portfolio
```

**Example:** If your username is "aprilpalacios", your site will be:
```
https://aprilpalacios.github.io/april-palacios-portfolio
```

## 🔄 Step 8: Making Updates Later

When you want to update your website:

1. **Make changes to your local files**
2. **Save all changes**
3. **In terminal, run:**
   ```bash
   git add .
   git commit -m "Update: describe what you changed"
   git push origin main
   ```
4. **Your live site will update automatically in 1-2 minutes**

## 🛠️ Troubleshooting Common Issues

### Problem: "Permission denied" error
**Solution:** Make sure you're using your personal access token, not your regular password.

### Problem: "Repository not found"
**Solution:** Double-check your repository URL and username spelling.

### Problem: "Git command not found"
**Solution:** Install Git following Step 1 instructions.

### Problem: Website not loading after enabling Pages
**Solution:** Wait 5-10 minutes. GitHub Pages can take time to deploy initially.

### Problem: Changes not showing on live site
**Solution:** 
1. Check if your git push was successful
2. Wait 2-3 minutes for GitHub Pages to update
3. Try refreshing with Ctrl+F5 (hard refresh)

## 📞 Need Help?

If you encounter issues:

1. **Check GitHub Status:** https://www.githubstatus.com/
2. **GitHub Pages Documentation:** https://docs.github.com/en/pages
3. **Contact GitHub Support:** https://support.github.com/

## ✅ Success Checklist

After completing all steps, verify:
- [ ] Repository created on GitHub
- [ ] All files uploaded (11 files total)
- [ ] GitHub Pages enabled
- [ ] Website loads at your GitHub Pages URL
- [ ] All navigation links work
- [ ] Contact form displays properly
- [ ] Particle animations are working
- [ ] Site is responsive on mobile

## 🎯 Quick Command Summary

For future reference, here are the essential commands:

```bash
# Initial setup (one time only)
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main

# For updates (use these when making changes)
git add .
git commit -m "Update: description of changes"
git push origin main
```

---

## 🌟 Congratulations!

Once completed, you'll have:
- ✅ Professional portfolio website live on the internet
- ✅ Custom GitHub Pages URL
- ✅ Version control for all your code
- ✅ Easy way to make updates
- ✅ Professional online presence

**Your portfolio is now ready to share with potential employers and clients!**

---

*Need help with any step? The commands above are tested and ready to copy-paste!*
