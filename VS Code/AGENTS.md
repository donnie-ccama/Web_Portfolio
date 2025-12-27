# AGENTS.md

## Commands
- Start local dev: `supabase start` (requires Docker)
- Deploy edge function: `supabase functions deploy mailchimp-subscribe`
- Serve function locally: `supabase functions serve`
- Test single function: `curl -X POST 'http://127.0.0.1:54321/functions/v1/mailchimp-subscribe' -H 'Authorization: Bearer <anon_key>' -H 'Content-Type: application/json' -d '{"email":"test@example.com"}'`

## Architecture
- **Supabase Edge Functions**: Deno-based serverless functions in `supabase/functions/`
- **Integration**: Mailchimp API + Microsoft Power Apps
- Config: `supabase/config.toml` (project_id: VS_Code, ports: API 54321, DB 54322, Studio 54323)

## Code Style
- **Runtime**: Deno 2 with TypeScript (`.ts` files)
- **Imports**: Use JSR imports (`import "jsr:@supabase/functions-js/edge-runtime.d.ts"`)
- **Entry pattern**: `Deno.serve(async (req) => { ... })` for edge functions
- **Env vars**: Access via `Deno.env.get('VAR_NAME')` — never commit secrets
- **Response format**: Always return JSON with `Content-Type: application/json` header
- **Error handling**: Try/catch with structured JSON error responses
