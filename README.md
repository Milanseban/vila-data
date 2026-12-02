# vila-data

Daily reference prices for four Kerala crops, collected from the official
boards by the Vila app's price job and published here for the app to read.

App URL: `https://raw.githubusercontent.com/Milanseban/vila-data/main/prices.json`

Updated three times a day (about 09:53, 17:23 and 21:53 IST).

## Sources

| Crop | Source | Unit |
|---|---|---|
| Rubber | Rubber Board, Kottayam and Kochi reference prices | INR per 100 kg |
| Pepper | Spices Board current market price (IPSTA, Cochin) | INR per kg |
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
  Every price group carries the source's own `price_date`.
* `history/<crop>.jsonl`: one line per new publication, append-only.

This is not trading advice. Check the publishing board before acting on a price.
