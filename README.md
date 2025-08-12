# **Online Retail Data Clustering - RFM (Recency, Frequency, Monetary) **


## Purpose of the Project
The primary goal of this project is to analyze online retail transaction data to identify distinct customer segments using RFM analysis. By understanding customer behaviors in terms of recency, frequency, and monetary value.

## Details on the Dataset
Data was sourced from the UC Irvine Machine Learning Repository.  
Link: [Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

**Dataset Characteristics:**
- **Multivariate**
- **Sequential**
- **Time-Series**
- **Text**

**Subject Area:** Business, Retail  
**Associated Tasks:** Classification, Regression, Clustering, RFM, CLV 
**Feature Type:** Integer, Real  

### Additional Dataset Information
The Online Retail II dataset contains all transactions occurring for a UK-based registered, non-store online retail from 01/12/2009 to 09/12/2011. The company mainly sells unique all-occasion gift-ware, and many customers are wholesalers.

### Additional Variable Information
- **InvoiceNo:** Invoice number (Nominal). A unique 6-digit integral number assigned to each transaction. If it starts with 'c', it indicates a cancellation.
- **StockCode:** Product (item) code (Nominal). A unique 5-digit integral number assigned to each distinct product.
- **Description:** Product (item) name (Nominal).
- **Quantity:** The quantity of each product per transaction (Numeric).
- **InvoiceDate:** Invoice date and time (Numeric). The date and time when a transaction was generated.
- **UnitPrice:** Unit price (Numeric). Product price per unit in sterling (£).
- **CustomerID:** Customer number (Nominal). A unique 5-digit integral number assigned to each customer.
- **Country:** Country name (Nominal). The name of the country where a customer resides.

## Approach

### **1. Data Exploration**
- Conducted initial data exploration of the dataset, which contains 525,461 rows and 8 columns.
- Analyzed descriptive statistics.
- Investigated formatting issues, discrepancies, null values, and duplicates.

### **2. Data Cleaning**
- Cleaned the dataset by removing rows with null customer IDs.
- Dropped canceled orders from the analysis to ensure data integrity.

### **3. Feature Engineering**
- Engineered features for Frequency, Recency, and total spend by each customer.
- Removed outliers where necessary to refine the dataset.


### **4. Customer Segmentation**
- Implemented K-means clustering to segment the customers based on engineered features.
- Used the Elbow Method to determine the optimal number of clusters (k).


The inertia was observed to decrease significantly at K = 4 and 5, with k = 4 having a higher silhouette score. The silhouette score ranges from [-1, 1], where higher values indicate more distinct clusters. 
)

### **6. Cluster Inferences**
To gain deeper insights, a more rigorous analysis was conducted using violin plots to examine the distribution of features across clusters.


1. **Cluster 0 (Blue): "Retain"**
   - **Rationale:** This cluster represents high-value customers who purchase regularly, though not always very recently. The focus should be on retention efforts to maintain their loyalty and spending levels.

   - **Action:** Implement loyalty programs, personalized offers, and regular engagement to ensure they remain active.

2. **Cluster 1 (Orange): "Re-Engage"**
   - **Rationale:** This group includes lower-value, infrequent buyers who haven’t purchased recently. The focus should be on re-engagement to bring them back into active purchasing behavior.

   - **Action:** Use targeted marketing campaigns, special discounts, or reminders to encourage them to return and purchase again.

3. **Cluster 2 (Green): "Nurture"**
   - **Rationale:** This cluster represents the least active and lowest-value customers, but they have made recent purchases. These customers may be new or need nurturing to increase their engagement and spending.

   - **Action:** Focus on building relationships, providing excellent customer service, and offering incentives to encourage more frequent purchases.

4. **Cluster 3 (Red): "Reward"**
   - **Rationale:** This cluster includes high-value, very frequent buyers, many of whom are still actively purchasing. They are your most loyal customers, and rewarding their loyalty is key to maintaining their engagement.

   - **Action:** Implement a robust loyalty program, provide exclusive offers, and recognize their loyalty to keep them engaged and satisfied.

### **7. Clustering Outliers and Inference**


- **Cluster -1 (Monetary Outliers) "PAMPER":**
  - **Characteristics:** High spenders but not necessarily frequent buyers. Their purchases are large but infrequent.
  - **Potential Strategy:** Focus on maintaining their loyalty with personalized offers or luxury services that cater to their high spending capacity.

- **Cluster -2 (Frequency Outliers) "UPSELL":**
  - **Characteristics:** Frequent buyers who spend less per purchase. These customers are consistently engaged but might benefit from upselling opportunities.
  - **Potential Strategy:** Implement loyalty programs or bundle deals to encourage higher spending per visit, given their frequent engagement.

- **Cluster -3 (Monetary & Frequency Outliers) "DELIGHT":**
  - **Characteristics:** The most valuable outliers, with extreme spending and frequent purchases. They are likely your top-tier customers who require special attention.
  - **Potential Strategy:** Develop VIP programs or exclusive offers to maintain their loyalty and encourage continued engagement.

### **8. Visualization**
- Analyzed all of the cluster distributions along with average feature values to derive insights.
  
- With these insights, opportunities for personalized marketing campaigns and product recommendations can be identified, paving the way for improved customer loyalty and increased business profitability.
