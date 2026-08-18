# Fandango Rating Bias Analysis: EDA Course Project 📊

## Context & Credit
This project was completed as part of a comprehensive data science and Python curriculum provided by San Jose. The objective of this capstone assignment was to apply exploratory data analysis (EDA) techniques to a real-world dataset to uncover statistical biases.

## Project Objective
The goal of this analysis is to investigate the Fandango movie rating system (circa 2015) to determine if the platform artificially inflated displayed movie ratings to boost ticket sales, as originally hypothesized by the data journalism site FiveThirtyEight. 

My task was to process raw scraping data, merge multiple datasets, and use data visualization to prove or disprove this hypothesis.

## Skills & Technologies Applied
* **Python:** Core logic and data manipulation.
* **Pandas:** Used for merging DataFrames, cleaning missing values, calculating absolute differences between critic and user scores, and aggregating statistics.
* **Seaborn & Matplotlib:** Designed Kernel Density Estimate (KDE) plots and distribution charts to visually compare Fandango's skewed ratings against platforms like Rotten Tomatoes and Metacritic.

## Key Takeaways & Learnings
Completing this capstone solidified my understanding of how to handle messy data. The most significant finding I successfully visualized was Fandango's rounding bias—proving that the platform consistently rounded ratings up to the nearest half-star, creating a mathematically improbable distribution compared to the industry consensus. 

## How to View the Analysis
1. Clone this repository to your local machine.
2. Open the `fandango_rating_bias_analysis.ipynb` notebook to see the step-by-step logic, code implementations, and generated visualizations.
