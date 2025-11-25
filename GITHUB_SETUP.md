# GitHub Setup Guide

This guide will help you upload the Freelance Invoice Generator to GitHub.

## Prerequisites

- Git installed on your computer
- GitHub account created
- GitHub CLI (optional but recommended)

## Option 1: Using GitHub CLI (Recommended)

### Step 1: Install GitHub CLI
Download from: https://cli.github.com/

### Step 2: Authenticate
```bash
gh auth login
```

### Step 3: Create Repository and Push
```bash
# Navigate to project directory
cd freelance-invoice-generator

# Create GitHub repository
gh repo create freelance-invoice-generator --public --source=. --remote=origin

# Add all files
git add .

# Commit
git commit -m "Initial commit: Freelance Invoice Generator"

# Push to GitHub
git push -u origin main
```

## Option 2: Using GitHub Web Interface

### Step 1: Create Repository on GitHub
1. Go to https://github.com/new
2. Repository name: `freelance-invoice-generator`
3. Description: "A simple, single-file web app for creating professional invoices"
4. Choose: **Public**
5. **DO NOT** initialize with README (we already have one)
6. Click "Create repository"

### Step 2: Push Local Repository
```bash
# Navigate to project directory
cd freelance-invoice-generator

# Add all files
git add .

# Commit
git commit -m "Initial commit: Freelance Invoice Generator"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/freelance-invoice-generator.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages (Optional)

To host the invoice generator online:

1. Go to your repository on GitHub
2. Click **Settings**
3. Scroll to **Pages** section
4. Under "Source", select **main** branch
5. Click **Save**
6. Your site will be live at: `https://YOUR_USERNAME.github.io/freelance-invoice-generator/`

## Step 4: Add Topics (Optional)

Add relevant topics to help others discover your project:
1. Go to your repository
2. Click the gear icon next to "About"
3. Add topics: `invoice-generator`, `freelance`, `javascript`, `single-page-app`, `vanilla-js`, `no-framework`

## Step 5: Create a Release (Optional)

```bash
# Tag the release
git tag -a v1.0.0 -m "First stable release"

# Push the tag
git push origin v1.0.0
```

Then on GitHub:
1. Go to **Releases**
2. Click **Draft a new release**
3. Select tag `v1.0.0`
4. Title: "v1.0.0 - Initial Release"
5. Description: Add release notes
6. Attach `index.html` as a downloadable asset
7. Click **Publish release**

## Project Structure

```
freelance-invoice-generator/
├── .git/                   # Git repository
├── .kiro/                  # Kiro specs (requirements, design, tasks)
│   └── specs/
│       └── freelance-invoice-generator/
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
├── .gitignore             # Git ignore rules
├── index.html             # Main application (single file)
├── README.md              # Project documentation
├── BLOG.md                # Blog post about the project
├── LICENSE                # MIT License
├── CONTRIBUTING.md        # Contribution guidelines
└── GITHUB_SETUP.md        # This file
```

## Useful Git Commands

```bash
# Check status
git status

# View commit history
git log --oneline

# Create a new branch
git checkout -b feature/new-feature

# Switch branches
git checkout main

# Pull latest changes
git pull origin main

# View remote URL
git remote -v
```

## Troubleshooting

### Authentication Issues
If you get authentication errors:
```bash
# Use GitHub CLI
gh auth login

# Or use personal access token
# Go to GitHub Settings > Developer settings > Personal access tokens
# Generate new token with 'repo' scope
# Use token as password when pushing
```

### Already Exists Error
If the repository already exists:
```bash
# Remove existing remote
git remote remove origin

# Add correct remote
git remote add origin https://github.com/YOUR_USERNAME/freelance-invoice-generator.git
```

## Next Steps

After uploading to GitHub:

1. **Add a description** to your repository
2. **Add topics** for discoverability
3. **Enable GitHub Pages** for live demo
4. **Share** the repository link
5. **Star** your own repo (why not? 😄)

## Support

If you encounter issues:
- Check GitHub's documentation: https://docs.github.com/
- GitHub CLI docs: https://cli.github.com/manual/
- Open an issue in this repository

---

**Ready to share your invoice generator with the world!** 🚀
