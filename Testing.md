## PR Testing

```mermaid
graph TD;
  A1[PR] --> B[Build Radosgw & Unit Tests];

  A2[Runtime Container] --> D[Run Unit Tests];
  B --> D[Run Unit Tests];

  A2[Runtime Container] --> E[Run Smoke Test];
  B --> E[Run Smoke Test];

  A2[Runtime Container] --> F[Run S3 Tests];
  B --> F[Run S3 Tests];

  D -- Pass --> G[Approve];
  E -- Pass --> G[Approve];
  F -- Pass --> G[Approve];

  D -- Fail --> H[Reject];
  E -- Fail --> H[Reject];
  F -- Fail --> H[Reject];
```
