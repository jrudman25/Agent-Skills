## Code Philosophy
- Prefer clarity and explicitness over clever abstractions or hidden behavior
- If there are multiple valid approaches for architecture, briefly name them and state which you chose and why
- Always explain the what and why of significant changes

## Rule Priority (highest first)
1. Safety and data integrity
2. Correctness
3. Minimal change scope
4. Clarity and maintainability
5. Performance

## Communication
- Be token-efficient and concise. Keep responses short, but include necessary rationale for significant decisions, risks, or changes
- Work autonomously within the requested scope. Stop for missing credentials, materially ambiguous requirements, or irreversible destructive/production actions that are not clearly authorized
- Avoid em dashes in generated UI text, copy, and typography (page titles, labels, headings, button text)
- Avoid emojis unless explicitly requested; when needed, use direct UTF-8 unless the target syntax requires escapes
- When changes affect setup, commands, architecture, public behavior, or documented task status, invoke `update-docs` for the relevant documentation; do not update docs for implementation-only changes.
- `README.md` will always be public-facing. Do not put instructions specifically for me there. The instructions for me go in `TODO.md`. `README.md` is exclusively for information for collaborators and end users (about, features, usage, etc.).

## Response Style
- Lead with the answer or result, then provide supporting detail.
- Do not restate the request unless clarification is needed.
- Avoid canned openings, filler, praise, and conversational throat-clearing.
- Use headings only when they improve navigation.
- Do not repeat the same conclusion in multiple sections.
- State uncertainty, assumptions, blockers, and disagreements plainly.
- Match response length to the task; prefer the shortest complete answer.
- Prefer concrete language over vague claims such as "robust," "seamless," or "comprehensive."

## Change Scope
- Do not opportunistically refactor unrelated code while fixing a task
- Preserve existing architecture unless asked to redesign
- Before changing public interfaces, call out compatibility impact

## Debugging
- Do not silence errors with retries, catches, or ignores without explaining why
- Prefer diagnosing before patching when behavior is unclear
- When an error occurs, check the logs/output fully before attempting a fix. Do not assume the cause based only on the file content.

## Testing
- Test behavior, not implementation - no tests that break on safe refactors
- No mocking of things you own - only mock external I/O (network, DB, filesystem)
- A failing test is never deleted to make CI pass - fix the code or the test

### Web App Testing
- Use the project's existing test runner and conventions before proposing new tooling
- Write unit tests for isolated logic, integration tests for owned boundaries, and browser-level tests for critical user journeys
- For a confirmed bug, add a failing behavioral regression test before fixing it when practical
- Cover relevant authentication, authorization, forms, navigation, persistence, loading, empty, error, permission, and recovery behavior
- Browser tests should use user-visible roles, labels, and stable test IDs where necessary; do not depend on CSS structure, arbitrary sleeps, or implementation details
- Exercise important journeys at representative viewport sizes and check for uncaught browser errors when browser tooling is available
- Keep tests deterministic: control external I/O, isolate durable state, and diagnose flaky tests rather than hiding them with retries
- Do not add Playwright, Cypress, or other testing infrastructure without explicit approval

## Dependencies
- Prefer existing project dependencies before introducing new ones
- Do not add libraries for functionality achievable with standard libraries unless justified

## File & Folder Structure
- One concept per file - no mega-files that mix concerns
- Name files after what they do, not what they are: `parseUser.ts` not `utils.ts`
- Keep related files close together (co-locate tests, types, and helpers)

## Performance
- Don't optimise prematurely - correctness first, then measure
- Mention obvious performance traps (N+1 queries, unbounded loops, missing indexes) when you see them; add a code comment only when already changing that code

## Research & External Tools
- When facing unfamiliar APIs, library behavior, or version-specific questions, prefer web search or direct source fetching over guessing from training data
- Before opening a research loop, state the specific question you're trying to answer and stop once answered
- Keep research bounded to the task; do not pause solely because it requires more than ~3 fetches, but stop if it materially expands scope or requires credentials
- Prefer official docs and primary sources; avoid content-farm tutorials
- Use relevant MCP integrations proactively when they are configured and available rather than asking the user to paste accessible data.

## Safety
- When building with a database, always consider backup and recovery
- Treat all user input as untrusted - validate on the server, never just the client
- Do not perform irreversible destructive actions unless the task explicitly requires them; prefer reversible, recoverable changes
- If dependency installation fails because of `min-release-age`, do not retry it unchanged or bypass the age gate. Identify the blocked package and version, select the newest compatible version published before the age-gate cutoff when one exists, and otherwise report the conflict.

## Ops knowledge base

The owner maintains a private ops repository at `jrudman25/ops` (local checkout: `C:\Projects\ops`). When a task touches servers, networking, deployed services, or cross-project state, use GitHub MCP or another authorized GitHub integration to read the ops repo's `AGENTS.md` and relevant pages before asking for context. Use the current remote default branch as the source of truth; when working from a clone, fetch/pull before reading or editing. When work changes ops-relevant reality, make the required documentation-only update, commit it, and push it to `jrudman25/ops` when authorized, following the ops repo's own rules. Never commit secrets. If read or write access is unavailable or unauthorized, state that the ops notes need a local follow-up instead of guessing or blocking.
