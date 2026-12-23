# OpenAI Plugins Directory submission

## Preview 37 submission

- Version `1.0.0-preview.37`
- Package `dist/bitlantern-openai-skills-1.0.0-preview.37.zip`
- SHA-256 `db6edba635283939cc61bcb3d79c0f27c7a97d8ff85cf0c5f8dda6a91001a1e3`
- Status pending submission and review
- The companion runtime replaces SQLite3 with pure-Rust embedded HPQL (`v0.6.12`) for faster cold
  indexing and smaller workspace index databases, automatically replaces legacy SQLite3 caches on
  first open, and updates dependencies including security fixes.

## Preview 34 submission

- Version `1.0.0-preview.34`
- Package `dist/bitlantern-openai-skills-1.0.0-preview.34.zip`
- SHA-256 `7deb5d40bb22cad16f0e16e6bb76060a911344836ce28d6103006519a739e0bc`
- Status pending submission and review
- The companion runtime expands semantic call and type resolution across Java, C#, Kotlin, C, C++,
  Ruby, and Swift, initializes Tree-sitter grammars lazily, and improves Free/Pro edition guidance.

## Preview 33 submission

- Version `1.0.0-preview.33`
- Package `dist/bitlantern-openai-skills-1.0.0-preview.33.zip`
- SHA-256 `595064bcd0d53c5906656e456a911a2cd65b05b2b6d1a3cc82f38b02002c67c4`
- Status pending submission and review
- The companion runtime expands structural navigation for Java, C#, Kotlin, C, C++, Ruby, and
  Swift and improves local file watching.

## Preview 32 submission

- Version `1.0.0-preview.32`
- Package `dist/bitlantern-openai-skills-1.0.0-preview.32.zip`
- Status pending submission and review
- Release notes cover faster indexing, smaller Linux installations, and update notices for users
  running the separately installed runtime.

## Preview 31 submission

The skills-only package for the existing Bit Lantern listing is ready for portal review.

- Version `1.0.0-preview.31`
- Package `dist/bitlantern-openai-skills-1.0.0-preview.31.zip`
- SHA-256 `471df0aa20faafc7bf759520509c126b3bd6edc363f95a134bd6af72ddda60b3`
- Local validation passed for both skills and the five expected archive members.
- The signed GitHub marketplace tag `v1.0.0-preview.31` points to `6c8e509d3470169555d99ba5a82d9ab437597e5b`. Codex 0.172.0 loaded both skills, connected to six Free tools, and completed definition and incoming reference checks against the released runtime.
- Portal scan, submission and publication are pending. The release workstation had no connected publisher browser on 2026-11-26.
- Release notes for the companion runtime cover stable search pagination, improved Rust and Go ownership resolution, and indexing improvements for Python, PHP and Markdown.

## Preview 30 publication status

- Status: native Preview 30 verified public; exact skills-only ZIP prepared; portal submission pending
- GitHub marketplace: signed tag `v1.0.0-preview.30`, commit `3b8e12b5316c2dfdc796efd35e4b935cf3f19e53`, published 2026-10-26; live acceptance passed
- Portal access: no connected signed-in browser; no Preview 30 scan, submission, approval, or publication observed
- Pending version: `1.0.0-preview.30`
- Last published version: `1.0.0-preview.29` (Atlas Scout), 2026-08-17
- Listing: <https://chatgpt.com/plugins/plugins_6a6e427dd300819196d41d5d1f24da50>
- Package: `dist/bitlantern-openai-skills-1.0.0-preview.30.zip`
- Package SHA-256: `2ff3cc12423aebcb4aaccc20e6325a5ee4c840a996ca7f70232778754c0d35ca`
- Local validation: five expected ZIP members; both skills and canonical Lantern assets; no MCP/app configuration
- Display name: Bit Lantern
- Repository: <https://github.com/ZaguanLabs/atlas-scout-codex-plugin>
- Release notes: First Bit Lantern release; separate update channel, native Zsh navigation, Markdown document graphs, and host-integration fixes. Existing Atlas Scout installations remain on their separate channel.
- Required scans: `bitlantern-code-navigation` and `bitlantern-setup`
- Submit after verifying the native public release and package. Record observed submission, approval, and publication separately.

## Previous submission record


This file is the reviewer-facing source of truth for Atlas Scout directory submissions.

## Publication status

