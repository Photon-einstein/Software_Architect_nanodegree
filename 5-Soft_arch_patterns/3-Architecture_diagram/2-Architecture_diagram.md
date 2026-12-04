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
architecture-beta
    group api(cloud)[API]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db

```
