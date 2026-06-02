# 🎬 FilmCeption - Movie Genre Classifier & Multi-Language Audio Assistant

A machine learning-powered application that classifies movie genres from plot summaries and converts them to speech in multiple languages.

## 📋 Overview

FilmCeption is an intelligent movie analysis system that combines natural language processing, machine learning, and text-to-speech technologies. The system processes movie plot summaries, predicts their genres using a trained classifier, and provides multi-language audio output capabilities.

## ✨ Features

- **Genre Classification**: Automatically predict movie genres from plot summaries using machine learning
- **Multi-Label Classification**: Support for movies with multiple genres
- **Text-to-Speech**: Convert movie summaries to audio in multiple languages
- **Multi-Language Support**: English, Arabic, Urdu, Korean, and Spanish
- **Interactive GUI**: User-friendly interface built with Tkinter
- **Data Processing Pipeline**: Comprehensive data cleaning and preprocessing
- **Model Training**: Logistic Regression with One-vs-Rest strategy for multi-label classification

## 🗂️ Project Structure

```
.
├── data/
│   ├── raw/                          # Raw data files
│   │   ├── movie.metadata.tsv        # Movie metadata
│   │   └── plot_summaries.txt        # Movie plot summaries
│   └── processed/                    # Cleaned and processed data
│       └── cleaned_movie_data.csv    # Preprocessed dataset
├── models/                           # Trained models
│   ├── logreg_genre_classifier.pkl   # Genre classifier model
│   ├── vectorizer.pkl                # TF-IDF vectorizer
│   └── label_binarizer.pkl           # Multi-label binarizer
├── audio_outputs/                    # Generated audio files
├── data_processing.ipynb             # Data preprocessing pipeline
├── model_training.ipynb              # Model training and evaluation
├── translation_audio.ipynb           # Translation and audio generation
├── main.ipynb                        # Main GUI application
└── Project_i22-1707_i22-1758.pdf     # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or higher
- Jupyter Notebook
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd filmception
```

2. Install required dependencies:
```bash
pip install pandas numpy nltk scikit-learn joblib matplotlib seaborn
pip install gtts deep-translator pyttsx3
pip install jupyter
```

3. Download NLTK data:
```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
```

## 📊 Usage

### 1. Data Processing

Run the `data_processing.ipynb` notebook to clean and preprocess the raw data:

- Loads movie metadata and plot summaries
- Parses genre information
- Cleans text (removes stopwords, lemmatization, etc.)
- Outputs cleaned data to `data/processed/cleaned_movie_data.csv`

### 2. Model Training

Run the `model_training.ipynb` notebook to train the genre classifier:

- Loads cleaned data
- Splits data into train/test sets (80/20)
- Applies TF-IDF vectorization (max 5000 features)
- Trains Logistic Regression with One-vs-Rest classifier
- Saves trained models to `models/` directory
- Evaluates model performance

### 3. Translation & Audio Generation

Run the `translation_audio.ipynb` notebook to generate multi-language audio:

- Translates movie summaries to target languages (Arabic, Urdu, Korean, English)
- Generates audio files using Google Text-to-Speech
- Saves audio files to `audio_outputs/` directory

### 4. GUI Application

Run the `main.ipynb` notebook to launch the interactive application:

- Enter movie plot summaries
- Select target language
- Generate audio output
- Predict movie genres

## 🔧 Technical Details

### Data Processing
- **Text Cleaning**: Lowercasing, number removal, punctuation removal, stopword filtering
- **Lemmatization**: Using NLTK's WordNetLemmatizer
- **Genre Parsing**: Converts JSON-like genre strings to lists

### Machine Learning Model
- **Algorithm**: Logistic Regression with One-vs-Rest (OvR) strategy
- **Feature Extraction**: TF-IDF Vectorization (5000 features, English stopwords)
- **Multi-Label**: MultiLabelBinarizer for genre encoding
- **Class Balancing**: Balanced class weights
- **Train/Test Split**: 80/20

### Text-to-Speech
- **Translation**: Google Translator via `deep-translator`
- **TTS Engine**: Google Text-to-Speech (gTTS) and pyttsx3
- **Supported Languages**: English, Arabic, Urdu, Korean, Spanish

## 👥 Authors

**Developed by Zohaib & Anoosha**

## 📝 Dataset

The project uses the CMU Movie Summary Corpus dataset containing:
- Movie metadata (ID, name, release date, revenue, runtime, languages, countries, genres)
- Plot summaries for thousands of movies

## 🎯 Performance

The model is trained on multi-label classification with balanced class weights to handle genre imbalance. Performance metrics include:
- Accuracy
- Precision, Recall, F1-Score per genre
- Multi-label confusion matrix

## 🔮 Future Enhancements

- Add more languages for translation
- Implement deep learning models (LSTM, BERT)
- Add sentiment analysis
- Web-based interface
- Real-time streaming audio
- Integration with movie databases (IMDb, TMDb)

## 📄 License

See the LICENSE file for details.

## 🙏 Acknowledgments

- CMU Movie Summary Corpus for the dataset
- scikit-learn for machine learning tools
- Google Translate API for translation services
- NLTK for natural language processing
