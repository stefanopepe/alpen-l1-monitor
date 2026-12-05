# bridge-wallet-monitor v2

A watch-only Bitcoin wallet monitor for Alpen EE and OL. This first release implements the user's settled steps 1–2: correct Esplora inventory, an explicitly **naive** runway estimate, public text/JSON and Prometheus output, a 15-minute collector, authenticated manual refresh, and Vercel deployment configuration.

`PLAN.md` remains the detailed alert-system specification. Selector simulation, quantile confidence bounds, Grafana alerting and upstream drift monitoring are deferred. Version 2.1 adds the user-approved [time machine](docs/time-machine.md) to audit the existing runway formula. This remains Stage 0 observation, not the plan's M-1 alert milestone. See [scope and decisions](docs/decisions.md).

## Run locally

Use Node 24 and pnpm 11.25.0 (`corepack enable`).

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm smoke
cp -n .env.example .env
docker compose up -d --wait
pnpm migrate --init-network mainnet
pnpm dev
```

Fill a random, at least 32-character `CRON_SECRET` in `.env`; generate it privately with `openssl rand -hex 32`. Add `ALPEN_ESPLORA_TOKEN` as the password for the private provider's `alpen` Basic-auth username. Open `http://localhost:3000`: the latest stored status loads automatically, without a token. **Operator controls** contains the refresh-token field for manual collection. The page clears that token after use and does not persist it. Database and Esplora credentials stay server-side. `METRICS_BEARER_TOKENS` is no longer used.

Docker's trust authentication is strictly for this disposable, loopback-bound development setup. Production requires separate authenticated TLS database connections and least-privilege roles.

`pnpm smoke` launches the actual `pnpm dev` command on an ephemeral loopback port and checks HTTP routing, authentication, role separation and missing-storage responses. It generates temporary tokens in memory and deliberately disconnects storage; collection-to-read persistence is covered by `pnpm test test/collect-integration.test.ts`.

## Endpoints

| Endpoint | Authentication | Effect |
|---|---|---|
| `GET /api/status` | Public | Latest stored JSON with timestamps and stale flags |
| `GET /api/status?format=text` | Public | Human-readable inventory and naive runway |
| `GET /api/metrics` | Public | Prometheus text; liveness always emitted for both wallets |
| `GET /api/collect` | Cron secret | Periodic collection; successful slots deduplicated |
| `POST /api/refresh` | Cron secret | Collect immediately; bypasses slot dedupe, never the lease |
| `GET /api/collect?force=1` | Cron secret | CLI/cron equivalent of manual refresh |

Collection authentication uses `Authorization: Bearer <CRON_SECRET>` and rejects missing, incorrect or malformed credentials. Reading needs no authentication. Status and metrics responses retain `Cache-Control: private, no-store`, while their underlying versioned evidence is shared through Vercel Runtime Cache. Freshness is recalculated on each request. The time machine supports conditional ETag reads. Read endpoints use the read-only database URL and never call Esplora, RPC or the collector. A database failure returns 503; a stored stale snapshot stays readable and visibly stale.

## What is measured

- Both BIP84 chains are gap-scanned every collection (minimum 6, gap 20, ceiling 50, per wallet). The six supplied mainnet vectors and descriptor checksums are validated before collection.
- Inventory comes only from each used address's Esplora `/utxo` response. Confirmed P2WPKH/P2TR outputs **above** 546 sats are spendable. Outputs at or below 546 are stranded, including unconfirmed dust. Larger unconfirmed outputs are separate. Mempool-spent outputs are already absent in Esplora.
- Failed inventory scans never publish partial balances. Tip movement restarts inventory once. A discovery ceiling produces a lower-bound flag and suppresses runway. A provider restart never merges inventory across providers.
- Naive days = `spendable / (median observed settlement drain × settlements per day)`. Drain includes **commit fees + all reveal fees + newly stranded wallet outputs**. Deposits, consolidations and unrelated spends do not enter the sample. Cost uses the larger available 7-/30-day median; cadence uses the plan's running-max median inter-commit intervals and larger eligible 7-/30-day cadence.
- No measured cost, fee rate or cadence is hardcoded. Fewer than 30 complete settlements, incomplete history, missing cadence or incomplete discovery produce `null` with a reason. A fully discovered zero-spendable wallet reports zero days without needing fee history. Replay reports empirical error percentiles; there are no calibrated confidence guarantees or alert thresholds.
- The first run may hit its history budget. It still stores inventory and traversal progress. Later collections resume paging and reveal linking until the 30-day window is covered. Live collection and offline replay share scan orchestration and the pure snapshot computation.
- Once the collector holds its lease, it attempts free mempool recommendation and projected-block requests concurrently, each with a five-second timeout. Failures are independent and informational. Quotes, optional pressure snapshots and compact issued forecasts live in the existing 90-day run records; old snapshots remain readable.

