# Turo Listings: Python & JavaScript examples

Download rental car listings on Turo for any city and trip dates as JSON, CSV or Excel, with prices, ratings, trip counts and vehicle details.

These examples use the [Turo Vehicle Listings Scraper](https://apify.com/knagymate/apify-turo-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Turo.

## What you get

- Daily price and total trip price, before and after discounts
- Make, model, year, type, seats, rating and number of completed trips
- All-Star Host flag, badges and new listing flag
- Features, extras with prices, included mileage, fuel economy and booking requirements (`includeDetails`)
- Delivery locations and fees (`includeDetails`)
- Filters for make, model, year, body style, fuel type, features, price and more

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Reviewer, host and review identifiers, links and reply texts are removed, dates are cut to the day and long texts are shortened.

## Free dataset and article

- **Dataset:** 56,888 cars in 15 US cities, collected with this Actor in December 2026, on [Kaggle](https://www.kaggle.com/datasets/mtkovcsnagy/turo-listings-in-15-us-cities-by-host-fleet-size) and [Hugging Face](https://huggingface.co/datasets/knagymate/turo-listings-15-us-cities). It is a simplified version with rounded prices and trip counts, and without links and IDs.
- **Article:** [7% of Turo hosts have 44% of the cars](https://dev.to/knagymate/7-of-turo-hosts-have-44-of-the-cars-i-counted-56888-listings-in-15-us-cities-4j2m), with charts and Python code.

## Who it is for

- **Turo hosts:** set your price next to similar cars in your city
- **Host tools and consultants:** add current market listings to your own reports
- **Market research:** compare supply and daily prices between cities
- **Car rental companies:** follow peer-to-peer prices for the same travel dates

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "location": "los angeles",
    "maxVehiclesReturn": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/apify-turo-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("year"), item.get("make"), item.get("model"), item.get("dailyPrice"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  location: "los angeles",
  maxVehiclesReturn: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/apify-turo-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.year, item.make, item.model, item.dailyPrice);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 vehicles ≈ $5.02 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 vehicles | $0.27 | $0.12 |
| 1,000 vehicles | $5.02 | $2.50 |
| 10,000 vehicles | $50.02 | $25.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/apify-turo-scraper) always shows the current ones. The examples stop at 50 vehicles, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. Change the travel dates if they are in the past.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Survey prices in a city | A quick price snapshot for fixed trip dates, without opening every vehicle. | [city-price-survey.json](examples/city-price-survey.json) | [Run it](https://apify.com/knagymate/apify-turo-scraper) |
| Price your own car | The same model and age in your city, with extras and included mileage. | [price-my-tesla.json](examples/price-my-tesla.json) | [Run it](https://apify.com/knagymate/apify-turo-scraper) |
| Measure electric car supply | Only electric vehicles, with battery range in the details. | [ev-supply.json](examples/ev-supply.json) | [Run it](https://apify.com/knagymate/apify-turo-scraper) |
| Study All-Star hosts | What well rated hosts offer and charge for SUVs. | [top-hosts.json](examples/top-hosts.json) | [Run it](https://apify.com/knagymate/apify-turo-scraper) |
| Find a cheap weekend car | Lowest daily prices first, with a limit on the total trip price. | [budget-trip.json](examples/budget-trip.json) | [Run it](https://apify.com/knagymate/apify-turo-scraper) |

## FAQ

**What are the limits?** One location per run, at least 10 vehicles. The Actor returns 200 vehicles by default; `maxVehiclesReturn` changes that, and it can go above the 200 vehicles that Turo shows for one search.

**Which price should I use?** `dailyPrice` and `totalTripPrice` are the prices shown on Turo for the trip dates, before taxes. `avgDailyPrice` is lower than the price on the site and is kept for older integrations.

**How can I make runs faster?** Set `includeDetails` to `false`. You still get prices, ratings and trip counts, but `details` stays empty.

**Does it need a Turo account?** No. It returns public listings that are visible without logging in.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Turo and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [ParkWhiz Parking Prices Scraper](https://apify.com/knagymate/parkwhiz-scraper): hourly, airport and monthly parking prices and availability in the United States and Canada.
- [Airbnb Reviews Scraper](https://apify.com/knagymate/airbnb-reviews-scraper): guest reviews of Airbnb listings, with host responses and category ratings.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
