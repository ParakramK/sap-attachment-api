# Usage Guide for sap-attachment-api

This document provides practical examples of how to interact with the **sap-attachment-api** service using various tools and programming languages.

---
## Table of Contents
- [Bash (curl)](#bash-curl)
- [Python (requests)](#python-requests)
- [Node.js / NestJS (axios)](#nodejs-nestjs-axios)
- [Go (net/http)](#go-nethttp)
- [Common HTTP Status Codes](#common-http-status-codes)

---
## Bash (curl)
```bash
# Simple multipart upload
curl -X POST http://localhost:8080/v1/attachments \
  -H "X-API-Key: local-dev-key" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -F file=@invoice.pdf
```

```bash
# Batch upload – mixture of HTTP and S3 sources
curl -X POST http://localhost:8080/v1/attachments \
  -H "X-API-Key: local-dev-key" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
        "sources": [
          {"source_uri": "s3://my-bucket/invoices/2026-01.pdf"},
          {"source_url": "https://example.com/quote.pdf"}
        ]
      }'
```

**Success response (201 – Attachments stored)**
```json
{
  "attachments": [
    {
      "id": "c5de3a6e‑b8f2‑4f33‑a5e6‑e6d3b4c9a2ab",
      "filename": "invoice.pdf",
      "storage_path": "/var/sap/attachments/Invoice‑12345.pdf",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb924...",
      "size": 124578,
      "created_at": "2026‑11‑23T08:00:12Z"
    }
  ],
  "sap_absolute_entry": 42
}
```
---
## Python (requests)
```python
import uuid, json, requests

API_URL = "http://localhost:8080/v1/attachments"
HEADERS = {
    "X-API-Key": "local-dev-key",
    "X-Idempotency-Key": str(uuid.uuid4()),
}

# 1️⃣ Multipart upload
files = {"file": open("invoice.pdf", "rb")}
resp = requests.post(API_URL, headers=HEADERS, files=files)
print("Status:", resp.status_code)
print(json.dumps(resp.json(), indent=2))

# 2️⃣ JSON batch upload
HEADERS["Content-Type"] = "application/json"
payload = {
    "sources": [
        {"source_uri": "s3://my-bucket/invoices/2026-01.pdf"},
        {"source_url": "https://example.com/quote.pdf"}
    ]
}
resp = requests.post(API_URL, headers=HEADERS, json=payload)
print("Status:", resp.status_code)
print(json.dumps(resp.json(), indent=2))
```
---
## Node.js / NestJS (axios)
```ts
import axios from 'axios';
import { v4 as uuidv4 } from 'uuid';
import * as FormData from 'form-data';
import * as fs from 'fs';

const apiUrl = 'http://localhost:8080/v1/attachments';
const commonHeaders = {
  'X-API-Key': 'local-dev-key',
  'X-Idempotency-Key': uuidv4(),
};

// 1️⃣ Multipart upload
const form = new FormData();
form.append('file', fs.createReadStream('invoice.pdf'));
await axios.post(apiUrl, form, {
  headers: { ...commonHeaders, ...form.getHeaders() },
});

// 2️⃣ JSON batch upload
const batchPayload = {
  sources: [
    { source_uri: 's3://my-bucket/invoices/2026-01.pdf' },
    { source_url: 'https://example.com/quote.pdf' },
  ],
};
await axios.post(apiUrl, batchPayload, {
  headers: { ...commonHeaders, 'Content-Type': 'application/json' },
});
```
**NestJS Service example**
```ts
@Injectable()
export class AttachmentService {
  private readonly apiUrl = 'http://localhost:8080/v1/attachments';

  async uploadFile(filePath: string) {
    const form = new FormData();
    form.append('file', createReadStream(filePath));
    const headers = {
      ...form.getHeaders(),
      'X-API-Key': process.env.API_KEY,
      'X-Idempotency-Key': uuidv4(),
    };
    const { data } = await axios.post(this.apiUrl, form, { headers });
    return data;
  }
}
```
---
## Go (net/http)
```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "mime/multipart"
    "net/http"
    "os"
    "github.com/google/uuid"
)

const apiURL = "http://localhost:8080/v1/attachments"

func main() {
    // 1️⃣ Multipart upload
    file, _ := os.Open("invoice.pdf")
    defer file.Close()
    var b bytes.Buffer
    w := multipart.NewWriter(&b)
    fw, _ := w.CreateFormFile("file", "invoice.pdf")
    io.Copy(fw, file)
    w.Close()

    req, _ := http.NewRequest("POST", apiURL, &b)
    req.Header.Set("Content-Type", w.FormDataContentType())
    req.Header.Set("X-API-Key", "local-dev-key")
    req.Header.Set("X-Idempotency-Key", uuid.New().String())

    resp, err := http.DefaultClient.Do(req)
    if err != nil { panic(err) }
    defer resp.Body.Close()
    fmt.Println("Status:", resp.Status)

    // 2️⃣ JSON batch upload
    batch := map[string]interface{}{
        "sources": []map[string]string{{"source_uri": "s3://my-bucket/invoices/2026-01.pdf"}, {"source_url": "https://example.com/quote.pdf"}},
    }
    payload, _ := json.Marshal(batch)
    req2, _ := http.NewRequest("POST", apiURL, bytes.NewReader(payload))
    req2.Header.Set("Content-Type", "application/json")
    req2.Header.Set("X-API-Key", "local-dev-key")
    req2.Header.Set("X-Idempotency-Key", uuid.New().String())
    resp2, err := http.DefaultClient.Do(req2)
    if err != nil { panic(err) }
    defer resp2.Body.Close()
    fmt.Println("Batch status:", resp2.Status)
}
```
---
## Common HTTP Status Codes
| Code | Meaning | When it occurs |
|------|---------|----------------|
| **200** | OK (deduplicated) | Content already existed – the API returns the existing record(s). |
| **201** | Created | New attachment(s) stored successfully. |
| **400** | Bad Request | Invalid JSON, missing required fields, or malformed source URI. |
| **401** | Unauthorized | `X-API-Key` missing or invalid. |
| **403** | Forbidden | Valid API key but not permitted to perform the operation. |
| **404** | Not Found | Requested attachment ID does not exist. |
| **413** | Payload Too Large | Uploaded file exceeds the server's size limits. |
| **415** | Unsupported Media Type | File type other than PDF or supported image. |
| **502** | Bad Gateway | SAP Service Layer failure or other downstream error. |

---
### Notes
- **Idempotency** – The `X-Idempotency-Key` header must be supplied on every POST. Re‑using the same key replays the original response, preventing duplicate storage.
- **Authentication** – All endpoints require the `X-API-Key` header. The key can be generated in the `.env.example` file.
- **Storage back‑ends** – The examples above work for both the default `local` storage and the `smb` backend; the only difference is the `storage_path` returned in the response.

For further details see the OpenAPI contract at [/internal/server/openapi.yaml](/internal/server/openapi.yaml) and the full README.
