## Event Flow Diagram of a centralized security and HVAC system

```mermaid
---
config:
  theme: base
  look: classic
  themeVariables:
    actorBkg: '#333333'
    actorTextColor: '#ffffff'
---
flowchart LR
  subgraph Sensor_group[Sensor]
    Sensor[Occupancy Sensor]
  end

  subgraph Services
    Ingestion_service[Device Ingestion Service]
    subgraph Central_Controller[Central Controller]
      Process[Validate and transform occupancy data]
      Adjust[Adjust lighting and A/C targets using configured occupancy values]
    end
  end

  subgraph Bus
    Event_bus[Event Bus]
  end

  subgraph Database_group[Database]
    Database[Time series database]
  end

  Sensor -->|Occupancy data| Ingestion_service
  Ingestion_service -.->|Publish occupancy event| Event_bus
  Event_bus -.->|Consume occupancy event| Process

  Process -->|Valid processed data| Adjust
  Process -->|Write occupancy history| Database
```
