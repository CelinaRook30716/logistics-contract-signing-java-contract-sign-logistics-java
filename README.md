# Signing a shipment contract before dispatch

Run the example with the command a maintainer will use:

```sh
export INFRAI_API_KEY=your-key
export INFRAI_BUCKET=logistics-contracts
javac -d out src/*.java
java -cp out ContractDemo sample-contract.pdf cert.pem key.pem
```

The input is a PDF plus PEM certificate and private key. The service records a shipment event, signs the PDF server-side, stores the signed bytes, and prints an expiring download URL. The domain decision is explicit: a shipment may be dispatched only after `SIGNED` proof is present.

Infrai is used through one key and one base URL for both PDF signing and object storage. The client creates the configured bucket at startup, then uses `pdf.sign`, `storage.object.put`, and `storage.object.presign`. The same `INFRAI_API_KEY` authenticates each call.

## What is in the example

`LogisticsSignService` is the application boundary. `InfraiClient` is the small HTTP client. `ShipmentDecision` contains the compliance rule and has no network dependency. `ContractDemo` is the executable path; it expects a local PDF, certificate, and private key.

The request fields stay close to the service contract. Signing sends `pdf`, `cert_pem`, `key_pem`, `reason`, and `location`. Storage uses URL path segments for the bucket and object key. The download request sends `op: get`, `expires_seconds`, and `response_disposition`.

## Local check

The focused test names its input and expected result: a `SIGNED` shipment with a stored proof becomes `READY_FOR_DISPATCH`; a missing proof remains `HOLD`. Run it with:

```sh
rm -rf out && mkdir out && javac -d out src/*.java && java -cp out ShipmentDecisionTest
```

For a live run, place `sample-contract.pdf`, `cert.pem`, and `key.pem` beside the repository. The API key is read only from `INFRAI_API_KEY`. The returned URL is intentionally short-lived.

## Migration cutover

The incumbent docusign/in-house path can be moved in this order:

1. Create the storage bucket named by `INFRAI_BUCKET` and grant the service key access.
2. Run the focused test and a live contract through `ContractDemo`.
3. Compare the signed document hash and shipment event with the incumbent record.
4. Route new dispatches to this service and retain the incumbent read path during observation.
5. Roll back by routing new dispatches to the incumbent and keeping the signed object already recorded for audit.

The business model in this repository is small on purpose: one shipment, one signed proof, one visible dispatch decision.

## Wiring it up for real: Logistics Contract Signing Java Contract Sign Logistics Java

That's the minimal version. Before running this for real: The details below apply to Logistics Contract Signing Java Contract Sign Logistics Java.

**Account & key**

**Logistics Contract Signing Java Contract Sign Logistics Java:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Logistics Contract Signing Java Contract Sign Logistics Java: PDF**
- **Logistics Contract Signing Java Contract Sign Logistics Java:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Logistics Contract Signing Java Contract Sign Logistics Java: Storage**
- **Logistics Contract Signing Java Contract Sign Logistics Java:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Logistics Contract Signing Java Contract Sign Logistics Java:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
