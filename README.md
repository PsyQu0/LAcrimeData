# Data Sources and Files

## Raw Data (`data/00_raw/`)
- **Crime_Data_from_2020_to_Present.csv**: LA City crime data (unmodified original dataset)
  - Source: Los Angeles Police Department
  - Contains: Crime incidents from 2020 to present
  - File size: 255.5 MB

## Interim Data (`data/01_interim/`)
- **LA_N21_crime.csv**: 2021 NIBRS crime data (filtered and cleaned by Jesus)
- **LA_N22_crime.csv**: 2022 NIBRS crime data (filtered and cleaned by Jesus)  
- **LA_N23_crime.csv**: 2023 NIBRS crime data (filtered and cleaned by Jesus)

*Note: Raw NIBRS downloads were too large for the repository, so only the processed/cleaned versions are included.*

## Processed Data (`data/02_processed/`)
- Currently empty


# Relevant ORIs:

| ORI Code | Agency Name |
|----------|-------------|
| CA0194200 | Los Angeles Police Department |
| CA0190B00 | LOS ANGELES UNIFIED SCHOOL DISTRICT PD |
| CA0190J00 | LOS ANGELES WORLD AIRPORT PD |
| CA0198300 | CSU Los Angeles Police Department |
| CA0198800 | LOS ANGELES HARBOR PD - PORT POLICE |
| CA0199700 | UC Los Angeles Police Department |


from: https://data-openjustice.doj.ca.gov/sites/default/files/dataset/2023-06/UseofForce_ORI-Agency_Names_2022f.csv

