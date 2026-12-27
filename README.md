India Tier-2 Opportunity Map

Project Overview

This project analyses Indian districts to identify promising Tier-2 markets for consumer brand expansion using growth, literacy and internet penetration indicators.

Project Structure

* data/ — Raw and cleaned datasets
* code/ — Python scripts for Parts A, B and C
* outputs/ — Generated analytical results
* docs/ — Findings and documentation
* agent/ — AI assistant specification, grounding pack, test runs, verification log, chart specification and executive memo

Requirements

* Python 3.9 or higher
* pandas
* numpy
* scipy

Install dependencies:

pip install pandas numpy scipy

How to Run

Run these commands from the repository root:

python code/generate_data.py
python code/part_a.py
python code/part_b.py
python code/part_c.py

Data Fingerprint

* Demographics rows: 248
* Digital economy rows: 246
* Population 2011 total: 375457282
* Per-capita income total: 20888529

Analysis

Part A — Data Foundation

Cleans the datasets, checks data quality, merges records and classifies districts by tier.

Part B — State-Level Analysis

Produces state-level summaries and correlations between the main indicators.

Part C — District Prioritisation

Calculates weighted opportunity scores, ranks the top ten Tier-2 districts and tests shortlist stability under alternative weights.

Part D — AI Assistant and Governance

Documents the AI assistant specification, grounding evidence, test runs, verification log, chart specification and executive memo.

Baseline Scoring Weights

* Growth: 40%
* Literacy: 30%
* Internet penetration: 30%

Key Limitations

The scores are screening indicators, not direct predictions of sales. Results depend on selected indicators and weights. Commercial demand, competition, distribution costs and local market conditions require further validation.

Outputs

Generated results are saved in the outputs/ directory. Findings and documentation are saved in docs/ and agent/.