# SmartWatt Mobile Web Prototype

A React + Vite browser prototype based on the SmartWatt Mobile Figma screens. The interface keeps the mobile-app navigation and visual language while using the full browser viewport. It includes demo-only navigation, device switches, mode selection, and visual placeholder interactions. No backend, authentication, or live IoT connection is included.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.

## Build

Run `npm run build`. The production site is generated in `dist/`.

## Deploy to GitHub Pages

This project uses relative asset paths (`base: './'`) so it can be hosted from a GitHub Pages project repository.

1. Create a GitHub repository and upload the contents of this folder.
2. In the repository, open **Settings → Pages**.
3. Choose **GitHub Actions** as the deployment source.
4. Add a workflow at `.github/workflows/deploy.yml` using the example below.
5. Push to the `main` branch. GitHub Actions will build and publish the site.

```yaml
name: Deploy SmartWatt prototype
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm install
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

## Prototype navigation

- Bottom navigation: Home, Energy, Security, Profile, and center Mode.
- Home cards link to Energy, Environment, Planner, Ask SmartWatt, Devices, and Alerts.
- Device switches and Home/Away mode are local demo state only.

## Design note

The app is presented as a full-screen responsive web interface, not inside a phone mockup. On smaller screens it follows the compact mobile layout; on larger screens the same mobile-first screen structure uses the available width without introducing a desktop sidebar or a redesigned dashboard.
