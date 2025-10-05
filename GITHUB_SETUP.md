# GitHub Setup Guide for AgriVerse

## 🚀 Upload Your Project to GitHub

### Step 1: Install Git (if not already installed)

**Download Git for Windows:**
1. Go to https://git-scm.com/download/win
2. Download and install Git
3. Restart your terminal/PowerShell

**Verify Installation:**
```bash
git --version
```

### Step 2: Initialize Git Repository

**Open PowerShell/Terminal in your project folder:**
```bash
cd "C:\Users\AKSHAY AHER\OneDrive\Desktop\Nasa Hackathon\project"
```

**Initialize Git:**
```bash
git init
```

**Configure Git (first time only):**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Step 3: Add Files to Git

**Add all files:**
```bash
git add .
```

**Commit your changes:**
```bash
git commit -m "Initial commit: AgriVerse NASA Farming Simulator"
```

### Step 4: Create GitHub Repository

1. **Go to GitHub.com** and sign in
2. **Click "New repository"** (green button)
3. **Repository name**: `agriverse-nasa-farming-simulator`
4. **Description**: `NASA Data-Driven Sustainable Farming Simulator - Educational web-based simulation game`
5. **Make it Public** (recommended for hackathon)
6. **Don't initialize** with README (we already have files)
7. **Click "Create repository"**

### Step 5: Connect and Push to GitHub

**Add remote origin:**
```bash
git remote add origin https://github.com/YOUR_USERNAME/agriverse-nasa-farming-simulator.git
```

**Push to GitHub:**
```bash
git branch -M main
git push -u origin main
```

### Step 6: Verify Upload

1. **Refresh your GitHub repository page**
2. **You should see all your files**
3. **Check that the structure looks correct**

## 📁 Repository Structure

Your GitHub repository should contain:
```
agriverse-nasa-farming-simulator/
├── src/                    # React source code
├── public/                 # Static assets
├── dist/                   # Built files (ready for deployment)
├── package.json           # Dependencies
├── vite.config.ts         # Vite configuration
├── tailwind.config.js     # Tailwind CSS config
├── netlify.toml           # Netlify deployment config
├── .gitignore            # Git ignore rules
├── README.md             # Project documentation
└── NETLIFY_DEPLOYMENT.md # Deployment guide
```

## 🔗 Next Steps After GitHub Upload

### Option A: Deploy to Netlify (Recommended)
1. **Go to [Netlify.com](https://netlify.com)**
2. **Click "New site from Git"**
3. **Connect GitHub** and select your repository
4. **Deploy settings**:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 18
5. **Deploy!**

### Option B: Use Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod --dir=dist
```

## 🎯 Repository Settings (Optional)

### Add Topics/Tags:
- `nasa-hackathon`
- `sustainable-farming`
- `react`
- `typescript`
- `agriculture`
- `education`
- `simulation`

### Add Repository Description:
```
🌍 AgriVerse - NASA Data-Driven Sustainable Farming Simulator

Educational web-based simulation game that teaches sustainable farming using real NASA open datasets. Players manage a virtual farm whose environment reacts to live satellite data.

Built with React, TypeScript, TailwindCSS, and integrated with NASA APIs.
```

## 🚨 Troubleshooting

### Git Not Found?
- Install Git from https://git-scm.com
- Restart your terminal
- Try `git --version` to verify

### Authentication Issues?
- Use GitHub CLI: `gh auth login`
- Or use Personal Access Token instead of password

### Push Rejected?
- Make sure you're pushing to the correct repository
- Check if repository exists on GitHub
- Verify remote URL: `git remote -v`

## 🎉 Success!

Once uploaded, your repository will be available at:
`https://github.com/YOUR_USERNAME/agriverse-nasa-farming-simulator`

**Ready to deploy to Netlify and go live! 🚀**
