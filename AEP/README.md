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
| [semaphore.example.json](./semaphore.example.json) | Initial `IDLE` state. Copy it to `semaphore.json` and set `updatedAt` to the current UTC time before deployment. |

The normal exchange follows `IDLE → REQUEST → RUNNING → READY → IDLE`. `READY` means a result is available. The final acknowledgement confirms receipt. The application role defines how to evaluate the result.



