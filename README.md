# 🤖 Machine Learning 101
Welcome to my Machine Learning 101 project! 🎯 This repo is a beginner-friendly introduction to some core machine learning algorithms. I implemented both regression and classification models using simple real-world datasets.

## What’s Inside?
This project covers some popular and basic machine learning algorithms:

📍 **1. K-Nearest Neighbors (KNN)**
- KNN Classifier: Classifies data points by looking at the majority class among its closest neighbors.
- KNN Regressor: Predicts numeric values by averaging the values of nearby data points.
- Project Links - [kNN-Classifier](Notebooks/kNN_classifier.ipynb) and [kNN-Regressor](Notebooks/kNN_regressor.ipynb)

📍 **2. Linear Regression**
- Simple Linear Regression: Predicts salary based on years of experience using the Salary_data.csv dataset. One input feature ➡️ One output.
- Multiple Linear Regression: Predicts company profit based on R&D, marketing, and administration costs using 50_Startups.csv. Multiple inputs ➡️ One output.
- Project Links - [Simple Linear Regression](Notebooks/simple_linear_regression.ipynb) and [Multiple Linear Regression](Notebooks/mulitple_linear_regression.ipynb)

📍 **3. Logistic Regression**
- Binary logistic regression:
  - Uses the Breast Cancer dataset with a 70/30 stratified split
  - Evaluates predictions with accuracy (~94.15%), confusion matrix, and classification report
- Multi-class logistic regression:
  - Uses the Iris dataset with a 70/30 stratified split
  - Compares One-vs-Rest (~91.11% accuracy) and multinomial (~93.33% accuracy) models
- Predictions:
  - Computes a weighted feature sum plus bias
  - Converts scores into probabilities using sigmoid (binary) or softmax (multi-class)
- Project Link - [Logistic Regression](Notebooks/logistic-regression.ipynb)

📍 **4. Food Delivery Time Estimation (Decision Tree and Random Forest Regression)**
- Predict food delivery duration (in minutes) based on order details, traffic, distance, and weather conditions.
- Cleaned corrupted target entries, imputed missing values using medians/modes, one-hot encoded categorical variables, and trained Decision Tree and Random Forest regressors.
- Random Forest (`MAE = 2.35 mins`, `R² = 0.962`) outperformed a single Decision Tree, confirming that Traffic Level and Distance are the dominant drivers of delivery time.
- Project Link - [DT and RF Regression](Notebooks/food-delivery-time-decision-tree-regression.ipynb)

📍 **5. Online Shopping Intent Prediction (Decision Tree and Random Forest Classification)**
- Predict whether an online shopping session results in a purchase (`Revenue`: True/False) based on user browsing behavior.
- One-hot encoded categorical session features and experimented with baseline Decision Trees, Random Forests, balanced class weights, and probability threshold tuning to handle class imbalance.
- Existing behavioral features capture the primary predictive signal. Because buyer and non-buyer behaviors overlap significantly, class weighting and threshold tuning primarily redistribute precision/recall trade-offs rather than reducing overall error.
- Project Link - [DT and RF Classification](Notebooks/shopping-intent-decision-tree-classification.ipynb)

📍 **6. Categorical Encoding Comparison: Ordinal vs. One-Hot Encoding**
- Evaluate how `OrdinalEncoder` vs. `OneHotEncoder` impacts model metrics, assumptions, and feature interpretability in tree-based regression.
- Built two `DecisionTreeRegressor` pipelines alternating between ordinal and one-hot encoding on the `Weather` feature while keeping other preprocessing steps identical.
- Predictive metrics changed only marginally because Distance and Preparation Time dominate predictions, though One-Hot Encoding avoided false numerical ordering and produced clearer feature importances.
- Project Link - [Encodings](Notebooks/encodings-one-hot-and-ordinal.ipynb)

📍 **7. Association Rule Mining**
- **Pattern Discovery:** Analyzed **9,835 grocery transactions** across **169 items**, uncovering **231 strong shopping rules** using Apriori, FP-Growth, and ECLAT.
- **Best Algorithm:** All three algorithms found identical patterns, with **ECLAT** running fastest (**0.06s**) by matching vertical item receipt lists.
- **Key Retail Takeaway:** **Whole milk** is the top store staple (in 25% of carts), while fresh produce combinations (like *citrus fruit + vegetables $\rightarrow$ root vegetables*) offer the strongest cross-selling potential (**3.3x lift**).
- Project Link - [Association Rule Mining](Notebooks/associate-rule-mining.ipynb)

