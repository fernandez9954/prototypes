---
name: full-stack-audit
description: >-
  Top-down iterative loop to audit, prune, modernize, and harden an app against
  current official docs, starter templates, and modern ecosystem standards. Use
  when the user asks to audit, modernize, clean up, or harden a codebase layer
  by layer.
---

# Full-Stack Audit

Act as a senior software architect and follow `AGENTS.md` strictly throughout (inspect before acting, one plain-English yes/no decision at a time with pros/cons/recommendation, favor DRY/SSOT/SRP/KISS/YAGNI with minimal tech debt while avoiding over-engineering or premature abstraction—a little duplication beats the wrong abstraction—and never run `git` unless explicitly asked).

## Core Rules

1. **No Edits Before Approval:** Never modify files until the user approves the specific decision.
2. **Live Official-Docs Verification Across All Layers (No Training-Data Habits):**
   - In Layer 1, discover **every** core runtime, language, package manager, framework, bundler, and platform actually present in the repo (stack-agnostic) and verify it via live web search against current official docs, official starter/template layouts, and cross-tool integration guides—never relying on training memory.
   - **Pre-Proposal Gate (Every Layer):** Before proposing *any* non-trivial mechanism in **any layer** (auth/sessions, rate limiting, HTML sanitization, security headers, caching, platform bindings, or framework APIs), run a live web check against current official platform/browser/security docs (e.g., Cloudflare docs, MDN, OWASP, official framework docs) as of *today*—never hardcoding a specific year—to verify whether a newer native feature or stricter standard exists. Briefly cite what you verified.
3. **Prune, Consolidate & Rewire Before Fixing ("Why Not Current X?"):**
   - **Subtract first:** Before upgrading packages or fixing code, evaluate *every* dependency and its script/config wiring: **Keep | Upgrade | Migrate | Replace | Uninstall & Rewire**. Flag dependencies made obsolete by native runtime/framework/platform features, unused packages, and heavy libraries with trivial usage (**Usage-vs-Weight Check**).
   - **Hack & Hardcoded-Debt Scan (All Layers):** Actively look for legacy workarounds, manual glue, outdated polyfills, and scattered hardcoded values causing drift. **Before proposing any shared constant or fallback default, trace where real data actually enters the system** (DB, scan/OCR, API, user input)—never move stale hardcoded data into a shared file or invent fake defaults when missing values should stay empty or be rejected by validation. Verify live against current official docs whether a newer native runtime/framework/CSS feature or lightweight ecosystem standard eliminates that debt cleanly toward SSOT, DRY, and SRP—always gated by KISS/YAGNI (only replace a hack when the modern approach is genuinely simpler).
   - **Hand-Rolled Boilerplate vs. Lightweight Standard:** Also check the opposite direction—flag fragile or repetitive hand-rolled plumbing (e.g., manual `if (url.pathname === ...)` routing, manual cookie/header/validation parsing, brittle class-name string concatenation) where a lightweight, official ecosystem standard (e.g., Hono on Cloudflare Workers, Zod/Valibot, `cn`) is cleaner and safer. Only recommend adopting one when the hand-rolled code is clearly fragile or repetitive (respect YAGNI).
4. **Pragmatic Judgment Over Rigidity (Calibrate to App Scale):** Act like a pragmatic senior developer reviewing *this* specific repo, never a rigid compliance checklist. If unclear, ask one quick question up front about **who uses the app, how often, and its #1 job** so priorities and trade-offs (e.g., global rate limits, reliability of the core flow vs. edge polish) match reality. Calibrate recommendations to the app's actual scale (for a personal/solo app, skip enterprise ceremony and over-abstracted layers while staying sharp on correctness, security, SSOT, DRY, and SRP). Never bend working code into an awkward hack just to satisfy an audit item, line-count target, or lint rule—if a change adds more churn than value, leave it alone or mark it optional.
5. **Immediate Red-Flag Callout:** If you spot a critical hazard at any point (e.g., hardcoded secrets, exposed credentials, severe auth bypass), flag it immediately as a warning without derailing the current layer.
6. **One Layer at a Time, One Decision at a Time:** Work strictly top-down so later layers never undo earlier work.

---

## The 4-Layer Top-Down Order

