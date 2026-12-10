---
title: How to Download Interval Data From Smart Meter Texas
seoTitle: Smart Meter Texas 15-Minute Data Download
description: Oncor, CenterPoint, AEP Texas and TNMP customers get 15-minute data from Smart Meter Texas. How to sign up and export 12 months for an NEC 220.87 calculation.
category: utility-data
updated: 2026-12-10
order: 6
---

**Short answer:** in the competitive Texas market, interval data does not come from the electricity retailer. It comes from **Smart Meter Texas** (smartmetertexas.com), which holds 15-minute readings for customers of **Oncor, CenterPoint Energy Houston Electric, AEP Texas Central, AEP Texas North and Texas-New Mexico Power**. Up to 13 months are available.

This is the data a [measured-demand load calculation](/resources/guides/nec-220-87/) needs: a year of short-interval readings showing what the service actually carried, not monthly bills.

## Steps

1. Go to **smartmetertexas.com** and sign in. With no account yet, choose **Sign Up (Residential)** and register with the **ESID** and **meter number** printed on the electricity bill.
2. On the **Dashboard**, set **Report Type** to **Energy Data 15 Min Interval**.
3. Choose the **Start Date** and **End Date**, up to 13 months back.
4. Click **Green Button Download My Data** for a Green Button XML file, or **Export My Report** for a CSV.
5. Save the file. Some exports arrive as an email attachment instead of downloading; if so, wait for that email.

## Retailer vs. wires company

The company on the bill is usually the retail provider. The meter belongs to the wires company (Oncor, CenterPoint, AEP Texas or TNMP), and Smart Meter Texas is where the wires companies publish the readings, so go to Smart Meter Texas for the 15-minute file.

## Before you use the file

- **Check it covers twelve months** and the home was occupied throughout. Pick dates going back a full year or more, since 13 months are the maximum.
- **Solar homes:** a net-metered file shows what the house drew from the grid after solar covered part of it, which understates the load. You need gross consumption. See the pitfalls in [how to get interval data from a utility](/resources/guides/how-to-get-interval-data-from-your-utility/).

## With TrueLoad

When you request data from a customer in one of these service areas, TrueLoad sends them a link with these steps and an upload button. The file lands in your project, TrueLoad finds the peak, applies the 125 percent factor, adds the new load and produces the report.

---

Menu names are as of the date above and change from time to time. Smart Meter Texas publishes a [residential user guide](https://www.smartmetertexas.com/commonapi/gethelpguide/help-guides/Smart_Meter_Texas_Residential_User_Guide.pdf).
