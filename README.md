# 🎬 Netflix Data Analysis & Dashboard (Power BI)

## 📘 Overview
This project features an interactive **Power BI dashboard** that analyzes Netflix’s extensive catalog of movies and TV shows.  
The goal is to explore **content distribution, genre popularity, release trends, and country-wise insights** through interactive visualizations.  
By transforming raw Netflix data into visuals, this project provides a data-driven view of how Netflix’s content has evolved globally.

---

## 🧩 Objectives
- Analyze Netflix’s content library by **type** (Movies vs TV Shows).
- Identify **top genres** and **popular release years**.
- Study **country-wise distribution** of content.
- Understand **rating categories** and their audience focus.
- Build an interactive dashboard for exploring insights dynamically.

---

## 📂 Dataset Description
The dataset contains metadata of Netflix titles, including:
- **Show ID** – Unique identifier for each title  
- **Type** – Movie or TV Show  
- **Title** – Name of the content  
- **Director** – Director(s) associated  
- **Cast** – Main actors/actresses  
- **Country** – Country of production  
- **Date Added** – When the title was added to Netflix  
- **Release Year** – Year of original release  
- **Rating** – Audience rating (e.g., TV-MA, PG, etc.)  
- **Duration** – Duration in minutes or number of seasons  
- **Genre / Listed In** – Categories such as Drama, Comedy, Action, etc.  
- **Description** – Short summary of the title  

---

## ⚙️ Methodology
1. **Data Cleaning & Transformation**
   - Imported dataset into Power BI using **Power Query**.
   - Removed duplicates and handled missing values.
   - Split multi-valued fields (e.g., Country, Genre).
   - Standardized date formats and column names.

2. **Data Modeling**
   - Created relationships between dimension tables (Country, Type, Genre).
   - Added calculated columns and DAX measures, such as:
     - Total Titles
     - % Movies vs % TV Shows
     - Titles per Year
     - Top Genres and Top Countries

3. **Dashboard Design**
   - Built multiple visuals:
     - KPI Cards showing total titles, movies, and TV shows.
     - Bar charts for top genres and countries.
     - Line chart showing content addition over years.
     - Donut and treemap visuals for rating distribution.
     - Interactive filters for year, type, and genre.

4. **Insights Extraction**
   - Found which genres dominate Netflix’s content portfolio.
   - Analyzed which countries contribute the most titles.
   - Identified patterns in content release trends.

---

## 🧰 Tools & Technologies
- **Power BI Desktop**
- **Power Query**
- **DAX (Data Analysis Expressions)**
- **Microsoft Excel** (for preprocessing)

---

## 📊 Results & Key Insights
- **Movies** make up the majority of Netflix content.  
- The most common genres are **Drama, Comedy, and Documentary**.  
- Netflix saw a major increase in content releases post-2015.  
- The **United States, India, and the United Kingdom** lead in content production.  
- Ratings indicate a balanced mix of family-friendly and mature content.  

---

