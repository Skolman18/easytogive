# EasyToGive — project rules

## Core principles
- Read the entire relevant codebase before making any changes (relevant means the files the task touches and what they use, not the whole repo)
- Make the minimum changes necessary to accomplish the task
- Never change files unrelated to the current task
- Always preserve existing functionality — never break what works

## Code quality
- Zero TypeScript errors before finishing any task
- Zero console errors before finishing any task
- Run the build and confirm it passes before reporting done
- Use existing patterns — do not invent new ones

## Stack
- Framework: Next.js 16 App Router
- Styling: Tailwind CSS — use existing design tokens
- Database: Supabase — use existing client patterns
- Payments: Stripe Connect — never change payment routing logic
- Email: Resend — send from receipts@easytogive.online
- Fonts: DM Serif Display (headings), DM Sans (body), DM Mono (code)

## Design system
- Background: #faf9f6
- Primary green: #1a7a4a
- Light green: #e8f5ee
- Border: #e5e1d8
- Text primary: #1a1a18
- Text secondary: #5c5b56
- No emojis in UI
- Minimum touch target: 44px height on all interactive elements

## Security
- Never expose API keys in client-side code
- Always use environment variables
- Rate limit all API endpoints
- Validate all user inputs server-side

## Git
- Commit after every completed task with a clear message
- Never push directly to main. Work on a task branch and open a pull request
- The `staging` branch hasn't been updated since March 20, 2026. Ask Seth before using it
- Main branch is production only

<!-- AGENT-WORKFLOW:START (shared by every project; `agent.mjs init` rewrites this part) -->

## Start here

Several AI tools take turns on this repo: Codex, Claude Code, Antigravity, OpenCode and local Ollama models. GitHub is the only shared memory, so work that isn't pushed doesn't exist for the next tool.

1. `node scripts/agent/agent.mjs status` shows every task, who has it and what's next.
2. `node scripts/agent/agent.mjs claim T-012 --as codex` takes a task in its own branch and folder, and prints its brief. To continue someone else's, use `resume`. Both tell you which `docs/rules/` files to read, if any.
3. Read the brief, the rule files it names and the files the task lists. Use `ARCHITECTURE.md` to find anything else. Don't scan the whole repo.
4. Work in small commits. After each finished step, run `handoff --status active` so nothing is lost if you're cut off.
5. `verify`, then `handoff`. When you're close to your usage limit, hand off first, as `paused`.

Commands and model choice: `docs/ai-workflow.md`. Tests: `TESTING.md`.

**Asked for something in chat with no task?** Make one and start it in one step: `new "Title" --level intermediate --files "path/a, folder/**" --goal ".." --done ".." --as codex`.

## Rules for every tool

- **Seth decides.** Only Seth approves merging to `main`, publishing, and anything that costs money. "Push live" means merge and publish; until he says it, stop at a draft pull request. `main` is the live site.
- **Keep what works.** Don't change features, looks, data or structure the task didn't ask for. If you spot something else, add a task for it.
- **Stay in your files.** Change only what the task's `files` line covers. If it must grow, edit the line and check `status` for overlap.
- **Never erase others' work.** No force pushes, no rewriting pushed commits, no deleting another tool's branch or folder, no pushing to `main`.
- **Passing checks only.** `gate` must pass before a pull request is called ready. Report failures as they are; never skip, delete or loosen a test to get a pass.
- **A second opinion on anything that matters.** Changes to payments and fees, receipts and email, legal and tax pages, sign-in, admin and the database, dependencies and settings, checks and these rules need a review by a different provider, or by Seth. The builder never reviews its own work.
- **Nothing that costs money.** No paid APIs, paid packages, new subscriptions, credit top-ups or usage-based overflow. At a limit, hand off instead.
- **No private data, no secrets.** Never put donor details, passwords or keys in code, tests, tasks, commits, pull requests or an AI chat. Use made-up data only.

<!-- AGENT-WORKFLOW:END -->
