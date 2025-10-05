# Netlify Deployment Guide for AgriVerse

## 🚀 Quick Deployment Steps

### Method 1: Drag & Drop (Fastest)
1. **Build your project** (if not already built):
   ```bash
   cd project
   npm run build
   ```

2. **Go to [Netlify](https://netlify.com)**
3. **Drag and drop** the `dist` folder directly onto the Netlify dashboard
4. **Your site will be live** in seconds!

### Method 2: Git Integration (Recommended)
1. **Push your code to GitHub** (if not already done)
2. **Connect to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Choose GitHub and select your repository
   - Set build settings:
     - **Build command**: `npm run build`
     - **Publish directory**: `dist`
     - **Node version**: 18

### Method 3: Netlify CLI
1. **Install Netlify CLI**:
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify**:
   ```bash
   netlify login
   ```

3. **Deploy from project directory**:
   ```bash
   cd project
   netlify deploy --prod --dir=dist
   ```

## 🔧 Environment Variables Setup

After deployment, configure these environment variables in Netlify:

1. **Go to Site Settings** → **Environment Variables**
2. **Add these variables**:

```
VITE_API_BASE_URL=https://your-backend-api.herokuapp.com/api
VITE_APP_NAME=AgriVerse
VITE_APP_VERSION=1.0.0
VITE_DEV_MODE=false
VITE_DEBUG_LOGGING=false
```

**Firebase Configuration** (if using Firebase):
```
VITE_FIREBASE_API_KEY=your_actual_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

**Supabase Configuration** (if using Supabase):
```
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## 📁 Files Created for Deployment

- ✅ `netlify.toml` - Netlify configuration
- ✅ `public/_redirects` - SPA routing support
- ✅ `.env.production` - Production environment template

## 🌐 Custom Domain (Optional)

1. **In Netlify Dashboard**:
   - Go to **Domain Settings**
   - Click **Add custom domain**
   - Enter your domain name
   - Follow DNS configuration instructions

## 🔄 Automatic Deployments

With Git integration:
- **Every push to main branch** = automatic deployment
- **Pull requests** = preview deployments
- **Branch deployments** for testing

## 🛠️ Troubleshooting

### Build Fails?
- Check Node.js version (should be 18+)
- Ensure all dependencies are in `package.json`
- Check build logs in Netlify dashboard

### Routing Issues?
- The `_redirects` file handles SPA routing
- All routes redirect to `index.html`

### Environment Variables Not Working?
- Make sure variables start with `VITE_`
- Redeploy after adding new variables
- Check variable names match your code

## 📊 Performance Optimization

The `netlify.toml` includes:
- ✅ Static asset caching (1 year)
- ✅ HTML file caching (no cache)
- ✅ Security headers
- ✅ SPA redirect rules

## 🎯 Your Site Will Be Live At:
`https://your-site-name.netlify.app`

## 🆘 Need Help?

- **Netlify Docs**: https://docs.netlify.com
- **Vite Deployment**: https://vitejs.dev/guide/static-deploy.html
- **React Router**: https://reactrouter.com/en/main/guides/deployment

---

**Ready to deploy? Choose your method and go live! 🚀**
