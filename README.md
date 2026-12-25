# Shortcuty Signing API

Sign unsigned Apple Shortcuts. No account or API key is required.

**Base URL:** `https://sign.shortcuty.app`

[Quickstart](#quickstart) · [Endpoints](#endpoints) · [Requests](#native-v1-request) · [Responses](#responses) · [Examples](#integration-examples) · [Limits](#limits-and-timing) · [Errors](#error-responses) · [Compatibility](#open-source-signing-server-compatibility)

## Quickstart

```sh
curl --fail --show-error --silent \
  --form 'file=@unsigned.shortcut' \
  --output 'signed.shortcut' \
  'https://sign.shortcuty.app/api/v1/sign'
```

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/sign` | Sign one unsigned workflow |
| POST | `/sign` | Open-source signing-server compatible request formats |
| GET | `/healthz` | Check whether the HTTP service responds |

## Native V1 request

### Upload formats

Send one unsigned workflow as a binary or XML property list. Do not send ZIP, Base64 text, JSON representations of actions, or already signed files.

| Content-Type | Body | Filename |
|---|---|---|
| `multipart/form-data` | File part named `file` containing the unsigned bytes | File part's filename; optional text part `filename` is a fallback |
| `application/octet-stream` | Exact unsigned workflow bytes | Optional `X-Filename` header |

Let your multipart client set the boundary and `Content-Type`. The default filename for both endpoints is `workflow.shortcut`.

### Request options

| Name | Location | Default | Meaning |
|---|---|---|---|
| `response` | Query | `download` | `download` (binary) or `json` (Base64 and metadata) |
| `mode` | Query or multipart text field | `anyone` | Only `anyone` is supported; nonempty form value takes precedence |
| `compatibility` | Query | Automatic | Omit for safe automatic adjustment; `false` for strict; `true` for explicit compatibility adjustment |

If supplied, `compatibility` must be exactly `true` or `false`.

### Compatibility behavior

- **Automatic (default):** If the workflow declares a minimum newer than the installed signer, the service attempts a bounded, safe rewrite of the minimum-client-version metadata. If that cannot be done safely, strict validation still applies.
- **Strict (`?compatibility=false`):** Sign without changing that metadata; unsupported minimum versions are rejected.
- **Explicit (`?compatibility=true`):** Permit the bounded metadata rewrite; errors in the rewrite are reported rather than falling back to strict behavior.

The rewrite changes version metadata only, not actions or their parameters. Signing does not make unsupported actions work on older devices. If changed, both response formats include `X-Shortcut-Compatibility-Applied: true`; the original upload checksum is preserved.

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

The suggested filename is `<name> — Signed.shortcut`.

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

Decode `file.content_base64` to bytes and verify `file.size` and the checksums before saving. Prefer binary for large files. Both formats return `Cache-Control: no-store`.

## Integration examples

### Raw upload with curl

```sh
curl --fail --show-error --silent \
  --header 'Content-Type: application/octet-stream' \
  --header 'X-Filename: Example.shortcut' \
  --data-binary '@unsigned.shortcut' \
  --output 'signed.shortcut' \
  'https://sign.shortcuty.app/api/v1/sign'
```

### Python 3 (standard library)

Sign raw bytes and save the result only after integrity checks.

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

The example's timeout is a socket timeout; production clients should also bound the overall operation time.

### Apple Shortcuts app

Use **Get Contents of URL**:

1. Set the URL to `https://sign.shortcuty.app/api/v1/sign`.
2. Choose **POST**, with **Request Body → Form**.
3. Add a **File** field named `file`; choose the unsigned shortcut file as its value.
4. Pass the returned signed file to **Save File**, using a separate output name.

## Health

`GET /healthz` returns HTTP `200` and `{"service":"shortcuty-signing-api","status":"ok"}` if reachable. It does not submit a signing job.

## Limits and timing

- Maximum unsigned workflow: **25 MiB (26,214,400 bytes)**.
- Maximum signed output: **128 MiB (134,217,728 bytes)**.
- Requests must also fit applicable HTTP body limits, including encoding and multipart framing.

Signing is synchronous. Allow time for upload, signing and download; keep the POST open until it returns or times out.

## Error responses

Signing errors return JSON with an HTTP error status:

```json
{
  "success": false,
  "error": {
    "code": "invalid_workflow",
    "message": "The upload is not a valid unsigned workflow."
  }
}
```

Check HTTP status and Content-Type; proxy errors may use another format. Use error codes, not English messages.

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
| 503 | `signing_queue_full` | Queue admission unavailable |
| 504 | `signer_timeout` | Signing request timed out |

For `unsupported_minimum_client_version`, the error may include `details.required_client_version` and `details.signer_client_version`. Re-export for a compatible version or use a newer signer.

**Retries:** Fix 400/413/422 input errors before retrying. For transient failures, respect `Retry-After` when supplied and use bounded backoff with jitter. Every POST submits a new job; a timeout does not prove the original job failed.

## Open-source signing server compatibility

Use `POST https://sign.shortcuty.app/sign` for clients implementing the [shortcut-signing-server protocol](https://github.com/scaxyz/shortcut-signing-server). A JSON request looks like this:

```json
{
  "shortcutName": "Example.shortcut",
  "shortcut": "<?xml version=\"1.0\"?><plist version=\"1.0\"><dict>…</dict></plist>"
}
```

In a JSON or form text field, `shortcut` must contain the complete unsigned XML plist. The example illustrates the envelope only. `shortcutName` is optional (maximum 255 UTF-8 bytes); the multipart filename has the same limit and serves as its fallback.

| Content-Type | Required body |
|---|---|
| `application/json` | Object with a text `shortcut` property; optional text `shortcutName` |
| `application/x-www-form-urlencoded` | Text `shortcut` field; optional `shortcutName` |
| `multipart/form-data` | Text or file part named `shortcut`; optional `shortcutName` |
| `application/x-plist` | XML or binary property-list bytes |

YAML is not supported. For large files, prefer plist or multipart uploads. The [request options](#request-options), [responses](#responses), [limits](#limits-and-timing), and [error codes](#error-responses) above apply to this endpoint. The input checksum covers the extracted workflow bytes, not the enclosing JSON document.

A minimal example for an existing XML export (requires `jq`):

```sh
jq -n --rawfile shortcut unsigned.xml \
  '{shortcutName: "Example.shortcut", shortcut: $shortcut}' |
curl --fail --show-error --silent \
  --header 'Content-Type: application/json' \
  --data-binary @- \
  --output 'signed.shortcut' \
  'https://sign.shortcuty.app/sign'
```

## Security and integrity

Signing does not review a shortcut's behavior. Only install or run shortcuts you trust. Upload only workflows you are authorized to share and avoid including credentials or secrets. Keep HTTPS verification enabled, verify returned hashes, and save the signed output separately from the unsigned source.
