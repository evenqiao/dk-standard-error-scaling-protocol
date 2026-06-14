# DK standard-error scaling diagnostic protocol package (public release v1)

This repository accompanies the public preprint **A Reproducible Protocol for Diagnosing Driscoll-Kraay Standard-Error Scaling in Short Panels**.

The package is designed to document and reuse a diagnostic workflow for detecting whether Driscoll-Kraay standard errors have been rescaled away from the software-native covariance scale, especially by a factor of `sqrt(G)`, where `G` is the number of panels.

## Important data note

The cleaned empirical panel used in the private applied demonstration is **not redistributed** because it is part of ongoing related research. This public package therefore provides scripts, simulated data and redacted diagnostic outputs sufficient to reproduce the logic of the diagnostic protocol without exposing the private dataset.

Do **not** upload the following files to the public repository:

```text
data_clean.xlsx
data_clean_for_dk_check.dta
*.dta
raw_data/
private_data/
confidential_outputs/
```

## Recommended repository structure

```text
dk-standard-error-scaling-protocol/
├── README.md
├── manuscript/
│   └── DK_scaling_protocol_public_preprint_v1.pdf
├── stata/
│   └── dk_protocol_master.do
├── r/
│   └── dk_r_vcovscc_check.R
├── python/
│   ├── mc_dk_scaling_v8.py
│   └── generate_simulated_panel.py
├── simulated_data/
│   └── simulated_panel_for_dk_check.csv
├── outputs/
│   ├── SE_scaling_check_redacted.txt
│   ├── dk_scaling_comparison_redacted.csv
│   ├── dk_r_vcovscc_check_redacted.csv
│   ├── dk_r_sessionInfo.txt
│   └── mc_dk_scaling_results_5000.csv
├── .gitignore
└── LICENSE
```

## Core diagnostic logic

The protocol compares the software-native Driscoll-Kraay standard-error scale with any reported or tabled standard errors. If

```text
raw standard error / reported standard error ≈ sqrt(G)
```

then the table is diagnosed as using an additional square-root-of-G rescaling. The workflow then reconstructs t-statistics, p-values and confidence intervals under both the raw DK scale and the rescaled scale.

The recommended baseline practice is to report the software-native DK covariance scale and to label any additional rescaling explicitly.

## Recommended run order

1. Run `python/generate_simulated_panel.py` to create a public simulated panel dataset.
2. Run `stata/dk_protocol_master.do` in Stata to reproduce the scaling diagnostic on the simulated or user-provided data.
3. Run `r/dk_r_vcovscc_check.R` in R to reproduce the cross-software scale comparison.
4. Run `python/mc_dk_scaling_v8.py` in Python to reproduce the Monte Carlo rejection-rate table.
5. Compare the generated outputs with the manuscript tables and redacted outputs.

## What is included

- A public preprint manuscript.
- Stata, R and Python scripts for the diagnostic workflow.
- A simulated panel-data example.
- Redacted output files documenting the diagnostic pattern.
- Monte Carlo results under a true null.

## What is not included

- The cleaned private empirical dataset.
- Raw country-year files used for ongoing related research.
- Any unpublished applied-paper dataset or confidential intermediate outputs.

## Suggested citation wording

If you use the protocol or scripts, cite the public preprint and the archived replication package. If the GitHub repository is archived through Zenodo, refer to the Zenodo record as the **replication package DOI**, not as the article DOI.

Example:

```text
Replication package: [Zenodo DOI after release]
Development repository: [GitHub URL]
Preprint: [SSRN or MPRA URL]
```

## License

Add a license before public release. A permissive software license such as MIT can be used for scripts. If the manuscript text is included, consider whether a separate Creative Commons license is appropriate for the written material.
