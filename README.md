# Time-mile

**[time-mile.com](https://time-mile.com/?utm_source=time-mile-about)** turns a Google Maps Timeline export into a mileage log, a tax deduction, a count of the days spent in each country, and a map of every trip. The file is read in your browser and never uploaded.

## What it does

Google's Timeline export is a deeply nested JSON file, not something a spreadsheet opens. Time-mile reads it in the browser and turns every trip and stop into a table you can filter, classify and export.

- **Mileage log**: every drive with its date, start, end and distance, exported as CSV, Excel, PDF or JSON, with the deduction worked out at the official rate of your country (IRS, CRA, HMRC, ATO, barème kilométrique, Kilometerpauschale and more).
- **Map of your trips**: every trip of a year on one map, coloured by purpose, or a single trip on its own. Download it as an image or a printable A4 page, for example to put a road trip on the wall. Trips also export as KML or GPX for Google My Maps and Google Earth.
- **Days per country**: the days spent in each country per calendar year, with every stay abroad, for a residency count, a citizenship application or Form N-400. Days without data are marked unknown, never guessed.
- **Every export format**: the phone export (`Timeline.json` from Android or iPhone) and the older Google Takeout archive (`.zip` or `.tgz`). Several files dropped together merge into one log, with a trip present in both counted once.

## Privacy

The Timeline file is parsed in the browser and never sent to a server. One optional feature sends data out: finding street addresses sends the rounded position of each stop (about 11 m) to Google's geocoding service. The map's background tiles are served from Time-mile's own storage, so no mapping company learns which places you look at.

## Pricing

- **Free**: open a file, see every trip and the deduction, rounded. Exports stop at a ten-row preview.
- **One tax year**: $39 once, a closed year unlocked for good.
- **All past years**: $89 once, every closed year.
- **The year in progress**: $8.99 a month or $69 a year, with a weekly logbook in the US, Canada, Australia and New Zealand.

Billed in your local currency where available. Details on [time-mile.com](https://time-mile.com/?utm_source=time-mile-about#pricing).

## By country

- **United States**: the IRS rate in force on each trip's date (72.5 cents a mile until 30 June 2026, 76 cents from 1 July), and the miles for Schedule C lines 44a to 44c.
- **United Kingdom**: the HMRC approved mileage rate, 45p a mile for the first 10,000 business miles until 5 April 2026, 55p from 6 April 2026, 25p beyond. Each journey keeps its date, start and end point, and the reason you give each place, the records HMRC asks for.
- **Canada**: the business kilometres and their value at the CRA allowance rate (73 cents per km for the first 5,000 km in 2026, 67 cents after), as evidence of your distances. A CRA logbook has to be kept while the year runs: subscribers get one built week by week from the Timeline.
- **Australia**: business kilometres at the ATO cents per km rate, up to the 5,000 km the method allows, and a logbook kept week by week for the logbook method.
- **France, Belgium, Germany, Austria, Switzerland, the Netherlands, Spain, Italy, Portugal, Ireland and New Zealand**: each on its own official scale, thresholds included.

## Android

The same app runs on Android: [Time-mile on Google Play](https://play.google.com/store/apps/details?id=com.growingpeas.timemile&referrer=utm_source%3Dtime-mile-about). Save the Timeline export to Time-mile when Android asks where to put it, and the year opens on the phone. Purchases go through Google Play.

## Guides

- Getting the data out: [Export Timeline to Excel](https://time-mile.com/guides/export-timeline-to-excel/?utm_source=time-mile-about) · [Convert Timeline to a mileage log](https://time-mile.com/guides/convert-timeline-to-mileage-log/?utm_source=time-mile-about) · [Timeline disappeared or empty](https://time-mile.com/guides/timeline-missing-data/?utm_source=time-mile-about)
- Other uses: [See your Timeline on a map](https://time-mile.com/guides/google-timeline-map/?utm_source=time-mile-about) · [Travel history, day by day](https://time-mile.com/guides/travel-history-google-maps/?utm_source=time-mile-about)
- Mileage rates: [IRS](https://time-mile.com/guides/irs-mileage-rate/?utm_source=time-mile-about) (US) · [HMRC](https://time-mile.com/guides/hmrc-mileage-allowance/?utm_source=time-mile-about) (UK) · [CRA](https://time-mile.com/guides/cra-mileage-rate/?utm_source=time-mile-about) (CA) · [ATO](https://time-mile.com/guides/ato-mileage-rate/?utm_source=time-mile-about) (AU) · [Barème kilométrique](https://time-mile.com/guides/bareme-kilometrique/?utm_source=time-mile-about) (FR) · [Kilometerpauschale](https://time-mile.com/guides/kilometerpauschale/?utm_source=time-mile-about) (DE) · [Kilometervergoeding](https://time-mile.com/guides/kilometervergoeding/?utm_source=time-mile-about) (NL/BE) · [Rimborso chilometrico](https://time-mile.com/guides/rimborso-chilometrico/?utm_source=time-mile-about) (IT) · [Kilometraje](https://time-mile.com/guides/kilometraje/?utm_source=time-mile-about) (ES)
- [All guides](https://time-mile.com/guides/?utm_source=time-mile-about)

## Source

This repository holds the project description only; the application source is private. The site is available in English, French, Spanish, German, Italian and Portuguese.

Time-mile is not affiliated with Google, nor with any tax authority. Google Maps and Timeline are trademarks of Google LLC.
