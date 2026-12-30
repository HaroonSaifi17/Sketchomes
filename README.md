# Sketchomes

![Angular](https://img.shields.io/badge/Angular-17425B?style=flat) ![Three.js](https://img.shields.io/badge/Three.js-16685F?style=flat) ![Tailwind](https://img.shields.io/badge/Tailwind-474779?style=flat) ![Bun](https://img.shields.io/badge/Bun-774654?style=flat)

A studio portfolio for interiors, with lazy-loaded projects and a panoramic viewer.

![Sketchomes preview](docs/preview.jpg)

## Getting started

Use Bun 1.5 and Node.js 22.12 or newer.

```sh
bun install --frozen-lockfile
bun run start
```

Open http://localhost:4200. Page routes live in `src/app/app.routes.ts`. The 360° viewer uses `src/assets/images/render.webp`.

Before deploying to another domain, update canonical and social links in `src/index.html`, `src/app/services/seo.service.ts`, `public/sitemap.xml` and `public/robots.txt`.

Run `bun run build` to create a production build.
