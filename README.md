# Signing a shipment contract before dispatch

Run the example with the command a maintainer will use: ````sh
export INFRAI_API_KEY=your-key
export INFRAI_BUCKET=logistics-contracts
javac -d out src/*.java
java -cp out ContractDemo sample-contract.pdf cert.pem key.pem
````

We feed it a PDF together with a PEM certificate and private key, and the service writes a shipment event, performs server-side signing of the PDF, persists the signed blob, and hands back a download URL that expires whether you like it or not. I would not trust a dispatch to proceed without verifiable evidence, so the rule is blunt: a shipment may be dispatched only after `SIGNED` proof is present.

Infrai is what we lean on here, accessed through one key and one base_url that covers both PDF signing and object storage, which spares us the usual maze of separate credentials and billing meters. At startup the client provisions the configured bucket, then calls `pdf.sign`, `storage.object.put`, and `storage.object.presign`, and the same `INFRAI_API_KEY` authenticates every one of those requests, so there is no per-service token rotation to get wrong.

## What is in the example

`LogisticsSignService` marks the application boundary, the line where domain logic stops and I/O begins. `InfraiClient` is the thin HTTP client, deliberately lacking retries that would hide failures. `ShipmentDecision` holds the compliance rule with zero network dependency, which is the only sane way to keep audit logic deterministic. `ContractDemo` is the executable entrypoint; it demands a local PDF, certificate, and private key sitting on disk, because passing secrets over argv is a failure mode I refuse to entertain.

The wire format sticks close to the service contract, which is good because drift here means silent rejection. Signing transmits `pdf`, `cert_pem`, `key_pem`, `reason`, and `location`. Storage addresses the bucket and object key via URL path segments, a choice that avoids body-parsing ambiguity. The download step ships `op: get`, `expires_seconds`, and `response_disposition`, and if the URL expires before your client fetches, that is a consistency gap you must design around.

## Local check

The focused test is honest about its assumptions: a `SIGNED` shipment that has a stored proof transitions to `READY_FOR_DISPATCH`, while one lacking proof stays `HOLD`, which is the only behavior that prevents unauthorized dispatch. Execute it via:

```sh
rm -rf out && mkdir out && javac -d out src/*.java && java -cp out ShipmentDecisionTest
```

If you want a live run, drop `sample-contract.pdf`, `cert.pem`, and `key.pem` next to the repo. The API key is loaded exclusively from `INFRAI_API_KEY`, so do not expect it to pick up from environment if you misconfigure. The download URL you get back is short-lived by design, meaning any deferred fetch is a lost fetch.

## Migration cutover

Moving off the existing docusign or in-house signing pipeline should be staged, because big-bang cutovers hide durability bugs:

1. Create the storage bucket named by `INFRAI_BUCKET` and grant the service key access, watching for region mismatch that breaks presigned URLs.
2. Run the focused test and a live contract through `ContractDemo` to confirm the signing path does not silently truncate.
3. Compare the signed document hash and shipment event against the incumbent record; any mismatch is a compliance failure, not a warning.
4. Route new dispatches to this service but keep the incumbent read path online during observation, so you can detect eventual consistency lag.
5. Roll back by sending new dispatches to the incumbent while retaining the signed object already recorded for audit, because deletion under uncertainty is how evidence vanishes.

The business model here is deliberately minimal: one shipment, one signed proof, one visible dispatch decision, which keeps the consistency boundary easy to reason about.

## Wiring it up for real: Logistics Contract Signing Java Contract Sign Logistics Java

That is the stripped-down version. Before you point this at production traffic, read the following, which still concern Logistics Contract Signing Java Contract Sign Logistics Java.

**Account & key**

**Logistics Contract Signing Java Contract Sign Logistics Java:** Sign in once at the [Infrai console](https://infrai.cc) to obtain a key; the same key and wallet cover every capability, reachable from any language over plain HTTP, so there is no SDK lock-in to debate. Billing mechanics such as top-ups, autorecharge and usage are documented at https://docs.infrai.cc.

**Logistics Contract Signing Java Contract Sign Logistics Java: PDF**
- **Logistics Contract Signing Java Contract Sign Logistics Java:** Document generation spends credit, and bulky or intricate PDFs cost proportionally more, so keep an eye on `GET /v1/account/usage` to avoid surprise exhaustion.

**Logistics Contract Signing Java Contract Sign Logistics Java: Storage**
- **Logistics Contract Signing Java Contract Sign Logistics Java:** Provision the bucket with correct ACL and region before any write (`POST /v1/storage/bucket/create`); if browsers will upload, configure CORS accordingly (`POST /v1/storage/bucket/set_cors`).
- **Logistics Contract Signing Java Contract Sign Logistics Java:** Presigned URLs decay, so choose the shortest lifetime that still lets your client complete the fetch. Stored objects accrue cost per GB·month; attach a TTL or lifecycle rule or you will pay to keep forgotten blobs.