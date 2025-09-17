# Dash Waitlist - Deployment Package

This is the complete deployment package for the Dash waitlist landing page.

## Quick Deploy to Vercel

1. **Upload your logo**: Replace `/public/figma-assets/fd6e62f2372050d7ee637a26bf23ab6d7e00d497.png` with your actual Dash logo file
2. **Push to GitHub**: Create a new repository and push this entire folder
3. **Deploy to Vercel**: Connect your GitHub repo to Vercel
4. **Set Environment Variables** in Vercel dashboard:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY` 
   - `SUPABASE_SERVICE_ROLE_KEY`

## Features Included

✅ Racing bib-style waitlist form  
✅ Real-time signup tracking  
✅ Admin dashboard (access via `?admin=true` or Ctrl+Shift+A)  
✅ Google Sheets export functionality  
✅ Live waitlist statistics  
✅ Mobile responsive design  
✅ Complete Supabase backend integration  

## Admin Access

- URL: `your-domain.com?admin=true`
- Keyboard shortcut: `Ctrl + Shift + A`

## Tech Stack

- **Frontend**: React 18 + Vite + Tailwind CSS v4
- **Backend**: Supabase Edge Functions (Hono server)
- **Database**: Supabase Postgres with KV store
- **Hosting**: Vercel (recommended)

## File Structure

```
├── App.tsx                 # Main app component
├── components/             # React components
│   ├── AdminDashboard.tsx  # Admin analytics dashboard
│   ├── HeroSection.tsx     # Hero section with form
│   ├── RacingBibForm.tsx   # Racing bib waitlist form
│   └── ui/                 # Reusable UI components
├── supabase/functions/     # Backend API routes
├── public/figma-assets/    # Logo and images
└── styles/globals.css      # Tailwind CSS styles
```

## Post-Deployment Setup

1. **Logo**: Upload your Dash logo to `/public/figma-assets/`
2. **Environment Variables**: Set up your Supabase credentials in Vercel
3. **Domain**: Configure your custom domain in Vercel
4. **Analytics**: Admin dashboard will show live signup data

## Support

The admin dashboard provides real-time analytics, CSV exports, and Google Sheets integration setup instructions.