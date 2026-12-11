# Argos Sentinel data archive

Append-only archive written by `archive_data.py` in [argos-sentinel](https://github.com/Whittford-inc/argos-sentinel).

- `data/YYYY/MM/DD/<source>.jsonl.gz` — new records first seen that day, one JSON object per line (`_a` = archived time, UTC). Past days are never rewritten.
- `manifest.json` — every shard with its date, source and size. Read this first; fetch only the days you need.
- Records are published by their original sources (headlines, links, dates). Verify before relying on them.
- When this repo nears 1 GB, start `argos-data-YYYY` and point `ARGOS_DATA_REPO` at it; the manifest of the old one stays as it is.

Read a shard: `python -c "import gzip,json,sys;[print(json.loads(l)) for l in gzip.open(sys.argv[1],'rt')]" data/2026/12/10/cyber_rss.jsonl.gz`
