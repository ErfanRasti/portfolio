# Erfan Rasti — Portfolio

Source of my portfolio at **[erfanrasti.github.io/portfolio](https://erfanrasti.github.io/portfolio/)**.
My main site is [erfanrasti.github.io](https://erfanrasti.github.io).

Built on [GitProfile](https://github.com/arifszn/gitprofile) by Ariful Alam (MIT), with a
Highlights card, configurable awards title, Google Scholar / ORCID links and a refreshed look.

## Editing

All content lives in [`gitprofile.config.ts`](./gitprofile.config.ts): highlights, experience,
education, awards, publications and projects. Project images and detail pages are served from
erfanrasti.github.io.

```sh
npm ci
npm run dev     # http://localhost:5173/portfolio/
npm run build   # type-check + production build
```

Pushing to `main` deploys to GitHub Pages via `.github/workflows/deploy.yml`.

## License

[MIT](./LICENSE), following the upstream project.
