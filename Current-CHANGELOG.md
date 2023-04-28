# v0.15.0 - UNRELEASED

## Features

- SFS/Backend
  - Improve error handling and robustness of non-multipart PUT operations https://github.com/aquarist-labs/ceph/pull/119
- UI
  - Add tags support for objects (https://github.com/aquarist-labs/s3gw/issues/304).
- Telemetry  https://github.com/aquarist-labs/s3gw/issues/423 https://github.com/aquarist-labs/ceph/pull/133
  - The backend now periodically exchanges data with our upgrade responder. 


## Changes

- UI
  - xxxxx

## Breaking Changes

- xxxxx

## Known Issues

- Non-versioned GETs may observe dirty data of concurrent non-multipart PUTs
