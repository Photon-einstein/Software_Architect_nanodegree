## Sequence Diagram of a centralized security and HVAC system

```mermaid
---
config:
  theme: base
  look: classic
  themeVariables:
    actorBkg: '#333333'
    actorTextColor: '#ffffff'
---
sequenceDiagram
  autonumber
  actor User
  participant API as API Gateway
  participant Server as Central Server
  participant Maglock as Maglock device

  User->>API: Login
  API->>Server: Request of login from an user.
  alt User authenticated
    Server-->>API: User authenticated
    API-->>User: User authenticated
    User->>API: Issue start command to Maglock
    API->>Server: Issue start command to Maglock

    alt User is authorized
      Server-->>API: User is authorized
      API-->>User: User is authorized
      Server->>Maglock: Issue start order
      activate Maglock
      Maglock-->>Server: Maglock started
      deactivate Maglock
      Server-->>API: Maglock started
      API-->>User: Maglock started

    else User isn't authorized
      Server-->>API: User isn't authorized
      API-->>User: User isn't authorized
    end

  else User not recognized
    Server-->>API: User not authenticated
    API-->>User: User not authenticated
  end
```
