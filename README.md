# Syntrixia® TelemetryConnect™ AI

**Document:** README.md

**Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.**

**Created:** 2026-11-28

Revision history: README-CHANGELOG.md

## 0. Solution Overview

Syntrixia® TelemetryConnect™ AI is the bidirectional equipment interface of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own plant. It works in both directions over OpenTelemetry and industry-specific protocols (OPC UA, SECS/GEM, MQTT, Modbus, BACnet, Redfish, SNMP and OTLP): it collects telemetry from equipment and devices from any vendor, and it passes commands, setpoints and probes back to that equipment. On the collection path it translates each native protocol into one unified, vendor-neutral telemetry format (at the edge for most protocols; SECS/GEM is carried as raw bytes and translated by an adapter in the cluster), filters and batches the data close to the equipment, buffers it through network outages, routes it by tenant and equipment type through per-industry pipelines that validate, normalize and enrich it, and delivers it on the event backbone at your site to DataFabrica™ AI and the rest of the suite. On the Remote Command path it accepts an approved command, setpoint or probe from DataFabrica™ AI, verifies the sender, tenant and role, checks the request against the commands and limits allowed for that equipment, records it in the audit trail, and sends it to the equipment in its native protocol. TelemetryConnect™ AI is optional to purchase but required for correct operation: it is the data collection path and the Remote Command path, and equipment connects to DataFabrica™ AI only through it. Device emulators are part of TelemetryConnect™ AI: they speak the same native protocols as real equipment, so you can test both paths and onboard a new equipment type before physical equipment is connected. Its `observe` domain is served by Syntrixia® ObserveSpace™, the observability product that every installed suite product shares. It is bundled as seven functional domains, each a group of services addressed by a domain-style name such as `edge.<domain>`; edge collectors sit in your plant network zones and the other domains run on a Kubernetes cluster at your site. The architecture is multitenant and multi-region: the tenant identifier travels on every record and drives routing, quotas and command authorization, and a multi-site deployment runs edge collectors at each site and one cluster per region under the same configuration model.

## 1. TelemetryConnect™ AI Architecture

```
   Equipment    Sensors     Servers and   Network     Power and    Building and
   and tools    and IoT     storage       devices     Solar Grid   facility
      | ^         | ^          | ^          | ^          | ^          | ^
      v :         v :          v :          v :          v :          v :
 +- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -+
 :                                                                                   :
 :  +----------------------------------------------------------+  +---------------+  :
 :  | edge.<domain>                                            |  | registry      |  :
 :  |   protocol adapters, edge collection, preprocessing,     |  | .<domain>     |  :
 :  |   store-and-forward buffering, command dispatch          |  | equipment,    |  :
 :  +----------------------------------------------------------+  | devices,      |  :
 :   ^ commands, probes |  one unified transport, encrypted       | profiles      |  :
 :   : and setpoints    v                                         +---------------+  :
 :  +----------------------------------------------------------+                     :
 :  | gateway.<domain>                                         |  +---------------+  :
 :  |   unified ingress, sender verification,                  |  | access        |  :
 :  |   routing by tenant and equipment type, command intake   |  | .<domain>     |  :
 :  +----------------------------------------------------------+  | identity,     |  :
 :                      |                                         | secrets,      |  :
 :                      v                                         | certificates  |  :
 :  +----------------------------------------------------------+  +---------------+  :
 :  | process.<domain>                                         |                     :
 :  |   per-industry pipelines: validate, normalize, enrich    |  +---------------+  :
 :  |   Semiconductor   wafer equipment                        |  | observe       |  :
 :  |   Data center     servers, storage, network              |  | .<domain>     |  :
 :  |   Industrial      plant, building, power                 |  | metrics, logs,|  :
 :  |   Medical         medical devices                        |  | alerts,       |  :
 :  |   Telecom         cellular network, network providers    |  | dashboards    |  :
 :  |   Grid, Facility  power and solar grid, building         |  +---------------+  :
 :  +----------------------------------------------------------+                     :
 :                      |                                                            :
 :                      v                                                            :
 :  +----------------------------------------------------------+                     :
 :  | deliver.<domain>                                         |                     :
 :  |   event publishing, low-latency fast path,               |                     :
 :  |   dead-letter handling, stream bridge                    |                     :
 :  +----------------------------------------------------------+                     :
 :                                                                                   :
 :  Remote Command: approved commands, setpoints and probes enter at the gateway     :
 :  On-premises: your plant network and a Kubernetes cluster on hardware             :
 :  your organization owns                                                           :
 +- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -+
        ^                        |
        :              +---------+--------------+----------------------+
        :              v                        v                      v
  Commands from        Normalized telemetry     Threshold-breach       Collection health
  DataFabrica™ AI      events                   fast path              signals

  | v  telemetry (collection path)      : ^  commands, setpoints and probes (Remote Command)
```

