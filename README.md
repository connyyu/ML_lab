# The Machine Learning lab

A digital laboratory for my machine learning experiments.

## Library

- PPI_from_seq — ML on Protein–Protein Interaction (PPI) Data
  
### PPI_from_seq

Binary classification of protein–protein interactions using physicochemical features and machine learning.  
_October 2025_  

Based on the [AIxBio Intro to ML workshop](https://github.com/josef0731/AIxBio_Workshops/tree/main/workshop02-intro-ml)  

**Data source**

Download data from Kaggle: [Kaggle PPI Dataset](https://www.kaggle.com/datasets/spandansureja/ppi-dataset)  
- positive_protein_sequences.csv
- negative_protein_sequences.csv

**Overview**

This project takes pairs of protein sequences and predicts whether the two proteins interact. Each sequence is converted into a set of physicochemical features (molecular weight, hydrophobicity, isoelectric point, amino acid composition, etc.) using BioPython, and those features are fed into several classification models.

**Models compared:**

| Model | Library |
|---|---|
| Logistic Regression | scikit-learn |
| k-Nearest Neighbors | scikit-learn |
| Random Forest | scikit-learn |
| XGBoost | xgboost |
| Linear Classifier | PyTorch |
| Deep Neural Network | PyTorch |
| Fine-tuned DNN (with Dropout) | PyTorch |

**Project Structure**

```
.
├── ML_PPI_exercise.ipynb        # Main analysis notebook
├── positive_protein_sequences.csv   # Raw data — interacting pairs (from Kaggle)
├── negative_protein_sequences.csv   # Raw data — non-interacting pairs (from Kaggle)
├── processed_ppi_dataset.csv    # Cleaned + feature-engineered dataset (generated)
├── fine-tuned_NN.pth            # Saved fine-tuned neural network (generated)
├── random_forest.joblib         # Saved Random Forest model (generated)
├── protein_scaler.joblib        # Saved StandardScaler (generated)
└── requirements.txt
```

## Author

- **Conny Yu** – [GitHub Profile](https://github.com/connyyu)  