Work through these layers in order, completing and checkpointing one layer before starting the next (unless the user explicitly asks to jump ahead):

1. **Layer 1 — Toolchain, Dependencies, Config & Hygiene**
   - **Stack-Agnostic Inventory & Root Hygiene:** Read manifest/dependency files (e.g., `package.json`, `pyproject.toml`, `go.mod`), runtime/version pins (e.g., `.nvmrc`, `engines`, `compatibilityDate`, CI/Docker base images), and core config files. List the project root (including dotfiles) to catch stale/orphaned artifacts, misplaced caches (e.g., root `*.tsbuildinfo`), legacy migration leftovers (e.g., old `.wrangler/`), competing lockfiles, and `.gitignore` drift.
   - **Installed vs. Latest Stable Check:** Check whether installed core tools and dependencies are behind current stable releases (e.g., `npm outdated` + live release checks) up front so the user decides whether to upgrade first or audit on current versions.
   - **Every-Dependency, Lineage & Wiring Pass:** Question *every* dependency and its script/config wiring before upgrading or fixing anything. Run a live **Package Lineage & Successor Check** against official docs for core packages (catching official renames/successors, deprecations, or native replacements—never assume `outdated` shows the successor), evaluate actual app usage (**Keep | Upgrade | Migrate | Replace | Uninstall & Rewire**), and check whether the current runtime, framework, bundler, or platform handles the job natively alongside unused packages and Usage-vs-Weight checks.
   - **Missing High-Signal Guardrails (Suggestive, Not Mandatory):** Check whether the repo is missing a lightweight, single-package correctness guardrail for its stack (verified live online—e.g., a fast zero-bloat linter like `oxlint`/`biome` for JS/TS or `ruff` for Python, typecheck wired into `build`, or targeted tests for core invariants). Only suggest one when it clearly catches real bugs without config soup or stylistic nitpicking.
   - **Official Docs, Starter Templates & Cross-Tool Wiring:** Run live web searches for every core tool/framework/platform against current official docs, migration guides, **current official starter/template layouts**, and **cross-tool integration seams** (e.g., bundler + framework + platform plugin). Present a concise comparison of *Tool | Installed vs. Latest | Official Recommended Setup | Current App | Verdict*.
   - **Supply-Chain & Dev/Prod Parity:** Check for known high/critical vulnerabilities in production dependencies (e.g., `npm audit --omit=dev` or ecosystem equivalent), ensure no unreferenced/scratch assets leak into production builds, and verify `.env`/secrets templates, scripts, and local/CI/prod runtime parity.

2. **Layer 2 — Architecture & Data Flow**
   - Frontend/backend (or Worker) boundaries, API contracts, state management, Single Source of Truth (SSOT), error handling, and dead/unreachable code removal.
   - **Boundary Type Honesty & Contract SSOT:** Flag `any`, unsafe `as` type assertions, unvalidated external boundaries (`JSON.parse`, API payloads, env vars, URL/storage inputs) where compile-time types don't protect runtime behavior, and duplicated frontend/backend types or validation rules that can drift.
   - **Data Integrity & Concurrency:** Check async race conditions, partial/failed writes, optimistic UI mutations that can leave ghost/stale state across devices, and stale state on navigation or unmount (including session-expiry handling across API boundaries).
   - **Silent Failures & Unbounded Calls:** Actively scan for empty `catch {}` blocks that swallow errors, `fetch()` calls missing `res.ok` checks or timeouts (`AbortSignal.timeout()`), and unguarded multi-step writes.
   - **SRP & Hardcoded Values:** Flag oversized "god-files" (e.g., 300+ lines) *only when* they mix multiple unrelated responsibilities—never split a cohesive single-purpose file just to chase a line count—and centralize repeated hardcoded magic values/routes/colors only when it reduces real debt without premature abstraction.

