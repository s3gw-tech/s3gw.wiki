```mermaid
---
title: Release Process
---
stateDiagram-v2

  [*] --> ceph-branch[Create release branch in aquarist-labs/ceph repo]
  ceph-branch --> ceph-tag[Create signed and annotated tag on release branch in ceph repo]
```