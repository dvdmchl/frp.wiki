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

### Module-Specific Entities

#### Accounting Module

##### AccJournalEntity (`acc_journal`)
Represents accounting journal entries in tenant-specific schemas.

**Table:** `${schema}.acc_journal` (where ${schema} is the tenant's schema)

| Field | Type | Description |
|-------|------|-------------|
| `id` | Long | Primary key (auto-generated) |

**Implements:** `AuditableEntity`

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
