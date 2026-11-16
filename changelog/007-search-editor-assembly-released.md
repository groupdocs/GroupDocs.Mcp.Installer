---
id: 007
date: 2026-11-16
type: change
---

# Search, Editor and Assembly are released; CI covers them

## What changed

- **Assembly is no longer "unreleased".** GroupDocs.Assembly.Mcp 26.11.0 is in the MCP Registry, on NuGet,
  GHCR and Docker Hub, so `"all"` now writes it (it was skipped since 006). README, AGENTS.md and llms.txt
  no longer name Assembly as the example of a product without a registry entry; the skip rule itself is
  unchanged.
- **CI dry-runs cover the products outside Total.** `search,editor,assembly` on the docker channel must
  resolve in the MCP Registry - the step fails if the installer skips any of them as unpublished -
  and `editor,assembly` run on the nuget channel.

## Why

The three servers outside the Total bundle are all published now (Search 26.10.1 image-only, Editor 26.10.0,
Assembly 26.11.0). Until now CI checked only Search, so a broken manifest entry or registry name for Editor or
Assembly would have gone unnoticed.

## Verification

Dry runs against the live MCP Registry (2026-11-16): docker `all` resolves 14 products, including
`assembly (26.11.0)`, `editor (26.10.0)` and `search (26.10.1)`, with nothing skipped; nuget `editor,assembly`
resolves both and writes `dnx` entries.

## Migration / impact

None. Configs listing `"all"` or `"assembly"` now get the Assembly server on the next install.
