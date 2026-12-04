# Crush v0.105.0 compatibility

Depends on core upstream-sync PR https://github.com/aleksclark/crush/pull/13.
The merged release commit is `b4d24ca9f82ed347d2cb09c00ccc68e078b7d928`
(v0.105.0; annotated tag object `fc23187b52e47cfd373922cf79c1f9cbffe23235`).
CI/release workflows temporarily pin reachable stacked core commit
`741c42d8b2232983e1d7a48227c4d0d7a132ba03` from daltoniam/crush, not
a nonexistent SHA in the target repository. Repin to the reviewed core merge
commit/repository before merging this modules PR. This is a CI/release dependency,
not an agents production image pin.

Merge core first, then this compatibility change. Do not deploy either by changing
agents Dockerfile pins until reviewed and deliberately approved.

All existing relative local Crush replacements are retained. Validation used a
temporary uncommitted go.work replacement targeting the merged core. Linux builds
mounted that checkout at /crush-plugin-poc and this repository at /src, matching
the agents Dockerfile layout, with CGO_ENABLED=0 and golang:1.27.4.

Fantasy v0.48.3 replaces the obsolete custom v0.12 fork only after the existing
GPT-6 Astra fixtures pass for Responses and Chat Completions, including streaming,
reasoning effort, token limits and sampling exclusions. Catwalk v3 dependency
metadata is tidied without removing registered plugin/model support.

Every module passed unit tests and vet. Race testing exposed and fixed ACP event
channel send/close synchronization and periodic scheduler publication races.
Tagged OTLP/ACP integration tests and deterministic Astra distro tests pass.
Plugin enumeration works in the Linux arm64 binary; both Linux arm64 and amd64
distributions build. Actual headless serve responds to ACP /agents locally.
External paid model endpoints were not exercised. The OTLP fixture validates a
local receiver; a default-endpoint smoke case may log collector connection refusal
when no external collector is running.

Operator command policy remains separate (core PR #11). Its frozen startup cap
must be integrated/retested with upstream permission modes; workspace config is
not authority to raise that cap. Command policy is not an OS sandbox, and the
network firewall remains the independent network boundary.