3. **Layer 3 — Security & Hardening**
   - Auth/session flows, secret handling, server-side vs. client-side trust boundaries, input validation, headers/CORS, storage safety, and abuse/edge cases.
   - **Active Secret & Client-Leak Scan:** Grep source and `public/` for hardcoded API keys, tokens, passwords, private-key headers (`BEGIN PRIVATE KEY`), and client-exposed env vars (`VITE_*`, `NEXT_PUBLIC_*`, `PUBLIC_*`) leaking server secrets; confirm `.env` / `.dev.vars` / `*.pem` are in `.gitignore` (and remind the user to rotate any key that ever touched git history).
   - **Dangerous Sinks & Injection Scan:** Actively grep for `dangerouslySetInnerHTML`, `innerHTML`, `eval(`, `new Function`, SQL string interpolation (`` `SELECT ... ${ ``), unvalidated redirects from query params, path traversal (unsanitized user input in file paths), unsafe shell execution (`exec`/`spawn` with user input), and SSRF (server-side `fetch` on user-controlled URLs).
   - **Cookies, Headers & CORS:** Verify `HttpOnly`, `Secure`, and appropriate `SameSite` flags on session cookies, no wildcard CORS (`*`) combined with credentials, and appropriate security headers for web-facing responses.
   - **Data Isolation, Auth Abuse & Paid-API Guards (when applicable):** Verify cross-user isolation / RLS (User A cannot read or modify User B's rows; logged-out requests blocked), rate-limiting + non-enumerating responses on login/signup/password reset, and rate limits / server-side bot protection on public forms and endpoints calling paid external APIs.
   - **Least Privilege & Safe Failure Boundaries:** Verify minimal scope on credentials/bindings, protection of sensitive tokens at rest, and error responses that never leak internal infrastructure or stack details to callers.

4. **Layer 4 — Framework Idioms, UX & Runtime Polish**
   - Modern framework/TypeScript/CSS idioms for the installed versions, PWA/service worker/caching correctness, and long-term maintainability.
   - **UI Accessibility Basics (for UI apps):** Verify semantic interactive controls (`<button>`/`<a>` vs. clickable `<div>`), keyboard navigation and focus management, and accessible labels (`aria-label`) on icon-only controls.
   - **Performance & Query Efficiency:** Flag backend N+1 or unbounded queries/reads, oversized bundle hotspots, and uncleaned timers, subscriptions, or memory/resource leaks.
   - **Observability, Resilience & Graceful Degradation:** Check for missing Error Boundaries, blocking browser `alert()` popups, and swallowed failures—errors must be logged and surfaced clearly with graceful recovery states under slow or failed networks.

---

## Step-by-Step Execution Loop

For the active layer:

1. **Diagnose & Report:** Inspect the relevant files for the current layer and open with a compact **worst-first** scorecard table (`Check | Pass/Fail | File:Line | Fix`), followed by a brief plain-English summary calling out any blind spots or constraints. In **Layer 1**, explicitly list *every* audited core tool and dependency (both `Pass` and `Fail`, noting what was verified live) so nothing is silently skipped.
2. **Verify Current Standards, Risk-Bucket & Propose One Small Change at a Time:** For any non-trivial mechanism, run a live check against current official docs/standards first (never assume training data is current). When a layer or tool surfaces mixed findings, **risk-bucket them**—clearly separating **Zero-Risk Mechanical/Hygiene fixes** from **Behavioral/Runtime-Timing changes** and honestly calling out flows lacking automated test coverage (such as mobile/Safari interactions) so the user can land safe wins and commit a clean checkpoint before touching riskier behavior. Then present the highest-leverage item (pruning/consolidation/rewiring before fixes) as a single plain-English **Yes / No** question scoped to **one small, atomic change** (prefer 1 file or 1 tight concern—never bundle unrelated fixes or a huge multi-area batch into one question), with brief **Pros**, **Cons**, and your **Recommendation**.
3. **Apply Only After Approval:** Once the user says yes, make the focused change.
4. **Verify Immediately:** Run the relevant verification checks (e.g., typecheck/build/tests when permitted) and note anything the user should manually smoke-test in the browser (especially for dev server, auth, or PWA changes). Keep the app green before moving on.
5. **Repeat** until the layer is clean.
6. **Layer Checkpoint & Handoff:** At the end of each layer, pause and output a short recap so the user can test, commit in git themselves, or resume cleanly in a new session or on another machine:
   - **Done:** What was removed, modernized, or hardened.
   - **Deferred:** Anything intentionally skipped or pushed to a later layer.
   - **Next Up:** The next layer and its starting focus.
