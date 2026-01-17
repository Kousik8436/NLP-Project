# NLP Preprocessing App

A comprehensive web application for Natural Language Processing (NLP) text preprocessing tasks built with Streamlit.

## Features

- **Tokenization**: Sentence, word, and character-level tokenization
- **Text Cleaning**: Lowercase conversion, punctuation removal, stopword removal
- **Stemming**: Porter and Lancaster stemming algorithms
- **Lemmatization**: Part-of-speech aware lemmatization using spaCy
- **Bag of Words**: Word frequency analysis with visualization

## Requirements

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Dependencies
- pandas
- numpy
- scikit-learn
- matplotlib
- streamlit
- keras
- nltk
- spacy

### Additional Setup

1. Download required NLTK data (automatically handled by the app):
   - punkt tokenizer
   - stopwords corpus

2. Install spaCy English model:
   ```bash
   python -m spacy download en_core_web_sm
   ```

## Usage

1. Run the Streamlit application:
   ```bash
   streamlit run nlpProject.py
   ```

2. Open your web browser and navigate to the provided local URL (typically `http://localhost:8501`)

3. Enter your text in the text area

4. Select an NLP technique from the sidebar:
   - **Tokenization**: View sentence, word, and character tokens
   - **Text Cleaning**: Remove punctuation, numbers, and stopwords
   - **Stemming**: Compare Porter and Lancaster stemming results
   - **Lemmatization**: See lemmatized forms with part-of-speech tags
   - **Bag of Words**: Analyze word frequencies with visualization

5. Click "Process Text" to see the results

## Example

Try entering this sample text:
```
Kousik is a student of HIT and he loves his family very much.
```

## Project Structure

```
NLP/
├── nlpProject.py      # Main Streamlit application
├── requirements.txt   # Python dependencies
└── README.md         # Project documentation
```

## Author

Created for NLP text preprocessing demonstrations and educational purposes.