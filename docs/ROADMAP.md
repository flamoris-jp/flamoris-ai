# FLAMORIS AI Roadmap

Updated: 2026-12-10. Source authority: [AI #18](https://github.com/flamoris-jp/flamoris-ai/issues/18).
[Architecture](ARCHITECTURE.md) defines terminology and ownership;
[PROGRESS.md](../PROGRESS.md) records implementation, reviews and CI.

## Implemented source baseline

The [README source matrix](../README.md#implemented-source-boundaries) links the
non-MCP Intelligence/Agent contracts, shared generation Controller and matching
external facade/Studio callers. Controller #5 / Generation #71 / Studio #65 and
the bounded reference-image and conversation-switching sources are accepted in
main. See PROGRESS §4.4, §4.6–4.9 for source review and CI evidence.

Controller / Generation 1.4.0 add the ordinary upscale_model catalog kind and
bounded Real-ESRGAN single-image declarations through existing schema-10 recipes,
managed inputs, verified outputs and one admission authority. Source support
does not establish the configuration, execution or visual quality of a host.

## Remaining source work and verification boundaries

| Area | Source/design requirement | Required verification |
| --- | --- | --- |
| Provider/caller contracts | Preserve strict DTOs, independent user ownership and one domain authority | Synthetic adapter/HTTP/MCP tests and retained-schema compatibility |
| Agent conversations | Preserve principal/session lineage, remote-context consent and uncertain-turn fences | Account isolation, revocation and continuation tests |
| Generation | Define additional profiles individually; reuse existing recipes, leases and Assets | Bounded synthetic inputs, negative model/node cases, restart/no-replay and output validation |
| Studio | Reuse descriptor-driven controls and opaque owner-checked input/result handles | Normalization, browser DTO, authorization and settings-reuse tests |
| Future models/video | Specify model kinds, managed clips/frames, total resource limits and temporal validation | A separately reviewed contract and tests; no implicit composition or scheduler |

Deployment, runtime activation, account/model grants and real-output evaluation
are environment-owned operations. Their dates, hosts, bindings, JOB receipts,
backups and results belong in private operating records rather than this roadmap.
An Issue, candidate model name or completed source PR does not authorize those actions.

## Owning repositories

- [Controller](https://github.com/flamoris-jp/flamoris-generation-controller): generation domain, strict internal API and lifecycle.
- [Generation MCP](https://github.com/flamoris-jp/flamoris-generation-mcp): external tools, ingress/provenance and hosted facade.
- [Studio](https://github.com/flamoris-jp/flamoris-studio): user-facing controls, ownership and publication.
- [Agent](https://github.com/flamoris-jp/flamoris-ai-agent) / [Intelligence](https://github.com/flamoris-jp/flamoris-intelligence-mcp): optional personality and reusable inference adapters.
- [Runtime](https://github.com/flamoris-jp/flamoris-ai-runtime) / [GPU Node Manager](https://github.com/flamoris-jp/flamoris-gpu-node-manager): ExecuteFlow and host lifecycle, respectively.

Historical source designs remain in [LEGACY_DESIGN.md](LEGACY_DESIGN.md). Preserve
authorization, provenance, retained data and unknown/no-replay during all changes.
