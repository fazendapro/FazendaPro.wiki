## Architecture Overview

```mermaid
graph TD
    A[Cliente Navegador] -->|HTTP| B[Frontend React]
    B -->|Requisições API| C[Backend Nest.js]
    B --> D[Projeto Heroku Frontend Sem Container]
    C --> E[Projeto Heroku Backend Dockerizado]
    E --> F[Heroku Platform]
    D --> F
    C -->|Conexão| G[(JawsDB MySQL)]
    E --> G

    subgraph Aplicação
        B
        C
    end

    subgraph Infraestrutura Heroku
        D
        E
        F
        G
    end
```