Mainnet selects the private Alpen Esplora using HTTP Basic authentication, with Blockstream and mempool as public failovers. Put the password/token in `ALPEN_ESPLORA_TOKEN` in the local `.env` for local collection and in a Vercel Production Secret for cloud collection; see the [deployment runbook](docs/deployment.md). A public-primary configuration is allowed only for Stage 0 and is explicitly labelled in text, JSON and metrics. Alchemy is optional **RPC-only** (`src/chain/rpc.ts`); it is never a wallet data source and is not needed for this release.

The report includes the [most recent OL epoch and EE DA update posted to L1](docs/l1-epoch.md), decoded using the supported Alpen posting formats. The header shows the latest posted Strata epoch; EE and OL show their covered blocks, publication fees, fee trends and next estimated transaction confirmation. Transaction IDs live in the dashboard's collapsed details. The JSON API retains the independent EE update sequence and chunk count.

Report timestamps include UTC and the browser's timezone. Text clients can request `/api/status?format=text&timezone=Asia%2FNicosia`; the default is UTC. Publication fee rates are `4 × total commit/reveal fees / total weight`. Trends use an arithmetic average of complete publication rates in the preceding 24 hours/seven days, anchored to the latest publication's completion, excluding that publication and later completions. `publicationReport.nextExpectedAt` is Unix seconds: last observed commit plus the median commit interval in the configured history window. It estimates confirmation, not submission; overdue dates are retained.

The Bitcoin block fee is the median of actual non-coinbase transaction fee rates (`fee / ceil(vsize)`), with each transaction weighted equally. The collector validates mempool block summaries against transaction counts and total fees; it does not treat mempool's `extras.medianFee`, which can include unused capacity or preliminary integer statistics, as fees paid. The 24-hour minimum, maximum and arithmetic average use those per-block medians, counted once per height. Newer observations replace earlier forks; verified fees survive a failed retry for the same block hash. Coinbase-only blocks have no fee sample, while genuine zero-fee transactions remain valid. Legacy observations and failed summaries are excluded and coverage is labelled partial until sufficient corrected evidence is collected. Positive rates below display precision appear as `<0.01` sat/vB.

Mempool recommendation averages weight saved quotes by observed duration, cap carry-forward at 30 minutes and stop at failed observations. The report displays covered hours rather than filling collection outages. All reads use stored, network-scoped evidence; new publication summaries appear after a successful collection on this version. No database migration is needed.

## Time machine

```sh
pnpm replay fetch --network mainnet --archive .local/replay/mainnet
pnpm replay run --archive .local/replay/mainnet --out .local/replay/audit-mainnet
# Capture new finalized blocks/deposits and rebuild the same report.
pnpm replay refresh --network mainnet --archive .local/replay/mainnet --out .local/replay/audit-mainnet
pnpm replay report --out .local/replay/audit-mainnet
```

Open `.local/replay/audit-mainnet/report.html` in a current browser. Fetch uses authenticated Alpen, respects request pacing, resumes interrupted work and extends completed archives to a newer finalized block. Refresh combines fetch, replay and report generation; earlier seals remain reproducible by digest. The report opens at the latest captured balance and displays funding amounts. It is a saved audit, updated by the CLI; the live collector continues its existing 15-minute schedule. Run and report are offline and need no database credentials. Defaults are both wallets, the latest 90 days after a 30-day warm-up, and every block. All local evidence is ignored by Git.

