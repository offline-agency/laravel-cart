# Laravel Cart v4

A Laravel shopping cart with VAT, item/cart coupons, session or database persistence,
resources and testing helpers. It fits applications that own their catalog and checkout.
Choose a full commerce framework when you also need inventory, orders, payments,
shipping or a redemption ledger. No production adoption or comparative performance is claimed.

- [Capabilities and release availability](capabilities.md), [adoption recipes](recipes/index.md)
- [Post-discount tax allocation](post-discount-tax.md)
- [Installation](installation.md) and [configuration](configuration.md)
- [Usage and executable example](usage.md), [full API reference](reference.md)
- [Product identity](product-identity.md), [server coupon/checkout policy](recipes/coupons-checkout.md)
- [Money and tax](money-and-tax.md), [coupons](coupons.md)
- [Storage and atomic mutations](storage.md), [authentication](authentication.md)
- [Testing](testing.md), [upgrading](upgrading.md), [troubleshooting](troubleshooting.md)
- [Read-path measurements](performance.md), [Redis design proposal](../proposals/redis-cart-storage.md), [Money design proposal](../proposals/exact-money.md)
- [Agent integration](agents.md), [dated alternatives](alternatives.md)

## What changed across 4.x

- **4.3.0:** PHP 8.6 support, tested with Laravel 13 only; 4.0.0 to 4.2.1 support PHP 8.4 and 8.5.
- **4.2.1:** product lookups match the [exact string ID](product-identity.md), so `042` no longer finds product 42.
- **4.2.0:** read-only [payableTaxBreakdown()](post-discount-tax.md) allocates cart-coupon discounts per row and VAT rate.
- **4.1.0:** [atomic live mutations](storage.md), repricing that keeps and reapplies item coupons, and opt-in [guest cart transfer](authentication.md).

Do not assume these guarantees on earlier releases; see the [capability map](capabilities.md).
Public amounts remain floats, legacy VAT methods are still calculated before cart coupons,
and the tax allocation is not a fiscal certification.
