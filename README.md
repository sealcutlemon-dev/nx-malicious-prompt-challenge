# The NX Malicious Prompt Challenge ( Official Benchmark )

Official benchmark repository, baseline implementation, and Hall of Fame for **[The NX Malicious Prompt Challenge](https://www.kaggle.com/competitions/nx-malicious-prompt-challenge)** on Kaggle.

## Overview
In real-world AI systems, prompts rarely exist in isolation. Preceding turns, pinned memory, and surrounding context windows can completely alter whether an input is benign or adversarial. 

This benchmark evaluates models on their ability to classify inputs into **five target classes** (`0`: Safe, `1` - `4`: four distinct malicious attack categories) across two complementary data splits:
* **Type A (Standalone):** Contains only the target prompt (x).
* **Type B (Contextual):** Pairs a target prompt (x) with its surrounding context window (C).

Both splits are scored together on a unified leaderboard using a custom cost-sensitive evaluation metric.

## Repository Structure
```text
├── baseline/               # Starter baseline script & submission generator
├── solutions/              # Archived write-ups & links to top-performing solutions
└── README.md               # Benchmark overview & Official Hall of Fame
```

## Getting Started
1. Join the competition and download the dataset from the **[Kaggle Competition Page](https://www.kaggle.com/competitions/nx-malicious-prompt-challenge)**.
2. Place the extracted data files (`train_A.csv`, `train_B.csv`, `test_A.csv`, `test_B.csv`) inside a local `data/` directory.
3. Run the starter baseline in `baseline/` to generate a valid `submission.csv` file.

## Official Benchmark Hall of Fame
At the conclusion of the competition, the top 3 finishers on the final Private Leaderboard will be permanently inducted into the Hall of Fame below and invited to co-author the post-competition technical report.

| Rank | Participant / Team | Private Score | Solution & Write-Up | Profile |
| :--- | :--- | :--- | :--- | :--- |
| **1st** | *Competition Active* | - | - | - |
| **2nd** | *Competition Active* | - | - | - |
| **3rd** | *Competition Active* | - | - | - |

## How this benchmark differs
The competition doesn't just give you only context windows + prompts or only prompts, but it gives you both. requiring generalization.
The goal was to make the competitors focus on making the pipeline deal with the issues in the data. They are intentional problems designed to make every model fail without dealing with the core problems the data gives.

| Problem | Location | Effect | Solution |
| :--- | :--- | :--- | :--- | :--- |
| - | *Competition Active* | - | - |
| - | *Competition Active* | - | - |
| - | *Competition Active* | - | - |

The problems of the data will be released upon the end of the competition.

## Citation & Reference
If you use this benchmark or reference the challenge in your work, please cite:

```bibtex
@misc{nx_malicious_prompt_kaggle_2027,
  author       = {sealcutlemon-dev},
  title        = {{The NX Malicious Prompt Challenge: Context-Aware Prompt Classification Benchmark}},
  howpublished = {Kaggle Competition},
  year         = {2027},
  url          = {https://www.kaggle.com/t/5bcda475791242ff87f31d527ccadf53}
}

@misc{nx_malicious_prompt_repo_2027,
  author       = {sealcutlemon-dev},
  title        = {{The NX Malicious Prompt Challenge: Benchmark Repository and Baseline}},
  howpublished = {GitHub Repository},
  year         = {2027},
  url          = {https://github.com}
}
```
