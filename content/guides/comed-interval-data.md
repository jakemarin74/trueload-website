---
title: How to Download Interval Data From ComEd
seoTitle: ComEd Interval Data Download (Green Button)
description: How to download 12 months of 15-minute smart-meter data from ComEd with Green Button, for an NEC 220.87 load calculation. Steps, format, what to check.
category: utility-data
updated: 2026-12-10
order: 5
---

**Short answer:** the account holder downloads it from ComEd My Account with **Green Button Download My Data**, choosing 15-minute intervals. ComEd keeps up to 24 months, so a full year is normally there.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Sign in to **ComEd My Account** at secure.comed.com.
2. Open **My Usage**.
3. Choose **Green Button Download My Data**.
4. Select the account, a date range of at least the **last 12 months**, and **15-minute** intervals.
5. Choose **Green Button XML** or **CSV**.
6. Download and save the file.

## Why 15-minute matters

ComEd offers a choice of interval. Take the 15-minute one. Hourly data averages out short peaks, so a 15-minute stretch at 10 kW can show up as an hour at 8 kW. The code's definition of maximum demand is a 15-minute average, and a reviewer who sees hourly data may ask for a margin or for 15-minute data instead.

## Before you use the file

- **Check it covers twelve months** and the home was occupied throughout.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).

## With TrueLoad

When you request data from a ComEd customer, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report.

---

Menu names are as of the date above and change from time to time. ComEd's own instructions are on its [Green Button page](https://www.comed.com/SmartEnergy/InnovationTechnology/Pages/GreenButtonDownload.aspx).
