**Titanic Dataset: Descriptive Analysis and Visualisation**
A self-contained exploratory analysis of the Titanic dataset, covering data exploration, descriptive statistics, missing-value analysis, and a set of visualisations. 
Dataset
Uses Seaborn's built-in Titanic dataset (891 rows, 15 columns), loaded directly with sns.load_dataset('titanic'). No external file is needed, so the notebook runs anywhere without a data download.
Requirements
Python 3.9 or newer, with pandas, numpy, seaborn, and matplotlib. All are included in a standard Anaconda install.
How to run
Open the notebook and run the cells in order from top to bottom. The dataset loads itself, so there is nothing to configure.
What the notebook does

**Import libraries and set display and plotting defaults.**

Load the data from Seaborn and preview the first rows.
Basic exploration: shape, column names, data types, and non-null counts.
Descriptive statistics for numerical and categorical columns, plus survival rate overall and broken down by gender and passenger class.
Missing values: a count-and-percentage table and a heatmap showing where data is missing.
Visualisations: seven charts, including survival counts, survival by gender and by class, age and fare distributions, a correlation heatmap, and a grouped survival rate by class and gender.
Key insights: a short written summary of the findings.

**Key findings**

About 38% of passengers survived. Survival was strongly tied to gender (roughly 74% for women against 19% for men) and to class, with first-class passengers surviving at the highest rate. Age and fare distributions differ visibly between survivors and non-survivors.
Notes
The age and deck columns contain the most missing values, which the missing-values section highlights. The analysis is descriptive only: it summarises and visualises patterns and does not fit any predictive model.
