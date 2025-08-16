## Data Cleaning and Preprocessing
```python
import pandas as pd

# Load the dataset
df = pd.read_csv("datasets/tree_ring.csv")

# Preview first few rows
print(df.head())

# Check basic info
print(df.info())

# Check summary statistics
print(df.describe())

# Count missing values per column
print(df.isnull().sum())

# Percentage of missing values
print((df.isnull().mean()*100).round(2))

# Drop rows where all values are missing
df = df.dropna(how="all")

# Fill numeric columns with median
df = df.fillna(df.median(numeric_only=True))

# Fill categorical columns with mode
for col in df.select_dtypes(include="object").columns:
    df[col].fillna(df[col].mode()[0],inplace=True)

# Convert date column (if present)
if "date" in df.columns:
    df["date"] = pd.to_datetime(df["date"],errors="coerce")

# Convert numeric columns that were stored as text
for col in df.columns:
    if df[col].dtype == "object":
        try:
            df[col] = pd.to_numeric(df[col])
        except:
            pass

# Check for duplicates
print("Duplicates:",df.duplicated().sum())

# Drop duplicates
df = df.drop_duplicates()

# Make all column names lowercase and replace spaces with underscores
df.columns = df.columns.str.strip().str.lower().str.replace(" ","_")

# Save the cleaned data
df.to_csv("datasets/tree_ring_cleaned.csv")
print("Saved Sucessfully")
```