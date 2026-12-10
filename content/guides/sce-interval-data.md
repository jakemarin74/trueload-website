---
title: How to Download Interval Data From Southern California Edison
seoTitle: SCE Interval Data Download (15-Minute)
description: How to download 12 months of 15-minute smart-meter data from an SCE account with Green Button, for an NEC 220.87 load calculation. Steps, format, what to check.
category: utility-data
updated: 2026-12-10
order: 4
---

**Short answer:** the account holder downloads it from SCE My Account with **Green Button Download Data**, in 15-minute intervals as a CSV. SCE keeps up to 36 months of history, so a full year is normally there.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Sign in to **SCE My Account** at sce.com.
2. Open the **Usage** tab at the top of the page.
3. Find the address being evaluated and click **View Usage Details** beside it. Each address on the account has its own button.
4. Below the usage chart, click **Green Button Download Data**.
5. Choose **CSV** and the **last 12 months**, in **15-minute** intervals if offered.
6. Download and save the file.

## One address at a time

An SCE account can hold several service addresses, and each has its own usage details. Download only the file for the address the calculation is for. A file that mixes in another meter is not the load on this service.

## Before you use the file

- **Check it covers twelve months** and the home was occupied throughout.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).

## With TrueLoad

When you request data from an SCE customer, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report.

---

Menu names are as of the date above and change from time to time. If a step differs, sign in at [sce.com/my-account](https://www.sce.com/my-account) and look for Green Button under Usage.
