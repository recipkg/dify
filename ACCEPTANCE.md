# Acceptance plan

These are required checks for a rebuilt Dify 1.18.0-compatible system. They have **not** been run for this recipe. Use isolated databases, files, credentials, and workspaces; record exact service versions, requests, responses, event order, and exit status. Use deterministic mock model and tool providers unless a case specifically requires an external service.

## Release topology and version compatibility

Start the self-hosted stack with API, WebSocket API, web, workers, scheduler, Agent Backend, Agent runtime, database, Redis, sandbox, and Plugin Daemon on mutually compatible `1.18.0` components. Apply migrations once, then verify API, worker, queue, storage, sandbox, and model readiness separately. Verify the default deployment leaves KnowledgeFS disabled. Enable it only with its separate database, migrations, signing configuration, model profile, workspace cutover, and `/ready` check.

## Workspace isolation and access control

Create two workspaces with distinct members, applications, runs, files, and knowledge resources. Verify each member can access only the resources allowed by the source role policy. Attempt direct-ID access across workspaces for ordinary application APIs, nested Workflow Tool run details, file outputs, Agent data, and imported packages. Check the server response and unchanged data; hiding a UI button is not authorization.

## Workflow editing, execution, streaming, and publish

Import the pinned `api/tests/fixtures/workflow/conditional_hello_branching_workflow.yml`. Execute its documented `hello` and non-`hello` inputs with the pinned graph contract. Assert the selected branch, node output, final result, run record, and event ordering. Edit the draft, verify a validation failure is visible and recoverable, publish the corrected version, invoke the public app surface, and restore a prior version. Keep draft and published behavior distinct.

## Agent routes, streaming, and recovery

Build an Agent v2 node with two configured Output Routes and a deterministic provider response for each route. Verify the selected route is available as a read-only output and only the chosen branch runs. Verify plain text streams incrementally, while structured results, routed results, and default-value error handling remain buffered. Inject failure before and after a tool side effect, then record the actual run state, event log, and recovery behavior; do not infer idempotency or exactly-once execution.

Verify the 1.18.0 Agent composition v2 request is accepted and a v1 request is rejected by the matching Agent Backend. Verify that the old Agent-specific AskHuman resume path is unavailable while a shared Workflow Human Input node still pauses and resumes.

## Nested Workflow Tool

Run a parent workflow that invokes a child workflow. Open the child from parent run history and check step inputs, outputs, files, and access boundaries. Pause, resume, and stop the child; verify the parent and child terminal states agree with the actual release contract. Do not assert exact usage totals unless the observed state supports them; release notes describe some nested totals as approximate.

## Knowledge ingestion and retrieval

In classic Knowledge, ingest an allowed document, follow its processing state through extraction, chunking, indexing, retrieval, and deletion, and verify each failure can be located and retried safely. Check metadata filters, returned source references, workspace access, and the behavior after worker restart. Repeat for Agent Knowledge Base only with KnowledgeFS explicitly enabled and ready. Confirm the two knowledge paths do not silently share permissions or persistence assumptions.

## Portable app packages and CLI

Export and import a Workflow and a Chatflow in both supported `.ifpkg` and YAML paths. Include supported inline Agent, Skill, and file resources in `.ifpkg`; import into a different workspace and verify recreated resources and remapped references. Reject a malformed package without partially corrupting destination state.

Use `difyctl` to discover an operation from the server catalog, inspect its input schema and bindings, create or change a workflow, publish it, export/import its DSL, and restore a version. Submit two edits from the same draft hash and verify the stale write is rejected rather than overwriting the newer draft. Install the bundled `difyctl` skill and verify its links resolve within the installed tree.

## UI, performance, and license review

Run real tasks in the console at narrow and wide viewports. Record actual screen size, browser, language, theme, key pages, loading/empty/error/success states, keyboard path, focus visibility, accessible names, and representative screenshots. Apply the `design` and `quality` dependencies without replacing Dify's own components or claiming compliance without evidence. Record measured workload and environment for any performance claim; no numeric target is specified by this recipe.

Before release or commercial deployment, review the full upstream license and the intended branding, frontend assets, tenancy model, and distribution. This is documentation review, not a legal conclusion.
