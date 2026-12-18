# REA repository guidelines

## Scope and authority

- Keep REA local. CLI and MCP share workflows, sessions and Evidence provenance. Distinguish observations, derivations, inferences and unknowns. Check [provider support](README.md#choosing-a-deep-analysis-provider).
- Follow [contribution scope](CONTRIBUTING.md#contribution-scope). Resolve material authority, scope, side effects and verification questions before integration. New providers or capabilities involving execution, injection, mutation or protection recovery need the maintainer's scope decision before substantial implementation for integration. Proposals, trials and drafts can clarify scope but grant no authority.
- Ghidra uses ephemeral databases, never changes executable bytes or controls the GUI. Windows Ghidra P0 has no mutation authority. IDA is read-only. Never save or close attached GUI databases.
- Back up configuration. Changes must be additive and idempotent. Show the `rea setup` plan and obtain approval before writes or Hopper installation. Users supply Ghidra and IDA. Installers must not install or upgrade unrelated software, including Homebrew, Node, npm, Java or Ghidra.
- Keep selected inputs, output, URLs, paths, digests and metadata. Redact transport credentials and explicitly sensitive values only. Never infer secrecy from names or text. Child inheritance alone does not justify persisting the environment.

## Contracts and ownership

- Follow the [architecture](docs/architecture/architecture.mermaid). Dependencies point inward. Domain owns semantics and contracts, adapters own providers and engine protocols, application workflows serve both CLI and MCP.
- Parse once at the owning boundary with format-aware parsers. Consumers use the owner's facts. Preserve source, identity, omissions, partial facts, uncertainty and failure reasons. Use tagged errors and `Result`. Separate display from identity and lookup. Keep absolute paths, file URLs and HTTP paths distinct.
- Separate ownership from validity, editability and readiness. Malformed owned data may be removable. Unknown identity or applicability stays unknown. Use `src/process/` for supervision and identity. PID plus executable path cannot prove ownership after exit or reuse. Retain ownership after failed cleanup.
- For lifecycle work, follow [completion rules](docs/development/tool-design.md#own-the-lifecycle) and [lifecycle regressions](docs/development/testing.md#lifecycle-regressions). Cover applicable late handshakes, cancellation during final cleanup, mixed child results and cleanup retry. Obtain user agreement before adding speculative race or security complexity, explaining failure, likelihood and cost.
- Check touched code for brittle representations and unclear owners. For bugs and review threads, trace producers and consumers. Check sibling workflows for the same failure, verify matches and working comparisons, then group by cause. Fix the owning representation, complete directly related refactoring, verify consumers and remove obsolete wrappers, aliases, representations and redundant tests. Abstract only observed complexity. Explain cause, fix, validation and remaining cleanup before resolving a thread.
- Follow [tool design](docs/development/tool-design.md). Start from the analyst's question, reuse contracts, respect choices and return useful evidence inline. Derive limits from format, protocol, authority or resources. Account for expansion before allocating and report completeness from examined coverage. Validate converted JSON Schemas against declared dialects and real clients. Bind exact types to named contracts independent of catalog order.
- Fix behavior, discoverability, contracts and recovery at the point of use. Explain in product docs where needed. Reserve skill guidance for judgment or context the tool cannot convey.

## Performance

Preserve correctness, usefulness, compatibility, Evidence, caller choices and safe limits. First reduce total agent context including schemas, calls and retries. Use selection, summaries, paging and retained Evidence while honoring detail, provenance, coverage and limitations. Keep full evidence available. Then reduce time through validated reuse. Define complete cache keys, lifetime and invalidation, and verify live freshness. Bound CPU, copies, memory, concurrency, retention and serialization.

Measure only for performance work or a concrete regression concern. Compare equivalent completed tasks before and after where possible. Report tokens, elapsed and CPU time, peak process-family memory, cold and warm runs, estimates and gaps. Bytes alone prove neither token savings nor speed.

## Development and checks

- Follow [documentation ownership](docs/development/documentation.md) and the [index](docs/README.md). Each `docs/specs/<domain>/<feature-slug>/` has `spec.md`, one `plan.md` and `tasks.md`. Decisions go in `docs/adr/<domain>/<decision-slug>.md`.
- Use [.nvmrc](.nvmrc) and `package.json#packageManager`. In Cursor Cloud prefix Node/npm with `PATH="/usr/local/bin:$PATH"`. Use `npm ci` for dependencies, `npm run build:cached` for runtime and packaged skill, `npm run test:local -- PATH...` for source tests, `npm run test:focused -- PATH...` with artifacts, `npm run check:fast` for types/lint/pre-push and `npm run docs:check` for generated docs. Choose relevant checks. `npm run check:pr` is optional for broad changes or CI diagnosis.
- Follow [testing](docs/development/testing.md), [installer and recovery checks](docs/development/testing.md#checking-installers-and-publisher-downloads) and [boundary regressions](docs/development/testing.md#boundary-regressions) for parsers, inventory, snapshots and projections. Prefer real CLI/MCP workflows, then production boundaries, then producer goldens. Keep module tests for distinct semantics. Preserve malformed input, cancellation, cleanup, permission, capacity and target identity coverage. State gaps. Simulations cannot establish real-provider behavior.
- Coordinate costly checks. For unexpected CPU load stop the owned process family and profile a bounded case before retrying. Inspect production work, fixture creation, subprocesses and repeated setup. Preserve regression coverage.
- Edit source contracts and `.agents/skills/reverse-engineer-anything/`, then regenerate ignored `skills/`, `docs/public/product-catalog.json` and `docs/verification/managed-conformance-*.json` as needed. `.cache/mcp-tool-catalog.json` is test-only metadata. Keep binaries, provider project documents, secrets, `dist/`, `node_modules/` and local plans out of Git.

## Issues and contributions

- Use [issue forms](CONTRIBUTING.md#reporting-issues) with minimal evidence. Distinguish observations, source reasoning, hypotheses, proposals and executed checks. Use `NOT_ENOUGH_INFO` with reasons for gaps. Partial reports and early ideas are welcome.
- Follow [PR ownership](CONTRIBUTING.md#pull-request-ownership-and-readiness) and release conventions. Use Conventional Commit subjects and PR titles. Mark breaking changes with `!` or a `BREAKING CHANGE:` footer. Keep the problem, observable behavior, approach, checks, limitations and real-provider scope current. Address actionable automated findings and explain disagreements.
- The human owner reviews the final diff and evidence, then explicitly declares readiness for initial maintainer review. Leave Author readiness unchecked for them. Preserve draft status unless asked. Later pushes require updated evidence, no repeat sign-off. Readiness checks validate declarations or the documented exemption only. CI and automated reviews confer no human review, scope approval or merge permission.

<!-- BEGIN:turborepo-agent-rules -->

# This is NOT the Turborepo you know

Turborepo configuration, task behavior, and CLI commands can vary between installed versions and may differ from your training data. Resolve the `turbo` package from this file's directory or relevant workspace; in monorepos, it may not be visible from the repository root. For example, run `node -p "require.resolve('turbo/package.json')"` from a workspace that depends on `turbo`.

Read `docs/README.md` inside that installed package first, then read the relevant pages from its `docs/` directory before changing Turborepo configuration or commands. Heed deprecation notices. These bundled docs match the installed package version and are available without network access.

This block is written and re-added by `turbo` before repository-scoped commands when an AI agent is detected. In the Turborepo source repository, its template is defined in `crates/turborepo-cli/src/cli/agent_guidance.rs`. Removing the managed block while updates are enabled means a later qualifying invocation will add it again. Set `"agentGuidance": false` in the root `turbo.json` or `turbo.jsonc` to opt out; this does not remove an existing block. Keep the block committed with your work to avoid an uncommitted change on the next agent invocation.
<!-- END:turborepo-agent-rules -->
