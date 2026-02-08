# Sales Subscription (sttl_sale_subscription)

Odoo 19 addon that adds **recurring / subscription sales**: products can be sold on a subscription with period-based pricing and automatic recurring invoicing.

**Author:** Silver Touch Technologies Limited  
**Website:** https://www.silvertouch.com  
**License:** LGPL-3 (see [LICENSE](LICENSE))

---

## Features

- Mark products as **recurring** with period-based pricing (days, weeks, months, years)
- **Subscription orders**: recurrence, next invoice date, status (Pending / Running / End)
- **Recurring invoices**: cron generates invoices and (for stock) deliveries on schedule
- **Email notifications** before renewal (configurable days)
- **Close subscription** with a reason (wizard + stored reason)
- No mixing of recurring and non-recurring lines on the same order

## Dependencies

- **Sales** (sale_management)
- **Inventory** (stock)
- **Invoicing** (account)
- **Discuss** (mail)
- **Products** (product)

## Installation

1. Place this folder inside your Odoo addons path.
2. Update the app list (Apps → Update Apps List).
3. Search for **Sales Subscription** and install.

## Version

- **Odoo:** 19.0 (Community)
- **Module version:** 19.0.1.0
