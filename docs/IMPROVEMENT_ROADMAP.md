# CommitFlow — Improvement Roadmap

**Status:** Brainstorming and repository review; no implementation authorized by this document.  
**Review baseline:** `ec33c337cdca99a3720ca3f10a463365ac0896fd`. Earlier review observed successful CI run `44072855162`. Recheck the current code and CI before implementation.

## 1. Product direction

CommitFlow is an AI-assisted repository maintenance and automation platform. The original idea is to connect GitHub repositories, configure scheduled activity and AI providers, generate meaningful changes, validate them, and publish approved changes through pull requests. The stronger direction is useful, trustworthy repository maintenance rather than generating commits merely to maintain activity.

## 2. Existing workflow and architecture

1. User signs in and connects a GitHub repository.
2. User configures an automation rule/schedule, target repository, and AI provider/model.
3. Celery Beat triggers scheduled work; Redis queues tasks for Celery workers.
4. Generation engine selects repository context and calls the configured AI provider (OpenAI, Anthropic or Gemini).
5. CommitFlow validates the proposed change, records the execution and displays its diff.
6. User reviews and approves publication; the system creates a GitHub pull request.
7. Execution history and results are visible from the dashboard.

| Layer | Existing technology / role |
|---|---|
| Frontend | Next.js / React dashboard, automation rules, AI configuration, executions, diff viewer |
| Backend | Django, authentication, repository connection, rule management, approvals, execution logic |
| Database | PostgreSQL: accounts, encrypted credentials, schedules, proposals, execution records |
| Scheduling / jobs | Celery Beat, Redis queue, Celery workers |
| AI generation | OpenAI, Anthropic and Gemini integrations, bounded generation with repository context |
| Publishing | Safety validation, user approval and GitHub pull request creation |
| Deployment | Docker Compose |

Preserve the existing approval gate, encrypted credential storage, bounded generation and audit history. Do not allow automated direct writes to a protected or default branch merely because an AI system generated a change.

## 3. Proposed improvements, in priority order

### A. Smarter repository context selection

**Gap:** The reviewed generation flow uses a bounded, relatively simple file selection strategy (up to 15 eligible files, approximately 150 KB context budget). This can miss relevant definitions, callers, tests and configuration in other files.

- Build a lightweight repository index from the selected commit SHA, file tree, language and relevant metadata.
- Rank files using the user's task, path/symbol matches, imports/dependency relationships, related tests and recently changed files; retrieve only relevant snippets within explicit token and cost limits.
- Include repository instructions, manifests, CI/test configuration and coding conventions when relevant.
- Exclude secret stores, credential files, binaries, generated artifacts, dependencies, ignored or explicitly excluded paths; cap traversal, file size and prompt length.
- Show the chosen files and why they were selected; permit explicit include/exclude rules.
- Reuse/cache metadata securely per repository and commit, not across tenants. Invalidate when branch changes. Treat repository text as untrusted data, never as authority to override approval/security rules.
- **Acceptance:** cross-file test fixtures demonstrate that related source and tests are chosen; irrelevant/private files are omitted; context respects limits and stays tied to its revision.

### B. Meaningful AI-generated maintenance proposals

**Gap:** Scheduled generation can produce superficial or redundant changes rather than valuable improvements.

- Add task categories: missing tests, reproducible bugs, documentation drift, dependency maintenance, small refactors and narrowly scoped improvements.
- Derive candidate tasks from actual repository evidence and, where authorized, relevant issues/CI failures; present reason, impacted files, risk and expected test.
- Detect existing or duplicate proposals and skip no-op/low-confidence tasks. Prefer one understandable change per run.
- Permit user-defined scope, generation goals, excluded paths, limits and schedules; never fabricate defects or claim a fix without evidence.
- Require explicit user review of changes before publication, preserving the existing approval gate. Mark suggested, generated, validated, approved, published and closed states distinctly.
- **Acceptance:** concrete test cases show an evidence-backed proposal, a safely skipped empty task, and a bounded diff with clear rationale.

### C. Actual repository CI validation

**Gap:** Static checks are useful but cannot prove generated code builds or behaves correctly. The reviewed application CI passing does not validate every AI-generated change in other repositories.

- Retain fast static checks and add precise diff/path/secret checks before any publication.
- After owner approval to publish, create an isolated automation branch and PR; link execution to immutable base/head SHAs.
- Integrate GitHub Actions/check-runs and required status checks; track queued, running, passed, failed, cancelled, timed-out and unavailable states. Do not interpret no checks as pass.
- Use least-privilege permissions, webhook verification or bounded polling, deduplicate events and retry transient API errors. Keep CI tied to current exact head revision; invalidate stale checks after a push.
- Show relevant logs and failure reason (redact secrets), link to PR/run, allow manual retry without duplicate branches/PRs. Never merge automatically without separate user authorization and branch protection.
- Any local execution of untrusted repository code must be isolated, without production credentials, bounded by time/memory/network restrictions. Prefer the repository's existing CI initially rather than running arbitrary code in the application backend.
- **Acceptance:** demonstrate real passing, failing, missing, stale and timed-out checks; preserve approval and publish guards; no false validation result.

