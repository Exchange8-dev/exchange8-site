---
sidebar_position: 1
title: "Exchange8:Margin - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Exchange8-dev/exchange8-margin/edit/main/PRODUCT.md
---
# Exchange8:Margin - derivatives risk engine

The asynchronous, stateful derivatives-risk engine: it owns the
net-position ledger per (environment, account, contract) for
futures, perpetuals, and options; revalues positions from the mark
events; and issues margin calls.

## Use cases

- **Net-position ledger** - per-account, per-contract positions for
  listed derivatives; opening/closing events project into the
  authoritative position state.
- **Revaluation** - marks drive position revaluation on the
  configured cadence (scheduled platform work).
- **Margin calls** - shortfall detection issues calls with the full
  input snapshot; calls settle through the clearing tier's
  obligations.

