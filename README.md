# Satyajit Maity Portfolio

Premium React + Vite portfolio using the Midnight Black / Pure White / Golden Yellow system.

## Run locally

```bash
npm install
npm run dev
npm run build
npm run preview
```

## Personal assets

Place the real profile image at `public/images/satyajit-profile.webp` and the actual PDF at `public/resume.pdf`. The UI intentionally shows a branded initials frame until those real assets are supplied; it does not invent a portrait or resume.

## EmailJS

Copy `.env.example` to `.env` and set `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, and `VITE_EMAILJS_PUBLIC_KEY`. Without these values, the form validates and opens a mailto fallback instead of pretending a message was sent.

## Deploy to Vercel

Push the project to GitHub, import it in Vercel, use `npm run build` as the build command and `dist` as the output directory, then add the EmailJS environment variables. Netlify works with the same build settings.


The supplied portrait is included at `public/images/satyajit-profile.jpg` and is used in the hero section.
