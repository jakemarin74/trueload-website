---
title: How to Download Interval Data From PG&E
seoTitle: PG&E Interval Data Download (Green Button)
description: How to download 12 months of smart-meter interval data from a PG&E account with Green Button, for an NEC 220.87 load calculation. Steps, format, what to check.
category: utility-data
updated: 2026-12-10
order: 3
---

**Short answer:** the account holder downloads it from their PG&E online account with **Green Button Download My Data**. PG&E keeps up to 24 months, so a full year is normally there. It takes about five minutes.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Sign in to the PG&E account at **myaccount.pge.com**.
2. Under **Usage and rates**, open **View Usage Details**. Older layouts call it *My Usage* or *Energy Usage Details*.
3. Click **Green Button Download my data**.
4. Choose **Export usage for a range of days** and set the range to the last 12 full months or more.
5. Pick **XML (Green Button)** or **CSV** as the format.
6. Click **Export** and save the file.

## Community choice customers

If the bill names a community choice supplier such as San Jose Clean Energy or Silicon Valley Clean Energy, the data is still with PG&E. PG&E owns the meter and holds the usage history, so the download is from the PG&E account, not the supplier's.

## Before you use the file

- **Check it covers twelve months** and the home was occupied throughout.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).
- **The right address.** If the account has more than one service address, make sure the export is for the one being evaluated.

## With TrueLoad

When you request data from a PG&E customer, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report.

---

Menu names are as of the date above and change from time to time. PG&E's own instructions are on its [understand my usage page](https://www.pge.com/en/save-energy-and-money/energy-usage-and-tips/understand-my-usage.html).
