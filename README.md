# data-integration-project-final

# B142 Data Integration — US Adult Obesity vs State Population

This is my final project for the Data Integration module. I used Apache Spark on
Databricks to put together two official US government datasets and compare the
adult obesity with the population of each state. I picked this topic because I am
interested in health.

## Datasets
- CDC — U.S. Chronic Disease Indicators (adult obesity by state)
- US Census — NST-EST2024 state population estimates

Both are official public datasets from the US government.

## What I did (ETL)
1. Extract — I loaded the two CSV files from a volume with `read_files`.
2. Transform — I cleaned the CDC table. I kept only the Overall total and the
   Crude Prevalence type, so I don't count a state two times. Then I cast the year
   and the percentage to numbers. For the population file I kept only the states.
3. Load — I joined the two tables by the state name for the year 2022. Then I
   ranked the states and estimated how many adults are affected in each one.
4. At the end I saved the result in Parquet and read it again to check it.

## Results
- West Virginia has the highest adult obesity, around 41%.
- California and Texas have the most people affected, around 10 to 11 million each.

## How to open
Download `Project (1).dbc` and import it in Databricks (Workspace → Import → File).
