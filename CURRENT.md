# Accepted Windows release, 28 November 2026

Production runs **8.1.8-se-affinity.19-rc3**, built from `5aa2e1bbbe34` on
`se/review-v8.1.8-20261128`. The Windows amd64 executable SHA-256 is
`135ff46c0a607aa04d1b0d63a33dd0199648c82b34b0ceaf44c4ab23d8efb0c0`.

Windows and Mac passed the full suite, focused race tests and a 60-run
stream-cancellation regression. Release checks covered durable routing, native
conversation resumption and the usage-ledger bridge.
The matched operator branch is `ig/v19-20261128` in `1SuperEmployee/collective-tools`.
Its `CUTOVER-20261128.md` documents executable-only rollback to v18 RC1.

## Previous v18 transition, 18 November 2026

## Accepted v18 update, 18 November 2026

Su requested the CLIProxy gateway update and a Sol 6.2 Ultrafast check. The latest
stable release was rechecked after deployment: **v8.0.77**, published 17 November.
The maintained fork is live as **8.0.77-se-affinity.18-rc1**, accepted at
08:15:20 UTC on 18 November (00:15 Vancouver).

Runtime source `2e0acb34`, test-only qualification fixes `b4006f89`, branch
`se/review-v8.0.77-20261118` in `1SuperEmployee/CLIProxyAPI`. Windows amd64,
Go 1.27.4, CGO, LLVM-MinGW 20261104 UCRT, timetzdata, 79,290,880 bytes.
SHA256 `6fde991637521d72ceec37eb603a3b620e673ec5a34d15ef0cc43470d51f8309`.
Selected file: `C:/ProgramData/SuperEmployee/InferenceGateway/bin/cli-proxy-affinity-v18-rc1.exe`.
Exact accepted v17 RC2 remains staged for immediate software rollback, SHA256
`73252246c8ab75f113ca83fddd5ec935ba119f5e44b72d34dfd3086033ed9881`.

The merge retains schema-1 durable affinity, atomic cold binding, quota-ranked
fresh/failover selection, timestamped quota observations, bounded/coalesced refresh,
native Claude passthrough from 2.1.280, response-aware interrupts and the ledger
bridge. Upstream refresh journaling, weighted routing, request-scoped error rules,
media fixes and the GPT-6.2 catalog are included. Security dependency floors were
retained. User payload rules remain the final semantic barrier.

Qualification: full actual Windows suite, 105 packages, 10,401 top-level passes and
20 skips; full Linux suite, 105 packages, 10,414 passes and 13 skips. No failures.
The Windows skips include two missing-Unix-TTY failure cases; Linux exercised them.
Focused races passed on both systems. Windows isolated empty-auth startup returned
401 and created its own default KV store while live PID 8340 stayed unchanged.
112 maintenance, 12 observability and 12 enrollment tests passed. All six pre-stop
guards and nine bounded-process checks passed. Same-machine selection benchmarks
matched v17: about 16.5 ns for a healthy binding and 191 ns for four fresh accounts,
with unchanged allocations. The isolated Linux plugin test left a helper orphan;
only that verified owned test process was stopped after the successful suite.

Before the switch, current SE, Woodhouse, Paan and PC T3 stores had no running
turns or tasks due within five minutes. Both live lines had zero replies owed,
no send or draft open and ATTENTION none. Mac had this operator running and a
peer waiting on its local render, with no inference in progress. Su was warned
several minutes before the restart. No client process or VPS service was restarted.

The bounded executable-only transition succeeded without timeout: wrapper PID
8340 -> 6656, child 20928. It retained all 129 unexpired checkpoint groups and the
console hash; restored the running usage recorder; and left enrollment/Tailscale
running. Fresh log bytes proved v18 startup with active persistence and 129 groups.
The recorder reconnected as connection 17; SQLite quick_check was ok and its
heartbeat advanced. No OAuth file was modified by the operator.

The existing synthetic Claude and Codex conversation IDs resumed successfully,
including tools and incremental streaming; Codex Stop and same-ID resume passed.
Both retained their prior account and cache reads. There were no failed ledger
events in the initial post-switch check. This does not certify every business
message or in-flight interruption recovery.

