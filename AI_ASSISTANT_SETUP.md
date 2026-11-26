# AI Sports Assistant setup

The assistant uses the **Google Gemini API** from a Cloudflare Pages Function. The browser only calls `/api/assistant`; the Gemini key is read from the server-side `GEMINI_API_KEY` binding and is never returned to the browser. The default model is `gemini-2.5-flash`; `GEMINI_MODEL` may override it.

## Local development

1. Build the Vite app: `npm run build`.
2. Copy `.dev.vars.example` to `.dev.vars` and add a Gemini API key. Keep `.dev.vars` out of source control.
3. Run Pages Functions locally with Wrangler Pages Dev, pointing it at `dist`. The `wrangler.toml` config sets the Pages output directory. Vite's normal dev server does not execute Cloudflare Pages Functions, so `/api/assistant` will not be available there.
4. Open `/assistant`. The `/api/assistant` GET response reports whether the AI key and sports-data base URL are configured, but never returns their values.

Do not add the provider key to `VITE_*` variables, frontend code, or a checked-in file. Provider quotas and billing terms vary; this project does not enable paid billing or send requests without a server-side key. Confirm the provider account's quota and billing settings before using a real key.

## Production setup

Deploy to Cloudflare Pages using Wrangler or a Git-connected Pages project. Configure the following as **server-side Pages Function secrets/variables**, not public Vite build variables:

- `GEMINI_API_KEY` (secret, required for AI answers)
- `GEMINI_MODEL` (optional; defaults to `gemini-2.5-flash`)
- `SPORTS_API_BASE_URL` (optional HTTPS base for the existing normalized sports API proxy)
- `SPORTS_API_KEY` (optional server-only bearer token for that trusted proxy)

The sports API should expose the existing normalized collection resources: `live-scores`, `matches`, `standings`, `teams`, `players`, and `news`. The function fetches only resources relevant to the user's latest question, caps the number and size of returned records, and treats their contents as untrusted reference data. No provider data endpoint is configured in this workspace, so live sports facts are unavailable until this is supplied.

The function applies request-size, message-count, message-length, timeout, and per-isolate IP throttles. The in-memory throttle is best-effort, not a globally shared quota; configure Cloudflare's edge-level rate limiting for the production endpoint. Gemini provider quota responses are reported without returning provider error payloads or credentials.

## Conversation history

Apply migrations in order: community (`20261126000000`), membership (`20261126010000`), assistant (`20261126020000`). Saved chat history requires the existing Supabase URL and public anon key plus the new assistant migration. Row-level security lets each signed-in user read, write, rename, and delete only their own conversations and messages. Guests can chat without an account; guest conversations are temporary in the current tab and are not sent to Supabase.

Chat content is saved only when a signed-in user has configured Supabase and the migration is applied. The model endpoint does not receive the user's account ID or session token. Users should not put private or sensitive personal information in their prompts.

Favorites and personalized-feed services are not implemented in the existing project, so they are not sent to the assistant.

## Verification

Without a Gemini server key, the endpoint responds with a clear `503 ai_not_configured` response; it does not fabricate an answer. Without the sports API base URL, current scores, results, standings, injuries, news, and statistics are explicitly marked unavailable when requested.
