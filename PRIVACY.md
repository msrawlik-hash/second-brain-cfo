# Privacy Policy — Second Brain CFO

_Last updated: 2026-07-20_

**Second Brain CFO** is a personal finance application operated by a single
individual for their own use. It has no customers, no other users, and no
commercial purpose.

## What data the application accesses

Through [Plaid](https://plaid.com/legal), with the account owner's explicit
consent at each institution: account balances, credit-card liability details
(APRs, statement dates, due dates, minimum payments), and loan balances.
Access is read-only. The application never receives banking credentials —
authentication happens directly between the account owner, Plaid, and the
institution (via OAuth where supported).

## How data is stored

On the owner's private, access-controlled server. Stored records are masked
to institution name and last four digits of the account — full account
numbers are never requested (the Plaid Auth product is not used) and never
stored. API credentials and access tokens are kept in a permission-restricted
configuration file outside the data store.

## Sharing

None. Data is never sold, shared, transferred, or disclosed to any third
party, and is not used for advertising, analytics, or model training.

## Retention and deletion

All data is under the owner's direct control and can be deleted at any time.
Unlinking an institution (via Plaid item removal) immediately ends all data
access for that institution.

## Contact

Questions about this policy: open an issue on this repository.
