# machine-learning

This contains my newly begun journey on machine learning, which is part of my semester 2 and also for personal learning and interest.

Learning machine learning from scratch, ahead of **CSL2010: Introduction to Machine Learning** at IIT Jodhpur. The goal is understanding, not just running libraries. For most topics I first build the algorithm from scratch in NumPy, then compare it with scikit-learn, and write down what I learned and what went wrong.

> Status: work in progress. Updated daily during a 30-day pre-semester plan.

## What's inside

| Folder | Topics |
|---|---|
| `01-foundations/` | pandas, NumPy vectorisation, matplotlib, math refreshers |
| `02-regression/` | Linear and logistic regression with gradient descent, from scratch |
| `03-evaluation-classifiers/` | Cross-validation, metrics, KNN, Naive Bayes, decision trees, random forests |
| `04-unsupervised-nn/` | K-means, PCA, SVM, a first look at neural networks |
| `projects/` | End-to-end mini project |
| `data/` | Small sample files only. Larger datasets are linked, not stored |

## Highlights

Coming soon. Best notebooks will be linked here as I finish them.

## Progress

| Week | Focus | Status |
|---|---|---|
| 1 | Python and math foundations | In progress |
| 2 | Regression, classification, gradient descent | Not started |
| 3 | Evaluation and core classifiers | Not started |
| 4 | Unsupervised learning, NN preview, mini project | Not started |

## How to run

1. Clone the repo:
   ```bash
   git clone git@github.com:Mayank-wiz/machine-learning.git
   cd machine-learning
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/Scripts/activate   # Windows (Git Bash)
   # source venv/bin/activate     # macOS / Linux
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```

Each notebook should run top to bottom (Restart and Run All) without errors. Datasets that are too large to store here are linked at the top of the notebook that uses them.

## Notebook conventions

Every notebook follows the same structure:

1. Goal of the notebook in one or two lines
2. Code with short explanations in my own words
3. A closing section: **what I learned** and **what failed**

## Resources used

All free:

- [Kaggle Learn](https://www.kaggle.com/learn): pandas, Intro ML, Intermediate ML
- StatQuest with Josh Starmer (YouTube): intuition for each algorithm and metric
- 3Blue1Brown (YouTube): linear algebra, calculus, Bayes theorem, neural networks
- NumPy, matplotlib and scikit-learn official documentation
- *An Introduction to Statistical Learning with Python (ISLP)*: free from the authors

## About

Built by [Mayank](https://github.com/Mayank-wiz), first-year Aerospace Engineering student at IIT Jodhpur, interested in software engineering and quantitative finance.

## License

MIT. See `LICENSE` if present.