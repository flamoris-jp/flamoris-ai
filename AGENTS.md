# Contributor and AI-agent instructions

## Public documentation boundary

Keep public documentation limited to portable specifications, implementation,
source review and CI evidence. Environment-specific installed versions, hosts,
paths, network/binding/account settings, actual JOB/media receipts, runtime logs,
backups and operational acceptance belong in deployment-owned private records.
Do not copy those facts into public PROGRESS, README, Issues or PR descriptions,
even when described as historical. Generic examples, upstream contract revisions
and synthetic test fixtures are allowed when clearly identified as such.


This repository coordinates FLAMORIS AI architecture and cross-repository work. It is not a shared runtime implementation repository. Read the current-main [PROGRESS.md](PROGRESS.md), README.md, docs/ARCHITECTURE.md, docs/ai-ecosystem.md, docs/ROADMAP.md and [AI #18](https://github.com/flamoris-jp/flamoris-ai/issues/18) before changing integration.

## Cross-thread handoff

PROGRESS.md records the purpose, accepted source baselines, source/design phases and next tasks. Check the linked Issues/PRs and current source before resuming;
an old conversation, an open Issue or a future roadmap entry is not evidence that
completed implementation needs repeating or held work is authorized.

After a source milestone or scope change, update PROGRESS.md with the date,
implementation status, PR/commit and CI, unresolved source items and next action.
Record deployment milestones and real execution results only in private operating records. Keep local
drafts, open PRs, merged source and live acceptance distinct. Architecture changes
belong in docs/ARCHITECTURE.md; detailed source/test inventories belong to the owning
Issues. Verify live infrastructure through flamoris-server-manager when needed;
do not infer it from repository documents. User instructions remain the authority
for scope and resumption.

## Authorization and sequencing

The documentation pass is complete. The subsequent explicit user instruction authorizes deletion-first implementation, tests, review/fix loops and merges for the internal Intelligence connections and obsolete generation subsystem. It does not authorize production deployment, restarts, DB/data/credential changes, paid inference or new Generation/reference-image features.

The retained internal Intelligence contracts, bounded generation source and follow-up review are accepted in main. Do not repeat completed work or use superseded designs as implementation instructions. The subsequent 2026-10-05 instruction explicitly requests Controller implementation. It supersedes the documentation-only preparation scope and authorizes retained-domain extraction, matched Generation MCP/Studio callers, tests, review/fixes and reviewable PRs. Controller #4 and AI #24 are merged; Controller #5, Generation #71 and Studio #65 are merged after the subsequent explicit review/fix-and-merge instruction. PROGRESS §4.8 records tested heads, merge commits and tree equality. Keep main acceptance and pending live deployment distinct. Preserve bounded generation templates, generic provider recipes and retained-data protections; new reference-image/custom features remain separate scopes.

## Pre-deployment feature scope

The subsequent pre-deployment request authorizes bounded ComfyWorkFlow
registration/reference-image generation and Studio Agent conversation model
switching, initially implementation/tests/reviewable Draft PRs only. The subsequent
explicit user merge instruction accepts Controller #7 / Generation #72 / Hub #39 /
Agent #43 / Studio #66 in main. PROGRESS §4.9 records the exact tested heads,
merge commits and tree equality. It supersedes the blanket feature hold for these
two bounded requirements. Live deployment/migration/grant/credential changes
remain outside this scope. Preserve the accepted §4.8 baseline and do not
reintroduce retired custom/v3/Runtime bridge machinery. Future changes require
their own scoped authorization; merge acceptance does not establish live readiness.

## Canonical terminology

- `ExecuteFlow`: AI Runtime's inference dependency/data/control flow.
- `ExecutionPlan`: the existing compiled Runtime representation. Preserve its distinct meaning and current code spelling.
- `ComfyWorkFlow`: ComfyUI graph/API-format JSON. Other provider requests are not automatically ComfyWorkFlow.
- Avoid bare `Workflow` as a new FLAMORIS architecture term. Literal existing symbols, wire fields, paths, external names and historical quotations may retain their real spelling. Never document a configuration/API rename as implemented without changing and testing the implementation.

## Dependency boundaries

MCP is the external adapter/facade boundary. Studio raw Intelligence and Agent execution use shared non-MCP provider adapters; Studio Agent Support uses Agent JSON HTTP. The matched Controller source gives Studio authenticated JSON/binary HTTP and the external facade the same non-MCP domain contract. Their source is accepted in main; do not infer deployment from merge evidence. MCP Hub handles external catalog/routing/connections, not application orchestration or an internal service bus.

Agent is optional personality, conversation/memory, principal/session and context policy. Raw inference and generation do not require Agent. Keep a narrow replaceable internal execution boundary; do not introduce a universal gateway service or duplicate provider adapters merely to remove MCP.

AI Runtime remains model-adjacent inference with ExecuteFlow, compiled ExecutionPlan, supported control points, Jobs/Continuations and resource accounting. It is not a ComfyUI JSON builder or merely an outer loop over opaque APIs. ComfyUI executes its own graphs. Building JSON does not require Agent, AI Runtime, Hub or live GPU inference.

Generation Controller is the shared generation-domain owner in the accepted matched source for Studio and the external Generation MCP facade. Follow its [implementation plan](https://github.com/flamoris-jp/flamoris-generation-controller/blob/b57140954c8bc8176d882a053df70f00fad2be31/docs/IMPLEMENTATION.md) for retained-code reuse, MCP-free contracts and one state authority. The selected initial host is one Controller runtime inside the existing Generation MCP HTTP process. A separate service token protects `/api/v1/generation`; an output-root lifetime lock excludes duplicate processes before construction/recovery. Do not create a runtime per frontend/session. Library reuse in separate frontend processes must not create competing JobStores; split MCP ingress/content from ordinary domain values and keep Studio authorization/product state. GPU Node Manager retains host-wide runtime/GPU lifecycle authority. Its CLI/HTTP/MCP adapters may share one manager; an external MCP surface does not imply internal MCP dependencies.

## Current implementation versus target

Current source/tests establish what exists; the latest explicit decision in #18 defines the target. Mark as-built contracts, retained compatibility routes and future design separately. Historical guidance must carry an explicit superseded label and link when it differs from active instructions.

Preserve user data, identities and evidence. Deleting obsolete source or tests is different from deleting persisted records. On retained paths preserve principal isolation, consent for the complete remotely sent context, immutable input/reference identity, bounded decoding/staging/transfer, safe errors/paths, provenance and uncertain-submit/no-replay behavior. Internal callers still require authorization. Removing a feature must not create a bypass or claim unavailable behavior succeeded.

One state owner remains required. Multiple frontends must not create independent competing stores or reservations. Do not equate lifecycle READY, static JSON validity, real provider qualification and caller authorization.

## Independent model boundaries

Maidionis owns specialization-neutral model/training/evaluation/artifact and bounded inference contracts. Arbitrium owns Decision-specific semantics, curricula and evidence. Neither owns ExecuteFlow scheduling, tool authorization or host lifecycle.

Oblivionis retains its independent name and experimental model authority: Active Field dynamics, firing, forgetting, snapshots and Profundumis recall. Runtime owns bounded application of modulation. Modulating existing inference and triggering new work are distinct. Max-state search and percentage reactivation apply after latent storage during association/recall, not normal firing thresholds or continuous restoration. Do not redesign these models in this correction.

## Review and documentation discipline

Architecture lives in docs/ARCHITECTURE.md; the ecosystem map is orientation and the roadmap records sequencing. Detailed source/test inventories belong to the owning Issues. Retain old Issue history and state, link the new authority, and re-scope unfinished requirements instead of mass-closing or reopening completed work.

Use focused commits and review the resulting text, not only search/replace matches. Check links, code/config literals, dependency direction, terminology and current-versus-target claims. Merges require explicit user authorization; do not confuse mergeability with passing CI or deployment readiness. Do not claim tests that were not run.

Read each target repository before editing. Public documentation must contain no private topology, user data, model weights or secrets. Follow the [shared repository policy](https://github.com/flamoris-jp/flamoris-commons/blob/main/docs/repository-policy.md). Generic infrastructure belongs in Commons or its dedicated packages; domain logic stays with its owner.

Code and documentation are Apache-2.0 unless otherwise noted. Model/data/media/provider terms remain separate. FLAMORIS is provided as-is without guaranteed individual support.
