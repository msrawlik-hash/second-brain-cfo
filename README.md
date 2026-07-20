# Second Brain CFO

A **personal, single-user finance dashboard**, self-hosted and operated solely
by its owner. It aggregates the owner's own financial accounts — bank
balances, credit-card balances and terms (APRs, statement and due dates), and
loan balances — into one private net-worth and cash-flow report.

## How it works

- Account connections are made through [Plaid](https://plaid.com) using
  Plaid Link (including OAuth at institutions that support it). The
  application **never sees or stores bank usernames or passwords**.
- Access is **read-only**: balances and liability details only. The
  application cannot move money, initiate payments, or modify accounts in
  any way.
- Data is stored **locally on the owner's private server**, in masked form:
  institution name and last four digits only — never full account numbers.
- There are no other users, no third-party integrations, no analytics, no
  advertising, and no data sharing of any kind.

The source code is private personal tooling and is not published. This
repository exists to describe the application and host its
[privacy policy](PRIVACY.md).
