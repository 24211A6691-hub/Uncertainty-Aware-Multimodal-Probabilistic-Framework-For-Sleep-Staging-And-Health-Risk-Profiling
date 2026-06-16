# Uncertainty-Aware Multimodal Probabilistic Framework for Sleep Staging and Health Risk Profiling

## Overview

This project presents an **Uncertainty-Aware Multimodal Probabilistic Framework** for automated sleep staging and sleep-based health risk profiling. The framework combines **Electroencephalogram (EEG)** and **Respiratory Signals** in a shared probabilistic latent space to improve sleep stage classification while providing confidence-aware predictions.

Unlike conventional deterministic deep learning models, this framework incorporates **Monte Carlo Dropout** for uncertainty quantification and a **Gated Attention Fusion Mechanism** to dynamically integrate multimodal physiological information.

---

## Key Features

- EEG + Respiratory Signal Fusion
- Automatic Sleep Stage Classification
- Gated Attention-Based Multimodal Learning
- Uncertainty Quantification using Monte Carlo Dropout
- Sleep-Based Dementia Risk Estimation
- Sleep-Based Stroke Risk Estimation
- Confidence-Aware Clinical Decision Support
- End-to-End Deep Learning Pipeline

---

## Proposed Architecture

```text
Raw PSG Data
      │
      ▼
Preprocessing
(Normalization + Filtering)
      │
      ▼
Multi-Scale 1D CNN Encoders
      │
      ▼
Gated Attention Fusion
      │
      ▼
Shared Probabilistic Latent Space
      │
 ┌────┴────┐
 ▼         ▼
Sleep      Risk
Stage      Prediction
Classifier Heads
      │
      ▼
Monte Carlo Dropout
      │
      ▼
Prediction + Uncertainty Score
```

---

## Dataset

### Sleep-EDF Expanded Dataset

The model is trained and evaluated using the Sleep-EDF benchmark dataset containing:

- EEG Signals (Fpz-Cz)
- Respiratory Signals
- Sleep Stage Labels

### Sleep Stages

- Wake
- N1
- N2
- N3
- REM

### Dataset Source

https://physionet.org/content/sleep-edfx/

---

## Methodology

### 1. Signal Preprocessing

- Bandpass Filtering (0.3–35 Hz)
- Z-score Normalization
- Artifact Removal
- Signal Synchronization

### 2. Feature Extraction

Multi-scale 1D CNN encoders learn:

- Temporal EEG Patterns
- Respiratory Dynamics
- Sleep Transition Characteristics

### 3. Gated Attention Fusion

A learnable attention mechanism dynamically weights:

- EEG Features
- Respiratory Features

to generate a unified latent representation.

### 4. Uncertainty Quantification

Monte Carlo Dropout performs multiple stochastic forward passes to estimate:

- Predictive Mean
- Predictive Variance
- Confidence Intervals

### 5. Risk Profiling

The framework predicts:

- Dementia Risk Index
- Stroke Risk Index

based on sleep-related biomarkers.

---

## Results

| Metric | Score |
|----------|----------|
| Accuracy | 85.2% |
| Precision | 90.0% |
| Recall | 88.0% |
| Macro F1-Score | 83.0% |
| Cohen's Kappa | 0.79 |

---

## Ablation Study

| Configuration | Accuracy |
|--------------|----------|
| Full Model | 85.2% |
| EEG Only | 81.7% |
| Without MC Dropout | 82.5% |

---

## Novel Contributions

- Novel EEG–Respiration Gated Attention Fusion
- Uncertainty-Aware Sleep Staging Framework
- Probabilistic Health Risk Profiling
- Confidence-Aware Clinical Predictions
- Efficient Deployment on Consumer-Grade GPUs

---

## Technology Stack

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-Learn
- Matplotlib

---

## Project Structure

```text
project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│   ├── eeg_encoder.py
│   ├── resp_encoder.py
│   ├── fusion.py
│   └── sleep_model.py
│
├── training/
│   ├── train.py
│   └── evaluate.py
│
├── utils/
│   ├── preprocessing.py
│   └── uncertainty.py
│
├── notebooks/
│
├── results/
│
├── requirements.txt
│
└── README.md
```

---

## Installation

```bash
git clone https://github.com/yourusername/Uncertainty-Aware-Multimodal-Sleep-Staging.git

cd Uncertainty-Aware-Multimodal-Sleep-Staging

pip install -r requirements.txt
```

---

## Training

```bash
python training/train.py
```

---

## Evaluation

```bash
python training/evaluate.py
```

---

## Future Work

- Integration with SHHS Dataset
- Integration with MESA Dataset
- Bayesian Neural Networks
- Deep Ensemble Methods
- Real-Time Wearable Deployment
- Clinical Validation Studies

---

## Author

### Akhilesh Manubolu

Researcher | AI & Healthcare Analytics

---

## Citation

```bibtex
@article{manubolu2025sleepframework,
  title={Uncertainty-Aware Multimodal Probabilistic Framework for Sleep Staging and Health Risk Profiling},
  author={Manubolu, Akhilesh},
  year={2025}
}
```

---

## License

This project is released under the MIT License.
