# 🎭 Multimodal Sentiment Analysis using Text, Audio, and Video Fusion (CMU-MOSI)

## 📌 Overview  
This project focuses on multimodal sentiment analysis by integrating text, audio, and video data to understand human emotions more effectively. Using the CMU-MOSI dataset, the model captures semantic, acoustic, and visual features to improve sentiment prediction accuracy.

---

## 🚀 Key Features  
- Text sentiment analysis using BERT/RoBERTa  
- Audio feature extraction using HuBERT  
- Video feature extraction using ResNet18 + Transformer  
- Multimodal fusion techniques (Concat, Add, Gated Attention)  
- Performance evaluation using Accuracy, Precision, Recall, and F1-score  

---

## 🧠 Tech Stack  
- Python  
- PyTorch  
- HuggingFace Transformers  
- OpenCV  
- NumPy, Pandas  

---

## 📂 Dataset  
- CMU-MOSI (Multimodal Opinion Sentiment Intensity Dataset)  
- Contains aligned text, audio, and video data with sentiment labels  

---

## ⚙️ Methodology  

1. Data Preprocessing  
   - Text cleaning and tokenization  
   - Audio signal processing  
   - Video frame extraction  

2. Feature Extraction  
   - BERT/RoBERTa for text embeddings  
   - HuBERT for audio features  
   - ResNet18 for visual features  

3. Multimodal Fusion  
   - Feature-level fusion using concatenation, addition, and attention  

4. Model Training  
   - Optimizer: AdamW  
   - Regularization techniques  
   - Balanced data handling  

5. Evaluation  
   - Accuracy, Precision, Recall, F1-score  

---

## 📈 Results  
- Improved performance compared to single-modality models  
- Robust sentiment prediction using multimodal features  

---

## 📌 Applications  
- Social media sentiment analysis  
- Human-computer interaction  
- Emotion-aware AI systems  
- Customer feedback analysis  

---

## 🔮 Future Work  
- Advanced attention-based fusion models  
- Real-time deployment  
- Web app integration using Streamlit  
  
