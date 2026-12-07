---
name: audit
description: Perform comprehensive audit of interface quality across accessibility, performance, theming, and responsive design. Generates detailed report of issues with severity ratings and recommendations.
user-invokable: true
args:
  - name: area
    description: The feature or area to audit (optional)
    required: false
---

Run systematic quality checks and generate an audit report that actually finishes. Don't fix issues - document them for other commands to address. Breadth over depth: a complete pass over the full scope beats an exhaustive pass that stalls partway through.

**First**: Use the frontend-design skill for design principles and anti-patterns.

## Scope & Strategy

1. **Determine scope.** If `area` is given, audit only that area and go deep. If not, scope is the whole app (`app/`, `components/`, `lib/`) — but see the budget rule below.
2. **Enumerate before reading.** Use Glob to list the files in scope first. Don't discover files by wandering — work through a known list so coverage doesn't dead-end on whatever file you opened first.
3. **Grep-first detection.** For each category below, run the listed Grep patterns across the scope to find candidate hits. Only open full files that a pattern flagged, plus shared/central files (design tokens, layout, shared UI primitives) that affect many screens. Don't read every file end-to-end looking for problems.
4. **Budget for large scope.** If enumeration turns up more files than you can actually open (rough guideline: more than ~40 files in scope), sample instead of reading all of them: every page/route, every shared component, and a representative few of any repeated pattern (e.g. 3-4 of a dozen similar cards). State in the report which directories were fully covered vs. sampled.
5. **Always produce the report.** If you're running out of room, cut remaining depth, not the report — finish with what you have and say explicitly what wasn't covered, rather than leaving the audit incomplete.

## Diagnostic Scan

Use Grep for these first; only inspect full files on a hit or when central to the scope.

1. **Accessibility (A11y)**
   - `onClick=` on `<div`/`<span` (should be a `<button>`)
   - `<img` without `alt=`
   - `<input` without an associated `<label` or `aria-label`
   - Custom interactive components (not native `<button>`/`<a>`/`<input>`) without `role=`/`aria-*`
   - Only check contrast ratios (4.5:1, 7:1 AAA) on text spots a grep hit or manual review actually flags — don't compute it for every element

2. **Performance**
   - `width:`/`height:`/`top:`/`left:` inside `transition`/`animate`/keyframe contexts (should animate `transform`/`opacity` instead)
   - `<img` without `loading=` or Next.js `<Image` usage where a plain `<img>` would do
   - Prefer running the existing lint/build (`npm run lint`, `npm run build`) for unused imports/dependencies over manually hunting for them
   - Flag missing `useMemo`/`memo` only where there's a concrete reason (expensive computation, large list, visible re-render issue) — not speculatively

3. **Theming**
   - Hex codes (`#[0-9a-fA-F]{3,6}`) and `rgb(`/`hsl(` literals outside the design-token source
   - Any color not in CLAUDE.md's token list (`#faf9f6`, `#1a7a4a`, `#e8f5ee`, `#e5e1d8`, `#1a1a18`, `#5c5b56`)
   - Dark mode: only relevant if the app has a dark mode — confirm before flagging "broken dark mode"

4. **Responsive Design**
   - Fixed pixel widths (`width:\s*\d+px`) not inside a `max-width` or media query
   - Interactive elements with computed height/padding below the 44px touch-target rule from CLAUDE.md
   - Horizontal scroll risk: wide fixed-width elements inside flex/grid containers without `overflow` handling

5. **Anti-Patterns (CRITICAL)** - Check against the **DON'T** guidelines in the frontend-design skill (AI color palette, gradient text, glassmorphism, hero metrics, card grids, generic fonts, gray on color, nested cards, bounce easing, redundant copy). Spot-check representative screens rather than every file — these patterns are visually obvious once you've seen two or three instances.

## Report

Keep this proportional to scope so it actually finishes.

### Anti-Patterns Verdict
**Start here.** Pass/fail: does this look AI-generated? List specific tells. Be brutally honest.

### Executive Summary
- Total issues found (count by severity)
- Top 3-5 most critical issues
- Scope actually covered vs. sampled/skipped (be explicit)
- Recommended next steps

### Findings

**Critical & High severity** — full detail for each:
- **Location**: file/component/line
- **Category**: Accessibility / Performance / Theming / Responsive
- **Description** and **Impact**: what it is, how it affects users
- **WCAG/Standard**: if applicable
- **Recommendation** and **Suggested command** (prefer: /animate, /quieter, /optimize, /adapt, /clarify, /distill, /delight, /onboard, /normalize, /audit, /harden, /polish, /extract, /bolder, /critique, /colorize — or other installed skills you're sure exist; never invent commands)

**Medium & Low severity** — one line each, grouped by pattern, not individually detailed:
- e.g. "Hard-coded hex colors instead of tokens (12 files): `components/OrgCard.tsx`, `app/discover/page.tsx`, ..."

### Systemic Patterns
Recurring problems across files (e.g. "touch targets consistently <44px across the mobile nav").

### Positive Findings
Brief — what's working well, worth replicating elsewhere.

### Recommendations by Priority
1. **Immediate**: Critical blockers
2. **Short-term**: High-severity (this sprint)
3. **Medium-term**: Quality improvements (next sprint)
4. **Long-term**: Nice-to-haves

**NEVER**:
- Report issues without explaining impact
- Give every Medium/Low finding the same full write-up as a Critical one — that's what stalls the audit before it finishes
- Skip positive findings
- Give generic recommendations
- Report false positives without verification
- Let exhaustive depth on one area stop you from covering the rest of the scope

Remember: a good audit covers the whole scope once, documents systematically, and prioritizes ruthlessly. Finishing a full pass beats a deep pass that runs out of room.
