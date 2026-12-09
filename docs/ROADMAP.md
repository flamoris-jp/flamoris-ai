# FLAMORIS AI Roadmap

Updated: 2026-12-10. Active authority: [AI #18](https://github.com/flamoris-jp/flamoris-ai/issues/18). [ARCHITECTURE.md](ARCHITECTURE.md) defines terminology and boundaries.

The detailed phase checklists, accepted source/CI baselines, pending operational
steps and cross-thread resumption/update rules are in [PROGRESS.md](../PROGRESS.md).
This roadmap lists remaining work. The 2026-10-05 instruction resumes Controller
implementation and matched source integration. Source PR merge and live cutover
remain distinct and require their applicable scoped authorization.

## Current scope

The [README source matrix](../README.md#implemented-source-boundaries) links accepted internal Intelligence/Agent contracts and bounded generation. The [2026-10-05 review](REVIEW_2026-10-05.md) and PROGRESS §4.4 record accepted residual fixes and organization/coordination documentation. Their reviewed source acceptance is complete; Controller source acceptance is also complete. Remaining live gates are profile-specific; the Real-ESRGAN slice is accepted in §4.22.

Controller #5 / Generation #71 / Studio #65 implement one generation authority, the external facade and Studio direct HTTP. Those PRs are merged; PROGRESS §4.8 records acceptance, §4.7 review/CI and §4.6 initial implementation evidence. The subsequent two-feature request implements bounded ComfyWorkFlow registration/init-image generation and Studio Agent model switching. Controller #7 / Generation #72 / Hub #39 / Agent #43 / Studio #66 are also merged after explicit user authorization; PROGRESS §4.9 records their final CI and merge-tree equality. Production deployment, restarts, DB/data/credential changes and paid inference remain outside this source scope.

## Bounded Real-ESRGAN checkpoint — 2026-12-10

PROGRESS §4.22 records Generation MCP / Controller 1.4.0, two catalog-approved
models and two immutable single-image declarations. Both models passed a small
x4 and a 1080p GPU run through external Generation, including output validation
and persistence. Studio's descriptor normalizer accepted the real metadata in a
source check. Studio browser flows and photographic texture are not certified;
video, SeedVR2, RIFE and LTX retain separate scopes. Do not repeat accepted JOBs
or read older blanket live-pending wording as making this slice unfinished.

## Earlier operational checkpoint — 2026-10-11

PROGRESS §4.21 supersedes earlier blanket live-pending statements below for the
fresh installation. Agent/Intelligence prerequisites and both principals' grants,
Studio HTTPS settings, and an Updater-managed Studio 1.0.2 → 1.0.3 update are accepted.
The operator confirmed Assistant conversation, model switching and continuation.
Studio-to-Controller model discovery/real generation, an independent second-account
UI receipt and remaining external clients/providers stay open. The historical
reset-era receipts do not certify this installation; completed setup is not replayed.

## Remaining phases

| Phase | Remaining work | Current status / start condition |
| --- | --- | --- |
| Remaining live inventory | Read current runtime/model roots and unresolved work for the selected next operation | Fresh installation/setup accepted; do not restore pre-reset backup/migration work as prerequisites (PROGRESS §4.21) |
| Intelligence/Agent live acceptance | Preserve configured adapters, both principal/model/personality grants and accepted Assistant conversation/switching; qualify remaining account/consent/fence cases individually | Fresh Assistant slice accepted; raw Intelligence, independent second-account UI and comprehensive fence tests remain (PROGRESS §4.21) |
| Generation live acceptance | Verify retained Image/Speech/Music providers, inputs/assets and unresolved-job protections through the matched Controller/internal HTTP and external MCP paths | Real-ESRGAN external single-image slice accepted; remaining provider/caller/recovery cases stay scoped (PROGRESS §4.22/E3) |
| Operational Generation acceptance | Preserve the configured single Controller and Studio HTTPS/service credential; qualify model discovery and generated results | Fresh connection settings accepted; Studio model discovery/real generation remain (PROGRESS §4.21/E3) |
| Pre-deployment features | Qualify bounded ComfyWorkFlow/init-image separately from accepted conversation-preserving Agent model switching | Source accepted in main; fresh Assistant switching accepted, new Image qualification pending (PROGRESS §4.9/4.21/H) |
| Further product extensions | Define custom nodes, additional provider or multi-step generation requirements individually | Separate scopes (PROGRESS H) |

Controller source acceptance is complete (PROGRESS F/G and §4.8). Fresh installation and connection settings are recorded in §4.21; provider execution acceptance is still scoped separately. Preserve authorization, provenance, retained state and unknown/no-replay guarantees.

## Owning coordination Issues

| Repository | Issue | Responsibility / status |
| --- | --- | --- |
| AI Agent | [#38](https://github.com/flamoris-jp/flamoris-ai-agent/issues/38) | Optional personality, retained ExecutionClient, internal HTTP and direct execution adapters |
| Intelligence MCP | [#10](https://github.com/flamoris-jp/flamoris-intelligence-mcp/issues/10) | External facade over reusable non-MCP provider adapters |
| Studio | [#62](https://github.com/flamoris-jp/flamoris-studio/issues/62) | Implemented raw provider adapters and Agent HTTP; accepted direct generation HTTP source |
| AI Runtime | [#23](https://github.com/flamoris-jp/flamoris-ai-runtime/issues/23) | ExecuteFlow distinct from compiled ExecutionPlan and ComfyWorkFlow; no kernel redesign |
| Generation Controller | [#1](https://github.com/flamoris-jp/flamoris-generation-controller/issues/1) | Shared core/API and single-authority implementation; source acceptance complete; operational cutover pending |
| Generation MCP | [#67](https://github.com/flamoris-jp/flamoris-generation-mcp/issues/67) | Bounded builtin/native generation, generic recipes and retained-state protections |
| MCP Hub | [#36](https://github.com/flamoris-jp/flamoris-mcp-hub/issues/36) | External routing audit; no internal service bus |
| GPU Node Manager | [#11](https://github.com/flamoris-jp/flamoris-gpu-node-manager/issues/11) | Host lifecycle/qualification boundary audit only |
| ComfyWorkFlow registration | [Controller #6](https://github.com/flamoris-jp/flamoris-generation-controller/issues/6) | Controller #7 / Generation #72 / Hub #39; 25-tool contract and bounded reference input |
| Conversation model switching | [Agent #42](https://github.com/flamoris-jp/flamoris-ai-agent/issues/42) | Agent #43 / Studio #66; immutable lineage and explicit same-ID switch confirmation |

Owning PRs and recorded checks establish source completion; an open coordination Issue alone does not make completed implementation pending. Accepted correction sequences and tracker history remain in PROGRESS.md, the linked Issues/PRs and Git history. The [historical roadmap](LEGACY_DESIGN.md) is traceability. Independent native-model, personality, GPU lifecycle and model-research tasks retain their own scopes.
