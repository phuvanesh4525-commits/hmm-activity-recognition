# Human Activity Recognition with Hidden Markov Models

MSc Integrated Data Science project. Classifies human activities from smartphone
sensor signals using Gaussian HMMs (one HMM per activity, `hmmlearn`).

## Dataset
[UCI HAR Dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones).
It is downloaded automatically inside the notebook and is not stored in this repo.

## How to run
1. Open `hmm_dbn_activity_recognition.ipynb` in Google Colab.
2. Run all cells top to bottom (installs `hmmlearn`, downloads the data).

## Method
- Train one GaussianHMM per activity
- Classify test sequences by highest log-likelihood
- Tune number of hidden states, inspect states with Viterbi

Notebook outputs are cleared to keep the file small; re-run to see the results.
