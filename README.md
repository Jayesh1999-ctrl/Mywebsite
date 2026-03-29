# Jayesh Kumar Singh — Personal Portfolio Website

A polished, single-page portfolio website with tabbed navigation built from a legal CV.

## Files
- `index.html` — the complete website (self-contained, no build step needed)
- `vercel.json` — Vercel deployment configuration

---

## Deployment Guide

### Step 1 — Push to GitHub

```bash
# Create a new repo on github.com, then:
git init
git add index.html vercel.json README.md
git commit -m "Initial commit: portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

### Step 2 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in (use "Continue with GitHub")
2. Click **"Add New Project"**
3. Select your GitHub repository from the list
4. Vercel will auto-detect the config. Click **"Deploy"**
5. Your site will be live at `https://YOUR_REPO_NAME.vercel.app` within ~30 seconds

### Step 3 — (Optional) Custom Domain

In Vercel project settings → **Domains** → add your custom domain (e.g. `jayeshkrsingh.com`)

---

## Local Preview

Just open `index.html` in any browser — no server or build step required.
