# Comic Shoppe POS

**[Technical proposal (PDF)](Windows_POS_Intranet_Proposal.pdf)** · [Architecture](#architecture) ·
[Checkout](#checkout) · [Store operations](#store-operations) · [Access migration](#access-migration) ·
[Offline rollout](#offline-rollout) · [Agent instructions](AGENTS.md) · [License](#license)

Comic Shoppe POS is a planned Windows point-of-sale system for a comic shop with two or more
registers. Every register will use the same catalogue, stock balances and sales history over
the store’s local network. All store operations must work without an internet connection.

**Project status — planning.** This repository contains the
[December 23, 2026 proposal](Windows_POS_Intranet_Proposal.pdf) and engineering standards.
There is no application to install or build yet.

## Architecture

Each register runs a native Windows client. One dedicated, always-on store PC hosts the service
and database. Only the service can change live store records.

| Component | Technology | Responsibility |
| --- | --- | --- |
| Register | C#, .NET 10 LTS, WPF, XAML and MVVM | Capture scans, show the cart and operate the local printer and cash drawer. |
| Store service | ASP.NET Core 10 hosted as a Windows service | Authenticate staff, enforce permissions, calculate totals, check stock and confirm sales. |
| Data access | Entity Framework Core 10 with Npgsql | Run queries, coordinate transactions and manage schema migrations on the server. |
| Database | PostgreSQL on the store server | Keep the shared catalogue, stock movements, sales, tenders and audit history. |

Registers reach the service over wired Ethernet using an internal hostname and a locally
trusted HTTPS certificate. Database credentials stay on the server. Sign-in, checkout, reporting,
backups and updates must work with internet access blocked.

## Checkout

Consider the last copy of an issue. Two cashiers can scan it into their carts, but only one
sale can take it out of stock. The store service checks availability again when it commits a sale.

1. The cashier scans a barcode or searches the catalogue, reviews the cart and records payment.
2. The register saves a unique sale ID before sending the request. It keeps that ID until it
   knows the outcome.
3. The service verifies permissions, prices, discounts, taxes and stock. It records the sale,
   lines, payment and inventory changes in one PostgreSQL transaction.
4. The register prints the confirmed receipt and shows the change due. A printer failure lets
   the cashier reprint the receipt without submitting another sale.

| Situation | Expected result |
| --- | --- |
| Two tills sell the last copy | One sale completes. The other till identifies the unavailable item and keeps the cart for correction. |
| The service commits but the reply is lost | The register retries the same request with the saved ID and gets the original receipt. Stock and payment are recorded once. |
| One till loses its connection | Checkout pauses on that till. Other connected tills continue trading. |
| The server or switch goes down | Affected tills pause checkout until they reconnect and resolve any pending sale. |

The first release is planned for cash payments. Staff may also record an amount and reference
for a payment confirmed separately. The POS will neither authorize cards nor store card numbers.

## Store operations

| Area | Planned capabilities |
| --- | --- |
| Catalogue and stock | Manage SKUs, barcodes, prices and suppliers. Receive purchase orders, count stock and record adjustments and transfers. |
| Sales and returns | Apply discounts and taxes, calculate change and link refunds and voids to the original sale. |
| Customers and reports | Review purchase history and balances. Reconcile sales, tax, returns and cash by business day, register and cashier. |
| Staff and devices | Assign cashier, supervisor and administrator permissions. Audit overrides and test scanners, printers and drawers at each register. |

## Access migration

The existing Microsoft Access database still needs to be inspected. Rehearse the following
process on an authorized copy while the old POS remains in use.

1. Inventory databases, linked tables, keys and relationships. Review queries, forms, reports,
   macros and VBA for pricing, rounding, tax and stock rules.
2. On an authorized Windows migration PC, read the copy with the Access Database Engine.
   Load PostgreSQL staging tables through a repeatable import. Map legacy keys, preserve barcode
   leading zeros, use exact decimal amounts and account for every rejected row.
3. Compare counts, daily sales, taxes, returns, customer balances and stock by SKU. Trace sample
   receipts to their lines. Resolve every unexplained difference before switching systems.
4. After closing, freeze Access writes, back up the source and run the final import. Repeat the
   reconciliation and test a sale and refund across two registers. Keep Access read-only after cutover.

If checks fail before opening, resume the old POS from a verified copy. Once live sales begin,
stop trading and reconcile every new transaction before any rollback. Never trade against
two independent sales records.

## Offline rollout

The planned offline installer has two roles. **Server** installs the service, PostgreSQL and
backup jobs. **Register** installs the desktop app and configures local devices. Verify signed
packages locally and test updates on a spare PC. Retain the previous installer and matching backup.

Before the pilot, block internet access and verify the following on actual store hardware.

- Install both roles, restart the server and sign in at two registers.
- Run the checkout scenarios above, print receipts, process a refund and reconcile stock and cash.
- Test barcode lookups and reports during concurrent sales against a full-size rehearsal import.
- Restore a database backup and archived transaction logs on a spare host. Check the latest receipt
  and stock totals. Store backups on a separate local device and rotate an encrypted copy offline.

## Contributing

Read [AGENTS.md](AGENTS.md) before making changes. Start with the rules for
[reuse and refactoring](AGENTS.md#reuse-and-refactoring), [UI consistency](AGENTS.md#ui-consistency)
and [validation](AGENTS.md#validation-and-errors). Use synthetic examples only. Keep store data,
Access files, backups, credentials and local settings out of Git.

## License

Comic Shoppe POS is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Ricardo Saracino.

Third-party software and drivers retain their own licenses and notices.
