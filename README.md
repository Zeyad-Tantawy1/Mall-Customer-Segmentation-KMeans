# 🛍️ Mall Customer Segmentation with K-Means

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Groups 200 mall customers by **annual income** and **spending score** so marketing can target each group differently.

## 📊 Results

* The elbow method points to **5 clusters**.
* Every customer is labelled with a cluster; the income-vs-spending scatter plot shows the five groups.

## ⚙️ How it works

1. Load and inspect the data (200 customers, no missing values).
2. Select annual income and spending score.
3. Elbow method (inertia for k = 1…10) to choose k.
4. K-Means with k = 5, clusters plotted, each customer labelled with a cluster.

## 📁 Data

Download [Mall Customers](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
and save it as `data/Mall_Customers.csv`.

## 🚀 Run it

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook "Task_2.ipynb"
```

---

Built by **Zeyad Tantawy** as part of the Prodigy InfoTech Machine Learning internship (Task 2) · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
