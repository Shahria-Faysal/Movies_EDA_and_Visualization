# Movie Dataset Visualization Notebook

This project is a complete **Exploratory Data Analysis (EDA)** and **visualization** deep-dive on a dataset of movies (`movies1.csv`). The notebook cleans, preprocesses, and visualizes key trends across ratings, votes, gross revenue, runtime, and release years.

---

## 🔍 What This Notebook Covers

### **1. Data Cleaning & Preprocessing**

* Extracting valid release years from messy YEAR strings
* Cleaning `Gross` values (removing currency symbols and units)
* Converting `VOTES` to integers
* Dropping duplicates
* Splitting dataset into valid vs unknown years

### **2. Visual Analysis**

Using **matplotlib** and **seaborn** to visualize:

* Movie release counts by year
* Top 10 highest-grossing movies
* Top-rated movies (with vote threshold filtering)
* Runtime distributions
* Correlation heatmaps

---

## 🚀 Features

* Clean EDA workflow
* Strong emphasis on visual insights
* Handles messy real-world data
* Code is clear and beginner-friendly
* Great starting point for ML or recommendation systems

---

## 📂 Project Structure

```
visualize.ipynb      # Main notebook
movies1.csv          # Movie dataset used (add it to repo)
```

---

## 🛠 Requirements

Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

Install Jupyter:

```bash
pip install notebook
```

---

## 📘 Purpose

* Understand trends in movie data
* Visualize patterns in gross revenue and ratings
* Clean noisy real-world text-based data
* Practice EDA and Python visualization skills

---

## 📌 Future Improvements

* Add genre-based visualizations
* Add time-series trends
* Include interactive Plotly charts
* Build ML models for rating or revenue prediction

---

## 📄 License

MIT License (or any license you prefer)

---

## ⭐ Support

If this project helped you, please star the repository!
