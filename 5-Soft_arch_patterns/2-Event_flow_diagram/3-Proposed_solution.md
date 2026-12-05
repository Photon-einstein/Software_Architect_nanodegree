## Event Flow Diagram of a centralized security and HVAC system

```mermaid
graph TB
    subgraph Data Sources
        TS[Temperature Sensors]
        HS[Humidity Sensors]
        AQ[Air Quality Sensors]
        OS[Occupancy Sensors]
        WX[Weather API]
    end

    subgraph Ingestion Layer
        SDI[Sensor Data Ingestion]
    end

    subgraph Event Platform
        ESP[Event Streaming Platform]
    end

    subgraph Processing Engines
        RTA[Real-time Analytics]
        HDP[Historical Data Processor]
        MLP[ML Prediction Service]
    end

    subgraph Response Systems
        HCS[HVAC Control Service]
        VCS[Ventilation Control Service]
        AMS[Alert Management Service]
        EOS[Energy Optimization Service]
        BMD[Building Management Dashboard]
    end

    subgraph Storage
        TSDB[(Time Series Database)]
        ML_Store[(ML Model Store)]
    end

    %% Data ingestion flows
    TS --> |temp.reading| SDI
    HS --> |humidity.reading| SDI
    AQ --> |air_quality.reading| SDI
    OS --> |occupancy.detected| SDI
    WX --> |weather.updated| SDI

    SDI --> ESP

    %% Real-time processing
    ESP --> |sensor.*| RTA
    ESP --> |weather.*| RTA

    %% Historical processing
    ESP --> |sensor.*| HDP
    ESP --> |sensor.*| TSDB

    %% ML processing
    HDP --> |patterns.identified| MLP
    TSDB --> MLP
    MLP --> ML_Store

    %% Response flows
    RTA --> |climate.adjustment_needed| HCS
    RTA --> |ventilation.adjustment_needed| VCS
    RTA --> |threshold.exceeded| AMS
    RTA --> |live.metrics| BMD

    MLP --> |prediction.climate_demand| ESP
    MLP --> |prediction.energy_usage| EOS

    %% Secondary event flows
    HCS --> |hvac.adjusted| ESP
    VCS --> |ventilation.adjusted| ESP
    AMS --> |alert.triggered| ESP
    EOS --> |schedule.optimized| ESP

    %% Dashboard updates
    ESP --> |hvac.adjusted| BMD
    ESP --> |alert.triggered| BMD
    ESP --> |schedule.optimized| BMD
```
