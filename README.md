# market-holidays

Full-day trading closures for the **TSX** and **NYSE**, read once a year by the ETF Dip Alert app.

- `holidays.json`: `coversThrough` plus a list per exchange of `{ "date": "YYYY-MM-DD", "name": "..." }`.
- Full-day closures only. Early-close days (day after US Thanksgiving, Christmas Eve) are not listed.
- Sources: [NYSE holidays & trading hours](https://www.nyse.com/markets/hours-calendars) and TMX's
  published holiday schedule ([Montréal Exchange page](https://www.m-x.ca/en/trading/data/trading-hours-and-holidays)).

## Adding a year

Add the new year's dates to both lists and move `coversThrough` to Dec 31 of that year. The app rejects the
whole file if any date is on a weekend or after `coversThrough`, or if a year has fewer than 8 closures for an
exchange, so a mistake is ignored instead of breaking alerts.
