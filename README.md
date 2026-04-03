# LaunchOps Hub for Netlify

A Nuxt 4 internal tool for product marketing and launch operations teams, adapted for Netlify deployment.

## Stack summary

- Nuxt 4 application
- Standard Nitro server routes for API behavior
- Netlify as the deployment target
- Netlify Blobs in place of NuxtHub storage primitives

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

## Repository and deployment workflow

- `main` is the production branch.
- Use feature branches and pull requests for non-trivial changes.
- Enable Netlify preview deploys for non-main branches.
- After merge, confirm or trigger a production deploy in Netlify.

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

## Environment variables

The current feature set does not require custom secrets or build variables.

A tracked `.env.example` is included so future variables can be documented without exposing real values. If the app later adds third-party APIs or external storage, document each variable by:

- where it is consumed (build, runtime/functions, preview, or production)
- whether it is public or secret
- whether the value differs across environments

## Deploy to Netlify

This project is intended to build with:

```bash
pnpm build
```

Recommended Netlify settings:

- Production branch: `main`
- Preview deploys: enabled for non-main branches
- Forms: disabled unless form handling is added later

## Troubleshooting

- If local behavior differs from Netlify, retry with `pnpm dev:netlify`.
- If storage features fail after future code is added, confirm Netlify Blobs access is configured for the deployed environment.
- If a deploy succeeds but runtime routes fail, check Functions/runtime-scoped variables before changing build settings.

## Compatibility notes

- Do not reintroduce `hubKV()` or `hubBlob()` in Netlify-targeted code.
- Keep storage and data access portable unless a Netlify-only implementation is intentional.
- If relational data is added later, prefer an external database provider rather than forcing it into blob storage.
