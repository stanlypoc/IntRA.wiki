```mermaid
flowchart LR
    A["Client\n(HTTP/JSON)"] --> B["MuleSoft API\n(REST/OAuth 2.0)"]
    B --> C{"DataWeaveJSON Transformation"}
    C --> D[(Database/PostgreSQL)]
    C --> E[External REST Service]
    D --> B
    E --> B
    B --> A
```
```mermaid
flowchart LR
    A["Client\n(HTTP/JSON)"] --> B["MuleSoft API\n(REST-to-SOAP Gateway)"]
    B --> C{"DataWeave\nJSON→XML"}
    C --> D["SOAP Service\n(WS-Security)"]
    D --> E{"DataWeave\nXML→JSON"}
    E --> A
    B --> A
```