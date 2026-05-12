# Awais Sufi Animated 3D Portfolio

A modern animated portfolio website built with React, Vite, Three.js, React Three Fiber, and Motion. The project presents a visually rich personal portfolio experience with a 3D hero section, interactive service showcase, horizontal portfolio gallery, and contact form integration.

## Overview

This portfolio is designed to highlight Awais Sufi's work, services, and professional profile through a smooth single-page experience. It combines scroll-based animation, lazy-loaded sections, 3D assets, and responsive layouts to create a polished developer/designer portfolio.

## Features

- Animated hero section with 3D visuals
- Personal branding for Awais Sufi
- Interactive services section with 3D model switching
- Animated project portfolio gallery
- Contact form powered by EmailJS
- Lazy-loaded page sections for better performance
- Responsive styling for desktop and mobile views
- Production-ready Vite build setup

## Tech Stack

- React 18
- Vite
- Three.js
- React Three Fiber
- React Three Drei
- Motion
- React LazyLoad
- React Type Animation
- EmailJS
- ESLint

## Project Structure

```text
.
├── public/
│   ├── *.png, *.jpg          # Images and visual assets
│   ├── *.glb                 # 3D model assets
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── contact/          # Contact form and SVG illustration
│   │   ├── hero/             # Hero section, 3D shape, speech bubble
│   │   ├── portfolio/        # Portfolio project gallery
│   │   └── services/         # Services, counters, and 3D model containers
│   ├── App.jsx               # Main page composition
│   ├── index.css             # Global styles
│   └── main.jsx              # React entry point
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

Install Node.js before running the project. A current LTS version is recommended.

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The app will start with Vite and provide a local development URL in the terminal.

### Production Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## EmailJS Setup

The contact form uses EmailJS and expects the following environment variables:

```env
VITE_SERVICE_ID=your_emailjs_service_id
VITE_TEMPLATE_ID=your_emailjs_template_id
VITE_PUBLIC_KEY=your_emailjs_public_key
```

Create a `.env` file in the project root and add your EmailJS credentials. Vite exposes only variables prefixed with `VITE_`.

## Main Sections

- **Hero**: Introduces Awais Sufi with animated typography, social links, certificate badge, and 3D visuals.
- **Services**: Displays service categories, counters, and interactive 3D models.
- **Portfolio**: Showcases selected projects in an animated gallery layout.
- **Contact**: Provides a form for visitors to send messages.

## Available Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production-ready build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |

## Deployment

This project can be deployed to any static hosting platform that supports Vite builds, such as Vercel, Netlify, GitHub Pages, or Cloudflare Pages.

Build command:

```bash
npm run build
```

Output directory:

```text
dist
```

## Customization

- Update personal text and labels in `src/components/hero/Hero.jsx`
- Update service content in `src/components/services/Services.jsx`
- Update project cards in `src/components/portfolio/Portfolio.jsx`
- Replace images and 3D models in the `public/` directory
- Adjust global styles in `src/index.css`

## License

This project is private and intended for personal portfolio use.
