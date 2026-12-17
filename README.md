# Sales data converter

Converts the portal's three **Tally Flat File** exports into one pipe-delimited **SalesData** file.

**Use it here:** https://haikalmhmn.github.io/sales-data-converter/

## How to use

1. Export the **Tally Flat File Master** from the portal (one file with bills, items and payments for every outlet). The three separate Tally Flat Files still work too.
2. Open the link above and drop the file in. With separate files, drop them all at once, in any order — the page works out which is which.
3. Check that the totals match. The file name is filled in from the sales date (`YYYYMMDD_SalesData`, e.g. `20261216_SalesData`) in the box above the button — change it there if needed (`.csv` is added automatically) — then click **Download file**.

Everything runs in the browser: the sales files are never uploaded anywhere.

## Output format

```
Bill Level:    outlet|date|time|cashier|sales no|sales type|sub sales type|rounding|total
Detail Level:  sales no|item code|item name|category|uom|price ex tax|price inc tax|qty|discount|tax code|tax %|tax|final amount
Payment Level: sales no|method|sub method|amount
```

Each bill is followed by its items, then its payment. Lines end with CRLF.

## Payment types

Every payment type the converter knows, and how it is written in the SalesData file. A type that is not on this list is flagged on the page as **new** and written as the portal gives it — send it over to be added.

| Portal export | Written as (method \| sub method) |
|---|---|
| Other( GrabFood ) / Other( Grabfood ) | `Other\|Grabfood` |
| Other( FoodPanda ) | `Other\|Foodpanda` |
| Other( ShopeeFood ) | `Other\|ShopeeFood` |
| Other( Easyeat ) | `Other\|Easyeat` |
| Other( Card ) | `Other\|Card` |
| Other( DuitNow QR ) | `Other\|DuitNow QR` |
| Other( E-wallet ) | `Other\|E-wallet` |
| Other( Catering ) | `Other\|Catering` |
| Other( Complimentary ) | `Other\|Complimentary` |
| Card() | `Card\|` |
| Card(fpx) | `Card\|fpx` |
| Card(mastercard) | `Card\|mastercard` |
| Card(revenuemonster) | `Card\|revenuemonster` |
| EWallet(Foodle) | `EWallet\|Foodle` |
| cash | `Cash\|` |

Grabfood and Foodpanda follow the spelling in the original SalesData sample. A bill with an amount but no payment method is written as `Other|` and flagged.

## Notes

- Works with both versions of the portal export. The newer export (with `MGST Tax` columns) gives add-ons their own codes and names, e.g. `KFCV40 Grape Cream Soda (Set)`. With the older export, add-ons are labelled `Add-on: <main item>`.
- Built for full-day uploads: thousands of rows across many outlets in one go (tested with 12 outlets, 1,728 bills, 8,796 item lines in under a second). Outlets are written A–Z, bills by time within each outlet, and the page shows a per-outlet bill count and total.
- In the Master file the portal puts each bill's total and rounding on one of its item rows (RM0 on the others); the converter adds them up per bill. RM0 bills with no payment get no payment line.
- Bills with an amount but no payment method in the export are flagged on the page.
- The separate items and payments files carry no outlet, so every sales number must be unique across outlets. If one appears on more than one bill, the page warns about it.
- Dates can be text (`16/12/2026`) or real Excel dates; both come out as `yyyy-MM-dd`.
- UOM defaults to `EACH` and SST to `6.00` when the export leaves them blank or zero.
