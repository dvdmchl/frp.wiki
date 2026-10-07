# Data Model

FRP stores and manages complex data relationships, from user accounts to tasks, property management, and more. Below is an overview of our data model, showcasing the relationships between the key entities.

## Overview

The FRP data model is built on a **multi-tenant architecture** using PostgreSQL schemas. The system uses two main schema types:
- **frp_public** - Contains shared entities like users, schemas, groups, and access control
- **Tenant schemas** (e.g., frp_template) - Each tenant has their own schema containing module-specific data

## Core Entities

### User Management

#### UserEntity (`frp_user`)
Represents application users with authentication and authorization capabilities.

**Table:** `frp_public.frp_user`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key (auto-generated) |
| `full_name` | String | User's full name |
| `email` | String | User's email address (unique, required) |
| `password` | String | Encrypted password (required) |
| `last_login` | Instant | Timestamp of last login |
| `schema_id` | Long | Reference to default schema |
| `token_valid` | Boolean | Indicates if user's authentication token is valid |
| `active` | Boolean | Indicates if user account is active |
| `admin` | Boolean | Indicates if user has admin privileges |

**Relationships:**
- Many-to-One with `SchemaEntity` - Default schema for the user
- Many-to-Many with `GroupEntity` - User can belong to multiple groups
- One-to-Many with `SchemaEntity` - User can own multiple schemas

**Implements:** `UserDetails` (Spring Security), `AuditableEntity`

---

#### GroupEntity (`frp_group`)
Represents groups of users for simplified permission management.

**Table:** `frp_public.frp_group`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key (auto-generated) |
| `name` | String | Unique group name (required) |
| `description` | String | Optional group description |

**Relationships:**
- Many-to-Many with `UserEntity` - Group contains multiple users
- One-to-Many with `SchemaAccessEntity` - Group can have access to multiple schemas

**Implements:** `AuditableEntity`

---

### Multi-tenancy & Access Control

#### SchemaEntity (`frp_schema`)
Represents a tenant's isolated database schema for data separation.

**Table:** `frp_public.frp_schema`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key (auto-generated) |
| `name` | String | Schema name (required) |
| `owner_id` | Long | Reference to owner user (required) |

**Relationships:**
- Many-to-One with `UserEntity` - Owner of the schema
- One-to-Many with `UserEntity` - Default schema for users
- One-to-Many with `SchemaAccessEntity` - Access permissions for the schema

**Implements:** `AuditableEntity`

---

#### SchemaAccessEntity (`frp_schema_access`)
Defines access permissions for users or groups to specific schemas.

**Table:** `frp_public.frp_schema_access`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key (auto-generated) |
| `schema_id` | Long | Reference to schema (required) |
| `user_id` | Long | Reference to user (mutually exclusive with group_id) |
| `group_id` | Long | Reference to group (mutually exclusive with user_id) |
| `access_level` | AccessLevel | Permission level (required) |

**Access Levels (AccessLevel enum):**
- `OWNER` - Full control over the schema
- `EDITOR` - Can modify data
- `VIEWER` - Read-only access

**Constraints:**
- Either `user_id` or `group_id` must be set, but not both

**Relationships:**
- Many-to-One with `SchemaEntity` - Access to specific schema
- Many-to-One with `UserEntity` - User-specific access
- Many-to-One with `GroupEntity` - Group-based access

**Implements:** `AuditableEntity`

---

#### User-Group Association (`frp_user_group`)
Junction table for many-to-many relationship between users and groups.

**Table:** `frp_public.frp_user_group`

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | Long | Reference to user (composite PK) |
| `group_id` | Long | Reference to group (composite PK) |

---

#### AuditLog (`frp_audit_log`)
Global, append-only audit log of critical system actions.

