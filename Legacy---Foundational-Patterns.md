Point-to-Point (P2P)**
```mermaid
graph LR
    A[Student DB] --"FTP/SFTP<br>CSV Fixed-width<br>Basic Auth"--> B[Finance System]
    style A fill:#ffb347,stroke:#333
    style B fill:#ff6961,stroke:#333
    click A "**Error Handling**: Manual file recovery<br>**Monitoring**: Log scraping" "Tooltip"
```

2 Batch Processing

```mermaid
graph LR
    S[(SIS Database)] -->|"JDBC<br>XML Transform<br>VPN Tunnel"| E[Informatica]
    E -->|"Daily Load<br>Dead Letter Files"| D[(Data Mart)]
    style S fill:#b2d3c2,stroke:#333
    style D fill:#84b6f4,stroke:#333
    click E "**Monitoring**: Custom SQL alerts<br>**SLA**: 8h batch window" "Tooltip"
```

3. Shared Database
```mermaid
graph TD
    P[Portal] --"SQL*Net<br>Row Locks<br>Stored Procs"--> DB[(Oracle RAC)]
    F[Finance] --> DB
    style DB fill:#fdcae1,stroke:#333
    click DB "**Scalability**: $25K/node<br>**Compliance**: Shared PII risk" "Tooltip"
```
Deployment Architecture 
```mermaid
graph LR
    subgraph Legacy Ecosystem
        P2P[FTP Connections] --> Batch
        Batch[ETL Jobs] --> SharedDB[(Oracle)]
        SharedDB --> P2P
    end
    style Legacy Ecosystem fill:#ffecec,stroke-dasharray: 5 5
```
Modernization Path:
```mermaid
graph LR
    Legacy -->|"APIs replace<br>40% of P2P"| Hybrid
    Hybrid -->|"Cloud ETL<br>reduces batch"| Modern
    style Legacy fill:#ff9999
    style Modern fill:#99ff99
```


