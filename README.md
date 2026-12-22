<p align="center">
  <img src="assets/banner.svg" alt="Machine Learning in Operations Management: scattered sessions on the left, a decision tree on the right" width="100%">
</p>

# Machine Learning in Operations Management

This repository shares what was developed by the author during **SEP5859, Introduction to Machine Learning in Operations Management**, a discipline from the master's in Production Engineering at the University of São Paulo (USP), taught by Prof. Lucas Gabriel Zanon.

The discipline went from the basic concepts to a complete machine learning study, passing through regression, classification, model validation, ensembles, support vector machines (SVM), and clustering. The exercises are shared first, in the order they were studied, and the capstone, where everything was put together, comes after them.

## Why a product designer in a machine learning discipline

The author works as a product designer, a field where machine learning is more and more present. Abbas, Ghauth, and Ting (2022) did a systematic review about user experience (UX) design using machine learning, and it shows that many designers have a limited understanding of how machine learning works, and that collaborating with data scientists is one of their difficulties. Among the recommendations, the authors suggest the integration of designers with data science teams, and more machine learning courses geared to UX designers.

This discipline was a way to work on this gap in practice. The goal was not to replace a data scientist, but to comprehend what a model can and cannot do, how its results are evaluated, and which data it needs, so the conversation between design and data can be better. The capstone follows the same idea, since it uses the behavior of users in an e-commerce to support design and business decisions.

## Exercises

Each exercise was done to practice one technique with a known dataset. The first ones are in Portuguese, the language of the classes, and most of the later ones are in English.

| # | Exercise | What was done | Result |
|---|---|---|---|
| 1 | Introduction: [concepts](exercises/01-introduction-concepts.md) and [first dataset](exercises/01-introduction-auto-dataset.ipynb) | Written answers about the basic concepts, and a first exploration of a dataset of cars | Heavier cars with bigger engines run fewer miles per gallon |
| 2 | [Python basics](exercises/02-python-basics.ipynb) | Variables, functions, conditionals, loops, and data normalization | Base for the next exercises |
| 3 | [Data visualization](exercises/03-data-visualization-wage.ipynb) | Exploration of the wages of 3,000 workers, with the encoding of categorical variables | Wages grow with education, while age alone says little about them |
| 4 | [Linear regression](exercises/04-linear-regression.ipynb) | Simple and multiple regressions to explain fuel efficiency and the sales of car seats | Each extra unit of horsepower is related to 0.16 fewer miles per gallon |
| 5 | [KNN for regression](exercises/05-knn-regression-carseats.ipynb) | Prediction of car seat sales, testing from 1 to 20 neighbors | The lowest error was reached with 5 neighbors (MSE of 3.92) |
| 6 | [KNN for classification](exercises/06-knn-classification-boston.ipynb) | Prediction of which Boston neighborhoods have a crime rate above the average | 98% accuracy |
| 7 | [Naive Bayes](exercises/07-naive-bayes-titanic.ipynb) | Prediction of who survived the Titanic | 78% accuracy. Using only sex and ticket class, the accuracy is almost the same |
| 8 | [Logistic regression](exercises/08-logistic-regression-titanic.ipynb) | The same Titanic problem, compared with Naive Bayes | 82% accuracy, better than Naive Bayes |
| 9 | [Cross-validation and hyperparameters](exercises/09-cross-validation-wine-quality.ipynb) | Comparison of validation strategies, grid search, and random search to predict wine quality | KNN and logistic regression were almost tied, with 60% accuracy each |
| 10 | [Decision tree](exercises/10-decision-tree-bank-marketing.ipynb) | Prediction of who accepts a bank offer, compared with logistic regression | F1 of 0.44 for the tuned tree and 0.37 for logistic regression |
| 11 | [Bagging, random forest, and boosting](exercises/11-ensembles-bank-marketing.ipynb) | The same bank problem with four ensembles, with and without class balancing | The best F1 was 0.60, from random forest with SMOTE. Undersampling found up to 89% of the clients who accept, losing precision |
| 12 | [Linear SVM](exercises/12-svm-linear-margins-covid.ipynb) | Comparison of hard and soft margins with COVID-19 data | Both reached 100%, because the target could be deduced from the other columns. This data leakage is discussed in the notebook |
| 13 | [SVM kernels](exercises/13-svm-kernels-titanic.ipynb) | Comparison of linear, polynomial, and RBF kernels in the Titanic problem | The polynomial kernel was the best one, with 82% accuracy |
| 14 | [K-means](exercises/14-k-means-mall-customers.ipynb) | Segmentation of 200 mall customers by income and spending | Five segments, each one with marketing suggestions |
| 15 | [Hierarchical clustering](exercises/15-hierarchical-clustering-happiness.ipynb) | Clustering of 136 countries with data from the World Happiness Report 2023 | Two groups, with average happiness scores of 5.98 and 4.23 |

