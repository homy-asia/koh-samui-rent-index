# Koh Samui rent index

Median monthly asking rents on Koh Samui, Thailand, by district and number of bedrooms. One CSV file per month, published by [Homy Asia](https://homy.asia/en/prices/?utm_source=github&utm_medium=referral&utm_campaign=rent-index).

**Latest: December 2026**, computed on 28 December 2026 from 981 rental listings with a monthly price.

## Whole island, December 2026

| Size | Median, THB/month | Listings | Middle half, THB |
|---|---:|---:|---|
| All | 48,000 | 981 | 25,000–100,000 |
| Studio or 1 bedroom | 20,000 | 203 | 15,000–30,000 |
| 2 bedrooms | 38,000 | 264 | 26,000–65,000 |
| 3 bedrooms | 100,000 | 297 | 70,000–125,000 |
| 4+ bedrooms | 125,000 | 103 | 100,000–200,000 |

"Middle half" is the range from the 25th to the 75th percentile of asking prices.

## By district, December 2026 (median, THB per month)

| District | Listings | All | Studio or 1 bed | 2 bed | 3 bed | 4+ bed |
|---|---:|---:|---:|---:|---:|---:|
| Maenam | 152 | 38,000 | 20,000 | 32,500 | 80,000 | — |
| Chaweng | 133 | 45,000 | 20,000 | 47,500 | 99,000 | 122,500 |
| Lamai | 128 | 72,500 | 25,000 | 49,000 | 95,000 | 125,000 |
| Bophut | 109 | 55,000 | 23,900 | 45,000 | 120,000 | 150,000 |
| Bangrak | 75 | 55,000 | 27,000 | 44,000 | 100,000 | — |
| Plai Laem | 53 | 80,000 | 17,500 | 45,000 | 110,000 | 130,500 |
| Bang Por | 50 | 90,000 | 35,000 | 33,000 | 125,000 | 140,000 |
| Taling Ngam | 40 | 35,000 | — | 37,000 | 43,000 | — |
| Lipa Noi | 37 | 25,000 | 12,000 | 25,000 | 75,000 | — |
| Chaweng Noi | 28 | 120,000 | — | 100,000 | 160,000 | — |
| Choeng Mon | 27 | 80,000 | — | 50,000 | 110,000 | 110,000 |
| Ban Tai | 26 | 65,000 | 17,000 | 51,500 | 125,000 | — |
| Nathon | 18 | 23,000 | — | 23,000 | — | — |
| Hua Thanon | 16 | 24,000 | 15,000 | — | — | — |
| Na Muang | 16 | 26,000 | 17,500 | 30,500 | — | — |
| Bang Kao | 10 | 40,000 | — | — | — | — |

A dash means the cell has fewer than 5 listings, so no figure is shown.

The same table, in English, Russian, German and French, with links to the listings: [homy.asia/en/prices](https://homy.asia/en/prices/?utm_source=github&utm_medium=referral&utm_campaign=rent-index).

## What is counted

- **Asking prices**, not agreed rents: what landlords and agents ask in the listings that Homy Asia collects from public Facebook groups and Facebook Marketplace.
- **Long-term rentals only**: a listing counts only if it states a price per month. Listings priced only per day or per week are left out.
- **One home, one listing**: a home posted several times counts once, because duplicate posts are merged.
- **Bedrooms**: "1" means a studio or one bedroom. Rooms and homes without a stated number of bedrooms count in the "all" column only.
- **Median and range**: the median is the middle asking price of a cell; the range is the middle half of the asking prices (25th to 75th percentile).
- **Small cells hidden**: a cell with fewer than 5 listings has no figures.
- **Aggregates only**: the files hold no listing text, photo, link, contact or author.

Each monthly file is a snapshot of the live table on [homy.asia](https://homy.asia/en/prices/?utm_source=github&utm_medium=referral&utm_campaign=rent-index) on the date in its `computed_on` column; the numbers are the ones the page showed that day.

## Files

`data/YYYY-MM.csv`, UTF-8, comma separated, one row per area and bedrooms column:

| Column | Meaning |
|---|---|
| `month` | Month of the figures, `YYYY-MM` |
| `computed_on` | Date the figures were computed (Bangkok time) |
| `area_slug` | `island` for the whole island, otherwise the district |
| `area_name_en` | Area name in English |
| `bedrooms` | `all`, `1` (studio or 1 bedroom), `2`, `3`, `4+` |
| `listings` | Listings with a monthly price in the cell (empty if fewer than 5) |
| `median_thb` | Median asking rent per month, Thai baht |
| `p25_thb`, `p75_thb` | 25th and 75th percentile, Thai baht |
| `source_url` | The page the figures come from |
| `licence`, `credit` | Licence and the credit line to use |

A new file is added each month.

## Licence and how to cite

The data is published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/): you may copy, republish and adapt it, including commercially, as long as you credit Homy Asia and link to the source.

Suggested citation:

> Source: Homy Asia, Koh Samui rental prices, December 2026, https://homy.asia/en/prices/

## Searching current listings

People can search the listings in the [Homy app](https://homy.asia/?utm_source=github&utm_medium=referral&utm_campaign=rent-index). For assistants and scripts there is a plain HTML search form that answers a GET request: `https://homy.asia/en/search/` with `deal` (`rent` or `buy`), `district` (the `area_slug` values above), `type` (`room`, `studio`, `apartment`, `townhouse`, `house`, `villa`, `land`), `beds` (minimum bedrooms, `1` to `5`), `price_max` (THB), `pets=1` and `pool=1`. Example: `https://homy.asia/en/search/?deal=rent&district=lamai&beds=2&price_max=50000`. It returns the number of matches and the newest listings with links. It is rate limited; please keep requests occasional.

## About Homy Asia

Homy Asia is one search across live listings of homes for rent and for sale on Koh Samui, gathered from public Facebook groups and Marketplace. Homy Asia does not own, rent out or sell property, is not an agent, takes no part in deals and does not verify listings.

Contact: support@homy.asia
