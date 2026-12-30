# Customer Shopping Behavior Analysis

An end-to-end retail data analytics project that uses Python, PostgreSQL, and Power BI to explore customer purchasing patterns, spending behaviour, product preferences, discounts, shipping choices, and subscription status.

## Project objective

Retail businesses need to understand what influences customer purchases and how different customer groups contribute to revenue. This project analyses 3,900 purchase records to answer practical business questions and turn the results into actionable recommendations.

**Key questions**
- How does revenue vary across customer demographics?
- Which customers use discounts but still spend above the average?
- Which products receive the highest average ratings?
- How do average purchase amounts differ by shipping type?
- How do subscribers and non-subscribers compare in spending and revenue?
- Which products are most discount-dependent?
- How can customers be segmented using previous purchase history?
- What are the top-selling products within each category?
- Are repeat buyers also subscribers?
- Which age groups contribute the most revenue?

## Tools and technologies

- **Python:** Pandas, Jupyter Notebook
- **SQL:** PostgreSQL
- **Database connectivity:** SQLAlchemy, psycopg2
- **Visualization:** Microsoft Power BI
- **Version control:** Git and GitHub

## Dataset

The source CSV contains **3,900 records and 18 columns**. It includes customer demographics, products, purchase amounts, product categories, seasons, review ratings, subscription status, shipping type, discounts, payment methods, and purchase history.

The `Review Rating` column contains 37 missing values. The notebook fills these using the median review rating within each product category.

## Project workflow

1. **Data loading and exploration (Python)**
   - Load the CSV with Pandas.
   - Inspect data types, summary statistics, and missing values.

2. **Data cleaning and feature engineering (Python)**
   - Impute missing review ratings with category-wise medians.
   - Standardize column names to `snake_case`.
   - Create an `age_group` feature.
   - Convert purchase-frequency labels into approximate day values in `purchase_frequency_days`.
   - Check for redundancy between discount and promo-code fields and remove `promo_code_used` from the analysis dataset.

3. **Database integration (PostgreSQL)**
   - Connect Python to PostgreSQL through SQLAlchemy.
   - Load the cleaned DataFrame into a table named `customer`.

4. **Business analysis (SQL)**
   - Run 10 queries using aggregation, filtering, subqueries, `CASE`, CTEs, and window functions.
   - Analyse revenue, ratings, discounts, shipping, subscriptions, customer segments, repeat buyers, and age groups.

5. **Dashboard and recommendations (Power BI)**
   - Explore the results through an interactive customer behaviour dashboard.
   - Use the findings to inform customer loyalty, subscription, discount, product positioning, and targeted marketing strategies.

## Repository contents

| File | Description |
|---|---|
| `customer_shopping_behavior.csv` | Raw customer shopping dataset |
| `Customer_Shopping_Behavior_Analysis.ipynb` | Python data cleaning, exploration, feature engineering, and database-loading notebook |
| `customer_behavior_sql_queries.sql` | SQL queries for the business questions |
| `customer_behavior_dashboard.pbix` | Power BI dashboard file |
| `Customer Shopping Behavior Analysis.pdf` | Project report |
| `Business Problem  Document.pdf` | Business problem statement |
| `Customer-Shopping-Behavior-Analysis.pptx` | Project presentation |

## Selected findings

The following values are from the SQL analysis included with the project:

- Male customers generated **$157,890** in revenue and female customers generated **$75,191**.
- Average purchase amount was **$60.48** for Express shipping and **$58.46** for Standard shipping.
- Subscribers generated **$62,645** in total revenue, compared with **$170,436** from non-subscribers.
- Average purchase amount was approximately **$59.49** for subscribers and **$59.87** for non-subscribers.
- The customer segmentation query classified customers as New, Returning, or Loyal using their previous-purchase count.

These are descriptive findings from this dataset; they do not establish that shipping, discounts, or subscriptions caused differences in spending.

## 📊 Power BI Dashboard

The project includes an interactive Power BI dashboard to analyze customer shopping patterns, revenue distribution, product preferences, and subscription behaviour.

### Dashboard Preview

![Customer Shopping Behavior Dashboard](./Customer%20Shopping%20Behavior%20Dashboard.png)

**Dashboard Features:**
- Total customers and average purchase amount.
- Customer subscription analysis.
- Revenue and sales by product category.
- Revenue distribution by age group.
- Interactive filters for gender, category, subscription status, and shipping type.

The complete interactive dashboard is available in the `powerbi` folder as a `.pbix` file.

## Business recommendations

- Test subscriber-only benefits and measure whether they improve retention and average order value.
- Reward repeat customers with loyalty benefits.
- Evaluate discount performance alongside revenue and profit margins.
- Feature highly rated and frequently purchased products in campaigns.
- Tailor marketing using observed customer and product patterns.

## How to run the project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Shopping-Behavior-Analysis.git
cd Customer-Shopping-Behavior-Analysis
```

Replace `YOUR-USERNAME` with your GitHub username and use the repository URL you create.

### 2. Install Python dependencies

```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

### 3. Run the notebook

Open `Customer_Shopping_Behavior_Analysis.ipynb` in Jupyter Notebook or Google Colab. Keep `customer_shopping_behavior.csv` in the same working directory, or update the CSV path in the notebook.

### 4. Configure PostgreSQL

- Install and start PostgreSQL.
- Create a database named `customer_behavior`.
- Update the connection settings in the notebook using your own local credentials.
- Run the notebook's PostgreSQL connection and data-loading section to create/replace the `customer` table.
- Open `customer_behavior_sql_queries.sql` in pgAdmin or another PostgreSQL client and execute the queries.

**Credential safety:** Do not commit database passwords, API keys, or other secrets. Use environment variables or a local `.env` file, and add `.env` to `.gitignore`.

### 5. Open the Power BI dashboard

Open `customer_behavior_dashboard.pbix` in Microsoft Power BI Desktop. If necessary, update the data source or database connection to match your local setup.

## Notes and limitations

- The SQL file uses PostgreSQL syntax (including `::numeric`).
- The segmentation thresholds are the rules defined in the SQL query; they are not a validated predictive customer-lifetime-value model.
- The dataset represents 3,900 purchase records. Customer-level conclusions should account for the fact that the data is transaction-oriented.
- The report/presentation should be checked against the SQL outputs before quoting findings. In particular, the gender-revenue narrative in the presentation conflicts with the SQL result.

## Project contribution and attribution

**Project analysis and portfolio presentation: Natasha Singla**  
Data Analytics | Python | SQL | Power BI


---

If you find this project useful, feel free to explore the notebook, SQL analysis, and Power BI dashboard.
