# mashrufehsan.com

A one-page portfolio for **Md. Mashruf Ehsan**, built with [Astro](https://astro.build).

## Run it

```sh
pnpm install
pnpm dev
```

Open <http://localhost:4321>.

## Build

```sh
pnpm build
pnpm preview
```

The static output is written to `dist/`. Deploy that folder to any static host
(Cloudflare Pages, Netlify, Vercel, GitHub Pages) with `pnpm build` as the build
command.

## Edit

- Page content and links: `src/pages/index.astro`
- Styles, colors, and layout: `src/styles/global.css`
- Site URL and metadata: `astro.config.mjs`, `src/layouts/Layout.astro`
- Favicon: `public/favicon.svg`

The contact address is currently set to `hello@mashrufehsan.com` in
`src/pages/index.astro` — change it if that is not your email.
