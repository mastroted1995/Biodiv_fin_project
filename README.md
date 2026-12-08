# Biodiv_fin_project
capstone project

## # Steppe bird detections at Cossure, France
Starting from this pdf (https://www.provence-alpes-cote-d-azur.equipement.gouv.fr/IMG/pdf/snc_cossure_reporting_contributeurs_annee_2020.pdf?utm_source=chatgpt.com#page=5), I created a CSV file where there are the observation of different bird species in the Cossure area. Cossure is an ecological compensation site in the Crau plain in southern France. Its monitoring reports make it possible to examine how birds used the site after restoration. This stage of the capstone prepares a reproducible dataset from the published breeding-season surveys.


## Data and provenance

CDC Biodiversité published the *Site Naturel de Compensation de Cossure – Rapport d’activité année 2020*. The bird monitoring was carried out by the Conservatoire d’espaces naturels de Provence-Alpes-Côte d’Azur (CEN PACA). Page 5 contains the survey method and the source table. [Ecological monitoring report, p. 5](https://www.provence-alpes-cote-d-azur.equipement.gouv.fr/IMG/pdf/snc_cossure_reporting_contributeurs_annee_2020.pdf#page=5)

The CSV has 88 records, one per species and survey year. The report describes two spring visits to 14 observation and listening points and combines the maximum counts per point across visits. For example, the 2010 Little Bustard entry is **39 (10)**. Of the 39 detections reported across the survey area, 10 were inside Cossure.

| Field | Meaning |
| --- | --- |
| `year` | Survey year, 2010–2020 |
| `species` | English common name of the monitored species |
| `total_detections` | Reported detections across the site and its periphery |
| `within_site_detections` | Reported detections inside the site, in parentheses in the source |

The annual series begins in 2010 because the 2008 survey covered only eight peripheral points. The report omits 2009, when surveys took place during the works. A recorded zero means the survey yielded zero detections in that category. Individual birds can be detected more than once. The series describes recorded use of one site. Estimating the effect of restoration would require a comparable baseline and a credible comparison site or design.

## Repository guide

| Location | Contents |
| --- | --- |
| [scripts/1_data_cleaning.ipynb](scripts/1_data_cleaning.ipynb) | R notebook. Reads both inputs, checks the data, applies source corrections, aggregates and plots. |
| [raw_data/birds.csv](raw_data/birds.csv) | Original four-column transcription of the report. Kept for comparison. |
| [raw_data/source_corrections.csv](raw_data/source_corrections.csv) | Differences identified on page 5. Each row gives the species in English and French, the year and both count pairs before and after checking. |
| [clean_data/birds_checked.csv](clean_data/birds_checked.csv) | Source-checked species-by-year table for analysis. |
| [clean_data/annual_within_site_detections.csv](clean_data/annual_within_site_detections.csv) | Sum of the eight checked within-site counts for each of the 11 years. |
| [figures/](figures/) | Two PNGs, one for the annual sum and one showing all eight species on the same vertical scale. |


## Cleaning decisions and known issues

1. Check that the input contains eight species, covers 2010–2020, has exactly one row for every species–year pair, and contains no missing values.
2. Apply the 22 source corrections using species and year. Before changing a row, check that its original values match the correction log. For example, the original 2010 Crested Lark entry was 20 (10). The source gives 8 (2). Write the checked data to a new file.
3. Sum only the within-site counts by year with `aggregate()`. Retain the species-level table because opposing species trends can be hidden by the annual sum.
4. Compare the calculated sums with the printed totals. They agree for 2010–2019. In 2020 the eight within-site species entries sum to **50**, while the report’s total row gives **56**. The reason is unknown. The output consistently uses the species entries.

## Project status and next step

Prompt 2 covers the ecological dataset and its descriptive figures. A later Python analysis will examine the distribution of compensation units among purchasers. The planned first step is to aggregate projects belonging to the same buyer before calculating buyer shares. This addresses a separate question about commercial dependence on individual buyers.

## AI disclosure
ChatGPT assisted with revising the R notebook and drafting the project this README file.

