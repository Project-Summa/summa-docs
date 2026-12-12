# Database Design

> Designing a scalable, local-first database architecture for Summa.

---

# Table of Contents

- Purpose
- Design Goals
- Database Philosophy
- Storage Strategy
- Naming Conventions
- Entity Overview
- Entity Relationships
- Core Entities
- Synchronization Fields
- Indexing Strategy
- Soft Delete Strategy
- Migration Strategy
- Future Expansion

---

# Purpose

This document defines the database architecture used throughout the Summa ecosystem.

The mobile application stores all data locally using SQLite.

Future phases introduce synchronization with a PostgreSQL backend while maintaining compatibility with the local schema.

---

# Database Philosophy

The database should be:

- Simple
- Predictable
- Extensible
- Offline-first
- Synchronization-friendly

The database is the source of truth.

The UI is only a representation of database state.

---

# Design Goals

The schema should support:

- Multiple local profiles
- Personal finances
- Shared finances
- Categories
- Budgets
- Statistics
- Imports
- OCR
- Synchronization
- Future cloud support

without requiring breaking changes.

---

# Storage Strategy

Phase 1

SQLite

↓

drift

Future

SQLite

↓

Sync Engine

↓

REST API

↓

PostgreSQL

Both databases should share nearly identical schemas.

---

# Naming Conventions

Tables

snake_case

Examples

profiles

transactions

categories

budgets

Attachments

Columns

snake_case

Examples

created_at

updated_at

profile_id

category_id

deleted_at

Primary Keys

UUID

Never auto-increment integers.

Reason:

UUIDs simplify synchronization between devices.

---

# Common Fields

Every entity contains the following synchronization-friendly fields:

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Client-generated, globally unique. Never auto-increment. |
| created_at | DATETIME | UTC timestamp of creation |
| updated_at | DATETIME | UTC timestamp of last modification |
| deleted_at | DATETIME | Nullable. Soft-delete timestamp. Null means active. |
| version | INTEGER | Starts at 1, incremented on every modification. Used for optimistic concurrency. |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Identifies the device that created or last modified the record |

**Note:** In Phase 1 (local-only), `version`, `sync_status`, and `device_id` are present in the schema for forward compatibility but are not actively used by any synchronization logic. They become meaningful when the Sync Engine is introduced in Phase 3.

---

# Entity Overview

```

Workspace

│

├── Profiles

│

├── Accounts

│

├── Categories

│

├── Transactions

│   └── TransactionSplits

│

├── Budgets

│

└── Attachments

```

Every financial entity belongs to exactly one Workspace. A Workspace has one or more Profiles and one or more Accounts.

- **Profile** — who or which financial context a record belongs to (Personal, Family, Roommates).
- **Account** — where money lives (Cash, Bank, Credit Card). Balances and transfers are defined on Accounts.
- **Transaction** — always affects exactly one Account (`account_id`); transfers also name a destination Account (`transfer_account_id`).

---

# Entity Relationship Diagram

```mermaid
erDiagram

WORKSPACE ||--o{ PROFILE : contains

WORKSPACE ||--o{ ACCOUNT : contains

WORKSPACE ||--o{ CATEGORY : contains

WORKSPACE ||--o{ TRANSACTION : contains

WORKSPACE ||--o{ BUDGET : contains

PROFILE ||--o{ TRANSACTION : owns

PROFILE ||--o{ ACCOUNT : owns

ACCOUNT ||--o{ TRANSACTION : source

ACCOUNT ||--o{ TRANSACTION : transfer_destination

CATEGORY ||--o{ TRANSACTION : classifies

TRANSACTION ||--o{ ATTACHMENT : contains

TRANSACTION ||--o{ TRANSACTION_SPLIT : has

PROFILE ||--o{ TRANSACTION_SPLIT : participates
```

---

# Entity: Workspace

Represents a shared financial space.

A Workspace is the top-level organizational unit. Every financial entity belongs to exactly one Workspace. In local-only mode (Phase 1), a single Workspace is created automatically for each device. When synchronization is introduced (Phase 3), the same Workspace can be accessed across multiple devices and shared with other users.

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| name | TEXT | Display name |
| currency | TEXT | Default ISO 4217 code for new Profiles and Accounts in this Workspace |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

