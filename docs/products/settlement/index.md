---
sidebar_position: 1
title: "Exchange8:Settlement - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Exchange8-dev/exchange8-settlement/edit/main/PRODUCT.md
---
# Exchange8:Settlement - external settlement integrations

The external settlement integrations service: novation (the central
counterparty substitutes itself for both original counterparties per
trade), custody and collateral for crypto and fiat rails, and
give-up/give-in flows.

## Use cases

- **Novation** - cleared trades transform into CCP-facing obligations;
  original counterparty exposure terminates at the CCP boundary.
- **Custody & collateral** - asset positions and collateral movements
  at external custodians integrate through their own rails.
- **Give-up / give-in** - broker-to-clearing-broker transfers with
  full audit on both sides.

