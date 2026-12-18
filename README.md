# Chinatown Pipe & Drain

A simple, responsive one-page plumbing business website built with Astro and configured for Cloudflare Workers static asset hosting.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

The production site is generated in `dist/`.

## Deploy to Cloudflare Workers

```bash
npm run deploy
```

For Git-based automatic deployments, connect this repository to **Workers Builds** in Cloudflare and use:

- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

The repository includes `wrangler.jsonc`, which publishes the static `dist/` directory as a Workers static asset deployment.

## Before launch — replace the demo details

This repository currently contains sample business information. Update these items before publishing:

1. Replace `(213) 555-0148` in `src/pages/index.astro` with the real business phone number.
2. Confirm the business name and exact service area.
3. Confirm which plumbing services are actually offered.
4. Connect the service request form to a real inbox or request-management service. At present, it intentionally displays a notice and does not send or store submissions.
5. Add the business's real address, license details, hours, and any claims only after they are verified.
6. Add real job photos and a favicon/logo if available.

Do not publish the placeholder phone number as a real contact number.
