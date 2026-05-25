# 📰 News Topic Classifier Using BERT (AG News Dataset)

## 📌 Overview

This project focuses on building a **news topic classification system** using a transformer-based deep learning model. The goal is to automatically categorize news headlines into predefined topics such as World, Sports, Business, and Science/Technology.

The model is fine-tuned using the **AG News dataset** from Hugging Face and leverages a pre-trained transformer model (DistilBERT/BERT) to perform text classification. The workflow includes tokenization, dataset preprocessing, model fine-tuning, evaluation, and deployment using a simple Gradio interface for real-time predictions.

This project demonstrates the practical application of **Natural Language Processing (NLP)** and **Transfer Learning** for real-world text classification tasks.

---

## 🎯 Objectives

- Load and preprocess the AG News dataset
- Tokenize text data using Hugging Face Tokenizer
- Fine-tune a pre-trained transformer model (DistilBERT/BERT)
- Evaluate model performance using Accuracy and F1-score
- Build a simple deployment interface using Gradio

---

## 🧠 Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Scikit-learn
- Gradio
- Google Colab

---

## 📊 Dataset

**AG News Dataset**  
Contains news articles categorized into 4 classes:
- World
- Sports
- Business
- Sci/Tech

Source: Hugging Face Datasets

---

## ⚙️ Methodology

1. Load AG News dataset using Hugging Face
2. Tokenize text using pre-trained tokenizer
3. Load pre-trained transformer model
4. Fine-tune model on training dataset
5. Evaluate using Accuracy and F1-score
6. Deploy model using Gradio for live predictions

---

## 📈 Evaluation Metrics

- Accuracy Score
- F1 Score (Weighted Average)

---

## 🚀 Conclusion

In this project, a transformer-based news classification model was successfully developed using the AG News dataset. The pre-trained DistilBERT model was fine-tuned to classify news headlines into four categories with high accuracy.

The project demonstrates the effectiveness of **transfer learning in NLP**, where pre-trained language models can be adapted to downstream tasks with minimal training effort. The evaluation results show that transformer models significantly outperform traditional machine learning approaches in text classification tasks.

Additionally, a simple Gradio-based interface was implemented to enable real-time predictions, making the model interactive and ready for demonstration purposes.

Overall, this project provides practical experience in **NLP, deep learning, model fine-tuning, and deployment**, making it a strong addition to an AI/ML portfolio.

---

## 👨‍💻 Author

Muhammad Ahsan
