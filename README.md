This repository includes state- and county-level estimates of access to community pharmacies from 2010 to 2023, overall and by race and ethnicity. Please cite the following paper for any work using these estimates:

***Sahu M, Wagner TD, DeJarnatt D, et al. Access to community pharmacies associated with reduced racial and ethnic disparities in use of prescription drugs, 2010-19. Health Aff (Millwood). 2026;45(7):764-774. doi:10.1377/hlthaff.2025.01459***

These estimates are calculated as follows:
1. We map the 10-minute and 20-minute walking and driving boundaries around each pharmacy.
2. We classify Census Block Group (CBG) populations as falling *within walking distance*, *outside driving distance*, or *in between* (for both 10- and 20-minute distances), using the CBG centroid.
3. For CBG centroids falling in between (i.e., outside walking distance but within driving distance), we use the vehicle ownership rates to estimate access.
4. These counts are then aggregated at the county and state levels to estimate the percent of each racial and ethnic group with access at the county and state levels.

The estimates draw on the following datasets:
- **Community Pharmacies:**
  - National Council for Prescription Drug Programs, Inc. (NCPDP); 2010-2023, dataQ® Pharmacy Database v3.1.
- **Population Size:**
  - Census Bureau. American Community Survey, American Community Survey 5-year estimates[Internet]. Suitland (MD): Census Bureau. Table B03002, Hispanic or Latino origin by race; [cited 2026 May 14]. (Time frames: 2011–19 and 2021–23). Available for download from: https://data.census.gov/table/ACSDT5Y2023.B03002
  - Census Bureau. Decennial census, Universe: total population, 2020: DEC 118th Congress District Summary File [Internet]. Suitland (MD): Census Bureau. Table P9, Hispanic or Latino, and not Hispanic or Latino by race; [cited 2026 Jun 12]. Available from: https://data.census.gov/table/DECENNIALCD1182020.P9
- **Vehicle Ownership:**
  - Census Bureau. American Community Survey, 2011–2019 American Community Survey 5-year estimates [Internet]. Suitland (MD): Census Bureau. Table B08201, Household size by vehicles available; [cited 2026 May 14]. (Time frames: 2010 and 2020). Available for download from: https://data.census.gov/table/ACSDT5Y2023.B08201
 
