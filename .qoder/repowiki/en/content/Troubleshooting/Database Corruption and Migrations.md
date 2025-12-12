# Database Corruption and Migrations

<cite>
**Referenced Files in This Document**   
- [connect.go](file://internal/db/connect.go)
- [db.go](file://internal/db/db.go)
- [models.go](file://internal/db/models.go)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [20250627000000_add_provider_to_messages.sql](file://internal/db/migrations/20250627000000_add_provider_to_messages.sql)
- [files.sql](file://internal/db/sql/files.sql)
- [messages.sql](file://internal/db/sql/messages.sql)
- [sessions.sql](file://internal/db/sql/sessions.sql)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Database Corruption Symptoms](#database-corruption-symptoms)
3. [Migration Issues](#migration-issues)
4. [Recovery Procedures](#recovery-procedures)
5. [Database Integrity Inspection](#database-integrity-inspection)
6. [Write Permissions and File Locking](#write-permissions-and-file-locking)
7. [Preventive Measures](#preventive-measures)
8. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on diagnosing and resolving database corruption and migration issues in the Crush application. The application uses SQLite as its primary database with a migration system powered by Goose. The database stores session data, messages, and file versions critical to the application's functionality. Understanding how to identify, troubleshoot, and prevent database issues is essential for maintaining data integrity and ensuring reliable application operation.

## Database Corruption Symptoms
Database corruption in the Crush application can manifest through several distinct error messages and behavioral patterns. The most common indicators include "database disk image is malformed" and "unable to open database" errors, which typically occur during application startup or when attempting database operations.

The application's database connection process in `connect.go` reveals key points where corruption can be detected. When the application attempts to establish a database connection, it first calls `sql.Open()` to open the SQLite database file. If the file is inaccessible or corrupted, this call fails with a "failed to open database" error. Subsequently, the application verifies the connection with `db.PingContext()`, which can also fail if the database structure is compromised.

Corruption often occurs due to improper shutdowns, disk errors, or concurrent access issues. The application uses WAL (Write-Ahead Logging) mode as indicated by the `PRAGMA journal_mode = WAL` setting in the connection code. While WAL improves concurrency and reduces locking, it creates additional files (`-wal` and `-shm`) that must be properly managed. If these files become corrupted or are not properly checkpointed, they can lead to database inconsistencies.

**Section sources**
- [connect.go](file://internal/db/connect.go#L16-L31)

## Migration Issues
Migration-related errors in the Crush application typically stem from version conflicts, duplicate migration attempts, or failed SQL statements during migration execution. The application uses Goose for migration management, as evidenced by the `goose.Up(db, "migrations")` call in the database connection code.

The migration system follows a timestamp-based naming convention, with migrations stored in the `internal/db/migrations/` directory. Each migration file contains both "Up" and "Down" sections, allowing for forward and backward migrations. The current migration files include:
- `20250424200609_initial.sql`: Creates the initial database schema with sessions, files, and messages tables
- `20250515105448_add_summary_message_id.sql`: Adds a summary_message_id column to the sessions table
- `20250624000000_add_created_at_indexes.sql`: Adds indexes on created_at columns for performance optimization
- `20250627000000_add_provider_to_messages.sql`: Adds a provider column to the messages table

Migration conflicts can occur when multiple instances attempt to apply migrations simultaneously or when migration files are modified after they have been applied. The Goose framework tracks applied migrations in a separate table, preventing duplicate execution of the same migration. However, if the migration history becomes inconsistent with the actual database state, it can lead to errors during the `goose.Up()` execution, resulting in the "failed to apply migrations" error message logged in the application.

**Section sources**
- [connect.go](file://internal/db/connect.go#L57-L59)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)
- [20250515105448_add_summary_message_id.sql](file://internal/db/migrations/20250515105448_add_summary_message_id.sql)
- [20250624000000_add_created_at_indexes.sql](file://internal/db/migrations/20250624000000_add_created_at_indexes.sql)
- [20250627000000_add_provider_to_messages.sql](file://internal/db/migrations/20250627000000_add_provider_to_messages.sql)

## Recovery Procedures
When facing database corruption or migration failures, several recovery procedures can be employed to restore the application to a functional state. The primary recovery methods include database backup restoration, manual migration rollback, and database reset through schema recreation.

### Database Backup Restoration
The application does not implement an automatic backup system, but users can manually create backups by copying the `crush.db` file and associated WAL files. To restore from a backup, replace the corrupted database files with the backup copies while ensuring the application is not running.

### Manual Migration Rollback
When a migration fails, it may be necessary to manually roll back changes. This can be accomplished using the "Down" sections in migration files. For example, to reverse the addition of the provider column to messages, execute `ALTER TABLE messages DROP COLUMN provider`. After manual changes, update the Goose migration history table to reflect the correct state.

### Database Reset with Schema Recreation
For severe corruption, a complete database reset may be required. This process involves:

1. Stop the application
2. Remove the existing database files (`crush.db`, `crush.db-wal`, `crush.db-shm`)
3. Restart the application, which will recreate the database through the migration process

The application's migration system will automatically apply all migrations in chronological order, recreating the complete schema.

```mermaid
flowchart TD
Start([Start Recovery]) --> CheckCorruption["Check for corruption symptoms"]
CheckCorruption --> Corrupted{"Database Corrupted?"}
Corrupted --> |Yes| ChooseRecovery["Choose recovery method"]
Corrupted --> |No| CheckMigration["Check migration status"]
ChooseRecovery --> Backup["Restore from backup"]
ChooseRecovery --> Manual["Manual migration rollback"]
ChooseRecovery --> Reset["Reset database"]
Backup --> Verify["Verify database integrity"]
Manual --> Verify
Reset --> ApplyMigrations["Apply migrations via goose.Up()"]
ApplyMigrations --> Verify
Verify --> Test["Test application functionality"]
Test --> End([Recovery Complete])
```

**Diagram sources **
- [connect.go](file://internal/db/connect.go#L57-L60)
- [20250424200609_initial.sql](file://internal/db/migrations/20250424200609_initial.sql)

**Section sources**
- [connect.go](file://internal/db/connect.go#L57-L60)

## Database Integrity Inspection
To diagnose database corruption and verify database health, SQLite's PRAGMA commands can be used to inspect database integrity. The application already sets several PRAGMA statements during connection initialization, including `PRAGMA foreign_keys = ON`, `PRAGMA journal_mode = WAL`, and others that optimize performance and ensure data integrity.

The most critical PRAGMA for integrity checking is `PRAGMA integrity_check`, which performs a comprehensive verification of the database structure. This command should be run periodically or when corruption is suspected. Additional useful PRAGMAs include:

- `PRAGMA quick_check`: A faster version of integrity_check that performs a less thorough check
- `PRAGMA foreign_key_check`: Verifies that all foreign key constraints are satisfied
- `PRAGMA page_count`: Returns the total number of pages in the database file
- `PRAGMA freelist_count`: Returns the number of unused pages in the database

The application's use of WAL mode requires special consideration during integrity checks. When using WAL, it's important to ensure that the WAL file is properly checkpointed before performing integrity checks. This can be done with `PRAGMA wal_checkpoint(TRUNCATE)` to force a checkpoint and truncate the WAL file.

Regular integrity checks can be incorporated into the application's maintenance routine, particularly before and after major operations or system updates.

**Section sources**
- [connect.go](file://internal/db/connect.go#L34-L40)

## Write Permissions and File Locking
Issues with write permissions and file locking in shared environments can significantly impact database reliability. The Crush application stores its database in a user-specific directory, typically `.crush`, which should have appropriate permissions to allow read and write access.

SQLite uses file-based locking to manage concurrent access. In WAL mode, which the application employs, multiple readers can coexist with a single writer. However, improper handling of connections or abrupt process termination can lead to locking issues. The application should ensure that database connections are properly closed using the `Close()` method on the Queries struct, which handles the cleanup of prepared statements.

In shared environments, such as network file systems, additional considerations are necessary. Network latency and unreliable connections can interfere with SQLite's locking mechanisms. The application's use of context-aware database operations (using `Context` in all database calls) helps mitigate some of these issues by allowing operations to be canceled if they take too long.

File permission issues typically manifest as "unable to open database" errors. These can be resolved by ensuring the data directory and database file have appropriate permissions (typically 600 for the database file). The application creates the database connection with the path constructed from the data directory configuration, so ensuring this directory is writable is crucial.

**Section sources**
- [connect.go](file://internal/db/connect.go#L20-L24)
- [db.go](file://internal/db/db.go#L89-L192)

## Preventive Measures
To minimize the risk of database corruption and migration issues, several preventive measures should be implemented:

### Regular Backups
Although the application does not currently have an automated backup system, users should establish a regular backup routine. This includes:
- Periodically copying the `crush.db` file and associated WAL files
- Storing backups in a separate location from the primary database
- Verifying backup integrity by attempting to open and query backup files

### Safe Shutdown Practices
Proper application shutdown is critical for database integrity. The application should:
- Ensure all database transactions are completed before shutdown
- Properly close all database connections using the `Close()` method
- Allow sufficient time for WAL checkpointing before process termination

### Migration Best Practices
To prevent migration-related issues:
- Never modify migration files after they have been applied to any environment
- Use descriptive and unique migration names with timestamps
- Test migrations thoroughly in a staging environment before deployment
- Maintain a consistent migration history across all instances

### Monitoring and Alerts
Implement monitoring to detect potential issues early:
- Log database connection and migration status
- Monitor disk space to prevent storage exhaustion
- Track database file size and growth patterns
- Set up alerts for failed database operations

These preventive measures, combined with regular maintenance and monitoring, can significantly reduce the likelihood of database issues and ensure the long-term reliability of the application.

**Section sources**
- [connect.go](file://internal/db/connect.go#L57-L60)
- [db.go](file://internal/db/db.go#L89-L192)

## Conclusion
Database corruption and migration issues in the Crush application can be effectively diagnosed and resolved through a systematic approach. Understanding the symptoms of corruption, such as "database disk image is malformed" errors, and migration failures is the first step in troubleshooting. The application's use of SQLite with WAL mode and Goose for migrations provides a robust foundation, but requires careful management to maintain data integrity.

Recovery procedures ranging from backup restoration to complete database reset offer solutions for various levels of severity. Regular integrity checks using PRAGMA commands can help detect issues before they become critical. Addressing write permissions and file locking concerns, particularly in shared environments, is essential for reliable operation.

By implementing the recommended preventive measures—including regular backups, safe shutdown practices, and proper migration management—users can significantly reduce the risk of database issues. The combination of proactive monitoring and established recovery procedures ensures that the Crush application can maintain data integrity and provide reliable service even in the face of potential database problems.