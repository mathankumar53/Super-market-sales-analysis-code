# Super-market-sales-analysis-code
A simple data science project that analyzes supermarket sales data using Python, Pandas, and Matplotlib. The project calculates total sales by branch and visualizes the results with a bar chart
import pandas as pd
import matplotlib.pyplot as plt

data = pd.read_csv("supermarket_sales.csv")

sales_by_branch = data.groupby("Branch")["Total"].sum()

sales_by_branch.plot(kind="bar")

plt.title("Supermarket Sales by Branch")
plt.xlabel("Branch")
plt.ylabel("Total Sales")

plt.show()
