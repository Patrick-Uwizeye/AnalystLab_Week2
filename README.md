# 🎬 Netflix Data Analysis (Week 2 Project)

## 📌 Project Overview

This project is part of a Data Analytics Internship.  
The goal is to clean, analyze, and visualize the Netflix dataset to extract meaningful insights about movies and TV shows available on Netflix.

The workflow includes:
- Data cleaning
- Exploratory Data Analysis (EDA)
- Data visualization
- Insight generation

---

## 📁 Project Structure
AnalystLab_Week2/
│
├── data/
│ └── netflix_titles.csv
│
├── cleaned_data/
│ └── Netflix_Cleaned.csv
│
├── notebooks/
│ └── Netflix_EDA.ipynb
│
├── images/
│ ├── movies_vs_tvshows.png
│ ├── release_year_distribution.png
│ ├── ratings_distribution.png
│ ├── content_added_by_year.png
│ └── release_year_boxplot.png
│
├── report/
│ └── Week2_Summary_Report.docx
│
└── README.md


---

## 📊 Dataset Information

The dataset contains information about Netflix content including:

- Show ID
- Type (Movie or TV Show)
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre (Listed In)
- Description

---

## 🧹 Data Cleaning Steps

The following cleaning steps were performed:

- Handled missing values (filled or replaced with "Unknown")
- Removed duplicate records
- Standardized column names
- Converted date formats to datetime
- Ensured consistency in categorical values

---

## 📈 Exploratory Data Analysis (EDA)

The following analyses were performed:

### 🎬 1. Movies vs TV Shows Distribution
Shows the balance between movies and TV shows on Netflix.

### 📅 2. Content Added Over Time
Shows how Netflix content growth changed by year.

### 🌍 3. Top Content-Producing Countries
Identifies countries producing the most Netflix content.

### ⭐ 4. Most Common Ratings
Shows rating distribution across Netflix content.

### 🎭 5. Most Common Genres
Identifies popular genres/categories on Netflix.

---

## 📊 Data Visualizations

The project includes the following visualizations:

- Bar Chart → Movies vs TV Shows
- Histogram → Release Year Distribution
- Pie Chart → Ratings Distribution
- Line Chart → Content Added Over Time
- Box Plot → Release Year Spread

All charts are saved in the `images/` folder.

---

## 🔑 Key Insights

- Movies dominate the Netflix platform compared to TV Shows.
- Most Netflix content was released in recent years.
- The United States is the leading content producer.
- TV-MA and TV-14 are the most common ratings.
- Drama and International Movies are the most frequent genres.

---

## 🛠️ Tools & Technologies

- Python 🐍
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code

---

## 🚀 How to Run the Project

1. Clone or download the project folder
2. Open in VS Code
3. Install required libraries:
   ```bash
   pip install pandas matplotlib

   