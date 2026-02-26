**Exercise 1 – Framing the Problem (PA0101)
Skills: Reading text, interpreting numbers, framing problems.
Scenario:
The Department of labour has observed with concern a steady and persistent rise in unemployment levels
across several of South Africa’s urban provinces over the past three years. While rural provinces have shown
only marginal increases, urban areas such as Gauteng, Western Cape, and Free State are experiencing sharper
growth in unemployment figures. This trend is particularly worrying given that urban centres are traditionally
seen as economic hubs that attract job seekers from other provinces.
Several factors are believed to be driving this increase. The rapid adoption of automation and digital
technologies in industries such as manufacturing, logistics, and retail has led to restructuring and downsizing
of certain roles. Employers are increasingly investing in efficiency through technology, which has created a
demand for highly skilled workers but reduced opportunities for low- and semi-skilled labour.
In addition to technological change, slow economic recovery following the COVID-19 pandemic has
contributed to limited job creation. Businesses, particularly small and medium enterprises (SMEs), continue
to face challenges such as rising costs, limited access to finance, and reduced consumer demand. These
pressures have resulted in retrenchments and, in some cases, business closures in urban areas.
Another significant factor is the skills mismatch between the labour force and the needs of a changing
economy. Many young people entering the job market lack digital skills or vocational training relevant to
high-demand sectors. As a result, even when job opportunities exist, the available workforce may not meet
the requirements of employers.
Migration patterns also play a role. Urban provinces attract large numbers of job seekers from rural areas,
creating additional competition for limited employment opportunities. This influx, combined with slow job
creation, contributes to growing unemployment figures.
Government requires a deeper understanding of these dynamics to inform effective policy decisions. The
central question is whether rising unemployment is primarily driven by structural economic shifts, urban
population growth, or skills shortages, and how these factors interact. Evidence-based insights will enable
policymakers to design targeted interventions, such as reskilling initiatives, incentives for job creation,
investment in priority sectors, or support programs for vulnerable groups.

Province 2020 Unemployment Rate

(%)

2021 Unemployment Rate

(%)

2022 Unemployment Rate

(%)
Gauteng 29.4 31.8 34.2
Western
Cape

24.1 26.0 27.9

KwaZulu-
Natal 28.3 29.0 29.5

Eastern
Cape

32.0 32.8 33.2
Free State 30.5 31.0 32.5
Limpopo 27.1 27.5 27.9
Mpumalang
a

28.0 28.8 29.2

Northern
Cape

26.3 26.8 27.5
Northwest 29.7 30.4 31.0

Tasks:
1. Text Analysis: Read the briefing text carefully and identify the key socio-economic issues
contributing to unemployment in urban provinces.
2. Numerical Interpretation: Using the unemployment table provided, determine which
provinces experienced the largest increases between 2020 and 2022.
3. Frame the problem in your own words (2–3 paragraphs):
o What question are we trying to answer?
o Why is this important for government decision-making?
o What data sources might we need to investigate further?
4. Functional Specification Document: Prepare a short document that includes:
o Problem Statement – a concise definition of the problem to be addressed.
o Data Requirements – outline both structured data (e.g., official statistics, labour market
surveys) and unstructured data (e.g., news articles, social media insights).
o Risks and Limitations – discuss potential issues such as incomplete datasets, reporting
delays, and data bias.

Exercise 2 – Collecting Data (PA0102)
Skills: Sourcing data, extracting from systems, avoiding GIGO.
Tasks:
1. Download a structured dataset: South African Crime Stats CSV.
https://www.kaggle.com/datasets/harutyunagababyan/crime-stats-of-south-africa-2011-
2023
2. Download an unstructured dataset: News Category Dataset (JSON).
https://www.kaggle.com/datasets/rmisra/news-category-dataset
3. Extract data from a database (use the SQLite file provided by your trainer or create a small
sample table). Run a simple SELECT query to export results into CSV.
4. For each dataset, record in your specification document:
o Name of dataset.
o Source (URL/system).
o Type (structured/unstructured).
o File format.
o Limitations (e.g., incomplete, outdated, biased).

Exercise 3 – Pre-Processing & Data Cleaning (PA0103)
Skills: Handling missing data, outliers, text wrangling.
Tasks:
1. Structured data (Titanic CSV):
https://www.kaggle.com/datasets/heptapod/titanic
o Load into Pandas.
o Identify missing values in Age and Cabin. Decide whether to drop or impute them.
o Remove duplicates.
o Detect and treat outliers in Fare (hint: use a boxplot).
o Fix data types.
2. Unstructured data (News JSON):
https://www.kaggle.com/datasets/rmisra/news-category-dataset
o Load into Pandas or Python dictionaries.
o Remove duplicates.

o Convert text to lowercase.
o Remove punctuation and stopwords.
o Tokenize text into individual words.
3. Save cleaned versions as titanic_clean.csv and news_clean.json.
4. Write a short “Cleaning Report” summarising what you fixed.

Exercise 4 – Reproducible Code (PA0104)
Skills: Writing reusable scripts.
Tasks:
1. Create a Jupyter Notebook or .py script that:
o Imports raw Titanic dataset.
o Cleans it using the steps from Exercise 3.
o Saves cleaned dataset as titanic_cleaned.csv.
2. Write your code in functions.
3. Add clear comments explaining every block.
4. Run the script twice to confirm it always produces the same cleaned file.

Exercise 5 – Basic Programming & Algorithms (PA0201–PA0203)
Skills: Basic coding, math, algorithms.
Dataset: Iris Dataset CSV
https://archive.ics.uci.edu/ml/datasets/iris
Tasks:
1. Load dataset into Pandas.
2. Write Python code to calculate:
o Mean, median, variance of sepal length.
o Normalize petal_length between 0–1.
3. Write from scratch:
o A linear search to find all rows where species = "setosa".
o A bubble sort to sort by sepal_length.
4. Compare your search and sort times with built-in Pandas methods (.query(), .sort_values()).

Exercise 6 – Working with Software Packages (PA0204)
Skills: Python, SQL, BI tools, Spark.
Dataset: Global Superstore Dataset
https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
Tasks:
1. Python (Pandas): Load dataset. Group by region, sum sales.
2. SQL (SQLite/MySQL): Write queries to:
o Find top 5 products by sales.
o Calculate total profit by region.
3. Power BI/Tableau: Create a dashboard showing:
o Sales by region (map).
o Profit by category (bar chart).
4. PySpark: Load dataset into Spark DataFrame and run.**
