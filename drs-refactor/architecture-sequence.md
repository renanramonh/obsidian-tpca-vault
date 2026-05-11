# Sequence Diagram

Sequence flow for delivering domain whitelist/blacklist content to clients through Cloudflare (CDN + WAF) backed by S3.

## Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (NordVPN / Surfshark / Saily)
    participant DRS as Domain Reputation Service
    participant CF as Cloudflare (CDN + WAF)
    participant S3 as S3 Bucket

    Note over C,DRS: 1. Client requests the location of the domain list
    C->>DRS: GET /domains/feed (auth)
    DRS->>DRS: Build Cloudflare URL and sign WAF token locally (no call to Cloudflare)
    DRS-->>C: 200 OK { url, waf_token, expires_at }

    Note over C,CF: Example: https://cdn.drs.tpca.example.com/feed/v42.json.gz?waf_token=eyJ...s1g

    Note over C,S3: 2a. Cache MISS - first client triggers origin fetch
    C->>CF: GET /domains/feed/v42.json.gz?waf_token=...
    CF->>CF: Validate WAF token
    CF->>S3: GET s3://drs-domains/feed/v42.json.gz
    S3-->>CF: 200 OK (file content)
    CF->>CF: Cache response at edge
    CF-->>C: 200 OK (file content)

    Note over C,CF: 2b. Cache HIT - subsequent clients served from edge
    C->>CF: GET /domains/feed/v42.json.gz?waf_token=...
    CF->>CF: Validate WAF token, serve from edge cache
    CF-->>C: 200 OK (cached file content)
```

## Notes

- **DRS responsibility**: authenticate the client, decide which list/version applies, build the Cloudflare URL and sign a short-lived WAF token locally using a shared secret / signing key. DRS does not call Cloudflare at request time and never serves file content.
- **Cloudflare responsibility**: enforce the WAF token, cache the S3 object at the edge, serve subsequent requests without hitting origin.
- **S3 responsibility**: source of truth for the domain list files. Admins (and Siarhei for Cloudflare setup) maintain it.
- **WAF token** in the example URL is illustrative; the real token format/signing scheme is to be defined during implementation.
