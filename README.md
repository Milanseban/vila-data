# vila-data

Daily reference prices for four Kerala crops, collected from the official
boards by the Vila app's price job and published here for the app to read.

App URL: `https://raw.githubusercontent.com/Milanseban/vila-data/main/prices.json`

Updated three times a day (about 09:53, 17:23 and 21:53 IST).

## Sources

| Crop | Source | Unit |
|---|---|---|
| Rubber | Rubber Board, Kottayam and Kochi reference prices | INR per 100 kg |
| Pepper | NCDEX polled spot price, Kochi (history group `ncdex_kochi`); and IPSTA Cochin from the Spices Board current market price page, backed by its weekly Spice Market report (group `cochin`). The two series are kept separate. | INR per kg |
| Cardamom | Spices Board Small Cardamom e-auctions | INR per kg |
| Coffee | Coffee Board Daily Coffee Market Report: ICTA auction (national) and Karnataka raw coffee | INR per kg; INR per 50 kg |

All prices are the publishers' own reference figures. Nothing is computed,
averaged or converted. Rubber prices exclude GST, transport and other
incidentals, as the Rubber Board states.

## Files

* `prices.json`: the latest state of each crop.
  * `fresh`: fetched and validated on the latest run.
  * `stale`: the latest run failed; the last real publication is shown with
    its own source date until it passes the crop's cutoff.
  * `unavailable`: no price.
  Every price group carries the source's own `price_date`. Pepper groups
  also say `via` (`daily_page` or `weekly_report`): a weekly-report price
  is always published as `stale`, because the report runs one to two weeks
  behind.
* `history/<crop>.jsonl`: one line per crop group and source date
  (`group`, `price_date`, `rows`, `unit`, ...), append-only. Pepper history
  from 30 Jun 2025 was filled from the weekly Spice Market reports; each
  line names its report in `report_url`.

This is not trading advice. Check the publishing board before acting on a price.
