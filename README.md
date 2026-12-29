# FedCosinePairwise

## Overview

FedCosinePairwise is a Federated Learning research project focused on evaluating and comparing federated aggregation strategies for predictive modeling.

The project implements federated training using the Flower framework and PyTorch, alongside centralized machine learning experiments as baseline comparisons.

The centralized experiments include Feedforward Neural Network (FFNN), XGBoost, and Random Forest. The project also provides data preprocessing, federated experiment execution, and result summarization.

## Project Structure

```text
FedCosinePairwise/
│
├── Centralize/
│   ├── FFNN/
│   ├── XGBoost/
│   └── RandomForest/
│
├── Dataset/
│   └── Preprocessed datasets
│
├── mainProcess/
│   └── Core experimental processes
│
├── Prepocessing/
│   └── Data preprocessing processes
│
├── Recap/
│   └── Experimental result summarization
│
├── check_versions.py
├── requirements.txt
└── README.md
```

### Directory Description

| Directory | Description |
|---|---|
| `Centralize/` | Performs centralized learning experiments using FFNN, XGBoost, and Random Forest. |
| `Dataset/` | Stores datasets that have undergone preprocessing. |
| `mainProcess/` | Contains the core processes for conducting experiments, including Federated Learning execution. |
| `Prepocessing/` | Contains scripts and processes for dataset preprocessing. |
| `Recap/` | Contains scripts for summarizing and consolidating experimental results. |

## Environment Configuration

The experiments were conducted using the following environment:

| Component | Version |
|---|---|
| Operating System | Windows 10 |
| Python | 3.11.9 |
| Flower | 1.10.0 |
| Ray | 2.10.0 |
| PyTorch | 2.2.1+cu121 |
| NumPy | 1.26.4 |
| Pandas | 3.0.6 |
| Scikit-learn | 1.4.2 |
| SciPy | 1.17.1 |
| Matplotlib | 3.11.2 |
| IPykernel | 7.3.0 |

### Python Interpreter

```text
c:\Users\s2\Documents\FedCosinePairwise\.fed\Scripts\python.exe
```

## Installation

### 1. Clone Repository

```bash
git clone <repository-url>
cd FedCosinePairwise
```

### 2. Create Virtual Environment

```bash
python -m venv .fed
```

### 3. Activate Virtual Environment

For Windows PowerShell:

```powershell
.fed\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Verify Environment

Run the environment checking script:

```bash
python check_versions.py
```

## Experimental Workflow

The general experimental workflow consists of the following stages:

1. **Data Preprocessing** – Preparing and transforming the original datasets.
2. **Dataset Preparation** – Storing the preprocessed datasets for subsequent experiments.
3. **Centralized Learning** – Training baseline models using FFNN, XGBoost, and Random Forest.
4. **Federated Learning** – Executing federated experiments using the Flower framework.
5. **Result Recapitulation** – Consolidating and summarizing experimental results.

## Evaluation Metrics

Model performance is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC

Additional evaluation includes communication overhead and client-level performance.

## Results

Experimental results and their recapitulations are organized in the `Recap/` directory.

The results are used to compare centralized learning baselines and different Federated Learning aggregation strategies.

## Reproducibility

To maintain experimental reproducibility:

- Use Python 3.11.9.
- Maintain the specified library versions.
- Keep the dataset preprocessing procedure consistent.
- Set random seeds for experiments.
- Maintain consistent experimental configurations.

## License

This project is intended for research and academic purposes.