**Table:** `frp_public.frp_audit_log`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key |
| `created_at` | Instant | When the action happened |
| `user_id` | Long | Acting user (no FK, the log outlives users; empty for anonymous actions) |
| `user_email` | String | Acting user's email at the time of the action (attempted email for failed logins) |
| `action` | Enum | `AuditAction`: `LOGIN`, `LOGIN_FAILED`, `LOGOUT`, `USER_REGISTERED`, `USER_INFO_CHANGED`, `PASSWORD_CHANGED`, `USER_ACTIVATED`, `USER_DEACTIVATED`, `ADMIN_GRANTED`, `ADMIN_REVOKED`, `USER_GROUPS_CHANGED`, `SCHEMA_CREATED`, `SCHEMA_COPIED`, `SCHEMA_DROPPED` |
| `resource` | String | Affected resource, e.g. `user:42`, `schema:family` |
| `details` | String | Additional details, e.g. `source=family` for a copied schema |

**Recording:** `UserService` publishes `AuditEvent`s; schema actions come from the `TenantSchemaCreatedEvent`,
`TenantSchemaCopiedEvent` and `TenantSchemaDroppedEvent` of spring-pg-multitenancy. `AuditLogListener` stores them
after the publishing transaction commits (rolled back actions are not logged) in a separate transaction; a failure to
write the log does not break the audited action.

**API:** `GET /api/admin/audit-log` (admin only), newest first, filters `action`, `userId`, `from`, `to`
(ISO-8601 instants, `to` exclusive), paging `page` (from 0) and `size` (default 50, max 200).

**Does not extend** `AuditableEntity` (records are never updated).

---

### Module-Specific Entities
Every module has its prefix that all its entities use.

#### Accounting Module
Prefix: `acc_`

##### AccCurrencyEntity (`acc_currency`)
Represents currencies used in the system.

**Table:** `${schema}.acc_currency`

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `code` | String | ISO 4217 code | Unique, `@Size(min=3, max=3)` |
| `name` | String | Currency name | |
| `scale` | Integer | Decimal places | `@Min(0)` |
| `is_base` | Boolean | Base currency flag | |

##### AccAccountEntity (`acc_account`)
Represents financial accounts (e.g., Cash, Bank, Expense).

**Table:** `${schema}.acc_account`

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `name` | String | Account name | Unique, Not Empty |
| `description` | String | Description | |
| `currency_id` | Long | FK to AccCurrency | Not Null |
| `is_liquid` | Boolean | Liquidity flag | |
| `account_type` | Enum | ASSET, LIABILITY, etc. | Not Null except for placeholder accounts, which have no type |

##### AccTransactionEntity (`acc_transaction`)
Represents a financial transaction grouping multiple journal entries.

**Table:** `${schema}.acc_transaction`

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `reference` | String | External ref | |
| `description` | String | Description | |
| `fx_rate` | BigDecimal | Exchange rate to the base currency (8 decimals) | |
| `source_connection_id` | Long | FK to `acc_connection` the transaction was imported from; NULL when entered in FRP | |
| `source_external_id` | String | Id of the imported record in the source | |

**Relationships:**
- One-to-Many with `AccJournalEntity` (Cascade ALL)

**Constraints:**
- `@BalancedTransaction`: Sum of credits must equal sum of debits in associated journals.
- Journals list must not be empty (`@NotEmpty`).

##### AccJournalEntity (`acc_journal`)
Represents a single line entry in a transaction.

**Table:** `${schema}.acc_journal`

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `date` | LocalDate | Entry date | Not Null |
| `account_id` | Long | FK to AccAccount | Not Null |
| `transaction_id` | Long | FK to AccTransaction | Not Null |
| `credit` | BigDecimal | Credit amount | `@Min(0)` |
| `debit` | BigDecimal | Debit amount | `@Min(0)` |

**Constraints:**
- `@ValidJournalEntry`: Must have either positive Credit OR positive Debit, but not both (XOR).

##### AccNodeEntity (`acc_node`)
Represents a hierarchical structure for accounts (e.g., for reporting).

