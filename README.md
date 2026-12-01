---
license: cc-by-4.0
pretty_name: Hijri Calendar (Umm al-Qura) to Gregorian 1300-1600 AH (1882-2174 AD)
language:
  - en
  - ar
tags:
  - hijri-calendar
  - islamic-calendar
  - umm-al-qura
  - ramadan
  - date-conversion
  - calendar
size_categories:
  - 100K<n<1M
configs:
  - config_name: daily
    data_files: hijri-calendar-daily.csv
  - config_name: months
    data_files: hijri-calendar-months.csv
  - config_name: years
    data_files: hijri-calendar-years.csv
---

# Hijri Calendar (Umm al-Qura) to Gregorian, 1300-1600 AH

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24711989.svg)](https://doi.org/10.5281/zenodo.24711989)

Every day from 1 Muharram 1300 AH (12 November 1882) to the last day of Dhu al-Hijjah 1600 AH (25 November 2174) in the Umm al-Qura Hijri calendar, with its Gregorian date. Also included: the length and Gregorian dates of every Hijri month, and for every Hijri year the Gregorian dates of the Islamic New Year, the first day of Ramadan, Eid al-Fitr and Eid al-Adha. Month names are given in English and Arabic.

The data comes from the same code as the free [Date Converter on ToolWix](https://toolwix.com/date-converter/), which converts dates between the Gregorian, Hijri, Hebrew, Persian, Indian national and Nepali calendars.

## Key figures

| Hijri year | Islamic New Year | Ramadan starts | Eid al-Fitr | Eid al-Adha |
|---|---|---|---|---|
| 1447 | 26 June 2025 | 18 February 2026 | 20 March 2026 | 27 May 2026 |
| 1448 | 16 June 2026 | 8 February 2027 | 9 March 2027 | 16 May 2027 |
| 1449 | 6 June 2027 | 28 January 2028 | 26 February 2028 | 5 May 2028 |
| 1450 | 25 May 2028 | 16 January 2029 | 14 February 2029 | 24 April 2029 |
| 1451 | 14 May 2029 | 5 January 2030 | 4 February 2030 | 13 April 2030 |

A Hijri month has 29 or 30 days: of the 3,612 months in the file, 1,695 have 29 days and 1,917 have 30. A Hijri year has 354 or 355 days (190 and 111 years), about 11 days shorter than a Gregorian year, so Ramadan moves about 11 days earlier every year.

## Accuracy: read before use

- **Umm al-Qura** is the calendar Saudi Arabia uses for civil purposes. It is computed in advance from astronomical rules. The dates here come from the Umm al-Qura table in ICU (the date library built into browsers and Node.js), version 78.2.
- **Religious dates are set by moon sighting.** The start of Ramadan, Eid al-Fitr and Eid al-Adha is announced after the new moon is sighted, in most countries including Saudi Arabia. The real day can be one day earlier or later than the date in this file, and can differ between countries.
- The rules behind the Umm al-Qura calendar have changed over time. For older years the table may not match the calendar that was printed at the time.
- **Checked on 1 December 2026** against the official Umm al-Qura converter of King Abdulaziz City for Science and Technology ([ummulqura.org.sa](https://www.ummulqura.org.sa/converter)): for 1446, 1447 and 1448 AH, the Gregorian dates of 1 Muharram, 1 Ramadan, 1 Shawwal and 10 Dhu al-Hijjah all matched. These three years have `verified = true`; all other years are `false`.
- An Islamic day starts at sunset. This file counts days from midnight to midnight, like the Gregorian day.

## Files

| File | Rows | Contents |
|---|---|---|
| `hijri-calendar-daily.csv` | 106,665 | One row per day: Gregorian date, weekday, Hijri date |
| `hijri-calendar-months.csv` | 3,612 | One row per Hijri month: length, first and last Gregorian date |
| `hijri-calendar-years.csv` | 301 | One row per Hijri year: length, Gregorian dates of 1 Muharram, 1 Ramadan, 1 Shawwal (Eid al-Fitr) and 10 Dhu al-Hijjah (Eid al-Adha) |
| `hijri-calendar.json` | | The months and years in one nested file (no daily rows), with the ICU version |

### Columns

- `gregorian_date`: `YYYY-MM-DD`. `weekday`: English weekday.
- `hijri_date`: `YYYY-MM-DD` in Hijri numbers (for example `1447-09-01` is 1 Ramadan 1447).
- `hijri_year`, `hijri_month` (1 = Muharram ... 12 = Dhu al-Hijjah), `hijri_month_name`, `hijri_day`.
- `month_name_arabic`: the month name in Arabic script.
- `days`: length of the month or year. `gregorian_start`, `gregorian_end`: first and last Gregorian date.
- `new_year_gregorian`, `ramadan_start`, `eid_al_fitr`, `eid_al_adha`: Gregorian dates of 1 Muharram, 1 Ramadan, 1 Shawwal and 10 Dhu al-Hijjah in that Hijri year.
- `verified`: `true` for years whose four key dates (1 Muharram, 1 Ramadan, 1 Shawwal, 10 Dhu al-Hijjah) matched the official Umm al-Qura converter (1446 to 1448 AH). The other days of those years were not compared one by one.

## Method

The script converts every day from 12 November 1882 with the Date Converter's `toCalendar` function, at 12:00 UTC so no time zone can shift the day. It checks that every month starts on day 1 and runs without gaps, that every year has 12 months, and that the tool's reverse conversion gives each year's 1 Muharram back. It stops with an error if any check fails.

## License and attribution

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt the data, including commercially, if you give credit. Please credit it as:

> Source: ToolWix, [Date Converter](https://toolwix.com/date-converter/)

## Citation

Archived on Zenodo with a permanent DOI that always points to the latest version: [10.5281/zenodo.24711989](https://doi.org/10.5281/zenodo.24711989). Each release also has its own version DOI, listed on the Zenodo page.

> ToolWix (2026). *Hijri Calendar (Umm al-Qura) to Gregorian 1300-1600 AH (1882-2174 AD)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24711989

## Updates

The files are generated by a script that runs the tool's own code (the ToolWix code base is not public), so they always match the tool on toolwix.com.

Corrections are welcome through the [ToolWix contact page](https://toolwix.com/contact/).
