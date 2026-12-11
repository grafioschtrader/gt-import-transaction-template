# Migros Bank import templates

The PDF templates and anonymized examples cover selected statements from 2007 to 2026:

- Legacy uppercase trade and dividend statements with comma thousands separators and Valor references.
- Trade confirmations with apostrophe thousands separators and either trailing or leading minus signs.
- Changed header layouts, execution dates that differ from order dates, and multiple executions in one trade.
- Bond purchases with accrued interest, bond coupon payments, and dividend payments with optional separate taxes.

The examples retain PDFBox's line order (sorted by position). Names, addresses, personal telephone numbers, customer,
account/depot numbers, order references and document identifiers are anonymized. The original PDF files are not included.
The 17 added examples have net amounts of at most CHF 9,684.05, USD 4,573.93 or EUR 2,453.34; their largest printed bond
nominal amount is CHF 35,000. All selected documents stay below CHF 45,000.

The oldest statements contain a Valor reference but no ISIN. Their templates retain the Valor in sf1; assigning the
security may require manual selection. Legacy bond purchases, redemptions, cancellations, splits and liquidations have
not been covered by these examples.

The corresponding Grafioschtrader MigrosBankPdfTemplateTest checks all 20 recorded examples against independently
recorded dates, quantities, prices, currencies, taxes, fees, accrued interest and booked net amounts. Run it from that
repository's backend directory:

```text
mvn -pl grafioschtrader-server -Dtest=MigrosBankPdfTemplateTest test
```

CSV account and security transaction imports are not covered by these templates.
