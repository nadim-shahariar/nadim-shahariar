# Vehicle parts POS
**Domain:** vehicle spare-parts retail · **Status:** implemented workflows documented; deployment unverified

## Business problem
A parts counter must find compatible products quickly, track stock for the exact variant, and protect purchase-cost information while selling for cash or credit.

## Technical approach
The Laravel 12 application combines vehicle-fitment and cross-reference search with a table-style POS. Variant stock is independent; selling one variant does not borrow from another. Numeric costs are permission-gated and excluded from cashier responses and customer documents.

The repository documents split payments, customer credit limits and collections, returns and credit notes, shift closing, stock movements, VAT calculations, and printable invoices.

## Engineering decisions
- Keep compatibility search close to the counter workflow.
- Validate and decrement the selected variant's stock.
- Enforce cost privacy on the server.
- Record stock movements and audit events.
- Link returns to source invoices.

## Evidence and limits
[Source, screenshots, setup, and tests](https://github.com/nadim-shahariar/dubai_pos)

The documented VAT features are implementation details, not a claim of legal certification. Test results in the repository are historical; no fresh application test run is asserted here. Live deployment and business outcomes have not been independently verified.

[Discuss a related project on LinkedIn](https://www.linkedin.com/in/k-m-nadim-shahariar-37b21a190/)
