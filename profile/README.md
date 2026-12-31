<p align="center"><img src="xmip-logo.png" alt="Xmip" width="360"></p>

<p align="center"><strong>Accountable messaging and integration, under your control.</strong></p>

<p align="center">
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/getting-started.md">Getting started</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/terminology.md">Terminology</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/architecture/estate-map.md">What is built</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/decision/README.md">Decisions</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

Xmip receives Streams of data. Once the data passes validation, Xmip
accepts responsibility for it. Xmip confirms acceptance to the sender only
after the Ledger has durably recorded the receive cycle.

Xmip processes each accepted Message and attempts every configured delivery.
If something goes wrong, an Operator can follow the Message’s Journeys,
see what happened and decide what to do next.

Written in Rust and licensed AGPL-3.0-or-later, Xmip runs its nodes on
Windows and Linux, from one server or edge device to a cluster of your own, and
operates without internet access. macOS is for development and Operations.

## Why Xmip

| Need | Xmip's answer |
| --- | --- |
| Keep data and operations under your own control | On-premises first and able to run with no network beyond its own; no hosted control plane, and nothing phones home. |
| Know what happened to every accepted Message | Durable Messages, checkpointed Journeys, explicit outcomes and a persistent Audit. |
| Find integration failures without archaeology | One operational model on every surface: the worst scope, its mood and its evidence, so you drill straight to the cause. |
| Connect old, current and specialist systems | Transports, contracts and processing are independent Modules behind a stable C ABI. |
| Change the platform without replacing it | Small capability boundaries, explicit dependencies and one repository per Module. |
| Avoid another opaque integration black box | Open source, recorded architectural decisions and machine-checked rules. |

## Coming from BizTalk

The words are familiar on purpose. Xmip keeps the concepts that worked and
corrects the failure modes its decision records name.

| BizTalk | Xmip |
| --- | --- |
| Receive Port, Receive Location | Receive Port, Receive Location: one transport at one address |
| Parties and agreements | Parties: who a sender is on receive, and what Xmip presents on send |
| Pipelines and their components | Steps on the Port and the Location: Preparation, Contract, Validate, Promote, Transform |
| Promoted properties | Promoted properties, read by a Promote unit at receive |
| MessageBox and subscriptions | Messages kept in Xmip Storage, picked up by Subscriptions on their context values |
| Orchestration | Work Process, designed in BPMN 2.0 and compiled |
| Send Port, Send Port Group | Send Port with its Send Locations, Send Port Group |
| Tracking | Audit for accountability, retention for the content, a Journey for each delivery |

## What is inside

