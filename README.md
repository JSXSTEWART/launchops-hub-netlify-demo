# LaunchOps Hub for Netlify

A Nuxt 4 internal tool for product marketing and launch operations teams, adapted for Netlify deployment.

## What changed from the NuxtHub demo

- Replaced NuxtHub storage primitives with Netlify Blobs.
- Announcements are stored as JSON records in a dedicated blob store.
- Assets are stored as binary blobs plus JSON manifests for listing and content type handling.
- Redirect rules are stored in a strongly consistent blob store.
- The dashboard keeps the same cached summary endpoint and UI routes.

## Features

- Dashboard with cached launch metrics
- Announcement CRUD
- Asset uploads for screenshots and PDFs
- Redirect management with middleware enforcement

## Development

Install dependencies:

```bash
pnpm install
```

Run locally with standard Nuxt dev:

```bash
pnpm dev
```

Run with the Netlify local runtime when you want platform emulation:

```bash
pnpm dev:netlify
```

## Verification

```bash
pnpm lint
pnpm typecheck
pnpm build
```

## Deploy to Netlify

Create a new Netlify project, connect the Git repository, then deploy with the default build command:

```bash
pnpm build
```

No custom environment variables are required for the current feature set.
