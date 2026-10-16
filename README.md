# Time-mile

**[time-mile.com](https://time-mile.com)** turns a Google Maps Timeline export into a mileage log, a tax deduction, a count of the days spent in each country, and a map of every trip. The file is read in your browser and never uploaded.

## What it does

Google's Timeline export is a deeply nested JSON file, not something a spreadsheet opens. Time-mile reads it in the browser and turns every trip and stop into a table you can filter, classify and export.

- **Mileage log**: every drive with its date, start, end and distance, exported as CSV, Excel, PDF or JSON, with the deduction worked out at the official rate of your country (IRS, CRA, HMRC, ATO, barème kilométrique, Kilometerpauschale and more).
- **Map of your trips**: every trip of a year on one map, coloured by purpose, or a single trip on its own. Download it as an image or a printable A4 page, for example to put a road trip on the wall. Trips also export as KML or GPX for Google My Maps and Google Earth.
- **Days per country**: the days spent in each country per calendar year, with every stay abroad, for a residency count, a citizenship application or Form N-400. Days without data are marked unknown, never guessed.
- **Every export format**: the phone export (`Timeline.json` from Android or iPhone) and the older Google Takeout archive (`.zip` or `.tgz`). Several files dropped together merge into one log, with a trip present in both counted once.

## Privacy

The Timeline file is parsed in the browser and never sent to a server. One optional feature sends data out: finding street addresses sends the rounded position of each stop (about 11 m) to Google's geocoding service. The map's background tiles are served from Time-mile's own storage, so no mapping company learns which places you look at.

## Pricing

Free to open a file, see every trip and the deduction total; exports are limited to a ten-row preview. A closed tax year is bought once, the year in progress comes by subscription. Details on [time-mile.com](https://time-mile.com/#pricing).

## Guides

- Getting the data out: [Export Timeline to Excel](https://time-mile.com/guides/export-timeline-to-excel/) · [Convert Timeline to a mileage log](https://time-mile.com/guides/convert-timeline-to-mileage-log/) · [Timeline disappeared or empty](https://time-mile.com/guides/timeline-missing-data/)
- Other uses: [See your Timeline on a map](https://time-mile.com/guides/google-timeline-map/) · [Travel history, day by day](https://time-mile.com/guides/travel-history-google-maps/)
- Mileage rates: [IRS](https://time-mile.com/guides/irs-mileage-rate/) (US) · [HMRC](https://time-mile.com/guides/hmrc-mileage-allowance/) (UK) · [CRA](https://time-mile.com/guides/cra-mileage-rate/) (CA) · [ATO](https://time-mile.com/guides/ato-mileage-rate/) (AU) · [Barème kilométrique](https://time-mile.com/guides/bareme-kilometrique/) (FR) · [Kilometerpauschale](https://time-mile.com/guides/kilometerpauschale/) (DE) · [Kilometervergoeding](https://time-mile.com/guides/kilometervergoeding/) (NL/BE) · [Rimborso chilometrico](https://time-mile.com/guides/rimborso-chilometrico/) (IT) · [Kilometraje](https://time-mile.com/guides/kilometraje/) (ES)
- [All guides](https://time-mile.com/guides/)

## Source

This repository holds the project description only; the application source is private. The site is available in English, French, Spanish, German, Italian and Portuguese.
