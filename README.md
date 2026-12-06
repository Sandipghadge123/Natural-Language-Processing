# 🧠 Natural Language Processing (NLP)
### Text Emotion Classification using Machine Learning

A hands-on **Natural Language Processing (NLP)** project focused on identifying emotions from textual data using Python, text preprocessing techniques, feature extraction, and Machine Learning classification algorithms.

This repository contains a practical implementation of **Text Emotion Classification**, along with NLP study notes and a labeled text dataset.

## 📌 Project Overview

Human language expresses emotions such as happiness, sadness, anger, and fear. Understanding these emotions computationally is an important application of Natural Language Processing.

This project explores how Machine Learning algorithms can classify text into predefined emotion categories.

**Key objectives:**
- Process and clean unstructured text data.
- Convert textual information into numerical features.
- Train Machine Learning classification models.
- Predict emotion categories from text.
- Compare classification performance using accuracy.

## 📂 Repository Structure

```text
Natural-Language-Processing/
│
├── NLP/
│   ├── finalproject.ipynb
│   ├── train.txt
│   └── NLP Notes.pdf
│
├── README.md
└── .gitignore
```

## 🎯 Emotion Classification

The dataset contains text samples labeled with six emotion categories.

| Emotion | Example |
|---|---|
| 😊 Joy | I feel very happy today |
| 😢 Sadness | I am feeling lonely |
| 😡 Anger | I am extremely frustrated |
| 😨 Fear | I feel scared |
| ❤️ Love | I feel romantic |
| 😲 Surprise | I am completely amazed |

The examples above illustrate the classification task.

## 🔄 Machine Learning Workflow

### 1. Data Loading

The project loads the labeled dataset using Pandas.

- Input file: `train.txt`
- Text column: `text`
- Target column: `emotion`
- Format: Semicolon-separated text and emotion labels

### 2. Text Preprocessing

The notebook implements several preprocessing techniques:

- Lowercase conversion
- Punctuation removal
- Number removal
- Non-ASCII character removal
- Stopword removal using NLTK
- Emotion label encoding

These steps prepare the text for Machine Learning models.

### 3. Feature Extraction

Two text vectorization techniques are implemented.

**Bag of Words (BoW)**

Uses `CountVectorizer` to represent text based on word frequencies.

**TF-IDF**

Uses `TfidfVectorizer` to represent text using term frequency and inverse document frequency.

### 4. Model Training

The notebook trains and evaluates the following models:

| Algorithm | Feature Extraction |
|---|---|
| Multinomial Naive Bayes | Bag of Words |
| Multinomial Naive Bayes | TF-IDF |
| Logistic Regression | TF-IDF |

### 5. Model Evaluation

The dataset is divided into:

- **80% Training Data**
- **20% Testing Data**

Model performance is evaluated using **Accuracy Score** from Scikit-learn.

The notebook prints accuracy scores for the implemented approaches, allowing their results to be compared.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Dataset processing |
| NumPy | Numerical computing |
| NLTK | Natural Language Processing |
| Scikit-learn | Machine Learning |
| CountVectorizer | Bag of Words |
| TfidfVectorizer | TF-IDF |
| MultinomialNB | Naive Bayes classification |
| LogisticRegression | Classification |
| Matplotlib | Visualization library |
| Seaborn | Statistical visualization library |
| Jupyter Notebook | Interactive development |

## 📚 NLP Study Notes

The repository also includes `NLP Notes.pdf`, covering important text feature extraction concepts:

- One-Hot Encoding
- Bag of Words
- N-grams
- TF-IDF
- Word Embeddings
- Introduction to Word2Vec and Transformer-based representations

The notes support the theoretical understanding of NLP feature extraction.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Sandipghadge123/Natural-Language-Processing.git
```

### 2. Navigate to the Project

```bash
cd Natural-Language-Processing
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn nltk scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

`NLP/finalproject.ipynb`

Make sure `train.txt` is accessible from the notebook's working directory.

### 5. Run the Notebook

Execute the notebook cells sequentially to:

1. Load the dataset.
2. Preprocess the text.
3. Convert text into numerical features.
4. Train classification models.
5. Evaluate prediction accuracy.

## 🌍 Potential Real-World Applications

Text emotion classification can be explored for:

- Customer feedback analysis
- Social media sentiment and emotion analysis
- Product review analysis
- Conversational AI research
- User experience analytics

These are potential applications of the techniques demonstrated, not deployed features of this repository.

## 🎯 Learning Outcomes

Through this project, I explored:

- Natural Language Processing fundamentals
- Text cleaning and preprocessing
- Feature extraction using BoW and TF-IDF
- Supervised Machine Learning for text classification
- Naive Bayes and Logistic Regression
- Model evaluation and comparison
- Working with labeled text datasets

## 🔮 Future Improvements

- Add Precision, Recall, and F1-score evaluation.
- Generate confusion matrices.
- Experiment with SVM and other classifiers.
- Implement Word2Vec embeddings.
- Explore LSTM and Transformer-based models.
- Develop an interactive emotion prediction application.
- Add model deployment and inference functionality.

## 👨‍💻 Author

**Sandip Narsing Ghadge**

B.Tech — Artificial Intelligence & Data Science

Vishwakarma Institute of Information Technology (VIIT), Pune

**GitHub:** https://github.com/Sandipghadge123

---

⭐ If you find this repository useful, consider giving it a star!
