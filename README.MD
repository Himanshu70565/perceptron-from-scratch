# Perceptron from Scratch

A Python implementation of a **Perceptron binary classifier from scratch**, with experiments to evaluate how the number of training epochs affects classification accuracy.

## Overview

The project implements the Perceptron learning algorithm and evaluates it on a binary classification dataset containing three continuous features.

The main experiment investigates the effect of different numbers of training epochs on test-set performance.

## Dataset

The dataset contains:

* `attrib1`
* `attrib2`
* `attrib3`
* `class` — binary target (`0` or `1`)

The repository includes separate training and test datasets.

```text
data/
├── SeaSynTrain.csv
└── SeaSynTest.csv
```

## Experiment

The Perceptron is trained using the following epoch values:

```text
1, 5, 10, 15, 20, 50, 60, 80, 100, 120, 150, 200
```

For each configuration, the model is evaluated using **classification accuracy** on the test dataset.

## Project Structure

```text
.
├── perceptron.ipynb
├── data/
│   ├── SeaSynTrain.csv
│   └── SeaSynTest.csv
└── README.md
```

## Requirements

* Python 3.9+
* Jupyter Notebook
* NumPy
* Pandas
* Scikit-learn

Install the required packages:

```bash
pip install numpy pandas scikit-learn jupyter
```

## How to Run

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `perceptron.ipynb` and run the cells from top to bottom.

The notebook trains the Perceptron with different epoch configurations and reports the corresponding test accuracy.
