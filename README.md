# CS6910 Assignment 3: Sequence-to-Sequence Learning for Transliteration

## Authors

* Name: 1. M. BHUVANESWARI
* Roll Number: 25VV1D8806
* Name: 2. SRAVANI
* Roll Number: 25VV1D8807
*  Name: V. RAMYA
* Roll Number: 25VV1D8814

## Course Information

CS6910 - Fundamentals of Deep Learning

## Project Overview

This assignment implements character-level transliteration using Sequence-to-Sequence (Seq2Seq) neural networks. The objective is to convert Romanized words into their corresponding native language script using deep learning models.

Two architectures have been implemented and evaluated:

1. Vanilla Seq2Seq Model
2. Attention-Based Seq2Seq Model

The performance of both models is compared using validation and test accuracy metrics.

---

## Dataset

The Dakshina Dataset was used for training and evaluation.

Dataset Features:

* Source Language: Romanized text
* Target Language: Native script text
* Character-level transliteration
* Separate training, validation, and test splits

Dataset Structure:

* train.tsv
* dev.tsv
* test.tsv

---

## Project Structure

```text
Assignment3_Transliteration.ipynb
README.md
predictions/
predictions_attention/
models/
results/
```

Folder Description:

* predictions/ : Vanilla model predictions
* predictions_attention/ : Attention model predictions
* models/ : Saved model checkpoints
* results/ : Evaluation outputs and visualizations

---

## Model Architectures

### 1. Vanilla Seq2Seq

Components:

* Encoder GRU/LSTM
* Decoder GRU/LSTM
* Embedding Layer
* Teacher Forcing

Workflow:

Input Sequence → Encoder → Context Vector → Decoder → Output Sequence

---

### 2. Attention-Based Seq2Seq

Additional Components:

* Bahdanau-style Attention
* Context Vector Computation
* Attention Weight Visualization

Workflow:

Input Sequence → Encoder → Attention Decoder → Output Sequence

Benefits:

* Better alignment between input and output characters
* Improved handling of longer sequences
* More interpretable predictions

---

## Hyperparameters

### Vanilla Model

| Parameter      | Value            |
| -------------- | ---------------- |
| Embedding Size | 256              |
| Hidden Size    | 512              |
| Batch Size     | 64               |
| Learning Rate  | 0.001            |
| Epochs         | 25               |
| Optimizer      | Adam             |
| Loss Function  | CrossEntropyLoss |

### Attention Model

| Parameter      | Value            |
| -------------- | ---------------- |
| Embedding Size | 256              |
| Hidden Size    | 512              |
| Batch Size     | 64               |
| Learning Rate  | 0.001            |
| Epochs         | 25               |
| Optimizer      | Adam             |
| Loss Function  | CrossEntropyLoss |

---

## Installation

Clone the repository:

```bash
git clone https://github.com/USERNAME/cs6910_assignment3.git
cd cs6910_assignment3
```

Install dependencies:

```bash
pip install torch
pip install numpy
pip install pandas
pip install matplotlib
pip install seaborn
pip install tqdm
```

Or:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Open:

```bash
Assignment3_Transliteration.ipynb
```

Run all notebook cells sequentially.

The notebook performs:

1. Dataset Loading
2. Vocabulary Construction
3. Data Preprocessing
4. Model Training
5. Validation
6. Testing
7. Prediction Generation
8. Attention Visualization

---

## Evaluation Metrics

The following metrics are reported:

* Training Loss
* Validation Loss
* Validation Accuracy
* Test Accuracy

Character-level accuracy is used to evaluate transliteration performance.

---

## Results

### Vanilla Seq2Seq

* Test Accuracy: XX.XX %

### Attention Seq2Seq

* Test Accuracy: XX.XX %

### Improvement

* Difference between Attention and Vanilla model performance.

---

## Attention Visualization

Attention heatmaps are generated to analyze alignment between source and target characters.

These visualizations help understand how the model focuses on different input characters while generating output sequences.

---

## Files Generated

After execution:

```text
predictions/predictions.csv
predictions_attention/predictions.csv
```

Each file contains:

* Input Word
* Target Word
* Predicted Word
* Correct/Incorrect Indicator

---

## Reproducibility

To reproduce the results:

1. Download the Dakshina dataset.
2. Place train/dev/test files in the dataset directory.
3. Install required packages.
4. Run all notebook cells.
5. Evaluate generated predictions and accuracies.

---

## Acknowledgements

* CS6910 Course Team
* Dakshina Dataset Authors
* PyTorch Documentation

---

## License

This repository is created solely for academic and educational purposes as part of CS6910 Assignment 3.
