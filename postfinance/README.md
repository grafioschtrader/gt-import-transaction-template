# PostFinance (E-Trading)

The PDF regression collection contains 21 transaction statements and one migration-transfer notice from 2006 to 2026.
Nineteen examples were added from original PDFs, extracted with PDFBox sorted by position and anonymized. Financial
values and line order are retained. The added net amounts do not exceed CHF 15,061.15, USD 3,439.78 or EUR 55.88; the
largest printed nominal bond amount is CHF 15,000. All selected examples stay below CHF 45,000.

Seven existing PDF templates were corrected: old bond trades, early share purchases, old distributions and coupons,
new coupons, new capital-gain distributions and new dividends. The changes cover decimal commas and dot/space grouping,
missing security currencies and execution dates that differ from statement/value dates. No new template was added.

Migration notices dated 15 May 2016 are transfers, not additional purchases. The new platform templates retain their
existing validity dates of 16 May 2016. Migration transfers are not imported by these transaction templates.

One old CHF distribution prints 650 units at CHF 2.1912 and a gross/net payment of CHF 1,424.30. The legacy distribution
template configures calcRounding=CHF=0.05 for that CHF 0.02 arithmetic difference. Other currencies and bond purchases
do not receive that tolerance.

The Grafioschtrader PostfinancePdfTemplateTest checks the selected statements' dates, ISINs, quantities, prices,
currencies, taxes, fees, accrued interest, Trading Credit discounts and net amounts. It also verifies that a migration
transfer is not a purchase and a missing execution fee cannot be hidden as rounding. Run from that repository's backend:

```text
mvn -pl grafioschtrader-server -Dtest=PostfinancePdfTemplateTest test
```

This sample does not establish coverage of every archive document, conversion, cancellation or corporate-action variant.
CSV templates were not changed or tested as part of this PDF review.