**Table:** `${schema}.acc_node`

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key |
| `parent_id` | Long | FK to parent AccNode |
| `account_id` | Long | FK to AccAccount |
| `is_placeholder` | Boolean | Grouping node flag |
| `order_index` | Integer | Sorting order |

##### Import Connectors

Tables of the import from external sources (see *Accounting Import Connectors* in the [Software Design Documentation](https://github.com/dvdmchl/frp/wiki/Software-Design-Documentation)). All of them are in the tenant schema; deleting a connection deletes its staged records, mappings and runs, while its transactions stay with `source_connection_id` set to NULL.

###### AccConnectionEntity (`acc_connection`)
A connection of the tenant to an external source. Auditable.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `connector_type` | String | Type of the connector (e.g. `WALLET`) | Not Null |
| `name` | String | Name of the connection | Unique, Not Null |
| `enabled` | Boolean | A disabled connection does not synchronize | |
| `credentials` | String | AES-GCM encrypted credentials (Base64 of nonce and ciphertext); NULL when not set | |
| `credentials_key_version` | Integer | Version of the key that encrypted the credentials | NULL exactly when `credentials` is NULL |
| `credentials_rejected` | Boolean | The source rejected the credentials; pauses the schedule | |
| `sync_settings` | JSONB | Connection settings, e.g. `importStartDate` (`yyyy-MM-dd`) | |
| `sync_interval_minutes` | Integer | Interval of the scheduled sync (default 360) | `> 0` |
| `next_sync_at` | Timestamp | When the scheduled sync is due | |
| `last_successful_sync_at` | Timestamp | End of the last successful sync | |
| `sync_state` | JSONB | Progress of the current run (window, cursor) and data revision of the source | |
| `fallback_expense_account_id` | Long | FK to AccAccount for outgoing records without a mapped category | |
| `fallback_revenue_account_id` | Long | FK to AccAccount for incoming records without a mapped category | |

###### AccImportRecordEntity (`acc_import_record`)
Staging of a record fetched from the source.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `connection_id` | Long | FK to AccConnection | Not Null |
| `external_id` | String | Id of the record in the source | Unique per connection |
| `external_account_id` / `external_category_id` | String | Account and category in the source | account Not Null |
| `record_date` | LocalDate | Date of the record | Not Null |
| `amount`, `currency_code` | BigDecimal, String | Signed amount (negative = outgoing) and its currency | Not Null |
| `base_amount`, `base_currency_code` | BigDecimal, String | Amount converted by the source to its base currency | |
| `note`, `counterparty` | String | Texts of the record | |
| `source_state` | String | State in the source (booked, pending, deleted) | Not Null |
| `transfer_link_id` | String | Common id of both legs of a transfer between own accounts | |
| `source_updated_at` | Timestamp | Last change in the source | |
| `payload_hash`, `raw_payload` | String, JSONB | SHA-256 of the normalized content and the raw source data | |
| `status` | String | `NEW`, `POSTED`, `SKIPPED`, `ERROR`, `CONFLICT`, `DELETED` | Not Null |
| `error_message` | String | Reason of an error | |
| `transaction_id` | Long | FK to AccTransaction posted from the record | |
| `posted_hash` | String | Fingerprint of the transaction as posted, detects changes in FRP | |
| `first_seen_at`, `last_seen_at` | Timestamp | When the record was fetched first and last | Not Null |

###### AccExternalMappingEntity (`acc_external_mapping`)
Mapping of an external account or category to an accounting account.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `connection_id` | Long | FK to AccConnection | Not Null |
| `kind` | String | `ACCOUNT` or `CATEGORY` | Not Null |
| `external_id`, `external_name` | String | Id and name in the source | Unique `(connection_id, kind, external_id)` |
| `currency_code` | String | Currency of an external account | |
| `account_id` | Long | FK to the mapped AccAccount; NULL when unmapped | |
| `ignored` | Boolean | Records of this account or category are skipped | |

###### AccSyncRunEntity (`acc_sync_run`)
One synchronization of a connection; only the latest runs per connection are kept.

| Field | Type | Description | Validation |
|-------|------|-------------|------------|
| `id` | Long | Primary key | |
| `connection_id` | Long | FK to AccConnection | Not Null |
| `trigger_type` | String | `SCHEDULED` or `MANUAL` | Not Null |
| `status` | String | `RUNNING`, `SUCCESS`, `PARTIAL`, `FAILED` | Not Null |
| `started_at`, `finished_at` | Timestamp | Start and end of the run | start Not Null |
| `fetched_count`, `new_count`, `updated_count`, `deleted_count`, `posted_count`, `error_count` | Integer | Counts of the run | |
| `error_message` | String | Error of a failed run | |

*Note: Additional accounting entities may be added as the module develops.*

---

## Base Classes & Interfaces

### AuditableEntity (Abstract Class)
Provides audit trail fields for all entities.

**Fields:**
- `created_by_user_id` (Long) - User who created the record
- `created_at` (Instant) - Creation timestamp
- `updated_by_user_id` (Long) - User who last updated the record
- `updated_at` (Instant) - Last update timestamp
- `version` (Integer) - Optimistic locking version

**Features:**
- Automatic population via Spring Data JPA's `@EntityListeners`
- Implements `IdAwareEntity` interface

### IdAwareEntity (Interface)
Simple interface providing `getId()` method for all entities.

---

## Entity Relationships Diagram

```
┌─────────────────┐
│   UserEntity    │
│   (frp_user)    │
└────────┬────────┘
         │
         │ owns (owner_id)
         ├──────────────────────┐
         │                      │
         │                      ▼
         │            ┌─────────────────┐
         │            │  SchemaEntity   │
         │ default    │  (frp_schema)   │
         │ schema_id  └────────┬────────┘
         │                     │
         │                     │ schema_id
         │                     │
         ▼                     ▼
┌─────────────────┐  ┌────────────────────┐
│   GroupEntity   │  │ SchemaAccessEntity │
│  (frp_group)    │  │(frp_schema_access) │
└────────┬────────┘  └────────┬───────────┘
         │                    │
         │                    │ user_id / group_id
         └────────┬───────────┘
                  │
                  ▼
         ┌────────────────┐
         │ frp_user_group │
         │ (junction)     │
         └────────────────┘
```

---

## Multi-tenancy Architecture

### Public Schema (`frp_public`)
Contains global entities accessible across the application:
- User authentication and management
- Schema/tenant definitions
- Groups and access control
- Global audit log
- Cross-tenant references

### Tenant Schemas (`frp_template`, custom schemas)
Each tenant has their own isolated schema containing:
- Module-specific data (e.g., accounting journals)
- Business entities specific to that tenant
- No cross-schema data access (enforced by application)

### Schema Isolation
- Data is physically separated by PostgreSQL schemas
- Application uses schema-switching based on authenticated user's context
- Access control is enforced through `SchemaAccessEntity`

---

## Database Conventions

### Naming Conventions
- Tables: `{prefix}_{entity_name}` (e.g., `frp_user`, `acc_journal`)
- Columns: `snake_case` (e.g., `created_by_user_id`)
- Sequences: `{table_name}_id_seq`

### Common Patterns
- All entities extend `AuditableEntity` for audit trails
- Primary keys use `Long` type with sequence generators
- Foreign keys use descriptive names with `_id` suffix
- Timestamps use `Instant` type for timezone consistency

### Optimistic Locking
All entities use `@Version` annotation for optimistic locking to prevent concurrent update conflicts.

---

## Future Modules

The data model is designed to be extensible. Future modules will follow the same pattern:
- Module-specific entities in tenant schemas
- Common entities in `frp_public` schema
- Extending `AuditableEntity` for consistency
- Following naming conventions