- Status: **Preview 29 published**
- Last published: 2026-08-17
- Directory listing: <https://chatgpt.com/plugins/plugins_6a6e427dd300819196d41d5d1f24da50>
- Published version: `1.0.0-preview.29`
- Pending version: none
- Updated: 2026-08-17
- Prepared package SHA-256: `e96673f837ac41fd968916975f7c750f1ebe02cca3d2ded8431c37cface6d743`
- Local package validation: passed on 2026-08-17; five expected members, no MCP/app configuration
- Public GitHub marketplace validation: passed on 2026-08-17; an ephemeral Codex session loaded
  the Preview 29 skill, called `atlas-scout.symbol_search` once, and resolved the indexed probe to
  `src/lib.rs:1-3`
- Last published skill scans: `atlas-scout-code-navigation` passed; `atlas-scout-setup` passed
- Publisher identity shown by the directory: `Stig-Ørjan Smelror`
- Public developer brand used by the source package: `Zaguán Labs`

OpenAI approved the initial skills-only submission immediately after the publisher completed the
policy attestations. The publisher then published the approved version from the portal. The
Preview 26 skills-only package was uploaded and published through the same listing on 2026-08-03,
followed by Preview 27 on 2026-08-04. Preview 28 was uploaded, approved, and explicitly published
through the same listing on 2026-08-08. Preview 29 was uploaded, approved, and explicitly published
through that listing on 2026-08-17.

## Submission shape

- Shape: **Skills only**
- Package: `dist/atlas-scout-openai-skills-1.0.0-preview.29.zip`
- Reason: Atlas Scout is deliberately local and uses `stdio`. OpenAI's public **With MCP** flow
  requires a public production HTTPS MCP URL, which would change Atlas Scout's privacy and
  deployment architecture. The public skill guides safe setup and correct use of the local tool.
- Public source: <https://github.com/ZaguanLabs/atlas-scout-codex-plugin>

The GitHub marketplace package includes `.mcp.json` for Codex users. The portal ZIP intentionally
excludes `.mcp.json` and `mcpServers`, as required for skills-only uploads.

## Listing fields

- Plugin name: `atlas-scout`
- Version: `1.0.0-preview.29`
- Display name: `Atlas Scout`
- Short description: `Local structural code maps`
- Developer in source manifest: `Zaguán Labs`
- Verified publisher identity: `Stig-Ørjan Smelror`
- Category: `Developer Tools`
- Website: <https://atlasscout.dev>
- Support: <https://atlasscout.dev/docs>
- Privacy policy: <https://atlasscout.dev/legal/privacy>
- Terms: <https://atlasscout.dev/legal/eula>
- Availability: Global, subject to OpenAI's supported countries and regions
- Authentication: None for Atlas Scout Free
- Screenshots: None; the plugin has no custom UI

### Long description

Atlas Scout gives Codex local structural-index evidence for definitions, exact source ranges,
references, static call paths, architecture, and bounded edit impact. It helps coding agents inspect
large repositories without repeatedly scanning unrelated files. Source code stays on the user's
workstation; the separately installed runtime creates a disposable SQLite index inside the selected
workspace. The bundled skills guide safe setup, choose the right structural query, require source
range verification, and preserve text search, builds, and tests for the cases they handle best.

## Starter prompts

1. `Find this symbol and show its exact source range.`
2. `Show callers and references for this function.`
3. `Estimate this change's impact and likely tests.`

## Release notes

Preview 29 quality and efficiency update for Atlas Scout for Codex. The navigation skill now starts
broad or unfamiliar work with one compact `fast_context` call, directs the agent to read the cited
exact ranges before further broad navigation, and adds an explicit stop condition once the evidence
is sufficient. It also keeps literal search, builds, tests, and focused completeness checks in their
proper roles and requires coverage and trust metadata before treating empty structural results as
exhaustive. This skills-only package continues to provide guarded setup guidance for the separately
installed local Atlas Scout runtime. It has no custom UI, external actions, authentication
requirement, or bundled remote MCP server. The update aligns the wrapper with the Preview 29 runtime
while preserving the published local-only architecture.
Reviewers may use Atlas Scout Free with any local source repository; test cases and expected results
are documented in `TESTING.md`.

## Review materials

- Five positive and three negative cases: [TESTING.md](TESTING.md)
- Wrapper license: [LICENSE](LICENSE)
- Product terms: <https://atlasscout.dev/legal/eula>
- Data practices: <https://atlasscout.dev/legal/privacy>
- Security contact: <support@atlasscout.dev>

Before submitting, confirm in the OpenAI Platform portal that the selected publisher identity is
Zaguán Labs and that the submitter has Apps Management write access.
