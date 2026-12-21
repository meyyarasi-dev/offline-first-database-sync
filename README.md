# Offline-First Database Sync

An open-source database synchronization codebase for studying resilient offline-first applications and replicated SQLite data.

## Features

- Local database writes while offline.
- Conflict resolution using conflict-free replicated data types (CRDTs).
- Synchronization across devices and supported cloud databases.
- Platform integrations and synchronization tests.

## Technology stack

SQLite, C, CRDT-based synchronization, PostgreSQL integrations, and platform-specific packages.

## Getting started

1. Follow the [installation guide](docs/installation.md) for the appropriate platform.
2. Set up a local test database and the supported sync extension.
3. Review the [upstream source and documentation](https://github.com/sqliteai/sqlite-sync) for sync configuration and conflict resolution examples.

Embedded secret credentials in two test-command documentation files were removed. Supply your own credentials securely. This snapshot has not been independently deployed or tested end to end.

## Source attribution

This is an imported study snapshot of [SQLite Sync](https://github.com/sqliteai/sqlite-sync), not an independently authored synchronization engine. Original contributors retain credit. See [source provenance](SNAPSHOT_SOURCE.md) and [Apache 2.0 license](LICENSE).
