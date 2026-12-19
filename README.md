# Predicting-the-Food-Category-Using-Decision-Tree
Machine Learning Assignment: Indian Packaged Foods Classification Using Decision Tree Algorithm
Problem Statement: Predicting the Food Category Using Decision Tree Classification
In this assignment, you will build a Machine Learning model using the Decision Tree Algorithm (Decision Tree Classifier) to predict the category of a packaged food product based on its nutritional composition and other product characteristics.
You are provided with an Indian Packaged Foods Nutritional Composition Dataset (2026), containing information about 852 packaged food products marketed in India. The dataset includes product names, brand names, food categories, sub-categories, ingredients, serving sizes, nutritional values, and price-related information.
Your objective is to understand the dataset, perform exploratory data analysis, preprocess the data, build a Decision Tree Classification model, evaluate its performance, and use the trained model to predict the category of a new packaged food product.
Business Scenario:
Imagine you are working for a food analytics company that wants to automatically classify packaged food products based on their nutritional composition.
The company receives product information from different manufacturers and wants to develop an intelligent classification system that can identify the appropriate food category using attributes such as calories, carbohydrates, proteins, serving size, and other nutritional characteristics.
Your task is to build the first version of this food classification model using the Decision Tree Algorithm.
Dataset Description
The dataset contains information about 852 packaged food products marketed in India.
The following columns are identified from the dataset description:
Column	Description
S.No.	Unique serial number assigned to each product record
Item name	Name of the packaged food product
Brand_Name	Brand or manufacturer name
Category	Main food category. This will be the target variable for classification.
Sub_Category	More specific classification within the main food category
Ingredients	List of ingredients used in the food product
Serving_Size_g	Standard serving size of the product in grams
Calories_kcal	Total calories provided by the serving
Carbohydrates_g	Carbohydrate content in grams
Proteins_g	Protein content in grams
Note: The dataset description shared in the assignment contains additional nutritional and price-related fields. Students must inspect the actual CSV file and document the remaining columns and their meanings in their notebooks.
Assignment Objectives
By completing this assignment, you should be able to:
    1. Understand a real-world dataset and identify its features.
    2. Perform data exploration and statistical analysis.
    3. Identify missing values and duplicate records.
    4. Perform data cleaning and preprocessing.
    5. Visualize the distribution of different food categories.
    6. Understand the relationship between nutritional values and food categories.
    7. Encode categorical variables into numerical representations.
    8. Split the dataset into training and testing datasets.
    9. Build a Decision Tree Classification model.
    10. Visualize and interpret the Decision Tree.
    11. Evaluate model performance using classification metrics.
    12. Predict the food category for a completely new packaged food product.
New Data Point for Prediction
After training and evaluating your model, use it to predict the food category of the following new packaged food product.
Feature	Input Value
Item name	High Protein Snack
Brand_Name	Sample Brand
Serving_Size_g	50
Calories_kcal	220
Carbohydrates_g	25
Proteins_g	12
Students must pass this new data point to their trained model and display the predicted food category.
Use any additional nutritional features required by your selected model. Handle unavailable attributes appropriately and explain your approach.
Final Deliverables
Every student must submit:
    1. A Jupyter Notebook (.ipynb) containing the complete Python implementation.
    2. All code cells must be executed and their outputs visible.
    3. Dataset exploration and column descriptions.
    4. EDA visualizations and interpretations.
    5. Data preprocessing and encoding steps.
    6. Train-test splitting implementation.
    7. Trained Decision Tree Classification model.
    8. Decision Tree visualization.
    9. Model evaluation metrics, including:
        ◦ Accuracy
        ◦ Precision
        ◦ Recall
        ◦ F1 Score
        ◦ Confusion Matrix
    10. Prediction for the new packaged food product provided above.
    11. A short conclusion explaining the model's performance and findings.
    12. Upload the completed assignment to a public GitHub repository.
Suggested GitHub repository name:
Indian-Packaged-Foods-Decision-Tree-Classification
Submission Instructions
    • Complete the assignment using Python, following all the steps practised in class.
    • Use Scikit-learn to implement the Decision Tree Classifier.
    • Upload your Jupyter Notebook and supporting files to GitHub.
    • Ensure your repository is publicly accessible.
    • Copy the GitHub repository URL.
    • Submit the repository link on the LMS portal.
Mandatory Submission
Submit only your GitHub repository link on the LMS portal.
