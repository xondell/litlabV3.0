# LitLab V3.0

QR-connected multimedia literature learning: book pages combine descriptions, characters and student-created media. This repository preserves the V3 implementation; [LitLab V4.5](https://github.com/xondell/LitLabV4.5) is a separate evolution with Supabase and subscription infrastructure.

## Implemented stack

| Area | Implementation |
|---|---|
| Application | Next.js 16 · React 19 · TypeScript |
| Database | Prisma 6 · SQLite |
| Authentication | NextAuth credentials provider · bcrypt password hashing |
| Cover uploads | Local `public/uploads` directory |
| UI | Tailwind CSS 4 · Zustand audio state |
| Language resources | English, Russian, Romanian and French files in `src/messages` |

The active server actions use Prisma, and the authentication routes use NextAuth. Supabase packages remain in the dependency manifest, but this branch has no `supabase/schema_v2.sql` or Supabase migration directory. Do not use the V4.5 database instructions to initialize V3.

## Local setup

```bash
git clone https://github.com/xondell/litlabV3.0.git
cd litlabV3.0
npm ci
```

Create `.env` for Prisma:

```dotenv
DATABASE_URL="file:./dev.db"
```

Create `.env.local` for NextAuth, replacing the placeholder with a generated secret:

```dotenv
NEXTAUTH_URL=http://localhost:3000/litlab/api/auth
NEXTAUTH_SECRET=replace-with-a-generated-secret
```

Generate a secret with `openssl rand -base64 32`. Initialize a local database and the upload directory:

```bash
npx prisma generate
npx prisma db push
mkdir -p public/uploads
npm run dev
```

Open [http://localhost:3000/litlab](http://localhost:3000/litlab). [next.config.ts](next.config.ts) sets the `/litlab` base path and `standalone` output. The SQLite path is resolved relative to `prisma/schema.prisma`.

## Commands

```bash
npm run lint
npm run build
npm run start
```

`npm run start` requires a completed build. No test script is declared in [package.json](package.json).

## Source guide

| Area | Location |
|---|---|
| Book catalog and detail pages | [src/app](src/app) |
| Book queries and creator actions | [src/lib/actions.ts](src/lib/actions.ts) |
| Prisma model | [prisma/schema.prisma](prisma/schema.prisma) |
| Credentials authentication | [NextAuth route](src/app/api/auth/%5B...nextauth%5D/route.ts) |
| Registration | [Registration route](src/app/api/auth/register/route.ts) |
| Protected creator routes | [src/proxy.ts](src/proxy.ts) |
| Shared interface | [src/components](src/components) |

## Deployment considerations

This implementation writes its SQLite database and uploaded covers to local disk. A deployment needs persistent writable storage for both; ephemeral serverless storage will not preserve them reliably. Validate registration, login, the `/litlab` base path, book publishing and cover uploads in the intended hosting environment.

## Command reference for this checkout

Install dependencies with `npm ci` from the repository root. The commands below are declared in the checked-in manifest.

| Command | Runs |
| --- | --- |
| `npm run dev` | `next dev` |
| `npm run build` | `next build` |
| `npm run start` | `next start` |
| `npm run lint` | `eslint` |

No automated test script is declared in this package; build/lint commands do not replace interaction checks.