# Entity: Profile

Represents one financial context within a Workspace.

A Profile belongs to a single Workspace. In local-only mode, the user creates Profiles to represent themselves, their family or their household (for example: `Personal`, `Family`, `Roommates`). The user switches between Profiles to view separate financial contexts.

When synchronization is enabled (Phase 3), a Profile may be associated with a server-side **User** (the authenticated person). The server-side login identity is called **User** in Summa — never Account. **Account** is reserved for financial accounts (cash, bank, cards).

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| name | TEXT | Display name |
| profile_type | TEXT | `personal`, `household` |
| currency | TEXT | ISO 4217 code, e.g. `USD`, `EUR`, `RSD` |
| is_default | INTEGER | 1 if this is the default profile, 0 otherwise |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

# Entity: Account

Represents a financial account where money lives.

Examples: `Cash`, `Checking`, `Savings`, `Credit Card`, `Loan`.

Every Transaction is posted to exactly one Account. Transfers move money between two Accounts. Account balance is calculated from `initial_balance_minor` plus posted transaction flows — never stored as a mutable total.

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| profile_id | UUID | FK → profile, nullable if account is workspace-wide |
| name | TEXT | Display name |
| account_type | TEXT | `cash`, `bank`, `credit`, `savings`, `loan`, `investment`, `other` |
| currency | TEXT | ISO 4217 code. Must match every Transaction posted to this account |
| initial_balance_minor | INTEGER | Opening balance in minor units (can be negative for debt) |
| is_default | INTEGER | 1 if the default account for new transactions, 0 otherwise |
| sort_order | INTEGER | User-defined ordering |
| include_in_net_worth | INTEGER | 1 if included in total balance/net worth, 0 to exclude |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

**Balance formula (per account):**

```text
balance = initial_balance_minor
        + sum(income.amount_minor)
        - sum(expense.amount_minor)
        - sum(transfer_out.amount_minor)
        + sum(transfer_in.amount_minor)
```

**Net worth / total balance** = sum of balances of all non-deleted Accounts where `include_in_net_worth = 1`.

---

# Entity: Category

Represents expense or income categories.

Examples

Food

Transport

Salary

Entertainment

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| profile_id | UUID | FK → profile, nullable if category is workspace-wide |
| name | TEXT | Display name |
| icon | TEXT | Icon identifier |
| color | TEXT | Hex color, e.g. `#2C3E50` |
| category_type | TEXT | `expense`, `income` |
| is_default | INTEGER | 1 if seeded system category, 0 if user-created |
| sort_order | INTEGER | User-defined ordering |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

# Entity: Transaction

The central entity of the application.

All monetary amounts are stored as integer minor units (e.g. cents). A value of `125050` with currency `USD` represents `$1,250.50`. `amount_minor` is always positive; direction is determined by `transaction_type` and by which account is source vs destination.

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| profile_id | UUID | FK → profile |
| account_id | UUID | FK → account (source account for expense/transfer; destination for income) |
| transfer_account_id | UUID | FK → account, required when `transaction_type = transfer`, otherwise null |
| category_id | UUID | FK → category, nullable. Required for `expense` and `income`; must be null for `transfer` |
| amount_minor | INTEGER | Amount in minor units, always positive |
| currency | TEXT | ISO 4217 code. Must match both involved accounts |
| transaction_type | TEXT | `expense`, `income`, `transfer` |
| note | TEXT | Nullable, user note |
| merchant | TEXT | Nullable, merchant name |
| occurred_at | DATETIME | UTC, when the transaction occurred |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

Transaction Types

| Type | `account_id` meaning | `transfer_account_id` | Effect |
|------|----------------------|----------------------|--------|
| `expense` | Account money leaves | null | `account_id` decreases by `amount_minor` |
| `income` | Account money enters | null | `account_id` increases by `amount_minor` |
| `transfer` | Source account | Destination account | source decreases, destination increases by `amount_minor` |

