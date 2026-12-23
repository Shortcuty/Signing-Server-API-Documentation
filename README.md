# Shortcuty Signing API

Turn an unsigned Apple Shortcut into a signed `.shortcut` file. No account or API key is required.

**Base URL:** `https://sign.shortcuty.app`

[Quickstart](#quickstart) · [Upload formats](#upload-formats) · [Request options](#request-options) · [Responses](#responses) · [Examples](#integration-examples) · [Errors](#error-responses) · [Compatibility endpoint](#open-source-signing-server-compatibility)

## Quickstart

```sh
curl --fail --show-error --silent \
  --user-agent 'MyShortcutTool/1.0' \
  --form 'file=@unsigned.shortcut' \
  --output 'signed.shortcut' \
  'https://sign.shortcuty.app/api/v1/sign'
```

Replace the example user agent with your own tool's name and version. Identify your application or integration, not an individual user; do not include tokens, personal identifiers or secrets. Existing clients are not automatically blocked for generic user agents.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/sign` | Sign one unsigned workflow |
| POST | `/sign` | Open-source signing-server compatible request formats |
| GET | `/api/v1` | Discover available formats, current limits and signer version |
| GET | `/healthz` | Check whether the HTTP service responds |

## Native V1 request

### Upload formats

Send one unsigned Apple Shortcuts workflow as a binary or XML property list. Do not send an already signed `AEA1` archive, a ZIP, a quoted Base64 string, or a JSON representation of the workflow.

| Content-Type | Body | Filename |
|---|---|---|
| `multipart/form-data` | File part named `file` containing the unsigned bytes | File part's filename; optional text part `filename` is a fallback |
| `application/octet-stream` | Exact unsigned workflow bytes | Optional `X-Filename` header |

Let your multipart client generate the boundary and `Content-Type` header. If no filename is supplied, the service uses `workflow.shortcut`.

### Request options

| Name | Location | Default | Meaning |
|---|---|---|---|
| `response` | Query | `download` | `download` (binary) or `json` (Base64 and metadata) |
| `mode` | Query or multipart text field | `anyone` | Only `anyone` is supported; nonempty form value takes precedence |
| `compatibility` | Query | Automatic | Omit for safe automatic adjustment; `false` for strict; `true` for explicit compatibility adjustment |
| `User-Agent` | Header | Client-dependent | Send a tool-specific name and version, e.g. `MyShortcutTool/1.0` |

The compatibility value must be exactly `true` or `false` when supplied.

### Compatibility behavior

- **Automatic (default):** If the workflow declares a minimum newer than the installed signer, the service attempts a bounded, safe rewrite of the minimum-client-version metadata. If that cannot be done safely, strict validation still applies.
- **Strict (`?compatibility=false`):** Sign without changing that metadata; unsupported minimum versions are rejected.
- **Explicit (`?compatibility=true`):** Permit the bounded metadata rewrite; errors in the rewrite are reported rather than falling back to strict behavior.

The rewrite does not convert actions or change their parameters. A successful signing is not a guarantee that unsupported actions will run on older devices. If the metadata is actually changed, a successful response includes `X-Shortcut-Compatibility-Applied: true` (binary and JSON formats). The original upload's checksum is preserved even when metadata changes. The same 25 MiB unsigned-workflow limit applies to all three choices.

## Responses

### Binary (default)

HTTP `200` returns the signed bytes, beginning with `AEA1`.

| Header | Meaning |
|---|---|
| `Content-Type` | `application/octet-stream` |
| `Content-Disposition` | Suggested attachment name; support Unicode `filename*` |
| `X-Shortcut-Signed-Format` | `AEA1` |
| `X-Shortcut-Signing-Mode` | `anyone` |
| `X-Shortcut-Input-SHA256` | SHA-256 of original unsigned upload bytes |
| `X-Shortcut-Signed-SHA256` | SHA-256 of returned signed bytes |
| `X-Shortcut-Compatibility-Applied` | `true` only if compatibility metadata was changed |

The suggested filename is `<name> — Signed.shortcut`; the local output path is controlled by your client. Preserve your unsigned input separately.

### JSON

Add `?response=json` when you need file data and metadata in one JSON document.

```json
{
  "success": true,
  "file": {
    "filename": "Example — Signed.shortcut",
    "content_base64": "<base64 of signed bytes>",
    "content_type": "application/octet-stream",
    "size": 21424,
    "format": "AEA1",
    "signing_mode": "anyone",
    "input_sha256": "<SHA-256 of uploaded bytes>",
    "signed_sha256": "<SHA-256 of decoded signed bytes>"
  }
}
```

The values above are illustrative. Decode `file.content_base64` into binary bytes (do not save the Base64 text as a shortcut), verify the decoded length against `file.size`, and compare its SHA-256 to `file.signed_sha256`. Both formats return `Cache-Control: no-store`. Prefer binary for large files; Base64 adds about one-third to the output size.

## Integration examples

### Raw upload with curl

```sh
curl --fail --show-error --silent \
  --user-agent 'MyShortcutTool/1.0' \
  --header 'Content-Type: application/octet-stream' \
  --header 'X-Filename: Example.shortcut' \
  --data-binary '@unsigned.shortcut' \
  --output 'signed.shortcut' \
  'https://sign.shortcuty.app/api/v1/sign'
```

For JSON, use `?response=json` and parse the returned JSON instead of treating it as a signed file.

### Python 3 (standard library)

This example uploads raw bytes, checks both SHA-256 values, verifies the AEA1 marker, and writes the signed output only after validation. Replace the filenames and user agent for your integration.

```python
import hashlib
import os
from pathlib import Path
import tempfile
import urllib.error
import urllib.request

source = Path("unsigned.shortcut")
target = Path("signed.shortcut")
data = source.read_bytes()
if not 0 < len(data) <= 25 * 1024 * 1024:
    raise ValueError("Expected an unsigned shortcut of at most 25 MiB")
if source.resolve() == target.resolve():
    raise ValueError("Use a separate output path")

request = urllib.request.Request(
    "https://sign.shortcuty.app/api/v1/sign",
    data=data,
    method="POST",
    headers={
        "Content-Type": "application/octet-stream",
        "X-Filename": "Example.shortcut",
        "User-Agent": "MyShortcutTool/1.0",
    },
)

try:
    with urllib.request.urlopen(request, timeout=180) as response:
        if response.status != 200:
            raise ValueError(f"Unexpected HTTP {response.status}")
        if response.headers.get_content_type() != "application/octet-stream":
            raise ValueError("Unexpected response type")
        signed = response.read(128 * 1024 * 1024 + 1)
        if (
            not signed.startswith(b"AEA1")
            or len(signed) > 128 * 1024 * 1024
            or hashlib.sha256(data).hexdigest()
                != response.headers.get("X-Shortcut-Input-SHA256")
            or hashlib.sha256(signed).hexdigest()
                != response.headers.get("X-Shortcut-Signed-SHA256")
        ):
            raise ValueError("Signed shortcut failed integrity checks")
except urllib.error.HTTPError as exc:
    print(f"HTTP {exc.code}:", exc.read(65536).decode("utf-8", "replace"))
    raise

with tempfile.NamedTemporaryFile(dir=target.parent, delete=False) as output:
    temporary = Path(output.name)
    try:
        output.write(signed)
        output.close()
        os.replace(temporary, target)
    finally:
        temporary.unlink(missing_ok=True)
```

The timeout is a client-side socket timeout, not a guaranteed overall request deadline. Production clients should also bound the overall operation time. Keep output and input separate, and verify the integrity of the returned file before distributing it.

### Apple Shortcuts app

Use **Get Contents of URL**:

1. Set the URL to `https://sign.shortcuty.app/api/v1/sign`.
2. Choose **POST**, with **Request Body → Form**.
3. Add a **File** field named `file`; choose the unsigned shortcut file as its value.
4. Optionally add a descriptive `User-Agent` header identifying your shortcut.
5. Pass the returned signed file to **Save File**, using a separate output name.

## Capabilities and health

GET `/api/v1` returns machine-readable service limits and supported formats. Selected fields from the current service:

```json
{
  "service": "shortcuty-signing-api",
  "version": "1",
  "sign_endpoint": "/api/v1/sign",
  "methods": ["multipart/form-data", "application/octet-stream"],
  "file_field": "file",
  "signing_modes": ["anyone"],
  "default_signing_mode": "anyone",
  "max_input_bytes": 26214400,
  "max_output_bytes": 134217728,
  "max_concurrent_signings": 2,
  "max_concurrent_uploads": 8,
  "max_queued_signings": 32,
  "max_queue_wait_seconds": 30.0,
  "admitted_work_budget_seconds": 120.0,
  "returns": "AEA1 signed .shortcut download"
}
```

When known, `signer_build` and `signer_client_version` report the installed signer version. Fetch capabilities rather than assuming fixed limits or versions.

GET `/healthz` returns HTTP `200` and `{"service":"shortcuty-signing-api","status":"ok"}` when the HTTP service is responding. It does not submit a signing job or prove a particular workflow will sign.

## Limits and timing

- Unsigned workflow maximum: **25 MiB (26,214,400 bytes)**. The HTTP request may have a separate body limit, including multipart framing.
- Current signed output maximum: **128 MiB (134,217,728 bytes)**.
- The service has a bounded shared signing queue. Queue admission and execution can time out; there is no separate polling endpoint. Keep the original POST open until it returns or times out.
- Allow time for upload, queueing, retries, signing and download. The current admitted-work budget is up to 120 seconds; queue wait is limited to 30 seconds.
- Some transient Apple signing failures are retried internally before the service returns; invalid or incompatible input is not blindly retried.

## Error responses

Application signing errors use JSON with an HTTP error status (the exact message may vary):

```json
{
  "success": false,
  "error": {
    "code": "invalid_workflow",
    "message": "The upload is not a valid unsigned workflow."
  }
}
```

Check HTTP status and Content-Type before decoding. Edge/proxy errors may use another format. Branch on stable error codes rather than matching English messages.

| Status | Error code | Meaning / action |
|---|---|---|
| 400 | `missing_file` | No workflow bytes received |
| 400 | `invalid_request` | Invalid request |
| 400 | `invalid_response_format` | Use download or json |
| 400 | `invalid_signing_mode` | Use anyone |
| 400 | `invalid_compatibility` | Use true or false |
| 403 | `cross_origin_upload` | Browser upload origin not allowed |
| 413 | `request_too_large` | Upload exceeds configured limit |
| 422 | `empty_workflow` | Empty uploaded workflow |
| 422 | `already_signed` | Send unsigned source, not an AEA1 archive |
| 422 | `invalid_workflow` | Invalid unsigned workflow structure or format |
| 422 | `invalid_minimum_client_version` | Invalid/conflicting version metadata |
| 422 | `unsupported_minimum_client_version` | Workflow requires newer signer |
| 429 | `rate_limited` | Too many requests |
| 500 | `internal_error` | Unexpected service error |
| 502 | `signing_failed` | Apple signing failed |
| 502 | `invalid_signed_output` | Signer produced invalid output |
| 503 | `feature_unavailable` | New signing jobs are temporarily disabled |
| 503 | `compatibility_unavailable` | Signer version unavailable |
| 503 | `signer_unavailable` | Signing command unavailable |
| 503 | `signing_queue_full` | Queue admission unavailable; includes Retry-After: 1 |
| 504 | `signer_timeout` | Signing request timed out |

For `unsupported_minimum_client_version`, the error may include `details.required_client_version` and `details.signer_client_version`. Re-export for a compatible version or use a newer signer.

**Retries:** Correct 400/413/422 input errors before trying again. For transient responses (429, queue-full 503, temporary service failure), respect `Retry-After` where supplied; use short bounded backoff with jitter. A new POST submits a new signing job. If a connection closes or times out, the original attempt may already have completed; avoid indefinite or parallel resubmissions.

## Open-source signing server compatibility

The Shortcuty compatibility endpoint is `POST https://sign.shortcuty.app/sign`. It uses the same signing queue, validation, availability controls, signing engine, retry logic, size limits, compatibility behavior, and error responses as the native endpoint. Choose the endpoint that matches your client's upload format; it is not a separate signing service.

For clients using the [open-source shortcut-signing-server protocol](https://github.com/scaxyz/shortcut-signing-server), the usual request is JSON:

```json
{
  "shortcutName": "Example.shortcut",
  "shortcut": "<?xml version=\"1.0\"?><plist version=\"1.0\"><dict>…</dict></plist>"
}
```

The value of `shortcut` must be the complete unsigned workflow as XML property-list text, not Base64 or a JSON object. The fragment above illustrates the envelope only; it is not a complete shortcut. `shortcutName` is optional and must be at most 255 UTF-8 bytes. The same limit applies to the multipart filename fallback. For a multipart file, the file part's filename is the fallback; otherwise the default name is `workflow.shortcut`.

| Content-Type | Required body |
|---|---|
| `application/json` | Object with a text `shortcut` property; optional text `shortcutName` |
| `application/x-www-form-urlencoded` | Text `shortcut` field; optional `shortcutName` |
| `multipart/form-data` | Text or file part named `shortcut`; optional `shortcutName` |
| `application/x-plist` | XML or binary property-list bytes |

YAML is not supported. The decoded workflow is subject to the same 25 MiB limit; encoding and HTTP framing may increase request size, so large workflows should use raw or multipart uploads. Malformed transport data receives `400 invalid_request`; missing workflow data receives `400 missing_file`. All signing outcomes use the ordinary error response contract.

This endpoint only accepts POST; GET is not a signing form.

The default success response is the same signed binary AEA1 file and metadata headers. The native `mode`, `compatibility` and `response` query options also apply. For a JSON envelope, the input checksum refers to the extracted workflow bytes, not the enclosing JSON document.

A minimal example for an existing XML export (requires `jq`):

```sh
jq -n --rawfile shortcut unsigned.xml \
  '{shortcutName: "Example.shortcut", shortcut: $shortcut}' |
curl --fail --show-error --silent \
  --user-agent 'MyShortcutTool/1.0' \
  --header 'Content-Type: application/json' \
  --data-binary @- \
  --output 'signed.shortcut' \
  'https://sign.shortcuty.app/sign'
```

If your tool accepts a custom signing URL and implements this protocol, configure it to the full `https://sign.shortcuty.app/sign` endpoint.

## Security and integrity

Signing is not a review of what a shortcut does. Only install or run shortcuts you trust. Upload only workflows you are authorized to share; do not embed private credentials or secrets in them. Keep HTTPS verification enabled and verify output hashes before saving or distributing signed files.
