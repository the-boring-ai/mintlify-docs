<!-- bily-artifacts-source-policy:start -->
## Canonical source and release workflow

Cloudflare Artifacts is the source of truth for this repository. The migration is complete.

- Canonical Git: `https://5c607dfb7e9c7662ae6f4f021bc4d6a6.artifacts.cloudflare.net/git/bily/mintlify-docs.git`. Use this as `origin` for clone, fetch, branches, commits, and push.
- GitHub is a downstream backup mirror. Source changes, review, CI, and releases belong to the canonical Artifacts graph and the existing Cloudflare Build/publisher. GitHub pull requests, Actions, checks, and release uploads are not the Bily development or release path.
- Preserve existing release guards, approval requirements, secrets, customer-facing GitHub integrations, and unpublished work. Read the repository's current release instructions before publishing; a source push or passing CI is not proof of a live release.
- Historical GitHub workflows are retained only as inert fixtures under `.cloudflare/retired-github-workflows/`. They are not automation to enable or dispatch. Keep the GitHub backup mirror available, unarchived, and with Actions disabled.
- Artifacts history begins on November 3, 2025. Never reset Artifacts from GitHub backup refs or replay the completed migration. Use the official Cloudflare CLI for scoped Git credentials; never store tokens in source or remotes.

This policy governs repository hosting and release instructions in older documentation below.
<!-- bily-artifacts-source-policy:end -->

# Bily documentation

Write for the person installing, understanding, verifying, or operating Bily. Complete requested edits and relevant validation; continue already-authorized publishing work through live verification.

## Voice and structure

Lead with the reader's outcome. Use concise, active, concrete language, one job per page, sentence-case headings, and instructions in execution order. Put prerequisites before dependent actions and warnings immediately before risky steps. Preserve consequences and failure modes; avoid hype, vague claims, or calling a task easy.

Start steps with verbs, bold interface labels, and format technical names as code. Give consequential actions an expected result and errors a path forward. Use descriptive links and a useful next action. Code examples use a language tag, exact casing, obviously fictional values, and the shortest safe path with relevant error handling.

## Product language

- Use **Bily** for the product and platform.
- Use **Bily Apps** for installable capabilities managed through Bily.
- Use **Bily API**, **Bily MCP**, and **Bily JavaScript SDK** for developer surfaces.
- Use **browser script** for the installed website runtime.
- Use **tracking URL** for the exact customer-specific browser-script URL.
- Use **store** for an ecommerce property and **website** for the browser surface.
- Use **event** for a named customer or website action and **payload** for its attached data.
- Keep private implementation providers and infrastructure out of public content.

Avoid vague product language such as “powerful,” “seamless,” “robust,” “next-generation,” “all-in-one,” and “leverage.” Do not call a task easy or simple. Make it easy through the instructions.

## Technical invariants

- Keep every example aligned with the exported `@bilyai/js` contract.
- Copy the exact Bily tracking URL. Never remove, reorder, decode, or rebuild its query string.
- Use one installation path per website surface: the raw script for plain HTML or the SDK for application frameworks.
- Treat the initial `PageView` as automatic. Let the browser script track supported client-side navigation automatically; do not duplicate it with manual page-view calls.
- Never include credentials, private tokens, or customer data in examples.
- Preserve API authentication, organization scope, store scope, safety, and retry semantics.
- Keep `openapi.json` generated from `scripts/build-openapi.mjs`; update the generator first.

## Publishing

Before publishing public pages, follow [publishing checks and deployment](.agents/references/publishing.md). Live deployment metadata identifies this repository's `main` branch as the source. Preserve that existing integration; do not assume a separate custom frontend repository or require a Mintlify login merely because of the content format. Reverify the publishing mode in DEPLOYMENT.md: on 2026-10-21, automatic updates were not connected and the existing Manual update action published successfully without new access. Do not turn this observation into a permanent manual-only rule. Verify the actual publication result, not just a source merge. Do not install a replacement integration. For instruction-only changes, validate instructions and links without running a public-page publishing workflow.