Operator controls links to the hosted [fee analysis time machine](https://ee-ol-wallet-monitor.vercel.app/time-machine.html). Both deployments show explicitly labelled **mainnet analysis**. The hosted page reads the monitor's current observations every five minutes while visible; collection runs every 15 minutes. An authenticated hourly Vercel job refreshes the seasonal fee study from mempool history and stored pressure observations. Current wallet estimates expire at the monitor's configured freshness threshold (55 minutes); current fee estimates expire after two hours or when fee history is over three hours old. Stale pressure corrections are hidden independently.

The balance chart uses Apache ECharts with a built-in full-history overview navigator: drag its handles to resize the date range, drag the selected window to pan, or use Ctrl + wheel/pinch zoom. The chart’s reset control restores the default view. Confirmed transactions appear as clickable markers; a block chooser separates overlapping commits/reveals, and the transaction list can be filtered by type. The inspector shows exact transaction vsize (`ceil(weight/4)`), sats paid, sat/vB and related package totals. Fee comparisons identify the reference type and rate: a recorded same-block transaction median when available, otherwise a coarse period benchmark with an explicit missing-block-median notice. A period comparison cannot establish the transaction's position in its own block. Missing and integer-quantized zero benchmarks leave the comparison unavailable. Being above either reference does not establish overpayment, avoidable fees or a guaranteed confirmation price.

The original replay and wallet backtests stay bundled in `reports/mainnet-time-machine.html.gz`, with their original coverage dates. Later wallet dates use collected samples: hourly observations for 14 days and retained daily observations afterward. Only the current runway model is recorded by the collector; alternative averages are explicitly unavailable for those samples. Reads use the read-only database role. See [deployment and recovery](docs/deployment.md#continuously-updated-time-machine).

The first real archive contains 1,266 transactions and 17,340 block headers in **19.8 MB**. A full 25,906-snapshot audit occupies about **92 MB**, including the portable HTML report. See the [command guide, methodology, limitations and measured findings](docs/time-machine.md).

## Seasonal fee experiment

`pnpm fees fetch`, `pnpm fees observe` and `pnpm fees run --observations .local/fees/observations.json` build `.local/fees/study/report.html`: four-year daily/weekly seasonality, recent fee levels, optional projected-block pressure, and walk-forward 1/3/5/7-day p50/p90 evaluation. Attach it with `pnpm replay report --out .local/replay/audit-mainnet --fees-study .local/fees/study/study.json`.

This forecasts a network block-median fee benchmark. EE sizes and operational runway remain separate; initial p90 coverage is below 90%. See [options, commands, methodology and measured results](docs/seasonal-fees.md).

The [runway estimator improvement brief](docs/brief/runway-estimator-evolution.md) defines the next priorities, operator experience and acceptance criteria.

## Verification and deployment

Production follows release tags (`vMAJOR.MINOR.PATCH`), each matching `package.json`'s version. Pushing a tag runs validation, database migrations and deployment to the existing Vercel project. Pushing or merging `main` does not deploy. Complete the one-time [GitHub release setup](docs/deployment.md#3-release-tags-and-deployment) before pushing the first tag.

The same monitor and consolidation pages support a separate public Signet deployment, with purple accents, a persistent **Testnet · Signet** banner and network-labelled PSBT downloads. The Signet profile uses the operator's Sparrow descriptors, externally observed receive/change vectors and the Alpen Signet indexer. Mainnet keeps its existing colors. Preview the interface with synthetic wallets using `NETWORK=signet STAGING_PREVIEW=demo pnpm dev`; for live local collection use the separate `.env.testnet` file. See [testnet setup](docs/deployment.md#separate-testnet-deployment) and [live verification and provider limits](docs/signet-verification.md).

`pnpm check` runs strict type checking, config/vector validation, lint, import-boundary checks and focused tests. SQL tests run in embedded Postgres (PGlite) without credentials; CI also runs them against Postgres 17 through transaction-mode PgBouncer. `pnpm inspect --resume` performs a real read-only scan, preserving progress under gitignored `.local/inspection`; it never touches the database. `node --env-file-if-exists=.env --import tsx scripts/provider-conformance.ts` independently cross-checks `/utxo` totals against aggregate arithmetic offline, using the saved inspection address set. Aggregate arithmetic never enters the collector. `pnpm collect --force` uses the production collector and configured write database.

For a local EE Signet history/inventory export that avoids the provider's `/utxo` cap:

```sh
node --import tsx scripts/export-wallet.ts --network signet --wallet ee --out .local/exports/signet-ee
```

This command contacts only the configured indexer, with a maximum of two requests per second and cached history pages for resume. It scans the configured receive/change range, reconstructs explicit outpoints from complete confirmed transaction history, and reconciles every address's funded/spent counts and sums. It saves JSON inventory and addresses, JSONL transactions and historical outputs, raw response evidence and a manifest locally. It neither invokes Vercel nor connects to a database. Mempool spends/outputs are excluded and must be checked before using the inventory to spend. This local export does not change the deployed collector.

To verify eligible dust outputs again and export unsigned PSBT drafts locally, run `node --import tsx scripts/export-local-psbt.ts .local/exports/signet-ee`. It checks the export digest, rechecks live inputs directly, obtains the configured network's current economy fee, and splits large inventories into at most 1,000 inputs per file. Working-capital outputs are excluded. Review the drafts in the signing wallet; the command never signs or broadcasts.

To seed the matching database from the local export, use `NETWORK=signet node --import tsx scripts/import-wallet-export.ts .local/exports/signet-ee --prepare`, then `node --env-file=.env.testnet --import tsx scripts/import-wallet-export.ts .local/exports/signet-ee --write`. The write command verifies the network/wallet identity, acquires the collector lease, refreshes inventory and history heads locally, and atomically stores that wallet's current state. It preserves a local pre-import snapshot and records the source digest in the run. An active collector causes it to stop without replacing state; retry after the collector finishes.

Database history stores witness item counts used for classification, with full witness bytes retained in local exports. If a provider caps an address's UTXO list, collection can reuse that provider's previously verified inventory only after unchanged confirmed counts, empty mempool counts, and a canonical previous block establish that the address has had no activity. New activity or a changed block fails closed and still requires a complete inventory refresh.

[Deployment runbook](docs/deployment.md) covers Vercel, Neon, secrets, migrations, role grants, smoke checks and cron verification. [Release verification](docs/release-verification.md) records what was actually tested. [Open questions](docs/open-questions.md) separates current setup blockers from later plan gates.


The unreleased [fee observation and evaluation hardening](docs/seasonal-fees.md#observation-and-evaluation-hardening-local-iteration) adds durable provider/block observations, frozen held-out plans (`pnpm fees freeze`), training-only pressure comparisons (`pnpm fees tune`), calibration diagnostics and historical fee snapshots in replay. Wallet runway remains unchanged; migration/deployment is a separate release step.

The network selector links to the deployed mainnet and public Signet monitors. Bitcoin transaction links use the network of the displayed evidence; the time machine remains a labelled mainnet archive on either host. Homepage transaction details identify each wallet’s latest completed publication, including its EE update or OL epoch, Bitcoin posting block, and completion time.

Pending EE blobs show observed confirmed bytes and virtual size, plus estimates for unrevealed payload, payload vB, total commit/reveal vB including overhead, remaining reveal cost and full-package cost at the current high-priority fee quote. Size estimates use median per-chunk sizes from up to 20 preceding complete decoded publications. Completion estimates require at least three preceding packages; missed estimates remain overdue. Incomplete history suppresses estimates, and stale wallets or fee quotes suppress current costs. Old snapshots acquire pending details on the next collection. These observations cover started publications, not the sequencer’s private queue.

Time-machine commit and reveal colors compare their fees with the recorded same-block median, falling back to the historical period average of block medians. Colors distinguish below, near (within 10%, widened for quantized history), above, and unavailable. Commit markers use a relative logarithmic scale within the visible range below 48 hours, with full size contrast at 24 hours. Numeric vB labels appear when spacing allows; equal-sized commits remain equal. Wider ranges and crowded neighbors use compact markers. Same-block markers aggregate transaction fees and sizes.
