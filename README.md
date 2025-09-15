# Exploring Code Patch Characteristics of Agentic-PRs

This repository contains the implementation, analysis, and results based on the paper:  
**“AIDev: Studying AI Coding Agents on GitHub”**  
Hao Li, Haoxiang Zhang, Ahmed E. Hassan, Queen’s University, 2025.  

---

## 🎯 Research Question  

**RQ 2a:**  
*How do Agentic-PRs change code (e.g., additions, deletions, files touched)? How consistent are their descriptions with the actual code changes?*  

---

## 📂 Repository Structure  
```bash
│── README.md # Project overview and documentation
│── requirements.txt # Python dependencies
│── analysis.ipynb # Main notebook for data analysis
│── results/ # CSV outputs and plots
└── LICENSE # Open-source license
```

---

## 📊 Dataset  

This project uses the **AIDev dataset** by Hao Li et al. (2025):  

- Hugging Face: [hao-li/AIDev](https://huggingface.co/datasets/hao-li/AIDev)  
- Zenodo: [DOI:10.5281/zenodo.16919051](https://doi.org/10.5281/zenodo.16919051)  

My Processed dataset for reproducibility:  
👉 [Ahmad-Yezdan/pr_stats_aidev](https://huggingface.co/datasets/Ahmad-Yezdan/pr_stats_aidev)

---

## ⚙️ Setup & Usage  

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Ahmad-Yezdan/aiddev-rq2a
cd aiddev-rq2a
```

### 2️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Run the analysis
```bash
jupyter notebook analysis.ipynb
```

---

## 📑 Workflow Overview

### 🔹 Block 1 — Load & Inspect

- Load curated subsets: pull_request and pr_commit_details from AIDeve dataset (Hugging Face).

- Convert to Pandas DataFrames for analysis.

### 🔹 Block 2 — Aggregate Commit Diffs

- Compute per-PR statistics:

    - Files touched

    - Additions & deletions

    - Churn (additions + deletions)

    - Patch text aggregation

### 🔹 Block 3 — Description vs Patch Consistency

- Apply TF-IDF vectorization to PR descriptions and patches.

- Compute cosine similarity as a measure of alignment.

### 🔹 Block 4 — Aggregate by Agent

- Median churn, additions, deletions per agent.

- Mean similarity per agent.

- Results stored in results/agg_stats.csv and results/pr_stats.csv (uploaded on Hugging Face)

### 🔹 Block 5 — Plots

- Churn distribution

- Description–patch similarity distribution

- Scatter: Churn vs Similarity

- Box plots (by agent)

- Heatmap of correlations

- Scatter plots per agent

All plots are saved in the results/ directory.

---

## 📈 Results

- CSV summaries:

    - results/agg_stats.csv → Aggregated stats by agent.

    - results/pr_stats.csv → PR-level statistics.

- Plots:


| Churn Distribution (Additions + Deletions) | PR Description vs Patch Similarity | Churn vs Description-Patch Similarity | Churn Distribution by Agent |
|---------------|-------------------|-------------------------------|---------------------|
| ![sdfsdsdafsadffsad](results/churn_dist.png) | ![](results/desc_patch_sim.png) | ![](results/churn_vs_desc_patch_sim.png) | ![](results/churn_by_agent.png) |
| *This plot shows the distribution of "churn" (additions + deletions) across all PRs. The log scale helps reveal the behavior of outliers (larger PRs).* | *This histogram visualizes the distribution of cosine similarity scores between the PR descriptions and the corresponding patches. It shows how well the descriptions align with the changes in the code.* | *This scatter plot examines the relationship between the **size of changes (churn)** and how well the **description matches the patch (cosine similarity)**. It may reveal patterns, such as whether larger patches tend to have worse descriptions.* | *This box plot compares the **distribution of churn (additions and deletions)** across different agents. It allows us to see how different agents tend to modify code in terms of size (churn), highlighting the variability in their behaviors.* |

| Description-Patch Similarity by Agent | PR Description Length vs Patch Size (Churn) | Churn, Similarity, and Agent Correlation | Churn vs Description-Patch Similarity by Agent |
|----------------|----------------------------|-------------------------|---------------------|
| ![](results/desc_patch_sim_by_agent.png) | ![](results/desc_length_vs_patch_size.png) | ![](results/heatmap_churn_similarity_agent.png) | ![](results/churn_vs_desc_patch_sim_by_agent.png) |
| *This box plot shows how **description-patch similarity** varies across different agents. It will help in assessing whether some agents (like GitHub Copilot) tend to produce better descriptions that match their code changes.* | *This scatter plot explores whether longer **PR descriptions** tend to correspond with **larger code changes (patch size)**. This might indicate that developers or agents add more context for larger changes.* | *The heatmap visualizes the **correlation** between **churn**, **description-patch similarity**, and **agents**. It helps to understand the relationships between these variables and see if certain agents show consistent patterns.* | *This plot separates the **churn vs similarity** relationship for each **agent**. It provides a detailed view of how each agent behaves in terms of patch size and description quality.* |


---

## 📄 License

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)