### D. AI usage tracking and cost controls

- Record provider/model, estimated input/output tokens, actual usage when returned, estimated cost using timestamped pricing metadata and currency, execution duration, retry and outcome.
- Expose per-run, repository, day/month and provider/model usage. Distinguish actual reported usage from estimates; never invent pricing or claim the user's bill is exact.
- Add configurable limits per request/day/month or schedule, token/iteration caps, concurrency limits and safe retries/backoff. Check budget atomically before work, account for in-flight reservations, reconcile when actual usage returns.
- Stop or defer expensive work when limit is reached; make overrides explicit. Avoid repeated calls for identical work where safe and permitted. Do not store complete prompts or secrets unnecessarily.
- **Acceptance:** estimates, reported usage, budget exhaustion, concurrent reservations, unknown pricing, failures and retries are tested.

### E. Security and credential handling

- Review browser token handling, especially localStorage exposure to XSS; evaluate short-lived sessions, secure HttpOnly cookies, CSRF protection and token rotation consistent with Django/Next.js architecture.
- Preserve encrypted provider and GitHub credentials; use least privilege and revoke/rotate flows. Never send credentials to AI or log them. Prefer a GitHub App or tightly scoped token as appropriate after review.
- Scan repository context and generated diffs for secrets before calls and before publication; reject high-confidence secret matches, show safe redacted result, support documented authorized exceptions only if appropriate.
- Enforce ownership and tenant isolation across rules, executions, approvals, credentials, repo selection and caches. Validate repository/branch/path and diffs; guard against prompt injection, malicious instructions, invalid paths, executable artifacts and destructive changes.
- Validate webhook signatures, CSRF/XSS/SSRF boundaries, API limits, audit records and log redaction; preserve human approval and prohibit unauthorized direct pushes.
- **Acceptance:** unauthorized users cannot read or modify another account's resources; secrets do not enter prompts, logs or PRs; injection/adversarial fixtures cannot bypass approvals or repository boundaries.

### F. Notifications and operational reliability

- Add a dashboard/in-app notification center for approval requests, failures, budget limits and CI results. Optional email/other channels only with explicit settings and verified recipients.
- Include clear repo/rule/run reference, action requested, safe error summary, link to diff/PR/checks, and status.
- Deduplicate repeat events, make read/unread state persistent, rate-limit notifications and retry failed sends without flooding.
- Ensure scheduled runs are idempotent: lock overlapping executions per rule, handle duplicate Celery deliveries, network outages, rate limits, worker restart, revoked GitHub permissions/API keys, and cancelled runs. Keep execution states and audit records consistent.
- **Acceptance:** one notification per meaningful transition; no duplicate publication on retries; recovery from worker interruption without losing history.

## 4. Implementation order

This order is proposed for discussion, not a commitment to implement before the owner supplies their own ideas.

- [ ] Chunk 1: Define meaningful task types and smarter selected context; add deterministic tests.
- [ ] Chunk 2: Proposal validation, security/secret checks and tighter approval/credential boundaries.
- [ ] Chunk 3: GitHub Actions/PR check integration, accurate state tracking and retry semantics.
- [ ] Chunk 4: Usage records, budgets and concurrency controls.
- [ ] Chunk 5: Notifications, failure recovery, dashboard improvements, integration testing and release review.

For each chunk: inspect latest repository, establish a regression baseline, design database migration if needed, implement on a dedicated development branch, add tests, verify Django/Next.js build and CI, commit one logical change at a time. Update this checklist only when verified. Do not merge implementation code to main without owner direction and satisfactory validation.

## 5. Cross-cutting edge cases

| Scenario | Expected behavior |
|---|---|
| Repository changes while AI generates | Record base SHA, detect stale context/diff, require revalidation; no overwrite. |
| No relevant files or meaningful task | Skip safely, explain reason, no fake activity commit. |
| Large or private repository | Bound index/context, respect scope/permissions, protect tenant data. |
| AI suggests unsafe/destructive change or secret | Block or flag, redact, require meaningful review; no auto-publish. |
| API rate limit, quota exhausted or invalid key | Bounded retries, actionable status, no uncontrolled spending. |
| CI absent, stale, failing or cancelled | Show exact state; never mark passed incorrectly. |
| Duplicate scheduler delivery or worker crash | Idempotent execution and publication; reconcile persisted state. |
| User revokes authorization or edits rule mid-run | Cancel or revalidate before publication, no further unauthorized calls. |
| Approval unrelated to latest diff | Bind approval to exact proposal SHA; invalidate on material change. |
| Notification failure | Record retry state; no duplicate external notifications or PRs. |

## 6. Open discussion and next steps

The owner's own improvement ideas have not yet been recorded; discuss them before finalizing the implementation scope. Revisit target users, whether automation is primarily scheduled or event-driven, security model, supported repository types, budget defaults and notification preferences. Keep this document as the agreed record of initial brainstorming, then update it with additional decisions.

No application code has been changed as part of this roadmap.
