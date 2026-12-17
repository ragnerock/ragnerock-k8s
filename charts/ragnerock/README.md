# ragnerock

![Version: 1.11.0](https://img.shields.io/badge/Version-1.11.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: v2026.12.03](https://img.shields.io/badge/AppVersion-v2026.12.03-informational?style=flat-square)

Ragnerock research intelligence platform

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| accountLifecycle | object | `{"purgeBatchSize":5000,"purgeClaimBatchSize":10,"purgeEnabled":false,"purgeLeaseSeconds":900,"purgeMinDelayHours":24,"purgeStepBudgetSeconds":120,"retrievalPeriodDays":30}` | Closing and purging accounts. A closed account is inert and kept for the retrieval window, then purged in bounded steps on the worker. |
| accountLifecycle.purgeBatchSize | int | `5000` | Rows one purge delete statement removes. |
| accountLifecycle.purgeClaimBatchSize | int | `10` | Closed accounts the purge tick moves to purging per call. |
| accountLifecycle.purgeEnabled | bool | `false` | Whether closed accounts are purged once due. While off, nothing is deleted. |
| accountLifecycle.purgeLeaseSeconds | int | `900` | Seconds a purge step owns its account before the purge tick may re-dispatch it. |
| accountLifecycle.purgeMinDelayHours | int | `24` | The least hours between a close and its purge, even when the owner waived the retrieval window or an operator asked for an immediate purge. |
| accountLifecycle.purgeStepBudgetSeconds | int | `120` | Wall-clock seconds one purge step may spend before handing the rest to the next step. |
| accountLifecycle.retrievalPeriodDays | int | `30` | Days after a close before the account is purged: the window in which an operator can reopen it for the customer to retrieve their data. |
| agentInputs | object | `{"codeCacheMaxBytes":256000000,"codeMaxBytes":20000000,"codeMaxRows":100000,"codeTotalMaxBytes":40000000,"contextMaxChars":200000,"valueMaxBytes":262144}` | Agent inputs bound into task runs and rendered into prompts. |
| agentInputs.codeCacheMaxBytes | int | `256000000` | Byte budget for the worker's per-process cache of materialized code inputs |
| agentInputs.codeMaxBytes | int | `20000000` | Ceiling on a single code task's input, in bytes |
| agentInputs.codeMaxRows | int | `100000` | Ceiling on the rows of a single code task's tabular input |
| agentInputs.codeTotalMaxBytes | int | `40000000` | Ceiling on all of a code task's inputs for one run, in bytes |
| agentInputs.contextMaxChars | int | `200000` | Ceiling on the input context rendered into one prompt, in characters |
| agentInputs.valueMaxBytes | int | `262144` | Ceiling on a value input's serialized inline value, in bytes |
| agentNodes | object | `{"maxRetries":5}` | Workflow node error handling. |
| agentNodes.maxRetries | int | `5` | Upper bound on a node's max_retries (on_error RETRY); larger requests are refused. |
| alerts | object | `{"allowPrivateWebhooks":false,"maxRulesPerAccount":50}` | Error-rate alerts: rules a workspace's admins set, evaluated every five minutes, notifying by inbox, email or webhook |
| alerts.allowPrivateWebhooks | bool | `false` | Let alert webhooks reach private addresses, for chat or paging tools inside your own network |
| alerts.maxRulesPerAccount | int | `50` | The most alert rules one workspace may have |
| api.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| api.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| api.assignmentStreamPollSeconds | float | `2` | Seconds between an assignment's live stream reading the assignment and its transcript for what changed |
| api.auditBundleDownloadLinkSeconds | int | `60` | Seconds an audit support bundle's one-time browser download link works |
| api.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| api.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| api.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| api.capacityRetryAfterSeconds | int | `2` | Retry-After sent with a shed 503, honoured by the frontend's reconnect, and with the 503 for a database connection lost to a failover |
| api.capacityWaitSeconds | float | `5` | Seconds a request waits for capacity before it is rejected |
| api.cellSourcePassageMaxChars | int | `2000` | Characters of a paragraph, or of a spreadsheet row's cells, a query cell's source card is sent |
| api.cellSourceResolveMaxAnchors | int | `200` | Most anchors one request to resolve query cell sources may carry (a 100-row results page with two anchored sources is 200) |
| api.codeReviewSaveTimeoutSeconds | int | `15` | Seconds the security review's model call may run when a CODE task is created or updated. The review is advisory, so past this the save returns without a verdict. |
| api.conditionTestSampleTextMaxChars | int | `200000` | Longest item text a condition test may send, in characters. A decision question sends the text to the decision model, one paid call per question |
| api.dbServiceMaxConnections | int | `40` | Concurrent HTTP connections to db-service, bounding the source so a spike queues here rather than arriving as load db-service has to shed |
| api.dbThreadpoolSize | int | `64` | Threads serving blocking DB work off the event loop |
| api.documentDownloadChunkBytes | int | `1048576` | Size (bytes) of each chunk streamed back to the client on a document download |
| api.documentDownloadSpoolMaxBytes | int | `8388608` | A document download is staged in a temporary file before it is streamed back; up to this many bytes it stays in memory, past it the file moves to disk |
| api.documentIngestChangeBatchLimit | int | `1000` | Documents one request may ask the last ingest change for. Matches the largest page of documents a listing serves |
| api.documentStatusFilterMaxIds | int | `10000` | Most documents a status filter on a document listing may name before it is refused. Status comes from jobs, so the filter becomes a list of document ids |
| api.embeddingDocumentTestExcerptChars | int | `200` | Characters of a failing input's text shown when an embedding document test is asked for excerpts |
| api.embeddingDocumentTestMaxBytes | int | `20971520` | Most text one embedding document test sends, in UTF-8 bytes, whatever the item count. Kept under the model-service's request limit and Cloud Run's 32 MiB request limit |
| api.embeddingDocumentTestMaxConcurrentPerAccount | int | `2` | Embedding document tests one account may have running at once on one API pod. Counted per pod, so an account's ceiling is this times the number of pods; the rate limit bounds it across pods |
| api.embeddingDocumentTestMaxItems | int | `200` | Chunks or rows an embedding document test covers by default, from the start of the document |
| api.embeddingDocumentTestMaxItemsEntire | int | `5000` | Most chunks or rows an embedding document test covers when the whole document is tested |
| api.embeddingDocumentTestPageSize | int | `500` | Chunks or rows read from the data store per request while loading a document for an embedding document test |
| api.embeddingDocumentTestRetryAfterSeconds | int | `30` | Retry-After sent, in seconds, when an account is already running its share of embedding document tests |
| api.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| api.image.name | string | `"api"` |  |
| api.image.tag | string | `""` |  |
| api.manualRunMaxDocuments | int | `5000` | Most documents one manual-run request may fan out over, one run each. Runs are created inside the request, so a larger run is refused rather than left to time out |
| api.maxConcurrentRequests | int | `18` | In-flight ordinary requests one API pod accepts before it starts shedding. Sized to `database.poolSize + maxOverflow`, because a request in this class holds a connection for most of its life. On Kubernetes there is no platform concurrency behind it, so this gate is the ONLY bound -- which is why the chart checks it against the pool rather than trusting it |
| api.maxConcurrentStreams | int | `40` | Concurrent streaming requests (SSE, NDJSON, MCP waiters) one pod admits. A separate class: a stream holds a request slot for minutes and a DB connection for almost none of it, and every logged-in browser tab holds two permanently |
| api.orphanCleanup.batchSize | int | `1000` | Rows per DELETE statement (1-1000). One run still clears an account's whole backlog. |
| api.orphanCleanup.dryRun | bool | `false` | Count orphans and delete nothing. Useful on a first rollout to see the backlog before anything is removed. |
| api.orphanCleanup.gracePeriodHours | int | `24` | Hours an orphan must have existed before it is swept. Chunks of a document deleted more recently, and newer revisions, are left alone. |
| api.pagePreviewCacheSeconds | int | `3600` | Seconds a browser may cache a page preview |
| api.pagePreviewFileCacheIdleSeconds | int | `300` | Seconds a previewed PDF stays in the instance's file cache after its last use |
| api.pagePreviewFileCacheMaxBytes | int | `134217728` | Bytes of recently previewed PDFs each instance keeps in memory, so hovering down a column downloads each file once |
| api.pagePreviewMaxDocumentBytes | int | `52428800` | Largest PDF a page preview opens, in bytes |
| api.pagePreviewMaxPixels | int | `4000000` | Most pixels a page preview image may have, so a long, narrow page cannot render tens of thousands of pixels tall |
| api.pagePreviewMaxWidthPx | int | `1600` | Widest page preview image rendered, in pixels |
| api.platformOperatorDomains | list | `["localhost.local"]` | Email domains whose users are platform operators: the only users who can migrate and backfill the shared default data DB. The bootstrap admin is `admin@localhost.local`; add the domain your install's operators log in with |
| api.pydanticSchemaImportMaxChars | int | `100000` | Largest Pydantic source paste a schema import accepts, in characters. Parsing is static (no code runs), but each request parses arbitrary pasted Python |
| api.queryTabularTablesListLimit | int | `500` | Cap on tabular tables returned to the query explorer's flat table list. A project past this is better served by the paginated db-service catalog |
| api.replicaCount | int | `1` |  |
| api.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| api.rulesTestSiblingsPageSize | int | `500` | Results read per page when trying rules on one stored result of a multi-annotation task gathers its other results |
| api.searchQueryMaxChars | int | `4000` | Longest search query accepted, in characters. Queries are embedded (and on the tools route sent to an LLM), so this bounds the provider cost of one search |
| api.service.port | int | `8080` |  |
| api.service.type | string | `"ClusterIP"` |  |
| api.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| api.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| api.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| api.taskSample.maxFileBytes | int | `20971520` | Max workbench attachment size accepted by the parse-sample endpoint. The file rides to the worker as base64 JSON (~4/3 the size), so keep it at or below 20 MiB |
| api.taskSample.parseTimeoutSeconds | int | `300` | API-side read timeout on the synchronous worker parse call, in seconds. Whole-document OCR of a large PDF via an external backend takes minutes |
| api.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| api.toolMatchMaxCalls | int | `50` | Newest tool calls of a record searched for where a value came from (at most 200) |
| api.toolMatchMaxChars | int | `40000` | Characters of each tool call's text searched for where a value came from |
| api.toolMatchSnippetChars | int | `300` | Characters of a tool call's text a source card is sent around the value |
| api.url | string | `""` | The address browsers and third parties reach the API at, an absolute http(s) origin such as https://api.example.com. Used for the frontend's `NEXT_PUBLIC_API_URL` and, as `PUBLIC_API_URL`, for the address outside AI tools connect to (the Ragnerock MCP server and its sign-in issuer) and the client metadata document an authorization server fetches while a user connects an MCP tool. The chart ships no ingress, so whatever fronts the API must route `/api/mcp`, `/.well-known/*` and `/api/oauth/*` to it. Required while `platformMcp.enabled` is on |
| api.validationStreamReadTimeoutSeconds | int | `120` | Read timeout between events of a streamed validation run, in seconds. One test can take a reasoning model most of a minute on large inputs |
| api.validationTokenTtlSeconds | int | `900` | How long a passing AI-settings validation lets a save of the same settings skip re-testing, in seconds |
| api.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| api.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| assignments | object | `{"compactionHighWaterTokens":140000,"compactionTimeoutSeconds":120,"designerAskDefaultHours":24,"designerTokenBudget":300000,"enabled":true,"leaseTtlSeconds":180,"maxActivePerProject":50,"maxAgeDays":30,"maxChildren":10,"maxConcurrentTurns":2,"maxConsecutiveFailures":3,"maxLeaseReclaims":3,"maxMcpDepth":3,"maxTurns":50,"maxTurnsCeiling":1000,"questionReminderHours":24,"reapBatchSize":25,"reapMaxBatches":8,"reapRecheckDays":7,"retentionDays":365,"retryDelaySeconds":60,"strandedAfterMinutes":15,"subagentDefaultTokenBudget":500000,"subagentMaxActivePerUser":10,"tickBatchSize":50,"tokenBudget":1500000,"tokenBudgetCeiling":50000000,"turnMaxIterations":40,"turnTimeBudgetSeconds":1500,"turnTokenBudgetCeiling":2000000,"waitDefaultDays":7,"waitMaxDays":30}` | Agent assignments: an agent given a piece of work, run one turn at a time in the worker under a renewable lease. |
| assignments.compactionHighWaterTokens | int | `140000` | Estimated tokens an assignment's rebuilt history may reach before the worker compacts it at the start of a turn. |
| assignments.compactionTimeoutSeconds | int | `120` | How long a turn-boundary compaction's summary call may take, in seconds. It runs before the turn's clock starts; together with turnTimeBudgetSeconds it must stay inside the 1800 s dispatch deadline. |
| assignments.designerAskDefaultHours | int | `24` | How long the workflow designer waits for a reply to its proposal, in hours; both its default and its cap. |
| assignments.designerTokenBudget | int | `300000` | The workflow designer's budget, in cost-weighted tokens. |
| assignments.enabled | bool | `true` | Allow agent assignments to be created. Off, the assignment routes answer 404; assignments already queued still run, since a pause is what stops those. |
| assignments.leaseTtlSeconds | int | `180` | How long a delivery's lease lasts without renewal. A running turn renews it every iteration, so this is how long a delivery that died mid-turn keeps the next one from reclaiming and resuming its turn. |
| assignments.maxActivePerProject | int | `50` | How many of a project's assignments may be queued, running or waiting at once. A new assignment over the cap is refused. |
| assignments.maxAgeDays | int | `30` | Days an assignment may run for when given no deadline, and the latest deadline it may be given. Overridable per account. |
| assignments.maxChildren | int | `10` | Children one assignment may dispatch in its life. A child that names no budget takes the parent's remaining budget divided by the children it may still dispatch. |
| assignments.maxConcurrentTurns | int | `2` | Maximum concurrent assignment turns per worker instance. Each holds its delivery for up to turnTimeBudgetSeconds, so the pool is small. |
| assignments.maxConsecutiveFailures | int | `3` | Turns that may fail in a row before an assignment pauses and the person it runs as is notified; a failed turn short of it is retried. |
| assignments.maxLeaseReclaims | int | `3` | How many times in a row an assignment's lease may lapse without its turn making progress before the assignment pauses |
| assignments.maxMcpDepth | int | `3` | The deepest chain of assignments agents may start through the Ragnerock MCP server's start_subagent; the server refuses at this depth |
| assignments.maxTurns | int | `50` | How many turns one assignment may take. Overridable per account. |
| assignments.maxTurnsCeiling | int | `1000` | The largest assignment turn count an account's AI config may set |
| assignments.questionReminderHours | int | `24` | Hours before an agent's question reaches its deadline that the person it was asked of is reminded, once, if it is still unanswered. |
| assignments.reapBatchSize | int | `25` | Finished assignments the retention reaper takes per page. |
| assignments.reapMaxBatches | int | `8` | Pages the retention reaper takes per run; a backlog drains over runs. |
| assignments.reapRecheckDays | int | `7` | Days an assignment the reaper found still named by an annotation waits before the reaper looks at it again. |
| assignments.retentionDays | int | `365` | Days a finished assignment's transcript is kept before the retention reaper deletes it, unless an annotation still names the assignment. Overridable per account. |
| assignments.retryDelaySeconds | int | `60` | Seconds a failed turn waits before it is retried from its checkpoint. |
| assignments.strandedAfterMinutes | int | `15` | Minutes a queued assignment may wait for its delivery before the tick takes its publish to have failed and publishes its turn again. |
| assignments.subagentDefaultTokenBudget | int | `500000` | Cost-weighted tokens a subagent an outside agent starts may spend when it asks for no budget; never more than the account's assignment budget. |
| assignments.subagentMaxActivePerUser | int | `10` | Active subagents and design sessions one person may have in one project at once. |
| assignments.tickBatchSize | int | `50` | Rows each of the tick's assignment scans (due waits, lapsed leases) takes per pass. |
| assignments.tokenBudget | int | `1500000` | What one assignment may spend, in cost-weighted tokens (output + uncached input + a fraction of cached input). Fixed when it is given; spending it fails the assignment. Overridable per account. |
| assignments.tokenBudgetCeiling | int | `50000000` | The largest assignment token budget an account's AI config may set |
| assignments.turnMaxIterations | int | `40` | Maximum loop iterations one turn may take across all its deliveries. |
| assignments.turnTimeBudgetSeconds | int | `1500` | Wall clock for one delivery of a turn. Must stay well inside the 1800 s Cloud Tasks dispatch deadline: a delivery that reaches it hands the turn to the next one. |
| assignments.turnTokenBudgetCeiling | int | `2000000` | The largest notebook and agent turn token budget an account's AI config may set; larger values are refused, and a stored value above it is clamped |
| assignments.waitDefaultDays | int | `7` | Days an assignment waits when it names no deadline. |
| assignments.waitMaxDays | int | `30` | The longest deadline a wait may name, in days. Cloud Tasks cannot schedule a delivery further out than 30 days. |
| audit.batchMaxBytes | int | `819200` |  |
| audit.batchMaxEvents | int | `50` |  |
| audit.bundles | object | `{"listDays":30,"maxAttempts":3,"maxBytes":5368709120,"maxRangeDays":60,"maxTraces":10000,"partMaxBytes":134217728,"retentionDays":7,"runningLeaseMinutes":45,"stepSeconds":600,"traceConcurrency":8}` | Support bundles (docs/design-docs/audit-support-bundles.md): an admin's one-off zip of the audit log for a range. Read by the API and audit-service |
| audit.bundles.listDays | int | `30` | How far back, in days, the bundle list looks |
| audit.bundles.maxAttempts | int | `3` | Attempts one build step may use before the bundle fails |
| audit.bundles.maxBytes | int | `5368709120` | Cap on a bundle's size in bytes; past it the bundle fails |
| audit.bundles.maxRangeDays | int | `60` | Longest range one bundle may cover, in days |
| audit.bundles.maxTraces | int | `10000` | Most runs one bundle traces; the manifest counts the runs left out |
| audit.bundles.partMaxBytes | int | `134217728` | Uncompressed bytes per staged part |
| audit.bundles.retentionDays | int | `7` | Days a finished bundle's zip is kept |
| audit.bundles.runningLeaseMinutes | int | `45` | How long a running build step belongs to its delivery. Raised above the queue's dispatch deadline if set lower |
| audit.bundles.stepSeconds | int | `600` | Time budget of one build step, in seconds. Lowered to half the queue's dispatch deadline if set higher |
| audit.bundles.traceConcurrency | int | `8` | Traces built at once, so a warehouse-backed data DB isn't flooded |
| audit.drainTimeoutSeconds | float | `8` |  |
| audit.emitEnabled | bool | `true` |  |
| audit.errorMessageMaxChars | int | `2000` |  |
| audit.eventMaxBytes | int | `512000` |  |
| audit.flushIntervalSeconds | float | `2` |  |
| audit.imageMaxBytes | int | `716800` | Largest single stripped audit image (bytes) the emitter ships to the image sink |
| audit.imageQueueMaxBytes | int | `33554432` | Byte ceiling on the audit emitter's in-memory image queue |
| audit.imageStoreEnabled | bool | `false` | Rollout flag: ship stripped audit image bytes to audit-service for content-addressed blob storage |
| audit.kwargsSummaryMaxKeys | int | `50` |  |
| audit.listLimitCap | int | `200` |  |
| audit.payloadFieldMaxBytes | int | `204800` |  |
| audit.promptPreviewMaxChars | int | `500` |  |
| audit.queueMaxBytes | int | `134217728` |  |
| audit.queueMaxEvents | int | `10000` |  |
| audit.resnapshotTurns | int | `10` |  |
| audit.traceMaxEvents | int | `2000` | Most audit events one job or document trace loads before it is marked truncated |
| auditService.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| auditService.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| auditService.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| auditService.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| auditService.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| auditService.database.capacityRetryAfterSeconds | int | `2` | Retry-After sent on the 503 that pool exhaustion produces. No admission gate sits in front of this pool, so exhaustion is the overload path. Also sent with the 503 for a database connection lost to a failover |
| auditService.database.maxOverflow | int | `10` | Extra connections allowed beyond poolSize |
| auditService.database.poolSize | int | `5` | Persistent DB connections held by the pool. SQLAlchemy's own default, named explicitly so the connection budget sums a visible number |
| auditService.database.poolTimeout | int | `5` | Seconds a request waits for a connection before failing |
| auditService.dbService.maxConnections | int | `20` | Connections the audit-service's db-service client may hold, for support-bundle trace building |
| auditService.export.lagAlertMinutes | int | `120` | Oldest-incomplete-window age past which the scan logs a lag alert |
| auditService.export.runningLeaseMinutes | int | `60` | How long a running export run belongs to the delivery that started it; a second delivery inside it is acknowledged without exporting, and past it the run is taken over |
| auditService.export.scanLookbackHours | int | `26` | Bounded catch-up horizon the export scan considers for missing windows |
| auditService.export.watermarkMinutes | int | `15` | Ingest-lag settle time before an export window is declared complete. Also the latest a support bundle's range may end, so the API reads it too |
| auditService.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| auditService.image.name | string | `"audit-service"` |  |
| auditService.image.tag | string | `""` | Overwrites global value if set |
| auditService.partitionPrecreateMonths | int | `3` | Months of partitions `/audit/maintain` keeps ahead of ingest on each daily run |
| auditService.replicaCount | int | `1` |  |
| auditService.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| auditService.service.port | int | `8080` |  |
| auditService.service.type | string | `"ClusterIP"` |  |
| auditService.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| auditService.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| auditService.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| auditService.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| auditService.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| auditService.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| auth.accessCodeExpireMinutes | int | `10080` |  |
| auth.accessKey | string | `""` | Generate with `openssl rand -hex 22` |
| auth.accessTokenExpireMinutes | int | `10080` |  |
| auth.existingSecret | string | `""` | Use a pre-existing secret (must provide keys `SECRET_KEY` and `ACCESS_KEY`) instead of generating one. When set, `secretKey`/`accessKey` are ignored. |
| auth.lockoutMaxAttempts | int | `10` |  |
| auth.maintenance.pruneBatchSize | int | `5000` | Expired session, sign-in flow, login code and replay rows deleted per batch by the daily auth maintenance job. API only |
| auth.maintenance.pruneMaxBatches | int | `100` | Batches the daily auth maintenance job deletes per table in one run. API only |
| auth.secretKey | string | `""` | Generate with `openssl rand -hex 22` |
| auth.sso.certExpiryWarningDays | int | `30` | How far ahead IdP and SP certificate expiry is warned about, in days. API only |
| auth.sso.clockSkewSeconds | int | `120` | Allowed clock difference with the IdP for token and assertion validity windows, in seconds; also how long replay records outlive a token. API only |
| auth.sso.enforcementTestWindowHours | int | `24` | Requiring SSO needs an active connection that passed a test within this many hours. API only |
| auth.sso.flowTtlSeconds | int | `600` | How long a sign-in started at the IdP may take to come back, in seconds: long enough to sign in with MFA, short enough that an abandoned one isn't a standing authorization. API only |
| auth.sso.httpTimeoutSeconds | int | `10` | Timeout on every outbound call to an IdP (discovery, JWKS, token, metadata), in seconds. API only |
| auth.sso.jwksMinRefetchSeconds | int | `60` | Least time between JWKS refetches on an unknown key ID, in seconds, so forged key IDs can't make every request a refetch. API only |
| auth.sso.loginCodeTtlSeconds | int | `60` | Life of the one-time code the frontend exchanges for a session after a validated sign-in, in seconds. It crosses one redirect and is spent immediately. API only |
| auth.sso.metadataRefreshConcurrency | int | `8` | IdP metadata refreshes the maintenance job runs at once. API only |
| auth.sso.metadataRefreshHours | int | `24` | How old a URL-sourced discovery document or SAML metadata may get before the maintenance job refreshes it, in hours. API only |
| auth.sso.reconcileBatchSize | int | `500` | Users reconciled per batch when a group mapping is added or removed. API only |
| auth.sso.signInEventRetentionDays | int | `90` | How long sign-in events are kept for the admin log, in days. API only |
| auth.sso.spCertValidityDays | int | `1825` | Life of the self-signed certificates Ragnerock generates for SAML signing and encryption and for private_key_jwt, in days. API only |
| autoMode.enabled | bool | `true` | Kill switch for auto mode, the notebook's try-until-it-matches loop. Disabled, the notebook's other authoring tools and sample runs keep working; only the autonomous loop is refused. |
| autoMode.maxCycles | int | `5` | Max tries on the sample (and max applies) per auto mode session |
| autoMode.maxIterations | int | `40` | Backstop: max agent-loop iterations (model calls) for one auto mode session |
| autoMode.maxSampleItems | int | `5` | Items each node of an auto mode try on the sample runs on, at most |
| autoMode.tokenBudget | int | `300000` | Cost-weighted token budget for one auto mode session. Charged the sample runs' real model spend, not just agent-side tokens. |
| byoai | object | `{"allowPlainHttp":false,"privateEgressAllowlist":""}` | BYOAI egress: where AI, embedding, and image-summary provider endpoints may point. |
| byoai.allowPlainHttp | bool | `false` | Accept http:// provider endpoints on public hosts too, such as an OpenAI-compatible proxy served without TLS. The provider's API key then crosses the network unencrypted. Cloud metadata endpoints and non-allowlisted private hosts are refused either way. |
| byoai.privateEgressAllowlist | string | `""` | Comma-separated hostnames, hostname suffixes (".corp.internal"), or CIDRs a provider endpoint may reach even though they resolve to private addresses, and for which http:// is accepted. Empty means public hosts only. Separate from `projectTools.privateEgressAllowlist`. |
| callbackDelivery.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| callbackDelivery.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| callbackDelivery.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| callbackDelivery.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| callbackDelivery.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| callbackDelivery.database.capacityRetryAfterSeconds | int | `2` | Retry-After sent on the 503 that pool exhaustion produces. No admission gate sits in front of this pool, so exhaustion is the overload path. Also sent with the 503 for a database connection lost to a failover |
| callbackDelivery.database.maxOverflow | int | `10` | Extra connections allowed beyond poolSize |
| callbackDelivery.database.poolSize | int | `5` | Persistent DB connections held by the pool. SQLAlchemy's own default, named explicitly so the connection budget sums a visible number |
| callbackDelivery.database.poolTimeout | int | `5` | Seconds a request waits for a connection before failing |
| callbackDelivery.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| callbackDelivery.image.name | string | `"callback-delivery"` |  |
| callbackDelivery.image.tag | string | `""` |  |
| callbackDelivery.replicaCount | int | `1` |  |
| callbackDelivery.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| callbackDelivery.service.port | int | `8080` |  |
| callbackDelivery.service.type | string | `"ClusterIP"` |  |
| callbackDelivery.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| callbackDelivery.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| callbackDelivery.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| callbackDelivery.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| callbackDelivery.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| callbackDelivery.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| changeRequests | object | `{"backfillMaxRuns":500,"generationTimeoutSeconds":300,"promptExampleDocuments":3,"promptMaxChars":8000,"promptMaxSignals":20,"renotifyCooldownHours":24,"signalMaxChars":500}` | Workflow change requests: a workflow's change-request node records the documents it fires on, and a reviewer approves a proposed change. |
| changeRequests.backfillMaxRuns | int | `500` | Most runs one change-request backfill call creates |
| changeRequests.generationTimeoutSeconds | int | `300` | Seconds after which an in-flight proposal generation is considered abandoned |
| changeRequests.promptExampleDocuments | int | `3` | Example documents the proposal-generation prompt offers the design agent |
| changeRequests.promptMaxChars | int | `8000` | Longest instructions a change-request trigger may carry, in characters, checked when the operator is saved |
| changeRequests.promptMaxSignals | int | `20` | Distinct signals listed in the proposal-generation prompt |
| changeRequests.renotifyCooldownHours | int | `24` | Hours after a rejection during which a new request for the same trigger opens without notifying anyone |
| changeRequests.signalMaxChars | int | `500` | Longest rendered signal stored per recorded document; longer values are cut and flagged as truncated |
| cloudflare.accountId | string | `""` |  |
| cloudflare.apiToken | string | `""` |  |
| cloudflare.existingSecret | string | `""` | Use a pre-existing secret (must provide keys `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`) instead of generating one. When set, `apiToken`/`accountId` are ignored. |
| config | object | `{"environmentIdentifier":"ragnerock","logLevel":"INFO"}` | General app configuration |
| connectionHealth | object | `{"byobsUnhealthyAfterFailures":5,"byobsUnhealthyMinOutageSeconds":300,"byodbUnhealthyAfterFailures":5,"byodbUnhealthyMinOutageSeconds":300}` | Connected-store health: when a customer's own database (BYODB) or blob storage (BYOBS) is marked unhealthy in Settings and its admins are told. Health is only shown: an unreachable customer store fails closed and is never deactivated or replaced. |
| connectionHealth.byobsUnhealthyAfterFailures | int | `5` | BYOBS: failed connections in a row (health checks and blob calls) before the storage is marked unhealthy. |
| connectionHealth.byobsUnhealthyMinOutageSeconds | int | `300` | BYOBS: how long the failure streak must have lasted, from its first failure, in seconds. |
| connectionHealth.byodbUnhealthyAfterFailures | int | `5` | BYODB: failed connections in a row (health checks and db-service calls) before the database is marked unhealthy. |
| connectionHealth.byodbUnhealthyMinOutageSeconds | int | `300` | BYODB: how long the failure streak must have lasted, from its first failure, in seconds. |
| credits | object | `{"overdraftLimitCredits":100}` | Credit balance limits. |
| credits.overdraftLimitCredits | int | `100` | How far below zero, in credits, an account's balance may go while an automatic reload is in flight before work is refused |
| dataIngestor.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| dataIngestor.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| dataIngestor.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| dataIngestor.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| dataIngestor.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| dataIngestor.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| dataIngestor.image.name | string | `"data-ingestor"` |  |
| dataIngestor.image.tag | string | `""` |  |
| dataIngestor.networkPolicy.allowedPrivateCidrs | list | `[]` | Private CIDRs the data-ingestor may still reach, such as a database on a private address. Pair each with an entry in `ingest.privateEgressAllowlist`, which the service checks before connecting |
| dataIngestor.networkPolicy.enabled | bool | `false` | Create an egress NetworkPolicy for the data-ingestor pods. Off by default because in-cluster dependencies outside this release (an object store, a telemetry collector) need `extraEgress` entries first |
| dataIngestor.networkPolicy.extraEgress | list | `[]` | Extra egress rules appended as written (a list of NetworkPolicyEgressRule), for example the namespace of an in-cluster object store or OTel collector |
| dataIngestor.replicaCount | int | `1` |  |
| dataIngestor.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| dataIngestor.service.port | int | `8080` |  |
| dataIngestor.service.type | string | `"ClusterIP"` |  |
| dataIngestor.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| dataIngestor.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| dataIngestor.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| dataIngestor.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| dataIngestor.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| dataIngestor.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs). Ingest runs write their artifacts to the default blob storage (`/app/data`) and the worker reads them back, so mount the same shared volume you give `api` and `worker`. |
| database | object | `{"connectTimeoutSeconds":5,"existingSecret":"","host":"","maxConnections":"","maxOverflow":6,"name":"ragnerock","opsConnectionHeadroom":27,"password":"","poolSize":12,"poolTimeout":10,"port":5432,"readOnlyPoolResetIntervalSeconds":5,"reservedConnections":13,"user":"ragnerock"}` | Database configuration |
| database.connectTimeoutSeconds | int | `5` | Seconds every service waits to open a Postgres connection. Bounds how long a host resolving to an unresponsive address (a DNS flap during a failover) can stall startup or a request |
| database.existingSecret | string | `""` | Use a pre-existing secret (must provide key `DB_PASSWORD`) instead of generating one. When set, `password` is ignored. |
| database.maxConnections | string | `""` | Server-side connection ceiling, for the chart's own budget check. Empty leaves the check off, which is right when the chart is installed against a Postgres whose limit it cannot know. Set it and the chart refuses to render a fleet whose worst-case pools exceed it. |
| database.opsConnectionHeadroom | int | `27` | Slots held back for operators: psql, migrations, backups and any per-tenant BYODB engines, which have no pool row of their own |
| database.poolSize | int | `12` | Connections one API pod keeps open. The default is the figure the §4.1 connection budget is computed from; `api.maxConcurrentRequests` is sized against it and the chart refuses to render a gate that exceeds it |
| database.readOnlyPoolResetIntervalSeconds | float | `5` | Minimum seconds between two connection pool resets when Postgres refuses writes as read-only, so a host still pointing at a standby does not open a new connection per request |
| database.reservedConnections | int | `13` | Slots Postgres reserves for superusers and reserved roles, subtracted from the budget above |
| db.timeout.connect | float | `10` |  |
| db.timeout.pool | float | `10` |  |
| db.timeout.queryRead | float | `120` |  |
| db.timeout.read | float | `60` |  |
| db.timeout.write | float | `10` |  |
| dbService.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| dbService.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| dbService.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| dbService.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| dbService.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| dbService.batchLimit | int | `10000` |  |
| dbService.bigqueryJobTimeoutSeconds | int | `600` | Ceiling for every query job on a BigQuery BYODB connection (seconds); BigQuery's own default is six hours |
| dbService.bigqueryMaxBytesBilled | int | `107374182400` | Most bytes one query job on a BigQuery BYODB connection may bill; a job that would scan more fails before it runs. BigQuery's own default is no limit |
| dbService.capacityRetryAfterSeconds | int | `2` | Retry-After sent with a shed, POOL_EXHAUSTED, or CONNECTION_FAILED 503 |
| dbService.capacityWaitSeconds | float | `2` | Seconds a request waits for a capacity slot before being shed |
| dbService.dataOrphanSweepMaxBatchesPerAccount | int | `20` | Most delete batches one daily orphan-cleanup pass runs for an account; a larger backlog clears over several passes |
| dbService.databricksExtraHostSuffixes | list | `[]` | Databricks workspace host suffixes to accept besides Databricks' own, for private deployments. Each starts with "." (e.g. ".databricks.corp.example") |
| dbService.databricksInsertPageSize | int | `200` | Rows per multi-row INSERT when SQLAlchemy pages an executemany batch on Databricks |
| dbService.databricksRetryWindowSeconds | int | `50` | Total time the Databricks connector spends retrying one request (seconds); kept under the worker's 60 s write budget |
| dbService.databricksSocketTimeoutSeconds | int | `45` | How long the Databricks connector waits on one HTTP call, including the OAuth token request (seconds); kept under the worker's 60 s write budget |
| dbService.databricksStatementTimeoutSeconds | int | `600` | Ceiling for every statement on a Databricks BYODB connection (seconds); Databricks' own default is 48 hours |
| dbService.defaultDBMaxOverflow | int | `20` | Overflow above the pool size for a customer database that does not specify one |
| dbService.defaultDBPoolSize | int | `20` | Connection pool size for a customer database that does not specify one |
| dbService.defaultDBStartupRetryInitialSeconds | float | `1` | Seconds before the first retry when the default data DB is unreachable or read-only at startup. The pod stays up and unready while it retries |
| dbService.defaultDBStartupRetryMaxSeconds | float | `30` | Cap on the doubling delay between those startup retries (seconds) |
| dbService.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| dbService.image.name | string | `"db-service"` |  |
| dbService.image.tag | string | `""` | Overwrites global value if set |
| dbService.keywordSearchRegexTimeoutSeconds | int | `30` | Statement timeout (seconds) for a regex-mode keyword search on PostgreSQL; a regex cannot use the full-text index, so keep this well under the caller's read timeout |
| dbService.maxConcurrentExternalRequests | string | `""` | Concurrent BYODB requests one pod admits. A separate class because a customer query runs for seconds to minutes while internal traffic is milliseconds; empty derives it from the conservative BYODB pool |
| dbService.maxConcurrentRequests | string | `""` | Concurrent requests against the DEFAULT data DB one pod admits. Empty derives it from the default pool's capacity, since every admitted request can hold at most one of its connections |
| dbService.podDisruptionBudget | object | `{"enabled":true,"maxUnavailable":1,"minAvailable":null}` | Pod disruption budget, on by default because every other service calls db-service synchronously. Set exactly one of `minAvailable`/`maxUnavailable`; the other must be null. Both accept an integer or a percentage string (e.g. `"50%"`). The default `maxUnavailable: 1` never blocks a node drain, so it only keeps db-service up through one when `replicaCount` is 2 or more. |
| dbService.poolTimeout | int | `5` | Seconds a request waits for a DB connection before the app returns 503 POOL_EXHAUSTED. At least capacityWaitSeconds, so the gate sheds first |
| dbService.queryDefaultTimeoutSeconds | int | `120` | Statement timeout (seconds) for a document query whose request carries none |
| dbService.queryProvenanceEnabled | bool | `true` | Whether a document query may ask where its result's columns and rows came from (the Query Explorer's cell sources); false answers every such request "disabled" and runs the query as written |
| dbService.queryProvenanceMaxRows | int | `10000` | How many rows of a document query's result carry provenance anchors |
| dbService.querySlowLogThresholdMs | int | `5000` | A document query slower than this (ms) is logged with its shape and timings, never the SQL; 0 disables |
| dbService.queryWorkMem | string | `"64MB"` | Postgres work_mem for a document query's transaction (a number with a kB/MB/GB unit); the annotation pivot spills to disk at the cluster default |
| dbService.rateLimitMaxTokens | int | `100` | Per-customer-DB rate limit: token bucket capacity (the default data DB is exempt) |
| dbService.rateLimitRefillRate | float | `20` | Per-customer-DB rate limit: token refill rate (tokens per second) |
| dbService.replicaCount | int | `1` |  |
| dbService.requestThreadpoolSize | int | `80` | Threads serving blocking driver work off the event loop |
| dbService.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| dbService.searchTsvBackfillBatchSize | int | `2000` | Chunks per UPDATE of the search-tsv backfill on Postgres data databases, which fills documentchunk.search_tsv through its trigger. |
| dbService.service.port | int | `8080` |  |
| dbService.service.type | string | `"ClusterIP"` |  |
| dbService.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| dbService.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| dbService.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| dbService.snowflakeInsertPageSize | int | `1000` | Rows per multi-row INSERT when SQLAlchemy pages an executemany batch on Snowflake |
| dbService.snowflakeLockTimeoutSeconds | int | `30` | How long a Snowflake statement waits for a table lock (seconds); kept under the worker's 60 s write budget |
| dbService.snowflakeStatementTimeoutSeconds | int | `600` | Ceiling for every statement on a Snowflake BYODB connection (seconds); Snowflake's own default is two days |
| dbService.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| dbService.updatedAtBackfillBatchSize | int | `5000` | Rows per UPDATE when the updated-at backfill fills NULL updated_at on Postgres |
| dbService.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| dbService.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| decorators | object | `{"checkMaxAttempts":5,"checkTimeoutSeconds":30,"enabled":true,"judgeMaxRuns":5,"maxLeafCalls":30,"maxPerNode":4,"renderMaxChars":20000}` | Node decorators (JUDGE/CHECK/CRITIC/TOKEN_BUDGET): the global kill switch and the bounds that keep a decorated node's per-item cost bounded. |
| decorators.checkMaxAttempts | int | `5` | Upper bound on a check/critic's retry attempts |
| decorators.checkTimeoutSeconds | int | `30` | python-service timeout for a check's code, in seconds |
| decorators.enabled | bool | `true` | Serve node decorators. Set to false to reject decorator writes and fail decorated items rather than silently running the bare operator. |
| decorators.judgeMaxRuns | int | `5` | Upper bound on a judge's runs |
| decorators.maxLeafCalls | int | `30` | Ceiling on base-operator calls one decorated invocation may make |
| decorators.maxPerNode | int | `4` | Decorator specs allowed on a single node |
| decorators.renderMaxChars | int | `20000` | Ceiling on a rendered judge candidate / critic output, in characters |
| encryption.existingSecret | string | `""` | Use a pre-existing secret (must provide key `ENCRYPTION_KEK`) instead of generating one. When set, `kek` is ignored. |
| encryption.kek | string | `""` | Key Encryption Key (KEK) ring, generate a key with python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'. A single key is fine; during a rotation this is a comma-separated `<id>:<key>` list, primary first. Pass it with `--set-string` and escaped commas, or in a values file, since `--set` splits on commas. Changing it does not restart pods; `kubectl rollout restart` every deployment that mounts it. See docs/operations/master-key-rotation.md |
| endpoints.HMACMasterKey | string | `""` |  |
| endpoints.allowPrivateCallbacks | bool | `true` |  |
| endpoints.compatMaxBodyBytes | int | `10485760` | Request body ceiling for the OpenAI/Anthropic/Gemini-compatible endpoints, in bytes |
| endpoints.compatTimeoutSeconds | int | `300` | Wall-clock ceiling for one compatibility-endpoint call, in seconds |
| endpoints.ephemeralTTLHours | int | `24` |  |
| endpoints.executionPruneBatchSize | int | `5000` | Execution records deleted per prune statement |
| endpoints.executionPruneMaxBatches | int | `100` | Prune statements issued in one pass before the job yields |
| endpoints.executionRetentionDays | int | `90` | Days an endpoint execution record is kept before it is pruned |
| endpoints.existingSecret | string | `""` | Use a pre-existing secret (must provide key `ENDPOINTS_HMAC_MASTER_KEY`) instead of generating one. When set, `HMACMasterKey` is ignored. |
| endpoints.maxFileSizeMB | int | `50` |  |
| endpoints.mcp.allowPrivateUrlInputs | bool | `false` | Let a URL input resolve to a private address or use plain http. Not the callback switch: a URL input hands the fetched bytes back through the workflow's output |
| endpoints.mcp.allowUrlInputs | bool | `true` | Offer and accept URL file inputs. Advertised in the published tool contract only when on |
| endpoints.mcp.defaultWaitSeconds | int | `55` | Wait budget, in seconds, for a call that omits `wait_seconds`. Under the TypeScript MCP SDK's absolute 60 s request timeout |
| endpoints.mcp.enabled | bool | `true` | Serve the MCP front on workflow endpoints. When false the route answers 404 |
| endpoints.mcp.keepaliveSeconds | int | `15` | Idle seconds between keepalives on a waiting stream. Under Cloudflare's 100 s ceiling on a silent origin |
| endpoints.mcp.maxBodyBytes | int | `16777216` | JSON-RPC request-body ceiling, in bytes. Bounds base64 file inputs |
| endpoints.mcp.maxWaitSeconds | int | `240` | Ceiling, in seconds, on a call's `wait_seconds`, measured from request arrival |
| endpoints.mcp.maxWaiters | int | `8` | Concurrent waiting calls one API instance will hold before answering `processing` immediately. With `platformMcp.maxStreams` and `orchestrator.maxWaiters` it must sum to at most half of `api.maxConcurrentStreams` (the API refuses to start otherwise): every logged-in browser tab holds two stream slots |
| endpoints.mcp.pollSeconds | int | `2` | How often, in seconds, a waiting call re-reads the execution row |
| endpoints.mcp.resultMaxBytes | int | `98304` | Serialized-envelope size, in bytes, above which a result is reduced to its document-scoped fields |
| endpoints.mcp.staleHintSeconds | int | `3600` | Elapsed seconds past which the tool contract tells an agent to stop polling a run and report it stuck |
| endpoints.mcp.urlConnectTimeoutSeconds | int | `5` | Connect timeout, in seconds, for one URL file input; short so an unreachable host fails fast instead of eating the fetch budget |
| endpoints.mcp.urlFetchBudgetSeconds | int | `30` | Wall-clock budget, in seconds, shared by every URL input of one call |
| endpoints.metricsMaxEndpointsPerScrape | int | `500` | Most endpoints one endpoint-metrics scrape covers; past it the response is marked truncated |
| endpoints.oauth.accessTokenTtlSeconds | int | `3600` | Lifetime of an access token, in seconds. API only |
| endpoints.oauth.authorizationCodeTtlSeconds | int | `120` | Lifetime of an authorization code, in seconds. A code crosses one redirect and is spent immediately. API only |
| endpoints.oauth.cimdCacheSeconds | int | `3600` | How long a fetched client ID metadata document is cached, in seconds. API only |
| endpoints.oauth.cimdMaxBytes | int | `65536` | Byte cap on a client ID metadata document. This is the one outbound fetch the authorization server makes to a URL a stranger chose. API only |
| endpoints.oauth.cimdTimeoutSeconds | int | `10` | Timeout on fetching a client ID metadata document, in seconds. API only |
| endpoints.oauth.dcrMaxPerDayGlobal | int | `5000` | Dynamic client registrations the whole deployment accepts per day, whoever sends them: the bound that holds even where the edge passes `X-Forwarded-For` through. Legitimate use is a few a day. API only |
| endpoints.oauth.dcrMaxPerIpPerDay | int | `20` | Dynamic client registrations one address may create per day. The MCP hosts register from shared egress addresses, so this is sized to survive a whole office behind one NAT. Keys on the client address the API sees, which is the left-most `X-Forwarded-For` entry: whatever fronts the API must set that header from the connection rather than pass a caller's own through, or a caller gets a fresh bucket per spoofed value. API only |
| endpoints.oauth.dcrUnusedClientTtlDays | int | `30` | How long a registration nobody ever consented to is kept before the daily prune queue-service fires deletes it, in days. API only |
| endpoints.oauth.enabled | bool | `true` | Let a caller sign in to an endpoint MCP server instead of presenting a key. When false the well-known documents and every /api/oauth route answer 404 and existing tokens stop being accepted, so a host sees a deployment that never supported OAuth rather than one that advertises it and then refuses. Two install requirements, neither of which the chart can satisfy for you: `api.url` must be set, because it is the issuer every token is bound to; and **`/.well-known/*` on that host must reach the API**. The chart ships no ingress, so whatever fronts the API is what has to route those two paths — a client that cannot fetch them cannot start a sign-in at all, and sees a server with no OAuth rather than an error. API only |
| endpoints.oauth.refreshTokenTtlDays | int | `30` | Lifetime of a refresh token, in days. Sliding: every rotation issues a fresh expiry, so an app in regular use never expires and one idle this long does. API only |
| endpoints.oauth.registrationMaxBodyBytes | int | `16384` | Largest client registration body accepted, in bytes. API only |
| fallback | object | `{"chainBudgetSeconds":420,"loopChainBudgetSeconds":120,"maxChainCiphertextBytes":30720,"maxDepth":3,"perProviderAttempts":2}` | BYOAI fallback chains: how far a chain may reach and how long the model-service will spend working through one. |
| fallback.chainBudgetSeconds | int | `420` | Wall-clock budget for one annotation chain, in seconds |
| fallback.loopChainBudgetSeconds | int | `120` | Wall-clock budget for one agent chain, in seconds |
| fallback.maxChainCiphertextBytes | int | `30720` | Ceiling on the summed ciphertext of a chain's fallback leaves, in bytes |
| fallback.maxDepth | int | `3` | Fallback hops allowed after the primary provider |
| fallback.perProviderAttempts | int | `2` | Attempts against each provider in a chain before moving to the next |
| frontend.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| frontend.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| frontend.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| frontend.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| frontend.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| frontend.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| frontend.image.name | string | `"frontend"` |  |
| frontend.image.tag | string | `""` |  |
| frontend.replicaCount | int | `1` |  |
| frontend.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| frontend.service.port | int | `3000` |  |
| frontend.service.type | string | `"ClusterIP"` |  |
| frontend.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| frontend.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| frontend.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| frontend.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| frontend.url | string | `""` | The address people reach the app at, an absolute http(s) origin such as https://app.example.com. Becomes `FRONTEND_ORIGIN`: sign-in redirects and the page where outside AI tools ask to connect (`/oauth/authorize`) live here. Required while `platformMcp.enabled` is on |
| frontend.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| frontend.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| fullnameOverride | string | `nil` |  |
| githubApp.clientId | string | `""` | The app's OAuth client id |
| githubApp.clientSecret | string | `""` | The app's client secret. Every tenant shares it, so only the API, worker, and subtask-worker load it |
| githubApp.existingSecret | string | `""` | Use a pre-existing secret (must provide key `GITHUB_APP_CLIENT_SECRET`) instead of generating one. When set, `clientSecret` is ignored. |
| githubApp.slug | string | `""` | The app's URL name, from github.com/apps/<slug> |
| gitops.codeReviewBudgetSeconds | int | `60` | Wall-clock budget for the code security review that runs after a GitOps apply, in seconds. Agents not reached in time are reported unreviewed. |
| gitops.existingSecret | string | `""` | Use a pre-existing secret (must provide key `GITOPS_SEALING_PRIVATE_KEY`) instead of generating one. When set, `sealingPrivateKey` is ignored. |
| gitops.maxManifestBytes | int | `5242880` | Largest manifest `POST /api/gitops/apply` accepts, in bytes |
| gitops.sealingPrivateKey | string | `""` | RSA private key (PEM) that opens GitOps secrets the GitHub action sealed for transport, generate with `task gitops-sealing-key`. Leave empty to run without transport sealing; the action then fails rather than uploading plaintext. |
| global.affinity | object | `{}` | Default pod affinity rules applied to all workloads. Can be overridden per-service with `<service>.affinity`. See https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity |
| global.annotations | object | `{}` | Default annotations applied to the metadata of all workloads (Deployments/Job). Merged with per-service `<service>.annotations`, where per-service keys take precedence. |
| global.image | object | `{"pullPolicy":"IfNotPresent","registry":"us-central1-docker.pkg.dev/ragnerock-prod/ragnerock","tag":""}` | Global container image configuration |
| global.image.tag | string | `""` | Default image tag for all services. When empty, falls back to the chart's appVersion. |
| global.imagePullSecrets | list | `[]` | Secrets use to authenticate with the container registry, list of `- name: <name of the secret>` values |
| global.revisionHistoryLimit | int | `10` | Number of replicaset revisions to keep around for deployments |
| global.tolerations | list | `[]` | Default pod tolerations applied to all workloads. Can be overridden per-service with `<service>.tolerations`. See https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/ |
| iam | object | `{"permissionsCacheTTL":60}` | Identity and access management |
| iam.permissionsCacheTTL | int | `60` | Seconds a resolved IAM permission set is cached in-process |
| ingest.privateEgressAllowlist | string | `""` | Comma-separated hostnames, hostname suffixes (".corp.internal"), or CIDRs ingest sources (files linked from scraped pages, SQL source databases) may reach even though they resolve to private addresses. The data-ingestor enforces it at execution and the API prechecks SQL source hosts against it at save and preview. Empty means public addresses only; cloud metadata endpoints are always refused. |
| ingest.sqlAllowPrivateHosts | bool | `true` | Let SQL sources connect to databases on private addresses (RFC 1918, loopback, link-local, IPv6 unique local) without listing each host in `privateEgressAllowlist`. On by default because a self-hosted install usually ingests from databases on its own network. Applies to SQL sources only; cloud metadata endpoints are always refused. When `dataIngestor.networkPolicy.enabled` is also set, the NetworkPolicy lets the data-ingestor reach private ranges too. |
| ingest.sqlDatabricksExtraHostSuffixes | list | `[]` | Databricks workspace host suffixes SQL sources accept besides Databricks' own, for private deployments. Each starts with "." (e.g. ".databricks.corp.example"). Private workspace hosts must also be in `privateEgressAllowlist` unless `sqlAllowPrivateHosts` is on |
| ingest.webScrapeMaxLinkedFiles | int | `500` | The most linked files one web crawl may fetch |
| ingest.webScrapeMaxPages | int | `1000` | The most pages one web source may crawl; a source's own limit is validated and clamped to it |
| license | string | `""` | Ragnerock provided license key |
| licenseCheck.enabled | bool | `true` | Enable license enforcement. Turning this off skips both the startup check and the periodic re-check; intended for air-gapped evaluation, not for production. |
| licenseCheck.graceSeconds | int | `259200` | How long a service may keep serving without a successful validation before it stops (default: 3 days) |
| licenseCheck.intervalSeconds | int | `86400` | Seconds between checks after a successful validation (default: once a day) |
| licenseCheck.retrySeconds | int | `3600` | Seconds between checks while the license server is unreachable |
| licenseCheck.shutdownGraceSeconds | int | `30` | Seconds allowed for graceful shutdown after a lapsed license before the process is killed |
| licenseCheck.startupRetryDelaySeconds | int | `5` | Seconds between startup check attempts while the license server is unreachable |
| licenseCheck.startupRetrySeconds | int | `45` | How long the startup check retries an unreachable license server before the service exits |
| licenseCheck.timeoutSeconds | int | `10` | Per-request timeout for one validation call, in seconds |
| licenseExistingSecret | string | `""` | Use a pre-existing secret (must provide key `RAGNEROCK_LICENSE`) instead of generating one. When set, `license` is ignored. |
| licenseServerUrl | string | `"https://licenses.ragnerock.com"` | License server the deployment validates against |
| limits.aggregationMaxUpstreamRows | int | `10000` | Largest upstream row count an LLM aggregation node may drain into one request |
| limits.annotationPromptMaxPages | int | `100` | Pages of a text document an LLM task's prompt holds, from the first; a bound on prompt size. Decision golden-set runs read the same pages |
| limits.annotationWriteBatchMaxBytes | int | `16000000` | Most bytes one batch-write request to db-service carries; larger writes are paged. Kept well under Cloud Run's 32 MiB request limit |
| limits.annotationWriteBatchMaxItems | int | `1000` | Most annotations one batch-write request to db-service carries; larger writes are paged. Must stay under db-service's own batch limit (10,000) |
| limits.batches.annotation | int | `50` |  |
| limits.batches.codeRowSubtaskBudgetSeconds | int | `1500` | Seconds a Row-scope code subtask's worst case (every row at its time limit, across its request lanes) may take; must stay under the 1800s dispatch deadline |
| limits.batches.codeRowSubtaskGrainEnabled | bool | `true` | Size Row-scope code subtasks by their worst case rather than the LLM grain (code-task-performance §6.1); false is the revert path |
| limits.batches.codeRowSubtaskSizeMax | int | `1000` | Most rows one Row-scope code subtask holds; at most ITEM_OUTCOMES_MAX_PER_SUBTASK (1,000) |
| limits.batches.codeRowTargetSubtasks | int | `16` | Fewest subtasks a Row-scope code node is spread across, so a small node still runs in parallel |
| limits.batches.embedding | int | `100` |  |
| limits.batches.rowSubtaskGrainEnabled | bool | `true` | Size ROW subtasks from settings rather than from the operator's batch_size (which is rows per LLM call, not rows per subtask) |
| limits.batches.subtaskToolElapsedCeilingSeconds | int | `900` | Ceiling on the elapsed user-tool time one subtask may spend |
| limits.batches.toolTaskSubtask | int | `10` | Items per annotation subtask when the operator carries tools |
| limits.codeTask.executionLogStreamMaxChars | int | `8000` | How much of one code execution's stdout and stderr the execution log stored with its subtask keeps, in characters; the CODE_EXECUTION audit event keeps the streams whole |
| limits.codeTask.maxTimeoutSeconds | int | `30` | Largest time limit an element-scope (Row/Page/Paragraph/Sentence) code operator may declare, in seconds |
| limits.codeTask.maxTimeoutSecondsSheet | int | `300` | Largest time limit a Sheet- or Document-scope code operator may declare, in seconds |
| limits.codeTask.rowTimeoutSeconds | int | `5` | Default per-row time limit for a Row-scope code task that declares none, in seconds (code-task-performance §6.1). A Row-scope subtask is sized by its worst case, every row at its limit, so Row scope gets a shorter default than code_task_timeout_seconds |
| limits.codeTask.timeoutSeconds | int | `30` | Wall-clock ceiling for a code operator's execution, in seconds |
| limits.concurrency.maxConcurrentAnnotations | int | `10` |  |
| limits.concurrency.maxConcurrentRuns | int | `10` |  |
| limits.concurrency.maxConcurrentSampleParses | int | `2` | Concurrent workbench attachment parses one worker pod accepts. These are synchronous API-originated calls sharing the pod with queue deliveries, so the pool is small; excess requests shed as 503 |
| limits.concurrency.maxConcurrentSubtasks | int | `50` |  |
| limits.concurrency.maxConcurrentToollessAnnotations | int | `50` | Per-subtask concurrency of a function-shaped operator's tool-less calls on the unified loop (`unifiedLoop.taskKinds` lists `function_shaped`); bounded process-wide by the annotation-target and agent-call gates |
| limits.dbIdsPerRequest | int | `200` | Ids per request to a db-service '*-by-ids' endpoint, and the ceiling those endpoints enforce -- one value, because the client's chunk size and the server's limit are one decision. A URL byte budget: each id costs 41 bytes of request line, so 200 is about 8.2 KB, half the smallest limit in the path. |
| limits.dbWriteBatchMaxBytes | int | `16000000` | Most bytes one batch-write request to db-service carries for chunks, pages, images, sheets and tool-call records; larger writes are paged. Kept well under Cloud Run's 32 MiB request limit |
| limits.dbWriteBatchMaxItems | int | `1000` | Most items one batch-write request to db-service carries for chunks, pages, images, sheets and tool-call records; larger writes are paged. Must stay at or below db-service's own batch limit (BATCH_LIMIT, 10,000) |
| limits.notificationOutputMaxPerSubtask | int | `50` | Most inbox notifications one notification output may create per subtask. The rest collapse into a single summary per recipient, so a row-scoped source over a large sheet cannot flood anyone's inbox |
| limits.requiredFunctionsPerNode | int | `3` | Functions one workflow node may require its agent to call before it answers. Each can cost a forced model call per target, so the cap bounds that cost |
| limits.run.claimStaleSeconds | int | `300` | Seconds without a heartbeat before another delivery may take over a run being parsed; must be several times the interval and above the DB pool timeout |
| limits.run.heartbeatIntervalSeconds | int | `30` | Seconds between claim heartbeats while a delivery parses a run's documents |
| limits.run.watchdogSlackMinutes | int | `5` | Extra delay past the subtask claim lease (claimStaleSeconds) before the run watchdog reconciles |
| limits.subtask.claimStaleSeconds | int | `300` | Seconds without a heartbeat before an in-flight subtask may be re-claimed; must be several times the interval and above the DB pool timeout |
| limits.subtask.failureThreshold | float | `0.05` |  |
| limits.subtask.heartbeatIntervalSeconds | int | `30` | Seconds between claim heartbeats on an in-flight subtask |
| limits.subtask.maxAttempts | int | `3` |  |
| limits.subtask.staleThresholdMinutes | int | `35` | Fallback cutoff in minutes on started_at for subtasks claimed by a pre-heartbeat revision (rollout overlap only) |
| limits.usage.maxComputeSeconds | string | `"86400"` |  |
| limits.usage.maxInputTokens | string | `"1000000"` |  |
| limits.usage.maxOutputTokens | string | `"1000000"` |  |
| limits.usage.maxPages | string | `"2000"` |  |
| liveLog | object | `{"allowUnscoped":false,"buffer":{"maxAgeSeconds":900,"maxRows":100000,"tailCacheSeconds":2,"trimIntervalSeconds":10},"enabled":true,"shipper":{"backpressureLogSeconds":60,"batchMaxRecords":500,"drainTimeoutSeconds":3,"flushSeconds":1,"idlePollSchedule":[{"after_idle_seconds":0,"interval_seconds":3},{"after_idle_seconds":120,"interval_seconds":15},{"after_idle_seconds":600,"interval_seconds":30}],"maxExceptionBytes":16384,"queueMaxRecords":10000,"requestTimeoutSeconds":5},"tail":{"clientMaxRecords":100,"leaseSeconds":60,"snapshotLines":500,"streamHeartbeatSeconds":20,"streamPageSize":500,"streamPollSeconds":1}}` | Live log tail (docs/design-docs/live-logs.md). Services ship their log records to audit-service, which buffers them for the Live Logs admin view. |
| liveLog.allowUnscoped | bool | `false` | Allow admins to tail every account's log lines, not just their own. Correct for a single-tenant install; must stay false anywhere several tenants share the deployment, where it would expose one tenant's logs to another. |
| liveLog.buffer.maxAgeSeconds | int | `900` | Age cap on the buffer table, applied alongside the row cap. Dominates when the system is quiet. |
| liveLog.buffer.maxRows | int | `100000` | Row cap on the buffer table. Sized to cover a client's reconnect gap, not to hold history; dominates under load. |
| liveLog.buffer.tailCacheSeconds | float | `2` | Seconds audit-service caches the answer to "is a tail open?" before re-reading the lease table. Every ingest batch asks, so this bounds that read rate. |
| liveLog.buffer.trimIntervalSeconds | float | `10` | Minimum gap between trims in one writer process. The bounds hold approximately; trimming per write has every writer deleting from the same hot range under its insert locks. |
| liveLog.enabled | bool | `true` | Serve the live log tail. On by default: a self-hosted install is the case this feature is for. Shipping is demand-gated on top of this, so services send nothing until an operator opens the tail. Turn it off in a shared environment, where the tail is our operational surface and not the tenant's. |
| liveLog.shipper | object | `{"backpressureLogSeconds":60,"batchMaxRecords":500,"drainTimeoutSeconds":3,"flushSeconds":1,"idlePollSchedule":[{"after_idle_seconds":0,"interval_seconds":3},{"after_idle_seconds":120,"interval_seconds":15},{"after_idle_seconds":600,"interval_seconds":30}],"maxExceptionBytes":16384,"queueMaxRecords":10000,"requestTimeoutSeconds":5}` | Pacing and bounds for the in-process shipper every service runs. It drops rather than blocks, so these govern how much it may hold and how long it may wait. |
| liveLog.shipper.backpressureLogSeconds | float | `60` | Minimum gap between a shipper's reports of records it lost, so the loss can be alerted on rather than only counted in-process |
| liveLog.shipper.batchMaxRecords | int | `500` | Records the shipper sends to audit-service in one batch |
| liveLog.shipper.drainTimeoutSeconds | float | `3` | Shutdown drain budget for the shipper, in seconds |
| liveLog.shipper.flushSeconds | float | `1` | Seconds a record waits in the queue before a batch is sent |
| liveLog.shipper.idlePollSchedule | list | `[{"after_idle_seconds":0,"interval_seconds":3},{"after_idle_seconds":120,"interval_seconds":15},{"after_idle_seconds":600,"interval_seconds":30}]` | Decaying idle heartbeat: how often the shipper polls for tail demand, stepping to the last tier whose idle threshold has been reached. Tiers must be in ascending threshold order. |
| liveLog.shipper.maxExceptionBytes | int | `16384` | Tracebacks longer than this are truncated, and flagged on the record |
| liveLog.shipper.queueMaxRecords | int | `10000` | Count-only bound on each service's shipper queue; oldest records are evicted first, which is what a tail wants |
| liveLog.shipper.requestTimeoutSeconds | float | `5` | Timeout on the shipper's call to audit-service. Kept short: a shipper that blocks is worse than one that drops. |
| liveLog.tail | object | `{"clientMaxRecords":100,"leaseSeconds":60,"snapshotLines":500,"streamHeartbeatSeconds":20,"streamPageSize":500,"streamPollSeconds":1}` | The API's tail read path: lease renewal, opening snapshot, poll pacing, and the tighter caps on the untrusted browser relay. |
| liveLog.tail.clientMaxRecords | int | `100` | Maximum records accepted per browser-forwarded log batch. Browser input is untrusted, so this is capped tighter than anything on the service side. |
| liveLog.tail.leaseSeconds | int | `60` | Seconds a poll cycle of an open tail extends the shipping lease. Services ship only while an unexpired lease exists, so this also bounds how long shipping outlives a crashed API pod. |
| liveLog.tail.snapshotLines | int | `500` | Lines sent when a tail opens. Sized for time-to-first-paint, not history. |
| liveLog.tail.streamHeartbeatSeconds | float | `20` | Idle seconds after which the tail sends an SSE keepalive comment |
| liveLog.tail.streamPageSize | int | `500` | Maximum lines a single tail poll returns |
| liveLog.tail.streamPollSeconds | float | `1` | Seconds between an open tail's polls for new lines |
| llm | object | `{"additionalManagedParserBackends":[],"azure":{"apiKey":"","endpoint":""},"existingSecret":"","gemini":{"apiKey":""},"mistral":{"apiKey":"","retry":{"exponent":2,"initialIntervalMS":1000,"maxElapsedMS":600000,"maxIntervalMS":60000}},"ownParserBackends":["mistral","azure","textract"],"pdfExtractImages":true,"pdfParserBackend":"mistral","textract":{"accessKeyId":"","existingSecret":"","maxConcurrency":4,"region":"","secretAccessKey":""}}` | LLM authentication configuration |
| llm.additionalManagedParserBackends | list | `[]` | Other PDF parsers on the credentials above that an account may choose, beside the default. Each needs its credentials set. |
| llm.existingSecret | string | `""` | Use a pre-existing secret instead of generating one. It must provide `GEMINI_API_KEY`, `MISTRAL_API_KEY` and `AZURE_DOC_INTEL_KEY` (empty where unused); parser-service reads the parser keys from it. When set, the `apiKey` values above are ignored. |
| llm.mistral.retry | object | `{"exponent":2,"initialIntervalMS":1000,"maxElapsedMS":600000,"maxIntervalMS":60000}` | Retry policy for the Mistral OCR call. The SDK does not retry unless it is handed a config, so without these a single 429 or 5xx from the OCR endpoint fails the whole document job. Intervals are in milliseconds, the unit the SDK's backoff strategy takes. |
| llm.mistral.retry.exponent | float | `2` | Growth factor applied to the backoff after each attempt |
| llm.mistral.retry.initialIntervalMS | int | `1000` | First backoff interval before the OCR call is retried |
| llm.mistral.retry.maxElapsedMS | int | `600000` | Total retry budget for one OCR call (10 minutes) |
| llm.mistral.retry.maxIntervalMS | int | `60000` | Ceiling on the backoff interval. A `Retry-After` header on the response wins over the computed backoff. |
| llm.ownParserBackends | list | `["mistral","azure","textract"]` | PDF parsers an account may connect with its own credentials. Empty turns that off. |
| llm.pdfExtractImages | bool | `true` | Extract embedded images from PDFs during parsing (for multimodal summarization) |
| llm.pdfParserBackend | string | `"mistral"` | The default PDF parser, on the credentials above, for accounts that have chosen none: `mistral`, `azure`, or `textract`. Empty means no default: every account must choose a parser in Settings. |
| llm.textract.accessKeyId | string | `""` | AWS access key ID. Required when Textract is a managed parser. |
| llm.textract.existingSecret | string | `""` | Use a pre-existing secret (must provide key `AWS_SECRET_ACCESS_KEY`) instead of generating one. When set, `secretAccessKey` is ignored. |
| llm.textract.maxConcurrency | int | `4` | Maximum concurrent Textract page requests per document parse, in parser-service |
| llm.textract.region | string | `""` | AWS region the Textract API is called in. Required when Textract is a managed parser. |
| llm.textract.secretAccessKey | string | `""` | AWS secret access key. Required when Textract is a managed parser. |
| loop.annotationToolMaxIterations | int | `25` | Tool-call iterations an annotation operator's agent may take before it is cut off |
| loop.cachedTokenWeight | float | `0.1` | Weight of a cache-read input token in the cost-weighted budget unit |
| loop.callRetryBudgetSeconds | int | `120` | Seconds one interactive model call keeps retrying a shed or transient failure before the turn reports the model service busy |
| loop.contextEvictionHighWaterTokens | int | `140000` | In-turn context-eviction trigger (previous call's input tokens). Empty disables eviction |
| loop.contextEvictionLowWaterTokens | int | `90000` | Context-eviction pass target, in tokens |
| loop.contextEvictionMinChars | int | `2000` | Smallest tool-result content (chars) worth stubbing during eviction |
| loop.drainToolCalls | bool | `false` | Rollout flag for parallel tool-call draining: when true the Runner executes the whole tool-call batch before re-invoking |
| loop.maxIterations | int | `10` |  |
| loop.reasoningEnabled | bool | `true` | Ops kill switch for reasoning/thinking: when false the API never sets a reasoning effort |
| loop.subagentBudgetFraction | float | `0.5` | A sub-runner's spend ceiling as a share of the parent turn's remaining budget at spawn |
| loop.taskTurnTokenBudget | int | `1000000` | One annotation target's token budget on the unified loop, in the same cost-weighted unit as turnTokenBudget. Sized to bind only on a runaway; reaching it forces a final answer. Empty disables it |
| loop.tokenBudgetSoftFraction | float | `0.8` | Soft advisory threshold: at this fraction of the turn budget the Runner injects one non-forcing wrap-up message |
| loop.toolResultImages | bool | `true` | Send the images a notebook's MCP and REST tool calls return to the model too (re-encoded PNG, capped). People see them in the notebook either way; off keeps them from the model |
| loop.turnTokenBudget | int | `150000` | Turn token budget in cost-weighted units (output + uncached input + cachedTokenWeight x cached input). Empty disables budget termination, leaving the iteration cap as the only backstop |
| loops | object | `{"executionEnabled":true,"heartbeatIntervalSeconds":30,"registryEnabled":true,"registryWriteTimeoutSeconds":5}` | The loop registry: one row per live model loop, which is what the activity view reads to say how many agents are running and what they are doing; and the deployment-wide switch that lets loops run at all. |
| loops.executionEnabled | bool | `true` | Allow loops to run at all in this deployment: the platform operator's kill switch. Set to false to stop every loop at its next check and refuse new turns; every pause check ORs this with the tenant's own pauses, whose per-tenant switch is an ACCOUNT row in the pause list, set from the product, not a value here. |
| loops.heartbeatIntervalSeconds | int | `30` | How often a running loop refreshes its row. The reaper fails a row after three of these, so this is also how fast a crashed loop is told from a slow one. |
| loops.registryEnabled | bool | `true` | Write a registry row for every live loop. Set to false to write no rows; every loop still carries its id into audit rows, memory provenance and annotation metadata, so only the live view is lost. |
| loops.registryWriteTimeoutSeconds | int | `5` | Ceiling on one registry write; past it the write is dropped with a warning and the reaper closes the row |
| mcpUploads | object | `{"maxBytes":33554432,"pendingMax":20,"platformInlineMaxBytes":1048576,"platformTextMaxBytes":1048576,"platformUrlFetchSeconds":60,"ttlSeconds":3600}` | Files an agent sends through MCP, on the platform MCP server and on endpoints' MCP servers: a tool issues an upload slot, and the bytes come to `/api/mcp/uploads/` separately. |
| mcpUploads.maxBytes | int | `33554432` | The most one file may be, in bytes. The effective limit is the lower of this and the account's upload limit (and an endpoint's own). At least 1 |
| mcpUploads.pendingMax | int | `20` | The most slots one caller may hold, issued and not yet used. At least 1 |
| mcpUploads.platformInlineMaxBytes | int | `1048576` | The most a call's files may carry inline (base64 in the call itself) through the platform server's files extension, in bytes. Its base64 must fit `platformMcp.maxBodyBytes`. Zero or more |
| mcpUploads.platformTextMaxBytes | int | `1048576` | The most text the platform server's upload_document takes in the call, in bytes: content the agent wrote itself. Keep it under `platformMcp.maxBodyBytes`. At least 1 |
| mcpUploads.platformUrlFetchSeconds | int | `60` | The whole budget, in seconds, for fetching one URL source of the platform server's upload_document. Its connect timeout and private-address rule follow `endpoints.mcp`'s URL input settings. More than 0 |
| mcpUploads.ttlSeconds | int | `3600` | How long an upload slot and its token hold. At least 1200, because Claude needs an upload URL to stay valid for 20 minutes |
| memory | object | `{"contextMaxChars":6000,"contextMaxRecords":15,"hookInputMaxChars":48000,"hookTurnTokenBudget":400000,"hooksEnabled":true,"retrievalMaxIterations":5,"retrievalSearchBudget":3,"retrievalTimeoutSeconds":60,"schemaHardCap":100,"searchBudgetAnnotation":8,"tableFactsHeadTokens":800,"tableFactsMaxOutputTokens":16384,"tableFactsMaxPerPage":400,"tableFactsPageFraction":0.3,"tableFactsSubtaskPages":8,"toolsEnabled":true,"writeBudgetAnnotation":12,"writeBudgetNotebook":8,"writerMaxIterations":16,"writerPhaseTimeoutSeconds":300}` | Agentic memory: the ops kill switch, schema-proliferation caps, and the per-run write budgets that bound a single agent's memory writes. |
| memory.contextMaxChars | int | `6000` | Characters of memory a workflow agent is shown for one item |
| memory.contextMaxRecords | int | `15` | Records a workflow agent is shown for one item |
| memory.hookInputMaxChars | int | `48000` | Characters of an item's input sent to a memory subagent |
| memory.hookTurnTokenBudget | int | `400000` | Cost-weighted token budget of one memory subagent run |
| memory.hooksEnabled | bool | `true` | Run the workflow memory subagents. Set to false to stop their spend; workflow agents then have no memory, notebooks keep theirs |
| memory.retrievalMaxIterations | int | `5` | Iteration cap of the memory retrieval subagent |
| memory.retrievalSearchBudget | int | `3` | Memory searches one retrieval may make |
| memory.retrievalTimeoutSeconds | int | `60` | Seconds one memory retrieval may take before the item runs without memory |
| memory.schemaHardCap | int | `100` | Schemas per project past which creating another is refused |
| memory.searchBudgetAnnotation | int | `8` | Memory searches allowed in a single annotation run |
| memory.tableFactsHeadTokens | int | `800` | Tokens of a document's first page that System memory's table facts reads before each page, with the document's name. |
| memory.tableFactsMaxOutputTokens | int | `16384` | Output token budget of one table facts page call (thinking included on Gemini 3). |
| memory.tableFactsMaxPerPage | int | `400` | The most facts System memory's table facts keeps from one page; the rest are dropped and counted. |
| memory.tableFactsPageFraction | float | `0.3` | The share of a document's pages a run estimate assumes hold a numeric table, for System memory's table facts. |
| memory.tableFactsSubtaskPages | int | `8` | Pages per table facts subtask: long-output calls, sized to fit one delivery and the memory write phase. |
| memory.toolsEnabled | bool | `true` | Expose the memory tools to agents. Set to false to switch memory off entirely. |
| memory.writeBudgetAnnotation | int | `12` | Memory writes allowed in a single annotation run |
| memory.writeBudgetNotebook | int | `8` | Memory writes allowed in a single notebook turn |
| memory.writerMaxIterations | int | `16` | Iteration cap of the memory writer subagent |
| memory.writerPhaseTimeoutSeconds | int | `300` | Seconds one subtask's memory writer phase may take; writes still running are dropped and counted |
| memoryWiki | object | `{"enabled":true}` | The memory wiki (memory-wiki.md): a project's versioned markdown memory, seeded into harness sessions. |
| memoryWiki.enabled | bool | `true` | Turn on the memory wiki: the Wiki tab, seeding harness sessions with it, and saving their notes to it. False keeps what it holds. |
| messageBoard.enabled | bool | `true` | Expose the message board's tools to agents in projects that switch it on. |
| messageBoard.inboxMaxAgeDays | int | `30` | Days after which a message is no longer listed for anyone |
| messageBoard.inboxMaxEntries | int | `10` | Entries in one inbox listing; also the read/archive budget per invocation |
| messageBoard.maxBodyChars | int | `1000` | Characters allowed in a message body; longer posts are rejected |
| messageBoard.maxHandles | int | `20` | Agent handles named before collapsing into "(and N more)" |
| messageBoard.writeBudget | int | `4` | message_write calls allowed in a single agent invocation |
| migrations.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| migrations.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| migrations.image.name | string | `"migrations"` |  |
| migrations.image.tag | string | `""` |  |
| migrations.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| migrations.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| migrations.serviceAccount.create | bool | `false` | Create a service account for the migrations job's pods |
| migrations.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| migrations.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| model.annotateWaitSeconds | int | `120` | Seconds a client-side /annotate call waits for one of those slots before failing in-band. The failure is classified retryable, so reaching it costs a redelivery rather than a failed row |
| model.annotatorNoChainMaxAttempts | int | `8` | Annotator attempts when no fallback chain is configured |
| model.annotatorRetryBudgetSeconds | int | `420` | Wall-clock budget for annotator retries, in seconds |
| model.anthropicMaxOutputTokens | int | `8192` | Anthropic response-length ceiling (tokens); with thinking, max_tokens = thinking budget + this |
| model.anthropicThinkingBudgetHigh | int | `16384` | Anthropic thinking token budget for the HIGH effort tier |
| model.anthropicThinkingBudgetLow | int | `4096` | Anthropic thinking token budget for the LOW effort tier |
| model.anthropicThinkingBudgetMedium | int | `8192` | Anthropic thinking token budget for the MEDIUM effort tier |
| model.azureOpenaiUseResponsesApi | bool | `false` | Route Azure OpenAI agent calls through the Responses API (enables reasoning effort on Azure) |
| model.embeddingDocumentTestBatchSize | int | `32` | Inputs sent to the embedding provider per request when testing embedding settings against a document |
| model.embeddingDocumentTestBatchTimeoutSeconds | int | `60` | Longest one provider request of an embedding document test may take, in seconds. A slower request becomes a finding instead of holding the run until the overall limit |
| model.embeddingDocumentTestHeartbeatSeconds | int | `10` | Seconds between progress events while an embedding document test waits on a provider request, so a slow request does not look like a dead connection |
| model.embeddingDocumentTestMaxConcurrentPerAccount | int | `2` | Embedding document tests one account may have running at once on one model-service instance |
| model.embeddingDocumentTestMaxDetails | int | `100` | Most findings an embedding document test lists per check |
| model.embeddingDocumentTestMaxFailures | int | `20` | Failed inputs after which an embedding document test stops trying more |
| model.embeddingDocumentTestMaxSeconds | int | `240` | Longest an embedding document test may run before the model-service ends it, in seconds. Kept under the API's read timeout between events plus its heartbeats so the model-service ends the run before the API gives up on it |
| model.embeddingDocumentTestMessageMaxChars | int | `1000` | Characters of a provider error message kept in an embedding document test finding |
| model.embeddingDocumentTestRequestMaxItems | int | `5000` | Most inputs one embedding document test request may carry; a request with more is refused before anything is embedded |
| model.embeddingDocumentTestRequestMaxTextBytes | int | `25165824` | Most text one embedding document test request may carry, in UTF-8 bytes. Kept under Cloud Run's 32 MiB request limit |
| model.embeddingMaxConcurrentBatches | int | `8` | Provider requests one embedding call runs at once |
| model.embeddingMaxWindowsPerInput | int | `64` | Most windows one over-limit embedding input is split into; text past the last window is not embedded |
| model.geminiMaxOutputTokens | int | `32768` | Output-token ceiling for the default Gemini provider |
| model.geminiModelName | string | `"gemini-3.8-flash"` |  |
| model.geminiThinkingBudgetHigh | int | `24576` | Gemini thinking token budget for the HIGH effort tier |
| model.geminiThinkingBudgetLow | int | `1024` | Gemini thinking token budget for the LOW effort tier |
| model.geminiThinkingBudgetMedium | int | `8192` | Gemini thinking token budget for the MEDIUM effort tier |
| model.geminiThinkingLevel | string | `"LOW"` | Gemini thinking budget: `LOW`, `MEDIUM`, or `HIGH` |
| model.geminiTruncationRetries | int | `1` | Retries when a Gemini response comes back truncated |
| model.httpTimeoutSeconds | int | `180` |  |
| model.loopNoChainMaxAttempts | int | `4` | Agent attempts when no fallback chain is configured |
| model.loopWaitSeconds | int | `120` | Seconds a client-side /loop call waits for one of those slots before failing: retryable on the worker, a busy turn in a notebook |
| model.maxConcurrentAnnotateCalls | int | `50` | Concurrent POSTs to model-service /annotate from one client process |
| model.maxConcurrentAnnotationTargets | int | `50` | Annotation targets in flight at once across every subtask one worker process is serving. The per-row limiters (web tools, MCP and REST tools, the /annotate gate) are sized against this, not against maxConcurrentSubtasks x maxConcurrentAnnotations |
| model.maxConcurrentLoopCalls | int | `50` | Concurrent POSTs to model-service /loop from one client process. A call holds its slot while the provider answers, not while the loop runs a tool |
| model.maxConcurrentProviderCalls | int | `50` | Provider calls the model-service will have in flight at once |
| model.openaiUseResponsesApi | bool | `false` | Route OpenAI calls through the Responses API (enables encrypted reasoning items) |
| model.providerCallRetryAfterSeconds | int | `5` | Retry-After sent on a provider-call shed |
| model.providerCallWaitSeconds | int | `30` | How long a request waits for a provider-call slot before the gate sheds it with 503 + Retry-After |
| model.schemaCoercionMaxDepth | int | `32` | Recursion depth cap on the pass that backfills schema-declared nullable keys a model omitted, so a pathological schema cannot recurse without bound. Read by every service: the unified loop's workers coerce too. |
| model.schemaCoercionMaxFields | int | `200` | Backfilled pointers one schema-coercion pass records; the list rides the audit row and the annotation's generation metadata |
| model.structuredRunMaxAttempts | int | `8` | Attempts a tool-less structured call on the unified loop makes for an answer it can read, the first included; each is billed. Matches the annotate path's annotatorNoChainMaxAttempts |
| model.structuredRunRetryBudgetSeconds | int | `420` | Wall clock all of a tool-less structured call's attempts share |
| modelService.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| modelService.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| modelService.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| modelService.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| modelService.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| modelService.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| modelService.image.name | string | `"model-service"` |  |
| modelService.image.tag | string | `""` |  |
| modelService.replicaCount | int | `1` |  |
| modelService.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| modelService.service.port | int | `8080` |  |
| modelService.service.type | string | `"ClusterIP"` |  |
| modelService.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| modelService.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| modelService.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| modelService.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| modelService.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| modelService.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| nameOverride | string | `nil` |  |
| notebook | object | `{"auditTurnSnapshot":false,"compactionTimeoutSeconds":120,"incrementalPersistence":true,"platformToolsEnabled":true,"platformToolsMaxWaitSeconds":60,"runAgentEnabled":true,"workbenchToolsEnabled":true}` | Notebook agent rollout flags and the compaction-call timeout. |
| notebook.auditTurnSnapshot | bool | `false` | Rollout flag: capture a full history snapshot on the first iteration of every notebook turn so the audit record is exactly replayable |
| notebook.compactionTimeoutSeconds | int | `120` | Wall-clock bound (seconds) on the one-shot notebook-compaction summarization call |
| notebook.incrementalPersistence | bool | `true` | Persist a turn's cells as the turn happens (tool calls, results, sandbox code) instead of diffing the finished turn afterwards; off restores the post-hoc write byte-for-byte |
| notebook.platformToolsEnabled | bool | `true` | Give the notebook agent the platform's read tools (endpoints, agents, workflows as manifests, workflow jobs, the data catalog) beside its own |
| notebook.platformToolsMaxWaitSeconds | int | `60` | The longest a platform read tool waits in a notebook turn (a workflow job's), in seconds |
| notebook.runAgentEnabled | bool | `true` | Give the notebook agent the propose_run tool: a conversation can propose a workflow run, which the user starts in the run dialog beside the notebook after seeing its cost, under their own permissions and usage limit; a run they start reports back on the message board |
| notebook.workbenchToolsEnabled | bool | `true` | Give the notebook agent the agent-authoring tools (propose an agent as a draft beside the notebook, try it on a document), so a conversation can build an agent and try it out; it writes only drafts, which the person keeps or discards |
| orchestrator | object | `{"backend":"builtin","builtinTriggers":["endpoint","auto_run","input_check"],"dispatchTimeoutSeconds":21600,"driverTakeoverSeconds":600,"maxWaitSeconds":25,"maxWaiters":8}` | The orchestrator that paces workflow runs. |
| orchestrator.backend | string | `"builtin"` | The orchestrator backend: `builtin`, Ragnerock's own queue-driven orchestrator, or `external`, an orchestrator the install already runs, which drives runs through the execution API with an adapter package. |
| orchestrator.builtinTriggers | list | `["endpoint","auto_run","input_check"]` | Run triggers that stay on the built-in orchestrator when the backend is external: endpoint calls wait on a request deadline, and upload auto-runs and ingest-triggered runs arrive one per document, in bursts. |
| orchestrator.dispatchTimeoutSeconds | int | `21600` | Seconds an externally driven job may wait at a gate with no call from its orchestrator before it is failed. Must exceed the orchestrator's worst queue wait before a run launches. |
| orchestrator.driverTakeoverSeconds | int | `600` | Seconds an external orchestrator may go without calling before its dispatch can be claimed again. |
| orchestrator.maxWaitSeconds | int | `25` | The longest, in seconds, an execution-API call is held open waiting; under common ingress idle timeouts. |
| orchestrator.maxWaiters | int | `8` | Execution-API calls one API instance holds open waiting before answering 503 with Retry-After. Shares half of `api.maxConcurrentStreams` with `endpoints.mcp.maxWaiters` and `platformMcp.maxStreams`. |
| otel | object | `{"authHeader":"","enabled":false,"existingSecret":"","exporterEndpoint":"","exporterInsecure":false,"exporterProtocol":"http/protobuf","jobMetrics":false,"serviceNamespace":"ragnerock","servicePrefix":""}` | Otel metrics/traces/logs export |
| otel.existingSecret | string | `""` | Use a pre-existing secret (must provide key `OTEL_EXPORTER_OTLP_HEADERS`) instead of generating one. When set, `authHeader` is ignored. |
| otel.jobMetrics | bool | `false` | Per-run and per-subtask job metrics (counts, durations, queue waits, attempts, pages, tokens). Takes effect only with `otel.enabled` |
| otel.serviceNamespace | string | `"ragnerock"` | OTEL service namespace |
| otel.servicePrefix | string | `""` | Optional prefix for otel service names. E.g., setting servicePrefix to `foobar` changes api -> foobarapi |
| parserService.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| parserService.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| parserService.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| parserService.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| parserService.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| parserService.blockingThreadpoolSize | int | `64` | Threads each pod runs blocking work on: blob reads, PDF splits, figure crops and synchronous vendor SDK calls. When Textract is offered it must be at least `maxConcurrentParses` x `llm.textract.maxConcurrency`, one per page request in flight |
| parserService.clientAdmissionRetryBudgetSeconds | int | `120` | How long a worker keeps retrying to open a parse while parser-service is busy or restarting, in seconds |
| parserService.clientTimeoutMarginSeconds | int | `60` | Slack the workers add to `parseDeadlineSeconds` when waiting on a parse |
| parserService.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| parserService.image.name | string | `"parser-service"` |  |
| parserService.image.tag | string | `""` |  |
| parserService.maxConcurrentParses | int | `12` | Parses each pod runs at once; the rest are turned away with a retryable 503. Under load one worker pod has about `limits.concurrency.maxConcurrentRuns` + `limits.concurrency.maxConcurrentSampleParses` parses open (more while runs started earlier are still parsing, up to `workers.maxConcurrentRunAdvances` more), so cover that across your parser-service replicas |
| parserService.parseDeadlineSeconds | int | `1200` | How long loading and parsing one document may take, in seconds. Must exceed `llm.mistral.retry.maxElapsedMS` |
| parserService.preStopSleepSeconds | int | `10` | Seconds a pod that is being replaced keeps serving before it is sent SIGTERM, so the Service stops sending it new parses first. Parses still open at SIGTERM are stopped, and the workers redeliver their runs (a page-by-page parse resumes from the pages it saved) |
| parserService.renderDeadlineSeconds | int | `120` | How long loading a PDF and drawing one request's pages may take, in seconds |
| parserService.renderMaxLongEdgePx | int | `4096` | The largest longer side, in pixels, a page is drawn at, whatever a request asks |
| parserService.renderMaxPagesPerRequest | int | `50` | The most pages one render request may ask a pod to draw |
| parserService.renderSlots | int | `4` | Page renders each pod draws at once for page-image derived views, on admission slots apart from the parses'; the rest are turned away with a retryable 503 |
| parserService.replicaCount | int | `1` |  |
| parserService.resources | object | `{}` | Deployment resource constraints (i.e. requests/limits). Each parse in flight holds its document and pages in memory |
| parserService.service.port | int | `8080` |  |
| parserService.service.type | string | `"ClusterIP"` |  |
| parserService.serviceAccount | object | `{"annotations":{},"create":false,"name":""}` | parser-service's service account. When neither `name` nor `create` is set, parser-service runs as the worker's service account, the identity PDFs were parsed under before parsing moved out of the worker, so an IRSA, Pod Identity or workload-identity role that grants Textract keeps working. Set one here to give parser-service its own identity (then grant it Textract access, and the worker's role can drop it) |
| parserService.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| parserService.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| parserService.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| parserService.terminationGracePeriodSeconds | int | `45` | Seconds Kubernetes waits after the pod starts terminating before killing it. Covers `preStopSleepSeconds` plus the 20 seconds the audit emitter gets to flush |
| parserService.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| parserService.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs). Empty takes `worker.volumeMounts`. Read-only is enough when you set your own: parser-service never writes blobs |
| parserService.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs). parser-service reads the documents it parses from the default blob storage (`/app/data`), the shared volume `api` and `worker` mount. Empty takes `worker.volumes`; without that volume every parse fails because the document can't be found. |
| parsing | object | `{"cacheEnabled":true,"cacheGcBatchSize":200,"cacheOrphanGraceHours":24,"maxAttempts":3,"stopCheckIntervalSeconds":15}` | Document parsing: the saved-parse cache and how a parse is retried and stopped. |
| parsing.cacheEnabled | bool | `true` | Save each parse and reuse it when the same file is parsed again, so a retried or re-run document is not sent to the paid parser twice |
| parsing.cacheGcBatchSize | int | `200` | The most unused saved parses one maintenance pass deletes |
| parsing.cacheOrphanGraceHours | int | `24` | Hours an unused saved parse is kept before the maintenance pass deletes it |
| parsing.maxAttempts | int | `3` | How many times a document may be sent to the parser before its run fails instead of trying again |
| parsing.stopCheckIntervalSeconds | int | `15` | Seconds between checks, during a parse, of whether its run was stopped |
| pauses | object | `{"checkTtlSeconds":5,"notifyMaxRecipients":500}` | The pause check's cache window and notification cap. |
| pauses.checkTtlSeconds | int | `5` | How long a loop may reuse the answer to "am I paused?". A drained batch of parallel tool calls then costs one lookup; also the worst-case delay before a pause lands. |
| pauses.notifyMaxRecipients | int | `500` | Cap on how many people one pause notifies, so an account-wide pause in a large workspace cannot write a notification row per member inside the administrator's request. |
| platformMcp | object | `{"appResultMaxBytes":524288,"appsBundlePath":"/app/mcp-apps/index.html","auditArgumentMaxChars":2000,"briefingCacheSeconds":60,"codeImageMaxPx":1024,"codeMaxImages":2,"connectedAgentTouchSeconds":60,"defaultWaitSeconds":55,"enabled":true,"getWorkMaxItems":10,"graphCacheSeconds":60,"graphMaxNodes":300,"hookEventMaxBytes":8192,"hookEventsPerMinute":600,"inboxMaxItems":50,"keepaliveSeconds":15,"listMaxItems":200,"listTtlSeconds":300,"manifestRateLimitPerMinute":20,"maxBodyBytes":4194304,"maxRunsPerCall":100,"maxStreams":4,"maxWaitSeconds":240,"notebooksPerHour":20,"oauthEnabled":true,"personTokenTtlSeconds":3600,"pollSeconds":2,"queryMaxRows":1000,"quoteMinSimilarity":0.9,"rateLimitPerMinute":120,"readMaxPages":10,"reportMaxCitations":200,"requestStateTtlSeconds":600,"resultMaxBytes":98304,"sessionIdleMinutes":30,"viewMetaMaxBytes":65536,"viewQueryMaxRows":5000,"viewRateLimitPerMinute":600,"workItemDeadlineHours":24,"workItemMaxAttempts":5,"workItemMaxChars":40000}` | The platform MCP server at `/api/mcp`: a person's own agent (Claude, Codex, Antigravity) using the workspace as them, through one account-wide MCP server. |
| platformMcp.appResultMaxBytes | int | `524288` | Serialized result cap, in bytes, for tools only a view calls (page images, result pages) |
| platformMcp.appsBundlePath | string | `"/app/mcp-apps/index.html"` | Path, inside the API image, of the app HTML that views render; missing, the server offers no views |
| platformMcp.auditArgumentMaxChars | int | `2000` | The longest free-text argument the access ledger keeps whole on a tool call's audit event; longer text is cut and flagged. Ids and SQL are kept as given. At least 64 |
| platformMcp.briefingCacheSeconds | int | `60` | How long one API pod reuses a project's get_project_briefing (its tables, memory catalog and skills); access is checked on every call. 0 builds it on every call |
| platformMcp.codeImageMaxPx | int | `1024` | The longest side, in pixels, of each plot a run_code result shows the model |
| platformMcp.codeMaxImages | int | `2` | The most plots one run_code result shows the model as images; every plot stays in the notebook |
| platformMcp.connectedAgentTouchSeconds | int | `60` | How often, at most, a connected agent's last-seen time is written; the API keeps each agent's id in process for as long |
| platformMcp.defaultWaitSeconds | int | `55` | Wait budget, in seconds, for a waiting tool's call that omits `wait_seconds`. Under the TypeScript MCP SDK's absolute 60 s request timeout |
| platformMcp.enabled | bool | `true` | Serve the platform MCP server. On by default, so people can connect their own AI tools; each workspace's administrators can still turn it off. Needs `api.url` and `frontend.url`, each an absolute http(s) origin, or the chart refuses to render. When false the route answers 404 |
| platformMcp.getWorkMaxItems | int | `10` | The most items of a manual task one get_work serves the outside AI tool working them, each with its input. Fewer go out when their inputs would pass half the result size limit; the rest wait for its next call. At least 1 |
| platformMcp.graphCacheSeconds | int | `60` | How long one API pod reuses a project's whole memory graph for a memory graph view's own reads (its first load, expands and refocuses); access is checked on every read and show_memory_graph always reads afresh. 0 assembles the graph on every read |
| platformMcp.graphMaxNodes | int | `300` | The most entities a memory graph view or show_memory_graph holds, for every bound |
| platformMcp.hookEventMaxBytes | int | `8192` | What one tool call an AI tool's host reports through its hooks stores, in bytes: its session, the tool's name and digests. The tool's input and output are digested as they arrive and never stored; this caps the host's own strings, which are cut to fit and flagged. At least 1024 |
| platformMcp.hookEventsPerMinute | int | `600` | Tool calls one hook key may report to /api/mcp/hooks/events, and Stop checks it may ask /api/mcp/hooks/stop, per minute each. An AI tool's host reports every tool call its agent makes; past this the route answers 429, which the host ignores. At least 1 |
| platformMcp.inboxMaxItems | int | `50` | The most messages, and the most subagents waiting on a reply, one check_inbox returns to an outside AI tool. The messages it returns are marked read; the rest stay unread for its next call |
| platformMcp.keepaliveSeconds | int | `15` | Idle seconds between keepalives on a streaming call. Under Cloudflare's 100 s ceiling on a silent origin |
| platformMcp.listMaxItems | int | `200` | The `limit` ceiling of every list tool |
| platformMcp.listTtlSeconds | int | `300` | How long an AI tool on the 2026-07-28 MCP revision may treat the tool lists, resource lists, resource reads and server/discover answers of the platform and endpoint MCP servers as fresh (their ttlMs). 0 marks every list stale at once |
| platformMcp.manifestRateLimitPerMinute | int | `20` | validate_manifest and apply_manifest calls one person may make per minute; a dry run executes every importer |
| platformMcp.maxBodyBytes | int | `4194304` | JSON-RPC request-body ceiling, in bytes. Manifests are the largest legitimate argument |
| platformMcp.maxRunsPerCall | int | `100` | The most run specs one run_agent call takes; each spec is a run |
| platformMcp.maxStreams | int | `4` | Streaming calls one API instance holds before waiting tools answer at once. Shares half of `api.maxConcurrentStreams` with `endpoints.mcp.maxWaiters` and `orchestrator.maxWaiters` |
| platformMcp.maxWaitSeconds | int | `240` | Ceiling, in seconds, on a call's `wait_seconds`, measured from request arrival |
| platformMcp.notebooksPerHour | int | `20` | Notebooks an outside AI tool may create for one person in one project per hour; past it, work runs but is not saved |
| platformMcp.oauthEnabled | bool | `true` | Let hosts sign in with OAuth (Claude Cowork and Desktop accept nothing else). Needs `api.url`, the issuer |
| platformMcp.personTokenTtlSeconds | int | `3600` | How long the person token a result gives a Ragnerock view holds. The view echoes it to take a person-only action (keep, decide, confirm), once each; a view left open longer asks the person to refresh it |
| platformMcp.pollSeconds | int | `2` | How often, in seconds, a waiting tool re-reads the job or assignment it waits on |
| platformMcp.queryMaxRows | int | `1000` | The `limit` ceiling of the query tool; the result size cap usually binds first |
| platformMcp.quoteMinSimilarity | float | `0.9` | The least similarity, 0.5 to 1, the words a citation quotes may have to the passage it cites and still match (save_report, remember, post_message). Below it a report's citation is misquoted and the other two are refused; 1 asks for the words exactly |
| platformMcp.rateLimitPerMinute | int | `120` | Tool calls one person may make per minute |
| platformMcp.readMaxPages | int | `10` | The most pages one read_document call returns |
| platformMcp.reportMaxCitations | int | `200` | The most citations one save_report checks. Each resolves a passage, a dataframe row, a cell or an artifact, so this bounds the reads one report makes |
| platformMcp.requestStateTtlSeconds | int | `600` | How long a confirmation asked for in an AI tool's own form (the person-only actions, on the 2026-07-28 MCP revision) stays answerable. A person who answers later is asked again |
| platformMcp.resultMaxBytes | int | `98304` | Serialized tool-result cap, in bytes; also the result-size hint published to hosts |
| platformMcp.sessionIdleMinutes | int | `30` | How long an outside AI tool's session in a project lasts without a call before Agent activity ends it as idle; its next call opens a new one. At least 1 |
| platformMcp.viewMetaMaxBytes | int | `65536` | View data, in bytes, a tool result carries for a client that renders views; over it the view falls back to the result's text |
| platformMcp.viewQueryMaxRows | int | `5000` | The `limit` ceiling of a view's own query (more rows, an edited query) |
| platformMcp.viewRateLimitPerMinute | int | `600` | Calls a view may make for one person per minute |
| platformMcp.workItemDeadlineHours | int | `24` | Hours an item of a manual task waits for the outside AI tool that started its run to submit it, before it expires and fails. Read by the workers. At least 1 |
| platformMcp.workItemMaxAttempts | int | `5` | Refused submissions of any kind an item of a manual task takes from the outside AI tool working it before the item fails; a retry of the call last refused spends nothing. At least 1 |
| platformMcp.workItemMaxChars | int | `40000` | Characters of a manual task's item the outside AI tool working it is served: the item, the run's inputs and the earlier tasks' records. A submission's rules check against the same text. At least 1 |
| platformMetrics | object | `{"existingSecret":"","rateLimitPerMinute":12,"scrapeToken":""}` | The operator's Prometheus scrape of runs, subtasks, queues and workers, served by the API at `/api/metrics/platform` |
| platformMetrics.existingSecret | string | `""` | Use a pre-existing secret (must provide key `METRICS_SCRAPE_TOKEN`) instead of generating one. When set, `scrapeToken` is ignored |
| platformMetrics.rateLimitPerMinute | int | `12` | Scrapes per client IP per minute |
| platformMetrics.scrapeToken | string | `""` | Bearer token a scraper must send. Empty turns the route off (it answers 404) |
| projectTools | object | `{"annotationMaxHistoryImages":8,"annotationQueueWaitSeconds":120,"annotationToolCallRecordResultMaxChars":40000,"auditResultMaxChars":8000,"buildTimeBudgetSeconds":600,"busyWaitSeconds":5,"callTimeoutMaxSeconds":120,"callTimeoutSeconds":30,"catalogEntryMaxChars":200,"catalogMaxChars":24000,"connectTimeoutSeconds":5,"connectors":{"clients":"","existingSecret":""},"connectorsDisabled":"","connectorsEnabled":"","descriptionMaxChars":1024,"discoveryMaxBytes":1048576,"discoveryTimeoutSeconds":20,"eagerLoadMaxFunctions":20,"enabled":true,"executionLogEnabled":true,"executionLogWriteTimeoutSeconds":5,"headerValueMaxChars":4096,"imageSaveEnabled":true,"imageSaveTimeoutSeconds":10,"loadMaxCalls":5,"longDescriptionMaxChars":4096,"longParamDescriptionMaxChars":2048,"maxCallsPerInvocation":10,"maxConcurrentCalls":20,"maxHeaders":20,"maxLoadedFunctions":64,"maxResultImages":4,"maxSecrets":20,"maxStaticQueryParams":20,"mcpMaxFunctions":200,"oauthClientMetadataCacheSeconds":3600,"oauthEnabled":true,"oauthFlowTtlSeconds":600,"oauthMetadataMaxBytes":65536,"oauthRefreshLeaseSeconds":30,"oauthRefreshSkewSeconds":60,"oauthStartDeadlineSeconds":30,"oauthTokenRequestTimeoutSeconds":10,"paramDescriptionMaxChars":256,"privateEgressAllowlist":"","requestBodyMaxBytes":262144,"responseMaxBytes":262144,"restMaxRoutes":100,"resultMaxChars":32000,"rowTimeBudgetSeconds":360,"schemaMaxBytes":16384,"schemaMaxDepth":5,"sessionResponseMaxBytes":65536,"sessionTokenLeaseSeconds":150,"sessionTokenMaxChars":4096,"sessionTokenRefreshSkewSeconds":15,"sessionTokenTtlMaxSeconds":3600,"sessionTokenTtlSeconds":300,"sessionTokenWaitPollSeconds":0.5,"taskEagerLoadMaxFunctions":80}` | Tools: the ops kill switch plus the size, time, and concurrency bounds for the MCP servers and REST APIs a project points its agents at. |
| projectTools.annotationMaxHistoryImages | int | `8` | Tool images one model request of a task carries across its history |
| projectTools.annotationQueueWaitSeconds | int | `120` | How long an annotation call waits for the same semaphores. A refused call there is a failed row, so it queues; a row that still starves past this is classified retryable and costs a redelivery |
| projectTools.annotationToolCallRecordResultMaxChars | int | `40000` | Cap on a stored annotation tool-call result (provenance, not replay) |
| projectTools.auditResultMaxChars | int | `8000` | Cap on the result text carried in an external-tool audit payload |
| projectTools.buildTimeBudgetSeconds | int | `600` | Total tool wall clock per subtask or notebook turn |
| projectTools.busyWaitSeconds | int | `5` | How long a notebook call waits for a concurrency semaphore before failing in-band; a person is waiting on that path |
| projectTools.callTimeoutMaxSeconds | int | `120` | Cap on a per-route or per-server timeout override |
| projectTools.callTimeoutSeconds | int | `30` | Per-call wall clock when the route or server sets none |
| projectTools.catalogEntryMaxChars | int | `200` | The longest function summary or tool description the catalog shows |
| projectTools.catalogMaxChars | int | `24000` | Budget in characters for the load_tools catalog; over it the catalog collapses largest tool first |
| projectTools.connectTimeoutSeconds | int | `5` | Connect timeout, so unreachable hosts fail fast |
| projectTools.connectors.clients | string | `""` | The OAuth apps this deployment registered for the built-in connectors that have no dynamic registration (Asana, Slack), as JSON keyed by connector: {"slack": {"client_id": "...", "client_secret": "..."}}. Not GitHub: the deployment's GitHub App is `githubApp`, and a "github" key stops the API and workers at startup. Every tenant shares these apps, so only the API, worker, and subtask-worker load them. Empty leaves those connectors unconfigured |
| projectTools.connectors.existingSecret | string | `""` | Use a pre-existing secret (must provide key `TOOL_CONNECTOR_CLIENTS`) instead of generating one. When set, `clients` is ignored. |
| projectTools.connectorsDisabled | string | `""` | Built-in MCP connectors turned off on this deployment, comma-separated (for example "linear,slack"): hidden from the catalog, refused on create and start, and not built for existing tools. An unknown name stops the API and workers at startup. Set on the API, worker, and subtask-worker only |
| projectTools.connectorsEnabled | string | `""` | Built-in MCP connectors that ship turned off and this deployment turns on, comma-separated (for example "gong"). Naming a connector that is already on does nothing, and connectorsDisabled wins over this list. An unknown name stops the API and workers at startup. Set on the API, worker, and subtask-worker only |
| projectTools.descriptionMaxChars | int | `1024` | Maximum function description length (it rides every prompt) |
| projectTools.discoveryMaxBytes | int | `1048576` | Streamed read cap for one page of an MCP tools/list, in decoded bytes; above the response cap, since a listing holds every tool's schemas |
| projectTools.discoveryTimeoutSeconds | int | `20` | Timeout for an MCP tools/list call at save or refresh |
| projectTools.eagerLoadMaxFunctions | int | `20` | Conversations carry every MCP/REST function up to this many; above it they load functions on demand through load_tools |
| projectTools.enabled | bool | `true` | Serve user-defined tools. Set to false to build no MCP or REST tools anywhere and ignore the system-tool rows (a full revert to the built-in list). |
| projectTools.executionLogEnabled | bool | `true` | Record every MCP/REST call an agent makes as a row of the tool's tool_<slug> table in the customer's data DB (the audit trail is unaffected) |
| projectTools.executionLogWriteTimeoutSeconds | int | `5` | Ceiling on one execution-log write; past it the row is dropped with a warning |
| projectTools.headerValueMaxChars | int | `4096` | Maximum header value length in characters (a JWT fits) |
| projectTools.imageSaveEnabled | bool | `true` | Save the images a task's model is shown through its tools in each project's "Images from tools" folder, so a value's source card can show them |
| projectTools.imageSaveTimeoutSeconds | int | `10` | Seconds one tool call may spend saving its images |
| projectTools.loadMaxCalls | int | `5` | load_tools calls allowed in one loop invocation |
| projectTools.longDescriptionMaxChars | int | `4096` | Function description length kept for a catalog connector whose descriptions carry the call contract (Notion) |
| projectTools.longParamDescriptionMaxChars | int | `2048` | Per-parameter description length kept for such a connector |
| projectTools.maxCallsPerInvocation | int | `10` | Default per-invocation call budget on every tool function |
| projectTools.maxConcurrentCalls | int | `20` | Per-process concurrency semaphore and egress pool size |
| projectTools.maxHeaders | int | `20` | Request headers configurable on one tool |
| projectTools.maxLoadedFunctions | int | `64` | The most on-demand functions one loop may have loaded at once |
| projectTools.maxResultImages | int | `4` | Images kept from one tool result, for the model and the notebook |
| projectTools.maxSecrets | int | `20` | Named secrets one REST tool may store |
| projectTools.maxStaticQueryParams | int | `20` | Fixed query parameters one REST tool sends on every route |
| projectTools.mcpMaxFunctions | int | `200` | Discovered functions kept per MCP server (a bound on the stored discovery snapshot) |
| projectTools.oauthClientMetadataCacheSeconds | int | `3600` | How long an authorization server may cache the client metadata document this deployment serves. API only |
| projectTools.oauthEnabled | bool | `true` | Allow an MCP tool to sign in to its server with OAuth. Set to false to refuse the editing routes, build nothing from connected rows, and hide the option in the panel |
| projectTools.oauthFlowTtlSeconds | int | `600` | Life of a pending sign-in: long enough to sign in at the provider and approve a consent screen, short enough that an abandoned click is not a standing authorization. API only |
| projectTools.oauthMetadataMaxBytes | int | `65536` | Cap on a fetched OAuth metadata or token-response body |
| projectTools.oauthRefreshLeaseSeconds | int | `30` | Lease held by the process performing a refresh. Must exceed the token request timeout, or two processes could spend one refresh token |
| projectTools.oauthRefreshSkewSeconds | int | `60` | Refresh an access token proactively when it expires within this window; also the window inside which a second 401 is not retried |
| projectTools.oauthStartDeadlineSeconds | int | `30` | One deadline over the whole start step (probe, protected-resource metadata, authorization-server metadata, registration), so a slow provider cannot hold the request for four timeouts in a row. API only |
| projectTools.oauthTokenRequestTimeoutSeconds | int | `10` | Timeout for one OAuth metadata fetch, registration, or token request |
| projectTools.paramDescriptionMaxChars | int | `256` | Maximum per-parameter description length |
| projectTools.privateEgressAllowlist | string | `""` | Comma-separated hostnames, hostname suffixes (".corp.internal"), or CIDRs a tool may target even though they resolve to private addresses, and for which http:// is accepted. Empty means public HTTPS only. Name hosts rather than ranges: every service on an allowlisted host becomes reachable. |
| projectTools.requestBodyMaxBytes | int | `262144` | Maximum request body, bounding argument egress |
| projectTools.responseMaxBytes | int | `262144` | Streamed read cap, counted in decoded bytes |
| projectTools.restMaxRoutes | int | `100` | Routes a single REST tool may declare (a bound on the row; functions load on demand, so it does not bound what a loop carries) |
| projectTools.resultMaxChars | int | `32000` | Result text handed to the model, in characters |
| projectTools.rowTimeBudgetSeconds | int | `360` | Each row's carve-out of its subtask's tool wall clock; a row that exhausts it fails rather than answering without its tools |
| projectTools.schemaMaxBytes | int | `16384` | Maximum serialized size of one function's parameter schema |
| projectTools.schemaMaxDepth | int | `5` | Maximum nesting depth of one function's parameter schema |
| projectTools.sessionResponseMaxBytes | int | `65536` | Bytes of a session request's response read |
| projectTools.sessionTokenLeaseSeconds | int | `150` | How long one process holds the right to fetch a tool's session token; keep it above callTimeoutMaxSeconds |
| projectTools.sessionTokenMaxChars | int | `4096` | The longest session token accepted |
| projectTools.sessionTokenRefreshSkewSeconds | int | `15` | A cached session token this close to expiry is fetched again rather than sent |
| projectTools.sessionTokenTtlMaxSeconds | int | `3600` | The longest session token lifetime a tool may set |
| projectTools.sessionTokenTtlSeconds | int | `300` | How long a REST tool's session token is cached when the tool sets no lifetime |
| projectTools.sessionTokenWaitPollSeconds | float | `0.5` | How often a process waiting on another's login re-reads the cache |
| projectTools.taskEagerLoadMaxFunctions | int | `80` | A task call carries every MCP/REST function up to this many; above it it loads them on demand, a model round trip per document |
| pull | object | `{"fetchBackoffBaseSeconds":2,"fetchBackoffCapSeconds":30,"fetchMaxBytes":33554432,"fetchTimeoutSeconds":60,"maxFetchRetries":10,"maxInputsPerAgent":10,"phaseTimeBudgetSeconds":900,"testFetchMaxBytes":4194304,"toolCallArgumentsMaxBytes":16384}` | Pull inputs: the bounds on what a workflow may fetch for itself on each run, and the workers' budget for fetching it. |
| pull.fetchBackoffBaseSeconds | float | `2` | Workers: first backoff between attempts of one resource's fetch, in seconds, doubling per attempt. |
| pull.fetchBackoffCapSeconds | float | `30` | Workers: ceiling on that backoff, in seconds. |
| pull.fetchMaxBytes | int | `33554432` | Per-fetch body cap, in bytes. A pull stores the payload as a document, so this is what a document may weigh, not what fits a context window. |
| pull.fetchTimeoutSeconds | int | `60` | Per-attempt wall clock on one fetch, in seconds; the tool call ceiling and the route or tool's own ceiling still apply. |
| pull.maxFetchRetries | int | `10` | Retries per pull resource within one delivery. Bounds the multiplier on calls to somebody else's server. |
| pull.maxInputsPerAgent | int | `10` | Pull-sourced inputs per agent; each is an external call on every run. |
| pull.phaseTimeBudgetSeconds | int | `900` | Workers: wall clock for a run's FETCHING phase, in seconds, across all of its pull resources. |
| pull.testFetchMaxBytes | int | `4194304` | Body cap for the resource editor's Test fetch, in bytes. |
| pull.toolCallArgumentsMaxBytes | int | `16384` | Save-time cap on a tool_call source's rendered arguments, in bytes. |
| python | object | `{"batchChunkItemsMax":1000,"batchWallBudgetSeconds":120,"chunkConcurrency":2,"maxAttempts":4,"maxInflight":4,"maxRequestBytes":48000000,"timeoutMarginSeconds":60}` | Client-side knobs used by callers of python-service (API and workers). The sandbox's own configuration lives under `pythonService.sandbox`. |
| python.batchChunkItemsMax | int | `1000` | Most items one budgeted batch request carries; requests are bounded by their wall budget, so this bounds response size (the legacy route derives a smaller size from the time limit) |
| python.batchWallBudgetSeconds | float | `120` | How long one budgeted python-service batch request may keep starting items, in seconds (code-task-performance §5.1). Past it python-service lets the item in flight finish and hands back the rest, which the client sends again. The client cuts it to what nests under python_service_request_timeout_seconds; 0 switches budgets off and every request uses the legacy route |
| python.chunkConcurrency | int | `2` | Chunks of one batch dispatched concurrently |
| python.maxAttempts | int | `4` | Attempts per execution request before giving up |
| python.maxInflight | int | `4` | Concurrent python-service requests one worker process may have in flight |
| python.maxRequestBytes | int | `48000000` | Request payload ceiling enforced before send, in bytes |
| python.timeoutMarginSeconds | float | `60` | Seconds added to the execution budget to form the HTTP read timeout |
| pythonService.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| pythonService.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| pythonService.automountServiceAccountToken | bool | `false` | Mount the Kubernetes API token. User code can read it, so leave this off unless something needs it |
| pythonService.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| pythonService.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| pythonService.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| pythonService.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| pythonService.image.name | string | `"python-service"` |  |
| pythonService.image.tag | string | `""` | Overwrites global value if set |
| pythonService.podSecurityContext | object | `{"runAsGroup":1338,"runAsNonRoot":true,"runAsUser":1774}` | Pod security context. The UID/GID are the image's `pysandbox` user; sharing a UID with other workloads shares their RLIMIT_NPROC budget |
| pythonService.replicaCount | int | `1` | Each pod runs one execution at a time and turns away the rest with a 503, so size this to the workers' total `python.maxInflight` |
| pythonService.requestTimeoutSeconds | int | `600` | Request timeout the service is deployed with; its clients size their chunking against it |
| pythonService.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| pythonService.sandbox | object | `{"batchStartupGraceSeconds":15,"busyRetryAfterSeconds":1,"enforcement":"on","maxOutputBytes":1000000,"maxRequestBytes":48000000,"maxResponseBytes":30000000,"maxResultBytes":8000000,"maxStateBytes":20000000,"maxStateVariableBytes":20000000,"maxTimeout":300,"maxValidationErrorChars":4000,"nativeThreads":2,"recycleAfterNExecutions":100,"rlimitCPUHeadroomSeconds":30,"rlimitCPUPerWallSecond":2,"rlimitCPUSeconds":60,"rlimitFSizeBytes":64000000,"rlimitNProc":512,"rlimitNoFile":256,"stateGraceSeconds":10}` | Sandbox limits the code-execution service applies to user code |
| pythonService.sandbox.batchStartupGraceSeconds | float | `15` | Extra wall-clock allowed for subprocess spawn and the first heavy import |
| pythonService.sandbox.busyRetryAfterSeconds | int | `1` | Retry-After, in seconds, on the 503 a pod returns while it is already running an execution |
| pythonService.sandbox.enforcement | string | `"on"` | `on` requires the Linux sandbox mechanisms; `off` is a local-dev escape hatch only |
| pythonService.sandbox.maxOutputBytes | int | `1000000` | stdout/stderr capture cap, in bytes |
| pythonService.sandbox.maxRequestBytes | int | `48000000` | Request payload ceiling enforced on receipt, in bytes |
| pythonService.sandbox.maxResponseBytes | int | `30000000` | Combined response ceiling in bytes, sized under the ingress body cap so an oversized capture fails with a real message rather than a truncated connection |
| pythonService.sandbox.maxResultBytes | int | `8000000` | Per-result size ceiling, in bytes |
| pythonService.sandbox.maxStateBytes | int | `20000000` | Ceiling on one notebook session's serialized state, in bytes |
| pythonService.sandbox.maxStateVariableBytes | int | `20000000` | Per-variable ceiling within a state capture, in bytes; a single oversized object is dropped and reported rather than failing the cell |
| pythonService.sandbox.maxTimeout | int | `300` | Wall-clock ceiling applied to every execution, in seconds |
| pythonService.sandbox.maxValidationErrorChars | int | `4000` | Longest validation-error message a python-service result carries, in characters; jsonschema quotes the failing value, so one huge field could otherwise make a row's result too large to return |
| pythonService.sandbox.nativeThreads | int | `2` | Threads per native pool (OpenMP, OpenBLAS, MKL, numexpr) in user code; match the pod's CPU limit |
| pythonService.sandbox.recycleAfterNExecutions | int | `100` | Exit cleanly after this many executions; <= 0 disables recycling |
| pythonService.sandbox.rlimitCPUHeadroomSeconds | int | `30` | CPU-seconds of slack above the scaled backstop, for the startup CPU boost. Not a per-execution budget; the wall clock is. |
| pythonService.sandbox.rlimitCPUPerWallSecond | int | `2` | CPU-seconds the backstop allows per second of wall budget (the instance's core count) |
| pythonService.sandbox.rlimitCPUSeconds | int | `60` | CPU-seconds backstop behind the wall-clock timeout; a floor, scaled by the execution's wall budget |
| pythonService.sandbox.rlimitFSizeBytes | int | `64000000` | Largest file the child may write, in bytes |
| pythonService.sandbox.rlimitNProc | int | `512` | Process and thread cap for the service's UID, counted across the whole node (must not starve numpy threads) |
| pythonService.sandbox.rlimitNoFile | int | `256` | Open file descriptor cap |
| pythonService.sandbox.stateGraceSeconds | float | `10` | Extra wall-clock beyond a stateful cell's own budget for serializing its session state, in seconds |
| pythonService.securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}` | Container security context |
| pythonService.service.port | int | `8080` |  |
| pythonService.service.type | string | `"ClusterIP"` |  |
| pythonService.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| pythonService.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| pythonService.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| pythonService.spreadAcrossNodes | bool | `true` | Prefer scheduling replicas on different nodes, since replicas on one node share a process budget |
| pythonService.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| pythonService.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| pythonService.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| query | object | `{"assistQueryTimeoutSeconds":30,"metadataCacheTTLSeconds":10}` | Document-query layer (API and worker) |
| query.assistQueryTimeoutSeconds | int | `30` | Statement timeout (seconds) for the query-assist sub-agent's probe queries |
| query.metadataCacheTTLSeconds | int | `10` | Seconds the query-layer metadata (annotation schemas, agents, datasets) is cached per project in-process; 0 disables |
| queue | object | `{"accountPurgeQueueName":"account-purge","auditBundleQueueName":"audit-bundle-steps","auditExportQueueName":"audit-export-runs","auditQueueName":"ragnerock-audit","callbackQueueName":"ragnerock-callbacks","ingestRunsQueueName":"ingest-runs","queuePoolSize":100,"runQueueName":"ragnerock-document-jobs","schedulerQueueName":"scheduled-jobs","subtaskQueueName":"ragnerock-subtask-jobs"}` | Queue names every service publishes to. Background work is queued in the app database and delivered by queue-service (`queueService`). |
| queue.accountPurgeQueueName | string | `"account-purge"` | Queue account purge steps run on: the purge tick and each step publish the next step of a closed account's purge to the worker here |
| queue.auditBundleQueueName | string | `"audit-bundle-steps"` | Queue support-bundle build steps run on: the API publishes the first step to the audit-service, and the audit-service each later one |
| queue.auditExportQueueName | string | `"audit-export-runs"` | Queue the audit-service enqueues its own /audit/export-run tasks onto |
| queue.ingestRunsQueueName | string | `"ingest-runs"` | Queue the API sends ingest runs to the data-ingestor on |
| queue.queuePoolSize | int | `100` | Size of the shared pool of per-account queues. Each account is hashed onto one queue of each kind from the pool; 0 gives every account queues of its own |
| queue.schedulerQueueName | string | `"scheduled-jobs"` | Queue the scheduler's recurring jobs fire onto: each ingest schedule and the maintenance jobs |
| queueService | object | `{"affinity":{},"annotations":{},"database":{"maxOverflow":5,"poolSize":5,"poolTimeout":5},"extraAllowedHosts":[],"extraEnv":[],"image":{"name":"queue-service","tag":""},"maintenanceSchedulesEnabled":true,"networkPolicy":{"enabled":true},"reconcile":{"batchSize":100,"enabled":true,"inProgressAfterSeconds":2700,"intervalSeconds":300,"notStartedAfterSeconds":900,"terminalWriteAfterSeconds":300},"resources":{},"service":{"port":8080,"type":"ClusterIP"},"serviceAccount":{"annotations":{},"create":false,"name":""},"terminationGracePeriodSeconds":45,"tolerations":[],"volumeMounts":[],"volumes":[]}` | queue-service: delivers the background work queued in the app database, fires the recurring jobs (ingest schedules and maintenance), and runs the job reconciler. It runs as a single pod. |
| queueService.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| queueService.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| queueService.database.maxOverflow | int | `5` | Extra connections allowed beyond poolSize |
| queueService.database.poolSize | int | `5` | Persistent DB connections held by the pool. Its loops run one statement at a time each, so a small pool covers them |
| queueService.database.poolTimeout | int | `5` | Seconds a loop waits for a connection before it backs off |
| queueService.extraAllowedHosts | list | `[]` | Hosts tasks may be delivered to besides this release's own services. A task aimed anywhere else is given up on without a request |
| queueService.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| queueService.maintenanceSchedulesEnabled | bool | `true` | Fire the maintenance jobs (pruning, reaping, the account purge tick, audit partition upkeep and export). Disable only if you fire those routes some other way; queue-service then deletes the jobs it wrote. Ingest schedules fire either way |
| queueService.networkPolicy.enabled | bool | `true` | Only model-service and the data-ingestor publish through the queue-service relay. With this on, a NetworkPolicy lets only they reach its application port; the health port stays open for probes. Takes effect only on a CNI that enforces NetworkPolicy |
| queueService.reconcile | object | `{"batchSize":100,"enabled":true,"inProgressAfterSeconds":2700,"intervalSeconds":300,"notStartedAfterSeconds":900,"terminalWriteAfterSeconds":300}` | Periodic DB sweep that re-sends jobs whose deliveries were lost after exhausting their retries. The workers read the same thresholds |
| queueService.reconcile.batchSize | int | `100` | Jobs each kind of stuck job takes per sweep |
| queueService.reconcile.enabled | bool | `true` | Run the reconciliation sweep. Off also turns off the run time limit (`runs.maxRuntimeMinutes`), which the sweep enforces |
| queueService.reconcile.inProgressAfterSeconds | int | `2700` | Seconds a job may sit in progress before the sweep re-enqueues it |
| queueService.reconcile.intervalSeconds | int | `300` | Seconds between sweeps |
| queueService.reconcile.notStartedAfterSeconds | int | `900` | Seconds a job may sit unstarted before the sweep re-enqueues it |
| queueService.reconcile.terminalWriteAfterSeconds | int | `300` | Seconds after it started a job may sit at a terminal phase with its status still in progress before the sweep has its outcome written |
| queueService.resources | object | `{}` | Deployment resource constraints (i.e. requests/limits) |
| queueService.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| queueService.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| queueService.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| queueService.terminationGracePeriodSeconds | int | `45` | Seconds Kubernetes waits after SIGTERM. Open deliveries get 20 of them to finish before their tasks are handed back for redelivery |
| queueService.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| queueService.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| queueService.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| ragnerock.safetyEnabled | bool | `true` | Should Ragnerock treat all prompts as unsafe |
| rateLimits.adminMutationPerMinute | int | `40` |  |
| rateLimits.agentTestConditionPerMinute | int | `120` |  |
| rateLimits.agentTestRulesPerMinute | int | `120` | Per-user limit on trying a task's rules (in-process, no model call) |
| rateLimits.annotationPerMinute | int | `120` |  |
| rateLimits.apiTokenPerMinute | int | `30` |  |
| rateLimits.auditPayloadPerMinute | int | `30` |  |
| rateLimits.authChangePasswordPerMinute | int | `5` |  |
| rateLimits.authGooglePerMinute | int | `15` |  |
| rateLimits.authLoginPerMinute | int | `15` |  |
| rateLimits.authRegisterPerMinute | int | `15` |  |
| rateLimits.authRequestCodePerMinute | int | `5` |  |
| rateLimits.authValidateCodePerMinute | int | `15` |  |
| rateLimits.backfillRunPerMinute | int | `30` |  |
| rateLimits.changeRequestPerMinute | int | `10` | Per-minute rate limit for workflow change-request proposal generation |
| rateLimits.chatCreatePerMinute | int | `600` |  |
| rateLimits.configValidatePerMinute | int | `20` |  |
| rateLimits.debugPerMinute | int | `20` |  |
| rateLimits.debugToolsPerMinute | int | `60` |  |
| rateLimits.documentChunkCreatePerMinute | int | `600` |  |
| rateLimits.documentUploadPerMinute | int | `60` |  |
| rateLimits.embeddingDocumentTestPerMinute | int | `4` | Per-user limit on embedding document tests, each of which embeds up to thousands of a document's chunks or rows |
| rateLimits.frontendEventsPerMinute | int | `600` |  |
| rateLimits.iamMutationPerMinute | int | `60` |  |
| rateLimits.ingestTriggerPerMinute | int | `20` |  |
| rateLimits.liveLogClientPerMinute | int | `30` | Per-user limit on the browser log relay endpoint |
| rateLimits.liveLogStreamPerMinute | int | `10` | Per-user limit on opening the live-log tail |
| rateLimits.loopPerMinute | int | `20` |  |
| rateLimits.metricsScrapePerMinute | int | `12` | Per-principal scrapes per minute of the endpoint metrics route |
| rateLimits.notebookCellExecutePerMinute | int | `60` | Per-user limit on server-side notebook cell runs; each holds a python-service instance for the cell's whole wall-clock budget |
| rateLimits.notebookCodeFeedbackPerMinute | int | `40` |  |
| rateLimits.notebookCompactionPerMinute | int | `10` |  |
| rateLimits.notificationStreamPerMinute | int | `10` |  |
| rateLimits.oauthAuthorizePerMinute | int | `30` | Per-user limit on the signed-in OAuth routes (authorize, decision, grants); an authorize request can make the API fetch a client metadata document from a host the caller chose |
| rateLimits.oauthPerMinute | int | `30` | Per-IP limit on the public OAuth routes, whose callers are authorization servers and carry no session |
| rateLimits.orchestratorDispatchPerMinute | int | `120` | Per-dispatch limit on the execution API's calls about one run |
| rateLimits.orchestratorDriverPerMinute | int | `600` | Per-driver-token limit on the execution API's version, dispatch-list, and claim calls; one token serves every run in the account |
| rateLimits.pydanticSchemaImportPerMinute | int | `30` |  |
| rateLimits.queryAssistPerMinute | int | `30` |  |
| rateLimits.queryExecutePerMinute | int | `120` |  |
| rateLimits.queryValidatePerMinute | int | `60` |  |
| rateLimits.requestsPerMinute | int | `600` |  |
| rateLimits.schedulePreviewPerMinute | int | `60` | Per-user limit on the schedule editor's next-three-fires preview, a keystroke-driven route |
| rateLimits.scimPerMinute | int | `600` | Per-IP limit on the SCIM provisioning API. An IdP's initial sync pushes every user and group, so this is sized for bursts |
| rateLimits.searchPerMinute | int | `60` |  |
| rateLimits.searchRegexPerMinute | int | `10` | Regex-mode searches, counted on top of searchPerMinute. A regex cannot use the full-text index, so each one scans every row in scope |
| rateLimits.searchRerankPerMinute | int | `20` | Reranked searches per user per minute, through the API and MCP, counted on top of the search limit. Each is a call to the account's fast model. |
| rateLimits.ssoPerMinute | int | `30` | Per-IP limit on the SSO sign-in routes (start, OIDC callback, SAML ACS, code exchange) |
| rateLimits.taskParseSamplePerMinute | int | `10` | Per-user limit on workbench attachment parses. Each request can hold a synchronous worker OCR call for minutes, so the ceiling is deliberately low |
| rateLimits.taskTestPerMinute | int | `60` |  |
| rateLimits.toolOauthPerMinute | int | `10` | Per-user limit on starting a sign-in for an MCP tool; each start is a metadata fetch, an authorization-server fetch, and often a client registration at a third party |
| rateLimits.toolProbesPerMinute | int | `30` | Tool probes (REST route test, MCP discovery preview) |
| rateLimits.webSearchProbesPerMinute | int | `30` | Per-user limit on the admin page's search-provider Test button — an admin-driven, BILLED query against the workspace's own key |
| rateLimits.windowMinutes | int | `1` |  |
| rules | object | `{"fuzzyMaxQuoteChars":2000,"fuzzyMaxWindows":50,"maxConditionDepth":4,"maxConditionLeaves":16,"maxNamedItems":100,"maxPerDecorator":20,"maxTerms":200,"patternMaxChars":500,"termMaxChars":200}` | Rules: built-in checks on a task's results. They run in-process in the API and the workers, so every input a user controls is bounded when the task is saved. |
| rules.fuzzyMaxQuoteChars | int | `2000` | Longest quote matched fuzzily, in characters; longer quotes are matched exactly |
| rules.fuzzyMaxWindows | int | `50` | Candidate windows scored per fuzzy quote match |
| rules.maxConditionDepth | int | `4` | Nesting of AND / OR / NOT in one rule's condition |
| rules.maxConditionLeaves | int | `16` | Comparisons in one rule's condition |
| rules.maxNamedItems | int | `100` | List entries a rule's retry text names, and a rule sending its output to review holds by name; past it, every result of the output goes |
| rules.maxPerDecorator | int | `20` | Rules in one task's rule set |
| rules.maxTerms | int | `200` | Terms in a rule's word list (extra placeholder terms) |
| rules.patternMaxChars | int | `500` | Length of a regex in a rule, in characters |
| rules.termMaxChars | int | `200` | Length of one term in a rule's word list, in characters |
| runs | object | `{"checkpointGcBatchSize":200,"checkpointOrphanGraceHours":24,"chunkContextEnabled":true,"chunkContextProjectDefault":true,"derivedViewNeighborsMaxChars":200000,"derivedViewNeighborsMaxUnits":10,"maxItems":250000,"maxItemsCeiling":5000000,"maxRuntimeMinutes":1440,"maxRuntimeMinutesCeiling":10080,"pageImageEstimatedTokens":2500,"pageImageMaxBytes":3500000,"pageImageMaxLongEdgePx":1568,"pageImageMinLongEdgePx":512,"searchRerankProjectDefault":true}` | Run time and item limits. A run that goes on longer than its project's limit is stopped by the run reconciler, within about one sweep interval (`queueService.reconcile.intervalSeconds`). Turning the reconciler off turns the limit off too |
| runs.checkpointGcBatchSize | int | `200` | The most subtasks one maintenance pass hands to the worker for checkpoint deletion, counted separately for finished and deleted subtasks |
| runs.checkpointOrphanGraceHours | int | `24` | Hours a finished subtask's leftover item checkpoints are kept before the maintenance pass deletes them |
| runs.chunkContextEnabled | bool | `true` | Whether chunk context generation runs at all. Off overrides every project's choice. |
| runs.chunkContextProjectDefault | bool | `true` | Whether a project that has made no choice has chunk context on. |
| runs.derivedViewNeighborsMaxChars | int | `200000` | The most characters one item's neighbors window may hold; farther units are left out above it. |
| runs.derivedViewNeighborsMaxUnits | int | `10` | The most pages, paragraphs or rows a neighbors derived view may show on either side of the item. |
| runs.maxItems | int | `250000` | Items a run may send to its tasks' models, counted across all of them, in a project that sets no limit of its own. Empty for no limit |
| runs.maxItemsCeiling | int | `5000000` | The largest item limit a project may set |
| runs.maxRuntimeMinutes | int | `1440` | Minutes a run may take in a project that sets no limit of its own. Empty for no limit |
| runs.maxRuntimeMinutesCeiling | int | `10080` | The largest limit, in minutes, a project may set |
| runs.pageImageEstimatedTokens | int | `2500` | Input tokens the cost estimate counts for one page image in one model call. |
| runs.pageImageMaxBytes | int | `3500000` | The largest encoded page image drawn for a page-image derived view; a larger one fails its item. |
| runs.pageImageMaxLongEdgePx | int | `1568` | The largest longer side, in pixels, a page-image derived view may render at. |
| runs.pageImageMinLongEdgePx | int | `512` | The smallest longer side, in pixels, a page-image derived view may render at. |
| runs.searchRerankProjectDefault | bool | `true` | Whether the notebook's search reranks its results with the fast model, for a project that has made no choice. |
| schedules | object | `{"claimTtlSeconds":120,"enabled":true,"localTickSeconds":60,"maxConsecutiveFailures":5,"maxLookbackSeconds":7776000,"maxPerProject":50,"maxWindowIntervals":7,"minIntervalSeconds":300,"tickClaimBatchSize":20,"tickSource":"inprocess","tickTimeBudgetSeconds":35}` | Scheduled runs: the ops kill switch, who drives the tick, and the save-time, window, failure, and lease bounds. |
| schedules.claimTtlSeconds | int | `120` | Seconds a tick's lease on a claimed row lasts. The lease, not the row lock, keeps the next tick off a row this one is still working on. |
| schedules.enabled | bool | `true` | Let workflows run themselves on a crontab. Off: schedule edits are refused with the deployment-level reason and, under `inprocess`, the ticker is not started at all (no heartbeat, readiness lag `null`). |
| schedules.localTickSeconds | int | `60` | How often each API replica ticks, in seconds. |
| schedules.maxConsecutiveFailures | int | `5` | Failed fires, failed runs, and overlap skips in a row before a schedule pauses itself and tells its owner. |
| schedules.maxLookbackSeconds | int | `7776000` | The widest history one fire may declare it needs, in seconds. A lookback is exempt from the window cap, so it is the one number an author can use to ask for an unbounded pull. |
| schedules.maxPerProject | int | `50` | Enabled schedules per project. |
| schedules.maxWindowIntervals | int | `7` | How many of its own periods one fire's window may span before it is cut and flagged. Bounds what dormancy accumulates; never narrows a declared lookback. |
| schedules.minIntervalSeconds | int | `300` | Save-time floor on how often a schedule may fire, in seconds. A schedule is unattended recurring egress and spend. |
| schedules.tickClaimBatchSize | int | `20` | Due rows leased per claim statement within one tick. |
| schedules.tickSource | string | `"inprocess"` | Who drives the tick. Pods run continuously, so `inprocess` is right for Kubernetes; `external` means something POSTs /api/runs/internal/schedule-tick and the lifespan starts nothing. |
| schedules.tickTimeBudgetSeconds | int | `35` | Wall clock for one tick, in seconds: the only cap on how much it does, and what spreads a burst of due schedules across minutes. |
| search | object | `{"maxConcurrentQueries":4}` | How the agents' search tool runs the queries of one call. |
| search.maxConcurrentQueries | int | `4` | Queries of one document-search tool call that run at once. Each holds its own short database session for the length of its query, so this also caps the pooled connections one query list can draw. |
| skills | object | `{"bodyMaxChars":32000,"descriptionMaxChars":512,"enabled":true,"loadMaxCalls":10,"maxPerTask":10}` | Agent skills: the ops kill switch, the size caps that bound catalog and body token cost, and the per-run load budget. |
| skills.bodyMaxChars | int | `32000` | Maximum instruction-body length in characters |
| skills.descriptionMaxChars | int | `512` | Maximum description length in characters (bounds catalog token cost) |
| skills.enabled | bool | `true` | Serve skills to agents. Set to false to switch skills off entirely. |
| skills.loadMaxCalls | int | `10` | load_skill calls allowed in a single run |
| skills.maxPerTask | int | `10` | Skills a single workflow agent may select |
| subtaskWorker.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| subtaskWorker.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| subtaskWorker.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| subtaskWorker.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| subtaskWorker.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| subtaskWorker.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| subtaskWorker.image.name | string | `"worker"` |  |
| subtaskWorker.image.tag | string | `""` |  |
| subtaskWorker.maxConcurrentAnnotationTargets | string | `nil` | This deployment's own ceiling on annotation targets in flight per process, when it should differ from `model.maxConcurrentAnnotationTargets`. The fleet's rows-in-flight lever: the pool is derived from subtasks, not targets, so it provisions no database connections; a memory or message-board tool call still takes a pooled connection while it runs, so the pool's peak demand rises with it, and a pool timeout there is a transient row failure redelivered like any other overload. Null falls back to the shared value |
| subtaskWorker.maxConcurrentLoopCalls | string | `nil` | This deployment's own per-process limit on concurrent /loop calls, when it should differ from `model.maxConcurrentLoopCalls`. Every unified-loop operator call takes one of these slots and one target slot, so raise it with `maxConcurrentAnnotationTargets`: a target left waiting for an /loop slot costs its subtask a redelivery. Null falls back to the shared value |
| subtaskWorker.podDisruptionBudget | object | `{"enabled":false,"maxUnavailable":null,"minAvailable":1}` | Optional pod disruption budget, keeping capacity available during voluntary disruptions (node drains, cluster upgrades). Set exactly one of `minAvailable`/`maxUnavailable`; the other must be null. Both accept an integer or a percentage string (e.g. `"50%"`). |
| subtaskWorker.replicaCount | int | `1` |  |
| subtaskWorker.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| subtaskWorker.service.port | int | `8080` |  |
| subtaskWorker.service.type | string | `"ClusterIP"` |  |
| subtaskWorker.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| subtaskWorker.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| subtaskWorker.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| subtaskWorker.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| subtaskWorker.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| subtaskWorker.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| subtaskWorker.webToolMaxConcurrentCalls | string | `nil` | This deployment's own per-process limiter for web tool calls, when it should differ from `webTools.maxConcurrentCalls`. Raise it with `maxConcurrentAnnotationTargets` to keep the ratio the annotation queue wait is sized against. Null falls back to the shared value |
| tabular | object | `{"listPageSize":20,"promptMaxColumns":20,"promptMaxSources":10,"readRowsPerPage":50,"taskInputColumnsMax":500}` | Tabular documents: page sizes for reads and the shape of the table summaries rendered into prompts. |
| tabular.listPageSize | int | `20` | Rows returned per page when an agent lists a tabular document |
| tabular.promptMaxColumns | int | `20` | Columns of a table described in a prompt |
| tabular.promptMaxSources | int | `10` | Tables described in a single prompt |
| tabular.readRowsPerPage | int | `50` | Rows returned per page when an agent reads a tabular document |
| tabular.taskInputColumnsMax | int | `500` | Columns a single Row- or Sheet-scoped operator may choose to be shown, checked when the operator is saved |
| taskRecord | object | `{"blockEnabled":true,"blockMaxChars":4000,"blockPriorConversations":5,"blockRecentAssignments":5,"blockRecentRuns":5,"blockTitleMaxChars":120}` | The agent context block: what a conversation with an agent opens knowing about that agent's own recent work. Delivered onto the user's turn, never into the system prompt, so none of this touches the cached prefix. |
| taskRecord.blockEnabled | bool | `true` | Open an agent conversation with that agent's own record. Off: the conversation still runs as the agent, it just starts without the summary. |
| taskRecord.blockMaxChars | int | `4000` | Ceiling on the whole block; past it the rows collapse to counts |
| taskRecord.blockPriorConversations | int | `5` | Earlier conversations between this user and this agent to name |
| taskRecord.blockRecentAssignments | int | `5` | The agent's assignments to name, most recently active first |
| taskRecord.blockRecentRuns | int | `5` | Jobs named in the recent-runs section, newest first |
| taskRecord.blockTitleMaxChars | int | `120` | Characters kept from one conversation title |
| tools.codeToolTimeoutSeconds | int | `30` |  |
| tools.maxResultImages | int | `10` | Cap on images attached to a single tool result |
| unbilledSpend | object | `{"alertMinPages":1000,"alertMinTokens":5000000,"alertRatio":1.5}` | The hourly check that billed usage keeps up with audited model and parser usage. |
| unbilledSpend.alertMinPages | int | `1000` | The fewest pages sent to an external parser in an hour before an account's parsing can alert |
| unbilledSpend.alertMinTokens | int | `5000000` | The fewest audited tokens in an hour before an account can alert |
| unbilledSpend.alertRatio | float | `1.5` | An account's hour alerts when its audited tokens exceed its billed tokens by this ratio and it audited more than the minimum |
| unifiedLoop | object | `{"taskKinds":"tool_carrying"}` | Operator kinds whose calls run on the unified loop (RunnerModel over /loop) instead of the annotate path, comma-separated. Accepted values: tool_carrying (operators with tools of their own), function_shaped (operators without), decorated (a node's judge, critic and decorator-bound runs). Empty runs every operator on the annotate path, which is the rollback (docs/operations/unified-loop.md). |
| uploads | object | `{"maxFileBytes":104857600,"maxFilePages":"","warnRatio":0.8}` | Per-file upload limits. Every path into the system holds a document to them: uploads, archive entries, S3 and website sync, and endpoint submissions. Workspaces may set lower limits, never higher ones |
| uploads.maxFileBytes | int | `104857600` | Largest single document, in bytes |
| uploads.maxFilePages | string | `""` | Most pages in a single PDF. Empty for no limit |
| uploads.warnRatio | float | `0.8` | The fraction of a limit above which the upload dialog warns |
| usageQuotas | object | `{"cacheSeconds":15,"counterRetentionDays":400,"dailyPageLimitDefault":"","monthlyPageLimitDefault":"","warnRatio":0.8}` | Usage quotas. Token quotas are set per AI provider by each workspace; page quotas default to these values for workspaces that set none |
| usageQuotas.cacheSeconds | int | `15` | Seconds a process trusts a quota reading before reading the counters again |
| usageQuotas.counterRetentionDays | int | `400` | Days of daily usage counters kept for the usage history |
| usageQuotas.dailyPageLimitDefault | string | `""` | Pages parsed per UTC day, for a workspace that sets no limit. Empty for no limit |
| usageQuotas.monthlyPageLimitDefault | string | `""` | Pages parsed per UTC month, for a workspace that sets no limit. Empty for no limit |
| usageQuotas.warnRatio | float | `0.8` | The share of a quota at which admins are warned |
| webTools | object | `{"auditResultMaxChars":8000,"cacheMaxBytes":16777216,"cacheMaxEntries":64,"enabled":true,"fetchAllowHttp":false,"fetchBlocklistExtra":[],"fetchExtractThreads":2,"fetchHostRateLimits":{},"fetchMaxBytes":5242880,"fetchMaxConcurrentPdf":2,"fetchMaxConcurrentPerHost":2,"fetchMaxRedirects":5,"fetchPdfMaxBytes":33554432,"fetchPdfMaxPages":50,"fetchRespectRobots":true,"fetchResultMaxChars":32000,"fetchRobotsCacheTtlSeconds":3600,"fetchRobotsTimeoutSeconds":5,"fetchTimeoutSeconds":45,"hostUserAgents":{},"maxConcurrentCalls":10,"privateEgressAllowlist":"","saveMetadataMaxChars":256,"savePagesEnabled":true,"saveTimeoutSeconds":10,"saveVersionScanLimit":25,"searchAccountDailyCap":5000,"searchBraveUrl":"https://api.search.brave.com/res/v1/web/search","searchDefaultResults":10,"searchMaxCallsPerInvocation":3,"searchMaxCallsPerTurn":5,"searchMaxResults":20,"searchRetryAttempts":2,"searchTimeoutSeconds":15,"userAgent":"RagnerockBot/1 (+https://ragnerock.com/bot)"}` | Web access: the ops kill switch plus the egress, size, and budget bounds for the web_search and web_fetch tools agents reach the open web with. |
| webTools.auditResultMaxChars | int | `8000` | Cap on the agent-visible text carried in a web tool's audit payload |
| webTools.cacheMaxBytes | int | `16777216` | Bytes held in the per-build web cache |
| webTools.cacheMaxEntries | int | `64` | Pages held in the per-build web cache |
| webTools.enabled | bool | `true` | Serve the web_search and web_fetch tools. Set to false to build neither anywhere, resolve every account to no web access, and refuse the configuration API. |
| webTools.fetchAllowHttp | bool | `false` | Accept plain http://. When false, http:// URLs are upgraded to https:// on the initial URL and every redirect hop, and public targets may use port 443 only. |
| webTools.fetchBlocklistExtra | list | `[]` | Extra hostnames, hostname suffixes, or CIDRs web_fetch may never reach, on top of this release's own Service names (seeded automatically). List the deployment's public hostnames and any service that trusts this cluster's egress address without a credential. |
| webTools.fetchExtractThreads | int | `2` | Threads in the dedicated extraction executor |
| webTools.fetchHostRateLimits | object | `{}` | Requests a second one process may start to a host, keyed by hostname or by a ".suffix" that also covers the bare domain (most specific wins; one key's hosts share its budget). For sites with a fleet-wide limit: SEC allows 10 a second from one client, so divide that (with headroom) by the API, worker and subtask-worker replicas, e.g. `{".sec.gov": 0.25}`. Empty: concurrency is the only per-host bound. |
| webTools.fetchMaxBytes | int | `5242880` | Decoded read cap for HTML, text, and JSON responses |
| webTools.fetchMaxConcurrentPdf | int | `2` | In-flight PDF downloads per process; times `fetchPdfMaxBytes` is the memory worst case the API and worker limits must cover |
| webTools.fetchMaxConcurrentPerHost | int | `2` | In-flight fetches per process per dialled host, page and robots alike |
| webTools.fetchMaxRedirects | int | `5` | Redirect hops followed, each re-validated and re-pinned |
| webTools.fetchPdfMaxBytes | int | `33554432` | Read cap for PDFs, which are read whole into memory |
| webTools.fetchPdfMaxPages | int | `50` | Pages of text layer extracted from one PDF |
| webTools.fetchRespectRobots | bool | `true` | Honor robots.txt allow and disallow rules per RFC 9309. Turn off only for intranets whose blanket Disallow targets public crawlers. |
| webTools.fetchResultMaxChars | int | `32000` | Markdown handed to the model per fetch call; it pages past this |
| webTools.fetchRobotsCacheTtlSeconds | int | `3600` | Process-level TTL for parsed and 4xx robots verdicts |
| webTools.fetchRobotsTimeoutSeconds | int | `5` | Timeout for one robots.txt request |
| webTools.fetchTimeoutSeconds | int | `45` | Wall clock for one fetch, extraction included |
| webTools.hostUserAgents | object | `{}` | User-Agent sent to particular hosts instead, keyed like `fetchHostRateLimits`. For sites that require a declared identity: SEC asks for "Company Name contact@company.com", e.g. `{".sec.gov": "Acme Research ops@acme.com"}`. Robots rules for those hosts are matched against that User-Agent's first word. |
| webTools.maxConcurrentCalls | int | `10` | Per-process limiter for all web calls, separate from `projectTools.maxConcurrentCalls`; also sizes the web client's connection pool |
| webTools.privateEgressAllowlist | string | `""` | Comma-separated hostnames, hostname suffixes (".corp.internal"), or CIDRs a MODEL-CHOSEN url may reach even though they resolve to private addresses, and which are exempt from the public-port rule. Empty means public only. Deliberately separate from `projectTools.privateEgressAllowlist`: that list is for URLs an editor typed, this one for URLs a search result suggested. |
| webTools.saveMetadataMaxChars | int | `256` | Truncation bound on a metadata value the page archive writes, chiefly the page title |
| webTools.savePagesEnabled | bool | `true` | File every page web_fetch reads as a document in the project's "Web pages" dataset. No parsing, chunking or embedding happens then: the page is visible and selectable, and a workflow run over it does the rest. False leaves web_fetch behaving exactly as it did before. |
| webTools.saveTimeoutSeconds | int | `10` | Wall clock for filing one fetched page. Nested inside `fetchTimeoutSeconds` and failing open, so a slow blob backend never costs the agent its page. |
| webTools.saveVersionScanLimit | int | `25` | Stored versions of one URL examined for a byte-for-byte match before a new document is created |
| webTools.searchAccountDailyCap | int | `5000` | Default billed searches per account per rolling day; an account administrator can override it per workspace |
| webTools.searchBraveUrl | string | `"https://api.search.brave.com/res/v1/web/search"` | Where the Brave adapter sends its query. Point it at a vendor proxy if this cluster reaches the provider through one; changing it changes where each workspace's search key is sent |
| webTools.searchDefaultResults | int | `10` | Search results returned when the model names no count |
| webTools.searchMaxCallsPerInvocation | int | `3` | Searches an operator may make per target document |
| webTools.searchMaxCallsPerTurn | int | `5` | Searches the notebook agent may make in one turn |
| webTools.searchMaxResults | int | `20` | Ceiling a model-supplied result count is clamped to |
| webTools.searchRetryAttempts | int | `2` | Retries on a 429 or 503 from the search provider, honoring Retry-After |
| webTools.searchTimeoutSeconds | int | `15` | Wall clock for one search call, retries included |
| webTools.userAgent | string | `"RagnerockBot/1 (+https://ragnerock.com/bot)"` | User-Agent the web tools send. Its product token is what robots.txt is matched against, and the URL must resolve to a page describing the bot. |
| workbench.debugSessionRetention | int | `20` | How many DebugSessions to keep per (workflow, user) |
| workbench.runResultMaxCharsPerNode | int | `4000` | Per-node cap when condensing a notebook sample run's debug steps for the agent, in characters |
| workbench.snapshotRetention | int | `10` | How many restore points to keep per workflow |
| worker.affinity | object | `{}` | Pod affinity rules (overrides `global.affinity`) |
| worker.annotations | object | `{}` | Annotations added to this workload's metadata (merged with `global.annotations`; per-service keys take precedence) |
| worker.autoscaling | object | `{"enabled":false,"maxReplicas":5,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80}` | Optional horizontal pod autoscaler. Requires CPU/memory requests to be set under `resources` for the targeted metrics to work. When enabled, `replicaCount` is ignored (the HPA manages the replica count). |
| worker.autoscaling.targetCPUUtilizationPercentage | int | `80` | Target average CPU utilization (% of requests). Set to null to disable. |
| worker.autoscaling.targetMemoryUtilizationPercentage | int | `80` | Target average memory utilization (% of requests). Set to null to disable. |
| worker.extraEnv | list | `[]` | Extra container environment variables (list of Kubernetes EnvVar specs, so `valueFrom` works). Rendered after the chart's own, so an entry here overrides a variable of the same name the chart sets |
| worker.image.name | string | `"worker"` |  |
| worker.image.tag | string | `""` |  |
| worker.podDisruptionBudget | object | `{"enabled":false,"maxUnavailable":null,"minAvailable":1}` | Optional pod disruption budget, keeping capacity available during voluntary disruptions (node drains, cluster upgrades). Set exactly one of `minAvailable`/`maxUnavailable`; the other must be null. Both accept an integer or a percentage string (e.g. `"50%"`). |
| worker.replicaCount | int | `1` |  |
| worker.resources | object | `{}` | Deployment resoruce contraints (i.e. requests/limits) |
| worker.service.port | int | `8080` |  |
| worker.service.type | string | `"ClusterIP"` |  |
| worker.serviceAccount.annotations | object | `{}` | Annotations to add to the created service account (e.g. for workload identity) |
| worker.serviceAccount.create | bool | `false` | Create a service account for this deployment's pods |
| worker.serviceAccount.name | string | `""` | Service account name to use; if empty and `create` is true a name is generated |
| worker.tolerations | list | `[]` | Pod tolerations (overrides `global.tolerations`) |
| worker.volumeMounts | list | `[]` | Container volume mounts (list of Kubernetes volumeMount specs) |
| worker.volumes | list | `[]` | Pod volumes to mount into the deployment (list of Kubernetes volume specs) |
| workers | object | `{"capacityRetryAfterSeconds":5,"capacityWaitSeconds":5,"chunkContextCallMaxAttempts":3,"chunkContextConcurrency":8,"chunkContextMaxAttempts":2,"chunkContextMaxWindowsPerDocument":400,"chunkContextPhaseBudgetSeconds":900,"chunkFurnitureMinPages":3,"chunkFurnitureMinShare":0.5,"chunkLeadinMaxTokens":48,"chunkThreadpoolSize":2,"codeSession":{"sweepBatchSize":200,"sweepEnabled":true,"sweepGraceHours":24,"sweepIntervalSeconds":3600,"ttlDays":30},"database":{"completionLockSlowMs":1000,"lockTimeoutSeconds":30,"maxOverflow":null,"poolHeadroom":5,"poolSize":null,"poolTimeout":10,"subtaskMaxOverflow":null,"subtaskPoolSize":null},"dbServiceMaxConnections":40,"dbThreadpoolSize":80,"maxChunkTokens":1500,"maxConcurrentRunAdvances":10,"maxConcurrentSpawns":5,"maxInstanceRequestConcurrency":"","minChunkTokens":64,"priorityReservedShare":0,"spawn":{"pageSize":1000,"planningStaleSeconds":900,"timeBudgetSeconds":300},"subtaskEnqueueStaleMinutes":15,"subtaskInsertChunkRows":5000,"tabularIngest":{"maxRowsPerSheet":100000,"odsMaxCellsPerSheet":10000000,"odsMaxContentBytes":104857600,"odsMaxTextCharsPerSheet":200000000,"rowInsertChunkBytes":8000000,"rowInsertChunkRows":1000,"rowRefsPageSize":10000}}` | Settings shared by the worker and subtask-worker deployments. Both run the same job-processing code, so they are tuned together. |
| workers.capacityRetryAfterSeconds | int | `5` | Retry-After sent with a shed, pool-exhausted, or lost-connection 503; the queue honours it as backoff, so a saturated instance gets a delayed redelivery rather than an immediate one that finds it just as full |
| workers.capacityWaitSeconds | float | `5` | Seconds a task waits for local capacity before it is deferred |
| workers.chunkContextCallMaxAttempts | int | `3` | How many times one chunk context call is tried before its window keeps only the breadcrumb. |
| workers.chunkContextConcurrency | int | `8` | How many windows of a document's chunks are sent to the fast model at once when chunk context is generated. |
| workers.chunkContextMaxAttempts | int | `2` | How many times one run may generate a document's chunk contexts, redeliveries included. Past it, chunks keep only their breadcrumb. |
| workers.chunkContextMaxWindowsPerDocument | int | `400` | How many windows of a document's chunks get context, the first in document order. |
| workers.chunkContextPhaseBudgetSeconds | int | `900` | Seconds a document's chunk context generation may take. Must stay under the 1800-second dispatch deadline. |
| workers.chunkFurnitureMinPages | int | `3` | The fewest pages a line repeated at the top or bottom of pages must appear on to count as a running header or footer, which is left out of chunks. |
| workers.chunkFurnitureMinShare | float | `0.5` | The share of a document's pages a repeated top or bottom line must appear on to count as a running header or footer. |
| workers.chunkLeadinMaxTokens | int | `48` | The longest text, in tokens, that attaches to a following table or list as its caption or unit line when a page is chunked. |
| workers.chunkThreadpoolSize | int | `2` | Threads for chunking parsed pages. Chunking is CPU work, so more threads than CPUs only adds contention |
| workers.codeSession | object | `{"sweepBatchSize":200,"sweepEnabled":true,"sweepGraceHours":24,"sweepIntervalSeconds":3600,"ttlDays":30}` | Periodic sweep of notebook sandbox session state: idle purge plus collection of state objects no session references any more. |
| workers.codeSession.sweepBatchSize | int | `200` | Idle sessions purged per sweep |
| workers.codeSession.sweepEnabled | bool | `true` | Run the session-state sweep. Off means no state cleanup at all, so objects accumulate until it is turned back on |
| workers.codeSession.sweepGraceHours | int | `24` | Age below which an unreferenced state object is left alone, protecting an in-flight load or save from collection mid-turn |
| workers.codeSession.sweepIntervalSeconds | int | `3600` | Seconds between sweeps |
| workers.codeSession.ttlDays | int | `30` | Days a session may go untouched before the sweep ends it |
| workers.database.completionLockSlowMs | int | `1000` | Milliseconds a subtask completion may wait on the job row's lock before warning |
| workers.database.lockTimeoutSeconds | int | `30` | Seconds a statement waits on a row lock before erroring |
| workers.database.maxOverflow | string | `nil` | Explicit overflow above the pool size. Falls back to `poolHeadroom` when null. |
| workers.database.poolHeadroom | int | `5` | Connections kept spare on top of the derived pool size, for non-request work |
| workers.database.poolSize | string | `nil` | Explicit connection pool size. Derived from the concurrency limits plus `poolHeadroom` when null, mirroring the worker's own in-process derivation. |
| workers.database.poolTimeout | int | `10` | Seconds a checkout waits for a free pooled connection |
| workers.database.subtaskMaxOverflow | string | `nil` | The subtask worker's own overflow; null falls back to `maxOverflow`. |
| workers.database.subtaskPoolSize | string | `nil` | The SUBTASK worker's own pool size, when it should differ from the plain worker's. Both deployments run one image and share this ConfigMap, but not the work: at concurrency 1 the plain worker never serves a subtask, so a pool sized for `maxConcurrentSubtasks` is one it holds open for nothing. Null falls back to `poolSize`. |
| workers.dbServiceMaxConnections | int | `40` | Concurrent HTTP connections to db-service, bounding the source |
| workers.dbThreadpoolSize | int | `80` | Threads serving blocking DB work off the event loop |
| workers.maxChunkTokens | int | `1500` | Preferred maximum tokens per chunk when a document is split for embedding. Chunks are also capped by the embedding provider's own limit, whichever is smaller. |
| workers.maxConcurrentRunAdvances | int | `10` | Concurrent run phase-advances a worker process may run |
| workers.maxConcurrentSpawns | int | `5` | Concurrent spawn continuations a worker process may run. A node whose subtasks take longer than `spawn.timeBudgetSeconds` to publish continues on a later delivery; those get their own pool so one large job's paging cannot queue behind every other job's phase advances. |
| workers.maxInstanceRequestConcurrency | string | `""` | Requests one pod is allowed to serve at once, as configured on the platform. Caps the derived DB pool at what can actually arrive; empty leaves the derivation to the concurrency semaphores alone |
| workers.minChunkTokens | int | `64` | Text and list blocks under this many tokens merge into a neighbour in the same section when a page is chunked. Clamped to a third of the chunk budget. |
| workers.priorityReservedShare | float | `0` | Share of each run and subtask concurrency gate kept for high-priority agents' runs, rounded up and never every slot. 0 keeps none: high-priority runs still have their own queues and the first free slot |
| workers.spawn.pageSize | int | `1000` | Subtasks published per page of a spawn |
| workers.spawn.planningStaleSeconds | int | `900` | Seconds a claimed-but-unfinished plan may sit before another delivery takes it over, so a planner that died cannot hang the node forever |
| workers.spawn.timeBudgetSeconds | int | `300` | Wall clock one spawn delivery may spend publishing before handing the rest to a continuation. Must stay well under the queue's dispatch deadline, or the delivery is killed mid-page instead of stopping cleanly. |
| workers.subtaskEnqueueStaleMinutes | int | `15` | Minutes after a subtask's publish past which reconciliation republishes it |
| workers.subtaskInsertChunkRows | int | `5000` | Subtask rows per multi-row INSERT when a plan is persisted. The plan still commits in one transaction; this bounds each statement in it. |
| workers.tabularIngest.maxRowsPerSheet | int | `100000` | Rows a single parsed sheet may hold before the parse fails explicitly |
| workers.tabularIngest.odsMaxCellsPerSheet | int | `10000000` | Cells one ODS sheet may expand to once repeat counts are expanded |
| workers.tabularIngest.odsMaxContentBytes | int | `104857600` | Uncompressed bytes an ODS file's content.xml may hold (the reader builds a full DOM of it before any row limit applies) |
| workers.tabularIngest.odsMaxTextCharsPerSheet | int | `200000000` | Characters of text one ODS sheet may expand to once repeat counts are expanded |
| workers.tabularIngest.rowInsertChunkBytes | int | `8000000` | Byte ceiling per tabular row-insert request (binds first on a wide sheet) |
| workers.tabularIngest.rowInsertChunkRows | int | `1000` | Rows per db-service insert request when ingesting a tabular document |
| workers.tabularIngest.rowRefsPageSize | int | `10000` | Tabular row references per enumeration page (db-service caps it at 10,000) |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
