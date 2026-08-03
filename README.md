# Access Log Analysis: MapReduce from Scratch + Pandas

A small data engineering project that implements the **MapReduce** programming
model from scratch — following the original
[Google paper (Dean & Ghemawat, OSDI 2004)](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) —
to process a web server access log, then compares that approach against a
**pandas**-based pipeline that adds data cleaning and bot-vs-human traffic
classification, with results visualized in **matplotlib**.

## Why this project

Most tutorials treat MapReduce as an abstract diagram. This project implements
the three phases as actual, separate functions operating on real (synthetic)
log data, to make the mental model concrete: what each phase is responsible
for, why the split exists, and where the approach breaks down compared to
using a purpose-built tool like pandas.

## What it demonstrates

- **Distributed systems fundamentals**: manual implementation of `map`,
  `shuffle`, and `reduce` phases, including explicit input splitting to
  mirror how a real MapReduce job partitions data across workers.
- **Data cleaning / validation**: regex-based log parsing, type coercion
  with pandas (`pd.to_datetime`, `pd.to_numeric`), and handling of malformed
  records — including a discrepancy between the regex-based pipeline and the
  pandas pipeline that surfaces an important lesson about validation depth
  (see [Notes](#notes-on-the-two-pipelines) below).
- **Applied data analysis**: bot vs. human traffic classification via
  user-agent signatures, hourly/daily traffic patterns, and HTTP status
  code distribution.
- **Data visualization**: charts built with matplotlib (bar, pie, line)
  to communicate findings clearly.

## Tech stack

- Python 3
- pandas
- matplotlib
- Jupyter Notebook

## Project structure

```
access_log_mapreduce/
├── access_log.log                  # synthetic access log (Apache Combined Log Format)
└── access_log_mapreduce.ipynb      # notebook: generation, MapReduce, pandas, charts
```

## How it works

1. **Log generation** — a synthetic access log is generated in Apache
   Combined Log Format, mixing realistic human traffic (weighted by page
   popularity, concentrated in business/evening hours) with known bot
   user-agents (search engine crawlers, SEO tools, scripts), plus a small
   percentage of intentionally malformed lines to exercise the cleaning step.

2. **MapReduce (manual implementation)**
   - `map_phase`: parses each log line with a regex and emits `(page, 1)`
     pairs.
   - `shuffle_phase`: groups all intermediate pairs by key (page) — the step
     that, on a real cluster, would involve network transfer between worker
     machines.
   - `reduce_phase`: sums the values for each key, producing the final
     per-page access count.

3. **Pandas pipeline**
   - Parses the same log into a DataFrame, converts types (timestamps,
     status codes), and drops invalid records.
   - Classifies each request as bot or human based on user-agent signatures.
   - Aggregates by page, hour, day, and status code.

4. **Visualization** — matplotlib charts for top pages, bot vs. human
   incidence, and hourly traffic patterns.

## Sample results

On a 20,000-line synthetic log:

| Metric | Value |
|---|---|
| Valid records processed | ~20,000 |
| Most visited page | `/` |
| Human traffic | ~85% |
| Bot traffic | ~15% |
| Peak human traffic window | 17:00–19:00 UTC |

## Notes on the two pipelines

The MapReduce and pandas implementations don't always agree on the exact
record count, and that's intentional to leave in. The regex used in the
MapReduce phase only checks that *something* is present inside the log's
timestamp brackets — it doesn't validate that it's a real date. Pandas,
when converting that same field to `datetime`, rejects malformed values.
This small discrepancy is a useful, realistic example of the difference
between **shallow validation** (format matching) and **semantic validation**
(type parsing) in a data pipeline — the kind of gap that shows up in
production systems too.

## Limitations

Bot detection here is signature-based (matching known crawler/script
user-agents) and intentionally simple. It reliably catches well-behaved
bots that identify themselves, but not malicious bots that spoof a normal
browser's user-agent — a more robust approach would need additional signals
(request cadence, IP/ASN reputation, behavioral patterns).

## Author

Pedro Nogueira de Moraes Neto — Backend Developer & Data Analytics.
