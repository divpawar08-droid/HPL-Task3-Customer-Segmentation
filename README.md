# HPL Task 3 – Customer Segmentation using K-Means

## Objective

Implement the K-Means clustering algorithm on a retail transaction dataset to segment customers into meaningful groups. The optimal number of clusters was determined using the Elbow Method.

## Dataset

Online Retail Transaction Dataset

The dataset contains retail transaction information such as invoice details, product information, quantity, price, and customer IDs.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Data Preparation

The following data preparation steps were performed:

- Handled missing Customer IDs
- Removed cancelled transactions
- Removed invalid quantities and prices
- Converted invoice dates into datetime format
- Calculated customer-level Recency, Frequency, and Monetary features
- Standardized the features using StandardScaler

## Customer Segmentation

Customers were segmented using the **K-Means clustering algorithm**.

The **Elbow Method** was used to determine the optimal number of clusters. Based on the analysis, **K = 3** was selected.

## Features Used

- Recency
- Frequency
- Monetary Value

## Visualization

Customer segments were visualized using a scatter plot based on purchase frequency and monetary value.

## Project File

`HPL_Task3_Customer_Segmentation.ipynb`

## Conclusion

The K-Means clustering algorithm successfully segmented retail customers into three groups based on their purchasing behavior. The segmentation helps identify customers with different levels of purchasing frequency, spending value, and recency.
