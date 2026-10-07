# Software Design Documentation

## Overview

The Family Resource Planner and Organizer (FRP) is built with a modular architecture to handle a variety of family planning needs. This section provides an in-depth explanation of the core components, technology stack, and the system's design principles, aimed at developers and contributors.

### Architecture Overview

FRP is designed with a three-layer architecture to ensure clear separation of concerns, making the system maintainable and extendable:

* Front-end Layer: Built using React, this layer provides an interactive and user-friendly interface.
* Back-end Layer: Developed with Spring Boot, this layer handles the business logic, authentication, and data processing.
* Database Layer: Utilizes PostgreSQL to manage and store data in a relational structure.

**Core Principles:**

* Modularity: The application is broken into modules (e.g., family management, task tracking) to enable isolated development and testing.
* Extensibility: New features and modules can be added without affecting existing ones.

### Front-end Design

The front-end of FRP is developed using React, utilizing a component-based approach to promote reusability and scalability.
**Key Aspects:**

* Component Structure: Each module (e.g., calendar, shopping list) is developed as an independent React component.
* State Management: State is managed using tools like Redux or React Context API to ensure data consistency across components.
* UI Library: Leveraging libraries like Material UI or custom-built UI components to maintain design consistency.
* Routing: Implemented using React Router, allowing smooth navigation between modules.

**Technologies:**

* React + TypeScript + Vite: Core technologies for building the front-end.
* Redux (optional): Used for managing global application state.
* Axios: For making HTTP requests to the back-end.
* CSS-in-JS or Sass: For modular and reusable styling.

#### UI Design References