## Capstone: online shoppers' purchasing intention

**[Open the notebook](capstone/online-shoppers-purchase-intention.ipynb)**

After having the exercises as a base, the final project was the complete development of an applied study. The goal was to understand if sessions with and without a purchase behave differently in an e-commerce, and if this behavior can be used to predict the purchase intention.

The [Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) was used, with 12,330 sessions. Only 15.5% of them ended in a purchase. Because of this imbalance, accuracy was not used as the main metric, since a model that always predicts "no purchase" would already be right in 84.5% of the sessions.

Two models were compared. Logistic regression was chosen as the baseline because it is easier to interpret, and random forest was chosen as the main model because of its capability to deal with non-linear relationships. Both were tuned with 5-fold cross-validation and evaluated with a separate test set.

| Model | F1 | Precision | Recall | ROC AUC | PR AUC |
|---|---|---|---|---|---|
| Logistic regression | 0.653 | 0.566 | **0.772** | 0.917 | 0.650 |
| Random forest | **0.657** | **0.636** | 0.681 | **0.922** | **0.726** |

The F1 scores are almost the same, but the models make different mistakes. Logistic regression finds more of the buyers, while random forest is more precise when it says that someone will buy. Therefore, the choice depends on how much a false alarm costs to the business.

<p align="center">
  <img src="assets/feature-importance.png" alt="Bar chart of permutation importance. Shuffling PageValues or its log version makes F1 fall by about 0.32 each, while every other variable stays below 0.03." width="760">
</p>

As can be seen in the image, the random forest depends mostly on the page value. When this variable is shuffled, F1 falls by about 0.33, and no variable besides the page value and its log version reaches 0.03. This is also one of the main limitations of the study. Google Analytics calculates this metric from completed transactions, so the model may not work as well for a new store, or at the beginning of a session.

The notebook also shares the correlation analysis, the decision threshold, the calibration of the probabilities, and an analysis of the errors.

## How to run

```bash
pip install -r requirements.txt
jupyter lab
```

Each notebook needs to be opened from its own folder. Exercises 7, 8, 12, 13, 14, and 15 use datasets that need to be downloaded first, and the links are shared in [exercises/data](exercises/data). The searches in exercise 11 and in the capstone can take several minutes.

## Data and references

- Abbas, A. M. H., Ghauth, K. I., & Ting, C.-Y. (2022). User experience design using machine learning: A systematic review. *IEEE Access*, 10, 51501-51514. [10.1109/ACCESS.2022.3173289](https://doi.org/10.1109/ACCESS.2022.3173289).
- Sakar, C., & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository. [10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q). CC BY 4.0.
- Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing*. UCI Machine Learning Repository. [10.24432/C5K306](https://doi.org/10.24432/C5K306). CC BY 4.0.
- Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Wine Quality*. UCI Machine Learning Repository. [10.24432/C56S3T](https://doi.org/10.24432/C56S3T). CC BY 4.0.
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2023). *An Introduction to Statistical Learning with Applications in Python* (2nd ed.). Springer. Source of the Auto, Wage, Carseats, and Boston datasets.
- The articles used in the capstone are shared at the end of its notebook.

The slides and the original exercise statements belong to the professor, so they are not shared here.

## Author

Lucas Guarabyra, product designer and master's student in Production Engineering at USP. [GitHub](https://github.com/lucasguarabyra)
