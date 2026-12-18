# Big Data Analysis of Job Market Trends and AI-Driven Skill Demand

[Colab notebook with saved outputs](Market.ipynb) · [Report](docs/report.pdf) · [Results](results/) · [Download archive.zip](https://github.com/HimajaNarinaa/AI-Job-Market-Analysis/releases/download/dataset-v1/archive.zip)

This project uses PySpark to extract 51 skill groups and terms from 123,849 LinkedIn postings. It compares title-based classifiers on employers held out from training. The target is an AI keyword match in the description. Mentions can include company boilerplate. Most postings are from April 2024, so the results describe a snapshot.

## Run in Google Colab

1. Sign in to GitHub and download [archive.zip from the private release](https://github.com/HimajaNarinaa/AI-Job-Market-Analysis/releases/tag/dataset-v1). Keep the filename unchanged.
2. Download Market.ipynb and open it in [Google Colab](https://colab.research.google.com/) using File → Upload notebook.
3. Upload archive.zip to the runtime Files sidebar or place it in My Drive. Choose Runtime → Run all on a fresh CPU runtime.

The release contains the original postings.csv, jobs/job_industries.csv and mappings/industries.csv under archive/. These are the only inputs the notebook reads. The supplied snapshot matches the layout of [Arsh Kon's LinkedIn Job Postings dataset on Kaggle](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings).

See [skill frequencies](results/skills.csv), [validation scores](results/validation.csv), [test metrics](results/test_metrics.csv) and [example errors](results/errors.csv). The notebook regenerates all results and the trained model.
