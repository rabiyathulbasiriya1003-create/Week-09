##  Project Overview

The House Sales Data Analysis project focuses on understanding, cleaning, and analyzing real-estate data using Python. It uses the King County House Sales Dataset to explore house prices, property characteristics, renovation details, and geographical information.

The main goal is to perform Exploratory Data Analysis (EDA), handle data quality issues, create meaningful features, and identify potential outliers.

##  Objectives

- Understand the structure of the dataset.
- Identify missing values and duplicate records.
- Perform data cleaning and preprocessing.
- Convert date columns into datetime format.
- Create new features using existing data.
- Calculate price per square foot.
- Detect potential outliers using the IQR method.
- Export the cleaned dataset into a CSV file.

## Dataset Information

**Dataset Name:** King County House Sales Dataset

**File Format:** CSV

**Number of Records:** 10 Sample Records

**Number of Columns:** 20

### Dataset Features

| Column | Description |
|---|---|
| date | Date of property sale |
| price | House selling price |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| sqft_living | Living area |
| sqft_lot | Total land area |
| grade | Property quality grade |
| condition | Property condition |
| yr_built | Construction year |
| yr_renovated | Renovation year |
| waterfront | Waterfront availability |
| lat | Latitude |
| long | Longitude |

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

##  Project Workflow

### 1. Data Collection
- Load the King County House Sales dataset.
- Understand the dataset structure.
- Display the first and last records.
- Check rows, columns, and data types.

### 2. Exploratory Data Analysis (EDA)
- Use head() and tail().
- Analyze dataset information using info().
- Generate statistical summaries using describe().
- Check missing values.
- Identify duplicate records.

### 3. Data Cleaning
- Remove duplicate records.
- Convert date into datetime format.
- Convert numerical columns into appropriate data types.
- Handle missing values in important columns.
- Remove invalid price and area values.

### 4. Feature Engineering

Create the following new columns:

- sale_year
- sale_month
- property_age
- is_renovated
- years_since_renovation
- price_per_sqft_living
- price_per_sqft_lot

### 5. Outlier Detection

Use the Interquartile Range (IQR) method to identify potential outliers in house prices.

**Formula:**

IQR = Q3 - Q1

Lower Bound = Q1 - 1.5 × IQR

Upper Bound = Q3 + 1.5 × IQR

### 6. Data Export

Save the cleaned dataset into a new CSV file for further analysis.

##  Expected Outcomes

- Understand house sales data.
- Identify data quality issues.
- Prepare a cleaned dataset.
- Generate meaningful property features.
- Identify potential price outliers.
- Prepare data for further visualization and analysis.

##  Project Structure

```text
House-Sales-Data-Analysis/
│
├── Week_09_DV.ipynb
├── week_09_dv.py
├── king_county_house_sales_sample.csv
├── House_Sales_Data_Cleaned_Week_09.csv
└── README.md
```

##  How to Run the Project

Step 1: Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

Step 2: Upload the CSV dataset.

Step 3: Open the Python file or Jupyter Notebook.

Step 4: Run the code step by step.

Step 5: View the cleaned dataset and generated output.

 Output

The final cleaned dataset is saved as:

`House_Sales_Data_Cleaned_Week_09.csv`

siting My Project!**
