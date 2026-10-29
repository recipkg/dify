# Dify reconstruction recipe

```toml
format = "recipkg/1"

[package]
name = "dify"
version = "0.1.0"
kind = "software"
description = "Self-hosted AI application platform for visual workflows, agents, RAG, integrations, and app operations."
entry = "BUILD_PROMPT.md"

[dependencies.quality]
git = "https://github.com/recipkg/recipkg.git"
rev = "7f05425ae9843b7e8ce15cb80917977eedb36bdd"
subdir = "recipes/software-quality"

[dependencies.design]
git = "https://github.com/recipkg/design-directions.git"
rev = "6fdba350d1effa2d50dc0185095bb91ca7a699ee"
```

This recipe targets the self-hosted Dify Community Edition monorepo at release `1.18.0`, commit `50abea97062110044f15d0e03ccecadd9ccc87ca`. Its current scope is a source-based reconstruction outline, not a complete behavior specification or a validated replacement. See `COVERAGE.md` before using it as a build contract.

The source declares the Dify Open Source License, a modified Apache 2.0 license with additional conditions. The multi-tenant and frontend attribution terms are summarized in `SOURCES.md`; downstream use requires reviewing the full pinned license. No upstream implementation code or assets are included here.

`quality` and `design` are Recipkg guidance dependencies. They are not Dify runtime packages. The `design` package recursively includes its pinned design-foundations dependency.
