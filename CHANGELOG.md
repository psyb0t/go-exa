# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.3.0, 2026-12-23

- Regenerated from Exa OpenAPI spec 2.0.0. This release has breaking changes for existing callers.
- Monitors now support two kinds, search and url. `CreateSearchMonitorParameters`, `CreateSearchMonitorResponse`, `SearchMonitor`, `SearchMonitorRun` and `UpdateSearchMonitorParameters` lose their direct fields (`Name`, `Search`, `Webhook`, `Status` and others) and are now union types. New types include `CreateUrlMonitorParameters`, `CreateUrlMonitorResponse`, `CreateMonitorJSONBody` and `CreateMonitor201JSONResponseBody`, with `From*`, `Merge*` and `As*` helpers.
- `GetRun` and `GetRunWithResponse` (on `Client`, `ClientWithResponses` and both interfaces) now take a `*GetRunParams` argument. `NewGetRunRequest` takes it too.
- `GetMonitorResponse.JSON200`, `UpdateMonitorResponse.JSON200` and `DeleteMonitorResponse.JSON200` use new `GetMonitor200JSONResponseBody`, `UpdateMonitor200JSONResponseBody` and `DeleteMonitor200JSONResponseBody` types instead of `*SearchMonitor`. `ListSearchMonitorRunsResponse.Data` is now `[]ListSearchMonitorRunsResponse_Data_Item`.
- `BatchMonitorsRequest.Filter` changed type, with new filter variants `BatchMonitorsRequestFilterType0`, `BatchMonitorsRequestFilterType1` and `BatchMonitorsRequestFilterType2`.
- Removed `FindSimilarResult.HighlightScores` and `SearchResultOutput.HighlightScores`.
- Added `LinkStyle` to `ContentsOptionsText1` and `ContentsRequestText1`, `Browse` to `CreateAgentRunRequest` and `AgentCostDollars`, and `Error` to `AgentRun`.
- Added 402 responses (`JSON402`, `GetJSON402`, `Headers402`) for the create, get, cancel and delete agent run calls, plus `AgentApiKeyBudgetExceededResponse` and `AgentErrorCodeFEATUREUNAVAILABLEINREGION`.
- Added decision question and answer types such as `DecisionQuestion`, `DecisionsInput` and `DecisionAnswerOutput`.
- Webhook URL docs now say the host must be public and that `.local` domains and `example.com` are rejected.
- Added `skip-prune: true` to `config.yaml` so the generator keeps schemas only referenced by webhooks, such as `MonitorWebhookEvent`, which the build needs.

## v0.2.2, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes the `net/http` standard library vulnerabilities GO-2026-7052, GO-2026-7051 and GO-2026-7049 found by govulncheck.
- The development image is based on `golang:1.26.12-trixie` with a new pinned digest.
- Updated the Go version in the go-exa skill setup reference.
- No exported API changes.

## v0.2.1, 2026-11-19

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` standard library vulnerability GO-2026-6859 found by govulncheck.
- The development image is based on `golang:1.26.11-trixie` with a new pinned digest.
- Updated the Go version in the go-exa skill setup reference.
- No exported API changes.

## v0.2.0, 2026-11-05

- Added a generator overlay for unmapped inline discriminators, recursive JSON values and JSON Schema additionalProperties naming collisions.
- Breaking: regenerated Exa specification 2.0.0. SearchResponse is now a union; use AsSearchResultsResponse for ordinary results and AsSearchSynthesisResponse for synthesized output. The earlier research task methods are removed; use the Agent API methods for agent runs. Request models and required response fields also follow the current schema.

## v0.1.5, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.4, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.3, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The skill's frontmatter is valid YAML again; an unquoted colon in the description stopped it from parsing. The setup reference says `ResearchTasksCreate` returns the task in `JSON201`, not `JSON200`.

## v0.1.2, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.1, 2026-10-16

- Added the `go-exa` agent skill. The README's new Agent integrations section has the install commands for Claude Code, Codex and ClawHub.

## v0.1.0, 2026-10-16

- Added `exa`, a REST client generated with oapi-codegen from Exa's OpenAPI document (spec version 1.2.0). It covers search, find similar, contents, answer and the research task endpoints.
- `make generate` downloads the current spec from the exa-labs/openapi-spec repository and regenerates the client. The spec is not committed.
