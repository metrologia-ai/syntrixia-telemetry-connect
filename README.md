# Syntrixia® TelemetryConnect™ AI

**Document:** README.md

**Copyright (c) 2024-2026 Metrologia, LLC. All Rights Reserved.**

**Updated:** 2026-12-06 - README aligned with the architecture guide: Power and Solar Grid, Building and facility and Telecom sources, per-industry pipelines, stream bridge, Remote Command, equipment and device registries.

## 0. Solution Overview

Syntrixia® TelemetryConnect™ AI is the bidirectional equipment interface of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own plant. It works in both directions over OpenTelemetry and industry-specific protocols (OPC UA, SECS/GEM, MQTT, Modbus, BACnet, Redfish, SNMP and OTLP): it collects telemetry from equipment and devices from any vendor, and it passes commands, setpoints and probes back to that equipment. On the collection path it translates each native protocol into one unified, vendor-neutral telemetry format (at the edge for most protocols; SECS/GEM is carried as raw bytes and translated by an adapter in the cluster), filters and batches the data close to the equipment, buffers it through network outages, routes it by tenant and equipment type through per-industry pipelines that validate, normalize and enrich it, and delivers it on the event backbone at your site to DataFabrica™ AI and the rest of the suite. On the Remote Command path it accepts an approved command, setpoint or probe from DataFabrica™ AI, verifies the sender, tenant and role, checks the request against the commands and limits allowed for that equipment, records it in the audit trail, and sends it to the equipment in its native protocol. TelemetryConnect™ AI is optional to purchase but required for correct operation: it is the data collection path and the Remote Command path, and equipment connects to DataFabrica™ AI only through it. Device emulators are part of TelemetryConnect™ AI: they speak the same native protocols as real equipment, so you can test both paths and onboard a new equipment type before physical equipment is connected. It is bundled as seven functional domains, each a group of services addressed by a domain-style name such as `edge.<domain>`; edge collectors sit in your plant network zones and the other domains run on a Kubernetes cluster at your site.

## 1. TelemetryConnect™ AI Architecture

```mermaid
flowchart TB
    SRC["Equipment and tools, sensors and IoT, servers and storage, network devices, Power and Solar Grid, Building and facility"]
    subgraph SITE["Your site: plant network and cluster on hardware your organization owns"]
        EDG["edge.#lt;domain#gt;<br/>protocol adapters, collection, preprocessing, buffering"]
        GTW["gateway.#lt;domain#gt;<br/>unified ingress, sender verification, tenant and type routing"]
        PRC["process.#lt;domain#gt;<br/>per-industry pipelines: validate, normalize, enrich<br/>semiconductor, data center, industrial, medical, telecom, grid and facility"]
        DLV["deliver.#lt;domain#gt;<br/>event publishing, fast path, dead-letter handling, stream bridge"]
        REG["registry.#lt;domain#gt;<br/>equipment and device inventories, equipment profiles, schemas"]
        ACC["access.#lt;domain#gt;<br/>identity provider (OIDC), secrets, certificates, audit"]
        OBS["observe.#lt;domain#gt;<br/>metrics, logs, alerts, dashboards"]
    end
    OUT["Normalized telemetry events, threshold-breach fast path, collection health signals"]
    CMD["Approved commands, setpoints and probes from DataFabrica™ AI"]
    SRC --> EDG --> GTW --> PRC --> DLV
    CMD -.->|"Remote Command"| GTW
    GTW -.->|"commands, setpoints, probes"| EDG
    EDG -.->|"native protocol"| SRC
    REG -.- EDG
    REG -.- PRC
    ACC -.- GTW
    OBS -.- DLV
    DLV --> OUT
```

