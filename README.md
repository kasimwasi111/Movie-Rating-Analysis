# Movie Rating Analysis Using Python

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of movie data from 2000 to 2026. The objective is to analyze movie ratings, genre performance, director performance, yearly rating trends, and the relationship between movie ratings, budgets and box office revenue.

## Project Objectives

- Clean and preprocess movie data.
- Perform descriptive statistical analysis.
- Identify the highest-rated movie genres and directors.
- Analyze movie rating trends over time.
- Explore the relationship between movie budgets and ratings.
- Examine the relationship between box office revenue and ratings.
- Identify the top 20 highest-rated movies.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Programming and data analysis |
| NumPy | Numerical and statistical calculations |
| Pandas | Data cleaning, manipulation and aggregation |
| Matplotlib | Data visualization |
| Google Colab | Development environment |
| GitHub | Project hosting and version control |

## Dataset Overview

- **Total Records:** 550
- **Total Columns:** 9
- **Time Period:** 2000–2026
- **File Name:** Movie_Rating_Analysis.csv

| Column | Description |
|---|---|
| MovieID | Unique movie identifier |
| Title | Movie title |
| Language | Movie language |
| Genre | Movie category |
| Director | Name of the director |
| ReleaseYear | Year of release |
| Rating | Movie rating |
| Budget(Cr.) | Movie budget in crores |
| BoxOffice(Cr.) | Box office revenue in crores |

## Project Workflow

### 1. Data Loading and Inspection

- Imported the dataset using Pandas.
- Examined dataset dimensions, columns and data types.
- Generated descriptive summaries.
- Identified missing values.

### 2. Data Cleaning and Preprocessing

A total of 87 missing values were identified and handled using the following techniques:

| Column | Missing Values | Treatment |
|---|---:|---|
| Language | 8 | Replaced with Unknown |
| Genre | 11 | Replaced with Unknown |
| Director | 14 | Replaced with Unknown |
| Rating | 16 | Median imputation |
| Budget | 18 | Mean imputation |
| Box Office | 20 | Mean imputation |
| **Total** | **87** | **All handled** |

### 3. Descriptive Statistical Analysis

Calculated mean, median and standard deviation using NumPy after data cleaning.

| Parameter | Mean | Median | Standard Deviation |
|---|---:|---:|---:|
| Rating | 6.68 | 6.70 | 1.27 |
| Budget (Cr.) | 80.23 | 28.48 | 162.80 |
| Box Office (Cr.) | 142.49 | 39.36 | 362.25 |

### 4. Grouped Analysis

Used Pandas GroupBy, aggregation and sorting functions to analyze:

- Average rating by genre.
- Average rating by director.
- Average rating by release year.
- Top-rated movies.

### 5. Data Visualization

Created six visualizations using Matplotlib.

| Visualization | Purpose |
|---|---|
| Bar Chart | Average rating by genre |
| Bar Chart | Average rating by director |
| Line Chart | Average movie ratings over the years |
| Scatter Plot | Budget vs. rating |
| Scatter Plot | Box office revenue vs. rating |
| Horizontal Bar Chart | Top 20 highest-rated movies |

## Key Insights

- The overall average movie rating was 6.68.
- Horror was the highest-rated genre with an average rating of 6.97.
- Sci-Fi and Adventure followed with average ratings of 6.89 and 6.88, respectively.
- Rishab Shetty recorded the highest average director rating of 7.25 within the dataset.
- The year 2024 recorded the highest average movie rating of 7.24.
- The year 2010 recorded the lowest average movie rating of 6.05.
- The average movie budget was 80.23 crore.
- The average box office revenue was 142.49 crore.
- All 87 missing values were successfully handled.

## Repository Structure

- Movie_Rating_Analysis.ipynb — Analysis notebook
- Movie_Rating_Analysis.csv — Dataset
- requirements.txt — Required Python libraries
- README.md — Project documentation

## How to Run the Project

1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries if necessary.
4. Ensure the dataset path is correctly configured.
5. Run all notebook cells to reproduce the analysis.

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Missing Value Treatment
- Descriptive Statistics
- Data Aggregation
- Data Sorting and Filtering
- Data Visualization
- Trend Analysis
- Analytical Thinking

## Conclusion

This project demonstrates how Python, NumPy, Pandas and Matplotlib can be used to transform raw movie data into meaningful insights. The analysis provides an understanding of movie rating patterns across genres, directors and release years while exploring relationships between financial performance and movie ratings.

The findings are specific to the dataset used in this project and should not be generalized to the entire film industry.

## Author

**Kasim Wasi**

Aspiring Data Analyst | Python | SQL | Excel | Power BI
