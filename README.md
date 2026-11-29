# Syntrixia® TelemetryConnect™ AI

Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.

## 0. Solution Overview

Syntrixia® TelemetryConnect™ AI is the equipment-connectivity and telemetry-collection layer of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own plant. It connects equipment and devices from any vendor over standard industrial, data-center and network protocols (OPC UA, SECS/GEM, MQTT, Modbus, BACnet, Redfish, SNMP and OTLP), translates each native protocol into one unified, vendor-neutral telemetry format, filters and batches the data close to the equipment, buffers it through network outages, routes it by tenant and equipment type through per-industry pipelines that validate, normalize and enrich it, and delivers it on an event backbone to DataFabrica™ AI and the rest of the suite. It is bundled as seven functional domains, each a group of services addressed by a domain-style name such as `edge.<domain>`; edge collectors sit in your plant network zones and the other domains run on a Kubernetes cluster at your site.

## 1. TelemetryConnect™ AI Architecture

```mermaid
flowchart TB
    SRC["Equipment and tools, sensors and IoT, servers and storage, network devices, power and facility"]
    subgraph SITE["Your site: plant network and cluster on hardware your organization owns"]
        EDG["edge.#lt;domain#gt;<br/>protocol adapters, collection, preprocessing, buffering"]
        GTW["gateway.#lt;domain#gt;<br/>unified ingress, sender verification, tenant and type routing"]
        PRC["process.#lt;domain#gt;<br/>per-industry pipelines: validate, normalize, enrich"]
        DLV["deliver.#lt;domain#gt;<br/>event publishing, fast path, dead-letter handling"]
        REG["registry.#lt;domain#gt;<br/>equipment inventory, profiles, schemas"]
        ACC["access.#lt;domain#gt;<br/>identity provider (OIDC), secrets, certificates, audit"]
        OBS["observe.#lt;domain#gt;<br/>metrics, logs, alerts, dashboards"]
    end
    OUT["Normalized telemetry events, threshold-breach fast path, collection health signals"]
    SRC --> EDG --> GTW --> PRC --> DLV
    REG -.- EDG
    REG -.- PRC
    ACC -.- GTW
    OBS -.- DLV
    DLV --> OUT
```

- Control flow: native equipment protocols enter at the top and leave as normalized telemetry at the bottom.
- Edge: adapters translate each protocol into one unified format and keep a store-and-forward buffer, so an outage delays telemetry instead of losing it.
- Routing: one gateway verifies every sender and routes by tenant and equipment type to per-industry pipelines that run separately.
- Delivery: the event backbone is the primary, durable path; the fast path carries only simple threshold breaches.
- Shared services: registry, access and observe serve every domain.
- Deployment: everything inside the frame runs at your site.

## 2. TelemetryConnect™ AI Components

| Domain              | Capability                      | Service names                                                              |
|:--------------------|:--------------------------------|:---------------------------------------------------------------------------|
| `edge.<domain>`     | Collect at the equipment        | adapters.edge, collect.edge, filter.edge, buffer.edge                      |
| `gateway.<domain>`  | Receive and route               | ingress.gateway, verify.gateway, tenants.gateway, balance.gateway          |
| `process.<domain>`  | Validate, normalize, enrich     | semi.process, datacenter.process, industrial.process, medical.process      |
| `deliver.<domain>`  | Hand off to consumers           | publish.deliver, fastpath.deliver, retry.deliver, bridge.deliver           |
| `registry.<domain>` | Know every device               | devices.registry, profiles.registry, connectors.registry, schemas.registry |
| `access.<domain>`   | Identity, secrets, certificates | idp.access, secrets.access, certs.access, audit.access                     |
| `observe.<domain>`  | Watch the collection plane      | metrics.observe, logs.observe, alerts.observe, dash.observe                |

- Cards: each row is one domain.
- Rows: the capability on the left, the service name it is addressed by on the right.
- Naming: read as `service.domain.<domain>`, for example `adapters.edge.<domain>`.
- Extensibility: one adapter serves each protocol family, and connector extensions add proprietary protocols without changing the rest of the plane.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 4. Integration Architecture

```mermaid
flowchart LR
    subgraph BOUNDARY["Network boundary: no data path to any outside service"]
        direction LR
        EQ["Equipment and tools<br/>Sensors and IoT devices<br/>Servers and storage<br/>Network, power and building assets"]
        TC["TelemetryConnect™ AI (this product)<br/>connect, collect, deliver"]
        DF["DataFabrica™ AI<br/>cleanse, detect, act"]
        DL["DataFabricaLakehouse™<br/>govern, store"]
        EL["EqpLife Ontology™<br/>equipment knowledge graph"]
        ENT["Corporate identity directory (OIDC)<br/>Site certificate authority<br/>Notification channels<br/>Other telemetry consumers"]
        EQ -->|"OPC UA, SECS/GEM, MQTT, Modbus, BACnet, Redfish, SNMP, OTLP"| TC
        TC -->|"event backbone"| DF
        TC -->|"raw history"| DL
        TC <-->|"equipment context"| EL
        TC <--> ENT
    end
    classDef product fill:#cfe8cf,stroke:#2e7d32,color:#000
    classDef thisproduct fill:#cfe0f5,stroke:#1565c0,color:#000
    class DF,DL,EL product
    class TC thisproduct
```

- Inputs: TelemetryConnect™ AI connects to plant equipment over native protocols and translates them into one unified format.
- Suite: it hands normalized telemetry to DataFabrica™ AI on the event backbone; DataFabricaLakehouse™ lands the same stream as raw history; each suite product can be adopted alone.
- Equipment context: EqpLife Ontology™ supplies equipment identity and context.
- Enterprise: single sign-on, site certificates, notification channels and other telemetry consumers connect through open interfaces.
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
