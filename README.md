# bddkit-telemetry

The collector behind `https://telemetry.bddkit.dev`: a Cloudflare Worker that takes the payload `bddkit` sends (`POST /v1/run`), validates it and forwards it to PostHog Cloud EU. Specification: section 8 of bddkit/bddkit#116; the fields per schema version: `docs/telemetry/payload.md` in bddkit.

- `src/schema.json` is the published schema: for each version the fields, their types and enum values. A new schema version is a new top-level entry.
- `resources.db` (the per-engine database counts) is optional: the core sends it up to the 0.4.x line and no longer sends it from the split release on, which counts database connections as `resources.plugins.db` instead. Both shapes are accepted under `schema` 2 and later.
- `resources.api` and `resources.srp` are optional the same way: the core drops its built-in HTTP API and SRP in the split release, which counts their instances as `resources.plugins.api` and `resources.plugins.srp`. Both shapes are accepted under `schema` 2 and later.
- A body of 8 KiB or more, invalid JSON, an unknown `schema`, a missing common field, a wrong type or an unknown enum value is a 400. Unknown keys are dropped, at any depth.
- Every accepted payload gets a 204 at once; the rate limit (600 a minute per IP) and the forwarding run after it. Over the limit the payload is dropped, still with a 204.
- PostHog gets `bddkit <command>`, a random `distinct_id` per event, `$process_person_profile: false`, `$geoip_disable: true`, the payload's fields and `country` from `CF-IPCountry`. No header of the request is copied, so no client address is sent.
- `test/fixtures/` are payloads written by a real `bddkit` build (`BDDKIT_TELEMETRY_LOG`); a test requires each to pass unchanged, so a field added to bddkit and forgotten in the schema fails here.

## Deploy

Cloudflare builds and deploys the Worker from this repository (Workers & Pages, Import a repository, deploy command `npx wrangler deploy`); every push to `main` deploys. The custom domain and the rate-limit binding come from `wrangler.toml`.

Set once, in the Worker's Settings, Variables and Secrets: the secret `POSTHOG_TOKEN`. It is never in this repository.

In the PostHog EU project: discard client IP data on, the GeoIP transformation off, a billing limit at the free tier.

`npm test` needs only Node 22.
