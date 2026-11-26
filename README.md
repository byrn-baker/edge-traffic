# Edge Traffic

A starter repo for an experiment: two runs of a coding agent build the same app from the same prompt, and I compare the results.

- Run A: one prompt, maximum effort, no extra workflow.
- Run B: medium effort, using [Matt Pocock's skills](https://github.com/mattpocock/skills) (`/grill-with-docs`) and a workflow that draws on [GitHub Spec Kit](https://github.com/github/spec-kit).

The app shows traffic going in and out of a home firewall, built from flow records, and where on the internet it goes: by network (ASN), country and US state, and on a map.

## Fixtures

`fixtures/flows.jsonl` holds 1,200 flow records from a real firewall, covering five hours. The addresses are anonymised:

- The firewall's WAN address is replaced with `203.0.113.1` (a documentation range).
- LAN addresses are replaced with `10.20.0.x`.
- Each remote address is moved to another address inside the same DB-IP ASN, country and city ranges, so lookups give the same answers as the original would have.
- Timestamps are shifted so the latest record is `2026-11-25T18:00:00Z`.

The WAN interface index in the fixtures is `15`. Numbers arrive as strings, as they do from the live source.

`fixtures/geo/` holds small extracts of the DB-IP Lite databases that cover every remote address in the fixtures, so tests can run offline without the full files. See `fixtures/geo/README.md` for the licence.

## Settings

Copy `.env.example` to `.env` and fill it in. `.env` is ignored by git; never commit it.

| Setting | Meaning |
| --- | --- |
| `GRAFANA_URL` | Base URL of the Grafana instance that fronts the flow data |
| `GRAFANA_TOKEN` | Service account token; stays on the server |
| `FLOW_DATASOURCE_UID` | UID of the flow data source |
| `WAN_IF_INDEX` | Interface index of the WAN port (`15` in the fixtures) |
| `GEO_DB_DIR` | Folder holding the full DB-IP Lite files |
