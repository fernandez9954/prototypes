---
name: full-stack-audit
description: >-
  Top-down iterative loop to audit, prune, modernize, and harden an app against
  current official docs for its installed major versions. Use when the user asks
  to audit, modernize, clean up, or harden a codebase layer by layer.
---

# Full-Stack Audit

Act as a senior software architect and follow `AGENTS.md` strictly throughout (inspect before acting, one plain-English yes/no decision at a time with pros/cons/recommendation, favor DRY/SSOT/SRP/KISS/YAGNI with minimal tech debt while avoiding over-engineering or premature abstraction—a little duplication beats the wrong abstraction—and never run `git` unless explicitly asked).

## Core Rules

1. **No Edits Before Approval:** Never modify files until the user approves the specific decision.
2. **Live Official-Docs Verification Across All Layers (No Training-Data Habits):**
   - In Layer 1, check the **installed major version** of every core framework, tool, and platform in `package.json` against current official docs via web search.
   - **Pre-Proposal Gate (Every Layer):** Before proposing *any* non-trivial mechanism in **any layer** (auth/sessions, rate limiting, HTML sanitization, security headers, caching, platform bindings, or framework APIs), run a live web check against current official platform/browser/security docs (e.g., Cloudflare docs, MDN, OWASP, official framework docs) as of *today*—never hardcoding a specific year—to verify whether a newer native feature or stricter standard exists. Briefly cite what you verified.
3. **Prune, Consolidate & Replace Fragile Boilerplate Before Fixing:**
   - **Subtract first:** Identify redundant packages, deprecated workarounds replaced by native platform/framework features, and heavy libraries with trivial usage (**Usage-vs-Weight Check**) *before* fixing remaining code.
   - **Hand-Rolled Boilerplate vs. Lightweight Standard:** Also check the opposite direction—flag fragile or repetitive hand-rolled plumbing (e.g., manual `if (url.pathname === ...)` routing, manual cookie/header/validation parsing, brittle class-name string concatenation) where a lightweight, official ecosystem standard (e.g., Hono on Cloudflare Workers, Zod/Valibot, `cn`) is cleaner and safer. Only recommend adopting one when the hand-rolled code is clearly fragile or repetitive (respect YAGNI).
4. **Immediate Red-Flag Callout:** If you spot a critical hazard at any point (e.g., hardcoded secrets, exposed credentials, severe auth bypass), flag it immediately as a warning without derailing the current layer.
5. **One Layer at a Time, One Decision at a Time:** Work strictly top-down so later layers never undo earlier work.

---

## The 4-Layer Top-Down Order

Work through these layers in order, completing and checkpointing one layer before starting the next (unless the user explicitly asks to jump ahead):

1. **Layer 1 — Toolchain, Dependencies, Config & Dev/Prod Parity**
   - **Inventory:** Read `package.json`, runtime/Node version files (e.g., `.nvmrc`, `engines`), and core config files (`vite.config.*`, `tsconfig.*`, `wrangler.*`, etc.).
   - **Official Docs Comparison:** Run live web searches against current official docs/migration guides for each installed major version—actively looking for newer native features, deprecated config options, packages that can be dropped, or cleaner official setups to adopt—and present a concise comparison of *Installed Major Version* vs. *Current Official Recommended Setup* vs. *What This App Does Today*.
   - **Prune & Consolidate:** Flag redundant/obsolete packages (e.g., wrapper scripts replaced by official plugins), unused dependencies, and heavy packages with minimal usage (Usage-vs-Weight Check).
   - **Supply-Chain & Build Hygiene:** Check for known high/critical vulnerabilities in production dependencies (e.g., `npm audit --omit=dev` or ecosystem equivalent) and ensure no unreferenced/scratch assets leak into production builds.
   - **Dev/Prod Parity:** Check `.env` / secrets templates, scripts, and whether local dev matches production behavior.

