# Big Data Analytics Project: Movie Marketing Insights Dashboard

An end-to-end data analytics project focused on preprocessing, cleaning, and visualizing film viewing data to extract key marketing insights. The project consists of a Python-based preprocessing pipeline and an interactive Power BI dashboard visualizing audience engagement, preferences, and ratings.

---

## Project Structure

*   [Data_preprocessing.ipynb](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Data_preprocessing.ipynb): Jupyter notebook containing the Python & Pandas preprocessing pipeline.
*   [Cleaned_Film_Dataset.csv](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Cleaned_Film_Dataset.csv): The resulting clean dataset used as the data source for Power BI.
*   [Movie.pbix](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Movie.pbix): Power BI dashboard file featuring interactive visualizations and KPIs.
*   [Screenshots/](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Screenshots): Contains visual captures of the interactive dashboard.

---

## 1. Data Preprocessing Pipeline

The initial dataset (`Film_Dataset (1).csv`) underwent a rigorous data cleaning and feature engineering process inside [Data_preprocessing.ipynb](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Data_preprocessing.ipynb):

1.  **Libraries & Loading**: Loaded using `pandas` to inspect basic information, data type schemas, and null occurrences.
2.  **Handling Missing Values**: Standardized by dropping incomplete records using listwise deletion (`dropna(inplace=True)`).
3.  **Temporal Filtering**: Parsed the `Viewing_Month` to a standard datetime format and filtered the records to restrict analysis only to records up to **December 2025** (`Viewing_Month <= '2025-12-01'`).
4.  **Deduplication & Identity Keying**: Created a unique string key `Film_ID` by concatenating:
    $$\text{Film\_ID} = \text{Film\_Name} + "\_" + \text{Category} + "\_" + \text{Language}$$
    Dropped duplicate entries sharing duplicate `Film_ID`s to ensure dataset integrity.
5.  **Granularity Formatting**: Extracted monthly periods (`YearMonth`) from datetime objects to support time-series monthly trend aggregations.
6.  **Data Exporting**: Exported the structured, clean dataset to [Cleaned_Film_Dataset.csv](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Cleaned_Film_Dataset.csv).

---

## 2. Cleaned Dataset Key Statistics

Following the preprocessing phase, the dataset contains the following profile:

*   **Total Records**: 409 rows
*   **Unique Movies**: 32 distinct titles
*   **Timeline Range**: January 2020 – September 2025
*   **Total Views**: **38,515,574 views**
*   **Average Viewer Rating**: **4.22 / 5.00**
*   **Categories (6)**: Action/Sci-Fi, Comedy, Romance, Drama/Thriller, Horror, Documentary
*   **Languages (12)**: Hindi, Chinese, Tamil, English, Sinhala, Spanish, French, Malayalam, Pakistani, Korean, Taiwanese, Japanese

### Top 5 Movie Genres by Total Views
| Genre | Total Views |
| :--- | :--- |
| Action/Sci-Fi | 9,446,127 |
| Comedy | 9,119,795 |
| Romance | 7,801,915 |
| Drama/Thriller | 5,730,285 |
| Horror | 3,875,574 |

### Top 5 Languages by Total Views
| Language | Total Views |
| :--- | :--- |
| Hindi | 6,723,034 |
| Chinese | 4,539,189 |
| Tamil | 4,500,785 |
| English | 3,967,699 |
| Sinhala | 3,956,982 |

---

## 3. Power BI Dashboard: IMovie December 2025 Marketing Insights

The processed dataset was imported into [Movie.pbix](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Movie.pbix) to build a multi-page interactive dashboard. 

### Key Features of the Dashboard:
*   **Key Performance Indicators (KPI Cards)**: Displays aggregate summaries for **Total Views**, **Number of Films** (32), **Number of Languages** (12), and **Average Viewer Rate** (4.22).
*   **Category Breakdown (Pie Chart)**: Illustrates the visual distribution of total views across different film genres.
*   **Language Insights (Bar Chart)**: Explores views across various global languages, highlighting Hindi and Chinese as dominant markets.
*   **Temporal Performance (Line & Column Charts)**: Tracks monthly view trends over time to identify audience engagement cycles.
*   **Top Performing Assets (Ranked Column Chart)**: Displays the top 10 films ranked by total views.

### Dashboard Visualizations

#### Page 1: Overview Dashboard
This page provides a comprehensive executive summary of key metrics and charts.
![IMovie Marketing Insights Overview](Screenshots/Screenshot%202026-07-05%20170224.png)

#### Page 2: Detailed Performance Analysis
This page allows users to drill down further into specific category metrics with interactive filters and custom back buttons.
![Detailed Performance Analysis](Screenshots/Screenshot%202026-07-05%20170311.png)

---

## 4. How to Reproduce

### Prerequisites
*   Python 3.x
*   Pandas library (`pip install pandas`)
*   Power BI Desktop (to open `.pbix` files)

### Execution Steps
1.  Open and execute the cells inside [Data_preprocessing.ipynb](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Data_preprocessing.ipynb) to process the raw film CSV and output the clean version.
2.  Open [Movie.pbix](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Movie.pbix) in Power BI Desktop to explore the charts and interactive elements.
3.  Refresh the data source inside Power BI pointing to the newly generated [Cleaned_Film_Dataset.csv](file:///c:/amand/Amie/Big%20Data%20Analytics%20Project/Cleaned_Film_Dataset.csv) file if necessary.
