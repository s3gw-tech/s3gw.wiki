# v0.13.0 - UNRELEASED

## Features

## Fixes

## Breaking Changes

-   SFS/Backend
    -   SQLite Metadata adds and changes [#86](https://github.com/aquarist-labs/ceph/pull/86)
        -   Add column to `buckets` table:
            -   BLOB field `object_lock`: it holds the default object lock configuration for the bucket.
        -   Add column to `versioned_objects` table:
            -   BLOB field `attrs`: used to store attributes and ACLs for objects (both versioned and non-versioned).
        -   Dropped columns to `objects` table:
            -   `acls`: ACLs are stored into attrs field of versioned_objects table,
            -   `attrs`: non-versioned objects will use the versioned_objects.attrs column too.

## Known Issues