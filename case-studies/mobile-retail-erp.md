# Mobile retail ERP
**Domain:** mobile handset retail · **Status:** in development

## Business problem
A handset retailer needs to track each physical phone through stock intake, transfers, sale, and possible exchange while keeping payments and receivables traceable.

## Technical approach
The Laravel 12 and Livewire application models handset identity through IMEI tracking, inventory events, and cost-basis cycles. Domain services own multi-table transactions. Server-side permissions scope access by unit and mask costs.

Implemented workflows documented in the public repository include POS with split payments, printable invoices, installment schedules and collections, branch transfers, purchases, exchange/trade-in, temporary deliveries, and balanced accounting journals.

## Engineering decisions
- Preserve a handset's identity across its lifetime.
- Append inventory events to explain custody changes.
- Use decimal money arithmetic and database constraints.
- Keep financial and stock changes within transactions.

## Evidence and limits
[Source and setup](https://github.com/nadim-shahariar/mobile_erp) · [Implementation status](https://github.com/nadim-shahariar/mobile_erp/blob/main/IMPLEMENTATION_STATUS.md)

The documented core is implemented, with later phases partial. Cashier shifts, returns/refunds, approval thresholds, and full reporting/export remain outside the documented completed scope. Production usage and commercial impact have not been verified.

[Discuss a related project on LinkedIn](https://www.linkedin.com/in/k-m-nadim-shahariar-37b21a190/)
