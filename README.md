# suzunn-portfolio

Personal portfolio built with Next.js, React, Tailwind CSS, and animated UI components. The site highlights profile information, selected projects, technical skills, certificates, and social/contact links in a single-page App Router layout.

## Tech Stack

- Next.js 15 with the App Router
- React 19 and TypeScript
- Tailwind CSS for styling
- Framer Motion, tsparticles, and custom UI components for motion and visual effects
- Radix UI primitives, Lucide, Tabler, and React Icons for interface elements

## Project Structure

```text
app/
  layout.tsx        Global metadata, fonts, favicon, and root shell
  page.tsx          Main single-page portfolio composition
components/
  Hero.tsx          Landing section
  About.tsx         Profile and background section
  Projects.tsx      Project cards and links
  Skills.tsx        Skills and tooling section
  ui/               Reusable visual and interaction components
public/
  *.svg             Technology logos
  *.png, *.jpg      Profile and project images
  *.pdf             Certificate assets
styles/
  fonts.css         Additional font declarations
```

## Local Development

Install dependencies and start the development server:

```bash
npm install
npm run dev
```

The app runs at [http://localhost:3000](http://localhost:3000).

## Quality Checks

Run the production build before publishing layout or dependency changes:

```bash
npm run build
```

The configured `npm run lint` script currently points to `next lint`, which is no longer available in this Next.js version. Use the build as the main local verification until the lint script is migrated to the current ESLint CLI.

## Editing Notes

- Update page sections through the top-level components in `components/`.
- Keep static images, logos, and certificates in `public/` so they can be referenced from the app with root-relative paths.
- When adding new animated or browser-only components, load them dynamically from `app/page.tsx` if they depend on client-side APIs.
- Keep portfolio copy concise; the page is designed as a focused single-page profile rather than a multi-page documentation site.

## Deployment

This repository can be deployed on Vercel or any platform that supports Next.js:

```bash
npm run build
npm run start
```
