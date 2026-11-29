# Policy Metrics website

The source code for https://policymetrics.co.uk.

The website is built with Astro and hosted on Cloudflare Workers.
It is a static website with no server-side application or database.

## Requirements

- Node.js 22.12.0 or later
- npm
- Git

## Project structure

| Directory or file | Purpose |
|---|---|
| src/pages/ | Website pages and content |
| src/layouts/ | Shared page layouts |
| src/styles/ | Global styling |
| src/data/ | Structured website data |
| public/ | Static assets |
| dist/ | Generated website |
| package.json | Dependencies and commands |
| package-lock.json | Locked dependency versions |
| astro.config.mjs | Astro configuration |
| wrangler.jsonc | Cloudflare deployment configuration |

## Local development

Install the locked dependencies:

    npm ci

Start the development server:

    npm run dev

## Production build

Generate the static website:

    npm run build

Preview the generated website locally:

    npm run preview

## Deployment

Cloudflare Builds is connected to the GitHub repository.
Changes pushed to the main branch trigger a production build
and deployment to Cloudflare Workers.

The build command is:

    npm run build

The deployment command is:

    npx wrangler deploy

Verify successful deployment in Cloudflare and check the live
website after publishing changes.

## Development workflow

1. Modify the source files.
2. Build and test locally.
3. Review changes using Git.
4. Commit verified changes.
5. Push to GitHub.
6. Verify the Cloudflare deployment.
7. Check the production website.

## Security and maintenance

Do not commit secrets, credentials or private operational
documentation to this repository.

Generated files and local tooling state are excluded from
version control.

## Technical documentation

- Astro: https://docs.astro.build/
- Cloudflare Workers: https://developers.cloudflare.com/workers/
- Git: https://git-scm.com/doc
