# Merchant Referral Form

A simple, responsive merchant referral form deployed on Vercel.

## Setup

1. **Push to GitHub:**
   - Create a new repository on GitHub
   - Run these commands in this directory:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/merchant-referral.git
   git push -u origin main
   ```

2. **Deploy to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Sign in with your GitHub account
   - Click "Add New" → "Project"
   - Select your `merchant-referral` repository
   - Vercel will auto-detect it as a static site
   - Click "Deploy"

3. **Configure API Endpoint:**
   - After deployment, go to your Vercel project settings
   - Under "Environment Variables", add:
     - **Name:** `API_ENDPOINT`
     - **Value:** Your production API URL (e.g., `https://api.example.com`)
   - Update the `PROD_API_BASE` variable in `public/index.html` if needed

## Local Development

```bash
npm install
npm run dev
```

Then open http://localhost:3000

## File Structure

- `public/index.html` - Main form (single-page static file)
- `vercel.json` - Vercel deployment configuration
- `package.json` - Project metadata
