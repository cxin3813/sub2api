# Gateway Body Log

Open **Admin → Interaction logs → Capture settings** to enable body capture.
New installations start with capture disabled. Upgrades import the existing
`gateway_body_log_enabled`, `gateway_body_log_capture_request` and
`gateway_body_log_capture_response` switches when no v2 configuration exists.

The file backend defaults to complete capture (`capture_limit_bytes: 0`).
The previous 256 KiB default and 1 MiB ceiling do not apply to new file logs.
The gateway's own request, response and WebSocket limits still apply.

## Storage and configuration

PostgreSQL's private `bodylog` schema stores settings, request metadata, body
references, usage associations and background task links. Body bytes stay in
local files. The module initializes its own schema without allocating new
numbers in the upstream migration sequence.

Set `BODY_LOG_DIR` to an absolute path in a persistent volume, for example
`/app/data/bodylogs`. If unset, the directory is `bodylogs` under `pricing.data_dir`.
The directory must be empty on first use or already belong to this module
(`.bodylog-v2`). Files use mode `0600`; directories use `0700`.

This backend is for a single application instance. Keep its database and
file directory together when backing up or restoring it. On Sub2API 0.2.32
and newer, set `SUB2API_NO_SUPERVISOR=1` when using this backend. Deploy by
replacing the application container rather than overlapping two workers with
upstream's process-level blue-green reload. The workers would otherwise share
an archive directory while maintaining independent recovery and retention state.

A database-only backup
contains references, not the new body data. A future shared object-store backend
must preserve private references, access checks, incremental reads and deletion
semantics; no S3 upload backend is included in this version.

The admin API and page expose:

| Setting | Initial value | Meaning |
| --- | --- | --- |
| `enabled` | `false`, or the imported legacy switch | Capture new gateway traffic |
| `capture_request` | `true`, or the imported legacy switch | Save client and upstream request directions |
| `capture_response` | `true`, or the imported legacy switch | Save client and upstream response directions |
| `capture_limit_bytes` | `0` | No per-body size truncation; a positive value sets an optional limit |
| `retention_days` | `7` | Maximum age, measured from record creation |
| `storage_budget_bytes` | `10737418240` | 10 GiB for owned files, including temporary compression copies |
| `capacity_policy` | `delete_oldest_completed` | Remove oldest completed, indexed records under capacity pressure |

`pause_capture` preserves unexpired logs under capacity pressure. Capture gaps
remain visible and gateway traffic continues. Retention expiry still applies.
Lowering age or capacity limits can remove existing new-module logs on a
subsequent cleanup pass; increasing them cannot restore deleted data. Active
captures and unacknowledged index revisions are protected.
When the new budget is below current usage, cleanup permits one replacement
manifest at a time so it can reclaim space. That temporary metadata remains
accounted; body writes continue to enforce the new budget.

Settings are saved in PostgreSQL and take effect without rebuilding or restarting.
The existing `/api/v1/admin/settings` GET/PUT fields
`gateway_body_log_enabled`, `gateway_body_log_capture_request`,
`gateway_body_log_capture_response` and `gateway_body_log_max_bytes` remain
available through a compatibility adapter. The size field now accepts `0` for
complete capture. New controls live in the independent body-log settings API.
Capture switches and per-body limits are snapshotted when a capture session
starts; retention and capacity use the current configuration.
The writer also preserves 1 GiB of host filesystem space, independently of the
configured file budget. This floor is an internal implementation constant.

## What is recorded

The router discovers the complete route set registered by
`RegisterGatewayRoutes`, including aliases and native Gemini endpoints. Capture
starts before body limits, authentication and admission. Failed requests can be
found without a usage row. Health, login, management and static asset routes are
outside this route set.

The observation directions have distinct meanings:

| Direction | Observed bytes |
| --- | --- |
| `client_request` | Request bytes read by the application |
| `client_response` | Bytes accepted by the application's downstream writer |
| `upstream_request` | Final request bytes read by an application-level upstream exchange |
| `upstream_response` | Upstream response bytes read by the application |

Capturing does not drain unread bodies, alter business payloads or add retries.
An authentication failure whose input was not consumed is `not_read`, rather
than an empty successful capture. A successful writer call does not establish
delivery to the remote client. Headers and content encoding identify the
application observation point; these are not packet captures.

