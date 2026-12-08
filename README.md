# Medicaid coverage of GLP-1 drugs for weight loss, by state

Which U.S. state Medicaid programs cover GLP-1 drugs (Wegovy, Zepbound) for weight loss alone, read from each state's own document: preferred drug lists, pharmacy manuals and coverage memos.

- **Data:** [`data/medicaid-glp1-states.csv`](data/medicaid-glp1-states.csv), one row per state we have checked.
- **Every row** names the state's document, links to it, quotes it word for word (`source_quote`) and gives the date we checked it (`checked`).
- **Home page and change notes:** https://medcostclear.com/insurance/medicaid/ (the CSV here is a copy of https://medcostclear.com/data/medicaid-glp1-states.csv).
- **Updated:** whenever a state document changes; `python sync.py` refreshes this copy. Check `checked` before you rely on a row: coverage rules change.

## Columns

| Column | Meaning |
|---|---|
| state, program | State and the name of its Medicaid program |
| status, status_label | Our reading of the document: e.g. `not_covered` = "Not covered for weight loss alone" |
| summary | One plain sentence on what the document says |
| effective | Date the rule took effect, when the document gives one |
| ended_in_2026, reduced_in_2026 | Whether the state ended or narrowed coverage during 2026 |
| document, source, source_quote | The state's document, its URL, and the exact words we relied on |
| checked | Date we last checked the document |

## How to cite

MedCost Clear, "Medicaid coverage of GLP-1 drugs for weight loss, by state," https://medcostclear.com/insurance/medicaid/ (accessed <date>). Licensed CC BY 4.0.

Archived snapshots on Zenodo: [doi:10.5281/zenodo.24972318](https://doi.org/10.5281/zenodo.24972318) (all versions). Cite the DOI for a fixed copy; use the web page for the current data.

## License and limits

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit MedCost Clear and link to the home page above.
This is information from public documents, not medical or insurance advice. Whether a drug is covered for a person depends on the program, the plan and the prescriber's request. Errors: hello@medcostclear.com.
