# <p align="center">Statin Adverse Event Analysis</p>

## Project Overview

- This project analyses publicly reported adverse drug reactions for two medicines from the same drug class: Atorvastatin and Rosuvastatin.
- Both medicines belong to the Statin class (HMG-CoA reductase inhibitors).
- The analysis uses publicly available FDA openFDA data to identify and compare the top 10 most frequently reported adverse reactions for each medicine.

## Objectives

- Identify the top 10 reported adverse reactions for both medicines.
- Compare adverse-event report counts.
- Visualize the results using charts.
- Check reported reactions against medicine labels.
- Understand the limitations of spontaneous adverse-event reports.

## Tools & Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Requests
- FDA openFDA API

## Data Sources

- FDA Drug Adverse Event API: https://api.fda.gov/drug/event.json
- FDA Drug Label API: https://api.fda.gov/drug/label.json
- openFDA: https://open.fda.gov/

## Project Methodology

1. Select Atorvastatin and Rosuvastatin.
2. Retrieve adverse-event reports using the openFDA API.
3. Identify the top 10 reported reactions for each medicine.
4. Calculate report counts and percentages.
5. Create a comparison table.
6. Visualize the findings using a bar chart.
7. Check reactions against medicine labels.
8. Interpret the results.

## Key Findings

- The notebook generates the top 10 reactions, report counts, comparison table, chart, and medicine label checks when executed.

## Important Limitations

- Spontaneous adverse-event reports do not prove that a medicine caused a reaction.
- Report counts cannot establish the actual incidence or probability of an adverse reaction because the total number of medicine users is  unknown.
- Reports may also contain incomplete information, duplicate entries, and reporting bias.

## Conclusion

- The analysis helps identify commonly reported reactions for Atorvastatin and Rosuvastatin.
- However, report counts alone cannot establish which medicine is safer.
- Further research using patient characteristics, exposure data, clinical studies, and controlled observational studies is required.

## Disclaimer

- This project is for educational and data-analysis purposes only. It is not medical advice.