The shared upstream adapter covers HTTP, SSE, multipart and binary bodies.
Plugin transports and the dedicated Gemini/Vertex batch and GCS clients use the
same observer. Nested adapters avoid recording the same HTTP exchange twice.
HTTP request and response completion are tracked independently, so an early
response does not prematurely close an ongoing upload.

OpenAI passthrough/bridge frames, pool lease reads/writes, Grok Realtime, Live
sideband and Live's background observer are observed at message boundaries.
Pool capture belongs to the lease, not the reusable socket. Explicit
`response.create`, `response.created` and `message_start` boundaries start new
directional bodies so optional capture limits reset across those turns.
Unknown protocols retain their framed message stream. The record/parent tree
preserves gateway, upstream attempt and task association.

WebSocket downloads use a lossless `BWS1` archive: four magic bytes followed by
repeated 13-byte headers and payloads. Each header contains a big-endian 32-bit
payload length, one message-type byte, and a big-endian 64-bit Unix timestamp in
nanoseconds. The archive preserves binary messages without base64 expansion.
Its framing bytes count toward a configured body limit.

Async image execution and batch jobs retain a parent association separately
from their business payloads; batch and Live links are persisted in the
extension's task table. Usage IDs are optional associations added after billing.
The module does not change billing, routing, scheduling, retry or task payloads.
WebRTC media sent directly between a client and provider does not pass through
the gateway and is outside capture.

Authorization, API keys, cookies, Live attestation and known signed query
credentials are redacted from metadata. Body bytes are preserved as observed.
Only administrators can inspect them. Sensitive reads and setting changes use
the existing admin authentication and audit middleware.

## Reading large logs

The detail view separates input/history/instructions/tool results, assistant
output/tool calls, parameters/metadata and original bodies. Tool links use
explicit call IDs; ambiguous or absent IDs do not produce guessed links.
Original roles remain available, including Anthropic tool results inside `user`
messages and Gemini's `model` role. Attachments are collapsed and external media
is not loaded by rendered log Markdown.

Anthropic, Chat Completions, Responses and Gemini use read-only parsers.
SSE multi-line data, streamed text/tool arguments and final Responses snapshots
are assembled without modifying the archive. The parser is versioned independently
of the body format.

Each initial text item is at most 64 KiB; item lists use 50-item pages and
virtualize longer lists. Parsing reads at most 32 MiB per body and allows two
concurrent parses. A larger, binary, unknown or interrupted body can still be
read in the original-body view or downloaded in full. Original-body pages replace
one another and support previous/next navigation, rather than accumulating a
full copy in browser memory.

Downloads use administrator-issued, one-use local capabilities with a one-minute
expiry and `no-store`. They stream through the application and do not publish
storage URLs.

The historical `GET /api/v1/admin/usage/:id/body-log` endpoint continues reading
the original BYTEA table. The usage-row link first queries new records by usage
ID and falls back to that endpoint for old records. Historical truncation stays
visible. The original `145_gateway_body_logs.sql` and
`146_gateway_body_logs_usage_log_id.sql` files remain unchanged for migration
ledger compatibility. No historical BYTEA cleanup or bulk migration is performed.

## Durability and resource behavior

Body writers use 64 KiB buffers, with a combined 64 MiB active buffer budget,
and roll into new files every 8 MiB. Buffer exhaustion marks the affected
capture unavailable while business traffic continues. Sealed
files are fsynced, then compressed by a bounded background worker. Compression
replaces the manifest before unlinking the raw file. Metadata index failures
are retried from manifests; a bounded scan resumes interrupted captures after
restart. An unflushed tail can be lost after a crash and is reported as partial.
Repeated archive updates for the same record share one pending queue entry;
updates arriving during processing can schedule one additional pass.

The file budget includes manifests, bodies and temporary compression output.
Cleanup writes and indexes a tombstone before deleting owned payloads, protects
readers, and verifies that the latest manifest revision has been indexed.
Expired content becomes unavailable with a retention/capacity reason.
Old database bodies and unrelated filesystem content are outside cleanup.

Local writes, flushes and fsyncs have a cost on the capture path; compression
and normal metadata indexing run in the background. Storage errors do not become
gateway reader/writer errors. A bounded metadata fallback can preserve searchable
request details when a manifest cannot be saved. Simultaneous storage/index
failure can exhaust that fallback; failure counts and the latest error are
exposed in the page. Initialization failures are reported through application
startup errors.

