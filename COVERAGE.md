# Coverage status

**Status: extraction in progress. No Dify runtime, test suite, browser, or independent reconstruction has been run for this recipe.** A fixed source tree was inspected; the checks in `ACCEPTANCE.md` are a plan, not passed results.

## Recipkg delivery checks

- `recipkg pack` resolved all declared dependencies and created an archive with 29 Markdown payload files.
- `recipkg check` passed on the archive and on an unpacked copy. `recipkg build` included the quality, design-directions, and recursive design-foundations prompts and all three recorded commit pins.
- The linked upstream README illustration returned HTTP 200 from the pinned source path.

These checks establish package delivery and link availability only; they do not test Dify behavior.

## Fixed source and static observations

- Upstream tag `1.18.0`, commit `50abea97062110044f15d0e03ccecadd9ccc87ca`.
- Read the root README, root/API/Web `AGENTS.md`, API setup instructions, root license, 1.18.0 release notes, API and Web package metadata, main Docker Compose topology, CLI skill guide, and representative workflow fixtures.
- The API package metadata declares Python `~=3.13.0`, Flask, Celery, and `graphon==0.8.0`; the Web workspace pins Node.js `24.22.1` and pnpm `12.10.1` and the Web package version is `1.18.0`.
- The inspected Compose file defines web, API, API WebSocket, workers, scheduler, PostgreSQL/MySQL alternatives, Redis, sandbox services, Plugin Daemon, and KnowledgeFS components. Release documentation says KnowledgeFS is opt-in and uses a separate database.
- Release notes describe Agent Output Routes, text-versus-structured streaming differences, nested Workflow Tool runs, portable `.ifpkg` resources, Agent Knowledge Base, server-discovered `difyctl` operations, and an Agent composition v2 upgrade boundary. These are release-note observations, not local runtime results.
- Static workflow fixtures include conditional routing and Knowledge Retrieval v2 examples. The fixtures were inspected but not executed.
- Root `LICENSE` is the Dify Open Source License, modified from Apache 2.0 with additional conditions. `sdks/nodejs-client/LICENSE` is separately MIT-licensed.
- Reviewed Recipkg design and software-quality dependencies. `design-directions` transitively pins `design-foundations` at the revision recorded in its own manifest.

## Not yet observed or verified

- Any service startup, database migration, end-to-end request, model/provider call, plugin execution, sandbox execution, document ingestion, vector retrieval, or persistent recovery.
- Browser rendering, actual screen behavior, accessibility, mobile layout, visual measurements, or performance baselines.
- Complete public and console API schemas, workflow node inventory and semantics, Agent event/snapshot lifecycle, all provider/tool integrations, role matrices, data retention, export edge cases, and every storage/vector backend.
- Upgrade or rollback behavior beyond what the pinned release notes state.
- Full reconstruction parity, compatibility with prior releases, deployment on a target platform, or the legal effect of the upstream license on an independent reimplementation.

Do not mark this recipe complete until `ACCEPTANCE.md` is run against the pinned upstream and an independent implementation, the observed contracts are incorporated into the recipe, and every remaining gap is explicitly scoped.
