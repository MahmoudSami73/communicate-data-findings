<p align="center">
  <a href="https://www.udacity.com/">
    <img src='https://course_report_production.s3.amazonaws.com/rich/rich_files/rich_files/5511/s300/udacity-logo.png' alt="Udacity logo" width = 100px>
   </a>
</p>
<h3 align="center"><a href='https://www.udacity.com/course/data-analyst-nanodegree--nd002'> Udacity Data Analyst Nanodegree </a></h3>
<h4 align="center">Project: Communicate Data Findings</h4>

## Table of Contents
- [Installation](#installation)
- [Project Motivation](#motivation)
- [Dataset Overview](#dataset)
- [Summary of Findings](#results)
- [Key Insights for Presentation](#kip)
- [Licensing and Authors](#licensing)

## Installation <a name="installation"></a>
This project uses **Python 3** and is designed to be completed through the Jupyter Notebook IDE. The following libraries are required:
- Numpy
- Pandas
- Matplotlib
- Seaborn

## Project Motivation <a name="motivation"></a>
This project is part of the Udacity Data Analyst Nanodegree. The goal is to demonstrate data exploration and communication skills by analyzing the Prosper Loan dataset. I focused on understanding the predictors of loan status and how risk ratings interact with loan amounts.

## Dataset <a name="dataset"></a>
The dataset contains information on 113,937 peer-to-peer loans from Prosper. I focused on variables including: *Term, LoanStatus, BorrowerRate, ProsperRating, ListingCategory, EmploymentStatus, StatedMonthlyIncome, and LoanOriginalAmount.*

## Summary of Findings <a name="results"></a>
* **Loan Distribution:** Most loans are current, with debt consolidation being the primary reason for borrowing across all categories.
* **Employment & Rating:** Lower Prosper ratings (E and HR) have higher concentrations of self-employed or part-time workers compared to top-tier ratings.
* **Income Analysis:** After removing outliers, monthly income follows a right-skewed distribution with a mode of approximately $5,000.
* **Risk Paradox:** While defaults are most common in the 'D' rating category, high-rated borrowers (A/AA) actually have larger loan amounts when they default compared to when they complete a loan.

## Key Insights for Presentation <a name="kip"></a>
1. **The Predictors of Risk:** I explore how a borrower's initial rating is influenced by income and employment status.
2. **The Default Discrepancy:** I use multivariate visualizations to show that financial loss is not strictly tied to low-rated borrowers; high-rated defaults involve larger capital.

## Licensing, Authors, and Acknowledgements <a name="licensing"></a>
* **Author:** Mahmoud Albadarin
* **Data Source:** [Prosper Loan Data](https://s3.amazonaws.com/udacity-hosted-downloads/ud651/prosperLoanData.csv) via Udacity.