# Netflix Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs **Exploratory Data Analysis (EDA)** on a Netflix movie dataset to understand
content distribution, genre trends, popularity patterns, and yearly production growth.
The goal is to extract meaningful insights using data visualization and statistical analysis.

---

## 🎯 Objectives
- Analyze the distribution of Movies by genres
- Identify the most frequent and most popular genres
- Categorize movies based on popularity scores
- Examine year-wise trends in movie production
- Highlight movies with highest and lowest popularity

---

## 🗂 Dataset
- Source: Public Netflix / movie metadata dataset
- Key Features Used:
  - Title
  - Genres
  - Release Year
  - Vote Average
  - Popularity

---

## 🔍 Analysis Performed
- Genre frequency analysis
- Popularity-based movie categorization
- Top-rated and lowest-rated movie identification
- Year-wise movie production trends
- Categorical and distribution-based visualizations

---

## 📊 Key Insights
- **Drama** is the most frequent genre, appearing in over **14%** of the dataset.
- About **25.5%** of movies fall under the *popular* category.
- **Drama** also dominates among highly popular movies.
- *Spider-Man: No Way Home* is the most popular movie in the dataset.
- *The United States, Thread* has the lowest popularity score.
- **2020** recorded the highest number of movie releases.

---

## 🛠 Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🚀 How to Run
1. Clone the repository  
```bash
git clone https://github.com/ramyadav/netflix-eda.git

pip install -r requirements.txt

jupyter notebook netflix_eda.ipynb
