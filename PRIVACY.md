# Comic Shoppe POS Privacy Policy

**Planning stage.** This repository contains a [technical proposal](Windows_POS_Intranet_Proposal.pdf) and development guidance. The following requirements describe the proposed store system. There is no running application here.

## Public contributions

Use synthetic examples. Keep customer and staff records, Access files, database exports, backups, credentials and store settings out of Git, screenshots and test logs.

## Store records

The [proposed architecture](README.md#architecture) keeps the catalogue, sales, customer balances and audit history on the store network. The service authenticates staff and controls access. Database credentials stay on the server.

## Payments and backups

The [checkout design](README.md#checkout) supports cash and a reference for separately confirmed payments. It excludes card authorization and storage of card numbers. The [offline rollout](README.md#offline-rollout) describes local backups, encrypted offline copies and restore checks.

## Before rollout

Verify the implemented data flows, access controls, retention periods and store contact details before publishing an operational notice.
