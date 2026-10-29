# Rebuild Dify Community Edition 1.18.0

## Goal and current limits

Reconstruct the self-hosted Dify Community Edition represented by the `langgenius/dify` monorepo at commit `50abea97062110044f15d0e03ccecadd9ccc87ca`. The target is a collaborative platform for configuring and serving AI applications, visual workflows, agents, and retrieval-augmented generation (RAG).

This recipe captures the release architecture and several 1.18.0 contracts, but it does not yet specify the full API, node catalog, provider matrix, data schema, permissions, or visual system. Read the pinned sources in `SOURCES.md`; mark unrecorded behavior as unknown and extend the recipe before claiming full parity. Do not substitute a generic AI dashboard or silently drop a product area.

Rebuild the self-hosted community product. Dify Cloud, Enterprise-only services, the Dify Marketplace service, hosted model providers, and other remote services are external systems unless separately implemented. Use deterministic fake providers for local acceptance; a model account is not required for core workflow tests.

## Product surfaces

### Studio and application runtime

Provide the web console for workspace members to create, configure, test, publish, monitor, import, and manage applications. Preserve the distinct app modes found in the pinned release, including Workflow, Chatflow, and Agent experiences. Published applications expose their supported public run surfaces and API credentials; keep console administration, end-user application access, and internal service APIs separate.

The console is a graph editor and operational workspace, not a generic chat page. Recover its actual navigation, layout, tokens, node configuration panels, run history, empty/error/loading states, responsive behavior, keyboard operation, and accessible names from the pinned web source before implementing the UI. Preserve existing Dify UI component contracts and product-specific behavior. Use the `design` dependency to choose and evaluate directions; use `quality` for cross-cutting quality requirements. Neither dependency replaces evidence from Dify's own interface.

### Workflows and Agents

Represent workflow definitions as versioned graphs with node configuration, connections, typed variables, validation, execution state, outputs, and observable failures. The API package pins `graphon`; preserve the actual graph and node semantics from the source rather than assuming another graph framework is interchangeable.

Support the release's draft-edit, validation, test-run, publish, version, invocation, run-history, and inspection flows. Preserve streaming event order and per-node outputs. Implement the exact node types and input/output schemas exposed by the pinned release; the current recipe does not yet enumerate that complete catalog.

Dify 1.18.0 documents these specific Agent and nested-workflow behaviors:

- Agent Output Routes let an Agent select a configured workflow branch. The selected route is exposed as a read-only output.
- Plain Agent v2 nodes stream generated text. Structured results, routed results, and nodes using default-value error handling remain buffered.
- A Workflow Tool invocation is a child graph. Run history can drill into its steps; pause, resume, stop, file outputs, and source-app access checks must be preserved.
- The old Agent-specific AskHuman tool and deferred resume path were removed in this release. Shared Workflow Human Input nodes remain supported. Do not conflate the two contracts.

Exact tool, route, retry, cancellation, timeout, and snapshot behavior must be checked against the pinned source. Never promise exactly-once execution for a side-effecting node without a verified contract.

### Knowledge and RAG

Model the document path from source ingestion through extraction, parsing, chunking, metadata, indexing, embedding, retrieval, and user-visible results. Preserve asynchronous progress, retryable failures, permissions, citations or source references, and deletion behavior where the pinned product provides them. Support classic Knowledge separately from the Agent Knowledge Base.

The 1.18.0 Agent Knowledge Base is an opt-in beta based on KnowledgeFS, with its own service and database. Default Compose leaves this integration off. Enabling it requires the release's migrations, signing and verification configuration, model profiles, workspace cutover gates, and readiness check. Do not treat `/health` as proof of readiness or make KnowledgeFS a prerequisite for classic Knowledge.

The complete document formats, vector stores, extraction providers, lifecycle states, and retrieval-ranking contracts remain to be extracted. Do not invent defaults or report indexing success before the configured worker and storage path finish.

### Models, tools, plugins, and project skills

Keep provider credentials server-side. Reconstruct model/provider registration, per-workspace configuration, tool and plugin discovery, invocation, timeouts, errors, and usage reporting from the pinned source. External provider APIs and Marketplace services are optional runtime dependencies and must have deterministic substitutes in acceptance scenarios.

