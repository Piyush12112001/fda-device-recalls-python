# FDA Device Recalls — Python Analysis

I used pandas to group recall reasons from 3,680 Class I device recall
records covering 998 distinct events in the trimmed openFDA dataset.

## Findings

Mechanical failure was the most common named category, with 166 distinct
events, followed by software / firmware (79) and fire / overheating /
electrical (76). Other accounted for 34.4% of records. An event can appear
in more than one category.

The notebook includes a keyword audit and two charts. The yearly chart
covers 2013–2025 because 2012 and 2026 are partial years.

## Run the notebook

Open the notebook in Google Colab, upload `fda_device_recalls_trimmed.csv`
when prompted, and run the cells in order.
