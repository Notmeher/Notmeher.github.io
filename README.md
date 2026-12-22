# Mehedi Hasan Nipu - Portfolio

Next.js portfolio with a home page, a research archive (`/research`) and a CV viewer (`/cv`).

## Development

```bash
npm install
npm run dev     # http://localhost:3000
npm run lint
npm run build
```

## Updating content

- Experience, projects, publications, skills and awards: `src/data/portfolio.ts`
- Home page research cards: publications marked `featured: true`
- CV: replace `public/files/Mehedi-Hasan-Nipu-CV.pdf` and update the page count and size in `src/app/cv/page.tsx`

## Deployment

A push to `main` deploys a static export to GitHub Pages (`.github/workflows/deploy-pages.yml`).

