# mT5-Small: Multilingual Text Summarization

[![Hugging Face Model](https://img.shields.io/badge/🤗_Hugging_Face-Model-yellow)]((https://huggingface.co/Gharby/mt5-small-finetuned-amazon-en-es))
[![Transformers](https://img.shields.io/badge/🤗_Transformers-Models-blue)](https://huggingface.co/docs/transformers)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)

**Hugging Face Model:**  https://huggingface.co/Gharby/mt5-small-finetuned-amazon-en-es

## Project Overview

This project focuses on fine-tuning Google's **mT5-Small** multilingual sequence-to-sequence Transformer model for abstractive text summarization using the Amazon Reviews dataset.

The primary objective is to improve the summarization capabilities of the pretrained model through task-specific fine-tuning and compare its performance against the original pretrained checkpoint.

The project covers the complete NLP workflow, including data preprocessing, tokenization, baseline evaluation, model fine-tuning, and performance evaluation using ROUGE metrics.

## Model Description

- **Base Model:** [google/mt5-small](https://huggingface.co/google/mt5-small)
- **Architecture:** Multilingual T5 (mT5)
- **Task:** Abstractive Text Summarization
- **Framework:** Hugging Face Transformers
- **Training Approach:** Full Fine-tuning
- **Dataset:** Amazon Reviews
- **Training Environment:** Kaggle GPU

## Dataset

The Amazon Reviews dataset was divided into three subsets:

| Dataset Split | Number of Examples |
|---|---:|
| Training | 228,256 |
| Validation | 5,765 |
| Testing | 5,714 |
| **Total** | **239,735** |

The dataset was used to train and evaluate the model's ability to generate concise summaries from review text.

## Training Configuration

The pretrained mT5-Small model was fine-tuned using Hugging Face's `Seq2SeqTrainer`.

| Parameter | Value |
|---|---|
| Base Model | google/mt5-small |
| Learning Rate | 5.6e-5 |
| Weight Decay | 0.01 |
| Evaluation Strategy | Every Epoch |
| Saving Strategy | Every Epoch |
| Best Model Selection | Lowest Validation Loss |
| Generation During Evaluation | Enabled |
| Training Platform | Kaggle GPU |

## Baseline vs. Fine-tuned Model

To measure the effectiveness of fine-tuning, the original pretrained `google/mt5-small` model was evaluated against the fine-tuned model using the same test dataset.

### Evaluation Results

| Metric | Baseline Model | Fine-tuned Model |
|---|---:|---:|
| Test Loss | 21.5620 | 2.5551 |
| ROUGE-1 | 0.002122 | 0.2113 |
| ROUGE-2 | 0.000294 | 0.1187 |
| ROUGE-L | 0.002063 | 0.2025 |
| ROUGE-Lsum | 0.002075 | 0.2028 |

### Performance Analysis

Fine-tuning resulted in substantial improvements across all evaluation metrics:

- **Test Loss:** Reduced by approximately 88.15%, indicating improved prediction performance.
- **ROUGE-1:** Increased significantly, demonstrating better unigram overlap with reference summaries.
- **ROUGE-2:** Improved considerably, showing better matching of consecutive word sequences.
- **ROUGE-L:** Demonstrated improved alignment between generated and reference summaries.
- **ROUGE-Lsum:** Showed better summary-level textual overlap.

These results demonstrate the effectiveness of task-specific fine-tuning compared with using the original pretrained checkpoint without fine-tuning.

## Evaluation Metrics

The model was evaluated using the following metrics:

- **Loss:** Measures the difference between predicted token probabilities and reference summaries. Lower values indicate better performance.
- **ROUGE-1:** Measures unigram overlap between generated and reference summaries.
- **ROUGE-2:** Measures bigram overlap.
- **ROUGE-L:** Measures the longest common subsequence between generated and reference summaries.
- **ROUGE-Lsum:** Measures summary-level sentence overlap using the ROUGE-L approach.

## How to Use

You can load and use the fine-tuned model directly through the Hugging Face Transformers library.

### Installation

```bash
pip install transformers torch sentencepiece
```

### Inference

```python
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM

model_name = "YOUR_USERNAME/mt5-small-finetuned-amazon-en-es"

# Load tokenizer and model
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSeq2SeqLM.from_pretrained(model_name)

# Input text
text = "Your review text here."

# Tokenize input
inputs = tokenizer(
    text,
    return_tensors="pt",
    truncation=True
)

# Generate summary
outputs = model.generate(
    **inputs,
    max_new_tokens=64,
    num_beams=4,
    early_stopping=True
)

# Decode generated summary
summary = tokenizer.decode(
    outputs[0],
    skip_special_tokens=True
)

print("Generated Summary:", summary)
```

Replace `YOUR_USERNAME/mt5-small-finetuned-amazon-en-es` with your actual Hugging Face model repository ID.

## Project Structure

```text
mt5-multilingual-summarization/
│
├── README.md
└── mt5_summarization_training.ipynb
```

The Jupyter Notebook contains the complete implementation, including:

- Dataset loading and exploration.
- Data preprocessing and tokenization.
- Baseline model evaluation.
- Model fine-tuning.
- Validation and test evaluation.
- ROUGE-based performance comparison.

## Limitations

- The model's performance depends on the quality and language distribution of the input reviews.
- Generalization to other domains has not yet been established.
- Further human evaluation is required before production deployment.

## Future Improvements

Potential improvements include:

- Experimenting with different learning rates and training configurations.
- Optimizing input and output sequence lengths.
- Comparing mT5-Small with larger multilingual Transformer models.
- Improving summary quality through additional evaluation metrics.
- Testing generalization across additional multilingual datasets.
- Exploring inference optimization and deployment.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Hugging Face Evaluate
- mT5-Small
- ROUGE
- Kaggle Notebooks

## Acknowledgments

- [Google](https://huggingface.co/google) for the pretrained mT5-Small model.
- [Hugging Face](https://huggingface.co/) for the Transformers ecosystem.
- Kaggle for providing the GPU training environment.

---

**Author:** Abdulrahman Mostafa

**Project:** Multilingual Text Summarization

**Base Model:** google/mt5-small

**Fine-tuned Model:** mT5-Small Fine-tuned on Amazon Reviews
