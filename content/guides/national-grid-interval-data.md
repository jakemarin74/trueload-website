---
title: How to Download Interval Data From National Grid
seoTitle: National Grid Interval Data Download
description: How to download smart-meter interval data from National Grid in Massachusetts or upstate New York for an NEC 220.87 calculation, and what the rollout means.
category: utility-data
updated: 2026-12-10
order: 8
---

**Short answer:** the account holder downloads it from **National Grid My Account**, under **Track Usage**, as a spreadsheet (.csv) or Green Button (.xml) file. The catch is the smart-meter rollout: many National Grid homes do not have a year of interval data yet.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Sign in to **National Grid My Account**.
2. Click the **Track Usage** tab.
3. Open the **Electric** usage link. (In upstate New York, look for **Download My Data**; one guide calls the page *Manage Data* or *Green Button Connect*.)
4. Choose the download option and pick **Spreadsheet (.csv)** or **Green Button (.xml)**.
5. Select a date range covering at least the **last 12 months** and download.
6. Save the file.

## Is there a year of data yet?

**Massachusetts:** National Grid's smart-meter rollout began in February 2025 and runs town by town to the end of 2027. About a third of 1.4 million meters were installed by April 2026. Interval data appears under Track Usage 24 to 48 hours after the new meter goes in, so a home has a full year only twelve months after its town converted.

**Upstate New York:** about 900,000 of 1.7 million electric meters had been converted by late 2025, with western New York finishing by the end of 2027. A recently metered home may have less than 12 months, and an unconverted one none.

If there is not a full year, the [traditional calculation](/resources/guides/nec-220-83-vs-220-87/) is the route for now.

## Before you use the file

- **Check it covers twelve months** and the home was occupied throughout.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).

## With TrueLoad

When you request data from a National Grid customer, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report. If the data is short, run the traditional calculation from the same project.

---

Menu names and rollout figures are as of the date above. National Grid's own instructions are in its [usage statement guide](https://www.nationalgridus.com/media/pdfs/billing-payments/howtoretrieveutilityusagestatement.pdf).
