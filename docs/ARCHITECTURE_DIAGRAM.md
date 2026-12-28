<!-- git-diagrams:v2:c8b167e97aaff81a -->
# Architecture

This repository contains simple data files defining allowlist and blocklist entries. It serves as a static dataset or configuration source for filtering mechanisms. The files are read by external systems to enforce access control or filtering rules.

## Overview

```mermaid
%%{init: {"theme": "default", "themeVariables": {"lineColor": "#1f2937", "clusterBkg": "#f7f7f7", "clusterBorder": "#d4d4d8", "edgeLabelBackground": "#f0e6ff"}, "flowchart": {"curve": "basis", "nodeSpacing": 32, "rankSpacing": 58}}}%%
flowchart TD
  subgraph CANVAS[" "]
  direction TD
  subgraph G1["Data Files"]
    n0["Allowlist Data<br/>[allowlist]"]:::k_config
    n1["Blocklist Data<br/>[blocklist]"]:::k_config
  end
  subgraph G2["Consumers"]
    n2(("External Consumer System")):::k_client
  end
  n2 -->|"reads allowlist data"| n0
  n2 -->|"reads blocklist data"| n1
  end
  style CANVAS fill:#f0e6ff,stroke:#f0e6ff
  classDef k_client fill:#e0e7ff,stroke:#4f46e5,color:#312e81
  classDef k_external fill:#e0e7ff,stroke:#4f46e5,color:#312e81
  classDef dir fill:#e0e7ff,stroke:#4f46e5,color:#312e81
  classDef ext fill:#e0e7ff,stroke:#4f46e5,color:#312e81
  classDef k_service fill:#dbeafe,stroke:#2563eb,color:#172554
  classDef repo fill:#dbeafe,stroke:#2563eb,color:#172554
  classDef svc fill:#dbeafe,stroke:#2563eb,color:#172554
  classDef k_provider fill:#fef3c7,stroke:#d97706,color:#78350f
  classDef db fill:#fef3c7,stroke:#d97706,color:#78350f
  classDef k_datastore fill:#ccfbf1,stroke:#0f766e,color:#134e4a
  classDef k_sync fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef tool fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef k_job fill:#ffe4e6,stroke:#e11d48,color:#881337
  classDef k_config fill:#f8fafc,stroke:#334155,color:#0f172a
  classDef k_other fill:#f8fafc,stroke:#334155,color:#0f172a
  classDef file fill:#f8fafc,stroke:#334155,color:#0f172a
  classDef more fill:#fff8c5,stroke:#d4a72c,color:#4d2d00
```

## Compact view

```mermaid
flowchart TD
  subgraph G1["Data Files"]
    n0["Allowlist Data<br/>[allowlist]"]:::k_config
    n1["Blocklist Data<br/>[blocklist]"]:::k_config
  end
  subgraph G2["Consumers"]
    n2(("External Consumer System")):::k_client
  end
  n2 -->|"reads allowlist data"| n0
  n2 -->|"reads blocklist data"| n1
  classDef k_client fill:#2e1065,stroke:#a78bfa,color:#ede9fe
  classDef k_service fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff,stroke-width:2px
  classDef k_provider fill:#422006,stroke:#d4a72c,color:#fef3c7
  classDef k_external fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
  classDef k_datastore fill:#431407,stroke:#f59e0b,color:#fde68a
  classDef k_sync fill:#052e16,stroke:#22c55e,color:#dcfce7
  classDef k_job fill:#450a0a,stroke:#f87171,color:#fee2e2
  classDef k_config fill:#1c2028,stroke:#64748b,color:#e2e8f0
  classDef k_other fill:#1c2028,stroke:#475569,color:#cbd5e1
```
