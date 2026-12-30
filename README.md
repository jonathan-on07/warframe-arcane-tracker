# Warframe Arcane Tracker

A Python script that pulls live Warframe Arcane market prices from the **Warframe.market v2 API** while staying safely under public rate limits.

## Features

- Uses a persistent `requests.Session` with a descriptive `User-Agent` and platform/crossplay headers
- Built-in `429 Too Many Requests` retry handling with `Retry-After` backoff and request spacing (~2.5 req/s)
- Fetches item metadata (`/v2/item/{slug}`) and live order books (`/v2/orders/item/{slug}`) through a shared `fetch_json` helper
- Filters live sell orders for arcanes from **ingame** sellers to find the lowest active platinum price
- Creates a horizontal boxplot visualisation of the profitability of the arcane packs 

## Requirements

- Python 3.8+
- `requests`
- `pandas`
- `numpy`
- `time`
- `matplotlib.pyplot`

## Example Output
![Example output of arcane pack ranking](assets/ranking-graph-example.png)

Install dependencies:

```bash
pip install -r requirements.txt
```bash
## Author

Jonathan Nkana

Bachelor of Science in Actuarial and Financial Mathematics - University of Pretoria
