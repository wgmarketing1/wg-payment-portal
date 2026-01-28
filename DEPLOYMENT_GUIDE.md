# Complete Deployment Guide

## Step 1: Add Your Full Component Code

**IMPORTANT:** Replace the streamlined version in `src/PaymentPortal.jsx` with your complete 1800+ line component code.

1. Open `src/PaymentPortal.jsx`
2. Delete the current content
3. Paste your FULL PaymentPortal component code (the complete one from your document)
4. Save the file

## Step 2: Test Locally (Optional but Recommended)

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

This will open http://localhost:3000 - test the login and basic functionality.

## Step 3: Push to GitHub

### If you don't have Git installed:
1. Go to GitHub.com
2. Create a new repository called "wg-payment-portal"
3. Upload all files from the `payment-portal` folder

### If you have Git installed:
```bash
cd payment-portal
git init
git add .
git commit -m "Initial commit - W&G Payment Portal"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/wg-payment-portal.git
git push -u origin main
```

## Step 4: Deploy to Vercel

1. Go to [https://vercel.com/signup](https://vercel.com/signup)
2. Sign up with your GitHub account (it's free)
3. Click "New Project"
4. Import your "wg-payment-portal" repository
5. Vercel will auto-detect it's a Vite project
6. Click "Deploy" (no configuration needed!)
7. Wait 1-2 minutes for deployment
8. Copy your live URL (e.g., `https://wg-payment-portal.vercel.app`)

## Step 5: Embed in Wix

### Method 1: HTML Embed Element
1. In Wix Editor, click "+ Add" → "Embed Code" → "HTML iframe"
2. Paste this code:
```html
<iframe 
  src="https://YOUR-VERCEL-URL.vercel.app" 
  width="100%" 
  height="900px" 
  frameborder="0"
  style="border: none; overflow: hidden;">
</iframe>
```
3. Adjust height if needed (try 800px, 900px, or 1000px)
4. Publish your Wix site

### Method 2: Custom Code in Page
1. Go to your Wix page settings
2. Click "Advanced" → "Custom Code"
3. Add the same iframe code
4. Set it to load on "Page Load"

## Step 6: Test Your Live Portal

1. Visit your Wix site
2. You should see the Payment Portal embedded
3. Test login with: admin@portal.com / admin123
4. Add test cleaners and upload PDFs

## Updating Your Portal

Whenever you make changes:
1. Edit the code
2. Push to GitHub: `git push`
3. Vercel automatically redeploys (takes 1-2 minutes)
4. Your Wix embed updates automatically!

## Troubleshooting

**Issue:** Portal doesn't show in Wix
- Check the iframe src URL is correct
- Try a different height value
- Make sure Custom Code is set to "All Pages" or the specific page

**Issue:** Login doesn't work
- Check browser console for errors
- Verify your full PaymentPortal.jsx was uploaded
- Test the Vercel URL directly (outside Wix)

**Issue:** Vercel deployment fails
- Make sure package.json is in the root folder
- Check that src/PaymentPortal.jsx exists
- Verify src/main.jsx imports PaymentPortal correctly

## Need Help?

Common fixes:
- Clear browser cache
- Try in incognito/private browsing mode
- Check Vercel deployment logs for errors