- Control flow: native equipment protocols enter at the top and leave as normalized telemetry at the bottom. TelemetryConnect™ AI is bidirectional: approved commands, setpoints and probes take the dashed Remote Command path back to the equipment.
- Sources: six source groups connect at the edge: equipment and tools, sensors and IoT, servers and storage, network devices, Power and Solar Grid, and Building and facility.
- Remote Command: a command from DataFabrica™ AI enters at the gateway, is dispatched by the edge adapters in the native protocol of the equipment, and its acknowledgment comes back as telemetry.
- Command safety: the gateway accepts a command only from a verified sender with the right tenant and role, the target is looked up in the equipment registry (semiconductor tools and building HVAC) or the device registry (all other devices), the registry holds the commands and limits allowed for each equipment profile, every command is written to the audit trail, and the equipment still applies its own remote-control state.
- Edge: adapters speak each equipment protocol and translate simple protocols into one unified telemetry format at the edge; SECS/GEM is carried as raw bytes in the same transport and translated by an adapter in the cluster.
- Resilience: edge collectors keep a store-and-forward buffer, so a network outage delays telemetry instead of losing it.
- Gateway: one ingress verifies every sender, then routes by tenant and equipment type.
- Pipelines: the five industry pipelines (semiconductor, data center, industrial, medical, telecom) each run separately, so a fault, a rollout or a scaling change in one does not touch the others; grid and facility pipelines follow the same pattern.
- Delivery: the event backbone is the primary, durable path; the threshold-breach fast path carries only simple threshold breaches, and the stream bridge hands backbone events to stream processing.
- Per-device-type routing: when the pipeline for a device type is not enabled, its records go to a dead-letter topic of their own, to be replayed once the pipeline is enabled.
- Shared services: registry, access and observe serve every domain.
- Deployment: everything inside the frame runs at your site.

## 2. TelemetryConnect™ AI Components

| Domain              | Capability                      | Service names                                                              |
|:--------------------|:--------------------------------|:---------------------------------------------------------------------------|
| `edge.<domain>`     | Collect at the equipment        | adapters.edge, collect.edge, filter.edge, buffer.edge                      |
| `gateway.<domain>`  | Receive and route               | ingress.gateway, verify.gateway, tenants.gateway, balance.gateway          |
| `process.<domain>`  | Validate, normalize, enrich     | semi.process, datacenter.process, industrial.process, medical.process      |
|                     |                                 | telecom.process, grid.process, facility.process                            |
| `deliver.<domain>`  | Hand off to consumers           | publish.deliver, fastpath.deliver, retry.deliver, bridge.deliver           |
| `registry.<domain>` | Know every device               | equipment.registry, devices.registry, profiles.registry                    |
|                     |                                 | connectors.registry, schemas.registry                                      |
| `access.<domain>`   | Identity, secrets, certificates | idp.access, secrets.access, certs.access, audit.access                     |
| `observe.<domain>`  | Watch the collection plane      | metrics.observe, logs.observe, alerts.observe, dashboard.observe           |

- Cards: each row is one domain.
- Remote Command: it adds no domain; a command, setpoint or probe is carried by services that already exist: command intake by ingress.gateway, sender and role check by verify.gateway, target lookup by equipment.registry (semiconductor tools and building HVAC) or devices.registry (all other devices), command limits by profiles.registry, protocol dispatch by adapters.edge and command audit by audit.access.
- Device emulators: part of TelemetryConnect™ AI, one per protocol family (SECS/GEM; OPC UA and Modbus; BACnet; Redfish and SNMP); each speaks the native protocol the way real equipment does, and the process-equipment emulator also accepts host-written parameters and recipes under its remote-control state, so both directions can be tested.
- Rows: the capability on the left, the service name it is addressed by on the right.
- Naming: read as `service.domain.<domain>`, for example `adapters.edge.<domain>`.
- Adapters: one per protocol family; most run at the edge and the SECS/GEM adapter runs in the cluster; connector extensions add proprietary protocols without changing the rest of the plane.
- Pipelines: one per industry, each run separately, for example semi.process for semiconductor.
- Registries: equipment.registry (Equipment inventory) holds semiconductor tools and building HVAC, categorized as equipment; devices.registry (Device inventory) holds all other devices; profiles.registry holds the Equipment profiles, one per equipment type, mapping its signals to the unified format and setting the commands and limits it allows.
- Dashboards: dashboard.observe serves the collection-plane dashboards.
- Stream bridge: hands backbone events to stream processing in the same unified format.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 4. Integration Architecture

