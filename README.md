# Amazon Product Analysis

## 📌 Project Objective

The objective of this project was to perform Exploratory Data Analysis (EDA) on an Amazon product dataset to identify trends in product categories, pricing, discounts, and customer engagement. The project demonstrates the complete data analysis workflow, including data cleaning, transformation, visualization, and business insight generation using Python and Pandas.

---

# 🧹 Data Cleaning

The following data cleaning steps were performed:

* Inspected the dataset using `df.info()`, `df.head()`, and `df.isnull().sum()`.
* Removed unnecessary columns such as product links, image links, user IDs, and review IDs.
* Converted `discounted_price` and `actual_price` from strings to numeric values by removing the ₹ symbol and commas.
* Converted `discount_percentage` from string format (e.g., `64%`) to numeric values.
* Converted the `rating` column to a numeric data type and handled invalid values.
* Cleaned the `rating_count` column by removing commas and converting it to integers.
* Removed rows containing invalid or missing values where necessary.
* Saved the cleaned dataset as `amazon_cleaned.csv` for further analysis.

---

# 📊 Exploratory Data Analysis (EDA)

## 1. Product Category Distribution

### Insight

* The dataset contains **1,463 products** after cleaning.
* The largest product subcategory is **USB Cables** under **Computers & Accessories**, with **231 products**.
* Smart Watches and Smartphones are the second and third largest product groups.
* The dataset is heavily focused on consumer electronics and computer accessories.

---

## 2. Price Savings Analysis

### Insight

* A new column named `discount_amount` was created by subtracting the discounted price from the actual price.
* **Sony Bravia** offers the highest monetary discount in the dataset.
* Customers save **₹61,910** on this product compared to its original listed price.
* Products with the highest monetary savings are generally premium electronic products.

---

## 3. Discount Analysis

### Insight

* Products in the dataset offer a wide range of discounts.
* Higher-priced products often provide larger monetary savings, even if their percentage discounts are not the highest.
* Monetary discount and percentage discount should be analyzed separately because they represent different aspects of pricing strategy.

---

## 4. Customer Rating Analysis

### Insight

* Product ratings were successfully converted into numerical values, enabling statistical analysis.
* Most products have ratings clustered around 4 stars, indicating generally positive customer feedback.

---

## 5. Correlation Analysis

### Objective

To determine whether products with higher discounts receive more customer reviews.

### Result

* Correlation between **Discount Percentage** and **Rating Count**:

**Correlation Coefficient = 0.012**

### Insight

* The correlation coefficient is extremely close to zero.
* This indicates **almost no linear relationship** between discount percentage and the number of customer reviews.
* Offering larger discounts alone does not appear to significantly increase customer engagement.
* Customer reviews are likely influenced by additional factors such as:

  * Brand reputation
  * Product quality
  * Product demand
  * Customer satisfaction
  * Marketing and visibility

---

# 📈 Visualizations

The project includes visualizations created using Matplotlib to support the analysis, including:

* Product category distribution
* Top discounted products
* Discount percentage distribution
* Scatter plot of Discount Percentage vs. Rating Count

These visualizations help identify pricing patterns and customer engagement trends.

---

# 💡 Key Findings

* The cleaned dataset contains **1,463 products**.
* USB Cables represent the largest product subcategory with **231 products**.
* Sony Bravia provides the highest monetary discount of **₹61,910**.
* Most products receive customer ratings around **4 stars**.
* There is **almost no correlation (0.012)** between discount percentage and customer review count.
* Larger discounts do not necessarily result in more customer engagement.

---

# 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook (VS Code)

---

# 📚 Skills Demonstrated

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis (EDA)
* Data Visualization
* Feature Engineering
* Correlation Analysis
* Business Insight Generation

---

# 🚀 Future Improvements

* Build an interactive Power BI dashboard using the cleaned dataset.
* Perform sentiment analysis on customer reviews.
* Analyze pricing strategies across major brands.
* Create category-wise KPI dashboards.
* Develop predictive models to estimate product ratings based on pricing and discounts.
