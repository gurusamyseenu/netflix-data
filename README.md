# Netflix Data Analysis using Python

## Overview

This project performs Exploratory Data Analysis (EDA) on the Netflix Titles dataset using Python. The notebook analyzes Netflix movies and TV shows data to find trends, clean missing values, and visualize insights such as content distribution, ratings, genres, countries, and monthly additions.

## Features

* Data cleaning and preprocessing
* Handling missing values
* Removing duplicate records
* Movies vs TV Shows analysis
* Top content-producing countries
* Release year analysis
* Ratings analysis
* Genre analysis
* Monthly content addition trends
* Director analysis
* Data visualization using Matplotlib

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

## Dataset

Dataset used: `netflix_titles.csv`

The dataset contains:

* Title
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Genre
* Type (Movie / TV Show)

## Project Structure

```bash
├── netflix.ipynb
├── netflix_titles.csv
└── README.md
```

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/netflix-data-analysis.git
```

### Step 2: Open the Project Folder

```bash
cd netflix-data-analysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib
```

### Step 4: Run the Notebook

```bash
jupyter notebook
```

Open `netflix.ipynb` and run all cells.

## Key Analysis Performed

### 1. Data Cleaning

* Filled missing values
* Converted date columns
* Removed duplicates

### 2. Content Distribution

Analyzed the number of Movies and TV Shows available on Netflix.

### 3. Country Analysis

Identified the top countries producing Netflix content.

### 4. Ratings Analysis

Studied content ratings distribution.

### 5. Genre Analysis

Found the most popular genres on Netflix.

### 6. Monthly Trend Analysis

Analyzed the number of titles added each month.

## Sample Visualizations

* Movies vs TV Shows Bar Chart
* Top Countries Chart
* Ratings Distribution Graph
* Genre Analysis Chart
* Monthly Additions Graph

## Output

The notebook generates:

* Cleaned dataset insights
* Statistical summaries
* Visual charts and graphs
* Trend analysis

## Future Improvements

* Add interactive dashboards using Plotly or Power BI
* Perform recommendation analysis
* Build machine learning models for content prediction
* Deploy as a web application

## Author

Developed by Lk

## License

This project is open-source and available for educational purposes.
