# PI Web API Performance Metrics — UFL Connector Config

UFL (Universal File/Stream Loading) connector configuration files for collecting [PI Web API](https://docs.aveva.com/bundle/pi-web-api) performance metrics and storing them as PI tags.

Four independent `.ini` files each target a different section of the PI Web API system status endpoint (`/piwebapi/system/diagnostics`). Each file can be deployed individually — collect only what you need.

---

## Files

| File | Source endpoint section | Tags created |
|---|---|---|
| `piwebapi_status.ini` | `ServerTime`, `UpTimeInMinutes` | `PIWebAPI.UpTimeInMinutes` |
| `piwebapi_environment.ini` | `Process\Processor`, `Process\Memory` | CPU %, Private/Virtual/WorkingSet bytes |
| `piwebapi_requests.ini` | `Requests{}` — per-method/endpoint stats | Request totals and avg time-to-first-byte (configurable) |
| `piwebapi_omf.ini` | `Plugins{} → OMF` — per-server OMF counts | Counts per OMF destination server |

All tags are created under the `PIWebAPI.` prefix by default.

---

## Prerequisites

- PI Connector for UFL (any recent version)
- PI Web API 2019 SP1 or later (diagnostics endpoint required)
- A PI Data Archive the connector can write to
- A service account with permission to query `/piwebapi/system/diagnostics` (Basic or Kerberos)

---

## Quick Start

### 1. Configure the UFL data source

In the PI Connector for UFL admin page, create a new **REST** data source pointing at the PI Web API diagnostics endpoint:

```
https://<your-pi-web-api-server>/piwebapi/system/diagnostics
```

Set the polling interval to match your desired collection frequency (e.g. 60 seconds).

### 2. Copy the `.ini` files

Place whichever `.ini` files you want to use in the UFL connector's config directory, typically:

```
C:\ProgramData\OSIsoft\Connectors\UFL\config\
```

### 3. Associate each `.ini` with the data source

In the UFL connector configuration, map each `.ini` file to the data source. Each `.ini` is a self-contained message parser — you can run all four against the same REST endpoint, or a subset.

### 4. Pre-create the PI tags

The `StoreEvent` calls in each config write directly to named PI tags. Those tags must exist on the PI Data Archive before data will store. See [Tag naming](#tag-naming) below for the full list, or let the first poll fail and use the connector log to identify which tags are missing.

> **Tip:** The AVEVA PI Builder or a bulk tag creation script can be used to create all tags at once. All tags are Float64 point type except timestamps.

---

## Tag Naming

All tags share the `PIWebAPI.` prefix (configurable via the `TAGPREFIX` field at the top of each `.ini`).

### `piwebapi_status.ini`

```
PIWebAPI.UpTimeInMinutes
```

### `piwebapi_environment.ini`

```
PIWebAPI.Process_Processor_PercentUsed
PIWebAPI.Process_Memory_PrivateBytes
PIWebAPI.Process_Memory_VirtualBytes
PIWebAPI.Process_Memory_WorkingSetBytes
```

### `piwebapi_omf.ini`

Tag names are dynamically generated per OMF destination server and metric name:

```
PIWebAPI.OMF_<ServerName>_<MetricName>
```

For example, if you have a PI Data Archive named `MYPISERVER`:

```
PIWebAPI.OMF_MYPISERVER_<MetricName>
```

The server name portion is derived from the `PIServers[...]` key in the OMF plugin response — square brackets and path separators are replaced with dots.

### `piwebapi_requests.ini`

Tag names are built from HTTP method and request path, e.g.:

```
PIWebAPI.GET_streams_{webid}_value_Total
PIWebAPI.GET_streams_{webid}_value_AvgTimeToFirstByte
```

The `{}` wildcards and special characters are cleaned from the path as part of tag construction.

---

## Configuration Options (`piwebapi_requests.ini`)

The requests parser has five boolean flags near the top of the `[Data]` section that control which metrics are stored:

```ini
ENABLECOUNTS="FALSE"     ; Per-status-code call counts
ENABLEUSERS="FALSE"      ; Per-user call counts
ENABLECODES="FALSE"      ; Per-HTTP-status-code counts
ENABLETOTAL="TRUE"       ; Total request count per method/endpoint
ENABLEAVGTIME="TRUE"     ; Average time-to-first-byte per method/endpoint
```

Set any of these to `"TRUE"` to enable collection. Note that `ENABLECOUNTS`, `ENABLEUSERS`, and `ENABLECODES` can generate a large number of tags depending on how many endpoints and users are active — start with just `ENABLETOTAL` and `ENABLEAVGTIME`.

---

## Timestamp Handling

All four parsers correctly handle ISO 8601 timestamps with UTC (`Z`) or explicit UTC offset (`+hh:mm` / `-hh:mm`) suffixes, converting all timestamps to UTC before storing.

---

## Customising the Tag Prefix

Each file sets `TAGPREFIX="PIWebAPI."` near the top of the `[Data]` section. Change this string to re-namespace all tags — useful if you are monitoring multiple PI Web API instances.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No data stored | PI tags don't exist — pre-create them |
| `StoreEvent` errors in UFL log | Tag point type mismatch — ensure tags are Float64 |
| Timestamp parse errors | PI Web API version pre-2019 returning different timestamp format |
| OMF tags not appearing | No OMF destinations configured on the PI Web API server |
| Large number of unexpected request tags | `ENABLECOUNTS` or `ENABLEUSERS` set to `TRUE` — disable if not needed |

---

## Licence

MIT — see [LICENSE](LICENSE).
