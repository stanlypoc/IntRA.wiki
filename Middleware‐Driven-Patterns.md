1 Enterprise Service Bus (ESB)

```mermaid
graph LR
    A[Core Banking] --"SOAP/HTTPS<br>SWIFT↔ISO20022"--> ESB[[ESB]]
    ESB --"WS-SecurityPolicy<br>XSLT 2.0"--> B[Payment Hub]
    ESB --"JMS/AMQP<br>ACID Transactions"--> C[Fraud Detection]
    style ESB fill:#005f86,stroke:#333,stroke-width:2px
    click ESB "**SLA**: 99.99%<br>**Monitoring**: IBM Tivoli<br>**Resiliency**: Hot Standby" "Tooltip"
```
```mermaid
gantt
    title 5-Year Modernization Plan
    section Cost Reduction
    Legacy Decom :active, 2024-01-01, 2025-07-01, -€1.2M
    Cloud Shift :active, 2025-07-01, 2027-07-01, -€2.8M
    section CapEx Elimination
    Hardware Refresh :crit, 2026-07-01, 2027-07-01, €0




```

```mermaid
graph BT
    subgraph SOA_Governance
        S1[AccountService] --"WSDL 2.0<br>PSD2 Compliant"--> UDDI
        S2[PaymentInitiation] --> UDDI[[UDDI]]
    end
    Mobile --> UDDI
    style UDDI fill:#ffd700,stroke:#333
    click UDDI "**Performance**: 200ms @p99<br>**Tooling**: CA Layer7" "Tooltip"
```
2 Message Queues (Financial Grade)**
```mermaid
graph LR
    P[Trade Platform] --"AMQP 1.0<br>FIXML"--> Q[(Solace)]
    Q --"TLS 1.2+HSM<br>DLQ with replay"--> C1[Risk Engine]
    Q --> C2[Reporting]
    style Q fill:#4b0082,stroke:#fff
    click Q "**Throughput**: 50K msg/sec<br>**Compliance**: MiFID II audit logs" "Tooltip"
```