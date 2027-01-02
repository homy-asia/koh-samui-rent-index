# Koh Samui rent index

Median monthly asking rents on Koh Samui, Thailand, by district and number of bedrooms. One CSV file per month, published by [Homy Asia](https://homy.asia/en/prices/?utm_source=github&utm_medium=referral&utm_campaign=rent-index).

**Latest: December 2026**, computed on 31 December 2026 from 1,009 rental listings with a monthly price.

## Whole island, December 2026

| Size | Median, THB/month | Listings | Middle half, THB |
|---|---:|---:|---|
| All | 48,000 | 1,009 | 25,000–100,000 |
| Studio or 1 bedroom | 20,000 | 203 | 15,000–30,000 |
| 2 bedrooms | 39,400 | 276 | 26,000–65,000 |
| 3 bedrooms | 95,000 | 307 | 70,000–120,000 |
| 4+ bedrooms | 135,000 | 101 | 100,000–220,000 |

"Middle half" is the range from the 25th to the 75th percentile of asking prices.

## By district, December 2026 (median, THB per month)

| District | Listings | All | Studio or 1 bed | 2 bed | 3 bed | 4+ bed |
|---|---:|---:|---:|---:|---:|---:|
| Maenam | 159 | 40,000 | 18,000 | 39,000 | 80,000 | — |
| Chaweng | 137 | 46,000 | 20,000 | 50,000 | 90,000 | 137,500 |
| Lamai | 136 | 70,000 | 23,500 | 45,000 | 97,500 | 130,000 |
| Bophut | 104 | 60,000 | 25,000 | 45,000 | 120,000 | 150,000 |
| Bangrak | 82 | 60,000 | 26,000 | 45,625 | 100,000 | — |
| Plai Laem | 55 | 70,000 | 18,000 | 49,500 | 111,000 | 140,000 |
| Bang Por | 48 | 90,000 | 42,500 | 33,000 | 120,000 | 215,000 |
| Lipa Noi | 43 | 21,000 | 10,000 | 25,000 | 75,000 | — |
| Taling Ngam | 38 | 33,500 | — | 35,000 | 43,000 | — |
| Choeng Mon | 28 | 82,500 | — | 50,000 | 110,000 | 110,000 |
| Chaweng Noi | 26 | 120,000 | — | 100,000 | 162,500 | — |
| Ban Tai | 25 | 65,000 | 16,000 | 51,500 | 125,000 | — |
| Nathon | 19 | 23,000 | — | 23,000 | — | — |
| Na Muang | 18 | 26,000 | 18,000 | 30,500 | — | — |
| Hua Thanon | 14 | 27,500 | 15,000 | — | — | — |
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
