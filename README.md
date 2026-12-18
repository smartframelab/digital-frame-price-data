# Digital Frame & Smart Calendar Price Data

A small, dated dataset of hardware prices and subscription terms for shared family calendars and digital photo frames. Each observation records the seller, the exact variant, and the date it was checked, so you can tell a real price drop from a different configuration.

This dataset covers the US market and US dollar prices unless a record says otherwise.

## Why this exists

Prices for these devices are hard to compare. The same model name appears with different screen sizes, mounts, and subscription bundles, and retailer listings change without notice. Most "price history" pages do not say which SKU they tracked.

Every row here is tied to a named variant and a check date. Where a number could not be confirmed, it is `null` rather than guessed.

## Files

| File | Contents |
| --- | --- |
| `data/devices.json` | Device records: identity, display, platform, price, subscription model, source, check date |
| `data/devices.csv` | Flat version of the same device records for spreadsheets |
| `data/subscriptions.json` | Named subscription plans, fees, and what each plan changes |
| `data/price-observations.json` | Dated price observations, including conflicting seller quotes |
| `schema/devices.schema.json` | JSON Schema for `devices.json` |
| `SOURCES.md` | Source list, check dates, and limits of the data |

## Example record

```json
{
  "id": "skylight-calendar-2-15",
  "brand": "Skylight",
  "model": "Calendar 2, 15-inch Classic White",
  "category": "smart-calendar",
  "display": "15-inch touchscreen",
  "price": { "amount": 269.99, "observed": "2026-12-14", "seller": "Best Buy / Skylight", "variant": "SKU 6665550, model 152UEBA" },
  "subscription": { "required": false, "note": "Calendar Plus is optional." },
  "source": "https://www.bestbuy.com/product/skylight-calendar-2-15-inch-touchscreen-smart-calendar-and-chore-chart-white/6665550",
  "checked": "2026-12-14"
}
```

Fields are documented in `schema/devices.schema.json`. `null` means "not confirmed on the check date", not "free" and not "zero".

## What this dataset does not contain

- No editorial scores, rankings, "Best" labels, or recommendations.
- No affiliate or tracking links. Source links go to manufacturer or retailer pages.
- No live prices. A record is a dated observation, not a quote.
- No prediction of future prices.

If you need buying advice, interpret the numbers yourself or use the full reviews linked below.

## Full reviews and price guides

Detailed, dated reviews and buying guides for these devices are published at SmartFrameLab:

| Device | Full review or guide |
| --- | --- |
| Skylight Calendar 2 | https://smartframelab.com/reviews/skylight-calendar-review/ |
| Skylight Calendar 2 price history | https://smartframelab.com/deals/skylight-calendar-2-price-history/ |
| Cozyla Calendar+ 2 | https://smartframelab.com/reviews/cozyla-calendar-plus-review/ |
| Hearth Display | https://smartframelab.com/reviews/hearth-display-review/ |
| Dakboard | https://smartframelab.com/reviews/dakboard-review/ |
| Dragon Touch Digital Calendar | https://smartframelab.com/reviews/dragon-touch-digital-calendar-review/ |
| Apolosign Digital Calendar | https://smartframelab.com/reviews/apolosign-digital-calendar-review/ |
| Aluratek ECalendar AWFC15F | https://smartframelab.com/reviews/aluratek-ecalendar-awfc15f-review/ |
| Westsee / Zicalstar 15.6-inch | https://smartframelab.com/reviews/westsee-15-6-inch-digital-calendar-review/ |
| Nixplay W10K | https://smartframelab.com/reviews/nixplay-digital-photo-frame-review/ |
| Pexar PX-110 | https://smartframelab.com/reviews/pexar-digital-photo-frame-review/ |
| Pix-Star LUX 10 | https://smartframelab.com/reviews/pix-star-review/ |

Those pages carry the source citations, hands-on notes, and limitations that a flat dataset cannot.

## Updating the data

Prices are re-checked when a source changes or a sale is observed. Add a new entry to `price-observations.json` rather than overwriting the old one; the history is the point. When a device is re-checked, update its `checked` date and keep the old observation.

If two sellers disagree, record both with their own dates. Do not average them and do not present a manufacturer's suggested price as a street price.

## Contributing

Corrections are welcome. Include the seller, exact SKU or variant, a link to the listing, and the date you saw it. A correction without a source and a date cannot be verified and will not be merged.

## License

MIT. Use the data for any purpose, commercial or not. Attribution is appreciated but not required.

## Disclaimer

This is observational data, not buying advice. Retail prices change by seller, location, and time. Confirm the current total, including shipping, tax, and any subscription, before purchasing.
