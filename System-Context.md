# Diagram

[[/images/system-context.png]]

## Interfaces to external systems

| API name        | Description |
|-----------------|-------------|
| Mediator API    | Necessary Routing service for mobile wallets to receive messages, as they do not have a public endpoint. It is in most cases provided by the mobile wallet developer. |
| Indy Ledger API | Endpoint to interact with the Indy Ledger holding DIDs, public keys, revocation sums and credential definitions |