- Control flow: native equipment protocols enter at the top and leave as normalized telemetry at the bottom. TelemetryConnect™ AI is bidirectional: approved commands, setpoints and probes take the dashed Remote Command path back to the equipment.
- Sources: six source groups connect at the edge: equipment and tools, sensors and IoT, servers and storage, network devices, Power and Solar Grid, and Building and facility.
- Remote Command: a command from DataFabrica™ AI enters at the gateway, is dispatched by the edge adapters in the native protocol of the equipment, and its acknowledgment comes back as telemetry.
- Command safety: the gateway accepts a command only from a verified sender with the right tenant and role, the target is looked up in the equipment registry (semiconductor tools and building HVAC) or the device registry (all other devices), the registry holds the commands and limits allowed for each equipment profile, every command is written to the audit trail, and the equipment still applies its own remote-control state.
- Edge: adapters speak each equipment protocol and translate simple protocols into one unified telemetry format at the edge; SECS/GEM is carried as raw bytes in the same transport and translated by an adapter in the cluster.
- Resilience: edge collectors keep a store-and-forward buffer, so a network outage delays telemetry instead of losing it.
- Gateway: one ingress verifies every sender, then routes by tenant and equipment type.
- Pipelines: each industry pipeline runs separately, so a fault, a rollout or a scaling change in one does not touch the others; the diagram shows the seven: semiconductor, data center, industrial, medical, telecom, grid and facility.
- Delivery: the event backbone is the primary, durable path; the threshold-breach fast path carries only simple threshold breaches, and the stream bridge hands backbone events to stream processing.
- Per-device-type routing: when the pipeline for a device type is not enabled, its records go to a dead-letter topic of their own, to be replayed once the pipeline is enabled.
- Shared services: registry, access and observe serve every domain; the observe domain is served by Syntrixia® ObserveSpace™.
- Deployment: everything inside the dashed frame runs at your site.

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

Remote Command (commands, setpoints and probes):

| Remote Command step     | Carried by service   |
|:------------------------|:---------------------|
| Command intake          | `ingress.gateway`    |
| Sender and role check   | `verify.gateway`     |
| Equipment target lookup | `equipment.registry` |
| Device target lookup    | `devices.registry`   |
| Command limits          | `profiles.registry`  |
| Protocol dispatch       | `adapters.edge`      |
| Command audit           | `audit.access`       |

Device emulators (test and onboard without equipment):

| Emulated equipment  | Protocol family    |
|:--------------------|:-------------------|
| Process equipment   | SECS/GEM           |
| Plant controllers   | OPC UA, Modbus     |
| Building systems    | BACnet             |
| Servers and network | Redfish, SNMP      |
| IoT edge devices    | IoT edge framework |

- Remote Command: it adds no domain; a command, setpoint or probe is carried by services that already exist, and the target is looked up in the inventory its `entity_type` selects.
- Device emulators: part of TelemetryConnect™ AI, one per protocol family; each speaks the native protocol the way real equipment does, and the process-equipment emulator also accepts host-written parameters and recipes under its remote-control state, so both directions can be tested.
- Rows: the capability on the left, the service name it is addressed by on the right.
- Naming: read as `service.domain.<domain>`, for example `adapters.edge.<domain>`.
- Adapters: one per protocol family; most run at the edge and the SECS/GEM adapter runs in the cluster; connector extensions add proprietary protocols without changing the rest of the plane.
- Pipelines: one per industry, each run separately, for example semi.process for semiconductor.
- Inventories: equipment.registry (Equipment inventory) holds semiconductor equipment (tools) and building HVAC, categorized as equipment, and is backed by the equipment ontology of EqpLife Ontology™; devices.registry (Device inventory) holds all other devices and is backed by the device ontology; each record's `entity_type` decides which one holds it.
- Equipment profiles: profiles.registry holds one profile per equipment type, mapping that equipment's signals to the unified format and setting the commands and limits it allows.
- Dashboards: dashboard.observe serves the collection-plane dashboards in Syntrixia® ObserveSpace™.
- Stream bridge: hands backbone events to stream processing in the same unified format.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 3. Integration Architecture

### 3.1 Sequence Diagram

