# ☕ Coffee Sales Analysis

This project focuses on analyzing coffee sales data from vending machines. The process involves data cleaning, processing, and visualization to identify sales trends and consumer behavior patterns.

## 📅 Dataset Overview

The dataset consists of real transaction records from coffee vending machines, covering the period from **March 2024 to the present**.

### Features (Columns):
The dataset includes the following variables:
* `date`: Date of the coffee purchase.
* `datetime`: Exact date and time of the transaction.
* `cash_type`: Payment method (Cash / Card).
* `card`: Card number (if paid by card).
* `money`: Price of the product (in Ukrainian hryvnias).
* `coffee_name`: Name of the selected coffee beverage.

## 🛠 Tech Stack

This project is developed using **Python** on Jupyter Notebook / Google Colab, utilizing the following libraries:

* **[Pandas](https://pandas.pydata.org/):** For data manipulation, dataframe management, and analysis.
* **[Matplotlib](https://matplotlib.org/):** For creating basic static, animated, and interactive visualizations.
* **[Seaborn](https://seaborn.pydata.org/):** For making attractive and informative statistical graphics.
* **Numpy:** For numerical computations.

## 🚀 How to Run

1.  Ensure you have Python installed along with the required libraries:
    ```bash
    pip install pandas matplotlib seaborn numpy
    ```
2.  Open the `coffee.ipynb` file using Jupyter Notebook, VS Code, or Google Colab.
3.  Run the code cells sequentially to view the analysis results.

## 📊 Key Analysis Examples
* **Monthly Sales Trends:** Analyzing the total sales performance over different months.
* **Best-Selling Products:** Identifying the most popular coffee menus.
* **Payment Method Distribution:** Comparing the usage of Cash vs. Card.
* **Peak Hours Analysis:** Determining the busiest times of the day for coffee sales.

