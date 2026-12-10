---
title: How to Download Interval Data From Xcel Energy
seoTitle: Xcel Energy Interval Data Download
description: How to download 12 months of 15-minute smart-meter data from Xcel Energy for an NEC 220.87 load calculation. Steps, format, and smart-meter rollout limits.
category: utility-data
updated: 2026-12-10
order: 7
---

**Short answer:** the account holder downloads it from Xcel's **My Usage** page (on some screens, *My Energy Portal*), set to **15-minute** intervals and the **last 12 months**, as a CSV or Green Button XML file. In Colorado Xcel shows up to 24 months.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Sign in to **My Account** at my.xcelenergy.com.
2. Choose **My Usage** (on some screens, **My Energy Portal**).
3. Set the interval to **15-minute** (or hourly if 15-minute is not offered) and the time frame to **Last 12 Months**.
4. Scroll down and switch to **Table View**.
5. Click the blue **Download Table** button below the rows. Some screens offer **Green Button Download My Data** instead; either works.
6. Choose **CSV** or **XML (Green Button)** and save the file.

## Check that a year exists

Xcel replaced older meters with smart meters on different schedules in different states: Colorado through the end of 2025, Minnesota planned to finish by the end of 2025, Wisconsin and Michigan through 2025 or later, and Texas and New Mexico possibly not finished. A recently converted home may have less than 12 months of 15-minute data. An older meter shows only daily or monthly reads, which cannot be used for measured demand.

If there is not a full year, the [traditional calculation](/resources/guides/nec-220-83-vs-220-87/) is the route for now.

## Before you use the file

- **Check it covers twelve months** and the home was occupied throughout.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).

## With TrueLoad

When you request data from an Xcel customer, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report. If the data is short, run the traditional calculation from the same project.

---

Menu names are as of the date above and change from time to time. Xcel publishes an [energy consumption guide](https://www.xcelenergy.com/staticfiles/xe/Marketing/Managed%20Documents/all-states-my-account-energy-consumption-guide.pdf) covering My Account.
