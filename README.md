# Zomato Restaurant Data: Exploratory Data Analysis

A guided project that uses Python to explore restaurant ratings, customer votes, cost, online ordering and table booking in a Zomato dataset.

## Dataset

`zomato_data.csv`: 148 records, 7 columns

| Column (original) | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Online ordering (Yes/No) |
| `Book_Table` | Table booking (Yes/No) |
| `Rate` | Rating, stored as text (e.g. `4.1/5`) |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two people |
| `Listed_In(Type)` | Restaurant type: Buffet, Cafes, Dining, other |

## Tools

Python, Pandas, Matplotlib, Seaborn (NumPy is also imported)

## Workflow

1. **Data inspection:** `head()`, `shape`, `info()`, `describe()`
2. **Data cleaning and preparation:**
   - Converted `Rate` from text to float
   - Converted column names to lowercase
   - Renamed `approx_cost(for two people)` to `approx_cost`
   - Checked for missing values (none found)
3. **Analysis:** grouping, aggregation, value counts, top-N selection and a pivot table
4. **Visualization:** pie chart, horizontal bar chart, scatter plot, count plot, histogram, box plot and heatmap

## Business Questions and Key Findings

### 1. How many customer votes has each restaurant type received?

| Type | Total Votes |
|---|---:|
| Dining | 20,363 |
| other | 9,367 |
| Cafes | 6,434 |
| Buffet | 3,028 |

### 2. How many restaurants offer table booking?

Only **8 of 148 records (5.4%)** offer table booking; 140 (94.6%) do not.

### 3. Which five entries have the highest number of votes?

| Restaurant | Votes |
|---|---:|
| Empire Restaurant | 4,884 |
| Meghana Foods | 4,401 |
| Onesta | 2,556 |
| Onesta | 2,556 |
| Kabab Magic | 1,720 |

*Onesta appears twice in the top-five records, so the list has four unique restaurant names.*

### 4. Is there a relationship between ratings and votes?

In the scatter plot, the highest vote counts belong to restaurants rated above 4.0. Many highly rated restaurants still have few votes. No correlation coefficient was calculated.

### 5 and 8. Which restaurant types have the highest average rating and cost for two?

| Type | Average Rating | Average Cost for Two |
|---|---:|---:|
| other | 3.91 | 668.75 |
| Buffet | 3.84 | **671.43** |
| Cafes | 3.77 | 545.65 |
| Dining | 3.57 | 357.27 |

**other** has the highest average rating. **Buffet** has the highest average cost for two, narrowly ahead of **other**.

### 6. Which restaurant type is most common?

**Dining** leads with **110 of 148 records**. The original notebook question asks where most customers order from; this count plot measures restaurant records, not customer orders.

### 7. What rating do restaurants most commonly receive?

The most frequent rating is **3.8** (19 records). In the 10-bin histogram, the tallest bin is approximately **3.8 to 4.0**.

### 9. Which order mode gets better ratings: online or offline?

Restaurants with online ordering show a higher median rating in the box plot (about **3.9**) than those without it (about **3.4**). This is a descriptive comparison and does not show that online ordering causes higher ratings.

### 10. Which restaurant types have more offline-ordering records?

"Offline" refers to `online_order = No`.

| Type | Offline (No) | Online (Yes) |
|---|---:|---:|
| Buffet | 3 | 4 |
| Cafes | 8 | 15 |
| Dining | **77** | 33 |
| other | 2 | 6 |

**Dining** has the most offline-ordering records and is the only type where they outnumber online ones.
