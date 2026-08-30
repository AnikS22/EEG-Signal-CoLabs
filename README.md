# Feeling the Frequency — Decoding Emotions through EEG

Machine-learning models that classify emotional state (happy vs. sad) from raw
EEG brain-signal data. Built as a science-fair research project.

- **Dataset:** BS-HMS (per-patient EEG recordings)
- **Models compared:** Random Forest · KNN · MLP
- **Best result:** Random Forest ≈ **89%** accuracy — the top performer of the three
- **Recognition:** 3rd Place, Regional Science & Engineering Fair (2025)

## What's here

This repo is the working set of Colab notebooks from the project. Each
`NNAnik_Single_patient_Brain_Signal_Training.ipynb` is one training/evaluation
run on a single patient's EEG recording, numbered in the order they were worked
through — so the collection doubles as a record of how the approach evolved
across subjects. `..._Model__Evaluation.ipynb` notebooks hold the held-out
evaluation for a given patient.

## Method (short version)

1. Load a patient's EEG recording from the BS-HMS dataset.
2. Extract per-window features from the signal.
3. Train Random Forest, KNN, and MLP classifiers on happy-vs-sad labels.
4. Compare accuracy; Random Forest generalized best.

## Reproducing

Open any notebook in Google Colab, point the data path at your copy of the
BS-HMS dataset, and run top to bottom. No local setup required.

## Why it exists

A first hands-on look at how far off-the-shelf classifiers can go on surface
EEG — relevant to affective computing, BCIs, and emotion-aware systems.
