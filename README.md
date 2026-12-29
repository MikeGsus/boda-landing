# boda-landing

Single-page wedding website built with Next.js and TypeScript, designed to look like a newspaper front page. The site content is in Spanish.

[Live demo](https://boda-landing.vercel.app/)

## What it includes
- Newspaper-style header and cover story with the couple's photo and invitation
- Countdown to the wedding date
- Save the date with an "add to Google Calendar" button
- Gift registry with store links and copy-to-clipboard buttons
- Event details: venue with embedded Google Map, dress code, and adults-only notice
- Schedule for the ceremony, reception, and dinner, with a map for the chapel
- RSVP through WhatsApp: two buttons (attending / not attending) open WhatsApp with a pre-filled message, and the sender picks the contact. There is no form or backend
- Responsive layout for mobile and desktop

## Stack
Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui components, deployed on Vercel

## Run it locally
```bash
npm install
npm run dev
```

Open http://localhost:3000

## Notes
Built for a real wedding held on April 5, 2025, so the countdown has already ended. The bank details, RSVP phone number, and gift registry links have been removed or replaced with placeholders for privacy.

## License
[MIT](LICENSE)
