# Artifacts Exchange Pattern (AEP)

Metadata-driven, Resource-Oriented exchange pattern for half-duplex communication.

AEP lets two participants coordinate artifact exchange through a shared state resource. Either participant can initiate an exchange while the slot is idle. Each slot carries one exchange at a time, and participants can reference request and response artifacts stored separately.

In the Azure Blob Storage binding, participants poll the semaphore with HTTP GET. State transitions use a short blob lease and a conditional write with `If-Match`. This approach fits latency-tolerant exchanges where polling is acceptable.

## Start here

| Document | What it covers |
| --- | --- |
| [AEP whitepaper](./AEP_Whitepaper.pdf) | Architecture, the exchange lifecycle, and an observed AI worker–AppLog exchange that retrieved runtime logs from an ESP32. |
| [Protocol specification](./Protocol_1.2.txt) | State transitions, participant authority, guarded writes, and coordinated abort. |
| [BasicTestRole](./BasicTestRole.txt) | Example application role for an AI worker exchanging test commands and results with AppLog. |
| [Semaphore template](./semaphore.json) | Initial `IDLE` state for a new coordination blob. |

The normal exchange follows `IDLE → REQUEST → RUNNING → READY → IDLE`. `READY` means a result is available. The final acknowledgement confirms receipt. The application role defines how to evaluate the result.

## Usage

### 1. Initialize the semaphore

Replace `${INITIALIZED_AT_UTC}` in [semaphore.json](./semaphore.json) with the actual UTC timestamp in ISO 8601 format. For a new deployment, create the Azure block blob with `If-None-Match: *` so initialization cannot overwrite an existing semaphore.

### 2. Configure both participants

Point the requestor and responder at the same semaphore and configure their identities, intended peer, and application role. Use the full HTTPS blob URL, including the container and blob name. If using a SAS token, append it after the full blob path and preserve its existing encoding. Keep deployment credentials outside the repository.

Before submitting work, perform the bootstrap GET in Appendix A of the [protocol specification](./Protocol_1.2.txt). Require HTTP 200 and validate the JSON, protocol version, and configured participants before proceeding.

### 3. Try a read-only exchange with AppLog

With AppLog connected to a device running WiFiAgent, use the [BasicTestRole](./BasicTestRole.txt) and submit `/log?-10` as the request line. This is the runtime-log example used in the whitepaper.

| Step | Participant | What to check |
| --- | --- | --- |
| Publish request | Requestor | Start from `IDLE` and publish `REQUEST` with a fresh correlation ID. |
| Claim and execute | AppLog | Claim the matching request as `RUNNING`, then send the GET to the device. |
| Publish result | AppLog | Make the result available before publishing `READY`. When the result is stored as a separate artifact, set `responseResource`. |
| Acknowledge receipt | Requestor | Validate the result against the exchange correlation and capture the result before returning the slot to `IDLE`. |

If a conditional write has an uncertain outcome, re-read the semaphore and reconcile its state before retrying. If a peer disappears during `ABORT / PENDING`, the slot can remain pending indefinitely.

### Example of a completed exchange

This snapshot shows the semaphore after acknowledgement. The slot is available again, and the request and response fields describe the completed exchange.

```json
{
  "protocolVersion": "1.1",
  "state": "IDLE",
  "correlation": "8b22784b-fe6c-4c31-a8c4-650e7ef48f86",
  "requestor": "aiworker_browser_001",
  "lockedBy": "none",
  "requestLine": "/log?-70",
  "revision": 227,
  "updatedAt": "2026-12-12T07:43:23.365Z",
  "responseLine": "+OK",
  "responseResource": "response_now.txt"
}
```

`responseResource` names the artifact in the exchange's storage container. When AppLog reuses a filename such as `response_now.txt`, validate its association with the current exchange before acknowledging receipt.
