# Community suggestion reviews

Adoption decisions by [Alexandre Beguel](https://github.com/alebgl77), Agentic AI Architect & external CAIO. These reviews connect an AI-engineering use case with documented maturity, access boundaries and licensing. Evidence comes from upstream documentation and installation guidance; the tools were not installed or executed for these reviews. Classification and sourced stage metadata follow [catalog quality](catalog-quality.md).

## Seele MCP — hosted service outside the catalog scope

Declined [suggestion #13](https://github.com/alebgl77/awesome-ai-architect/issues/13) on 2026-12-27. The [upstream README](https://github.com/SeeleAI/seele-mcp/blob/1a8d64da053c3bb6911d51afc59393acb4291b4b/README.md#L112) puts the repository's source under Apache 2.0 and the hosted services under Seele's own terms. The [plugin configuration](https://github.com/SeeleAI/seele-mcp/blob/1a8d64da053c3bb6911d51afc59393acb4291b4b/.codex-plugin/mcp.json) and the [Python client](https://github.com/SeeleAI/seele-mcp/blob/1a8d64da053c3bb6911d51afc59393acb4291b4b/scripts/seele_client.py#L40) both point to those services. An open-source implementation of the server could be reviewed separately.

## Seele Video Skills — Vision, Voice & Generative Media

Accepted [suggestion #11](https://github.com/alebgl77/awesome-ai-architect/issues/11) on 2026-12-22. The [MIT-licensed](https://github.com/SeeleAI/Seele-Video-Skills/blob/b81b96608a48455e61d17787b1c8c73193e65bc4/LICENSE) Greybox Previz workflow includes a [local recorder](https://github.com/SeeleAI/Seele-Video-Skills/blob/b81b96608a48455e61d17787b1c8c73193e65bc4/skills/greybox-cg-v2v/scripts/record_greybox.py#L3-L14) for reviewing camera moves and shot timing before rendering.

The [final render script](https://github.com/SeeleAI/Seele-Video-Skills/blob/b81b96608a48455e61d17787b1c8c73193e65bc4/skills/greybox-cg-v2v/scripts/run_final_v2v.py#L301-L305) looks for `video_skill.py`, which is missing from the public repository. It also [checks the runtime session](https://github.com/SeeleAI/Seele-Video-Skills/blob/b81b96608a48455e61d17787b1c8c73193e65bc4/skills/greybox-cg-v2v/scripts/run_final_v2v.py#L136-L141). Plan on a Seele Workspace session for the documented final render, as [AleksChen from Seele AI advises](https://github.com/alebgl77/awesome-ai-architect/issues/11#issuecomment-7955424659).

## AI Panel — Inference, Serving & Model Routing

Accepted [suggestion #9](https://github.com/alebgl77/awesome-ai-architect/issues/9) on 2026-12-21. [AI Panel](https://github.com/ai-dashboad/ai-panel) is a self-hosted API gateway with an [MIT license](https://github.com/ai-dashboad/ai-panel/blob/9542bad909bb3ffe5eab2221b3b0ddde77905a28/LICENSE). Its routing decisions matter when clients pay for streamed output.

The upstream tests cover [failover before the first byte](https://github.com/ai-dashboad/ai-panel/blob/9542bad909bb3ffe5eab2221b3b0ddde77905a28/backend/app/dispatch/service/e2e_failover_test.go#L49) and [an interrupted stream](https://github.com/ai-dashboad/ai-panel/blob/9542bad909bb3ffe5eab2221b3b0ddde77905a28/backend/app/dispatch/service/e2e_failover_test.go#L185-L228). After partial output reaches the client, the latter checks that no second provider gets the request and a single charge records estimated usage. This review inspected the tests without running the gateway.

## ReMynd — desktop app outside the catalog scope

Declined suggestion #8 on 2026-12-21. The [upstream README](https://github.com/move37-com/remynd-mcp/blob/a53e5269e36e5170e470f1553de0d89edab0bc5e/README.md#L124) distinguishes the MIT-licensed launcher and configuration files from the proprietary desktop app that ships the MCP server. An open-source implementation of the server could be reviewed separately.

## Orkas — AI Apps & Chat Interfaces

Accepted [suggestion #5](https://github.com/alebgl77/awesome-ai-architect/issues/5) on 2026-12-12. [Orkas](https://github.com/Orkas-AI/Orkas) gives a team one desktop workspace for project files, tasks and conversations across coding agents. Its [source is MIT-licensed](https://github.com/Orkas-AI/Orkas/blob/74747f878be195db0eb3cd276020f1ba7033d264/LICENSE).

For an offline evaluation, use the source build with a local model endpoint and leave voice input off. The [project documentation](https://github.com/Orkas-AI/Orkas/blob/74747f878be195db0eb3cd276020f1ba7033d264/README.md) says voice input sends audio to Orkas for transcription. The packaged app requires sign-in. Enabling cloud sync or project sharing stores the selected data on Orkas servers.

## Hyperconsciousness — accepted for Agent Memory & Persistent Context

**Decision: accepted, with an explicit alpha stage.** Updated on **2026-11-02** for [suggestion #1](https://github.com/alebgl77/awesome-ai-architect/issues/1). The [initial review of 2026-10-08](https://github.com/alebgl77/awesome-ai-architect/blob/b872ef22a3910dd4b3affa987cec7d25febfed25/docs/community-reviews.md) remains available with its release and CI evidence.

**Use case:** evaluate persistent, selectively shared context for agents. Upstream describes an encrypted, append-only knowledge store owned by one trusted node, exposed through CLI, MCP and HTTP interfaces. Scoped, expiring grants make the project relevant to agent-memory architecture and access governance.

**Evidence and maturity:** the [reviewed README](https://github.com/louis030195/hyperconsciousness/blob/5748f89138c6817c88af419b0511cff77d0b4ee4/README.md) explicitly declares developer alpha and changing APIs or commands. The [MIT license](https://github.com/louis030195/hyperconsciousness/blob/5748f89138c6817c88af419b0511cff77d0b4ee4/LICENSE) meets the catalog's open-source scope. `config.toml` records category `memory`, stage `alpha` and that upstream source; publication follows the maintainer's star and the next successful generation.

**Adoption checkpoint:** start with an isolated evaluation store and a read-only grant, inspect the context returned to the model, and validate recovery through the documented verification workflow. Upstream [constraints](https://github.com/louis030195/hyperconsciousness/blob/5748f89138c6817c88af419b0511cff77d0b4ee4/docs/CONSTRAINTS.md) distinguish server grants from OS isolation, disclose plaintext exposure to hosted model providers and explain that revocation cannot recall existing copies. Upstream claims no independent security audit. Acceptance here supports controlled alpha evaluation; it does not establish production readiness.

## Agent QA — declined under the current open-source scope

**Decision: keep outside the generated catalog and retain this evaluation.** Reviewed on **2026-11-02** for [suggestion #3](https://github.com/alebgl77/awesome-ai-architect/issues/3).

**Use case:** QA of applications built by coding agents. The [reviewed README](https://github.com/vostride/agent-qa/blob/2b848e3f094c3c81a9004eb63c236c32adc55da6/README.md) describes natural-language user journeys for web, Android and iOS, with CLI/MCP access and reviewable memory. This is relevant to agent workflow validation. Upstream labels the project early stage; its published benchmark claims were not independently reproduced in this review. The [official site](https://vostride.com) provides product and setup documentation.

**License boundary:** the current [FSL-1.1-ALv2 license](https://github.com/vostride/agent-qa/blob/2b848e3f094c3c81a9004eb63c236c32adc55da6/LICENSE.md) restricts competing commercial uses and includes a future Apache-2.0 grant. That current scope does not match this catalog's [open-source submission criterion](https://github.com/alebgl77/awesome-ai-architect/blob/b872ef22a3910dd4b3affa987cec7d25febfed25/.github/ISSUE_TEMPLATE/suggest.yml). No category or maturity annotation is added.

**Adoption checkpoint:** teams considering a separate evaluation should examine the license against their intended delivery model, then test journey reproducibility, failure evidence and memory inspection. This decision records a scope mismatch while preserving the tool's architectural interest for AI-assisted QA.
