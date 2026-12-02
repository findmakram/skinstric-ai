# Skinstric AI

A front-end rebuild of the Skinstric AI skincare brand site, focused on smooth animation and an onboarding flow. Built with Next.js, TypeScript, Tailwind CSS and GSAP.

**Live demo:** https://skinstric-ai.vercel.app

![Screenshot of Skinstric AI](./Skinstric.png)

## Features

- Animated preloader and landing page driven by GSAP timelines
- Introduction flow that asks for the visitor's name and city, with Google Places autocomplete for the location
- Toast notifications for validation and progress (react-toastify)
- Responsive layout built with Tailwind CSS
- Custom 404 page

## Tech stack

Next.js (App Router), React, TypeScript, Tailwind CSS, GSAP, `@react-google-maps/api`, react-toastify. Hosted on Vercel.

## Getting started

Requires Node.js 20.19+ (22 LTS recommended).

```bash
git clone https://github.com/findmakram/skinstric-ai.git
cd skinstric-ai
npm install
echo "NEXT_PUBLIC_GOOGLE_MAPS_PLACES_API_KEY=your-key" > .env.local
npm run dev   # http://localhost:3000
```

### Environment variables

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_GOOGLE_MAPS_PLACES_API_KEY` | Google Maps JavaScript API key with the Places API enabled |

This key ships to the browser. In Google Cloud, restrict it to your site's domains (HTTP referrers) and to the Maps JavaScript and Places APIs.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
app/page.tsx         Landing page
app/introduction/    Name and location onboarding
app/welcome/         Welcome screen
app/components/      Header, Button, Preloader, Blackbox
public/specifications/ Design specification (PDF)
```

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
