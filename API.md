# GeoSeer External API

GeoSeer analyzes images, videos, and text-only event descriptions. Send
`POST https://geoseeer.com/api/v1/analyze` from a server or local program with
the `X-API-Key` header. Store the API key in an environment variable or secret
store and keep it out of browser code.

[OpenAPI document](openapi.json)

## Health and queue status

- `GET /api/v1/health` is an unauthenticated API and database connectivity check.
  HTTP `200` means the application answered and its database check passed.
  HTTP `503` means the database check failed or was unavailable. This check
  does not run an analysis or probe downstream analysis providers.
- `GET /api/v1/queue` requires `X-API-Key` and returns a queue snapshot.
  It does not start an analysis, reserve a slot, or consume credits. Missing or
  invalid keys return `401`. If key validation is unavailable, the endpoint
  returns `503`.

```json
{
  "scope": "worker",
  "status": "accepting",
  "queued_jobs": 3,
  "queue_remaining": 17,
  "max_queued_jobs": 20,
  "max_concurrent_jobs": 2
}
```

The queue status is `accepting`, `full`, `draining`, or `uninitialized`.
An uninitialized worker returns just `scope` and `status`. Queue counts
cover waiting jobs. Different workers can report different values, and the
next analysis request may reach a different worker when `scope` is `worker`.
With the durable queue, `scope` is `global`, counts apply to the shared
queue, and `max_concurrent_jobs` is the configured concurrency per analysis
worker process. The shared queue returns `accepting` or `full`. All queue
states return HTTP `200`. Analyze still makes its own admission decision.

## Request limits and supported formats

- Submit up to three media items as clues for one analysis. The API returns
  one set of location candidates for the request.
- The application limits the entire HTTP request body to 10 MiB. Allow room
  for multipart headers and boundaries when uploading files. Each URL download
  may contain up to 10 MiB of media.
- Upload filenames must use an accepted suffix. URL downloads should return the
  exact media content type listed below. Actual media must decode successfully.

| Input | Upload suffixes | URL response content types |
| --- | --- | --- |
| Images | `jpg`, `jpeg`, `png`, `webp`, `heic`, `heif` | `image/jpeg`, `image/jpg`, `image/png`, `image/webp`, `image/heic`, `image/heif` |
| Videos | `mp4`, `mov`, `avi`, `mkv`, `webm` | `video/mp4`, `video/quicktime`, `video/x-msvideo`, `video/x-matroska`, `video/webm` |

## Analysis modes, credits, and access

For credit-metered accounts, web and API analyses share one unified credit balance.
Each successful analysis charges a fixed credit cost based on mode (including GPS-assisted results).
Submitting one image, multiple images, or a video counts as one analysis.

| Mode | Input | Cost per successful analysis | Access |
| --- | --- | --- | --- |
| `fast` (default) | Media | 2 credits | All accounts (enhanced Fast with Premium access) |
| `event` | Event description | 3 credits | Premium access |
| `agent` | Media | 5 credits | Premium access |

Premium access is permanently unlocked by any completed paid purchase (a Starter
or Pro subscription, an Explorer pack, or a credit top-up). Promotional code
credits add to your spendable balance but do not unlock Premium access on their
own. Credits are spent in order: monthly allowance, then promotional credits,
then purchased credits.

