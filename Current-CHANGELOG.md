# v0.13.0 - UNRELEASED

## Features

- SFS/Backend
  - Object Locking retention modes [#111](https://github.com/aquarist-labs/ceph/pull/111)
    - Add the ability to set the default bucket'retention configuration for both GOVERNANCE/COMPLIANCE modes.
    - Add the ability to set an explicit retention mode on object's versions with `put_object()`.

- UI
  - Add support for bucket object locking [#127](https://github.com/aquarist-labs/s3gw-ui/pull/127).
  - Improve the object browser navigation bar [#144](https://github.com/aquarist-labs/s3gw-ui/pull/144).

## Fixes

## Breaking Changes

- SFS/Backend
    - SQLite Metadata adds and changes [#86](https://github.com/aquarist-labs/ceph/pull/86)
        - Add column to `buckets` table:
            - BLOB field `object_lock`: it holds the default object lock configuration for the bucket.
        - Add column to `versioned_objects` table:
            - BLOB field `attrs`: used to store attributes and ACLs for objects (both versioned and non-versioned).
        - Dropped columns to `objects` table:
            - `acls`: ACLs are stored into attrs field of versioned_objects table,
            - `attrs`: non-versioned objects will use the versioned_objects.attrs column too.

## Known Issues