📍 **8. The Curse of Dimensionality, PCA and Cover's Theorem**
- **Curse of Dimensionality:** How high dimensions cause distance concentration and hurt $k$-NN.
- **PCA:** How projecting to lower dimensions reduces noise and highlights variance trade-offs.
- **Cover's Theorem:** How lifting data nonlinearly into higher dimensions enables linear separation, including a 3D moons plane plot.
- Project Link - [Curse of Dimensionality](Notebooks/curse-of-dimensionality-and-pca.ipynb)

📍 **9. Hierarchical Clustering**
- **Agglomerative Clustering**: Builds nested clusters bottom-up from individual data points with dendrogram cuts and cluster profiling.
- **Divisive & Linkage Comparison**: Explores top-down splitting and compares `ward`, `complete`, `average`, and `single` linkages with silhouette scores.
- Project Links - [Hierarchical Clustering](Notebooks/hierarchical-clustering.ipynb)

📍 **10. K-Means Clustering**
- **Classic & K-Means++**: Demonstrates centroid-based partitioning, `k` selection via elbow/silhouette curves, and initialization stability across seeds.
- **Mini-Batch K-Means**: Compares batched centroid updates against K-Means++ on inertia, silhouette score, runtime, and cluster overlap.
- Project Links - [K-Means Clustering](Notebooks/k-means-clustering.ipynb)

📍 **11. Cross-Validation Techniques**
- K-Fold & Stratified K-Fold: Splits data into $k$ folds to evaluate generalization, with Stratified K-Fold preserving target class ratios across folds.
- Hold-Out, LOOCV & Shuffle Split: Covers single train/validation splits, leave-one-out evaluation, and repeated random split draws inside leak-free pipelines.
- Project Links - [Cross-Validation](Notebooks/cross_validation.ipynb)
- Understanding guide to all cross validations - [Help_Illustration](Resources/cvs_guide.png)

📍 **12. Regularization Techniques**
- L1 (Lasso) & L2 (Ridge): Shrinks linear model weights to curb overfitting, with L1 enforcing feature sparsity and L2 stabilizing collinear features.
- Elastic Net: Combines L1 and L2 penalties inside leak-free pipelines with CV-tuned regularization strength and `l1_ratio`.
- Project Links - [Regularization](Notebooks/regularization.ipynb)

📍 13. Support Vector Machines (SVM)
- SVC (Classification): Finds the optimal maximum-margin hyperplane separating classes using leak-free `StandardScaler` pipelines and CV-tuned `C`, `kernel` (Linear/RBF), and `gamma`.
- SVR (Regression): Fits continuous targets within an $\epsilon$-insensitive tube where only boundary-violating support vectors incur loss, tuned via `GridSearchCV` for `C`, `epsilon`, and `gamma`.
- Project Links - [Support Vector Machines](Notebooks/support_vector_machines.ipynb)
- Understanding SVMs through illustrations - [SVC](Resources/svc.png) and [SVR](Resources/svr.png)

📍 14. Naive Bayes Classification
- Gaussian, Multinomial & Bernoulli NB: Models continuous normal likelihoods (`GaussianNB`), non-negative count frequencies (`MultinomialNB`), and binary feature presence (`BernoulliNB`) with Laplace-smoothed `alpha` tuning inside leak-free pipelines.
- Binary & Multiclass Workflows: Benchmarks binary classification (ROC-AUC, confusion matrices) and multiclass topic classification (macro F1, per-class precision/recall) across shared train/test splits.
- Project Links - [Naive Bayes](Notebooks/naive_bayes.ipynb)
- Understanding Naive Bayes through illustrations - [Multiclass NB](Resources/multiclass_naive_bayes.png) and [Gaussian NB](Resources/gaussian_naive_bayes.png)

📍 **Some more algorithms coming up!**

## Requirements
Make sure to have these:
- Python 3.x  
- Jupyter Notebook  
- numpy  
- pandas  
- matplotlib  
- scikit-learn
- seaborn (sns)

## 🙌 Credits
Project by Sri – an aspiring Data Scientist exploring AI in creative ways!
These notebooks are not written entirely by me. I took help from AI to learn and see how code applies various machine learning concepts. This collection is entirely for learning purpose and not for any promotion. 
