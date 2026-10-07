# User Manual

The User Manual contains instructions for:

* Adding and managing family members
* Creating tasks and managing calendars
* Generating shopping lists and managing household budgets

It’s designed for non-technical users who need guidance on day-to-day operations in FRP.

## Importing Accounting Data from BudgetBakers Wallet

FRP can import your accounts, categories and records from [BudgetBakers Wallet](https://budgetbakers.com/) into the Accounting module and keep them up to date. Each Wallet record becomes a transaction in FRP; a transfer between two of your accounts becomes one transaction. The import only reads from Wallet, it never changes anything there.

### What you need

* **Wallet Premium.** The Wallet REST API is available only with the Premium plan.
* **An API token.** Sign in to the Wallet web app and open [Settings > REST API](https://web.budgetbakers.com/settings/rest-api). Create a token and copy it; treat it like a password. You can revoke it there at any time.
* **Currencies in FRP.** Every currency used by your Wallet accounts must exist in the Accounting module (*Currency Management*). Records in a missing currency show an error until you add it.

### Connecting Wallet

1. Open the Accounting module and click **Connections**, then **Add connection**.
2. Pick **BudgetBakers Wallet** as the source and give the connection a name (e.g. "Wallet").
3. Paste the **API token**. FRP checks it with Wallet before saving; a rejected token is not stored. The token is stored encrypted and is never shown again.
4. Set **Import records from**: the first sync imports all records from this date on. Leave it empty only if you want just the last 90 days.
5. Optionally change the **Sync interval** (default 360 minutes, i.e. every 6 hours) and save.

The connection appears in the list with its state (*Active*, *Disabled*, *No credentials*, *Credentials rejected*), the last and the next sync. **Test** checks the stored token again, **Disable** stops the automatic sync, **Delete** removes the connection and its import data, but the transactions already posted stay in FRP.

### Mapping accounts and categories

Before records can be posted, FRP needs to know which of its accounts each Wallet account and category belongs to. Open the connection and go to the **Mapping** tab:

1. Click **Refresh from source** to load your Wallet accounts and categories (new ones appear here after every refresh, unmapped).
2. For each **external account** pick an FRP asset or liability account (cash, current, saving, credit card, loan) in the same currency. For each **external category** pick an expense or revenue account.
3. Or let FRP create them: choose a node of the account tree under **Create under** and click **Create missing accounts**. Every unmapped account or category gets a new FRP account with the same name and is mapped to it. A currency of an external account that FRP does not have yet is added automatically.
4. Tick **Ignore** for an account or category you do not want to import; its records are skipped.
5. Optionally set fallback **Expense account** and **Revenue account** (e.g. "Uncategorized expense" and "Uncategorized income") for records whose category you do not map, and click **Save fallback accounts**.

### First import

Click **Sync now**. The sync runs in the background; its result shows up in the **Sync history** tab with the number of fetched, new, updated, deleted and posted records and any errors. A large history can take several runs, because Wallet limits how many requests FRP may send per hour; the import continues where it stopped. If Wallet is still preparing your data (right after you enabled the API), FRP tries again in about 30 minutes.

After that, FRP synchronizes automatically at the chosen interval. Changes you make in Wallet (edits and deleted records within the last 90 days) are applied to the transactions in FRP. Imported transactions show an **Imported from <connection>** badge in the transaction list of an account.

### Resolving problems

The **Records to review** tab lists the records that need your attention:

| Status | Meaning | What to do |
|--------|---------|------------|
| *Waiting* | The account or category of the record is not mapped. | Map it in the **Mapping** tab (or set a fallback account); the record is posted with the next sync. Or click **Ignore**. |
| *Error* | Posting failed, the reason is shown with the accounts of the record (e.g. a missing currency, a record with a zero amount, a transfer whose amounts do not match). | Fix the cause and click **Retry**, or **Ignore** the record. |
| *Conflict* | The record changed in Wallet, but you also edited or deleted its transaction in FRP. FRP never overwrites your changes on its own. | **Keep FRP version** keeps the transaction as it is now; **Use source version** replaces it with the data from Wallet. |

Click a record (or its reason) to see its details: the amounts, the account and category in Wallet and the FRP accounts they are mapped to, the other account of a transfer, the sync times and the raw data received from Wallet.

An ignored record stays skipped until it changes in Wallet.

If the connection shows **Credentials rejected**, Wallet refused the token: it was revoked, it belongs to another app, or the Premium plan expired. Automatic syncs stop until you create a new token in Wallet, open **Edit** on the connection and paste it.

A *Failed* run in the sync history shows the error message. Temporary Wallet outages and rate limits are retried automatically; a failed run is resumed by the next one.
