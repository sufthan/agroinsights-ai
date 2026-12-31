# Project Blueprint

**Project:** AgroInsight AI
**Version:** 1.0
**Status:** Initial planning
**Date:** 2026-12-30

## 1. Vision

Develop an AI-powered agricultural business intelligence solution that
helps agricultural enterprises understand operational performance,
production costs, sales, profitability and future production prospects.

## 2. Fictional business case

GreenFields Agricultural Enterprises Ltd. is a fictional agricultural
enterprise operating in Kaduna State, Nigeria.

The initial scenario assumes:

- Three commercial farms.
- Four principal crops: maize, rice, soybean and sorghum.
- Three historical reporting years: 2023, 2024 and 2025.
- Reporting currency: Nigerian Naira (NGN / ₦).

## 3. Business problems

The project will address these hypothetical business challenges:

- Operational and financial information is maintained in separate records.
- Management cannot easily compare farm and crop performance.
- Production costs and profitability are difficult to analyse.
- Production planning lacks a consistent historical analytical basis.
- Inventory and sales information are not consolidated.
- Management reporting takes time and may be inconsistent.

## 4. Proposed solution

A centralised analytical solution that combines structured data,
database management, Python analysis, Power BI reporting and an AI
assistant grounded in verified analytical results.

## 5. Expected deliverables

- Business and technical documentation.
- Synthetic agricultural business datasets.
- Data dictionary and database design.
- SQL database schema and analytical queries.
- Python data preparation and analytical components.
- Production forecasting and evaluation.
- Power BI management dashboard.
- AI analytical assistant.
- Testing and evaluation evidence.
- GitHub portfolio repository and project demonstration.

## 6. Development principles

- Build incrementally.
- Validate data before analysis.
- Make calculations transparent and reproducible.
- Keep AI-generated insights grounded in verified results.
- Document assumptions and limitations.
- Prefer free and locally available development tools.

## 7. Initial scope exclusions

Live weather integration, satellite imagery, advanced GIS, IoT,
mobile applications and autonomous business decisions are excluded
from the initial version.
## 8. Proposed farm and crop allocation

The initial fictional business scenario uses the following crop
allocation:

| Farm | Principal crops |
|---|---|
| Farm 1 | Maize and Soybean |
| Farm 2 | Rice and Maize |
| Farm 3 | Sorghum, Soybean and Maize |

This arrangement is a planning assumption for the synthetic dataset.

Maize is cultivated across all three farms, providing an opportunity
for comparative analysis of the same crop under different farm
conditions.

The allocation is not intended to be permanently fixed. Crop
combinations may change between agricultural seasons, and the database
must accommodate such changes.

## 9. Initial farm profiles and operating assumptions

The fictional enterprise will initially operate three active farms in
Kaduna State, Nigeria. The following locations and land areas are
illustrative assumptions for the synthetic business scenario.

| Farm ID | Farm name | Illustrative location | Total land area |
|---|---|---|---:|
| FRM-001 | GreenFields Chikun Farm | Chikun LGA, Kaduna State | 240 hectares |
| FRM-002 | GreenFields Igabi Farm | Igabi LGA, Kaduna State | 180 hectares |
| FRM-003 | GreenFields Zaria Farm | Zaria LGA, Kaduna State | 210 hectares |

The combined illustrative landholding is 630 hectares.

All three farms are initially considered active.

The total land area of a farm must be distinguished from the area
cultivated during an agricultural season. Cultivated area will be
recorded separately for each crop and season.

Farm identifiers will remain stable even if crop combinations or
cultivated areas change between seasons.

Farm managers will be represented by unique manager identifiers
rather than invented personal names.

These farm profiles are planning assumptions for the synthetic
dataset and do not represent verified real agricultural operations.

## 10. Agricultural season and reporting-period framework

AgroInsight AI will distinguish agricultural seasons from calendar
years.

For the initial synthetic business scenario, an agricultural reporting
season will run from 1 March to the last day of February in the
following year. This is an illustrative reporting convention for
GreenFields Agricultural Enterprises Ltd., not a universal farming
calendar.

| Season ID | Season label | Start date | End date |
|---|---|---|---|
| AGS-2022-23 | 2022/23 | 2022-03-01 | 2023-02-28 |
| AGS-2023-24 | 2023/24 | 2023-03-01 | 2024-02-29 |
| AGS-2024-25 | 2024/25 | 2024-03-01 | 2025-02-28 |
| AGS-2025-26 | 2025/26 | 2025-03-01 | 2026-02-28 |

The initial historical dataset will cover calendar dates from
1 January 2023 to 31 December 2025.

Consequently, the 2022/23 and 2025/26 seasons will be only partially
represented within the initial dataset. These partial seasons must
be identified clearly in reports and must not be treated as complete
seasons.

Planting and harvesting dates will be stored as actual calendar dates.
A production cycle may cross a calendar-year boundary while remaining
associated with one agricultural season.

The system will support both calendar-year and agricultural-season
reporting. Actual planting and harvest dates must not be artificially
altered to fit reporting periods.
