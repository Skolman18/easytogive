# Testing

```sh
node scripts/agent/agent.mjs verify
```

This runs the checks in `agent.config.json` that apply to what the task changed:

| Check | What it covers |
| --- | --- |
| File check | Changed files can be read, no leftover merge marks |
| Type check | `npx tsc --noEmit` |
| Build | The production build, with placeholder settings where real ones are missing |

On December 28, 2026 the type check and build passed on `main`. There are no automated tests yet (see T-002), so a pass doesn't prove that money is handled right.

For anything near a payment, use Stripe's test mode and a separate Supabase project, and say in the handoff what you tried. Never test against the live site.

`npm run lint` isn't one of the checks. It already reports 258 errors on `main`. Don't add new ones to the files you change.
