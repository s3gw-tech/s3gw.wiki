# v0.14.0 - 30.03.2023

## Features

- SFS/Backend
  - Object Lock - Legal holds [#PR128](https://github.com/aquarist-labs/ceph/pull/128) 
  - Remove object cache https://github.com/aquarist-labs/ceph/pull/124
  - Remove _writing_ object state. Writes no longer need to constantly update the object state during IO.
  - Index common queried metadata database columns. https://github.com/aquarist-labs/ceph/pull/126
- UI
  - Add button to copy the current path of the object browser to the clipboard [#PR149](https://github.com/aquarist-labs/s3gw-ui/pull/149).
  - Lifecycle management [#PR155](https://github.com/aquarist-labs/s3gw-ui/pull/155).

- Rebase to Ceph Upstream (0e2e7d594b8d742456c3b93965b99318679ff2fe, Sun Mar 12 19:00:44 2023 -0400)

## Changes

- UI
  - Display object data more intuitively [#350](https://github.com/aquarist-labs/s3gw/issues/350).
  - Enhance user key management page [#PR150](https://github.com/aquarist-labs/s3gw-ui/pull/151)

## Breaking Changes

- SFS/Backend: _writing_ object state removed

## Known Issues