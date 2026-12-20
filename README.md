# La Aguja de Oro

Local SEO website for a tailoring and clothing-alterations workshop in Avilés (Asturias, Spain).
Live site: [laagujadeoro.vercel.app](https://laagujadeoro.vercel.app)

## What it does

- Home page with the workshop's story, services and contact (phone and WhatsApp)
- One landing page per service (`/servicios/[slug]`): trousers, dresses, jackets and coats, zips, repairs
- Gallery, experience, FAQ and contact pages
- Spanish legal pages: aviso legal, privacidad and cookies
- Custom 404 page

## SEO

- Metadata and Open Graph image per page (`opengraph-image.tsx`)
- `LocalBusiness`, opening hours and FAQ structured data (JSON-LD)
- `sitemap.ts`, `robots.ts`, web manifest and `llms.txt`
- All business data (address, hours, phone) lives in one file: `src/lib/business.ts`

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4
- Deployed on Vercel

## Project structure

```
src/
  app/          routes (one folder per page)
  components/   layout, sections, ui, seo
  lib/          business data, services, FAQ
```

## Local setup

```bash
git clone https://github.com/le3shiri/laagujadeoro.git
cd laagujadeoro
npm install
npm run dev
```

Open http://localhost:3000.
