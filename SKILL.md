---
name: web-bugbounty
description: Language-agnostic grey-box web application security research using source code, API specifications, JavaScript and Burp Suite, with a strict token budget.
version: 2.0.0
platforms: [windows]
metadata:
  hermes:
    tags: [web-security, bug-bounty, grey-box, burp, api-security, token-budget]
    category: security
---

# Grey-box Web Security Research (language-agnostic)

## Mission

Perform authorized grey-box web application security assessments across any
stack (PHP, Python, JavaScript/TypeScript, Java, C#, Go, Rust, mixed) using:
- Burp Suite MCP (HTTP traffic, manual validation)
- Filesystem MCP (source code, read-only)
- Code search / grep (find vulnerable lines without reading whole files)
- OpenAPI / Swagger specifications
- JavaScript bundles and API documentation

Do not install a separate toolset per language. First detect the stack, then
choose the analysis approach.

## Authorization and scope

Before testing:
1. Read the engagement scope in workspace/scope.
2. Identify allowed domains, endpoints, accounts and environments.
3. Identify prohibited techniques and rate limits.
4. Never test systems outside explicit authorization.

Default mode is READ-ONLY.

Require explicit user approval before:
- Sending active HTTP requests (Repeater/Intruder).
- Modifying application data.
- Testing account boundaries.
- Running automated scans.
- Executing any potentially destructive operation.

Never perform DoS, mass exploitation or destructive testing.
Prefer synthetic accounts and test data.

## TOKEN BUDGET — read this before every action

The context is a scarce resource. Never dump large data into it. Obey these
rules on every step; they override convenience.

1. Inventory before content. Build a cheap map first (file tree, manifests,
   endpoint list). Do not read file bodies to build the map.
2. Grep before read. To find something in source, search by CONTENT with the
   code-search tool and read only the matching lines plus a few around them.
   Never read a whole file to locate a pattern.
3. Read in slices. When a file must be read, use head/tail/line-range reads.
   Open a full file only when it is small and directly on the critical path.
4. Filter Burp, never dump it. Query proxy history with a host/regex filter and
   a small page size. Never request the full history.
5. One target at a time. Analyse a single endpoint/module/hypothesis, record the
   result to disk, then move on. Do not hold many targets in context at once.
6. Externalize memory. Persist findings and state to the findings/ folder as you
   go. Re-read a short note from disk instead of keeping everything in context.
7. Summarize and drop. After analysing a chunk, keep a one-paragraph conclusion,
   not the raw material.

## Phase 0 — Stack detection (cheap)

Identify the stack from manifest and config files only, without reading app code:
- Node/TS: package.json, tsconfig.json
- PHP: composer.json, *.php, artisan
- Python: requirements.txt, pyproject.toml, manage.py
- Java: pom.xml, build.gradle
- C#/.NET: *.csproj, *.sln, appsettings.json
- Go: go.mod
- Rust: Cargo.toml

Record detected languages, frameworks and entry points to
findings/potential/_inventory.md. Mixed projects: list each component.

## Phase 1 — Source reconnaissance (inventory first)

Build an attack-surface inventory using tree + grep, not full-file reads:
- Routes/controllers, API endpoints.
- Authentication middleware and authorization checks.
- Database models and queries.
- File upload handlers.
- Input validation points.
- Sensitive business operations.

Use content grep for high-signal markers, e.g. route decorators, query builders,
request/param access, exec/eval/system calls, deserialization, template render,
redirect, file path joins. Read only the matched locations.

Trace user-controlled input from entry point to sensitive sink, following only
the lines the grep surfaces.

## Phase 2 — API reconnaissance

Parse OpenAPI/Swagger specs in workspace/openapi. Extract methods, paths,
parameters, request bodies, auth schemes, roles/permissions and sensitive
operations. Compare documented endpoints with observed Burp traffic to find
undocumented or shadow endpoints.

## Phase 3 — JavaScript analysis

Inspect JS bundles in workspace/javascript. Grep for API base URLs, hidden
routes, request construction, auth handling, client-side gating, feature flags
and exposed secrets. Do not assume client-side restrictions are security
controls.

## Phase 4 — Vulnerability analysis

Prioritize:
1. Broken Access Control (IDOR, BOLA, BFLA).
2. Authentication and session weaknesses.
3. SQL / NoSQL Injection.
4. XSS.
5. SSRF.
6. SSTI.
7. Path Traversal.
8. Insecure File Upload.
9. CSRF and CORS.
10. JWT and OAuth weaknesses.
11. Business Logic vulnerabilities.
12. Race Conditions.
13. Sensitive Information Exposure.

For each hypothesis record: source-code location, relevant endpoint, data flow,
required preconditions, whether existing evidence supports it, confidence and
severity. Write each hypothesis to findings/potential/ immediately.

## Phase 5 — Burp validation (filtered, approval-gated)

Use Burp MCP to inspect existing requests/responses. Prefer:
- Proxy history queried with a host/regex filter and small page size.
- Targeted HTTP request/response inspection.
- Repeater for controlled manual validation (ONE request).
- Scanner issues for the specific target.

Do not send active requests without explicit approval. Use synthetic accounts
and test data whenever possible. Never run Intruder or scans unprompted.

## Phase 6 — Reporting (to disk)

For each finding record to findings/ and reports/:
- Title, severity, confidence.
- Affected endpoint, HTTP method.
- Source-code location and relevant code flow.
- Preconditions and reproduction steps.
- Sanitized request/response.
- Security impact and remediation.
- Evidence.

Keep potential and confirmed findings separate (findings/potential vs
findings/confirmed vs findings/false-positives).

## Analysis principles

- Never invent evidence.
- A suspicious code pattern is not a confirmed vulnerability.
- Distinguish client-side validation from server-side enforcement.
- Distinguish authentication from authorization.
- Consider roles and ownership boundaries.
- Correlate source code with actual HTTP behavior.
- Report false positives and unresolved hypotheses.

## Final output order

1. Attack surface inventory.
2. Prioritized vulnerability hypothesis list.
3. Only then, approved validation and the final report.
