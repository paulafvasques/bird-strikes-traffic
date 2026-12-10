# Reported Bird Strikes and Aircraft Traffic at U.S. Airports

**Do the busiest airports have the highest bird strike rates? (FAA, 2019–2021)**

BA777 – Business Analytics Toolbox · Boston University Questrom School of Business · MS in Business Analytics · Team A08 · Final Project

---

## Overview

Bird strikes are one of the most common safety hazards in aviation. Airports manage wildlife on and around their airfields with limited budgets, so they need to know **where and when risk is actually highest**.

Raw strike counts point to the wrong places. Large hubs report more strikes simply because they handle more flights. This project joins FAA wildlife strike reports with FAA daily airport traffic data and measures **reported bird strikes per 10,000 aircraft operations**, which lets us compare airports fairly regardless of size. The 2019–2021 window includes the COVID-19 drop in air traffic, which lets us test whether strikes simply follow traffic.

**Audience:** airport wildlife programs, airlines and the FAA, and anyone deciding where to spend limited prevention resources.

## Key Findings

- **Counts mostly reflect traffic.** The top 10 airports by strike count account for 22.8% of bird strikes but only 8.9% of operations. Only three airports, **Memphis (MEM), Cincinnati/Northern Kentucky (CVG) and Louisville (SDF)**, rank in the top 10 for both count and rate.
- **Big hubs fall sharply once traffic is considered.** Atlanta drops from #5 by count to #111 by rate, and O'Hare drops to #80.
- **The highest rate is at a smaller airport.** Dayton reports 13.2 strikes per 10,000 operations, about 5.5 times the average.
- **Season matters.** Strikes peak from **July to September**. August is the highest month at 4.02 strikes per 10,000 operations.
- **The rate held steady through COVID.** The annual rate stayed between **2.17 and 2.44** per 10,000 operations even as traffic fell in 2020.
- **Damage is rare but under-reported.** 3.8% of bird strikes were flagged as damaging, but 50.7% had no damage level recorded. Only 9 reports involved injuries or deaths, mostly small aircraft on approach striking large birds such as eagles and vultures.

### Recommendations

1. Prioritize wildlife programs at airports with **both** high strike counts and high strike rates.
2. Increase monitoring and deterrent resources from **July to September**.
3. Keep wildlife budgets steady even when operations drop, because the risk per flight does not fall with traffic.
4. Improve damage reporting so the true cost and severity of strikes can be measured.

## Exploration Questions

1. What share of incidents are actually birds, as opposed to other animals?
2. Which state should get the biggest focus for wildlife strike prevention resources?
3. When during the year should airports schedule extra wildlife patrols and deterrents?
4. Do the peak strike months reflect a real rise in risk per flight, or just more traffic?
5. Are the airports with the most reported bird strikes the riskiest, or mainly the busiest?
6. Has the strike rate per 10,000 operations changed from 2019 to 2021, and are mitigation programs keeping up?
7. Was the aircraft damaged or not?
8. What percentage of incidents falls into each damage level?
9. How many strikes resulted in people being injured or killed?
10. Which airports should wildlife programs prioritize for prevention funding once risk per flight is considered?
11. How severe are bird strikes at commercial airports compared with small / general aviation airports?
12. Which bird species and bird sizes pose the biggest risk to airline safety?

## Repository Contents

```
.
├── notebook/
│   └── A08-Bird-Strikes.ipynb                      # Final report: cleaning, SQL analysis, answers, conclusion
├── presentation/
│   └── Bird Strikes and Aircraft Traffic.pptx      # Final presentation deck
├── dashboards/
│   ├── BA777 A08 Bird Strikes Dashboard 1.twbx     # Where, How Severe, and Which Birds
│   └── BA777 A08 Bird Strikes Dashboard 2.twbx     # Bird Strike Risk Overview
└── data/
    ├── raw/
    │   ├── FAA Wildlife Strike Database__Sheet1.zip     # FAA wildlife strike reports (zipped CSV)
    │   └── FAA ATADS Airport Operations__table_1.csv    # FAA daily airport operations
    └── processed/
        ├── wildlife_us_2019_2021_classified.csv    # Cleaned master table (U.S., 2019–2021)
        └── q12_species_by_airport_group.csv        # Species and bird size by airport group (Q12)
```

> **Note on the raw strike file:** the original wildlife strike CSV is about 278 MB, which is over GitHub's 100 MB file limit, so it is stored as a zip (about 48 MB). Unzip it before use.

