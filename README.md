# Next Word Prediction using Deep Learning ✍️🤖

This project implements a **Next Word Prediction model** using **Deep Learning (Keras Sequential Model)**.  
The model learns to predict the next word in a sentence based on context, using tokenized text data.  

---

## 📌 Project Overview
- Preprocesses text data by **tokenization** and creating input-output word pairs.  
- Uses **Neural Network architecture** with embedding and dense layers to learn word patterns.  
- Trains the model using **categorical cross-entropy loss** and **Adam optimizer**.  
- Predicts the **next word** for a given sentence fragment.  

---

## 🚀 Technologies Used
- Python 3  
- TensorFlow / Keras  
- NumPy  

---

## 📂 Project Structure
```
next_word_prediction/
│── Predicting_Next_Word.ipynb   # Main Jupyter Notebook
│── README.md                    # Project Documentation
│── dataset/                     # Training text data (if any)
│── saved_model/                 # Trained model (optional)
```

---

## ⚙️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/next-word-prediction.git
   cd next-word-prediction
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook and run:
   ```bash
   jupyter notebook Predicting_Next_Word.ipynb
   ```

---

## 📊 Example Usage
Input:  
```
"The quick brown"
```  
Prediction:  
```
"fox"
```

---

## 🔮 Future Improvements
- Use **LSTM/GRU layers** for better sequence modeling.  
- Train on larger corpora (Wikipedia, Books dataset).  
- Deploy as a **web app** for interactive predictions.  

---

## 📜 License
This project is licensed under the **MIT License**.  
