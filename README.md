## Intelligent Automatic Door System – Flowchart

```mermaid
flowchart TD
    A[Start] --> B[Initialize AVR Ports]
    B --> C[Read Door Status Switch PC5]
    C --> D{Is Door Open?}
    D -- Yes --> E[Motor ON PA7]
    E --> F[LED ON PB0]
    F --> C
    D -- No --> G[Motor OFF PA7]
    G --> H[LED OFF PB0]
    H --> C
