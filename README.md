# Netflix-project-Python

# 📺 Netflix Content Analysis using Python & MySQL

## 📌 Project Overview

This project focuses on analyzing Netflix's content catalog using **Python** and **MySQL**. The objective is to clean, transform, store, and analyze Netflix data to uncover business insights related to content production, genres, ratings, directors, actors, countries, and movie durations.

The project demonstrates an end-to-end data analytics workflow including:

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis (EDA)
* SQL Querying
* Data Visualization
* Business Insight Generation

---

## 📂 Dataset

Dataset: Netflix Titles Dataset

Main Columns:

* show_id
* type
* title
* director
* cast
* country
* date_added
* release_year
* rating
* duration
* listed_in
* description

---

## 🛠 Technologies Used

### Python

Libraries:

```python
pandas
numpy
matplotlib
seaborn
sqlalchemy
pymysql
```

### Database

```sql
MySQL
```

### Visualization

```python
Matplotlib
Seaborn
```

---

## 🔄 Data Pipeline

### Step 1: Data Extraction

* Loaded Netflix dataset using Pandas
* Connected Python with MySQL using SQLAlchemy

### Step 2: Data Loading

* Uploaded cleaned data into MySQL database

```python
df.to_sql(
    name='netflix_titles',
    con=engine,
    if_exists='replace',
    index=False
)
```

### Step 3: Data Cleaning

Performed:

* Missing value analysis
* Null percentage calculation
* Director imputation
* Cast imputation
* Country imputation
* Rating imputation
* Date formatting
* Duration extraction

---

## 📊 Business Problems Solved

### P1. Data Cleaning & Missing Value Analysis

Objective:

* Identify messy columns
* Calculate null percentages
* Replace missing values

Insights:

* Director column contained the highest missing values
* Cast and Country also required cleaning

---

### P2. Top Content Producing Countries

Objective:

* Find countries producing the most Netflix content

Analysis:

```sql
SELECT country,
COUNT(*) AS total_content
FROM netflix_titles
GROUP BY country
ORDER BY total_content DESC;
```

Insights:

* United States dominates Netflix content production
* India ranks among the top producing countries

---

### P3. Director Analysis

Objective:

* Identify most prolific directors

Visualization:

* Top 20 directors by content count

Insights:

* Certain directors contribute significantly more titles than others

---

### P4. Audience Rating Distribution

Objective:

* Analyze Netflix target audience

Categories:

* Adult
* Teen
* Family
* Other

Insights:

* Adult-focused content dominates Netflix catalog

---

### P5. Genre Analysis

Objective:

* Find the most common genres

Techniques:

* Split genre lists
* Explode genre records
* Aggregate counts

Insights:

* International Movies
* Dramas
* Comedies

are among the most common genres.

---

### P6. Director-Genre Relationship

Objective:

* Identify which genres top directors work in

Techniques:

```python
pd.crosstab()
```

Insights:

* Directors often specialize in a limited set of genres

---

### P7. Movie Duration Trend Analysis

Objective:

* Analyze average movie runtime by decade

Steps:

* Extract movie duration
* Create decade column
* Calculate average runtime

Visualization:

* Runtime trend line chart

Insights:

* Average movie duration has changed across decades

---

### P8. Netflix Content Addition Analysis

Objective:

* Analyze when Netflix adds content

Insights:

* Certain months experience higher content additions than others
* Useful for understanding platform content strategy

---

### P9. Country Content Distribution

Objective:

* Analyze global content distribution

Insights:

* Content production is heavily concentrated in a few countries

---

### P10. Most Versatile Actors

Objective:

* Find actors working across the highest number of genres

Techniques:

* Actor extraction
* Genre explosion
* Aggregation

Insights:

* Some actors appear across a wide variety of genres

---

### P11. Content Gap Analysis

Objective:

* Identify missing Country + Genre combinations

Techniques:

```python
explode()
drop_duplicates()
```

Insights:

* Reveals opportunities for content expansion in underrepresented markets

---

## 📈 Visualizations Created

* Top Producing Countries
* Top Directors
* Genre Distribution
* Movie Runtime Trend
* Rating Distribution
* Country Analysis
* Content Addition Patterns

---

## 💡 Key Insights

✔ Netflix content is dominated by Movies.

✔ United States produces the highest amount of content.

✔ India is one of the leading contributors.

✔ Adult-oriented content forms the largest audience segment.

✔ Drama and International Movies are among the most popular genres.

✔ Some directors and actors contribute across multiple genres, while others specialize.

✔ Several Country–Genre combinations remain underrepresented, suggesting content expansion opportunities.

---

## 🚀 Skills Demonstrated

### Python

* Data Cleaning
* EDA
* Feature Engineering
* Data Transformation
* Visualization

### SQL

* Aggregations
* Group By
* Filtering
* Sorting
* Analytical Queries

### Data Analytics

* Business Problem Solving
* Insight Generation
* Trend Analysis
* Data Storytelling

---

## 👨‍💻 Author

**Touqeer Hasan**

Aspiring Data Analyst skilled in:

* Python
* SQL
* MySQL
* Power BI
* Excel
* Data Visualization
* Exploratory Data Analysis (EDA)

Connect with me on LinkedIn and GitHub for more analytics projects.
