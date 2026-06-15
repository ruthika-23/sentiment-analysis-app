# 📊 Product Review Sentiment Analysis

A Streamlit-based web application that analyzes product reviews from PDF files and classifies them into Positive, Negative, and Neutral sentiments using Natural Language Processing (NLP).

## 🚀 Live Demo

https://sentiment-analysis-app-kyd2wter7aw3gguzgfgtev.streamlit.app/

## 📌 Features

- Upload PDF files containing product reviews
- Automatic text extraction from PDF documents
- Sentiment classification:
  - Positive
  - Negative
  - Neutral
- Polarity score calculation using TextBlob
- Interactive visualizations using Plotly:
  - Pie Chart
  - Bar Chart
  - Histogram
- Review filtering by sentiment
- Individual review analysis
- CSV export functionality

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- PyPDF2
- TextBlob
- Plotly

## 📂 Project Structure

```
sentiment-analysis-app/
│
├── app.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/ruthika-23/sentiment-analysis-app.git
cd sentiment-analysis-app
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## 📊 How It Works

1. Upload a PDF file containing product reviews.
2. The application extracts text from the PDF.
3. Reviews are separated automatically.
4. TextBlob calculates sentiment polarity.
5. Reviews are classified as:
   - Positive
   - Negative
   - Neutral
6. Interactive charts and statistics are displayed.
7. Results can be downloaded as CSV.

## 📸 Screenshots

### Dashboard Features
- Sentiment Distribution Pie Chart
- Sentiment Count Bar Chart
- Polarity Score Histogram
- Review Details Table
- Individual Review Analysis

## 🎯 Future Enhancements

- Word Cloud Generation
- Aspect-Based Sentiment Analysis
- Multi-language Support
- Machine Learning Models (BERT, RoBERTa)
- Real-time Review Analysis

## 👩‍💻 Author

Ruthika

## 📄 License

This project is created for educational and learning purposes.
