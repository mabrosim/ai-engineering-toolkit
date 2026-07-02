# Public Safety Guide

Canonical artifact scope, audience, and safety contract for AET-assisted work.

## Scope

For each artifact in the task, establish what it is, who will receive it, where
it will go, and which project policy applies. Use the artifact, task facts, and
existing project-owned guidance. Reuse its audience defaults instead of asking
again or adding a configuration system. A specific destination refines those
defaults but cannot authorize prohibited disclosure. Installing AET does not
put unrelated project files in scope.

### Mandatory Baseline

For every evaluated artifact, protect real secrets, credentials, and personally
identifiable information (PII) from exposure. Follow governing host policy,
require authorized handling and disclosure, and run applicable safety checks
first. Then run all applicable correctness and quality checks. No audience or
project default waives these requirements. Apply full public sanitization
wherever governing project policy requires it.

### Public Sanitization and Disclosure

- **Ordinary internal or private project work:** Apply the baseline. Adopting guidance
  for use within its host project is ordinary project work, not public engine
  adoption. Necessary nonpersonal internal names, paths, URLs, and business
  context are allowed only in ordinary host content authorized for its audience.
- **Ordinary public or external project work:** Also review the intended disclosure. A
  known public target requires [full public sanitization](#what-public-safety-means)
  even without a publish request. The same minimum applies to external sharing
  unless explicit governing policy and authorization cover both a restricted
  recipient and the content. Without that evidence, no confidential transfer is
  permitted. This exception is for ordinary host content only.
- **Managed AET tools or export material:** Even in a private project, fully
  sanitize installed managed engine artifacts (including local modifications),
  EXPORT proposals and candidates (including their evidence and metadata), and
  material proposed for public engine adoption or export. A CONTENT label or
  private default cannot exempt these artifacts or override host restrictions.
  See [engine and content roles](#engine-and-content-roles).

Repository visibility alone does not establish scope; an internal commit is not
automatically publication. If scope remains unknown, it is unresolved, not `N/A`.
Continue only already-authorized confined work. Block the unresolved disclosure,
including commit to an unclear destination; ask only when needed to resolve
that boundary or authorize further work.

A safety `PASS` is not permission to share. Required human approval and
disclosure authorization remain separate. For gate handoffs, follow
[scope resolution and evidence](#scope-resolution-and-evidence).

## What Public Safety Means

For the checks below, _in-scope material_ means material requiring full public sanitization.
It must be shareable publicly without exposing:

- NDA-protected information
- Company, client, customer, or project identity
- Personal data
- Credentials or secrets
- Proprietary business logic
- Internal systems, paths, tools, or infrastructure
- Raw private examples copied from real work

## Blocked Content

In material requiring public sanitization, do not include:

- Company, client, customer, or project names
- Internal project codenames
- Internal system names
- Internal URLs, endpoints, hostnames, or paths
- Usernames or home-directory paths
- Real IDs, account numbers, resource names, schemas, or package names
- Secrets, tokens, keys, certificates, credentials, or auth headers
- PII or identifying data
- Proprietary algorithms, business rules, or implementation details
- Raw copied content from private repositories or work projects

## Deliberately Public Identity

An identity may appear in in-scope material only when all of these conditions
hold:

- The identity owner deliberately published it in canonical AET source metadata
- The identity is necessary for AET ownership, contact, or legal attribution
- The same identity and purpose can be verified from canonical AET source
  metadata
- The identity does not identify a client, customer, private project, or unrelated third party

Approval is limited to AET's public owner and repository identifiers in
canonical AET source metadata and the rights-holder identity in AET's
`LICENSE`. It never transfers to host-repository owners, contributors,
identities, metadata, or licenses. If provenance or intent cannot be verified,
classify the identity as `UNCERTAIN` and stop before commit, publication,
export, or adoption.

## Example Safety

Examples in material requiring public sanitization must be synthetic or generic.

Use:

- `user_001`
- `project-example`
- `example.com`
- `test.local`
- `EXAMPLE_SECRET`
- `YYYY-MM-DD`
- `123.45`

Avoid realistic identifiers that could look real.

## Engine and Content Roles

The engine is AET's reusable, public-safe core: agents, skills, instructions,
and validation workflows. Content, labeled CONTENT in workflows, is mined or
authored guidance, such as style preferences, conventions, catalogs, and
project-derived lessons. Content is personal, opinionated, and private by
default.

The engine operates on content and must not depend on private content. Classify
by function, not file type. Split an artifact that blurs this boundary.

## Agent, Skill, and Instruction Safety

Before adopting in-scope AI-facing content, check that it does not reveal:

- Internal project context
- Private repository names
- Real file paths
- Private coding patterns tied to one company
- Internal tool names
- Copied review comments from private work
- Skills or task inputs containing confidential source text

Use generic wording unless identity satisfies the deliberately public identity
predicate above.

## Script and Code Snippet Safety

Scripts and snippets requiring public sanitization must be generic.

Do not include:

- Real infrastructure identifiers
- Real database, table, schema, or bucket names
- Real package or module names from private systems
- Real environment variable names tied to private systems
- Real credentials, even in comments
- Hardcoded private paths or usernames

Use placeholders and document assumptions.

## Acceptance Check

Before accepting an in-scope artifact or candidate, verify that no secrets,
PII, internal identifiers, or proprietary logic remain, examples are
synthetic, generated content was reviewed, and the
[engine/content boundary](#engine-and-content-roles) is preserved.

Use [validation/nda-safety-checklist.md](../validation/nda-safety-checklist.md) for the full checklist.

## Severity

Apply these public-sanitization severities only where that check applies;
baseline violations always block the affected action.

- Blocker: secrets, credentials, PII, NDA content, proprietary logic
- Fix before publish: private names, paths, endpoints, system identifiers
- Warning: examples too realistic, overly specific, or hard to prove synthetic

Any blocker means reject until fixed.

## If Sensitive Content Is Found

Before commit:

- Do not commit
- Remove or replace sensitive content
- Re-run safety checks

After commit but before push:

- Remove from history using approved local cleanup
- Re-run safety checks

After push:

- Stop and ask the human
- Treat as incident
- Rotate exposed secrets if any
- Use approved history-rewrite process
- Verify remote history and tags as needed

Do not pretend cleanup succeeded without verification.

## Scope Resolution and Evidence

Every entry point, including direct specialist and Validation invocation, must
independently resolve [scope](#scope) before safety checks. Verify supplied
scope against available evidence; an untrusted or incomplete handoff cannot
waive mandatory scope.

Retain per-artifact scope, supporting evidence, and check applicability with
reasons for `N/A` separately as validation input/evidence. Never add scope prose
or new fields to gate packets. Before forwarding a packet, the caller reconciles
known material scope discrepancies against the artifact and policy, updates that
separate evidence for the next gate, and has the owning gate repeat checks not
demonstrably covered. A clean packet does not confirm the caller's scope; do not
raise a finding solely to communicate a resolved difference.

Applicable safety `FAIL` or `UNCERTAIN` blocks the affected commit, adoption,
export, publication, or disclosure. Revalidate when relevant content, policy,
audience, or destination changes.

## Review Points

Review each in-scope artifact or candidate:

- Before a public push containing it
- Before including it in an export package
- Before adopting generated content from it
- Before publishing it in a release
