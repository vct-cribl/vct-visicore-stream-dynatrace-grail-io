# VisiCore - Dynatrace Grail

## About this Pack

Runs DQL queries on Dynatrace Grail and sends every record as one event: logs, business events, spans and audit events.
Any DQL query that returns records with a time works. Add it as one line.

For metrics, use the [Dynatrace Metrics Pack][metrics]. For problems, vulnerabilities and lists such as hosts, use the
[Dynatrace Environment Pack][environment].

**This version is tested against a mock of the API, not yet against a live Dynatrace.**

## Installation

You need Cribl Stream 4.21.0 or later. Use 4.21.2 if you can: it fixes a bug that made a Destination's persistent queue
send some events twice.

1. In Cribl, open **Processing > Packs** and add the Pack.
2. In the Pack, open **Knowledge > Variables** and set the two variables below.
3. Commit and deploy.

| Variable | Value |
| --- | --- |
| `vct_dynatrace_url` | `https://{env}.apps.dynatrace.com/platform/storage/query/v1` |
| `vct_dynatrace_token` | A [platform token][token]. Classic and personal tokens do not work here |

Keep the token in the variable. Cribl encrypts it there. It needs `storage:buckets:read` and the scope of each table you
query, such as `storage:logs:read`, `storage:bizevents:read`, `storage:spans:read` and `storage:system:read`. The user
who owns the token needs the same permissions.

## Usage

### 1. Pick the queries

**Queries cost money.** Dynatrace charges for the data that a query reads. Collect only what you need, and filter on a
bucket if you can.

1. In the Pack, open **Sources > Collectors > REST** and open `vct_in_dynatrace_grail_query`.
2. In **Discover result**, delete the lines you do not want.
3. Do a **Preview** run, then turn on the schedule.

| `id` | Collects |
| --- | --- |
| `logs` | Every log record |
| `bizevents` | Business events |
| `spans` | Spans of distributed traces, by their start time |
| `audit` | Audit events |

The `datatype` of an event is `dynatrace:` and the `id`, such as `dynatrace:logs`.

### 2. Add your own query

Each query is one line in **Discover result**:

```json
{ "id": "errors", "time": "timestamp", "query": "fetch logs | filter loglevel == \"ERROR\"" }
```

| Key | Meaning |
| --- | --- |
| `id` | Any name. It is the end of the `datatype`, and the name under which Cribl remembers the last run |
| `time` | The field with the time of a record |
| `query` | The DQL query. Leave out the time range, `sort` and `limit`. The Collector adds them |

When you change a query, give it a new `id`. The old `id` still remembers its last run.

### If you use Splunk

Splunk stores data in an `index` and labels it with a `sourcetype`. The Pack leaves both out by default. To add them,
set `vct_enable_splunk_fields` to `true`, and the index in `vct_index_dynatrace_grail`. The `sourcetype` is then the
same as the `datatype`.

## How it avoids duplicates and gaps

- Every run reads one window. The next window starts exactly where the last one ended.
- The window ends 5 minutes behind the clock, so that late records have time to arrive.
- If a query fails or takes longer than 60 seconds, the next run reads that window again.
- One run returns at most 20,000 records for each query. If there are more, the next run goes on after the last one.
  If that happens on most runs, raise `vct_dynatrace_max_records`, or split the query into two lines.
- Collection starts with the first run that succeeds. It does not go back for a failed first run.
- After a long outage, one run goes back at most 24 hours. Change this with `vct_dynatrace_max_catchup_seconds`.

**Keep these settings if you clone the Collector:** max concurrent runs `1`, skippable on, resume missed runs off, and
disable time filter on.

To collect less often, change the cron schedule and *Earliest* together. *Earliest* is the interval plus 5 minutes: for
every 15 minutes, use `*/15 * * * *` and `-20m@m`.

Dynatrace says that this API is not made for large exports. For all logs of a large environment, send them to Cribl
before they reach Dynatrace.

## Sample events

The sample is made up. It holds one result of each query, as results look after the Event Breaker. The Pipeline needs
the fields that a Collector adds, so do not use it in a Datagen Source.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.1.0 - 2026-12-23

- Initial release

## Authors

- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in this repository.

## License

This Pack uses the following license: [Apache 2.0](LICENSE).

[metrics]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-metrics-v2-io
[environment]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-environment-v2-io
[token]: https://docs.dynatrace.com/latest/administer/tokens-and-oauth-clients/platform-tokens
[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