Rules:

- `transfer_account_id` must differ from `account_id`.
- Cross-currency transfers are not supported in Phase 1. Both accounts must share the same `currency`.
- Transfers are neutral to net worth (they do not change the sum of account balances).

Future types:

- `adjustment`

---

# Entity: Budget

Represents spending limits.

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| profile_id | UUID | FK → profile |
| category_id | UUID | FK → category, nullable for overall budget |
| amount_minor | INTEGER | Budget limit in minor units |
| currency | TEXT | ISO 4217 code |
| period | TEXT | `weekly`, `monthly`, `yearly` |
| start_date | DATE | Budget period start |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

# Entity: Attachment

Stores references to files.

Examples

- Receipt image
- Invoice
- PDF

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| transaction_id | UUID | FK → transaction |
| file_name | TEXT | Original file name |
| mime_type | TEXT | e.g. `image/jpeg`, `application/pdf` |
| local_path | TEXT | Local file path |
| file_size | INTEGER | Size in bytes |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

# Synchronization Fields

Every synchronized entity contains:

version

Incremented after every modification.

sync_status

Possible values:

- Local
- Pending
- Synced
- Conflict

device_id

Identifies the device that created the record.

deleted_at

Soft delete timestamp.

---

# Soft Delete Strategy

Records are never immediately deleted.

Instead:

deleted_at receives a timestamp.

Advantages

- Easier synchronization
- Better recovery
- Audit capability

Permanent deletion may happen later through cleanup.

---

# Indexing Strategy

Indexes should exist on:

profile_id

category_id

occurred_at

transaction_type

sync_status

Indexes should only be added where performance benefits justify additional storage.

---

# Migration Strategy

drift migrations should always be used.

Database version increases whenever:

- Table changes
- Column changes
- Constraints change

Destructive migrations are forbidden in production.

---

# Backup Strategy

Exports include:

- JSON
- CSV
- Excel

Future:

Encrypted backup archive.

---

# Entity: TransactionSplit

Represents one participant's share of a shared expense.

When a Transaction is split among multiple Profiles, each split record stores the portion allocated to one participant Profile. The sum of all splits for a transaction must equal the transaction amount in minor units. If the amount cannot be divided evenly, the remainder is assigned to the first participant in a deterministic order.

The Transaction itself remains posted to a single Account (`account_id`). Splits attribute responsibility across Profiles; they do not move money between Accounts.

Fields

| Column | Type | Description |
|---------|------|-------------|
| id | UUID | Client-generated |
| workspace_id | UUID | FK → workspace |
| transaction_id | UUID | FK → transaction |
| profile_id | UUID | FK → profile (the participant) |
| amount_minor | INTEGER | This participant's share in minor units |
| is_settled | INTEGER | 1 if settled, 0 if outstanding |
| settled_at | DATETIME | Nullable, UTC |
| created_at | DATETIME | UTC |
| updated_at | DATETIME | UTC |
| deleted_at | DATETIME | Nullable, soft delete |
| version | INTEGER | Optimistic concurrency, starts at 1 |
| sync_status | TEXT | `local`, `pending`, `synced`, `conflict` |
| device_id | UUID | Origin device |

---

# Future Entities

Planned entities for later phases. These are intentionally excluded from Phase 1.

## Phase 2 Entities

- RecurringTransaction — scheduled repeating transactions
- Reminder — bill and subscription reminders
- BankStatement — imported bank statement metadata
- OCRDocument — OCR scan results

## Phase 3 Entities

- User — server-side login identity (email, password hash). Never called Account in Summa.
- Device — registered device for push and sync identification
- Invitation — workspace invitation for shared access
- Notification — push notification records
- SyncEvent — sync operation audit log
- AuditLog — security-relevant action log

## Phase 4 Entities

- Subscription — managed cloud subscription state

These entities should be defined in detail during their respective phase planning.

---

# Database Principles

The database should remain:

- Predictable
- Normalized where practical
- Easy to migrate
- Easy to synchronize
- Easy to understand

Complexity should be introduced only when necessary.