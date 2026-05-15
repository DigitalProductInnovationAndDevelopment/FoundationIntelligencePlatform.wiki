# System Architecture Overview
This diagram represents the proposed architecture we intend to employ for the project. Please note that this design is subject to change as the project evolves.

A key feature of this blueprint is that it remains tech-agnostic. We have purposefully defined the specific technology stack in a separate document. This decoupling allows for rapid local prototyping and experimentation before we commit to a final deployment environment.

```mermaid
graph LR
    %% Externe Ebene
    subgraph ExternalSources["External Data Environment"]
        APIs["Public Data APIs"]
        Websites["Web Resources / Reports"]
    end

    %% Ingestion Layer
    subgraph Ingestion["Data Acquisition Layer"]
        Trigger["Scheduler / Event Trigger"]
        Collectors["Data Collection Services (Scrapers)"]
    end

    %% Data Management Layer
    subgraph Storage["Data Management Layer"]
        RawStorage[("(File Storage: Raw Zone)")]
        Transformer["Data Transformation Service (ETL)"]
        ProcStorage[("(File Storage: Processed Zone)")]
    end

    %% Intelligence Layer
    subgraph Intelligence["Intelligence Layer"]
        AIService["AI & Analytics Service (Forecasts)"]
        InsightStorage[("(File Storage: Insight Zone)")]
    end

    %% Analytics & Presentation
    subgraph Application["Insight & Application Layer"]
        QueryEngine["Query Engine / SQL Interface"]
        Dashboard["Interactive Visualization UI"]
    end

    %% Logische Flüsse
    APIs -.-> Collectors
    Websites -.-> Collectors
    Trigger -->|Initiate| Collectors
    Collectors -->|Write| RawStorage
    RawStorage -->|Input| Transformer
    Transformer -->|Write Optimized Data| ProcStorage
    
    %% AI Fluss
    ProcStorage -->|Input Data| AIService
    AIService -->|Write Results| InsightStorage
    
    %% UI Fluss
    ProcStorage --- QueryEngine
    InsightStorage --- QueryEngine
    QueryEngine -->|Data Provisioning| Dashboard
    User((Consultant)) -->|Query / Interact| Dashboard

    %% Styling
    style Ingestion fill:#f5f5f5,stroke:#333
    style Storage fill:#e1f5fe,stroke:#01579b
    style Intelligence fill:#fff9c4,stroke:#fbc02d,stroke-dasharray: 5 5
    style Application fill:#e8f5e9,stroke:#2e7d32
```