Standard per-user daily limits use a rolling 24-hour window. The default limit
is 100 calls, Starter is 500, and Pro and Enterprise are 2,000. Marketplace
subscribers use the default daily limit. Direct API keys are also limited to one
request per second and 10 requests per minute. Repeated invalid inputs can
trigger a temporary block. Dedicated enterprise keys use the negotiated limits
described in [Enterprise white-label integration](#enterprise-white-label-integration).

## Request formats

Use one input shape per analysis. Set `analysis_mode` to select a mode. JSON
requests use a Boolean `stream`; multipart requests use the text value `true`
or `false`. Streaming defaults to `false`.

### Multipart upload

Use a single `file` part or repeat the `files` part for multiple uploads. Use
`user_context` to supply optional clues for Fast or Agent mode. Context may
contain up to 500 characters after trimming.

The upload aliases `image`, `images`, and `images[]` remain accepted. Use one
field family for interoperability with other clients. Repeated plural fields
are collected first, and singular fields are used only when the plural fields
supply no files.

### JSON URL input

Use `url` for one URL or `urls` for an array of URLs pointing to media. The
aliases `image_url` and `image_urls` remain accepted. Use `user_context` for
optional clues, subject to the same 500-character limit.
Send a JSON object with URL strings for single values and arrays of nonempty
URL strings for plural values. Invalid input returns `400 invalid_field_value`.

```json
{
  "analysis_mode": "fast",
  "url": "https://example.com/photo.jpg",
  "user_context": "A coastal city"
}
```

### Event input

Set `analysis_mode` to `event` and use `event_text` for the description. Event
requests reject recognized media fields. The server also accepts `text` and
then `user_context` as fallbacks for the description. The description may
contain up to 500 characters after trimming. Event mode accepts JSON or form
fields, with no file parts.

```json
{
  "analysis_mode": "event",
  "event_text": "Final held at Lusail Stadium in Qatar"
}
```

The legacy `return_debug` request flag is accepted and ignored.
Remote media URLs must resolve to public HTTP or HTTPS servers and return a supported media Content-Type.

## Synchronous response

With `stream=false`, a successful analysis returns HTTP `200` and JSON.

```json
{
  "status": "success",
  "locations": [
    {
      "latitude": 25.0,
      "longitude": 55.0,
      "confidence": 0.7,
      "address": "Example",
      "reasoning": "..."
    }
  ],
  "processing_time": "18.4s",
  "API_Requests_remaining": 42
}
```

Each location uses decimal degrees. `processing_time` is a duration string.
`API_Requests_remaining` reports your remaining spendable credit balance as an
integer, the string `"unlimited"` (for dedicated enterprise keys), or `null`
when a balance is unavailable. Marketplace synchronous responses omit this field.
Some results include `early_exit: true` and an `exit_reason` such as
`"gps_metadata"`.

The default synchronous wait deadline is 330 seconds after the analysis is
accepted. Allow additional time for upload or URL retrieval. If your connection
times out or drops, the server may still be processing the request. Repeating
the POST can start another analysis and consume additional credits.

### Confidence interpretation

For verified Agent-mode locations, `confidence` is a geographic quality score.
Treat it as a ranking signal with approximate geographic meaning. It has no
calibrated probability or guaranteed radius. GPS metadata and visual-coordinate
fallbacks use their own scoring policies.

The browser result profile can include `match_strength`, `confidence_method`,
and `confidence_details`. For `geoseer_quality_v1`, the details include
`method`, `quality_score`, and `match_strength`. Current API-key Analyze
responses expose `confidence` in each location. Clients should tolerate
optional confidence metadata if present.

## Streaming response

Set `stream=true` to request `text/event-stream` over the same authenticated
POST. Errors detected before stream setup return an HTTP error response. Once
the stream starts, inspect its events for the outcome. The stream deadline is
300 seconds from connection setup.

Each event uses SSE framing with one JSON object in the `data` field.
Numbered events repeat the sequence ID as a string in `last_event_id`.
Keepalive comments have no JSON body. The external POST provides no reconnect
or replay endpoint.

```text
id: 1
event: processing
data: {"type":"progress","message":"Starting fast analysis","last_event_id":"1"}
```

| SSE event | JSON payload |
| --- | --- |
| `processing` | `type: "progress"`, `message`, and optional progress metadata. The queued messages include “Starting <mode> analysis” and “Waiting for an available analysis slot.” |
| `branch_point` | `type: "branch_point"` and branch metadata when emitted. |
| `branch_update` | `type: "branch_update"` and branch metadata, including a normalized `status`. |
| `completed` | `type: "complete"` and `result` containing the public result object. |
| `error` | `type: "error"`, `error`, and `message`. A failed analysis includes `error_code`. A stream deadline includes `timeout_seconds`. |
| `cancelled` | `type: "cancelled"`, `message`, and `error_code`. |

Treat a stream that closes without `completed` as having no successful result.
The browser stream uses a separate profile with `candidates` and a `failed`
event for failed or cancelled analyses.

## Errors and credits

Application errors normally use the following JSON envelope. Proxies may send
their own response body.

```json
{
  "success": false,
  "error": {
    "code": "invalid_field_value",
    "message": "Invalid analysis_mode. Allowed values: agent, fast, event"
  }
}
```

| HTTP status | Error code and meaning |
| --- | --- |
| `400` | `missing_required_field` or `invalid_field_value` for bad input, including unsupported media formats and oversized URL downloads. `event_invalid_input` denotes an invalid event. A failed analysis generally uses `invalid_request`. |
| `401` | `missing_credentials` or `invalid_credentials` for missing or invalid API keys. |
| `402` | `insufficient_api_credits` signals insufficient credits for the requested mode. `error.details` includes `analysis_mode`, `required_credits`, and `available_credits`. |
| `403` | `free_plan_fast_mode_only` denotes a mode (`agent` or `event`) that requires Premium access. |
| `413` | An oversized HTTP request can be rejected with this status. A body-parser failure caught inside Analyze may instead return `500`. |
| `429` | `rate_limited` denotes a request limit or full analysis queue. Request-limit responses include `Retry-After` in seconds and `error.details.retry_after_seconds`. Queue-full responses may omit these. |
| `500` | `internal_server_error` for an unexpected request or processing error. |
| `503` | `service_unavailable` when analysis state is temporarily unavailable. |
| `504` | `service_unavailable` when a synchronous analysis times out. |

Example `402` response when an account has fewer credits than the requested mode requires:

```json
{
  "success": false,
  "error": {
    "code": "insufficient_api_credits",
    "message": "Insufficient credits.",
    "details": {
      "analysis_mode": "agent",
      "required_credits": 5,
      "available_credits": 4
    }
  }
}
```

An accepted direct API analysis atomically reserves the mode's credit cost
(`2` for `fast`, `3` for `event`, `5` for `agent`) until the outcome is known.
A successful analysis settles the hold once (including GPS-assisted results).
Failed, rejected, timed-out, or cancelled work releases the hold back to its
original credit bucket. Agent image rejection or a completed search without a
usable location is a failed analysis (`400` for synchronous calls, `error` for
external SSE) and does not consume credits. Marketplace billing is handled by
the marketplace.

## Processing storage and sharing

Submitted media is held in temporary local files during processing. Analysis
cleanup attempts to remove those files when work ends. When image search needs
temporarily hosted imagery, cleanup attempts to delete the transformed copy
after the search. Maximum retention periods for processing media and result
records have not been verified. Saving or sharing a result is a separate action
that persists result data and may include original media references. Analyze
does not publish a share.

## Python SDK

The [`geoseeer` package](https://pypi.org/project/geoseeer/) supports Python 3.11 and later. Install or upgrade it with `python -m pip install --upgrade geoseeer`, or run `python -m pip install .` from the repository to install its current source.

Set `GEOSEER_API_KEY` or pass `api_key` to `GeoSeer`. Use `base_url` or `GEOSEER_BASE_URL` to target a compatible API with a different base URL, including its `/api/v1` path.

```python
from geoseeer import GeoSeer

client = GeoSeer()
result = client.analyze(files=["front.jpg", "side.jpg"], mode="agent")
result = client.analyze(urls="https://example.com/photo.jpg")
result = client.analyze(event_text="Final held at Lusail Stadium in Qatar")
```

`files` and `urls` accept a single item or up to three items. Media calls default to Fast mode and accept optional `context`. Event mode and Agent mode require Premium access. `analyze()` returns the API's JSON object as a dictionary. The existing `API_Requests_remaining` field reports the remaining spendable shared credit balance.

```python
with client.stream(files="photo.jpg") as events:
    for event in events:
        if event["type"] == "complete":
            print(event["result"]["locations"])
        elif event["type"] in {"error", "cancelled"}:
            print(event.get("message", event.get("error", event["type"])))
```

HTTP errors raise `geoseeer.APIError` with `status_code`, `code`, `details`, and `retry_after` where available. For HTTP 402, inspect `details` for `analysis_mode`, `required_credits`, and `available_credits`. Invalid responses and streams that end without a terminal event raise `geoseeer.GeoSeerError`. Network errors propagate from `requests`. Both methods send a single analysis request without automatic retries.

## Command line

The `geoseeer` executable is included in version 0.2.0 and later. Set `GEOSEER_API_KEY` in your environment. Set `GEOSEER_BASE_URL` to use a compatible endpoint, including its `/api/v1` path.

```bash
geoseeer --version
geoseeer analyze --help
geoseeer analyze --file front.jpg --file side.jpg --mode agent --context "A coastal city"
geoseeer analyze --url https://example.com/photo.jpg --stream
geoseeer analyze --event-text "Final held at Lusail Stadium in Qatar"
```

Choose one input type per command. Repeat `--file` or `--url` up to three times to send multiple clues in one request. Media analysis defaults to Fast mode and accepts `--mode agent` and optional `--context`. `--event-text` selects Event mode and includes any context in the description itself. Agent and Event modes require Premium access.

The CLI writes the JSON result to standard output. With `--stream`, it writes one JSON object per line as events arrive, including the terminal event. Diagnostics go to standard error. Exit status `0` indicates success, `1` indicates a request, file, or stream failure, `2` indicates invalid usage or a missing API key, and `130` indicates an interrupt.

## Local MCP server

The optional MCP adapter is included in `geoseeer` 0.3.0 and later and requires Python 3.11+. Install it in the environment used by your MCP host:

```bash
python -m pip install --upgrade 'geoseeer[mcp]'
```

Configure your host's local **stdio** server with these values:

| Setting | Value |
| --- | --- |
| Command | Absolute path to the installed `geoseeer` executable, for example `/absolute/path/to/geoseeer` |
| Arguments | `["mcp"]` |
| Environment / secret | `GEOSEER_API_KEY` set to your GeoSeer API key |

Use the executable from the environment where you installed the MCP extra. The host launches `geoseeer mcp` locally; there is no hosted MCP server URL to enter. Keep the key in your host's environment or secret settings. Tool discovery works without a key; a tool call requires it.

The `geolocate_media` tool accepts exactly one `file` path or direct HTTP(S) media `url`, plus optional `context` of up to 500 characters after trimming:

```json
{
  "url": "https://example.com/photo.jpg",
  "context": "A coastal city"
}
```

Replace the example URL with reachable media. A local `file` must be readable by the MCP process, use a supported media suffix, and be smaller than 10 MiB to leave room for multipart overhead. The API's total request and URL-download limits still apply.

MCP supports **Fast mode only**, with one image or video per call. Use the SDK, CLI, or HTTP API for multiple image clues, Agent mode, or Event text. The adapter sends the media or URL and context to `https://geoseeer.com/api/v1`; it does not use `GEOSEER_BASE_URL`. A successful Fast analysis consumes 2 credits from the shared balance for credit-metered accounts. A timeout or lost connection may leave an analysis running, so repeating a call can start another analysis.

The result contains a short summary and structured location candidates. Confidence ranks candidates; it is not a calibrated probability. The repository's [MCP section](https://github.com/geoseeer/GeoSeer#local-mcp-server) also covers Inspector discovery. Installation through PyPI and local stdio configuration do not require a registry listing.

## Publishing the package

For automated releases, add a GitHub Actions Trusted Publisher in the PyPI project's publishing settings. If the project does not exist yet, add a pending publisher in [PyPI account settings](https://pypi.org/manage/account/publishing/). Use these values for either setup.

| PyPI field | Value |
| --- | --- |
| PyPI project name | `geoseeer` |
| Owner | `geoseeer` |
| Repository name | `GeoSeer` |
| Workflow name | `publish.yml` |
| Environment name | `pypi` |

To publish a new version, update `pyproject.toml` and the matching package and server versions in `server.json`, then push a matching tag prefixed with `v`. The Python package workflow builds the wheel and source distribution, checks both, tests the SDK, CLI, and MCP adapter against the installed wheel, and publishes through Trusted Publishing. After a successful package release, the MCP registry workflow publishes the matching manifest using GitHub OIDC authentication. To retry MCP publishing for an already published package, run the MCP registry workflow manually with the release tag.

## Executable examples

Set `GEOSEER_API_KEY` in your shell. Use your own local media or a direct media
URL you can submit to GeoSeer. The scripts accept `GEOSEER_BASE_URL` when testing
against another compatible environment.

[cURL](examples/external_api/analyze.sh) · [Python](examples/external_api/analyze.py) · [Node.js](examples/external_api/analyze.mjs)

From the repository root:

```bash
# Single upload and a multi-image analysis with cURL
examples/external_api/analyze.sh upload ./photo.jpg
examples/external_api/analyze.sh upload ./front.jpg ./side.jpg

# Stream progress and inspect the terminal event
examples/external_api/analyze.sh stream ./photo.jpg

# Upload or analyze an event in Python (requires requests)
python3 examples/external_api/analyze.py --file ./photo.jpg
python3 examples/external_api/analyze.py --event 'Final held at Lusail Stadium in Qatar'

# Analyze a direct media URL with Node.js 22+
node examples/external_api/analyze.mjs 'https://example.com/photo.jpg'
```

Replace the example URL with a reachable file. Event-mode and Agent-mode calls
require Premium access.

## Enterprise white-label integration

Enterprise integrations use a dedicated, operator-issued API key in the same
`X-API-Key` header and use the same analysis endpoints, modes and response
formats. There is no monthly credit quota or reset; successful responses return
`"API_Requests_remaining": "unlimited"` and usage is still measured.

Each customer has negotiated limits for requests per rolling minute, waiting
jobs, and concurrently processing jobs across all of their enterprise keys.
These replace the standard external per-second, per-minute and daily analysis
limits; invalid-input protections and global service capacity remain in effect.
A full queue or exceeded rate returns HTTP 429. The shared queue status endpoint
continues to report global capacity, not a customer's private queue occupancy.