```mermaid
flowchart LR
    subgraph BOUNDARY["Network boundary: no data path to any outside service"]
        direction LR
        EQ["Equipment and tools<br/>Sensors and IoT devices<br/>Servers and storage<br/>Network, power and building assets"]
        TC["TelemetryConnect™ AI (this product)<br/>connect, collect, deliver, command<br/>includes device emulators"]
        DF["DataFabrica™ AI (optional)<br/>cleanse, detect, act"]
        DL["DataFabrica™ Lakehouse (optional)<br/>govern, store"]
        EL["EqpLife Ontology™ (optional)<br/>equipment knowledge graph"]
        ENT["Corporate identity directory (OIDC)<br/>Site certificate authority<br/>Notification channels<br/>Other telemetry consumers"]
        EQ <-->|"OPC UA, SECS/GEM, MQTT, Modbus, BACnet, Redfish, SNMP, OTLP: telemetry in; commands, setpoints and probes back"| TC
        TC -->|"event backbone"| DF
        DF -.->|"approved commands"| TC
        TC -->|"raw history"| DL
        TC <-->|"equipment context"| EL
        TC <--> ENT
    end
    classDef product fill:#cfe8cf,stroke:#2e7d32,color:#000
    classDef thisproduct fill:#cfe0f5,stroke:#1565c0,color:#000
    class DF,DL,EL product
    class TC thisproduct
```

- Equipment: TelemetryConnect™ AI connects to plant equipment and devices over their native protocols in both directions: telemetry in; commands, setpoints and probes back.
- DataFabrica™ AI: receives the normalized telemetry on the event backbone, then cleanses, detects and acts; an approved process-control or recipe adjustment returns to the equipment only through TelemetryConnect™ AI.
- Device emulators: part of TelemetryConnect™ AI; they stand in for equipment during testing and onboarding, and physical equipment replaces them without a change to the pipelines.
- DataFabrica™ Lakehouse: lands the same backbone stream as raw history for governed storage.
- EqpLife Ontology™: supplies equipment identity and context, so collected data points map to known equipment, subsystems and sensors.
- Event backbone: TelemetryConnect™ AI holds no broker of its own; when it is installed without DataFabrica™ AI, you use your own message broker, or DataFabrica™ AI (recommended), whose `events` domain provides the event backbone shared by the suite. The broker is a choice, but equipment data collection and Remote Command always need TelemetryConnect™ AI.
- Suite: DataFabrica™ AI, DataFabrica™ Lakehouse and EqpLife Ontology™ are optional neighbors, while TelemetryConnect™ AI is optional to purchase but required for the suite to operate correctly; the unified format also serves your own telemetry consumers.
- Site systems: single sign-on, certificates, network zones and notification channels are yours and stay under your control.
- Boundary: every connection stays inside your network boundary.

## 6. License Information

<!-- BEGIN COMMON LICENSE SECTION -->

This Syntrixia® product is available under the free Metrologia License to Use. In short (the license text controls):

- Eligibility: 100 to 600 employees, counted together with all affiliates.
- On-premises only: run it on hardware you own and control at your own sites; no public cloud or third-party hosting.
- Internal use only: no resale, sublicensing, hosting for others or providing it as a service.
- No disclosure: no code or other artifact may be shown to anyone without Metrologia's prior written consent.
- Modifications: you may modify it for your own use and must share your modifications with Metrologia.
- Everything else: the general license governs all other use, including consulting and support.

Full terms and how to apply:

- [METROLOGIA-FREE-LICENSE.md](licenses/METROLOGIA-FREE-LICENSE.md)
- [METROLOGIA-LICENSE.md](licenses/METROLOGIA-LICENSE.md)
- [LICENSE-REQUEST.md](licenses/LICENSE-REQUEST.md)
- [Apply for the FREE License to Use](https://www.metrologia.io/apply_license.html)
- [Contact sales](https://www.metrologia.io/contact_sale.html)

<!-- END COMMON LICENSE SECTION -->
