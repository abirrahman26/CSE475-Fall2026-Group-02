# CSE475 Fall2026 Group 02

**Transformer-Based Text Classification on BnSentMix (Bengali–English Code-Mixed Sentiment Analysis)**

CSE475 Machine Learning · East West University · Fall 2026 · Course Section 3 · Group 02

## Group Details

| Student ID | Name | Main contribution | Share |
|---|---|---|---|
| 2023-3-60-223 | Md. Abir Rahman | Code for the training pipeline (dataset class, data loaders, training loop, early stopping); fine-tuning of mBERT and BanglaBERT on Kaggle; Kaggle notebook setup and public release; Methodology section of the report | 25% |
| 2023-3-60-209 | Rafi Ahamed | Code for data loading, cleaning, label mapping and the stratified split; exploratory data analysis and word cloud figures; upload of the dataset to Kaggle; Dataset Description and Preprocessing sections of the report | 25% |
| 2023-3-60-205 | Tasnia Tarannum Roza | Code for test-set evaluation (classification reports, confusion matrices, loss curves, model comparison); Introduction and Results sections of the report; LaTeX formatting and final editing of the report | 25% |
| 2023-3-60-210 | Abu Raihan | Code for the error analysis (errors by class and length, misclassified examples); GitHub repository management (structure, README, results files, requirements); Comparison and Error Analysis and Conclusion sections of the report; proofreading | 25% |

## Dataset

| | |
|---|---|
| **Name** | BnSentMix: A Diverse Bengali-English Code-Mixed Dataset for Sentiment Analysis |
| **Task** | Sentiment analysis, 4 classes (Positive, Negative, Neutral, Mixed) |
| **Language** | Code-mixed Bengali–English (mostly Banglish in Roman script) |
| **Official source** | https://huggingface.co/datasets/rifat101/BnSentMix (MIT licence) |
| **Kaggle copy used** | https://www.kaggle.com/datasets/sakinofbd/bnsentmix-dataset |
| **Size** | 20,015 rows raw → 19,790 after removing duplicates and conflicting labels |
| **Split** | Stratified 70 / 15 / 15 (13,853 / 2,968 / 2,969), seed 42 |

## Public Kaggle Notebook

https://www.kaggle.com/code/sakinofbd/cse475-fall2026-group-02

## Results (held-out test set)

| Model | Hugging Face ID | Accuracy | Macro F1 | Weighted F1 | Best epoch | Train time |
|---|---|---|---|---|---|---|
| mBERT | `bert-base-multilingual-cased` | 72.55% | 70.24% | 72.37% | 9 | 28.8 min |
| **BanglaBERT** | `csebuetnlp/banglabert` | **76.39%** | **73.02%** | **76.23%** | 16 | 26.6 min |

Both models meet the requirement of more than 70% test accuracy and macro F1. BanglaBERT is the better model overall. Both models find the minority **Mixed** class hardest (F1 0.596 for mBERT, 0.577 for BanglaBERT).

**Per-class test F1:**

| Class | mBERT | BanglaBERT |
|---|---|---|
| Positive | 0.7654 | 0.7927 |
| Negative | 0.7338 | 0.7917 |
| Neutral | 0.7147 | 0.7598 |
| Mixed | 0.5957 | 0.5767 |

## Training Setup

Both models are trained with the same pipeline:

- AdamW, learning rate 3e-5, weight decay 0.01
- Linear learning-rate schedule with 10% warm-up
- Batch size 32, max length 128 tokens
- Up to 20 epochs, early-stopping patience 15 on validation macro F1, best checkpoint restored before testing
- Class-weighted cross-entropy, FP16 mixed precision, gradient clipping 1.0, seed 42
- Hardware: Kaggle NVIDIA Tesla T4 GPU

## Repository Structure

```
CSE475 Fall2026 Group 02/
├── README.md
├── notebooks/
│   └── CSE475 Fall2026 Group 02.ipynb
├── report/
│   ├── CSE475 Fall2026 Group 02 Report.pdf
│   └── source/
├── results/
│   ├── wordcloud.png
│   ├── eda_class_distribution.png
│   ├── eda_charecters_per_text.png
│   ├── eda_words_per_text.png
│   ├── mbert_confusion_matrices.png
│   ├── banglabert_confusion_matrices.png
│   ├── mbert_loss_curves.png
│   ├── banglabert_loss_curves.png
│   ├── model_comparison.png
│   └── *.csv   (metrics summary, per-class F1, classification reports, histories, splits, test predictions)
└── requirements.txt
```

## How to Reproduce

1. Open the Kaggle notebook and click **Copy & Edit**.
2. Add the dataset `sakinofbd/bnsentmix-dataset`.
3. Set the accelerator to **GPU T4** and turn Internet on.
4. Click **Run All**. All metrics, plots and CSVs are written to `/kaggle/working/results/`.

## References and Links

1. S. Alam, M. F. Ishmam, N. H. Alvee, M. S. Siddique, M. A. Hossain, A. R. M. Kamal. *BnSentMix: A Diverse Bengali-English Code-Mixed Dataset for Sentiment Analysis*. In Proceedings of the First Workshop on Language Models for Low-Resource Languages, pp. 68–77, January 2025.
2. Official dataset (Hugging Face): https://huggingface.co/datasets/rifat101/BnSentMix
3. Dataset copy used in this project (Kaggle): https://www.kaggle.com/datasets/sakinofbd/bnsentmix-dataset
4. Public Kaggle notebook: https://www.kaggle.com/code/sakinofbd/cse475-fall2026-group-02
5. GitHub repository: https://github.com/abirrahman26/CSE475-Fall2026-Group-02
