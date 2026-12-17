# Paribia — Transfer Pricing Benchmark Dataset

[Paribia](https://paribia.com) publishes transfer pricing benchmark analyses built from publicly available information. This repository contains the summary dataset behind those analyses: the interquartile range (Q1–Q3), median, profit level indicator (PLI) and number of comparable companies for every benchmark segment published on paribia.com.

**Website:** https://paribia.com
**Dataset:** [`data/benchmarks.csv`](data/benchmarks.csv) — 54 benchmark segments
**Snapshot date:** 17 December 2026 (values as published on paribia.com at the time of extraction)

## What the dataset contains

One row per published benchmark segment:

| Column | Meaning |
|---|---|
| `country` | Country of the comparable companies (Japan, United States, South Korea, Taiwan or Thailand) |
| `segment` | Segment / analysis name (English), as used on paribia.com |
| `function` | `wholesale`, `manufacturing`, `services` or `retail` |
| `pli` | Profit level indicator used for that segment (see below) |
| `comparable_companies` | Number of comparable companies in the final set |
| `q1_percent` | First quartile of the PLI (%) |
| `median_percent` | Median of the PLI (%) |
| `q3_percent` | Third quartile of the PLI (%) |
| `report_url` | Link to the English report page for that segment on paribia.com |

### Summary by country

| Country | Segments |
|---|---:|
| Japan | 18 |
| United States | 11 |
| South Korea | 9 |
| Taiwan | 7 |
| Thailand | 9 |
| **Total** | **54** |

### Summary by function

| Function | Segments | PLI |
|---|---:|---|
| Wholesale | 10 | Operating margin on sales |
| Manufacturing | 24 | Operating margin on sales |
| Services | 15 | Mark-up on total costs |
| Retail | 5 | Operating margin on sales |
| **Total** | **54** | |

## Profit level indicators (PLI)

- **Operating margin on sales** — operating profit divided by sales. Used for wholesale, manufacturing and retail segments.
- **Mark-up on total costs** — operating profit divided by total costs (sales less operating profit). Used for services segments.

For each company, the PLI is calculated as a three-year weighted average (total operating profit for the three years divided by total sales, or by total costs for the mark-up). Quartiles are calculated by linear interpolation over the comparable companies' PLIs.

## Methodology in brief

Each benchmark is built in the following way. The full methodology, the universe definition for each segment, and the stage-by-stage selection counts are published in the individual reports on paribia.com.

1. **Universe** — listed companies in the relevant country classified in the relevant industries for the segment.
2. **Qualitative narrowing** — the universe is first narrowed by the similarity of the products or services handled.
3. **Quantitative screening** — the candidate set is then refined using the criteria below. The exact threshold applied in each segment is stated in that segment's report.
   - **Independence:** companies in which a parent company, controlling shareholder or similar party holds more than 50% of the voting rights are excluded.
   - **Research and development:** companies whose R&D expenses as a percentage of sales (three-year weighted average) exceed the segment threshold are excluded. The basic threshold is 1%; where a segment is relaxed, the threshold applied is 2% or 3%, as stated in that segment's report.
   - **Operating losses:** companies with operating losses in three consecutive fiscal years are excluded.
   - Some segments apply additional criteria stated in their reports, such as business purity (the target business accounting for more than half of sales) and, for final-goods segments, exclusion of companies whose principal business is the sale of own-brand products.
4. **Range** — the interquartile range and median are calculated from the final comparable companies' three-year weighted-average PLIs.

Data sources are publicly available information, including listed companies' public filings and disclosures in each country.

## Full reports

This dataset is a summary. The detailed material — comparable company lists and business descriptions, three years of sales and operating profit per company, the PLI calculations, and the selection and exclusion appendix — is in the full reports (HTML and PDF) on paribia.com. Follow the `report_url` in each row of the CSV.

## How to cite

Quotation with attribution is permitted (see [DATA_USE.md](DATA_USE.md)). Please cite as:

> Source: Paribia, https://paribia.com

Example:

> "The interquartile range of operating margins on sales for wholesale of electronic components, industrial equipment and medical devices in the United States is 3.22%–9.09%, with a median of 5.52% (16 comparable companies). Source: Paribia, https://paribia.com/reports/report-us-electronic-industrial-medical-wholesale-en.html"

## Terms of use

Use of this dataset is subject to [DATA_USE.md](DATA_USE.md): quotation and attachment with attribution and a link to paribia.com are permitted; redistribution of the full dataset as a competing dataset, and modification or republication of the reports, are not permitted.

## Disclaimer

This dataset and the reports it summarises present benchmark analyses based on publicly available information and are not prepared with any specific transaction in mind. They do not guarantee that a transfer price is arm's length for tax purposes, nor that it will not be challenged in a tax audit. Use is at the user's own judgment and responsibility, and Paribia accepts no liability for any consequences arising from its use.

## Contact

Via the contact page at https://paribia.com/contact
