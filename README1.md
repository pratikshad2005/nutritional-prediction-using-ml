 Machine Learning-Based Nutritional Prediction of Recipes Using Structured Ingredient Data

📌 Project Overview

This project focuses on predicting the nutritional categories of recipes using Machine Learning techniques and structured ingredient data.

The system analyses recipe ingredients and predicts nutritional classifications such as Healthy, Protein Rich, Fibre Rich, Calcium Rich, Iron Rich, and Vitamin Rich.

The project uses Natural Language Processing (NLP) techniques for ingredient feature extraction and machine learning classification algorithms to identify nutritional patterns.

🎯 Objectives

- Analyse recipe ingredients using structured data.
- Convert textual ingredient information into numerical features using TF-IDF.
- Develop machine learning models for nutritional category prediction.
- Compare different classification algorithms.
- Explore multi-label classification for predicting multiple nutritional categories simultaneously.

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TF-IDF Vectorization
- Matplotlib / Seaborn (if used in the project)
- Jupyter Notebook / Google Colab

 📂 Dataset Information

- Original dataset size: 725 records and 26 columns.
- Processed dataset size: 725 records and 15 columns.
- Training and testing split: 80:20.
- Training records: 580.
- Testing records: 145.

The dataset contains recipe information and ingredient-related features used for nutritional category prediction.

*Dataset source: [Add the original dataset source or citation here].*

🔍 Methodology
 1. Data Preprocessing
- Loaded and explored the dataset.
- Handled missing or irrelevant values as applicable.
- Selected relevant features for prediction.
- Prepared ingredient information for feature extraction
2. Feature Extraction using TF-IDF

Term Frequency–Inverse Document Frequency (TF-IDF) was used to transform textual ingredient information into numerical feature representations suitable for machine learning algorithms.

3. Machine Learning Models

The following algorithms were explored and compared:

- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- XGBoost
 4. Multi-Label Classification

A Multi-Output XGBoost experiment was conducted to explore the prediction of multiple nutritional categories for a single recipe.

5. Model Evaluation

Model performance was evaluated using classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score

 📊 Prediction Categories

The model was designed to predict the following nutritional categories:

1. Healthy
2. Protein Rich
3. Fibre Rich
4. Calcium Rich
5. Iron Rich
6. Vitamin Rich

📈 Experimental Results

- XGBoost individual model accuracy: 75.68%.
- Multi-Output XGBoost experiment accuracy: 30.95%.
- Multi-Output XGBoost experiment F1-score: 0.6221.

The experimental results demonstrate the importance of evaluating multiple metrics, particularly for multi-label classification tasks.

*Note: Results represent experiments on the available dataset and are not evidence of clinically validated nutritional assessment.*

💡 Key Learning Outcomes

- Practical understanding of machine learning workflows.
- Data preprocessing and feature engineering.
- Text feature extraction using TF-IDF.
- Implementation and comparison of classification algorithms.
- Understanding multi-label classification.
- Model evaluation using performance metrics.

 🏆 Achievement

**Best Paper Award – MIT Students Conference**

This research project received the Best Paper Award at the MIT Students Conference.

🚀 Future Scope

- Experiment with additional machine learning algorithms.
- Improve multi-label prediction performance.
- Explore advanced NLP techniques.
- Develop a user-friendly application for recipe nutritional category prediction.
- Explore integration with reliable nutritional databases for improved nutritional analysis.

👩‍💻 Author

**Pratiksha Dabhade**

MSc Computer Applications | Machine Learning | Data Science

GitHub: [Add your GitHub profile link]

---

⭐ If you find this project interesting, feel free to explore the repository!