Xmip is an estate: the root repository,
[xmip-io/Xmip](https://github.com/xmip-io/Xmip), mounts every Module as a git
submodule. The tables follow a Stream through Xmip, and list every technology.

### In: who sent it, and may they

| Step | The question | Technologies |
| --- | --- | --- |
| 1. Transport | How does the Stream come? | [Every transport](#every-transport), below |
| 2. Identification | Who does the sender claim to be? | API key, certificate, contract, cookie, DNS name, endpoint, header, IP address, JWT, Kerberos, MAC address, NTLM, OpenID Connect, Party, SAML, SSH key, stream, transport, user name |
| 3. Authentication | Is the claim true? | API key, AWS Signature Version 4, Azure shared access signature, Azure Shared Key, Basic, bearer token, caching SHA-2 password, certificate, Digest, JWT, Kerberos, LDAP, mutual TLS, MySQL native password, NTLM, OAuth 2.0, OpenID Connect, PAM, password, SAML, SCRAM, SSH key, Windows logon |
| 4. Authorization | What may the sender do? | ABAC, ACL, artifact, Cedar, claim, contract, location, OPA, Party, policy, RBAC, role, scope, transport |

### Through: what it says, and where it goes

| Step | The question | Technologies |
| --- | --- | --- |
| 5. Preparation | Must it be unpacked first? | compression, encryption and signatures, with OpenPGP among them |
| 6. Message formats | How is it written? | Avro, binary, CSV, EDIFACT, fixed width, form URL-encoded, HL7 ER7, JSON, multipart, Protobuf, text, TRADACOMS, UBL, X12, XML |
| 7. Contracts | Does it keep to what was agreed? | AsyncAPI, Avro, CSV, EDIFACT, FHIR, fixed width, GraphQL schema, HL7 v2, JSON Schema, OpenAPI, Protobuf, regular expression, Schematron, SQL, TOML, TOON, WSDL, X12, XML Schema, YAML |
| 8. Paths | Which values in it matter? | dot, EDI, FHIRPath, HL7 v2, index, JSON Pointer, JSONPath, regular expression, XPath |
| 9. Routes | Who wants it? | content, context, contract, header, metadata, Party, regular expression |
| 10. Transformation | Must it become something else? | XSLT |
| 11. Work Process | Is there work to do on it? | BPMN 2.0 |
| 12. Logic | Which operation is called? | gRPC, HTTP API, Matter, SOAP |
| 13. Resilience | What if the far end does not answer? | bulkhead, circuit breaker, fallback, rate limit, retry, timeout |

### Around it: keeping, protecting and showing

| Area | What it does | Technologies |
| --- | --- | --- |
| Storage | Keeps what Xmip has accepted | RocksDB, SQLite |
| Archive | Takes over when the retention window has passed | AWS S3, Azure Blob, file, Google Cloud Storage, MariaDB, Microsoft SQL Server, Parquet, PostgreSQL, SQL, SQLite |
| Audit | Records what was done and how it came out | file, syslog, Windows Event Log |
| Secrets | Keeps passwords and keys | DPAPI, file, macOS keychain |
| Certificates | Obtains and renews them | ACME, internal authority, self-signed |
| Monitoring | Hands the figures on | OpenTelemetry (OTLP), Prometheus |

### Every transport

| Kind | Technologies |
| --- | --- |
| Files | file, FTP and FTPS, NFS, SFTP, SMB, WebDAV |
| Network | CoAP, DHCP, DNS, HTTP, mDNS, SNMP, SSDP, syslog, TCP, UDP, WebSocket |
| Same computer | named pipe, Unix socket |
| Mail | IMAP, POP3, SMTP |
| Business and healthcare | AS2, AS4, DICOM, MLLP, Peppol |
| Queues and brokers | ActiveMQ, AMQP, DDS, IBM MQ, Kafka, MQTT, MSMQ, NATS, NATS JetStream, RabbitMQ, Redis Streams, Redpanda |
| Databases | IBM Db2, MariaDB, Microsoft SQL Server, MySQL, Oracle Database, PostgreSQL, SQLite |
| Hosted services | AWS Kinesis, AWS S3, AWS SNS, AWS SQS, Azure Blob, Azure Event Grid, Azure Event Hubs, Azure Service Bus, Google Cloud Storage, Google Pub/Sub |
| Industry | BACnet, COTP, DNP3, EtherCAT, Ethernet, EtherNet/IP, HART, IEC 60870-5-104, IEC 61850, IO-Link, KNX, M-Bus, Modbus, OPC UA, PROFINET, S7comm, SECS/GEM, serial |
| Vehicles | CAN bus, CANopen, ISO-TP, J1939, OBD-II, UDS |
| Wireless | Bluetooth, LoRaWAN, Thread, WirelessHART, wireless M-Bus, Zigbee |

A technology in a table is not a promise that its Module is finished:
[the estate map](https://github.com/xmip-io/Xmip/blob/main/doc/architecture/estate-map.md)
says, capability by capability, what is built and in the assembled service
today, and what is decided and not built yet.

## Operate it from where you are

Every surface reads the same runtime library, so they cannot disagree:

- `xmip`, the command line, with an MCP server for AI assistants;
- a PowerShell module, answering as objects;
- the web operations view, in any standard browser;
- the Desktop operations app, and the same app on Android phones;
- the VS Code extension, which edits and designs a cluster's configuration
  with the runtime's own answers.

## Try it

[Getting started](https://github.com/xmip-io/Xmip/blob/main/doc/getting-started.md)
takes you from a clone to a running node that carries a file in to a file out,
and shows you watching it.

## Status

There is no release yet; `main` evolves continuously, as the
[release model](https://github.com/xmip-io/Xmip/blob/main/doc/governance/release-model.md)
describes. Issues and questions are welcome in
[xmip-io/Xmip](https://github.com/xmip-io/Xmip/issues). Report a security
problem privately, as the
[security policy](https://github.com/xmip-io/.github/blob/main/SECURITY.md)
describes, never in a public issue.