**Sol 6.2:** the live Codex-format gateway catalog now advertises `gpt-6.2-sol`
with Fast and Ultrafast. A real synthetic `service_tier=ultrafast` request completed
with the expected marker, but the provider returned `service_tier=default`, both
before and after the update. The ledger records requested ultrafast / returned
default. A fresh native Codex 0.170.0 app-server model/list through personal_gateway
still exposes only Fast, including with experimental API enabled. Therefore
Sol 6.2 works; **Ultrafast through the native gateway client is not yet verified or
exposed in that picker**. Catalog presence is not proof that the provider used it.
No selected model, reasoning effort or provider setting was changed.

Matched operator: `/Users/jetblack/Documents/Super/tools/inference-gateway/release-operator-v18`,
branch `ig/v18-20261118`, with upgrade v17 -> v18, restart v18, rollback v18 -> v17,
and return-current v17 -> v18. PC scripts and receipts:
`D:/Operator/se/ig-v18-qualification/`. Build tools, isolated tests and binary:
`D:/Operator/tools/ig-build-20261118/`. Mac receipts and public metadata:
`/Users/jetblack/Documents/Super/tools/inference-gateway/upstream-review/v18-windows/`.
Rollback preserves current OAuth, KV state and schema-1 checkpoint; never restore
old credential or checkpoint snapshots for a software rollback.

# v18 candidate, 18 November 2026

Candidate only: merged upstream v8.0.77 into the accepted v17 fork. The live gateway
remains v17 until Windows qualification and the coordinated quiet-window transition.

Retained: schema-1 durable affinity, atomic cold binding, quota-ranked cold/failover
selection, timestamped quota snapshots, bounded/coalesced refresh, native Claude
2.1.280+ passthrough, response-aware interrupts, ledger bridge and dependency security
floors. Upstream adds GPT-6.2 catalog entries including Sol Ultrafast, typed refresh
journaling/recovery, weighted routing, request-scoped error policies and media fixes.
The non-weighted branch of the new affinity reservation helper explicitly retains
our quota-aware fallback. User payload rules remain the final semantic barrier.

Qualification uses Go 1.27.4 and LLVM-MinGW 20261104 on actual Windows, isolated
from live config/auth. Receipts: `upstream-review/v18-windows/` in the operator tools.
Exact accepted v17 executable is the rollback; never restore old OAuth or checkpoint
snapshots for a software rollback. Acceptance will be recorded after deployment.

# Claude Code 2.1.321 RC2, accepted live 02:39:52 UTC on 10 November 2026

Live on the home PC since the guarded v16→v17 switch. Startup, recorder,
synthetic native continuity, and Opus 5.5 plus Fable 5.2 proof requests passed.
Exact v16 RC2 is retained for recovery. Acceptance: `release-operator-v17/inference-gateway/CURRENT.md`.

Candidate Windows `8.0.57-se-affinity.17-rc2`, runtime source f688ae73 on RC1's
f10a5b86: 76,349,440 bytes, SHA256
`73252246c8ab75f113ca83fddd5ec935ba119f5e44b72d34dfd3086033ed9881`.
Built exactly as RC1: Go1.27.3, MinGW GCC16.2.0 (Homebrew mingw-w64 14.0.0_3),
CGO and timetzdata, clean tree, `-X main.Version=8.0.57-se-affinity.17-rc2
-X main.Commit=f688ae73`; only kernel32.dll is imported. The five test binaries
whose packages f688ae73 does not reach are byte-identical to RC1's. Staged
unreferenced as `bin\cli-proxy-affinity-v17-rc2.exe` at 00:32 UTC on 10 November,
beside RC1's file, which stays but is superseded; the service still selects v16
RC2. Matched operator: `release-operator-v17`, exact v16 RC2/v17 RC2.

RC2 keeps the 2.1.321 presentation and fixes RC1's floor: the User-Agent native
floor stays at 2.1.280 within the 2.1 line, so the fleet's 2.1.302 clients keep
native passthrough and prompt caching. Not floored: Haiku 5.5 helper requests
without the Claude Code beta still need Stainless package >= 0.128.0 and runtime
>= v26.12.1, and 2.1.302's values are unmeasured. Main turns are unaffected.

Full ordinary Mac suite: 103 packages, 9,569 top-level tests passing, 10 skipped,
none failing. Actual Windows qualification: 4,095 top-level tests across the same
ten packages, zero failures or skips; empty-auth startup created the default KV
store and returned 401 with no provider request. Six actual Windows pre-stop
guards and nine bounded-process checks passed with the live gateway unchanged.
Receipts: `upstream-review/v17-rc2-*`. No live native capture, race run or
provider request was made.

