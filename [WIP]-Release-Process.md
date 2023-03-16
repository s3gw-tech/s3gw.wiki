```mermaid
---
title: Release Process
---
flowchart LR
  start --> ceph-branch[create release branch in aquarist-labs/ceph repo] --> ceph-tag
  start --> ui-branch --> ui-tag
  start --> charts-branch --> change-version-in-Charts.yaml --> charts-tag
  start --> create-release-notes[create release notes] --> update-submodules

  ceph-tag & ui-tag & charts-tag --> update-submodules
  update-submodules --> s3gw-branch --> s3gw-tag -- wait for build to complete --> release
```