```
 Equipment    edge     gateway   process   deliver  registry   access   DataFabrica™ AI
     |          |         |         |         |         |         |           |
 == Connect ==  |         |         |         |         |         |           |
     |          |-------------------------------------->|         |           |   1. load equipment profile
     |<---------|         |         |         |         |         |           |   2. open session
 == Collect ==  |         |         |         |         |         |           |
     |--------->|         |         |         |         |         |           |   3. native telemetry
     |          #         |         |         |         |         |           |   4. translate or wrap, filter, batch
     |          |-------->|         |         |         |         |           |   5. forward
 == Normalize ==|         |         |         |         |         |           |
     |          |         |-------------------------------------->|           |   6. verify sender and tenant
     |          |         |-------->|         |         |         |           |   7. route by type
     |          |         |         #         |         |         |           |   8. validate, normalize, enrich
 == Deliver ==  |         |         |         |         |         |           |
     |          |         |         |-------->|         |         |           |   9. hand off
     |          |         |         |         |------------------------------>|  10. publish to event backbone
     |          |         |         |---------------------------------------->|  11. threshold breach on the fast path
     |          |         |         |         #         |         |           |  12. park rejected records
 == Command ==  |         |         |         |         |         |           |
     |          |         |<--------------------------------------------------|  13. approved command, setpoint or probe
     |          |         |-------------------------------------->|           |  14. verify sender, tenant and role; record in audit trail
     |          |         |---------------------------->|         |           |  15. registry by entity_type; check commands and limits
     |          |<--------|         |         |         |         |           |  16. dispatch
     |<---------|         |         |         |         |         |           |  17. native command
     |--------->|         |         |         |         |         |           |  18. acknowledgment
     |          |         |         |         |         |         |           |
```

`#` marks work done inside one domain.

- Scope: one reading followed end to end through four stages, then one command followed back to the equipment in the fifth.
- Connect: the edge collector registers as a standard client or host of the equipment protocol; nothing is installed on the equipment.
- Collect: simple protocols are translated at the edge before transport; SECS/GEM travels as raw bytes and is translated by an adapter in the cluster, so every step after translation handles one format.
- Forward: step 5 is encrypted and uses a single outbound port; while the link is down the edge buffer holds the data. Step 16 returns over the session the edge collector opened, so the plant zone needs no inbound port.
- Normalize: records are checked against the schema and enriched with tenant, site and equipment identity.
- Deliver: DataFabrica™ AI and other consumers read from the event backbone; the fast path does not wait for it.
- Rejected records: they are parked for inspection and replay, never silently dropped.
- Command: step 13 arrives already approved in DataFabrica™ AI; steps 14 and 15 are the checks TelemetryConnect™ AI adds: a verified sender with the right tenant and role, a target found in the registry its `entity_type` selects (`equipment.registry` for semiconductor tools and building HVAC, `devices.registry` for all other devices), a command the equipment profile allows, a setpoint inside its limits, and an audit record. A request that fails a check is refused and reported, never sent.
- Probe: an on-demand status or reachability request follows the same steps.
- Acknowledgment: the equipment accepts or refuses the command under its own remote-control state; the answer and the readings that follow return as telemetry through steps 3 to 10.

### 3.2 Integration Architecture

```
 ---- Network boundary: no data path to any outside service ---------------------------------------

  Equipment and tools ---------+    +---------------------------+
    OPC UA, SECS/GEM, Modbus   |    | TelemetryConnect™ AI      |                +-----------------------+
  Sensors and IoT devices -----+    | this product              |-- event ------>| DataFabrica™ AI       |
    MQTT, OPC UA               +<-->|                           |   backbone     | cleanse, detect, act, |
  Servers and storage ---------+    | edge  gateway  process    |<- approved ----| land raw records      |
    Redfish, OTLP              |    | deliver  registry         |   commands     +-----------+-----------+
  Network, power and building -+    | access  observe           |                            v
    SNMP, BACnet                    |                           |                +-----------------------+
                                    | connect, collect,         |                | DataFabrica™ Lakehouse|
                                    | deliver, command          |                | govern, store         |
                                    | includes device emulators |                +-----------------------+
                                    |                           |<- equipment -->| EqpLife Ontology™     |
                                    |                           |   context      | equipment knowledge   |
                                    |                           |                | graph                 |
                                    |                           |                +-----------------------+
                                    |                           |-- collection ->| ObserveSpace™         |
                                    |                           |   health       | metrics, logs, alerts,|
                                    +-------------+-------------+                | dashboards            |
                                                  |                              +-----------------------+
        +----------------+----------------+-------+--------+----------------+
        v                v                v                v                v
   Corporate        Site             Plant network    Notification     Other telemetry
   identity         certificate      zones            channels         consumers
   directory        authority        one encrypted    collection       open telemetry
   single sign-on   mutual TLS       outbound port    health alerts    format
   (OIDC)           certificates

  <-->  telemetry in; commands, setpoints and probes back to the equipment

 --------------------------------------------------------------------------------------------------
```