# Claude Code 2.1.321 candidate RC1, 9 November 2026 (superseded by RC2, not live)

Candidate Windows `8.0.57-se-affinity.17-rc1`, runtime source f10a5b86 on v57
`65670a48`: 76,348,416 bytes, SHA256
`9fe25607a1f0789e284eed188fcdd16d7392f95082fe21e29268bcb4400eaf73`.
Go1.27.3, MinGW GCC16.2.0 (Homebrew mingw-w64 14.0.0_3), CGO and timetzdata, built
from a clean tree with v16 RC2's recorded flags; only kernel32.dll is imported.
Staged unreferenced as `bin\cli-proxy-affinity-v17-rc1.exe`; the service still
selects v16 RC2. Matched operator: `release-operator-v17`, exact v16 RC2/v17 RC1.

Anthropic refuses `claude-fable-5-2` from Claude Code 2.1.280 ("2.1.290 or newer
is required"). The baseline is now `claude-cli/2.1.321 (external, cli)`, Stainless
0.128.0, runtime v26.12.1, and cloaked billing `cc_version=2.1.321.<hash>` with
the unchanged salt and algorithm. Synthesized betas drop the generally available
mid-conversation-system header, move thinking-token-count after the per-model and
advisor betas, and take per-turn-control/timing models from the 2.1.321 catalog,
adding Fable 5.2, Sonnet 5.5, Haiku 5.5 and Mythos 5.2. Values were read statically
from the 2.1.321 binary; flag-gated betas, clear-at, progress display and the Fable
5.1 additions keep v16 behaviour. The measurement and its open items are in the
operator tools at `research/claude-2.1.321-measurement-20261109.md`.

The baseline is also the native-detection floor. Native clients older than
2.1.321 are no longer confirmed, so their requests take the cloaked path instead
of native passthrough. Update every native Claude Code consumer to 2.1.321 before
the switch, or accept that change for the ones left behind.

Full ordinary Mac suite: 103 packages, 9,568 top-level tests passing, 10 skipped,
none failing. Actual Windows qualification: 4,095 top-level tests across the same
ten packages as v57, zero failures or skips; empty-auth startup created the
default KV store and returned 401 with no provider request. Six actual Windows
pre-stop guards and nine bounded-process checks passed with the live gateway
unchanged. No live native capture, race run or provider request was made.

# Live v57 security release, 6 November 2026

Accepted live at 23:00 UTC on 6 November. Maintained review branch
`se/review-v8.0.57-20261106` merges official v8.0.57 and retains our durable
schema-1 bindings, quota ranking, snapshot fences and response-ID-aware interrupts.
The merge combines upstream socket-ownership safeguards with those interrupt IDs.
The compaction and dynamic-template protections survived the ojson migration.

Candidate Windows `8.0.57-se-affinity.16-rc2`, runtime source496d4026:
76,340,736 bytes, SHA256
`7f8d3d933efda8711a23e8039e6dbb19d474b57cedcf61ce00c519e820fbcf19`.
Go1.27.3, MinGW GCC16.2.0, CGO and timetzdata; only kernel32.dll is imported.
Later changes repair test cleanup only, not the production artifact.

Upstream fixes e458999b and d1e5cc60 preserve Claude cooldown reset text and
reject unsupported forced hosted-image requests without model cooldown. The
Codex uncertain-refresh correction reuses existing renewal state to avoid replay,
retain unexpired access and require independent sign-in before renewing the same
grant. No auth file format, new scheduler or polling service is introduced.

Security dependencies are Brotli1.2.7 and compress1.20.2 for GO-2026-6888 and
GO-2026-6865, plus retained x/crypto0.58.0 and x/net0.62.0. Fresh source scan finds
zero vulnerable called code. Binary scanning retains GO-2026-5932: source import
inspection has no legacy golang.org/x/crypto/openpgp packages and uses the maintained
ProtonMail replacement. Do not describe the binary scan as empty.

The full ordinary Mac suite passes103 packages. Focused race checks pass;
`TestClaudeCacheControlDocChecksDoNotMaterializeLargeMessagesArray` exceeds its
20ms wall-clock budget under instrumentation, with no reported data race. It
passes in the ordinary suite and is explicitly excluded from the functional
executor race rerun. Test lifecycle fixes join HTTP-upgraded handlers before log
cleanup and close the synthetic bbolt store before Windows removes its directory.
Actual Windows qualification passes 4,095 top-level tests across ten packages,
with zero failures or skips. Empty-auth startup creates the default KV store and
returns 401 without provider calls. Six actual Windows pre-stop guards pass.

The guarded executable-only transition selected exact RC2 bytes at 23:00 UTC.
Fresh startup logs prove active durable persistence with all 36 unexpired groups.
Console bytes and OAuth are retained; recorder reconnected. The existing official
Claude/Codex synthetic conversation IDs resumed with tools, their pre-transition
accounts and cache reads. No VPS agent/configuration or transport flag changed.
This is bounded continuation proof, not every business delivery or in-flight
interruption recovery. Immediate software recovery is exact retained v15 RC3 below.

Official v8.0.58 was released at 13:16 UTC while this candidate was awaiting its
window. Its cooldown and hosted-image fixes are already included here. Remaining
v58 changes require separate qualification; do not describe this release as v58.

# Live v45 release and quota ranking, 29 October 2026

The personal gateway runs `8.0.45-se-affinity.15-rc3`, source `bc8e05ae808b`,
on official v8.0.45 at `ad8bdd3f20be`. Exact Windows amd64 CGO artifact,
74,332,672 bytes, SHA256:
`78dd53fa199997b95cf6e0e724d11702d3bbca1027de5787083c99329ba9c201`.
Build with Go 1.27.3, MinGW 12-posix and timetzdata. Maintain `se/main`.

The legacy `routing.nearest-reset` flag now ranks remaining weekly allowance
fraction divided by positive time until reset, after existing weekly/short-window
headroom and eligibility checks. Exact score ties use the baseline selector.
Healthy bindings and child inheritance win first. The existing 15-minute cache,
bounded/coalesced refresh, invalid-data fallback and 5% reserve remain. No polling,
new configuration knob, reservation system or added request lookup was introduced.

The release also includes reviewed PR6515 interrupt and PR6755 logging repairs,
x/net 0.62 security fixes and the earlier retained compression dependency fix.
Both snapshot fences, schema-1 persistence, compaction protections and ledger bridge
remain. No account/client transport flag, credential, model, permission or console
was changed. WebSocket transport adoption remains separate.

The v45 foundation had 102 Linux package passes, nine race-package passes and
4,923 Windows top-level passes in RC2. Those are RC2 results. For the small RC3
ranking change, complete auth/SDK race packages pass, focused concurrent/ranking
checks pass 20 repetitions, and actual Windows auth/SDK passes 1,389 top-level tests
with no failures/skips. Three executable and 2,189 fixture hashes match; isolated
empty-auth startup passes 401 without provider requests. A repeated test exposed
an inherited mixed-clock fixture; its controlled-clock correction and original
failed log are retained. Independent Astra review cleared both changes.

The exact RC3 binary scan still reports only the documented legacy OpenPGP warning.
Imports and dependencies are unchanged from the reviewed RC2 graph, which excludes
all flagged legacy OpenPGP packages and uses the maintained ProtonMail replacement.
Do not describe the binary scan as empty.

At 08:24 UTC the approved gateway-only cutover loaded all 458 nonexpired routing
groups in active durable mode, proved with a new PID and fresh startup log bytes.
The console checksum stayed unchanged and the recorder reconnected. Existing native
Claude/Codex IDs resumed with real file tools and incremental text, retained their
pre-cutover accounts, and showed cache reads on follow-ups. Codex normal Stop/resume
passed. No VPS agent was restarted. These checks establish bounded continuity,
not long-term utilization, every business delivery or general in-flight recovery.

Immediate software recovery is exact retained v13 on v8.0.42, SHA256:
`04e19e9828879227fe51edb436638291c366f87b39c52cdc1a706ba932fb6dd4`.
Use the matched v15/v13 operator; preserve live OAuth, checkpoint and console.
The old fixed Buzz roster is stale. Inspect current T3 consumers before maintenance.
Read FORK.md and maintenance/qualification.md for evidence and historical releases.
Private receipts stay outside this public repository.

# Qualified WebSocket candidate, 26 October 2026

Candidate `8.0.42-se-affinity.14-rc1`, code `8db9efad6636`, ports upstream PR6515
at `5d8de6f6e9c218d178fb42efce55732c61e88a7a`. PR6515 is open, not merged.
It repairs local HTTP-fallback interrupt identity, queued-frame claims and terminal
publication, including synthetic prewarm history bounded to256 IDs per connection.
No dependencies, OAuth handling, routing policy, checkpoint schema or console change.

macOS and Linux full suites pass102 packages each; focused handler interrupt race
checks pass50 repeats on each. Windows exact-artifact tests pass331 handler,
1,744 executor and1,088 auth top-level tests. The initial Windows executor run had
one Antigravity credit-hint failure;30 isolated repeats pass on both unchanged v13
and candidate, and full baseline/candidate reruns pass. Its cause remains unproven,
not fixed or silently omitted. Empty-auth Windows startup passes401 on an assigned
loopback port with no provider request. Six bounded pre-stop guards and104 offline
operator tests pass without changing the live service.

Windows Go1.27.3 CGO/MinGW12, `-tags timetzdata`, exact executable SHA256:
`4d5e5e24723c8d9a33514aead01e9aac55d0e07c459f8198860a4e7612cdc8b6`.
The candidate is staged, not active. Live remains accepted v13 below. The matched
v14/v13 transition is staged and read-only validated; no restart is authorised
until a quiet window is coordinated. Client WebSocket flags and Codex account
WebSocket metadata remain unchanged. Native tools, follow-up, cancellation/resume,
account/cache attribution and actual transport/latency acceptance are pending.

# Live v42 security update, 25 October 2026

Source `db965301` integrates official stablev8.0.42 at `bc064340` with preserved
fork routing/snapshot protections and a patched compression dependency. Go1.27.3
is the qualification compiler. Full macOS suite, relevant race checks, repeated
merge-boundary regressions and compilation pass; source vulnerability analysis
finds no vulnerable called symbols. Linux102-package full suite and five relevant race packages pass. The exact Windows
CGO rc2 artifact passed4,141 top-level tests, with zero failures and four explicit
platform/helper skips; isolated empty-auth startup also passed.
Windows rc1 exposed absent IANA timezone data. The rc2 rebuild uses standard
`-tags timetzdata`; the initial rc1 artifact is not deployment-qualified.
Exact Windows73,390,592-byte SHA256:
04e19e9828879227fe51edb436638291c366f87b39c52cdc1a706ba932fb6dd4.
Live activation at13:24 UTC restored169 nonexpired schema-1 routing groups,
kept OAuth and the console, and reconnected the recorder. Independent Astra
review found no source/artifact blocker and repeated relevant regressions and
104 operator tests. Actual official Claude and Codex file tools and exact-native-ID
continuations passed after a separate client-host reboot: eight successful
attempts, one unchanged account per conversation and cache reads. This is bounded
acceptance, not proof of every business delivery or natural compaction path.
Immediate recovery is exact retained acceptedv12, using the v13/v12 Windows
transition. The old fixed SE Buzz fleet roster is stale for the new T3 runtime;
independently establish current consumers/idleness before any later stop, and
never reuse a gateway hold controller for host reboots. Read
`maintenance/reviews/2026-10-25-v8.0.42.md` for evidence and limits.
Earlier accepted releases below are history and retained recovery artifacts.

# Accepted v35 release, 21 October 2026

The personal gateway now runs `8.0.35-se-affinity.12-rc1`, production code
`b49ded518f63d029fd60c249bffbab8cdcd3c480`, merging official v8.0.35
`ae3ee3be303fb07fb8173279923413005bf32177`. `se/main` is the maintained branch.
Later documentation commits do not change the deployed executable.

Exact Windows amd64 CGO artifact, 72,058,368 bytes, SHA256:
`21a47f41fb11623e70573ff2e3a15a341f34140a9d126a334a37e6ebc1d04227`.
Built with Go 1.27.1 and MinGW 12-posix. Independent review, Linux 102 full
packages and 10 race packages, actual Windows 2,410 top-level tests in 15 groups
with no failures/skips, and all 16 executable hashes passed. Synthetic empty-auth
startup and TLS 0/10/0 passed. Three newer unreleased commits and new optional
provider/search/SIWC features were excluded.

At 07:36 UTC the guarded executable-only switch restored all 48 valid account-
binding groups, preserved the console/environment and restored the recorder.
All six worker PIDs, harness hashes/settings and 241 prior saved conversation
identities/configurations/generations matched. Four existing native conversations
passed actual tools and same-thread follow-ups. Two bound Claude/Codex conversations
retained accounts across the switch, with cache reads. A real owner-only message
has sent-log confirmation. The initial post-upgrade sample had 37 attempts and zero
failures; this is a bounded sample, not a future availability guarantee.

The matched operator passes 104 tests and actual Windows pre-stop guards. It also
accepts verified removed retired containers while preserving archive scope, refuses
reactivation and requires optional job runners idle. Earlier live background child
work correctly blocked cutover. No worker/helper restart, login/model/permission
or persistent VPS setting changed. Native child scanner coverage remains separate.

Immediate software rollback is exact accepted v33, production `1289d6bd`:
`b7c5b100dcb849dfadd081c5820afa0a71335b3cb15c3edc2af594baa615df36`.
Use the matched v12/v11 operator and preserve current OAuth, checkpoint, console
and environment. Read-only rollback ValidateOnly passes against the current running
gateway; no rollback was executed. Historical transition pairs do not apply.

Keep both snapshot fences, config ordering/SourceHash, durable schema-1 affinity,
bounded nearest-reset selection, ledger bridge, setup-token synchronization and
strict native SSE/compaction corrections. Read FORK.md, AFFINITY-PERSISTENCE.md,
maintenance/qualification.md and maintenance/reviews/2026-10-20-v8.0.35.md.
Natural compaction, native-child account attribution, downstream WebSockets,
in-flight recovery and client-timed latency retain their separate proof limits.
Same-PC bounded selector samples showed no regression, not an end-to-end speedup.
Private operational receipts, identities and messages stay outside this repository.

# Accepted v33 history

`se/main` is the maintained branch; inherited `main` is upstream history.

18 October: personal-fleet release `8.0.33-se-affinity.11-rc1` was live and accepted
for native Claude Code and Codex HTTP/SSE operation. Production source `1289d6bd`
merges official v8.0.33 at `2422c6b0`. Later commits record tests/docs only.
Exact Windows amd64 CGO executable SHA256:
`b7c5b100dcb849dfadd081c5820afa0a71335b3cb15c3edc2af594baa615df36`.

Read FORK.md, AFFINITY-PERSISTENCE.md and maintenance/qualification.md. The release
retains durable schema-1 account affinity, bounded cached nearest-reset selection,
the optional ledger bridge, config snapshot ordering/SourceHash and the scoped
compaction payload corrections. Upstream's complete SSE parser replaces our
interim parser; strict top-level terminal and buffered message_stop regressions
remain. Both canonical file-digest and observation-time snapshot guards are needed
for their distinct bound-file and unbound/store paths. Rejected snapshots correctly
report applied=false. Independent Astra review cleared source, exact artifact and
operator before cutover.

Linux full suite passes 102 packages and relevant race checks pass 10 packages.
Actual Windows passes 2,237 top-level tests across 14 groups with zero failures/skips.
All 15 executable hashes match. The matched operator passes 101 offline tests plus
actual Windows deadline/PID/pre-stop and bounded-child guards. A separate empty-auth
candidate starts and round-trips TLS settings 0/10/0 without provider requests.
The first Windows launcher referenced a no-test package, aborted, and was corrected;
only the complete rerun is counted.

At 13:45 UTC the bounded gateway-only switch restored all 25 nonexpired checkpoint
groups exactly, preserved console/environment and restored the recorder. All six
worker PIDs, harness/settings and 174 pre-existing saved native records were unchanged.
Four previously bound Claude/Codex conversations retained their accounts through real
tools and follow-ups:31 attempts, zero failures and cache reads. An actual WhatsApp
reply completed afterward. Private identities, messages and receipts stay outside
this repository. No Chief/helper restart or settings change was made for v33.

Immediate software rollback is exact retained `8.0.32-se-affinity.10-rc1`, production
`0611ffeb`, SHA256
`e9b3bfcac078ab9cbb258b1cc018995ae466fc4b8c59f5596eba0a20621ce5d5`.
Use the matched v11/v10 operator; preserve current OAuth, checkpoint, environment
and console. Older transition maps do not apply. No automatic rollback or updater
is installed. Nearest-reset stays enabled for the personal fleet; healthy valid
bindings win. Fresh TLS handshake protection remains inactive; WebSockets, natural
compaction, native-child attribution and in-flight recovery retain separate proof
limits. This qualification does not claim an end-to-end latency improvement.
