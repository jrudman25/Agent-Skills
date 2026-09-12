---
name: codebase-review
description: Perform a thorough codebase review covering code quality, security vulnerabilities, performance, and architecture. Use this skill whenever the user asks to "review the codebase", "check the code", "audit the repo", "look for issues", "do a code review", or any similar request — even if phrased casually like "can you look over this?" For requests about launch, deployment, shipping, or production-readiness verdicts, use `production-ready` instead. Also trigger when the user asks about specific problem areas like "are there any security issues?" or "is the architecture solid?". If the user specifies a focus area, apply only the relevant lenses and note explicitly that the rest of the codebase was out of scope. Update or create TODO.md with unresolved findings, but ask before modifying application code or infrastructure. Output is a priority-ordered action list grouped by severity. Do not use for agent skill discovery, comparison, or auditing; use `find-skills` instead.
allowed-tools:
  - read
  - grep
  - glob
  - exec
  - edit
triggers: [user, model]
---

Perform a systematic review of a codebase and produce a **priority-ordered action list** grouped by severity. This skill is optimized for full-stack web applications (TypeScript/Go/React/Next.js/PostgreSQL/Redis) but applies to any project type.

---

## Step 1: Orient Yourself

Before reading any code, understand the shape of the project.

```
- List the root directory
- Read README.md (or equivalent) if present
- Check TODO.md (or equivalent) if present for known issues
- Read any config files at the root: package.json, go.mod, pyproject.toml, Cargo.toml, etc.
- Identify: language(s), framework(s), infrastructure, entry points
- Note the directory structure — are there clear separations (api/, components/, lib/, etc.)?
```

Ask the user if anything is unclear about scope: which branch, which service, specific areas of concern. Do this **before** diving into files.

---

## Step 2: Build a Review Plan

Based on Step 1, decide which files and directories to examine. Prioritize:

1. Entry points and routing (main.go, app/layout.tsx, server.ts, index.ts, etc.)
2. Authentication and authorization logic
3. Database access layers and query patterns
4. API handlers and middleware
5. Environment/config handling
6. Key business logic modules
7. Shared utilities and types
8. Test files (presence, not just content)

For large codebases (>50 files), sample strategically — read 2–3 files per category above rather than exhaustively. Note what you sampled vs. skipped.

---

## Step 3: Run the Four Review Lenses

Examine the code through each lens below. Take notes as you go — you will synthesize at the end.

### Lens A: Code Quality & Patterns

Look for:
- **Duplication**: Logic repeated in multiple places that should be extracted
- **Dead code**: Unused functions, variables, imports, routes, or feature flags
- **Inconsistency**: Mixed naming conventions, inconsistent error handling styles, mixed async patterns
- **Complexity**: Functions doing too many things; deeply nested conditionals; long files
- **Type safety**: Missing types, overuse of `any`, unvalidated external data
- **Error handling**: Errors swallowed silently, missing fallbacks, untyped catch blocks
- **Magic values**: Hardcoded strings/numbers that should be constants or config

### Lens B: Security

Look for:
- **Secrets in code**: API keys, tokens, passwords hardcoded or committed
- **Input validation**: User-supplied data used without sanitization or schema validation (SQL
  injection, XSS, path traversal)
- **Auth gaps**: Unprotected routes, missing role checks, insecure session handling
- **Dependency risk**: Vulnerabilities supported by configured scanners or authoritative advisories, unsupported runtimes, and concrete compatibility risks. Do not report age alone as a vulnerability.
- **CORS and headers**: Overly permissive CORS, missing security headers (CSP, HSTS, etc.)
- **Cryptography**: Weak hashing (MD5, SHA1 for passwords), improper use of JWT (e.g., `alg: none`)
- **Env handling**: `.env` files committed, env vars not validated at startup

### Lens C: Performance

Look for:
- **N+1 queries**: Loops that issue database queries per iteration
- **Missing indexes**: Queries filtering on columns that are likely unindexed
- **Unbounded queries**: `SELECT *` or queries without LIMIT on large tables
- **Blocking operations**: Sync I/O in async contexts, missing concurrency where it's warranted
- **Caching gaps**: Repeated expensive operations (API calls, DB reads) with no caching layer
- **Bundle size signals**: Large unnecessary imports on the frontend (importing full libraries for one utility)
- **Memory leaks**: Event listeners or subscriptions not cleaned up; large objects held in module scope

