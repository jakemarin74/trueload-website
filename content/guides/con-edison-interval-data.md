---
title: How to Download Interval Data From Con Edison
seoTitle: Con Edison Interval Data Download
description: How to download a year of smart-meter interval data from Con Edison with Green Button, for an NEC 220.87 load calculation. Steps, format, what to check.
category: utility-data
updated: 2026-12-10
order: 10
---

**Short answer:** the account holder downloads it from Con Edison My Account with **Green Button Download My Data**, as a CSV or XML file. Con Edison's download covers up to one year, which is exactly what the calculation needs, so take the full year.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Sign in to **My Account** at coned.com.
2. Open the **energy usage** section of the account.
3. Choose **Green Button Download My Data**.
4. Select a date range of **up to one year**, ending as recently as possible, and **CSV** or **XML**.
5. Download and save the file.

## Before you use the file

- **Check it covers twelve months.** With a one-year limit there is no slack: a range that starts a few days short leaves a gap. If the first export comes up short, export again with the full year.
- **Check the home was occupied throughout**, and that no large load was added or removed during the year.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).

## With TrueLoad

When you request data from a Con Edison customer, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report.

---

Menu names are as of the date above and change from time to time. Con Edison describes Green Button on its [Green Button page](https://www.coned.com/en/save-money/make-better-energychoices-with-green-button).
