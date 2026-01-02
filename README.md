# Fine-Tuning DistilBERT for Textual Emotion Recognition

This project demonstrates how to fine-tune a pretrained **DistilBERT** model
for **emotion classification** using the Hugging Face **Emotion Dataset**.
The goal is to classify text into emotion categories such as **joy, sadness,
anger, fear, love, and surprise**.

The project follows a complete NLP pipeline, from dataset exploration to
model training and evaluation.

---

## 📌 Project Overview

- **Task:** Multi-class text classification
- **Model:** distilbert-base-uncased
- **Dataset:** Hugging Face Emotion Dataset
- **Frameworks:** Hugging Face Transformers, Datasets
- **Evaluation Metrics:** Accuracy, Weighted F1-score

---

## 📂 Dataset

The dataset is loaded from Hugging Face:

- **Name:** Emotion Dataset
- **Splits:** Train, Validation, Test
- **Labels:** joy, sadness, anger, fear, love, surprise

Each sample contains:
- `text`: Input sentence
- `label`: Encoded emotion label

---

## 🧠 Model Architecture

- **Base Model:** DistilBERT (Transformer encoder)
- **Head:** Sequence classification head
- **Hidden Size:** 768
- **Output:** Probability distribution over emotion classes

The model is fine-tuned using supervised learning.

---

## ⚙️ Training Configuration

- **Epochs:** 2
- **Learning Rate:** 2e-5
- **Batch Size:** 64
- **Optimizer:** AdamW
- **Evaluation Strategy:** Per epoch
- **Logging:** Disabled (no external services)

---

## 📊 Evaluation Metrics

The model is evaluated using:

- **Accuracy:** Measures overall classification correctness
- **Weighted F1-score:** Handles class imbalance effectively

These metrics are computed using `scikit-learn`.

---

## 🚀 How to Run the Project

### 1️⃣ Install dependencies
```bash
pip install transformers datasets torch scikit-learn numpy matplotlib
```

### 2️⃣ Run the notebook

Open and execute the notebook from top to bottom:
```
Fine_Tunning_DistilBERT_for_Textual_Emotion_Recognition.ipynb
```

## 💾 Model Saving

After training, the fine-tuned model and tokenizer are saved locally and can be
reused for inference or further fine-tuning.

---

## 📈 Results

The fine-tuned DistilBERT model achieves strong performance on the emotion
classification task, demonstrating the effectiveness of pretrained
transformer models on NLP tasks with limited labeled data.

---

## 🔮 Future Improvements

- Hyperparameter tuning  
- Confusion matrix visualization  
- Class-wise F1-score analysis  
- Model deployment as an API  

---

## 🙌 Acknowledgements

- Hugging Face Transformers & Datasets  
- DistilBERT by Google Research  
- Emotion Dataset contributors  
