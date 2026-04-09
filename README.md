# 📚 Books Sales — Exploratory Data Analysis (EDA)

> A complete Python EDA project analyzing 1,070 books across sales, ratings, authors, publishers, and genres.

---

## 📌 Project Overview

This project performs end-to-end exploratory data analysis on a books dataset (`Books_Data_Clean.csv`). The goal is to uncover patterns in book sales, author performance, genre distribution, and publisher revenue using Python data analysis and visualization libraries.

---

## 📂 Dataset

| Property | Value |
|---|---|
| Source file | `Books_Data_Clean.csv` |
| Raw records | 1,070 rows |
| Final clean records | 988 rows |
| Total columns | 15 |

**Key columns:**

- `Publishing Year` — year the book was published
- `Book Name` — title of the book
- `Author` — author name(s)
- `language_code` — language of publication
- `Author_Rating` — author experience level (Novice / Intermediate / Excellent / Famous)
- `Book_average_rating` — average reader rating
- `Book_ratings_count` — total number of ratings received
- `genre` — fiction / nonfiction / children
- `gross sales` — total revenue generated
- `publisher revenue` — revenue earned by publisher
- `sale price` — book price
- `sales rank` — overall sales ranking
- `Publisher` — publishing company
- `units sold` — total units sold

---

## 🛠️ Tools & Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## 🧹 Data Cleaning Steps

1. Loaded dataset and inspected shape, dtypes, and null values with `df.info()` and `df.isna().sum()`
2. Dropped rows with missing `Book Name` values (`dropna(subset='Book Name')`)
3. Converted `Publishing Year` from `float64` to `int64`
4. Filtered out invalid publishing years (`Publishing Year > 1900`)
5. Filled missing `language_code` values with the column mode
6. Final dataset: **988 clean records**, zero null values

---

## 📊 Analysis Sections

### 1. Books Sold Over Years
Grouped `units sold` by `Publishing Year` to observe long-term trends.

> **Insight:** Book sales grew steadily from the 1900s, with a dramatic spike from the 1980s onward, peaking around 2005–2010.

---

### 2. Sales Over Years
Grouped `gross sales` by `Publishing Year`.

> **Insight:** Revenue trend mirrors units sold, confirming increased commercialization of publishing in the modern era.

---

### 3. Top 5 Years by Book Ratings Count
Identified years with the highest aggregate reader engagement.

> **Insight:** 2012 had the highest total rating count (~6M), suggesting peak reader activity in the early 2010s.

---

### 4. Top 10 Books — Sales, Revenue, Units & Ratings

| Book Name | Gross Sales | Publisher Revenue | Units Sold | Ratings Count |
|---|---|---|---|---|
| Go Set a Watchman | $47,795 | $28,677 | 5,500 | 138,669 |
| When You Are Engulfed in Flames | $41,250 | $24,750 | 5,500 | 150,898 |
| Daughter of Smoke & Bone | $37,953 | $22,772 | 4,750 | 198,283 |
| Beowulf | $34,160 | $20,496 | 7,000 | 155,903 |
| The Power of Habit | $27,492 | $16,495 | 3,933 | 155,977 |

> **Insight:** Beowulf leads in units sold (7,000) despite not having the highest gross sales — suggesting a lower sale price. "Go Set a Watchman" generates the most revenue overall.

---

### 5. Top 10 Authors — Books, Units Sold, Gross Sales & Avg Sales Rank

| Author | Num of Books | Units Sold | Gross Sales | Avg Sales Rank |
|---|---|---|---|---|
| Harper Lee | 1 | 5,500 | $47,795 | 3.0 |
| Stephen King | 29 | 278,322 | $43,323 | 558.1 |
| David Sedaris | 3 | 15,193 | $42,323 | 340.0 |
| Charlaine Harris | 10 | 47,249 | $39,453 | 322.3 |
| Colleen Hoover | 6 | 123,415 | $29,706 | 525.8 |

> **Insight:** Harper Lee achieves the highest gross sales with a single book — quality over quantity. Stephen King dominates in volume (29 books, 278K units sold).

---

### 6. Books Distribution by Language

| Language | Count |
|---|---|
| English | 979 |
| French | 4 |
| Spanish | 2 |
| Arabic | 2 |
| Dutch | 1 |

> **Insight:** ~99% of books are in English. Major opportunity exists for publishers targeting non-English markets.

---

### 7. Author Type Performance (Novice / Intermediate / Excellent / Famous)

> **Insight:** "Intermediate" authors dominate across all metrics — number of books, quantity sold, and gross sales — indicating they are the backbone of the publishing industry, not the famous few.

---

### 8. Relationship Between Rating & Sales

Used `sns.regplot()` to explore correlation between `Book_average_rating` and both `gross sales` and `units sold`.

> **Insight:** Very weak positive correlation. A high rating does not guarantee high sales — marketing, author visibility, and publisher backing matter more.

---

### 9. Genre Analysis

| Genre | Num of Books | Total Quantity | Total Gross Sales |
|---|---|---|---|
| fiction | 813 | 7,876,524 | $1,579,166 |
| nonfiction | 160 | 1,570,659 | $204,904 |
| children | 15 | 298,118 | $13,902 |

> **Insight:** Fiction dominates across all metrics. Children's books, despite low count, show strong units sold relative to their small catalog size.

---

### 10. Publisher Analysis

| Publisher | Num of Books | Total Revenue | Avg Book Rating |
|---|---|---|---|
| Amazon Digital Services, Inc. | 561 | $141,768 | 4.01 |
| Random House LLC | 113 | $174,956 | 3.98 |
| Penguin Group (USA) LLC | 93 | $191,581 | 4.04 |
| HarperCollins Publishers | 63 | $121,770 | 4.01 |

> **Insight:** While Amazon Digital Services has the most books (561), Penguin Group generates the highest total revenue ($191K) with far fewer books — indicating higher value per title.

---

## 📁 Project Structure
