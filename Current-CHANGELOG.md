# v0.12.0 - 2023-02-17

## Features

Improve GET/PUT performance by ~30% [Benchmark Report](https://aquarist-labs.github.io/s3gw-perf-reports/reports/756e3dd4-f061-44a4-87b1-6132d6b26bf0_9e6e2330-5293-428e-b4f2-62ac3f1fab83.html). Main driver: Use SQLite busy handers instead of custom rw mutexes, Use SQLite WAL mode.  [#81](https://github.com/aquarist-labs/ceph/pull/81)

- UI
  - Support folders in object explorer (gh#aquarist-labs/s3gw#241).

## Fixes

Improve robustness to SAL-layer errors. Exceptions from the SAL-layer now create 500 / Internal Server Error responses. 
[#69](https://github.com/aquarist-labs/ceph/pull/69)

## Breaking Changes

On-disk format of the metadata store changed. Existing volumes of earlier deployments are not expected to work with this deployment.

## Known Issues

None