# 🔬 Materials Property Prediction: An Automated Machine Learning Approach

*This project presents an end-to-end machine learning workflow for predicting the material **yield strength**, leveraging automated machine learning (AutoML) and automated exploratory data analysis (AutoEDA).*

*The repository is based upon the Machine Design Materials dataset, a real-world dataset used here as a case study to demonstrate a complete data science pipeline — from data profiling and visualisation to model training and evaluation.*

*The workflow integrates modern AutoML frameworks such as H2O AutoML and TPOT, along with AutoEDA tools including ydata-profiling and Sweetviz.*

![Python](https://img.shields.io/badge/python-3.10-3670A0?logo=python&logoColor=ffdd54)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?logo=kaggle&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📊 Dataset Overview

**The Material Dataset includes the following mechanical properties:**

- `Material`: Material name.  
- `Su`: Ultimate Tensile Strength (MPa).  
- `Sy`: Yield Strength (MPa). 
- `E`: Elastic Modulus (MPa). 
- `G`: Shear Modulus (MPa).   
- `mu`: Poisson's Ratio.  
- `Ro`: Density (Kg/m³).   
- `Use`: A label indicating suitability for EV chassis ("Yes" or "No").

---

## 🗂️ Repository Structure

```bash
machine-design-materials/
├── data/
│   └── material.csv # Raw dataset used in the notebook
├── models/
│   ├── h2oautoml
│   └── tpot
├── notebooks/
│   └── machine-design-materials.ipynb # Main notebook
├── outputs/
│   ├── figures/
│   │   ├── h2oautoml 
│   │   └── tpot
│   └── leaderboards/
│       ├── h2o_automl_leaderboard.csv # Model ranking from H2O AutoML
│       └── tpot_leaderboard.csv # Model ranking from TPOT
├── reports/
│   ├── sweetviz/
│   │   ├── sweetviz_compared_report.html 
│   │   └── sweetviz_report.html 
│   └── ydata_profiling/
│       └── profiling_report.html 
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 🚀 Usage

1. Clone the repository:

```bash
git clone https://github.com/ledinhtan/automl-materials-yield-strength.git
cd automl-materials-yield-strength
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook notebooks/steel_industry_data_analysis.ipynb
```

---

## ⚠️ Dependency Compatibility Note

While running the project, a compatibility issue was encountered between Sweetviz and newer versions of NumPy, related to the use of `VisibleDeprecationWarning`.

To ensure successful execution, a temporary workaround was applied by disabling the relevant lines in the Sweetviz source code.

For a more stable solution, users may consider using compatible library versions or applying a similar fix locally.

---

## 👨‍💻 Author

Tan LE DINH

- GitHub: [@ledinhtan](https://github.com/ledinhtan)
- LinkedIn: [Lê Đình Tấn](https://www.linkedin.com/in/tan-le-dinh-25a863254/)

---

## 📜 License

- **Code**: MIT License (see [LICENSE](LICENSE) file)
- **Dataset**: [Machine Design Materials](https://www.kaggle.com/datasets/purushottamnawale/materials/data) on Kaggle - please refer to Kaggle's [terms of use](https://www.kaggle.com/terms)