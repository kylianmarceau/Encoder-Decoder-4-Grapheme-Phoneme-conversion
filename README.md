# CSC3042F Assignment 2
submission for the grapheme-to-phoneme sequence modelling assignment. The notebook trains and compares three from-scratch LSTM encoder - decoder models:
- no context after decoder initialisation
- fixed encoder context at every decoder step
- dot-product attention

## Files
- `assignment2.ipynb` -  main notebook with preprocessing, training, tuning, evaluation, plots, and attention heatmaps.
- `final_report.pdf` -  final report with the main results and discussion.
- `README.md` -  this file.

## Data
The dataset files should be placed in a folder called `data` in the same directory as the notebook:
```text
data/g2p_train.csv
data/g2p_val.csv
data/g2p_test.csv
```

The notebook also checks for `data/g2p_valid.csv` if `g2p_val.csv` is not found.

## Requirements

I used Python with these libraries:

```text
torch
pandas
numpy
matplotlib
jupyter
```

## Running the full notebook

Open `assignment2.ipynb` and run all cells from top to bottom. A GPU is recommended although the code will run fine on cpu, i used mps the applesilicon  gpu accelerator.

The notebook builds the vocabularies from the training split only, uses the fixed special -token indices required in the brief, and does not use PyTorch's built-in recurrent layers.