The source includes a standalone `difyctl` CLI and a `skills/difyctl/` Agent Skill. The 1.18.0 CLI discovers its command surface from the server's operation catalog and supports app creation, DSL import/export, settings, environment variables, publishing, and version restoration. Draft hashes guard concurrent edits. Its installer can install the bundled skill. Preserve these as separate product capabilities; do not embed copied upstream skill files in this recipe.

Portable `.ifpkg` app packages include supported related resources. Workflow and Chatflow packages can carry inline Agents, Skills, and their files; importing recreates resources in a destination workspace and remaps references. Preserve the distinction between `.ifpkg` and YAML import/export and implement only the formats supported by the pinned release.

### API, workers, and deployment

The 1.18.0 API package uses Python `~=3.13.0`, Flask, Celery, and `graphon==0.8.0`. The web workspace pins Node.js `24.22.1` and pnpm `12.10.1`; the web application is version `1.18.0`. Preserve the source's API schemas, mode-specific operations, stream protocol, authentication, and error shapes. Avoid hardcoding a retired generic app-run endpoint where the operation catalog is authoritative.

The supplied Compose topology includes the web app, API, API WebSocket service, asynchronous workers, scheduled worker, PostgreSQL or MySQL, Redis, sandbox services, Plugin Daemon, and optional KnowledgeFS components. Reproduce the required service boundaries and configuration from the pinned Compose and environment files. Preserve migrations, uploaded files, database and vector data, agent snapshots, credentials, and environment settings across upgrades.

The release requires API, workers, Agent Backend, and Agent runtime images to move together. Agent run composition v2 replaces v1; local sandbox execution requires a configured authentication token. Preserve existing `PASSWORD_PEPPER`; adding a new value is not a transparent credential migration. Respect the documented reverse-proxy and trusted-client-IP boundary. A passing API health endpoint alone does not establish that workers, providers, storage, sandbox, or KnowledgeFS are ready.

Use durable storage and queues for state that must survive process restarts. Keep workspace ownership checks on every tenant-owned read and write, including nested workflow inspection, files, run history, knowledge resources, and exported packages. Treat external URLs, uploaded documents, model output, tools, and plugin code as untrusted inputs; preserve the source's validation and sandbox boundaries.

## Data and compatibility

Use a relational database for the product's transactional records and the configured storage/vector systems for their respective data. Extract exact tables, ownership relations, migrations, retention, and version semantics from the source before choosing schemas. Do not infer that a workspace identifier alone proves authorization.

Version application drafts, published snapshots, run records, workflow child runs, knowledge-index state, and agent snapshots consistently with the pinned release. Concurrent draft edits must not overwrite newer state silently. Import/export must validate references and report partial failures without corrupting the destination workspace.

Implement upgrade and rollback behavior only from observed migrations and compatibility notes. Back up relational data, vector data, uploaded files, agent snapshots, secrets, and environment files before version transitions. Reject mixed incompatible Agent runtime versions or protocol payloads explicitly.

## Licensing and attribution

The source declares a modified Apache 2.0 license with additional conditions. Its pinned `LICENSE` says multi-tenant operation requires written authorization and forbids removing or modifying Dify frontend logos and copyright information in the defined frontend. It also states that the interactive design is protected by an appearance patent. Review the full license and obtain qualified advice for the intended use; this recipe does not decide whether a clean-room implementation or a particular deployment is covered. Do not copy upstream code, logos, screenshots, or other assets into the rebuild without separately confirming their rights.

## Quality and evidence

Apply `quality` to code structure, errors, security boundaries, and measured performance; do not invent latency, throughput, or memory targets. Apply `design` while preserving the source-specific Dify UI contracts. Record actual viewports, languages, states, keyboard checks, and accessibility evidence when the interface can be run.

For every implemented area, report whether its behavior is source-observed, tested against upstream, independently rebuilt, or still unknown. `ACCEPTANCE.md` is a required verification plan; the cases there have not yet been run for this recipe. A successful package check, static source inspection, or isolated example does not establish a complete Dify reconstruction.
