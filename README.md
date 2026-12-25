# PMX3D Website
A website for the Parametrix3D product series.

## Hosting

This site is hosted on GitHub Pages from this repo. Pushes to `main` build and deploy it with GitHub Actions. GitHub Pages can use only one custom domain, so extra domains are redirected to the site rather than attached to the repo. The project URL `https://deanstein.github.io/pmx-website/` also redirects to the canonical URL and keeps the original path.

### Domains

Canonical URL: https://www.parametrix3d.com/

- `parametrix3d.com` is registered at Domain.com. DNS is hosted at Network Solutions and points the domain at GitHub Pages. GitHub Pages redirects the bare domain to `www` and keeps the original path.
- `pmx3d.com` is registered at Domain.com, but DNS is on FatCow. FatCow redirects `pmx3d.com` and `www.pmx3d.com` to `https://parametrix3d.com` and keeps the original path. GitHub Pages then redirects that request to the canonical `www` URL.

## Development

### First time install

```bash
yarn install
```

### Run dev

```bash
yarn run dev
```

### Build production


```bash
yarn run build
```

### Preview production
```bash
yarn run preview
```