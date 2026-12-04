## Solution Architecture Diagram of a centralized security and HVAC system

```mermaid
---
config:
  theme: base
  look: classic
  themeVariables:
    actorBkg: '#333333'
    actorTextColor: '#ffffff'
---
architecture-beta
    group sys(cloud)[Security and HVAC system]

    service dash(internet)[Web Dashboard] in sys
    service api(server)[API Gateway] in sys
    service ingestion(server)[Device Ingestion Service] in sys
    service bus(server)[Event Bus] in sys
    service control(server)[Central Control Service] in sys
    service accounts(database)[Relational DB - User Accounts] in sys
    service history(database)[Time Series DB - Occupancy History] in sys
    service sensor(server)[Occupancy Sensor]
    service devices(server)[Lighting and A/C Devices]

    dash:R --> L:api
    api:R --> L:control
    sensor:R --> L:ingestion
    ingestion:R --> L:bus
    bus:T --> B:control
    control:R --> L:accounts
    control:B --> T:history
    control:T --> B:devices

```

The API Gateway forwards dashboard requests to the Central Control Service.
The Device Ingestion Service publishes occupancy events to the Event Bus, which
the controller consumes asynchronously. The controller validates and transforms
the data, adjusts lighting and A/C targets using configured occupancy values, and
writes occupancy history to the time-series database. It also accesses the
relational database for user accounts.
