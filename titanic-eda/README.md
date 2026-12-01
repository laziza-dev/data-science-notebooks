# Titanic Data Analysis & Feature Engineering
## Project Overview
This project performs an in-depth exploratory data analysis (EDA) and data cleaning process on the famous Titanic dataset. The primary objective is to identify key factors that influenced passenger survival rates, such as socio-economic class, age, and family size.

## Data Cleaning Process
To ensure high-quality analysis, several preprocessing steps were applied:

Dropping Irrelevant Columns: Removed features such as PassengerId, Name, Ticket, and Cabin which do not provide statistical value.

Handling Missing Values:

Missing Age values were filled using the median age grouped by passenger class to maintain data integrity.

Missing Embarked values were replaced with the most frequent category.

Categorical Encoding: Converted categorical labels into numerical formats to prepare the data for further statistical analysis.

## Feature Engineering
We derived a new feature from existing data to gain deeper insights:

FamilySize: Calculated as the sum of siblings/spouses and parents/children plus the passenger themselves. This helps visualize how traveling alone versus with a family impacted survival.

Key Insights
Based on the visualization and analysis, the following observations were made:

Socio-economic Status: There is a clear relationship between passenger class and survival probability, with higher-class passengers showing significantly better survival rates.

Gender Priority: Female passengers had a much higher survival probability across all classes, reflecting the historical "women and children first" protocol.

Age Impact: Children were prioritized during the evacuation, resulting in a higher survival rate compared to middle-aged adults.

Family Dynamics: Passengers traveling with small to medium-sized families generally had a better survival probability than those traveling in extremely large groups or completely alone.

## Conclusion
Through systematic data cleaning and visualization, we confirmed that class, gender, and family structure were the most critical determinants of survival on the Titanic. This structured approach highlights the ability to transform raw, messy data into meaningful business and statistical insights.
