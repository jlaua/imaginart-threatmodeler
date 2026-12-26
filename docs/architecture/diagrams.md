# Diagramas objetivo (sujetos a G0/G2)
```mermaid
flowchart TD
 U[Arquitecto / revisor] --> W[Web/API]
 W --> I[Entra OIDC / RBAC por proyecto]
 W --> P[Proyectos y revisiones]
 P --> D[Diagramas]
 D --> E[Motor STRIDE y reglas versionadas]
 E --> R[Riesgos y controles]
 R --> C[Cumplimiento y reportes]
 M[Cliente MCP] --> W
 P --> DB[(PostgreSQL propuesto)]
 E --> DB
```
```mermaid
erDiagram
 PROJECT ||--o{ MODEL : contains
 MODEL ||--o{ REVISION : versions
 REVISION ||--o{ COMPONENT : contains
 REVISION ||--o{ FLOW : contains
 REVISION ||--o{ BOUNDARY : contains
 REVISION ||--o{ THREAT : analysis
 RULE_VERSION ||--o{ THREAT : generates
 THREAT ||--o{ RISK_ASSESSMENT : evaluates
 THREAT ||--o{ MITIGATION : handles
```
```mermaid
sequenceDiagram
 actor U as Usuario
 participant A as API
 participant J as Worker
 participant D as Base de datos
 U->>A: POST analyses con revisión
 A->>A: Autorizar proyecto y fijar reglas
 A->>J: Encolar job
 A-->>U: Job ID
 J->>D: Leer revisión y reglas fijadas
 J->>J: Evaluar STRIDE determinista
 J->>D: Persistir amenazas idempotentes
 U->>A: GET jobs/id
 A-->>U: Resultado autorizado
```
No representan código operativo. Validar renderizado, límites y trazabilidad en G2.
