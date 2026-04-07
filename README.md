
**Insurance Cost Prediction using Machine Learning (End-to-End Pipeline)**

This project presents a complete end-to-end machine learning pipeline for predicting medical insurance charges based on demographic and health-related features. Built using **pandas**, **NumPy**, and **scikit-learn**, the workflow covers data exploration, preprocessing, feature engineering, statistical analysis, and model building.

The project begins with **Exploratory Data Analysis (EDA)** using visualizations from **Seaborn** and **Matplotlib** to understand distributions, relationships, and potential outliers. Key insights are drawn using histograms, boxplots, count plots, and correlation heatmaps.

In the **data preprocessing stage**, missing values and duplicates are handled, and categorical variables such as gender and smoking status are encoded into numerical formats. One-hot encoding is applied to region and engineered BMI categories to make the dataset suitable for machine learning models. Feature scaling is performed using StandardScaler to normalize numerical inputs.

The project also incorporates **feature selection techniques**, including Pearson correlation analysis for numerical features and Chi-square tests for categorical variables, ensuring only statistically significant features are retained. Additionally, feature engineering is applied by categorizing BMI into meaningful health groups.

A refined dataset is then used to train a **Linear Regression model** to predict insurance charges. The data is split into training and testing sets using train-test split, and the model is evaluated using R² and Adjusted R² scores to measure performance and generalization.

This project demonstrates a structured approach to solving regression problems, combining statistical rigor with practical machine learning techniques. It serves as a strong example of real-world data handling, feature engineering, and predictive modeling, making it valuable for both learning and portfolio showcase purposes.
