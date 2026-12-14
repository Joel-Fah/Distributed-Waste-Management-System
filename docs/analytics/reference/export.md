# Heatmap and PDF export (Feature 47)

**Service:** `analytics` · **Owner (IMP):** Joel-Fah · **Status:** draft (contract only; the service code is not written yet)

!!! tip "TL;DR"
    **Heatmap and PDF export** lets a supervisor do two things: see on a map where waste piles up most (the redder the area, the more waste), and get a ready-to-print PDF report for a chosen period. The report takes a little time to prepare, so the system builds it in the background and you download it when it is ready. Each person only sees the data of their own district. This page explains how the feature is meant to work; it is not built yet.

## Purpose

Lets a supervisor see where waste is concentrated and take it away as a document. It offers a weighted heatmap layer for the map, and an asynchronous PDF report (summary, time series, heatmap) for a district and a period.

## Where it fits

```mermaid
flowchart LR
  Client --> Gateway --> Export["analytics: export"]
  Export --> Volume["analytics: volume (Feature 45)"]
  Volume --> ReadModel[("Read model")]
  Locations["locations (Feature 18)"] -->|"GET /reports?updated_since="| ReadModel
```

The export module reads figures only through the Feature 45 endpoints (`/volume/summary`, `/volume/timeseries`, `/volume/areas`); it never reads another service's tables. Colours come from the published palette (Feature 25), not from this code.

## API

The contract is `docs/api/analytics-export.yaml` (OpenAPI 3.1), shown below. It references `analytics.yaml` of Feature 45 ([#149](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/149)), so the two files must stay in the same folder.

!!! warning "Resolver error in the viewer is expected for now"
    Until #149 is merged, `analytics.yaml` is not published, and the viewer shows `Resolver error at bearerAuth.$ref ... Could not resolve reference`. It is not a mistake in the contract; the screenshot below shows the view with both files present.

<swagger-ui src="../../api/analytics-export.yaml"/>

The contract as rendered with both files present (contract 0.2.0):

![Swagger UI showing the Feature 47 contract: the description, the four operations under Export (GET heatmap, POST reports, GET report status, GET download) and the schemas HeatmapProperties, Heatmap, ReportSection, ExportRequest and ExportJob.](../assets/export-contract-swagger.png)

| Method and path | What it does |
|---|---|
| `GET /api/v1/analytics/export/heatmap` | Weighted points for a heatmap layer |
| `POST /api/v1/analytics/export/reports` | Starts a PDF report job (`Idempotency-Key` header); answers `202` |
| `GET /api/v1/analytics/export/reports/{job_id}` | Job status: `queued`, `running`, `succeeded`, `failed`, `expired` |
| `GET /api/v1/analytics/export/reports/{job_id}/download` | The finished PDF |

**Heatmap weight.** Each location scores by its amount bucket at the end of the period: `empty` 0, `low` 1, `moderate` 2, `high` 3, `overflow` 4, `unknown` (stale) 0. A cell's raw score is the sum of its locations' scores; `weight` is the raw score divided by the largest raw score among the returned cells, so it is between 0 and 1 (all 0 if the largest is 0). With `weighting=count`, the raw score is the number of locations. The path prefix is under discussion in [#293](https://github.com/sas-bergson/Distributed-Waste-Management-System/issues/293).

**Behaviour the spec cannot show**

- A report job pins one snapshot: all sections use the same `as_of`, so the numbers match. The job calls `summary` once, then passes the returned `data_as_of` as `as_of` to `timeseries` and `areas`.
- Creating a job twice with the same `Idempotency-Key` and the same body returns the same job; the key is remembered for 24 hours. A different body with the same key gives `409`.
- A tenant can have at most 2 active jobs; a third gets `429` with `Retry-After`.
- Rate limits per caller, enforced by the gateway: 30 requests per minute for `heatmap` and `download`, 10 for creating a job, 60 for polling.
- Every response carries `X-Request-Id`, and every error body carries the same value as `request_id`. Quote it when reporting a problem.

## Data model

Not decided yet. A job needs a record (id, tenant, requester, parameters, status, snapshot, file reference, timestamps) and its file must not live only on one replica's disk, because the service runs as several replicas. Where the file is kept will be recorded in the Feature 47 ADR.

## Configuration

Not implemented yet. The provisional values below will become settings:

| Setting | Provisional value | Meaning |
|---|---|---|
| Active jobs per tenant | 2 | Third request gets `429` |
| File retention | 24 hours | After this the download answers `410` |
| Maximum file size | 20 MB | Larger reports fail with `EXPORT_TOO_LARGE` |

## Errors

| Code | HTTP status | When |
|---|---|---|
| `IDEMPOTENCY_KEY_REUSED` | 409 | Same key, different request body |
| `TOO_MANY_JOBS` | 429 | The tenant already has 2 active jobs |
| `JOB_NOT_FOUND` | 404 | No such job, or it belongs to another user or tenant |
| `JOB_NOT_READY` | 409 | The job has no file yet, or it failed |
| `JOB_EXPIRED` | 410 | The file was removed after its retention period |
| `READ_MODEL_NOT_READY` | 503 | The analytics read model has not finished its first poll (defined in `analytics.yaml`) |

A failed job reports `RENDER_FAILED`, `UPSTREAM_UNAVAILABLE` or `EXPORT_TOO_LARGE` in its status. Every error uses the `error` envelope with a `request_id`.

## Run and test locally

Nothing to run yet: this page covers the contract. To check the contract, validate it together with `analytics.yaml` (for example with `openapi-spec-validator`).

## Limits and known gaps

- The five codes above are not in the `ErrorEnvelope` enum of `analytics.yaml` yet; they are added when the two files are merged into one spec ([#149](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/149) review).
- The limits above are provisional and to be confirmed in review of [#198](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/198).
- The service-to-service login for the data feed is not decided ([#250](https://github.com/sas-bergson/Distributed-Waste-Management-System/issues/250)).
- The PDF library and the storage for generated files are not chosen yet.

## Related

- Contract: `docs/api/analytics-export.yaml` ([#198](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/198))
- Feature 45 volume contract and service: [#149](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/149)
- Claim and data-feed discussion: [#195](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/195), [#196](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/196)
