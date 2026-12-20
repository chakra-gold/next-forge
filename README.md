# karma's next-forge

**Production-grade Turborepo template for Next.js apps.**

next-forge is a [Next.js](https://nextjs.org/) project boilerplate for modern web application. It is designed to be a comprehensive starting point for new apps, providing a solid, opinionated foundation with a minimal amount of configuration.

This repository is a snapshot of the upstream [next-forge](https://github.com/haydenbleasel/next-forge) template at **v2.9.3**, imported on 03/11/2024.

**Status:** inactive. One commit (03/11/2024); no commits since. The only later activity is Dependabot pull requests (last ones opened around February 2025), none merged.

## Recap (2024–2025)

- 03/11/2024: the next-forge template (v2.9.3) was imported as a single commit ("fiat lux").
- November 2024 to February 2025: Dependabot opened 25 dependency-bump pull requests (Next.js, Sentry, ESLint, Radix UI and others); 10 are still open and none was merged.
- No commits since 03/11/2024.

## What's inside

- `apps/`: `web` (marketing site), `app` (authenticated app), `api`, `docs`, `email` and `studio`
- `packages/`: `database` (Prisma with the Neon adapter), `design-system`, `email-templates`, `feature-flags`, `next-config` and `typescript-config`
- Turborepo with pnpm 9 and Next.js 15

## Local development

```sh
pnpm install
pnpm dev        # turbo dev
pnpm build      # turbo build
pnpm test       # turbo test
pnpm lint       # turbo lint
pnpm migrate    # prisma format, generate and db push in packages/database
```

Each app has its own `.env.example` with the variables it needs.

## Upstream

Clone the repo using:

```sh
npx next-forge init [my-project]
```

Then read the [docs](https://www.next-forge.com/docs) for more information.

---

2024 - [karma.yt](https://karma.yt)