- Equipment: TelemetryConnect™ AI connects to plant equipment and devices over their native protocols in both directions: telemetry in; commands, setpoints and probes back.
- DataFabrica™ AI: receives the normalized telemetry on the event backbone, then cleanses, detects and acts; an approved process-control command or parameter setpoint returns to the equipment only through TelemetryConnect™ AI.
- Device emulators: part of TelemetryConnect™ AI; they stand in for equipment during testing and onboarding, and physical equipment replaces them without a change to the pipelines.
- DataFabrica™ Lakehouse: TelemetryConnect™ AI does not write to it; DataFabrica™ AI lands the raw records from the event backbone into the lakehouse for governed storage.
- EqpLife Ontology™: supplies equipment identity and context, so collected data points map to known equipment, subsystems and sensors.
- ObserveSpace™: serves the `observe` domain; TelemetryConnect™ AI sends it collector health, queue and routing alerts, and the telemetry pipeline and equipment dashboards.
- Event backbone: TelemetryConnect™ AI holds no broker of its own; when it is installed without DataFabrica™ AI, you use your own message broker, or DataFabrica™ AI (recommended), whose `events` domain provides the event backbone shared by the suite. The broker is a choice, but equipment data collection and command return always need TelemetryConnect™ AI.
- Suite: DataFabrica™ AI, DataFabrica™ Lakehouse and EqpLife Ontology™ are optional neighbors, while TelemetryConnect™ AI is optional to purchase but required for the suite to operate correctly; the unified format also serves your own telemetry consumers.
- Site systems: single sign-on, certificates, network zones and notification channels are yours and stay under your control.
- Data boundary: every connection stays inside your network boundary, with no data path to any outside service.

### 3.3 Solution Configuration

```
  Configuration sources            Controlled rollout               Running collection plane
 +--------------------------+     +---------------------------+    +------------------------------+
 | Site deployment values   |--+  | Versioned configuration   |    | One namespace group per      |
 | domain name, storage     |  +->| repository, reviewed      |    | domain:                      |
 | class, replicas,         |  |  | changes                   |    |  edge     gateway  process   |
 | network zones            |  |  +-------------+-------------+    |  deliver  registry access    |
 +--------------------------+  |                v                  |  observe                     |
 | Tenant definitions       |--+  +---------------------------+    |                              |
 | tenant id, quotas,       |  |  | Validation                |    | Per-tenant isolation:        |
 | routing, regions         |  |  | schema check, policy      |    |  tenant id on every record,  |
 +--------------------------+  |  | check, dry run            |    |  routing, quotas             |
 | Collection definitions   |--+  +-------------+-------------+    |                              |
 | profiles, protocols,     |                   v                  | Applied per edge collector:  |
 | sampling, filters,       |     +---------------------------+    |  equipment profiles,         |
 | schemas, allowed commands|     | Packaged rollout          |--->|  sampling, filters, commands |
 +--------------------------+     | one deployment package    |    |                              |
 | Secrets                  |     | per domain                |    | Applied by rolling update:   |
 | credentials and          |     +---------------------------+    |  pipelines, routing,         |
 | certificates, held in    |                                      |  capacity                    |
 | the secrets manager      |------- secret references only ------>|                              |
 +--------------------------+                                      +------------------------------+
```

Deployment profiles (same configuration model at every size):

| Deployment profile | Shape                                        |
|:-------------------|:---------------------------------------------|
| Pilot              | single site, one edge zone, a few protocols  |
| Production         | replicated gateway, autoscaled pipelines     |
| Multi-site         | edge collectors per site, cluster per region |

- Source: site values, tenant definitions and collection definitions are kept in a versioned repository.
- Rollout: changes are validated, then rolled out one domain at a time.
- Secrets: equipment credentials and certificates stay in the secrets manager and are only referenced.
- Multitenancy: each tenant definition sets its tenant id, quotas, routing and regions; the tenant identifier travels on every record and drives routing and quotas, the gateway verifies the sender and tenant of every record, and a command is accepted only for the tenant and role of its sender.
- Multi-region: a multi-site deployment runs edge collectors at each site and one cluster per region under the same configuration model; a tenant's telemetry is routed to the regions its definition names.
- Edge changes: equipment profiles, sampling, filters and allowed commands are applied per edge collector.
- Commands: the commands, setpoint limits and probes allowed for each equipment profile are part of the collection definitions, so they are reviewed, validated and rolled out like any other change; a command that is not defined is refused.
- Emulators: a pilot can start against device emulators and move to physical equipment by changing endpoints only.
- Cluster changes: pipeline, routing and capacity changes roll through updates.
- Scale: the same model scales from a single-zone pilot to multi-site production.
- Sizing: workload dependent; Metrologia can advise.

## 4. License Information

<!-- BEGIN COMMON LICENSE SECTION -->

This Syntrixia® product is available under the free Metrologia License to Use. In short (the license text controls):

- Eligibility: 100 to 3000 employees, counted together with all affiliates.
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
