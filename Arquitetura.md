## Architecture Overview

```mermaid
graph TD
    A[Cliente Navegador] -->|HTTP| B[Frontend React <br> Sem Container]
    B -->|API REST| D[Backend NestJS <br> Dockerizado]
    D -->|Cache Local| E[Redis <br> No Mesmo Container]
    D -->|Heroku Add-on| G[(JawsDB MySQL)]

    subgraph Infraestrutura Heroku
        B
        D
        E
    end
```