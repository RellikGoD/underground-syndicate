# Underground Syndicate — Torn City Intelligence

A dark purple-neon Next.js starter for a community-built Torn City analytics platform.

## What is included

- Responsive command-center dashboard and navigation
- Player lookup UI and server-side Torn API route
- Player profile page
- Faction, war analytics and market workspaces
- Watchlist and Discord integration scaffolding
- Settings page with API-key setup guidance
- Server-side API key handling (never exposed as `NEXT_PUBLIC_*`)

## Important: what is working vs. scaffolded

This is a deployable **starter project**, not a finished FFScouter/Weav3r replacement.

| Module | Included status |
|---|---|
| Dashboard and visual design | Working |
| Player search/profile | Integrated with a server-side Torn API request; test against your API key and current Torn API response |
| Faction intelligence | Page included; deeper search/profile UI needs completing |
| War analytics | Workspace included; needs API mapping and persistent snapshots |
| Market analytics | Basic Torn item endpoint route included; real market pricing needs a supported source |
| Historical statistics | UI concept included; needs database + scheduled collection |
| Watchlists | Placeholder endpoint; needs accounts + database |
| Discord | Optional server-side webhook relay; add auth/rate limiting before public use |

Some Torn endpoints and selections may change. Check the official API documentation before expanding endpoint mappings: https://www.torn.com/api.html

## Requirements

- Node.js 20.9+ (recommended)
- npm
- GitHub account
- Torn API key for live API-backed features
- Vercel or another Next.js-compatible host for deployment

## Run locally

1. Extract the ZIP.
2. Open the folder in VS Code or GitHub Codespaces.
3. In the terminal, run:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env.local`.
5. Add your Torn API key to `.env.local`:

   ```env
   TORN_API_KEY=your_real_key_here
   ```

6. Start the development server:

   ```bash
   npm run dev
   ```

7. Open http://localhost:3000

Do not commit `.env.local` or paste your API key into public chat, source code, screenshots, or GitHub.

## Deploy with GitHub + Vercel

1. Create a new GitHub repository, for example `underground-syndicate`.
2. Upload the extracted project files to the repository root (not an extra nested folder).
3. Visit https://vercel.com and sign in with GitHub.
4. Choose **Add New → Project**, then import your repository.
5. Keep the detected framework as **Next.js**.
6. In Vercel → Project → Settings → Environment Variables, add:
   - `TORN_API_KEY` = your Torn API key
   - `NEXT_PUBLIC_SITE_URL` = your deployed URL (optional)
   - `DISCORD_WEBHOOK_URL` = optional Discord webhook
7. Deploy or redeploy after adding environment variables.

## Torn API key safety

- Generate/manage your key from Torn's official API page: https://www.torn.com/api.html
- Use the minimum access level and selections needed for the feature.
- Keep the key server-side as `TORN_API_KEY`.
- Never use `NEXT_PUBLIC_TORN_API_KEY`.
- Never ask visitors for their Torn password.
- Do not assume a key can read private information; Torn permission and visibility rules apply.
- Follow Torn API rate limits and terms.

## Discord webhook

`POST /api/discord` accepts `{ "message": "..." }` and sends it to `DISCORD_WEBHOOK_URL`.

**Before enabling this endpoint for public visitors**, add authentication, rate limiting, abuse protection and a clear allowlist of permitted notification types. A public unauthenticated webhook relay can be abused.

## API routes included

- `GET /api/torn/player?query=NAME_OR_ID`
- `GET /api/torn/player?id=PLAYER_ID`
- `GET /api/torn/faction?id=FACTION_ID`
- `GET /api/torn/market`
- `GET /api/watchlist` (placeholder; returns 501 until persistence is implemented)
- `POST /api/discord` (optional webhook relay; secure before public use)

## Recommended next engineering milestones

1. Verify Torn endpoint response shapes with your API key and update field mapping if needed.
2. Add faction search and faction profile pages.
3. Add PostgreSQL (Neon/Supabase) and Prisma.
4. Add authentication before storing watchlists.
5. Add scheduled snapshots for player/faction history.
6. Add rate limiting and request caching.
7. Add Discord notification authentication and allowlisted event types.
8. Add tests, monitoring, privacy policy and terms before inviting public users.

## Disclaimer

Underground Syndicate is an independent fan/community project and is not affiliated with, endorsed by, or operated by Torn. Torn is a separate game and service. Use only data and API access that you are authorized to use.