This moves body traffic out of PostgreSQL and its WAL, but is not a production
throughput guarantee. Measure representative payloads, concurrency, TTFT,
latency, memory and filesystem throughput before selecting a production budget.
The maximum age and budget do not guarantee seven days of retained traffic.

## Maintenance and validation

See [real application acceptance and performance measurements](GATEWAY_BODY_LOG_VALIDATION.md)
for the 2026-11-04 local gateway/browser results and measured capture overhead.
The [main integration review](GATEWAY_BODY_LOG_INTEGRATION_REVIEW.md) covers
retiring old fork behavior, preserving unfinished work and the legacy database
upgrade test.

Implementation lives in `backend/internal/bodylog/`, isolated repository/service
adapters and dedicated frontend components. Core forwarding result types,
protocol function signatures and the global settings DTO carry no body buffers.
When syncing upstream, check added gateway routes, dedicated HTTP clients,
WebSocket implementations and detached/background contexts against these
boundaries.

Useful checks:

```sh
cd backend
go test -race ./internal/bodylog
go test ./internal/service -run '^TestBodyLog'
go test ./internal/server/routes -run '^TestBodyLog' -v
# Use only a disposable, isolated database: this test writes its fixtures.
BODYLOG_TEST_DSN='postgres://…/bodylog_test?sslmode=disable' \
  go test -tags=integration ./internal/bodylog -run TestPostgres -v
```

The tests cover complete bodies larger than 1 MiB, rolling compression and
restoration, late usage association, unread/failed requests, EOF/close behavior,
active previews, crash recovery, capture budget failure, retention/index
protection, parser/tool semantics, every registered gateway route and socket
reuse across different users.

## Reading and searching interactions

The interaction list defaults to root client requests. **Show all exchanges**
also includes upstream attempts and background tasks. Filtering happens before
cursor pagination, including request ID, model, account, platform and time range.
The API's existing default remains all exchanges; the page opts into
`roots_only=true`. Existing API callers retain their previous behavior.

A parsed body's `state` describes semantic parsing, `protocol_state` describes
observed protocol completion, and `capture_state` preserves the byte observer's
state. A protocol completion event does not prove transport EOF or remote client
delivery. The page labels context cancellation as a closed connection rather
than assuming an application failure. Raw bytes and archive states are unchanged.

Refreshing a detail reloads its relationship tree and current raw page without
resetting the reader's raw-page history. Related exchanges are traversed through
all parent levels and paginated per parent. History and large tool results are
collapsed by default, with navigation to the latest loaded message and roles.
Loading more semantic items remains explicit.

New usage associations persist the requested model, optional mapped upstream
model, account and available platform even after capture ends. Child records
inherit the known platform. No historical production rows are backfilled:
older missing metadata remains unknown, rather than inferred from body content.
WebSocket captures record directional message counts and first-message errors.
These additions do not change routing, billing or socket lifetime.

2026-11-09 validation: Body Log race tests, repository/service/routes Body Log
checks, isolated PostgreSQL settings/archive/legacy/task and root-filter cursor
checks passed. Eleven frontend tests including raw refresh, locale checks,
TypeScript and changed-component lint passed. Local Chromium with sanitized API
replay verified root-list display, error feedback, refreshed raw content and
390px layout without overflow or page errors. Production was not modified.
Capacity forecasting and historical metadata backfill are not included in this
patch; retention remains an age ceiling constrained by the file budget.

## Upstream 0.2.20 integration (2026-11-09)

Merged release tag `v0.2.20` (`dab829a4e`) and aligned VERSION with upstream's
follow-up 0.2.20 correction. The two conflict sites were generated Wire wiring
and asynchronous image-task context creation. Wire was regenerated to retain
both upstream lifecycle services and Body Log shutdown.

Async tasks retain the upstream detached ingress-memory reservation, error
return and concrete preread body. The log observer records that already-read
synthetic snapshot without wrapping away the preread zero-copy fast path.
A regression uses a budget equal to exactly one input body and verifies parent
association, readable input, completion and full reservation release.

