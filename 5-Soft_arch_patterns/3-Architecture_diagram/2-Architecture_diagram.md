## Solution Architecture Diagram of a centralized security and HVAC system

```mermaid
---
config:
  theme: base
  look: classic
  architecture:
    nodeSeparation: 150
    idealEdgeLengthMultiplier: 2.5
  themeVariables:
    actorBkg: '#333333'
    actorTextColor: '#ffffff'
    archGroupBorderColor: '#949494'
---
architecture-beta
    group sys(cloud)[Security and HVAC system]
    group databases(database)[Databases] in sys

    service dash(internet)[Web Dashboard] in sys
    service api(server)[API Gateway] in sys
    service ingestion(server)[Device Ingestion Service] in sys
    service bus(server)[Event Bus] in sys
    service control(server)[Central Control Service] in sys
    service accounts(database)[Relational DB User Accounts] in databases
    service history(database)[Time Series DB Occupancy History] in databases
    service sensor(server)[Occupancy Sensor]
    service devices(server)[Lighting and AC Devices]

    dash:R --> L:api
    api:R --> L:control
    sensor:R --> L:ingestion
    ingestion:R --> L:bus
    bus:T --> B:control
    control:R --> L:accounts
    control:B --> T:history
    control:T --> B:devices

    align column devices control bus
    align row api dash control
    align row sensor ingestion bus accounts history

```

- The API Gateway forwards dashboard requests to the Central Control Service.
- Device Ingestion Service is responsible for receiving reported data from
  device sensors and publishes occupancy events to the Event Bus, which
  the controller consumes asynchronously.
- The controller validates and transforms the data, adjusts lighting and A/C
  targets using configured occupancy values, and writes occupancy history
  to the time-series database. It also accesses the relational database for
  user accounts.
