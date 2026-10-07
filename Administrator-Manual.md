# Administrator Manual

This manual is for system administrators. It covers topics such as:

* Setting up and managing user roles
* Configuring application settings
* Monitoring system logs and backups

Administrators can find the necessary information for managing and maintaining the FRP system effectively.

## Accounting Import Connectors

The Accounting module imports accounts, categories and transactions from external sources (currently BudgetBakers Wallet). Users set up the connections themselves (see the [User Manual](https://github.com/dvdmchl/frp/wiki/User-Manual#importing-accounting-data-from-budgetbakers-wallet)); the administrator provides the encryption key and may tune the synchronization. How the import works is described in the [Software Design Documentation](https://github.com/dvdmchl/frp/wiki/Software-Design-Documentation).

All settings are Spring properties of the backend. Set them in `application.properties`, as JVM system properties or as environment variables (upper case, dots and dashes replaced by underscores: `frp.connector.sync-runs-kept` becomes `FRP_CONNECTOR_SYNC_RUNS_KEPT`). With Docker Compose add the variables to the `environment` of the `backend` service, preferably from an `.env` file that is not committed.

### Properties

| Property | Environment variable | Default | Description |
|----------|----------------------|---------|-------------|
| `frp.connector.encryption-key` | `FRP_CONNECTOR_ENCRYPTION_KEY` | *(none)* | Secret encrypting the credentials of connections: any text (a 256-bit AES key is derived from it with SHA-256) or a Base64 encoded AES key of 16, 24 or 32 bytes, which is used as is. Required for creating connections. Never commit it. |
| `frp.connector.encryption-key-version` | `FRP_CONNECTOR_ENCRYPTION_KEY_VERSION` | `1` | Version of the current key, stored with every encrypted credential. Increase it when rotating the key. |
| `frp.connector.previous-encryption-keys.<version>` | `FRP_CONNECTOR_PREVIOUSENCRYPTIONKEYS_<version>` | *(none)* | Retired keys by version, so credentials encrypted before a rotation can still be read. |
| `frp.connector.scheduled-sync-enabled` | `FRP_CONNECTOR_SCHEDULED_SYNC_ENABLED` | `true` | Switches the scheduled synchronization on or off. Manual *Sync now* works either way. |
| `frp.connector.sync-check-interval` | `FRP_CONNECTOR_SYNC_CHECK_INTERVAL` | `PT5M` | How often the scheduler looks for connections whose sync interval elapsed (ISO-8601 duration). The interval of each connection (default 6 hours) is set by the user. |
| `frp.connector.sync-not-ready-retry` | `FRP_CONNECTOR_SYNC_NOT_READY_RETRY` | `PT30M` | Delay of the next sync when the source is not ready to serve data yet (e.g. Wallet runs its initial sync). |
| `frp.connector.sync-window-days` | `FRP_CONNECTOR_SYNC_WINDOW_DAYS` | `90` | How many days back a sync fetches records. Changes and deletions in the source older than this window are not picked up. The first sync of a connection always starts at its import start date. |
| `frp.connector.sync-runs-kept` | `FRP_CONNECTOR_SYNC_RUNS_KEPT` | `50` | How many of the latest runs are kept in the sync history of each connection. |
| `frp.connector.wallet.base-url` | `FRP_CONNECTOR_WALLET_BASE_URL` | `https://rest.budgetbakers.com/wallet` | Base URL of the BudgetBakers Wallet REST API. |
| `frp.connector.wallet.timeout` | `FRP_CONNECTOR_WALLET_TIMEOUT` | `PT30S` | Connect and read timeout of a request to the Wallet API. |

Synchronizations run on the shared `frpExecutor` thread pool (`frp.executor.corePoolSize`, default 5).

### Setting up the encryption key

The key can be any text, like `JWT_SECRET_KEY`, e.g. a long random passphrase from a password manager. The backend derives a 256-bit AES key from it with SHA-256, so a long, random value matters: a short or guessable text weakens the encryption. A value that is valid Base64 of exactly 16, 24 or 32 bytes is used directly as the AES key, so keys generated that way before keep working. Pass the key to the backend:

```yaml
# docker-compose.yml, service backend
environment:
  FRP_CONNECTOR_ENCRYPTION_KEY: ${FRP_CONNECTOR_ENCRYPTION_KEY}
```

Keep a copy of the key in a safe place (password manager). Without it the stored credentials cannot be decrypted and every connection needs its credentials entered again. Changing the text of the key, even slightly, is the same as a new key: use the rotation below instead. A blank retired key stops the application at startup. Without any key the application starts, but creating a connection or setting credentials fails.

### Rotating the encryption key

Every stored credential remembers the version of the key that encrypted it, so a key can be replaced without losing access:

1. Generate a new key.
2. Move the current key to `frp.connector.previous-encryption-keys.<current version>` (e.g. `FRP_CONNECTOR_PREVIOUSENCRYPTIONKEYS_1`).
3. Set the new key as `frp.connector.encryption-key` and increase `frp.connector.encryption-key-version` (e.g. to `2`).
4. Restart the backend. Existing credentials are still decrypted with the old key; new or changed credentials are encrypted with the new one.
5. Existing credentials are not re-encrypted automatically: they move to the new key when the user enters them again (edit the connection and fill in the credentials). Which connections still use an old key shows a query in each tenant schema:

   ```sql
   SELECT name, credentials_key_version FROM <schema>.acc_connection WHERE credentials_key_version <> 2;
   ```

6. Remove the old key from `previous-encryption-keys` only when no connection uses it any more. A connection whose key is gone fails to synchronize until its credentials are entered again.

If a key leaked, rotate it and have the credentials re-entered right away; for Wallet the user should also revoke the API token in Wallet and create a new one.

### Monitoring synchronization

* Every run is in the *Sync history* of the connection (status `SUCCESS`, `PARTIAL`, `FAILED` with an error message). Runs are also in the tenant table `acc_sync_run`.
* A source that rejects the credentials (e.g. a revoked Wallet token or an expired Premium plan) pauses the schedule of the connection (state *Credentials rejected*) until the user sets new credentials.
* Rate limited sources are retried after the time the source asks for; BudgetBakers Wallet allows about 300 requests per hour and token, shared with Wallet MCP. A Wallet without changes costs one request per sync.
* A run cut off by an application stop stays `RUNNING` until the next run of the connection marks it `FAILED`; the next run resumes the import with the next page.
