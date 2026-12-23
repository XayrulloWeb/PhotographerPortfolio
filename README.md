<div align="center">

# Photographer Portfolio
**A photography portfolio with animated storytelling and visual galleries**

![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB) ![GSAP](https://img.shields.io/badge/GSAP-88CE02?logo=greensock&logoColor=000) ![Swiper](https://img.shields.io/badge/Swiper-6332F6?logo=swiper&logoColor=white)

</div>

## Experience

A media-focused React website for presenting a photographer's visual work. It uses animated image compositions, motion on the landing screen and a slider-based gallery page.

- Animated hero and image interactions built with GSAP.
- Gallery navigation with Swiper.
- Separate home and videos/gallery routes.
- Reusable navigation components and CSS layouts.

This is a visual portfolio, not a booking, media hosting or ecommerce platform.

## Run locally

The hosting configuration specifies Node.js 18. Install dependencies and start the development server:

```bash
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000).

| Command | Purpose |
| --- | --- |
| `npm run build` | Produce the static `build/` directory |
| `npm test` | Start the Create React App test runner |

## Source map

- [src/Pages/Home/Home.js](src/Pages/Home/Home.js) — animated landing page.
- [src/Pages/Videos/Videos.js](src/Pages/Videos/Videos.js) — media slider.
- [src/Layout/Navbar/Navbar.js](src/Layout/Navbar/Navbar.js) — navigation.
- [src/routes.js](src/routes.js) — route definitions.

Review the existing hosting configuration in [netlify.toml](netlify.toml) before publishing. The repository has a configured Vercel homepage; its availability is not asserted here.

## Media

Images and photographs are subject to the respective content owners' rights. Obtain permission before reusing photographs or republishing a portfolio under a different identity.
