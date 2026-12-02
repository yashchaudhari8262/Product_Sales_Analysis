# Product Sales Analysis

Exploratory data analysis of an electronics product-rating dataset with about 1.29 million records (1999-2018), done in Python. The project finds the best and worst years, months, brands and categories, and uses the number of customer ratings as a proxy for sales volume.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Tools and Libraries](#tools-and-libraries)
- [Methodology](#methodology)
- [Visualizations](#visualizations)
- [Key Findings](#key-findings)
- [Business Insights](#business-insights)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Repository Files](#repository-files)
- [How to Run](#how-to-run)
- [Author](#author)

## Project Overview

Electronics is a fast-changing market, and companies need to know when, where and through which brands their products sell the most. This project studies customer rating records for 9,560 electronics products, 50 brands and 10 product categories to answer questions such as:

- Which year and which month had the highest sales activity?
- Which brands and categories sell the most, and which sell the least?
- How has brand leadership changed from year to year?
- How satisfied are customers overall?

The dataset has no price or quantity column, so the number of ratings is used as a proxy for sales volume. A higher rating count for a brand, category or period means more purchases and customer activity.

## Objectives

- Understand the structure and quality of the dataset
- Clean the data and create year and month fields from the timestamp
- Analyse the distribution of customer ratings
- Find the best year and best month for sales
- Find the best-selling and least-selling brands, overall and for each year from 2015 to 2018
- Find the best-selling and least-selling product categories
- Show brand and category share using percentage charts
- Summarise the findings and give business insights

## Dataset

File: `electronics.csv` (1,292,954 rows, 10 columns, no duplicate rows)

| Column | Description |
|---|---|
| item_id | Product ID (9,560 unique) |
| user_id | Customer ID (1,157,633 unique) |
| rating | Customer rating from 1.0 to 5.0 |
| timestamp | Date of the rating (1999-06-13 to 2018-10-01) |
| model_attr | Attribute of the product model (3 unique values) |
| category | Product category (10 unique) |
| brand | Brand name (50 unique, about 74% missing) |
| year | Year of the rating |
| user_attr | User attribute (3 unique values, about 87% missing) |
| split | Data split indicator (values 0, 1, 2) |

## Tools and Libraries

- Python
- Pandas and NumPy for data handling
- Matplotlib and Seaborn for visualization
- Google Colab / Jupyter Notebook

## Methodology

1. **Load the data:** read the CSV with Pandas (`on_bad_lines="skip"` to avoid malformed lines).
2. **Inspect the data:** used `head()`, `tail()`, `shape`, `info()`, `describe()` and `nunique()` to understand columns, data types and value ranges.
3. **Prepare dates:** converted `timestamp` to datetime and created `year` and `month` columns.
4. **Check quality:** found no duplicates, and found missing values in `brand` and `user_attr`.
5. **Handle missing values:** kept missing brands as NaN (not converted to text) so they are excluded from brand-wise results instead of appearing as a fake "nan" brand.
6. **Analyse:** grouped the data by rating, year, month, brand and category using `groupby()` and counted ratings.
7. **Visualize:** plotted count plots, bar charts and pie charts for each question.
8. **Conclude:** wrote the findings and business insights.

## Visualizations

| Chart | Type | What it shows |
|---|---|---|
| Rating distribution | Count plot | Number of ratings for each value from 1 to 5 |
| Ratings per year | Bar chart | Sales trend from 1999 to 2018 |
| Top 10 brands in 2015, 2016, 2017, 2018 | Bar charts | Leading brand in each year |
| Ratings per month | Bar chart | Best and weakest months |
| Top 10 brands overall | Bar chart | Best-selling brands |
| Top and bottom categories | Bar charts | Best- and least-selling categories |
| Least-selling brands | Bar chart | Brands with the lowest volume |
| Category share (top 5) | Pie chart | Percentage share of the five largest categories |
| Brand share (top 5) | Pie chart | Percentage share of the five largest brands |

## Key Findings

- **Customer satisfaction:** ratings are strongly positive. 5-star ratings are the largest group by far (about 750,000 of 1.29 million), and the average rating is about 4.05.
- **Best year:** 2015 (about 320,000 ratings), followed closely by 2016. Volume grew sharply after 2012. The data ends in October 2018, so 2018 is a partial year.
- **Best month:** January (about 141,000 ratings across all years), followed by December. October is the weakest month.
- **Top brands overall:** Bose and Logitech lead with almost equal volume, followed by Sony, Mpow and EldHus.
- **Brand share (top 5):** Bose 25.91%, Logitech 25.89%, Sony 18.05%, Mpow 15.49%, EldHus 14.66%.
- **Top brand by year:** 2015 Mpow, 2016 EldHus, 2017 Etre Jeune, 2018 LSS.
- **Least-selling brands:** include Koolertron and DURAGADGET.
- **Category share (top 5):** Headphones 30.53%, Computers & Accessories 27.44%, Camera & Photo 16.36%, Accessories & Supplies 13.48%, Portable Audio & Video 12.18%.
- **Least-selling categories:** Security & Surveillance, followed by Wearable Technology.

The brand and category percentages are shares among the top 5 only, not among all brands or categories.

## Business Insights

- Stock more headphones and computer accessories, since they are the top categories.
- Plan promotions and inventory ahead of December and January, the strongest months.
- Watch fast-changing brands such as Mpow, EldHus and Etre Jeune, which led in different years.
- Customer feedback is highly positive, so maintaining product quality is key to keeping that.

## Limitations

- The number of ratings is only a proxy for sales. Price, quantity and revenue are not available.
- About 74% of records have no brand, so brand results cover only about a quarter of the data.
- `user_attr` is mostly empty, so no user-level analysis was done.
- 2018 is an incomplete year, so comparisons with 2018 should be made carefully.

## Future Improvements

- Add price and quantity data to measure real revenue
- Build an interactive dashboard (for example in Power BI)
- Predict rating trends or demand with machine learning
- Analyse customer behaviour by category and brand over time

## Repository Files

| File | Description |
|---|---|
| `Product_Sales_Analysis.ipynb` | Jupyter Notebook with code, analysis and visualizations |
| `Product_Sales_Analysis.html` | HTML export of the notebook |
| `electronics.csv` | Original dataset |
| `README.md` | Project description (this file) |

## How to Run

1. Clone the repository or download the files.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
3. Place `electronics.csv` in the same folder as the notebook, or update the file path in the data-loading cell.
4. Open `Product_Sales_Analysis.ipynb` in Jupyter Notebook or Google Colab and run all cells.

## Author

**Yash Chaudhari**

- LinkedIn: [linkedin.com/in/yash-chaudhari-078b41375](https://www.linkedin.com/in/yash-chaudhari-078b41375)
- GitHub: [github.com/yashchaudhari8262](https://github.com/yashchaudhari8262)