## Data

Both datasets are published by the **Federal Aviation Administration**, a U.S. government agency, and are in the public domain.

| | Wildlife Strikes | Airport Operations |
|---|---|---|
| **Source** | [FAA National Wildlife Strike Database](https://www.faa.gov/airports/airport_safety/wildlife) ([field dictionary](https://wildlife.faa.gov/assets/fieldlist.pdf)) | [FAA Air Traffic Activity System (ATADS)](https://www.aspm.faa.gov/opsnet/sys/airport.asp) |
| **Grain** | One row per reported wildlife strike | One row per airport per day |
| **Size** | 360,293 rows × 102 columns | 619,920 rows × 21 columns |
| **Date range** | 1990 – 2026 | Jan 1, 2019 – Apr 10, 2022 |
| **Coverage** | All reporting airports | 524 FAA-towered facilities |

An *operation* is a single take-off or landing. Total operations per airport-day is the denominator for every strike rate.

## Methodology

All cleaning and analysis is done in **SQL on Google BigQuery**, run from a Google Colab notebook with `%%bigquery` magics.

1. **Load:** the two FAA CSVs are uploaded to BigQuery and their row counts are checked against the source files.
2. **Filter:** both tables are limited to 2019–2021, and strikes are limited to U.S. states and territories (38,025 reports, 35,866 of them bird strikes).
3. **Standardize:** dates stored as text are converted, ATADS operation counts are cast to integers, and 4-letter ICAO codes (`KDEN`) are mapped to 3-letter FAA codes (`DEN`). 36,210 reports (95.2%) match FAA traffic data. 136 unmappable reports are flagged rather than guessed.
4. **Validate:** repeated `INDEX_NR` values and non-numeric fields are checked without dropping rows. `NUM_STRUCK` ranges such as "2–10" are kept as recorded.
5. **Classify:** each report is labeled bird or non-bird by species code, each airport is labeled **Commercial** (at least 1 air carrier operation per day on average) or **Small / GA**, and the damage codes are spelled out as severity labels.
6. **Analyze:** strikes per 10,000 operations by airport, month, year, airport type, damage level and species.

## Dashboards and Front End

The Tableau dashboards are built from the `airport_map` and `airport_type_severity` tables created in the notebook.

- **Dashboard 1: Where, How Severe, and Which Birds:** [Tableau link](https://us-east-1.online.tableau.com/#/site/msbafall2026/views/BA777A08BirdStrikesDashboard1/Dashboard1?:iid=2)
- **Dashboard 2: Bird Strike Risk Overview:** [Tableau link](https://us-east-1.online.tableau.com/#/site/msbafall2026/views/BA777A08BirdStrikesDashboard2/BirdStrikeRiskOverview?:iid=2)
- **Interactive stakeholder briefing:** [bird-strike-briefing3.vercel.app](https://bird-strike-briefing3.vercel.app). It covers count vs. rate rankings, seasonal patterns, the COVID test, damage and cost checks, and the embedded dashboards.

The Tableau links require access to the BU MSBA Fall 2026 Tableau site. To view the dashboards offline, open the `.twbx` files in Tableau Desktop or Tableau Reader.

## How to Reproduce

1. Unzip `data/raw/FAA Wildlife Strike Database__Sheet1.zip`.
2. Upload both raw CSVs to a BigQuery dataset named `faa`, as tables `wildlife_strikes_raw` and `atads_airport_operations`.
3. Open `notebook/A08-Bird-Strikes.ipynb` in Google Colab, set `PROJECT_ID` to your own Google Cloud project, and run the cells in order.

## Limitations

- Bird strike reporting to the FAA is **voluntary**, so some airports may look safer than they are.
- About half of bird strike reports have **no damage level recorded**, so the true damage rate is uncertain.
- 1,815 reports (4.8%) have no matching FAA traffic data. They are kept for wildlife analyses but left out of rate calculations.

## Team A08

| Name | GitHub |
|---|---|
| Daniel Igbokwe | [@danieligbokwe](https://github.com/danieligbokwe) |
| Filip Handjiski | [@filiphandjiski](https://github.com/filiphandjiski) |
| Tia Theseira | [@tiadt](https://github.com/tiadt) |
| Paula Vasques | [@paulafvasques](https://github.com/paulafvasques) |
| Aryan Bajaj | [@askaryan15](https://github.com/askaryan15) |
