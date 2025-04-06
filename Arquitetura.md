## Architecture Overview

```mermaid
graph TD
    A[Cliente Navegador] -->|HTTP| B[Projeto Heroku Frontend Sem Container]
    B --> |API| D[Projeto Heroku Backend Dockerizado]
    D -->|Heroku Add on| G[(JawsDB MySQL)]


    subgraph Infraestrutura Heroku
        B
        D
    end
```