### Lens D: Architecture & Structure

Look for:
- **Coupling**: Business logic mixed into route handlers or UI components; hard-to-test code
- **Layer violations**: DB calls in the frontend, UI logic in the backend
- **Missing abstraction**: No repository/service layer where one would help; repeated raw queries
- **Config management**: No central config validation; environment differences not handled cleanly
- **Observability**: No logging, no structured error reporting, no health check endpoints
- **Scalability signals**: Stateful design that would break under horizontal scaling; no graceful shutdown handling

Do not recommend repository/service layers merely because they are absent. Require evidence of harmful coupling, duplication, or difficult testing first.

---

## Step 4: Synthesize and Output

Produce a **priority-ordered action list** using this format:

---

### 🔴 Critical — Fix Immediately

Issues that are security vulnerabilities, data loss risks, or will cause production failures.

**[CRIT-1] [Short title]**
- **File**: `path/to/file.ts` (line N if known)
- **Issue**: What is wrong and why it matters.
- **Fix**: Concrete recommendation. Include a code snippet if it aids clarity.

*(Repeat for each critical issue)*

---

### 🟠 High — Fix Soon

Issues that meaningfully degrade reliability, performance, or maintainability. Not on fire, but should not be left for long.

**[HIGH-1] [Short title]**
- **File**: `path/to/file.ts`
- **Issue**: What is wrong.
- **Fix**: Concrete recommendation.

*(Repeat for each high issue)*

---

### 🟡 Medium — Address in Next Refactor

Code quality, architecture, and consistency issues. Won't cause incidents but accumulate into
maintenance burden.

**[MED-1] [Short title]**
- **File**: `path/to/file.ts`
- **Issue**: What is wrong.
- **Fix**: Concrete recommendation.

*(Repeat for each medium issue)*

---

### 🔵 Low — Nice to Have

Minor polish: naming, dead code, minor inconsistencies. Fine to batch these or ignore if time is short.

**[LOW-1] [Short title]**
- **File**: `path/to/file.ts`
- **Issue**: What is wrong.
- **Fix**: Concrete recommendation.

*(Repeat for each low issue)*

---

### 🟢 Completed — Verified Resolutions

Items that we have completed from the to-do list.

**[RESOLVED] [CRIT] [Short title]**
- **File**: `path/to/file.ts`
- **Issue**: What was wrong.
- **Resolution**: What was done to resolve the issue.

*(Repeat for each resolved issue, order from CRIT on top to LOW on bottom)*

---

Updating `TODO.md` is intentional behavior and is the only default file mutation performed by this skill.
 
If `TODO.md` exists:
 
- Preserve useful existing content and follow its established format where practical.
- Add confirmed unresolved findings that are not already represented.
- Add a severity label, affected file, and concrete completion criteria to new findings.
- Merge duplicate items rather than adding repeated findings.
- Move clearly verified completed items to the Completed section.
- Mark clearly invalid or superseded items as `[STALE]` with an explanation.
- Do not delete historical items.
 
If `TODO.md` does not exist, create it using the severity sections from this report format. Include only confirmed findings and explicitly labeled items requiring verification. Do not add generic, speculative, or unsupported work.

### Summary

End with a brief paragraph (3–5 sentences) characterizing the overall state of the codebase:
what is working well, what the dominant risk areas are, and the single most impactful thing to address first.

---

## Behavior Rules

- **Be specific.** Every finding must reference a file. Avoid generic advice like "add more tests" unless you have observed a concrete gap.
- **Be honest.** If something is solid, say so. Do not pad the list with non-issues to appear thorough.
- **Scope clearly.** If you sampled rather than read everything, say so in the output: "Based on review of X, Y, and Z — full review of [area] was out of scope."
- **Limit mutations.** Do not modify application code during the review. Updating or creating `TODO.md` as specified above is the only default file mutation.
- **No inline code comments.** Findings belong in the report and `TODO.md`, not as comments inserted into application code.
- **Adjust for stack.** For TypeScript projects, check for `any`, missing zod/validation, and improper use of `as`. For Go, check for ignored errors, goroutine leaks, and missing context cancellation. For React/Next.js, check for missing Suspense boundaries, improper data fetching patterns, and client/server component misuse.
