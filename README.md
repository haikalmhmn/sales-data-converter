# Sales data converter

Converts the portal's three **Tally Flat File** exports into one pipe-delimited **SalesData** file.

**Use it here:** https://haikalmhmn.github.io/sales-data-converter/

## How to use

1. Export the three Tally Flat Files from the portal (bills, items, payments) for the same date.
2. Open the link above and drop all three files in, in any order — the page works out which is which.
3. Check that the totals match, then click **Download file**. It is named `YYYYMMDD_SalesData_1.csv` after the sales date.

Everything runs in the browser: the sales files are never uploaded anywhere.

## Output format

```
Bill Level:    outlet|date|time|cashier|sales no|sales type|sub sales type|rounding|total
Detail Level:  sales no|item code|item name|category|uom|price ex tax|price inc tax|qty|discount|tax code|tax %|tax|final amount
Payment Level: sales no|method|sub method|amount
```

Each bill is followed by its items, then its payment. Lines end with CRLF.

## Notes

- Add-on lines (sauces, drinks, flavours) are kept as separate lines labelled `Add-on: <main item>`, because the portal export doesn't name them yet.
- UOM defaults to `EACH` and SST to `6.00` when the export leaves them blank or zero.
