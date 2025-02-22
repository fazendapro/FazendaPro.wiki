## Architecture Overview

```mermaid
graph TD
    A[Frontend Application] -->|API Calls| B[Backend API]
    A -->|Imports| C[Shared Components]
    B -->|Database Operations| D[(PostgreSQL)]
    B -->|Background Jobs| E[Sidekiq]
    C -->|Publishing| F[NPM Package]
```