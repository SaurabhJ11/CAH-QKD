# CAH-QKD

Context Adaptive Hybrid Quantum Key Distribution (CAH-QKD) — a machine learning system that recommends the best Quantum Key Distribution protocol for a given quantum hardware platform, link distance, and noise level, predicting secure key rate and transmission efficiency across 10 QKD protocols (BB84, BBM92, SARG04, Six-State, Decoy-BB84, E91, B92, AB-QKD, DS6-QKD, EEPM-QKD).

## Structure

- [`Final Model/`](Final%20Model/README.md) — the trained recommendation model, training/prediction scripts, and project writeup.
- [`ML Model Training/`](ML%20Model%20Training/README.md) — the training pipeline (data loading, feature engineering, XGBoost training, evaluation) used to produce the model.
- [`Final Website/`](Final%20Website/README.md) — the web app for interacting with the model.

See each folder's own README for setup and usage instructions.
