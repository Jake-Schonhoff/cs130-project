# Methodology

## Data Source(s)

- Downloaded the Food dataset (`food.csv`) from the [CORGIS Dataset Project](https://corgis-edu.github.io/corgis/csv/food/)
- The original nutritional data comes from the USDA Food Composition Database
- The dataset contains 7,083 food entries and 38 columns
- Research question: Is there a relationship between protein and fat content in different foods?

## Data Preparation/Cleaning

- Initially loaded the CSV file using `csv.reader()` before converting the dataset into a Pandas DataFrame using `pd.read_csv()`
- Reduced the dataset from 38 columns to four relevant columns: `Category`, `Description`, `Data.Protein`, and `Data.Fat.Total Lipid`
- Renamed `Data.Protein` to `Protein` and `Data.Fat.Total Lipid` to `Fat` to simplify the analysis
- Confirmed that both nutritional columns were stored as numerical values (`float64`)
- Checked for missing values, duplicate rows, and negative nutritional values in the four relevant columns and found none
- Examined unusually high protein and fat values and determined that they were reasonable based on the food descriptions
- Kept all 7,083 food entries without removing rows or replacing nutritional values
- Created a new column called `Protein_Group` to compare average fat content across four protein ranges

## Assumptions

- Assumed that protein and fat measurements represent grams per 100 grams of food based on USDA documentation
- Defined high-protein foods as those containing at least 20 grams of protein per 100 grams of food
- Defined low-fat foods as those containing no more than 5 grams of fat per 100 grams of food
- Divided foods into four protein ranges: 0 to under 10 grams, 10 to under 20 grams, 20 to under 30 grams, and 30 grams or more
- Treated zero values as valid nutritional measurements rather than missing data
- Treated each food entry the same when calculating averages and percentages

## Limitations

- The CORGIS documentation identifies protein and fat measurements in grams but does not explicitly specify the reference weight
- Comparing foods per 100 grams does not account for differences in typical serving sizes
- Dried foods and nutritional powders may contain more concentrated nutrients than fresh foods due to differences in water content
- The analysis only considers protein and total fat, excluding other nutrients that contribute to the overall nutritional value of foods
- The dataset does not account for how frequently people consume each food
- The correlation measures the linear relationship between protein and fat but it can not establish causation