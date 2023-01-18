## PR Testing

```mermaid
graph TD;
  A1[PR] --> B[Build Radosgw & Unit Tests];
  A3[Buildenv Container] --> B[Build Radosgw & Unit Tests];

  B --> I[Store Artifacts for other Analysis];

  A2[Runtime Container] ---> D[Run Unit Tests];
  B ---> D[Run Unit Tests];

  A2[Runtime Container] ---> E[Run Smoke Test];
  B ---> E[Run Smoke Test];

  A2[Runtime Container] ---> F[Run S3 Tests];
  B ---> F[Run S3 Tests];

  D:::green -- Pass ---> G[Approve];
  E:::green -- Pass ---> G[Approve];
  F:::red -- Pass ---> G[Approve]:::green;

  D -- Fail ---> H[Reject];
  E -- Fail ---> H[Reject];
  F -- Fail ---> H[Reject]:::red;

  classDef red fill:#b21
  classDef green fill:#194
```
