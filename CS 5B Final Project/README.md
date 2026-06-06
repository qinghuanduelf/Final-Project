# AI Job Market Salary Analysis

**Name:** Jianhang Hong (Colson)

## Project Description

This CMPSC 5B final project investigates salary patterns in a public AI job-market dataset. The analysis asks whether large companies list higher AI salaries than small companies, estimates uncertainty around that salary gap with a bootstrap confidence interval, measures the relationship between salary and years of experience with Pearson correlation and regression, and uses a k-nearest neighbors classifier to predict whether a job posting is high salary. The project is observational, so the results support descriptive and predictive conclusions rather than causal claims.

## Repository Contents

- `Final Project.ipynb`: main executable notebook with cleaning, inference, regression, classification, visualizations, and written interpretation.
- `Final Project.pdf`: slide presentation for the final video.
- `data/`: local CSV files used by the notebook.

## Dataset Source

- Global AI Job Market and Salary Trends 2025: https://www.kaggle.com/datasets/bismasajjad/global-ai-job-market-and-salary-trends-2025

## Running the Notebook

1. Open `Colson.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Make sure the notebook can access the CSV files in the `data/` folder.
3. Install the required packages if they are not already available:

   ```bash
   pip install datascience matplotlib
   ```

4. Restart the Python kernel.
5. Run all cells from top to bottom.

The notebook uses the `datascience` Table API for data manipulation and analysis, with Matplotlib for visualization. It does not use pandas.

## Video Link

https://drive.google.com/file/d/1dTTe4xWa9OslIyAgRVgC_VYkXxGgpBZc/view?usp=sharing
