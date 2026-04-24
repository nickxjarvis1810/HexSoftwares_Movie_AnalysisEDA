# Movie Rating Analysis and Visualization

## Introduction

This project focuses on analyzing and visualizing movie rating data using Python. The objective is to explore patterns in ratings, perform statistical analysis, and derive meaningful insights from the dataset.

---

## Objectives

- Clean and preprocess the dataset  
- Perform exploratory data analysis (EDA)  
- Calculate summary statistics (mean, median, mode)  
- Visualize rating distributions  
- Identify top-rated movies  
- Analyze genre distribution  
- Present insights using visualizations  

---

## Dataset

The dataset contains information about movies, including:

- Title  
- Rating (vote_average)  
- Genres  

---

## Tools and Technologies

- Python  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

---

## Steps Performed

### 1. Data Loading
The dataset was loaded using Pandas and initial inspection was performed using functions like `head()`.

### 2. Data Understanding
Functions such as `info()` and `describe()` were used to understand the structure, data types, and statistical properties of the dataset.

### 3. Data Cleaning
- Selected relevant columns: title, vote_average, and genres  
- Removed missing values  
- Removed duplicate records  

### 4. Statistical Analysis
- Calculated mean, median, and mode of movie ratings  
- Analyzed the overall distribution of ratings  

### 5. Data Visualization
- Histogram to visualize rating distribution  
- Box plot to analyze spread and detect outliers  
- Bar chart to identify most frequent genres  

---

## Insights

- The majority of movies have ratings concentrated within a moderate range, indicating a clustering around average-quality films  
- Very high-rated movies are relatively rare, suggesting that exceptional ratings are uncommon  
- The distribution of ratings is slightly skewed, with fewer movies achieving extreme values  
- Certain genres appear more frequently, reflecting common trends in movie production  
- Popular genres tend to dominate the dataset, indicating audience and industry preferences  

---

## Results

The analysis provides a clear understanding of rating trends and genre distribution. Visualizations help in identifying patterns and interpreting the data effectively.

---

## Files in Repository

- movie_analysis.ipynb – Jupyter Notebook containing the complete analysis  
- movies.csv – Original dataset  
- cleaned_movies.csv – Cleaned dataset  

---

## How to Run

1. Open the Jupyter Notebook  
2. Ensure the dataset file is in the same directory  
3. Run all cells sequentially  

---

## Conclusion

This project demonstrates the process of data cleaning, analysis, and visualization using Python. It highlights how raw data can be transformed into meaningful insights through structured analysis.

---

## Author

Nikunj Sinha