[UI Design References](https://github.com/dvdmchl/frp/wiki/UI-Design-References): Access design mockups and references for the user interface, including guidelines for extending the UI.

### Back-end Design

The back-end is developed in Spring Boot, a powerful and robust Java-based framework for enterprise-level applications.
Key Modules:

* Authentication and Authorization: Handled using Spring Security with JWT for secure communication.
* Business Logic Services: Each module (e.g., Family Management, Tasks) has its own service to encapsulate business logic.
* RESTful API: The back-end exposes RESTful endpoints to be consumed by the front-end.

**Schema Management Strategy:**

To maintain modularity while handling multi-tenant schema operations (creation, copying, deletion), the system uses a decoupled approach:

*   **TablePriorityProvider**: An interface allowing individual modules (like Accounting) to define the order in which their tables should be copied during schema duplication. This prevents the core `SchemaService` from having hardcoded dependencies on module-specific tables.
*   **TenantMigrationRunner**: Ensures that all tenant schemas are migrated to the latest version upon application startup, handling failures gracefully to prevent one tenant's issue from blocking the whole system.

**Accounting Import Connectors:**

The import of accounting data from external sources is one pipeline per connection: the connector fetches the source data, the records land in a staging table (idempotent upsert by external id), external accounts and categories are mapped to FRP accounts, the mapped records are posted as balanced transactions, and all of it runs on a schedule or on demand with a run history. The sections below follow that order; configuration is in the [Administrator Manual](https://github.com/dvdmchl/frp/wiki/Administrator-Manual#accounting-import-connectors), usage in the [User Manual](https://github.com/dvdmchl/frp/wiki/User-Manual#importing-accounting-data-from-budgetbakers-wallet) and the tables in the [Data Model](https://github.com/dvdmchl/frp/wiki/Data-Model#import-connectors).

External sources of accounting data (BudgetBakers Wallet first, banks later) plug into the Accounting module through a generic connector SPI in `module/accounting/connector`, so a new source needs no change in the import pipeline:

*   **AccountingConnector**: A Spring bean per source with a stable `type()` code (e.g. `WALLET`). It declares the `credentialFields()` a connection needs, can `testConnection`, and fetches accounts, categories and pages of records (`fetchRecords(window, cursor)` returns a `RecordPage` with the next cursor; the `RecordWindow` is a record-date range, optionally limited to records updated since the last sync).
*   **Source-neutral records**: `ExternalAccount`, `ExternalCategory` and `ExternalRecord` (external id, account id, date, signed amount with currency, optionally the amount converted by the source to its base currency, category, note, counterparty, state, transfer link id, `updatedAt` and the raw source payload).
*   **Connector exceptions** tell the pipeline how to react: `ConnectorAuthException` (fix credentials), `ConnectorRateLimitedException` (retry after the given duration), `ConnectorNotReadyException` (source still preparing data) and `ConnectorTransientException` (retry later).
*   **ConnectorRegistry**: Collects the connectors by type; a duplicate type fails the application start and an unknown type fails fast.
*   Connectors are read-only towards the source and only fetch and translate data; persistence is done by the import pipeline. An ArchUnit rule forbids connectors to depend on repositories.

**BudgetBakers Wallet Connector:**

`WalletConnector` (type `WALLET`) reads the [Wallet REST API](https://rest.budgetbakers.com/wallet/openapi/ui) (`frp.connector.wallet.base-url`, default `https://rest.budgetbakers.com/wallet`, request timeout `frp.connector.wallet.timeout`, default `PT30S`):

*   **Credentials**: the personal API token (`apiToken`, needs Wallet Premium with API access enabled), sent as `Authorization: Bearer <token>`. Testing the connection reads one account.
*   **Endpoints** (read-only, `limit=200`, paging by `offset` until the response has no `nextOffset`): `GET /v1/api/accounts`, `/v1/api/categories` (custom categories carry `parentId`) and `/v1/api/records`. Records are always requested with both `recordDate` bounds of the window (Wallet applies a 3-month window otherwise), sorted by `+createdAt`, with `convertTo=base` and with `updatedAt=gte.<since>` for an incremental window; the record cursor is the offset.
*   **Records**: `amount` (negative = expense), `convertedAmount` as `baseAmount` (left out when Wallet has no rate), `recordDate` as a calendar day in the zone of the application clock, `category.id`, `note`, `counterParty`, `recordState` (`void` = deleted, `uncleared` = pending, others booked) and `updatedAt`; a blank text counts as missing. Only a paired transfer (with `mirrorRecord`) gets `transferId` as the transfer link; an unpaired one is a regular record. The raw payload is the Wallet JSON.
*   **Data revision**: the `X-Last-Data-Change-Rev` header of a one-account request, so an unchanged Wallet costs one request per sync (Wallet allows about 300 requests per hour and token, shared with Wallet MCP).
*   **Errors**: `401` and `403` (invalid token, no Premium or API access, token of another app) reject the credentials; `409` (Wallet runs its initial sync) means not ready; `429` is rate limited with `Retry-After` in seconds (5 minutes when missing); other responses and network failures are transient. Messages carry the `error` of the response, never the token.

**Import Staging:**

`ImportService.sync(connectionId)` fetches the records of a connection into the per-tenant staging table `acc_import_record` before anything is posted, so every sync is idempotent and can be re-run safely:

*   **Idempotent upsert**: One row per `(connection_id, external_id)` with the normalized record fields, the raw payload (JSONB) and a SHA-256 `payload_hash` of the content. Unchanged records only get a new `last_seen_at` (status and version stay); new and changed records become `NEW` (records deleted in the source `DELETED`), so posting picks them up again. Statuses: `NEW`, `POSTED`, `SKIPPED`, `ERROR`, `CONFLICT`, `DELETED`.
*   **Window and resume**: A sync fetches record dates from `frp.connector.sync-window-days` (default 90) days ago until today, never before the import start date of the connection (`syncSettings.importStartDate`, `yyyy-MM-dd`). The first sync of a connection starts at the import start date, so it imports the whole history from then on. Each page is committed in its own transaction together with the run (start, window, connector cursor) in `acc_connection.sync_state`; a sync that fails between pages resumes with the next page of the same run instead of starting over.
*   **Unchanged source**: A connector can report a revision of the source data (`AccountingConnector.dataRevision`, empty by default). A new run keeps the revision from its start in `sync_state` after it finishes; the next sync is skipped (only `last_successful_sync_at` moves) when the source reports the same revision. A resumed run does not ask for it.
*   **Deletions**: Sources such as Wallet do not report deletions, so after the last page every record of the window that the run did not fetch is marked `DELETED`, also as its source state. A record that reappears goes back to `NEW`.
*   **One sync per connection**: The sync holds a PostgreSQL advisory lock per schema and connection for its whole duration; a second sync of the same connection fails immediately. An advisory lock is used instead of a row lock so the page transactions can still write the progress into the connection row.
*   Deleting a connection deletes its staged records.

**Mapping of External Accounts and Categories:**

Before a staged record can be posted, its external account and category have to be mapped to accounting accounts (`ExternalMappingService`, `RecordMappingService`):

*   **Mappings**: Per-tenant table `acc_external_mapping`, one row per `(connection_id, kind, external_id)` with the external name, the currency of an external account, the target `acc_account` and an `ignored` flag. Kind `ACCOUNT` maps to an `ASSET` or `LIABILITY` account (cash, current, saving, credit card, loan), kind `CATEGORY` to an `EXPENSE` or `REVENUE` account; the amount sign decides the direction of the posting. A target must not be a placeholder. Refreshing from the source adds new accounts and categories unmapped and updates names of known ones without losing their mapping.
*   **Fallback accounts**: A connection can have an `EXPENSE` account for outgoing and a `REVENUE` account for incoming records whose category is not mapped (e.g. "Uncategorized expense" / "Uncategorized income").
*   **Create missing accounts**: Creates an account under a chosen tree node for every unmapped, not ignored external account (liquid `ASSET` in the source currency) or category (`REVENUE` when its staged records add up to income, otherwise `EXPENSE`, in the base currency) and maps it. A name already used gets a numeric suffix (`Cash (2)`), because `acc_account.name` is unique. A source currency missing in `acc_currency` is added first (name and scale from ISO 4217; an unknown code gets the code as name and scale 2).
*   **Resolving records**: `NEW` and `ERROR` records are resolved before posting. Records of an ignored account or category become `SKIPPED` (and return to `NEW` when the flag is cleared); a record in a currency missing in `acc_currency` becomes `ERROR` until the currency is added; a record whose external account is unmapped, or whose category is unmapped without a fallback, stays `NEW` and is not posted. A transfer between own accounts needs no category. The mapped records are handed to posting with their account and counter account.

**Posting Imported Records:**

`ImportPostingService.post(connectionId)` turns staged records into balanced transactions through `TransactionService` (`RecordPostingService` posts one record):

*   **Run**: First the transactions of records deleted in the source are deleted, then the pending records are resolved through the mappings and the mapped ones are posted. Every record is posted in its own transaction; a record that fails becomes `ERROR` with the reason and the run goes on (the next run tries it again). The run returns the counts of posted records, removed transactions, conflicts and failures.
*   **Regular record**: One transaction with two journals, the mapped account against the account of the category (or the fallback). A positive amount is a debit, a negative one a credit, so an expense credits the asset and debits the expense account and income the other way round. Journal dates are the record date; the description is the counterparty and the note (`Bistro - Lunch`). A zero amount is an error; its message names the accounts and the description of the record (`Record Cash → Groceries (Bistro - Lunch) has a zero amount`), as does the message of a transfer whose amounts do not match.
*   **Transfer between own accounts**: Both legs (same `transfer_link_id`) become one transaction with the journal of each leg; the second leg is linked to the same transaction, not posted twice. A leg waits as `NEW` until the other leg is staged and its account is mapped. Legs in different currencies or with amounts that do not match are errors.
*   **Foreign currency**: Journals carry the amount in the record currency. When it differs from the base currency and the source converted the amount to the base currency (`ExternalRecord.baseAmount`), `fx_rate` is the base amount divided by the amount (8 decimals); otherwise it stays empty.
*   **Link to the source**: An imported transaction has `source_connection_id` and `source_external_id` (the outgoing leg of a transfer), exposed in `AccTransactionDto`. The staged record holds `transaction_id` and becomes `POSTED`.
*   **Changes in the source**: A changed record (back to `NEW`) rewrites the journals of its transaction; a record deleted in the source deletes it, and the other leg of a deleted transfer goes back to `NEW`.
*   **Changes in FRP**: When a record is posted, a fingerprint of its transaction (reference, description, rate, journals) is stored in `posted_hash`. A transaction edited or deleted in FRP since then is never overwritten, deleted or recreated; the record becomes `CONFLICT` for the user to resolve.

**Scheduled and Manual Synchronization:**

`SyncService.sync(connectionId, trigger)` runs the whole pipeline (fetch into the staging, then posting) and records it in the run history:

*   **Run history**: Per-tenant table `acc_sync_run`, one row per run with the trigger (`SCHEDULED`, `MANUAL`), start and end, status, counts (fetched, new, updated, deleted, posted, errors) and the error message. Statuses: `RUNNING`, `SUCCESS`, `PARTIAL` (records fetched, but some could not be posted: errors or conflicts), `FAILED`. A run is committed as `RUNNING` when it starts; a run still `RUNNING` when the next one of the connection starts was cut off by an application stop and becomes `FAILED`. Only the last `frp.connector.sync-runs-kept` (default 50) runs per connection are kept.
*   **One run per connection**: The run holds the advisory sync lock of the connection for fetching and posting; a run that cannot get it fails immediately and is not recorded. The work itself commits in its own transactions (pages, records, run rows).
*   **Schedule**: Every connection has `sync_interval_minutes` (default 360 = 6 h) and `next_sync_at`. `SyncScheduler` looks for due connections every `frp.connector.sync-check-interval` (default `PT5M`): it iterates the tenant schemas from `FrpTenantRegistry`, sets the tenant context and synchronizes the enabled connections with credentials whose `next_sync_at` is empty or past. After a run `next_sync_at` is the end of the run plus the interval. `frp.connector.scheduled-sync-enabled=false` switches the scheduler off (manual runs still work).
*   **Connector errors**: Rate limited sources are retried after their `Retry-After`; a source that is not ready yet after `frp.connector.sync-not-ready-retry` (default `PT30M`); rejected credentials set `credentials_rejected` on the connection, which pauses the schedule until new credentials are set. Other errors wait for the regular interval; a failed sync resumes with the next page (see Import Staging).
*   **Sync now**: `ManualSyncService.syncNow(connectionId)` fails right away for a missing or disabled connection, otherwise runs the sync on the `frpExecutor` (with `MultitenancyTaskDecorator`) in the tenant and as the user of the caller and returns a future of the finished run.
*   All times come from the injected `Clock`.

**Connection REST API:**

All endpoints live under `/api/accounting` and work in the tenant of the signed-in user:

*   `GET /connectors`: connector types with their credential fields (`name`, `secret`).
*   `GET|POST /connections`, `GET|PUT|DELETE /connections/{id}`: connections (name, sync settings, `syncIntervalMinutes`). Credentials are write-only: `POST /connections` and `PUT /connections/{id}/credentials` verify them against the source before storing; responses only carry `credentialsSet` and `credentialsRejected`.
*   `PUT /connections/{id}/enabled`, `PUT /connections/{id}/fallback-accounts`, `POST /connections/{id}/test` (verifies the stored credentials, `204` when accepted).
*   `GET /connections/{id}/mappings`, `PUT /connections/{id}/mappings/{mappingId}`, `POST .../mappings/refresh`, `POST .../mappings/create-missing-accounts` (`kind`, `parentNodeId`).
*   `POST /connections/{id}/sync` starts a sync in the background (`202`); `GET /connections/{id}/runs` returns the run history, the latest first.
*   `GET /connections/{id}/records?status=ERROR&status=CONFLICT&status=NEW` lists staged records (records waiting for a mapping are `NEW`). `GET .../records/{recordId}` returns the detail of one record: the record, its external account and category with the names of the mapped accounts, the account of the other leg of a transfer, the converted amount, the sync times and the raw payload from the source. Actions on one record hold the sync lock of the connection: `POST .../records/{recordId}/retry` (an `ERROR` record, posts the pending records of the connection again), `.../ignore` (a `NEW` or `ERROR` record becomes `SKIPPED` until it changes in the source) and `.../resolve` with `KEEP_FRP` or `USE_SOURCE` for a `CONFLICT` record and the other leg of its transfer. `KEEP_FRP` takes the transaction as it is now as the posted state (a transaction deleted in FRP leaves the record `SKIPPED`; for a record deleted in the source the transaction is kept and unlinked). `USE_SOURCE` overwrites, recreates or deletes the transaction right away.
*   Connector errors map to HTTP statuses in `RestExceptionHandler`: rejected credentials `422`, rate limited `429` with `Retry-After`, other source failures `502`, unknown connector type `400`.

**Connections UI:**

The Accounting module has a **Connections** page (`/modules/<accounting>/connections`, in the left navigation under *Modules > Accounting*) built on the REST API above:

*   **List**: name, source, state (active, disabled, no credentials, credentials rejected), last successful and next sync, with detail, edit, enable/disable, test, sync now and delete; the name links to the detail and after *Sync now* a link opens its sync history.
*   **Add/edit form**: source picked from `GET /connectors`; its credential fields are rendered from `credentialFields` (secret ones as password inputs). Stored credentials are never shown; when editing, filled fields replace them through `PUT /credentials`. The form also sets the name, `syncIntervalMinutes` and the initial import start date, stored in `syncSettings` under `importStartDate` (`yyyy-MM-dd`) for the connector to read.
*   **Connection detail** (`connections/{id}`) with tabs: *Records to review* (`ERROR`, `CONFLICT` and `NEW` records with retry, ignore and keep FRP / use source; a click on a record or its reason opens a popup with its detail), *Mapping* (external accounts and categories with an account picker limited to postable accounts of the matching types, ignore toggle, refresh from the source, create missing accounts under a chosen node, fallback expense and revenue accounts) and *Sync history* (runs with counts and errors; it reloads every few seconds while a run is running and then reloads the records), plus a *Sync now* button that switches to the sync history. `?tab=runs` opens the sync history directly.
*   Transactions imported from a connection carry an "Imported from <connection>" badge in the account transaction list.

**Connection Credentials:**

`ConnectionService` keeps the credentials of a connection (`acc_connection.credentials`) encrypted at rest by `ConnectorCredentialCipher`:

*   **AES-GCM**: The credential values (a JSON map) are encrypted with a random 12-byte nonce and a 128-bit tag; the column holds Base64 of the nonce followed by the ciphertext. The key comes from `frp.connector.encryption-key`: a Base64 encoded AES key of 16, 24 or 32 bytes is used as is, any other text is hashed with SHA-256 into a 256-bit key.
*   **Key versions**: Every ciphertext is stored with the version of the key that encrypted it (`credentials_key_version`). New credentials are always encrypted with the current key (`frp.connector.encryption-key-version`); retired keys stay in `frp.connector.previous-encryption-keys.<version>` so older credentials can still be decrypted. Credentials are re-encrypted with the current key only when they are set again (see the [key rotation](https://github.com/dvdmchl/frp/wiki/Administrator-Manual#rotating-the-encryption-key)).
*   Without a configured key the application starts, but storing credentials fails; a ciphertext whose key version is not configured cannot be decrypted, so the sync of that connection fails.
*   Credentials are write-only in the API, never logged (request DTOs hide them in `toString()`), and error messages never contain them. Credential changes and connection deletions go to the audit log.

**Tenant Handling:**

All connector tables (`acc_connection`, `acc_import_record`, `acc_external_mapping`, `acc_sync_run`) live in the tenant schemas, created by the accounting module migrations, so every tenant has its own connections. REST calls work in the tenant of the signed-in user. The scheduler has no request, so it iterates the tenant schemas from `FrpTenantRegistry` and sets the tenant context for each one; a manual sync runs on the `frpExecutor`, whose `MultitenancyTaskDecorator` carries the tenant and the user to the worker thread. The advisory sync lock is keyed by schema and connection, so connections of different tenants never block each other.

**Adding a New Connector:**

A new source (e.g. a bank via PSD2 or a bank statement file) needs only a new connector; staging, mapping, posting, scheduling, the REST API and the UI work with it unchanged:

1.  Create a package under `module/accounting/connector/<source>` with a Spring `@Component` implementing `AccountingConnector`. Choose a stable `type()` code (it is stored in `acc_connection.connector_type` and must never change) and declare the `credentialFields()` (`CredentialField.secret(...)` for secrets, `CredentialField.plain(...)` otherwise).
2.  Implement `testConnection`, `fetchAccounts`, `fetchCategories` (an empty list when the source has none) and `fetchRecords`. Return records of the requested `RecordWindow` (both record-date bounds, and only records changed since `updatedSince()` when present) in pages with an opaque `nextCursor` (`null` on the last page). Use a stable external id per record, negative amounts for outgoing money, `baseAmount` when the source converts to its base currency, and the same `transferLinkId` on both legs of a transfer between own accounts. Override `dataRevision` when the source can tell cheaply that nothing changed.
3.  Translate source failures into `ConnectorAuthException`, `ConnectorRateLimitedException`, `ConnectorNotReadyException` or `ConnectorTransientException`; never put credentials into messages. The window (sync window, import start date) and the paging state are handled by the pipeline.
4.  Put source settings (base URL, timeouts) into a `@ConfigurationProperties` class under `frp.connector.<source>` and document them in the Administrator Manual.
5.  Do not use repositories (ArchUnit enforces it) and do not store anything: the pipeline persists the data. Test the connector against recorded responses of the source (see `WalletConnectorTest` and its JSON fixtures in `src/test/resources/wallet`); `FakeAccountingConnector` serves pipeline tests.
6.  In the frontend add the translations `connection.connectorTypes.<TYPE>` and `connection.credentialFields.<field>` (en and cs); the form is rendered from `GET /connectors`.

**Key Technologies:**

* Spring Boot: Provides the core framework for building back-end services.
* Spring Data JPA: Used for data access, making it easier to interact with the PostgreSQL database.
* PostgreSQL: A reliable relational database for storing family-related data.

**Security Considerations:**

* JWT Authentication: Tokens are used to manage secure sessions.
* Role-Based Access Control (RBAC): Different levels of access are provided (e.g., Admin vs. Regular User).

### Data Model

FRP has a relational data model, with key entities like User, Family Member, Task, Event, Property, etc.

**Key Components:**

* Users and Roles: Manage authentication and roles (e.g., admin, user).
* Family Entities: Represent family members, relationships, tasks, and events.
* Relational Mapping: Implemented using JPA to map Java objects to relational tables.

**The data model includes relationships like:**

* One-to-Many: Users to Tasks, Family to Family Members.
* Many-to-Many: Family Members to Events (shared events).

A detailed ER diagram will be included here to help visualize entity relationships.

### API Design

The back-end provides a series of RESTful APIs to interact with the data and services. Here are some key API examples:

* User APIs: Endpoints for registration, login, profile management.
* Family Management APIs: Endpoints to manage family members, assign roles, and view family information.
* Task Management APIs: Endpoints to create, update, delete, and retrieve tasks.

API Standards:

* RESTful: Each resource is represented with clear, consistent endpoints.
* HTTP Methods: GET (retrieve), POST (create), PUT (update), DELETE (remove).
* JSON: Payload format for data exchange between front-end and back-end.

### System Flow

**Flow Diagrams:**

* User Flow: Describe the flow from user login to accessing different modules.
* Data Flow: How data travels from the front-end through the back-end and gets processed.

Flow diagrams will provide a clear understanding of the interaction between various components of the system.

### Deployment and Scalability

FRP is built to be deployable in various environments:

**Deployment Setup:**

* Local Environment: Docker can be used to run all components locally for development purposes.
* Production Environment: The application can be deployed in Docker containers or any cloud platform like AWS, Azure, or Google Cloud, or it could run locally on in house server. 

**Scalability:**

Generally it should not be needed to scale the application, but if needed, the following strategies can be considered: 

* Load Balancing: Can be added to the front-end and back-end layers to manage growing demand.
* Database Scaling: PostgreSQL can be configured to support read replicas or use managed services.
