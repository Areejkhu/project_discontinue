📊 Product Performance Analytics – Data-Driven Decision Intelligence
📌 Project Overview
This project analyzes customer transaction and review data to evaluate product performance and provide actionable business insights. Instead of relying on intuition or raw sales numbers alone, the analysis transforms operational data into decision intelligence using a structured scoring model.
The goal of the project is to help businesses answer critical questions such as:
Which products are truly valuable to the business?
Which items generate revenue but damage customer satisfaction?
Which products should be promoted, redesigned, or discontinued?

🎯 Business Problem
Most e-commerce businesses evaluate products purely on sales revenue. However:
High revenue does not always mean high customer satisfaction
Some products sell well but receive poor reviews
Other products have great reviews but low visibility
This project builds a systematic framework to evaluate products using multiple performance dimensions, not just revenue.

🧠 Analytical Approach
The analysis follows these key steps:
1. Data Aggregation
Transaction-level data was aggregated to product-level metrics:
Total Revenue per product
Number of purchases
Average customer rating
This allowed each product to be treated as an independent business unit.
2. Data Cleaning & Validation
To ensure reliable insights:
Missing ratings were replaced with the overall average rating
Products with very low review volume were flagged as low-confidence
Extreme or incomplete records were handled appropriately
This step prevents misleading conclusions based on sparse data.
3. Revenue Efficiency Analysis
A new metric was introduced:
Revenue Per Purchase = Total Revenue / Purchase Count
This helped identify:
Expensive products with low demand
Cheap products selling in high volume
Items that appear profitable but are inefficient
4. Metric Normalization
Since revenue, ratings, and purchase counts exist on different scales, all metrics were normalized between 0 and 1 using Min-Max scaling.
This made it possible to compare them fairly and combine them into a single score.

🏆 Product Health Score Model
A custom Product Health Score was developed to evaluate overall performance.
Formula:
Health Score =
0.40 × Customer Rating +
0.35 × Revenue Performance +
0.25 × Purchase Frequency

Rationale:
Ratings (40%) – Most important: reflects brand reputation
Revenue (35%) – Measures financial importance
Purchase Count (25%) – Captures consistency of demand
This weighting system creates a balanced and defensible evaluation framework.

📉 Strategic Segmentation
Using the Health Score and visualization analysis, products were divided into four strategic categories:
🔹 High Revenue + High Rating – “Stars”
Best-performing products
Should be protected and promoted
🔹 High Revenue + Low Rating – “Risk Products”
Generate money but harm brand image
Require urgent redesign or improvement
🔹 Low Revenue + High Rating – “Growth Opportunities”
Customers like them
Need better marketing or visibility
🔹 Low Revenue + Low Rating – “Discontinue”
Provide little financial or reputational value
Strong candidates for removal

📊 Key Insights
From the analysis, the following conclusions were drawn:
Several products generate significant revenue while maintaining poor customer ratings, representing long-term brand risk.
A subset of products deliver both low revenue and low satisfaction, making them ideal candidates for discontinuation.
Some highly rated products show weak sales, indicating potential for growth through better promotion and positioning.
The Product Health Score effectively highlights items that deserve strategic attention rather than simple sales-based ranking.

📈 Visualization – Product Performance Matrix
A performance matrix was built plotting:
X-axis: Average Rating
Y-axis: Total Revenue
This visualization clearly identifies:
Products to scale
Products to fix
Products to eliminate
It serves as a powerful decision-making tool for product managers.

🛠 Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook

📂 Project Outputs
The project generates:
A ranked list of all products by Health Score
A “Kill List” of low-performing products
Visual performance matrix
Exportable CSV files for business use
Example output file:
kill_list_products.csv

🚀 Business Impact
This project enables businesses to:
Reduce inventory waste
Improve customer satisfaction
Focus resources on high-value products
Make data-driven catalog decisions
Instead of guessing what to sell, the company can now rely on quantified, repeatable analytics.

🔮 Future Improvements

Possible extensions to this project include:
Incorporating profit margins instead of revenue alone
Sentiment analysis on text reviews
Time-series trend analysis
Predictive modeling for future product performance

📌 How to Run This Project
Install dependencies:

Create a requirements.txt file with:

pandas
numpy
matplotlib
scikit-learn
kagglehub


Then run:

pip install -r requirements.txt


Open and execute the Jupyter Notebook to reproduce the analysis.

👩‍💻 Author
This project was developed as part of a data analytics portfolio to demonstrate skills in:
Business analytics
Data-driven decision making

Python data processing

Strategic thinking