2. **Layer 2 — Architecture & Data Flow**
   - Frontend/backend (or Worker) boundaries, API contracts, state management, Single Source of Truth (SSOT), error handling, and dead/unreachable code removal.
   - **Data Integrity & Concurrency:** Check async race conditions, partial/failed writes, optimistic UI mutations that can leave ghost/stale state across devices, and stale state on navigation or unmount (including session-expiry handling across API boundaries).
   - **Silent Failures & Unbounded Calls:** Actively scan for empty `catch {}` blocks that swallow errors, `fetch()` calls missing `res.ok` checks or timeouts (`AbortSignal.timeout()`), and unguarded multi-step writes.
   - **SRP & Hardcoded Values:** Flag oversized "god-files" (e.g., 300+ lines) *only when* they mix multiple unrelated responsibilities—never split a cohesive single-purpose file just to chase a line count—and centralize repeated hardcoded magic values/routes/colors only when it reduces real debt without premature abstraction.

3. **Layer 3 — Security & Hardening**
   - Auth/session flows, secret handling, server-side vs. client-side trust boundaries, input validation, headers/CORS, storage safety, and abuse/edge cases.
   - **Active Secret & Client-Leak Scan:** Grep source and `public/` for hardcoded API keys, tokens, passwords, private-key headers (`BEGIN PRIVATE KEY`), and client-exposed env vars (`VITE_*`, `NEXT_PUBLIC_*`, `PUBLIC_*`) leaking server secrets; confirm `.env` / `.dev.vars` / `*.pem` are in `.gitignore` (and remind the user to rotate any key that ever touched git history).
   - **Dangerous Sinks & Injection Scan:** Actively grep for `dangerouslySetInnerHTML`, `innerHTML`, `eval(`, `new Function`, SQL string interpolation (`` `SELECT ... ${ ``), and unvalidated redirects from query params.
   - **Data Isolation, Auth Abuse & Paid-API Guards (when applicable):** Verify cross-user isolation / RLS (User A cannot read or modify User B's rows; logged-out requests blocked), rate-limiting + non-enumerating responses on login/signup/password reset, and rate limits / server-side bot protection on public forms and endpoints calling paid external APIs.
   - **Least Privilege & Safe Failure Boundaries:** Verify minimal scope on credentials/bindings, protection of sensitive tokens at rest, and error responses that never leak internal infrastructure or stack details to callers.

4. **Layer 4 — Framework Idioms, UX & Runtime Polish**
   - Modern framework/TypeScript/CSS idioms for the installed versions, PWA/service worker/caching correctness, and long-term maintainability.
   - **Performance & Query Efficiency:** Flag backend N+1 or unbounded queries/reads, oversized bundle hotspots, and uncleaned timers, subscriptions, or memory/resource leaks.
   - **Observability, Resilience & Graceful Degradation:** Check for missing Error Boundaries, blocking browser `alert()` popups, and swallowed failures—errors must be logged and surfaced clearly with graceful recovery states under slow or failed networks.

---

## Step-by-Step Execution Loop

For the active layer:

1. **Diagnose & Report:** Inspect the relevant files for the current layer and open with a compact **worst-first** scorecard table (`Check | Pass/Fail | File:Line | Fix`), followed by a brief plain-English summary calling out any blind spots or constraints.
2. **Verify Current Standards & Propose One Change at a Time:** For any non-trivial mechanism, run a live check against current official docs/standards first (never assume training data is current). Then present the highest-leverage item (pruning/consolidation before fixes) as a single plain-English **Yes / No** question with brief **Pros**, **Cons**, and your **Recommendation**.
3. **Apply Only After Approval:** Once the user says yes, make the focused change.
4. **Verify Immediately:** Run the relevant verification checks (e.g., typecheck/build/tests when permitted) and note anything the user should manually smoke-test in the browser (especially for dev server, auth, or PWA changes). Keep the app green before moving on.
5. **Repeat** until the layer is clean.
6. **Layer Checkpoint & Handoff:** At the end of each layer, pause and output a short recap so the user can test, commit in git themselves, or resume cleanly in a new session or on another machine:
   - **Done:** What was removed, modernized, or hardened.
   - **Deferred:** Anything intentionally skipped or pushed to a later layer.
   - **Next Up:** The next layer and its starting focus.
