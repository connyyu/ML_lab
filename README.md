# The Machine Learning lab

A digital laboratory for my machine learning experiments.  
- PPI_from_seq — ML on Protein–Protein Interaction (PPI) Data
  
## PPI_from_seq

Binary classification of protein–protein interactions using physicochemical features and machine learning. - _May 2026_  

This project uses machine learning to predict protein-protein interactions (PPIs) from protein sequences. Pairs of protein sequences are converted into a set of physicochemical features using BioPython. This extracted data is then used to train and evaluate the performance of traditional machine learning models and a deep neural network.

### Data source

[Kaggle PPI Dataset](https://www.kaggle.com/datasets/spandansureja/ppi-dataset)  
- positive_protein_sequences.csv
- negative_protein_sequences.csv

### Models used

Based on the [AIxBio Intro to ML workshop](https://github.com/josef0731/AIxBio_Workshops/tree/main/workshop02-intro-ml)  

| Model | Library |
|---|---|
| Logistic Regression | scikit-learn |
| k-Nearest Neighbors | scikit-learn |
| Random Forest | scikit-learn |
| XGBoost | xgboost |
| Linear Classifier | PyTorch |
| Deep Neural Network | PyTorch |
| Fine-tuned DNN (with Dropout) | PyTorch |

### File structure

```
PPI_from_seq/
├── ML_PPI_exercise.ipynb
├── positive_protein_sequences.csv   # Raw data — interacting pairs (from Kaggle)
├── negative_protein_sequences.csv   # Raw data — non-interacting pairs (from Kaggle)
├── processed_ppi_dataset.csv    # Processed dataset (generated)
├── fine-tuned_NN.pth            # (generated)
├── random_forest.joblib         # (generated)
├── protein_scaler.joblib        # (generated)
└── requirements.txt
```

## Author

- **Conny Yu** – [GitHub Profile](https://github.com/connyyu)  
_May 2026_
