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

External sources of accounting data (BudgetBakers Wallet first, banks later) plug into the Accounting module through a generic connector SPI in `module/accounting/connector`, so a new source needs no change in the import pipeline:

*   **AccountingConnector**: A Spring bean per source with a stable `type()` code (e.g. `WALLET`). It declares the `credentialFields()` a connection needs, can `testConnection`, and fetches accounts, categories and pages of records (`fetchRecords(window, cursor)` returns a `RecordPage` with the next cursor; the `RecordWindow` is a record-date range, optionally limited to records updated since the last sync).
*   **Source-neutral records**: `ExternalAccount`, `ExternalCategory` and `ExternalRecord` (external id, account id, date, signed amount with currency, category, note, counterparty, state, transfer link id, `updatedAt` and the raw source payload).
*   **Connector exceptions** tell the pipeline how to react: `ConnectorAuthException` (fix credentials), `ConnectorRateLimitedException` (retry after the given duration), `ConnectorNotReadyException` (source still preparing data) and `ConnectorTransientException` (retry later).
*   **ConnectorRegistry**: Collects the connectors by type; a duplicate type fails the application start and an unknown type fails fast.
*   Connectors are read-only towards the source and only fetch and translate data; persistence is done by the import pipeline. An ArchUnit rule forbids connectors to depend on repositories.

**Import Staging:**

`ImportService.sync(connectionId)` fetches the records of a connection into the per-tenant staging table `acc_import_record` before anything is posted, so every sync is idempotent and can be re-run safely:

*   **Idempotent upsert**: One row per `(connection_id, external_id)` with the normalized record fields, the raw payload (JSONB) and a SHA-256 `payload_hash` of the content. Unchanged records only get a new `last_seen_at` (status and version stay); new and changed records become `NEW` (records deleted in the source `DELETED`), so posting picks them up again. Statuses: `NEW`, `POSTED`, `SKIPPED`, `ERROR`, `CONFLICT`, `DELETED`.
*   **Window and resume**: A sync fetches record dates from `frp.connector.sync-window-days` (default 90) days ago until today. Each page is committed in its own transaction together with the run (start, window, connector cursor) in `acc_connection.sync_state`; a sync that fails between pages resumes with the next page of the same run instead of starting over.
*   **Deletions**: Sources such as Wallet do not report deletions, so after the last page every record of the window that the run did not fetch is marked `DELETED`. A record that reappears goes back to `NEW`.
*   **One sync per connection**: The sync holds a PostgreSQL advisory lock per schema and connection for its whole duration; a second sync of the same connection fails immediately. An advisory lock is used instead of a row lock so the page transactions can still write the progress into the connection row.
*   Deleting a connection deletes its staged records.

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
