# Replication: Interpretable ML for COVID-19 Severity Prediction

Replication of the classical ML portion of:

> Wu, H., et al. (2021). "Interpretable Machine Learning for COVID-19: An Empirical Study on Severity Prediction Task." *IEEE Transactions on Artificial Intelligence*, 2(6), 468-477.

## Paper Links
- IEEE: https://ieeexplore.ieee.org/document/9521396
- arXiv: https://arxiv.org/abs/2010.02006
- Original code: https://github.com/wuhanstudio/interpretable-ml-covid-19

## What This Replicates
- Data preprocessing pipeline (feature selection, missing value handling)
- Three classical ML models: Decision Tree, Random Forest, XGBoost
- SHAP interpretability analysis
- Neural networks are intentionally omitted (classical ML focus only)

## Dataset
Hospital Israelita Albert Einstein, Sao Paulo, Brazil. 5,644 patients with 111 clinical features. Binary classification: SARS-CoV-2 positive vs. negative.

Source: https://www.kaggle.com/einsteindata4u/covid19

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook replication.ipynb

# Or run headlessly
jupyter nbconvert --to notebook --execute replication.ipynb
```

## Repository Structure
```
covid-severity-replication/
├── README.md
├── requirements.txt
├── replication.ipynb          # Main replication notebook
├── data/
│   ├── covid_kaggle.xlsx      # Original dataset
│   └── dataset_kaggle.pkl     # Preprocessed data (from paper repo)
└── output/                    # Generated figures
    ├── target_distribution.png
    ├── missing_values.png
    ├── model_comparison.png
    ├── confusion_matrices.png
    ├── shap_summary_beeswarm.png
    ├── shap_importance_bar.png
    ├── shap_force_positive.png
    ├── shap_force_negative.png
    └── shap_dependence.png
```

## Citation
```bibtex
@article{wu2021interpretable,
  title={Interpretable Machine Learning for COVID-19: An Empirical Study on Severity Prediction Task},
  author={Wu, Haohan and Ruan, Wenjie and Wang, Jiangtao and Zheng, Dianbo and Liu, Bei and Geng, Yafei and Chai, Xiaopeng and Chen, Jie and Li, Yong and Gao, Shang and Li, Ling},
  journal={IEEE Transactions on Artificial Intelligence},
  volume={2},
  number={6},
  pages={468--477},
  year={2021},
  publisher={IEEE}
}
```

---

