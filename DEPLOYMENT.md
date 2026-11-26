# Production readiness and deployment

## Current launch assessment

**Not ready for a public production launch.** The Vite production build is available, but this workspace has no production Supabase project, sports-data API/proxy, Gemini key, deployment credentials, or public domain configured. The site currently uses sample sports records as fallbacks. Community, membership history, AI responses, and account persistence require external configuration and cannot be live-verified here.

## Hosting recommendation

Use **Cloudflare Pages Free** for the current Vite SPA and Pages Function backend. `wrangler.toml` identifies the `dist` output directory, `functions/api/assistant.ts` serves the AI endpoint, `public/_redirects` enables client-side routes, and `public/_headers` adds baseline security headers and `noindex` for known management routes. There are no Cloudflare credentials or account configuration in this workspace, so deployment was not attempted and no public URL exists.

Build command: `npm run build`  
Output directory: `dist`

Set the public Supabase URL and anon/publishable key in Cloudflare Pages build variables only after creating and securing the production Supabase project. Add `GEMINI_API_KEY`, `GEMINI_MODEL`, and optionally `SPORTS_API_BASE_URL`/`SPORTS_API_KEY` as server-side Pages Function variables or secrets; details are in [`AI_ASSISTANT_SETUP.md`](./AI_ASSISTANT_SETUP.md). Set `VITE_SPORTS_API_BASE_URL` only after a real server-side sports-data proxy is deployed; never put provider secrets in `VITE_*` variables. The current `.env.example` intentionally leaves that API base blank.

## Functional scope and data source audit

| Area | Current implementation | Production limitation |
| --- | --- | --- |
| Home, news, matches, match detail, teams, players | Existing React routes and sports data hooks | Fallback records are explicitly fictional/sample; no production provider URL is configured |
| Search | Client-side search over local/sample/currently loaded records | Not a complete or authoritative searchable dataset |
| Authentication | Supabase Auth client used by community/membership | No project credentials; sign-in, session persistence, RLS behavior, and recovery flows are untested |
| Favorites | Not implemented | No persistent favorite model or UI found |
| Personalized feed | Not implemented | No feed service or feature found |
| Community | Supabase-backed community pages, policies, and migration are present | Requires the community migration and a configured Supabase project; live permissions and account isolation have not been tested |
| Premium | Membership UI, migration, and server-side entitlement RPCs are present | No billing provider; alert delivery and premium content data providers are absent |
| AI Assistant | Responsive chat UI, Gemini Pages Function, request throttling, optional sports-data retrieval, and RLS-protected conversation-history schema are implemented | Requires Gemini server secret, Cloudflare Pages Functions deployment, optional normalized sports API proxy, Supabase config/migration for saved history. No real Gemini request or database isolation test was possible |
| Registrations, management, venues, tournaments, and medical/official records | Several local prototype flows save in browser storage and visibly identify demo/local data | Not shared across devices and not suitable as authoritative public records; admin/organizer roles are not backed by a central production authorization service |

Community and membership SQL policies restrict writes/reads by authenticated user and moderation role, and membership cannot be changed through browser table writes. SQL was inspected locally but not applied to a live Supabase project. `VITE_SUPABASE_ANON_KEY` is a public client key; it is safe only when paired with correctly applied RLS. A Supabase service-role key must never be placed in frontend variables.

## Security, SEO, and reliability preparation

- `.gitignore` excludes `.env` files; the checked-in `.env.example` contains placeholders only.
- Provider API credentials are documented as server-only. No API proxy implementation or production provider key exists.
- `public/_headers` adds `nosniff`, same-origin referrer policy, clickjacking protection, and disables unused browser permissions. These headers need to be verified on the deployed host.
- `public/robots.txt` excludes known account and management routes from crawlers. `X-Robots-Tag` is set for these routes too. These are indexing directives, **not access control**.
- Route-specific page titles and descriptions, Open Graph defaults, and an SVG favicon are included.
- A sitemap is intentionally not generated until the real public domain is selected; publishing a guessed or placeholder canonical host would be harmful to indexing.
- React rendering errors now show a reload state and are written to the browser console. No remote error-monitoring account or DSN is configured.

## Backups and recovery

Before launch, enable and verify scheduled Supabase backups/PITR appropriate to the selected plan, and retain an administrator-controlled database export outside the web deployment. Test restoring a backup to a separate project before relying on it. Static frontend deployments can be rolled back through the hosting provider's prior deployment history. Recovery credentials should be held outside this repository.

## Required launch actions

1. Select the production domain and create the Cloudflare Pages site.
2. Configure Supabase Auth redirect/callback URLs and email delivery; apply the community migration, then the membership migration, and verify RLS using separate accounts and an administrator.
3. Configure a real, authorized sports data source through a server-side proxy; validate API schema and content rights. Do not remove sample labels until verified live data is being served.
4. Decide how organizer/admin authorization and shared records will work before exposing management flows as authoritative.
5. Add an actual sitemap using the final domain, deploy, verify headers, SSL, deep links, mobile layouts, production provider requests, backups, and monitoring.
6. Configure a server-side Gemini key and confirm provider quota/billing settings without enabling paid use unintentionally; configure Cloudflare edge-level AI endpoint rate limiting in addition to the function's per-isolate throttling.
7. Only then run live account-isolation and end-to-end flows and assess launch readiness again.
