#Customer Personality Analysis
I would like to learn grow in Data Analytics. Now I am starting with spread sheet data analysis with the help of kaggle sample dataset.

TECHNICAL STACK:
-Python
-NumPy
-pandas
-matplotlib
-seaborn


Customer Personality Analysis (ICA): Problem Brief

1. Stakeholder
The Marketing Manager of ICA, a retail company that sells food products such as meat, fish, fruits and sweets through three channels: website, catalogue and physical stores.
2. Problem Statement
The Marketing Manager wants to understand which Income - group customers spend the most on non-vegetarian products (meat and fish) and which purchasing channels those customers use most. The analysis looks at how annual household income relates to spending on meat and fish and to the use of each channel. The results will help ICA decide which customer groups to target and which channel to focus on.
3. Dataset Review
The dataset (Marketing Campaign.csv) has 2,240 rows and 29 original columns on customer demographics, income, family composition, product spending and purchasing behaviour. Wine and gold products are excluded because ICA does not sell them.
Dataset:

https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis/discussion

We have coosen the dataste from kaggle. Here we would are focusing on the below problem

How the Income affects the meat products(meat and fish) products for the past 2 years.
Columns used:
●	Income: annual household income
●	MntMeatProducts, MntFishProducts: amount spent on meat and fish in the last two years
●	NumWebPurchases,NumCatalogPurchases,NumStorePurchases: number of purchases in each channel (counts, not amounts spent)
●	NumWebVisitsMonth: number of website visits per month
Prior to performing the analysis, data quality checks were conducted using Python to clean the dataset. Records with irregularities were excluded, specifically 182 duplicate entries, 1 extreme income outlier (666,666). Following these adjustments, a total of 2,057 rows remained for analysis. Additionally, 24 missing income values will be added based on the mean/median value.
5. Question of Interest
How does annual household income influence spending on meat and fish products, and which purchasing channels do customers at different income levels use most?
6. Two Patterns
Pattern 1: Income and Meat_Fish_Spend. Compare average meat and fish spend across the income groups to see whether customers with higher incomes spend more on these products.
●	Meat_Fish_Spend = MntMeatProducts + MntFishProducts
●	Income_Group: four equal-sized groups, from lowest to highest income
Pattern 2: Income and channel use. Compare each channel's share of purchases across the income groups. Because the data counts purchases and not money spent, the channels are compared by how often they are used.

6.Select Indicators and Metrics
We use below indicators; each tied to one of the two patterns. Channel share means the purchases in one channel divided by the group's total purchases in the three channels.

Indicator	Column or calculation	Metrics	Pattern
Customer Income	Income, Grouped as Income_Group	Four equal sized groups	1 and 2
Meat and fish spending	Meat_Fish_Spend	Average and Median per Income Group - Box plot	1
Link between Income and spending	Income and Meat_Fish_Spend	Scatter plot	1
Channel use	NumWebPurchases, NumCatalogPurchases,NumStorePurchases	Share of purchases per channel (%) for each income group - StackedBarChart	2


7. Technical Approach: How We Will Analyse the Data
We use Python (pandas) for cleaning and analysis, and matplotlib and seaborn for charts, with basic code and simple statistics.
1.	Check and clean the data in Python (remove duplicates, missing and extreme values).
2.	Create the columns Meat_Fish_Spend and Income_Group.
3.	Analyse the data with pandas (averages, medians, shares and correlation).
4.	Draw the charts with matplotlib and seaborn and write up the results.
5.	Dashboard representation of the result using PowerBI.
Pattern 1: Income and meat and fish spending
●	Split customers into four income groups.
●	Calculate the average and median for meat and fish spend for each group.
●	Draw a scatter plot of income against meat and fish spend and calculate the Spearman correlation to measure how strongly the two move together.
Pattern 2: Income and channel use
●	For each income group, calculate the percentage of its purchases made on the web, by catalogue and in store.
Communication findings: We will present our findings in a Colab notebook and powerBI dashboard for the Marketing Manager of ICA.



