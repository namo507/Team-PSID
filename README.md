# Designing a crisis questionnaire for the Panel Study of Income Dynamics

A household facing a shutdown and one displaced by a natural disaster have some experiences in common. Asking both households the same long list of questions would waste interview time. Team PSID built a way to identify a short common core, preserve event-specific questions and make every selection traceable.

[Read the project report](deliverables/Client_3_Final_Report.pdf) · [Walk through the questionnaire](deliverables/Client_2_Deployable_Questionnaire.pdf) · [Inspect the technical codebook](deliverables/Client_1_Technical_Codebook.pdf)

## What fits in 30 minutes?

| Stage | Questions | Estimated minutes | Decision |
| --- | ---: | ---: | --- |
| Historical question bank | 52 | 68.60 | Score questions from five sources on a common scale. |
| Scored shortlist | 28 | 29.98 | Keep the common core and add questions that fit the remaining budget. |
| Questionnaire | 26 | 28.82 | Retain two demographic items in the audit trail and omit them from the interview. |

The model budgets seven seconds per word. These are estimates of the full written content. Each respondent receives the three common questions and one relevant crisis block. For example, the [routing guide](docs/client%202.md) budgets 1.40 minutes for the common questions and 4.20 for financial disruption. A household on that route would see seven questions taking an estimated **5.60 minutes**.

```mermaid
flowchart TD
    A["52 historical items"] --> B["Tag concepts and estimate response burden"]
    B --> C["Rank by utility per unit of burden"]
    C --> D["Select 28 items under the time cap"]
    D --> E["Set aside two demographic items"]
    E --> F["Ask three common questions"]
    F --> G["Public health event · 5 items"]
    F --> H["Financial disruption · 4 items"]
    F --> I["Disaster or displacement · 14 items"]
```

## Why the scoring scale matters

The [scoring functions](PSID_NLP_Crisis_Module_Structure.py) assign utility from weighted keywords and estimate burden from length and complexity. Dividing utility by burden gives the baseline score `Ri`. Applied directly, a cutoff of 0.70 would label **all 52 items** generic. Rescaling the scores to the range from zero to one before applying the same cutoff leaves **three**.

The selector takes the generic questions first, then visits remaining items in descending `Ri` order and adds each one that fits. A second score, `Pi`, uses TF-IDF and cosine similarity to flag overlap and rewards coverage of distinct concepts. It helps reviewers inspect the choices after selection.

![Question utility versus burden, showing selected items, their categories and relative efficiency](figures/fig_utility_vs_burden.png)

## Trace a decision or rebuild the reports

- **Trace a question.** Start with the [integrated source bank](data/PSID_Ranked_Questions_Katrina_Integrated.csv), then look up the original text, scores, selection flag and suggested wording in the [ranked CSV](data/PSID_Ranked_Questions_Final.csv). The [summary](data/psid_artifact_summary.json) records totals by source and category.
- **Check the calculations.** The [validation notebook](PSID_NLP_Crisis_Module_Final.ipynb) compares the rebuild against expected counts, timings and score summaries. Its later cells regenerate files. Run those in a working copy.
- **Refresh the analysis.** From the root, run `python3 generate_psid_artifacts.py` with pandas, NumPy, scikit-learn, Matplotlib and seaborn. This writes the ranked CSV, summary, dashboard data and figures.
- **Build the documents.** [The LaTeX build script](docs/latex/build_client_reports.sh) compiles the three client PDFs under `deliverables/` using `zsh` and `latexmk`. The separate [Python document generator](generate_client_documents.py) uses Pillow and openpyxl for the [internal workbook and reports](archive/internal-deliverables/).

For the reasoning behind each decision, compare the [codebook](docs/client%201.md), [routing guide](docs/client%202.md) and [stakeholder report](docs/client%203.md). Interview timing and routing still need field testing.

Keep the current inputs, generators and client package in their existing folders. Place old notebooks, datasets, presentations and prototypes in the [archive](archive/). Reserve the root for the maintained workflow.
