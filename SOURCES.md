# Sources and scope

## Pinned upstream

- Project: [langgenius/dify](https://github.com/langgenius/dify)
- Release: [1.18.0](https://github.com/langgenius/dify/releases/tag/1.18.0), published 2026-10-23.
- Source: [commit `50abea97062110044f15d0e03ccecadd9ccc87ca`](https://github.com/langgenius/dify/tree/50abea97062110044f15d0e03ccecadd9ccc87ca).
- GitHub repository metadata on 2026-10-29 reported 159,862 stars and a 667,581 KB repository size. Stars were used only as a discovery signal. The source was inspected from a shallow checkout of this exact commit.
- The scope is the self-hosted Community Edition represented by the repository. Dify Cloud, Enterprise offerings, Marketplace hosting, and third-party model services are outside this source tree unless separately implemented.

## Reviewed primary files

| Source | Use in this recipe |
| --- | --- |
| [Root README](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/README.md) | Product overview, app workflows, model integrations, RAG, Agents, LLMOps, and public API positioning. |
| [Release 1.18.0 notes](https://github.com/langgenius/dify/releases/tag/1.18.0) | Version-specific Agent routing and streaming, nested Workflow Tools, `.ifpkg`, Agent Knowledge Base, `difyctl`, and upgrade constraints. |
| [Root LICENSE](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/LICENSE) | Upstream Dify Open Source License terms and attribution requirements. |
| [API setup and test guide](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/api/README.md), [API metadata](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/api/pyproject.toml) | Local service boundaries, Python version, Flask/Celery, and `graphon` dependency. |
| [Web package metadata](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/web/package.json), [root package metadata](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/package.json) | Web version and pinned Node.js/pnpm toolchain. |
| [Docker Compose](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/docker/docker-compose.yaml) | Default self-hosted service topology and optional KnowledgeFS profile. |
| [Workflow fixtures](https://github.com/langgenius/dify/tree/50abea97062110044f15d0e03ccecadd9ccc87ca/api/tests/fixtures/workflow) | Static examples of workflow serialization, conditions, iteration, streaming, and retrieval. Fixtures were not executed. |
| [difyctl Agent Skill](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/skills/difyctl/SKILL.md), [skill packaging guide](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/skills/README.md) | Server-discovered CLI behavior and bundled skill layout. The upstream skill files are referenced, not copied into this package. |
| [Node.js SDK license](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/sdks/nodejs-client/LICENSE) | Separate MIT license for that SDK directory; the root license applies to other parts unless a more specific notice says otherwise. |

The tag was resolved with GitHub's tag reference and `git ls-remote`; both identify commit `50abea97062110044f15d0e03ccecadd9ccc87ca`. Version and toolchain values above are source metadata, not tested installation results.

## License notes

The root `LICENSE` describes a modified Apache 2.0 license with additional conditions. It states that operating a multi-tenant environment requires written authorization; in Dify's definition, a tenant corresponds to one workspace. It also says Dify frontend logos and copyright information in the console or applications may not be removed or modified, and notes an appearance patent covering the interactive design. The Node.js client directory has its own MIT license. This summary is not a legal opinion; review the complete notices for the exact files and intended use.

## Recipkg dependencies

- [`software-quality`](https://github.com/recipkg/recipkg/tree/7f05425ae9843b7e8ce15cb80917977eedb36bdd/recipes/software-quality), pinned to Recipkg commit `7f05425ae9843b7e8ce15cb80917977eedb36bdd`, supplies cross-project software and design-quality requirements.
- [`design-directions`](https://github.com/recipkg/design-directions/tree/6fdba350d1effa2d50dc0185095bb91ca7a699ee), pinned to `6fdba350d1effa2d50dc0185095bb91ca7a699ee`, supplies a method for choosing and evaluating product-specific visual directions. It recursively pins [`design-foundations`](https://github.com/recipkg/design-foundations/tree/8c5bf1f1e40719789cf51bc0dfd8f5aeecae0538), which supplies interaction, responsive, and accessibility contracts.

These are prompt-quality dependencies, not Dify runtime dependencies. An explicit `recipkg search "agent workflow"` returned no matching repository candidate when this recipe was prepared; the standard-library design recipes were reviewed directly for applicability.
