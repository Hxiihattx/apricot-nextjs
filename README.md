# Apricot Driving School - Next.js Migration

This project is a Next.js App Router migration of the original Lovable/Vite React export.

## Run locally

```bash
npm install
npm run dev
```

## Build for production

```bash
npm run build
npm run start
```

## Deploy to Vercel

1. Push this project to GitHub.
2. Import the repository into Vercel.
3. Framework preset: **Next.js**
4. Build command: `next build`
5. Output setting: leave default.

## Notes

- No environment variables are required for the current static/WhatsApp-driven site.
- Booking and contact forms open WhatsApp with prefilled messages, matching the original site behaviour.
- Assets from the original `src/assets` folder were moved to `public/assets` for cleaner Next.js asset handling.
- Static routes and service detail pages are pre-rendered where appropriate.