Validation: frontend full run passed 3,095 of 3,097 tests; its two failures came
from the reasoning-effort integration fixture missing a RouterLink mock. After
adding a local component stub, all three tests in that file passed. The other
385 files' results remain applicable. TypeScript and frontend production build
passed. Body Log and async image compatibility race tests passed. Embedded
backend build succeeded and its binary reports 0.2.20.

The backend unit run excluded the known external Aliyun CAPTCHA cases. All
completed packages passed except one service assertion waiting one second for
content-moderation snapshot refresh. Five isolated repetitions of that same
test passed (0.034 seconds total), consistent with a scheduling-sensitive
timeout under concurrent builds; its implementation and assertion were not
changed. This is not recorded as an entirely green full-suite run.
No production container or database was upgraded in this sync.

## WebSocket status labels

WebSocket records now expose `connection_state` and `interaction_state` separately.
A `101` handshake is not a business result. A record with `first_message_timeout`
means the socket upgraded but no first client message arrived before the configured
wait; `not_started` means no interaction began. A record with `closed` and
`completed` indicates that messages were exchanged and the connection later ended.
The existing record `state`, body states, raw downloads and archive format remain
unchanged.

## Upstream 0.2.23 integration (2026-11-19)

The fork merges upstream main `2af3f1e15` (0.2.23), retaining Body Log and its
latest status UI. The sole textual conflict was Wire's generated cleanup call;
Wire was regenerated with the upstream usage billing combiner and the Body Log
manager both present. HTTP clients, async scopes and WebSocket lease observers
remain connected. Go and all upstream Docker builders now require 1.27.4.

The backend unit suite passed with the known external Aliyun CAPTCHA tests
excluded. Full Body Log race and the pooled-socket lease race test passed.
The frontend full run passed 3,154 tests; one upstream localization assertion
still expected an internal service-tier literal removed from the user-facing
copy. The assertion now checks the current Ultra Fast label while retaining its
model-name checks. That file and Body Log/locale regressions passed (15 tests),
as did TypeScript, changed-test lint and the frontend production build.

An empty isolated PostgreSQL database applied the previous fork's migration set,
then upgraded from 304 to 307 ledger rows. Legacy BYTEA content, imported capture
switches, new file archives and repeated startup remained valid. New Ultrafast
and rollup fields/defaults were checked explicitly. No historical migration file
was rewritten for this release. Deployment recovery uses a retained application
image, a full schema snapshot, affected-table data and configuration snapshots;
these targeted snapshots are not a full current database/body backup.

## Fork images built in GitHub Actions

Run the manual **Fork image** workflow on the intended main commit. It runs
backend unit tests (excluding the external Aliyun CAPTCHA tests), Body Log race
regressions and frontend tests/type checking, builds the existing root Dockerfile,
verifies the embedded version and commit, and publishes
`ghcr.io/cxin3813/sub2api:sha-<full-commit>`. Build caches stay on GitHub runners.
The workflow also retains the same verified runtime image as a three-day Actions
artifact; downloading it does not require local Go/Node compilation.

Deploy only a successful run matching the intended commit. Prefer pulling its
reported GHCR digest, then verify `/app/sub2api --version` before replacing the
application container. Private packages require a registry credential with
read:packages; repository authentication alone does not grant that scope.
Alternatively download the authenticated Actions runtime artifact with `gh run
download`, decompress it into `docker load`, and verify its embedded commit.
Neither delivery path rebuilds the image locally. Retain the running image for
rollback and recreate only the application. Existing local build caches are not
removed by this workflow.

## Upstream 0.2.28 compatibility (2026-12-08)

The Codex request-compression path is observed after its final zstd encoding.
Plugin requests are observed at the selected plugin dispatch instead, so plugins
still receive uncompressed input and an unhandled plugin probe does not create
an extra exchange. Raw archives retain the exact encoded outbound bytes and
Content-Encoding; the reading view decodes zstd within the existing 32 MiB parse
budget and a bounded decoder window. Invalid or oversized decoded content reports
a partial reading result while raw viewing/download remains unchanged.

WebSocket output observation runs after upstream's tool-name and model-metadata
rewrites. Dependency injection retains the Body Log manager and upstream's new
handler dependency. The upstream channel-monitor migration extends the provider
constraint with Ollama Cloud; it does not rewrite existing rows.
