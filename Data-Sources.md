# Data sources

## Annual Survey of Manufacturers 
https://www.census.gov/data/developers/data-sets/Annual-Survey-of-Manufactures.html

## International Trade 
https://www.census.gov/data/developers/data-sets/international-trade.html
Requires a crosswalk which converts state abbreviations to their GEO_IDs. The path to the crosswalk should be saved in config.py in the variable STATE_GEOID_CROSSWALK. Current crosswalk was made manually by pulling GEOIDs and state names from econ census and then adding state abbreviations.

## Economic Census 
https://www.census.gov/data/developers/data-sets/economic-census.html

## CFS 
https://www.census.gov/data/developers/data-sets/cfs.html

## County Business Patterns
https://www.census.gov/programs-surveys/cbp.html

## Quarterly Survey of Plant Capacity
https://www.census.gov/programs-surveys/qpc.html

## NAICS Concordance Files
https://www.census.gov/naics/?68967
Different survey years use different NAICS codes. We use these concordance files to harmonize all codes to 2022.

