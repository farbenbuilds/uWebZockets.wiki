# uWebZockets Wiki

uWebZockets is a Zig-native WebSocket and HTTP server library. These pages are
the narrative guides: configuration, protocols, deployment, operations, and
limits. Decision records stay in the repository under
[docs/adr](https://github.com/farbenbuilds/uWebZockets/tree/main/docs/adr).

## Start here

- [Getting started](getting_started)
- [Client](client)
- [Deployment](deployment)
- [Operations](operations)
- [Troubleshooting](troubleshooting)

## Protocols

- [HTTP/1.1](http)
- [HTTP/2](http2)
- [Protobuf](https://github.com/farbenbuilds/uWebZockets/blob/main/docs/proto.md)
- [gRPC](https://github.com/farbenbuilds/uWebZockets/blob/main/docs/grpc.md)
- [WebSocket](websocket)
- [QUIC and HTTP/3](quic)
- [JSON-RPC](json_rpc)
- [Multipart](multipart)
- [Protocol support](protocols)
- [TLS](tls)

## Architecture and internals

- [Architecture](architecture)
- [Memory model](memory_model)
- [Callback lifecycle](callback_lifecycle)
- [Worker modules](modules)
- [SQL](sql)
- [libxev kqueue findings](libxev_kqueue_findings)

## Reference

- [API](api)
- [Roadmap](roadmap)
- [Dependency fork policy](https://github.com/farbenbuilds/uWebZockets/blob/main/docs/dependency_forks.md)
- [Architecture decision records](https://github.com/farbenbuilds/uWebZockets/tree/main/docs/adr)

## Repository records

The repository keeps the normative decision records and benchmark summaries.
Raw benchmark evidence archives are not committed; each result README records
the omitted archive digest and states that clean-clone replay is unavailable.
