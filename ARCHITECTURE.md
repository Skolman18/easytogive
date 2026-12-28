# Architecture

A map for finding the right file without scanning the repo. If a change makes this page wrong, fix it in the same task.

A giving marketplace built with Next.js (App Router), Supabase, Stripe Connect and Resend, hosted on Vercel. Donors split one gift across several nonprofits. EasyToGive never holds the money.

| Area | Look in |
| --- | --- |
| Home and browsing | `app/page.tsx`, `app/HomeClient.tsx`, `app/discover/`, `app/org/`, `lib/categories.ts` |
| Donor's portfolio, wallet and profile | `app/portfolio/`, `app/wallet/`, `app/profile/` |
| Payments | `app/api/create-payment-intent/`, `app/api/stripe/`, `lib/stripe-client.ts` |
| Receipts and email | `app/api/receipts/`, `app/receipts/`, `lib/generateReceiptPdf.ts`, `lib/email.ts` |
| Nonprofit sign-up and tools | `app/(onboarding)/`, `app/for-nonprofits/`, `app/api/org/`, `app/api/autofill-org/` |
| Admin | `app/admin/`, `app/api/admin/`, `lib/admin.ts`, `lib/admin-auth.ts` |
| Sign-in and page access | `app/auth/`, `proxy.ts`, `lib/supabase-*.ts` |
| AI helpers | `app/api/ai/`, `app/api/email-agent/` |
| Givebutter | `app/api/givebutter-import/`, `app/api/givebutter-sync/` |
| Legal and tax pages | `app/terms/`, `app/privacy/`, `app/compliance/`, `app/tax-faq/`, `app/tax-information/` |
| Shared parts and look | `components/`, `app/globals.css` |
| Database changes | `supabase/migrations/`, `scripts/migrate.ts`, types in `lib/database.types.ts` |

`docs/STAGING-AND-PRODUCTION.md` covers the two environments. `.agents/`, `.claude/` and `.superpowers/` hold design skills for AI tools, not app code.
