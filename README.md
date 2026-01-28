# W&G Payment Portal

A React-based payment portal for managing cleaner payments, documents, and user management.

## Features
- Admin dashboard for managing cleaners and payments
- Cleaner portal for viewing payment documents
- User role management (Admin, Team Lead, Cleaner)
- PDF upload and management
- Document tracking (W9, Direct Deposit, COI, Background Check)
- Email notifications (simulated)

## Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Development Server
```bash
npm run dev
```

### 3. Build for Production
```bash
npm run build
```

## Deployment to Vercel

1. Push this code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel will auto-detect Vite and deploy
6. Get your live URL!

## Embedding in Wix

Add this HTML iframe code to your Wix page:

```html
<iframe 
  src="https://your-deployed-url.vercel.app" 
  width="100%" 
  height="900px" 
  frameborder="0"
  style="border: none;">
</iframe>
```

## Default Login Credentials

**Admin:**
- Email: admin@portal.com
- Password: admin123

**Team Lead:**
- Email: teamlead@portal.com
- Password: team123

## Tech Stack
- React 18
- Vite
- Lucide React (icons)
- Inline styling (no CSS dependencies needed)
