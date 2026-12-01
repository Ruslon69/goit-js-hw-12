# Image Search

A JavaScript coursework application for searching Pixabay photos, browsing paginated results and opening images in a lightbox. Completed as part of the GoIT Fullstack Development programme.

[Open the live demo](https://ruslon69.github.io/goit-js-hw-12/)

## Preview

![Image Search showing Pixabay results for mountains](https://github.com/user-attachments/assets/f0d76c72-dcb1-4cab-aaf3-cb2a1c264908)

## What to try

1. Search for a term such as `mountains`.
2. Use **Load more** to append the next page of 15 results.
3. Select an image to open its larger preview.

The interface includes query validation, loading and error feedback, and an empty-results state.

## My contribution

This repository contains my GoIT JavaScript homework and revisions against the assignment requirements and mentor feedback. The focus is the search flow, interface behaviour and pagination. It is an educational project.

## Technologies

JavaScript, HTML, CSS, Vite and SimpleLightbox. The project builds on the [GoIT Vite template](https://github.com/goitacademy/goit-js-hw-template). Photo results are supplied by [Pixabay](https://pixabay.com/).

## Run locally

1. Run `npm ci`.
2. Create `src/.env.local` and set `VITE_PIXABAY_API_KEY` to your own Pixabay key. This file is ignored by Git and is used by Vite during development.
3. Run `npm run dev` and open the address printed in the terminal.

`npm run build` creates the production build in `dist`. For search in the built version, set `VITE_PIXABAY_PROXY_URL` to the proxy endpoint before building.

## GitHub Pages deployment

The Pages build sends search requests to a proxy. The proxy adds the Pixabay key on the server and calls Pixabay, so the deployed browser bundle does not need the key.

1. Use the `goit-js-hw-12` repository as the Git remote.
2. Create a Cloudflare Worker using [deploy/pixabay-proxy.mjs](./deploy/pixabay-proxy.mjs).
3. In the Worker settings, add the `PIXABAY_API_KEY` secret and a `PAGES_ORIGIN` text variable set to `https://ruslon69.github.io`. Deploy the Worker.
4. Under **Settings > Secrets and variables > Actions > Variables**, set `PIXABAY_PROXY_URL` to the HTTPS Worker endpoint including `/search`.
5. Under **Settings > Pages > Source**, select **GitHub Actions**. The workflow builds and publishes the site after a push to `main`.

After deployment, verify search on the live page.
