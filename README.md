
# Clean-Transaction-Records
*A python pipeline that cleans transaction records,quarantine invalid records and validates the output into a csv file.*

---

## Project Details

This is Task 1 of my SWYNEX Data Analytics Internship. The first task involves data cleaning and data manipulation. 

---

## Summary

A python pipeline that cleans transaction records, quarantine invalid records and validates the output into a csv file. Cleaned 500+ transaction records, quarantined all the non-valid records along and calculated revenue for all valid non-returned records for a retail company.

---

## Delivarables

--- 'retail-sales-clean.csv' : includes all valid non returned records.

--- 'returned_df' : includes all returned (returned==1) records.

--- 'quality log' : includes quarantined rows.(missing unit_price values and invalid date)

---

## Dataset Used

* **Source:** [retail-sales-raw.csv](https://link-to-your-dataset.com) .
* **Size:** 525 rows × 8 columns
* **Format:** CSV

---

### Data Dictionary

| Column Name | Data Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `order_id` | String | Unique identifier for each transaction | `ORD-0073` |
| `order_date` | Date | Date of purchase (`YYYY-MM-DD`) | `2026-01-10` |
| `region` | String | fictional practice value | North region |
| `Category` | String | Category; fictional practice value | Office |
| `quantity` | Integer |	Quantity; fictional practice value | 4 |
| `unit_price` | Float | Price per item in RS | `250` |
| `unit_cost` | Float  | Unit cost; fictional practice value | 202.37 |
| `returned` | Integer | Return status (`0` = Kept, `1` = Returned) | `0` |

---

## Getting Started

1. Clone the repo and create a virtual environment.

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the cleaning notebook or script.

---

##Project Workflow

#### Step 1: Data discovering.

* There are total 525 records in the given dataset.

* shape of data: (525,8).

* There are total 8 columns, out of which 3 columns consists of numeric data.

* Initially, there are 10 null values and 25 duplicate records.

<img width="750" height="459" alt="Screenshot 2026-12-18 183247" src="https://github.com/user-attachments/assets/ea8662b0-a607-424f-bf0e-4f93b6e5333c" />


#### Step 2: Data Cleaning.

   1. Inspect duplicate values.

  * Number of records:525.
  * Number of rows after deduplication:500.
  * Total number of duplicate rows:25.

  2. Date parsing:Change the data type of date column.(from object to datetime.)

  * Initially, the date column was a object. 
  
  * Changed the type using pd.to_datetime(data['date'],format='%Y-%m-%d',errors='coerce').
  * Using errors='coerce' converts invalid dates to a null value.It handles invalid parsing 'coerce' sets errors to NaT.

  3. Trim category labels.

  Trimmed category labels using str.strip(), for data standardization.

  4. Handling null values.

  * Invalid dates: Now,after date parsing some columns with invalid date are now converted to a NaT (null values).

  * Total null date values:
  data['date'].isnull().sum()--> 10 null/ invalid dates.

  * Total null unit_prices:
  data['unit_price'].isnull().sum()--> 8 null/ missing values.

  * These values are stored as quarantine rows,keeping the raw data unchanged.

  * Created a quarantine_mask instead of deleting the values.

  <img width="672" height="322" alt="image" src="https://github.com/user-attachments/assets/dd76967e-71c3-4513-bed0-2f9db8c8c36c" />


#### Step 3:

 Calculated revenue for valid non returned rows:

 revenue=quantity*unit_price

```python
  returned_df = clean_df[clean_df['returned'] == 1].copy()

  clean_df=clean_df[clean_df['returned']==0].copy()

  clean_df['revenue']=clean_df['quantity']*clean_df['unit_price']
```

#### Step 4:

#### ROW RECONCILATION

* to prove that no rows were lost or double counted.

* to verify that total row count sums up all the non valid brackets

#### Rows(raw data)=Exact duplicated rows + quarantined rows + non valid rows(returned==1) + accepted rows

```python
if row_count!=total_reconciled:
   print(f"MISMATCH. Total rows in raw data {row_count} is not eqaul to Total reconciled rows {total_reconciled}.")

else:  
   print(f"MATCH. Total rows in raw data {row_count} is eqaul to Total reconciled rows {total_reconciled}.")
```

#### OUTPUT:

Total Rows:525.

Quarantined rows:17.

Number of duplicate rows:25.

Total clean rows:444.

MATCH. Total rows in raw data 525 is eqaul to Total reconciled rows 525.

---

## Tools used

| Tool | Purpose in this project |
|---|---|
| Python (pandas) | Data cleaning and data manipulation |
| Jupyter Notebook | Interactive development environment for the Python analysis |

---


