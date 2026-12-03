# Mental Health Sentiment Analysis Dashboard

An interactive web dashboard for analyzing sentiment patterns in social media posts related to mental health conditions. Built with Python and Dash, it helps researchers, policymakers, and mental health organizations detect trends and derive actionable insights from mental health discussions.

## Overview

This project processes 49,645 social media statements across seven categories (Anxiety, Depression, Stress, Bipolar, Suicidal, Personality disorder, and Normal) to surface sentiment trends, word patterns, and statistical summaries through a visually rich, multi-page dashboard.

## Features

- **Overview** — Project summary and key dataset metrics
- **Metrics** — Statistical breakdown of word length, subjectivity, and category distribution
- **Sentiment Analysis** — Polarity distribution, intensity, emotional complexity, and treemap views
- **Text Analysis** — Word frequency and bigram analysis per category (with interactive filtering)
- **Data Explorer** — Paginated raw data browser (50 records per page)
- **Results** — Summary findings and links to mental health resources

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Web Framework | Dash |
| Visualizations | Plotly |
| Data Processing | Pandas |
| Sentiment Analysis | TextBlob |
| NLP Preprocessing | NLTK |
| Styling | Custom CSS (Glassmorphism) |

## Dataset

- **Source:** [Kaggle — Sentiment Analysis for Mental Health](https://www.kaggle.com/datasets/suchintikasarkar/sentiment-analysis-for-mental-health)
- **Size:** ~31 MB, 53,043 raw records; the dashboard analyses 49,645 after dropping empty rows, duplicates, and posts over 500 words
- **Columns:** `statement` (post text), `status` (mental health category)
- **Categories:** Anxiety, Depression, Suicidal, Bipolar, Stress, Normal, Personality Disorder

## Project Structure

```
Mental-Health-Sentiment-Analysis/
├── Source Data/
│   └── Combined Data.csv
├── app.py              # Main Dash application and layout
├── functions.py        # Data loading, NLP, and sentiment processing
├── visualizations.py   # Plotly chart builders
├── design.py           # CSS stylesheet (glassmorphism theme)
├── requirements.txt
└── README.md
```

## Installation & Setup

**Prerequisites:** Python 3.9 or higher. Check with `python --version` (Windows) or `python3 --version` (macOS/Linux). If needed, download it from [python.org/downloads](https://www.python.org/downloads/); on Windows, tick **"Add Python to PATH"** during installation.

### 1. Get the project

Clone the repository, or download the ZIP and extract it somewhere easy to find (e.g. `C:\DashboardProject\` on Windows or `~/Desktop/` on macOS/Linux):

```bash
git clone https://github.com/itzadx-sudo/mental-health-sentiment-analysis.git
cd mental-health-sentiment-analysis
```

Make sure the dataset is present at `Source Data/Combined Data.csv`.

### 2. Install dependencies

**Windows (Command Prompt):**
```cmd
pip install -r requirements.txt
python -m textblob.download_corpora
```

**macOS / Linux:**
```bash
pip3 install -r requirements.txt
python3 -m textblob.download_corpora
```

On Ubuntu/Debian, install Python and pip first if needed:
```bash
sudo apt update
sudo apt install python3 python3-pip -y
```

This installs:
- **Dash, Dash Iconify & Plotly** — interactive web dashboard, icons, and charts
- **Pandas** — data loading, cleaning, and manipulation
- **TextBlob & NLTK** — sentiment analysis (polarity and subjectivity) and stopword filtering
- **`re`** — built into Python, used for text cleaning (no installation needed)

### 3. Run the dashboard

From the project folder:

```bash
python app.py      # Windows
python3 app.py     # macOS / Linux
```

When the terminal shows:

```text
Searching for 'Combined Data.csv'...
CLEANING DATA...
Preparing your Dashboard...
Launching Dashboard...
Dash is running on http://127.0.0.1:8050/
```

the dashboard opens automatically in your default browser. If it doesn't, open [http://127.0.0.1:8050/](http://127.0.0.1:8050/) manually.

> NLTK stopwords are downloaded automatically on first run.

## Key Findings

- Normal is the largest category in the dataset, followed by Depression and Suicidal
- Posts related to Suicidal thoughts and Depression show higher negative polarity than Normal posts
- Negative sentiment posts significantly outnumber positive ones across all mental health categories
- Distinct keyword patterns emerge per category, confirming category-specific linguistic profiles

## Mental Health Resources

- [Befrienders Worldwide](https://www.befrienders.org/)
- [World Federation for Mental Health](https://wfmh.global/)
- [International Association for Suicide Prevention](https://www.iasp.info/)

## Team

- Aditya Jain
- Ryan Alex
- Rohit Kumar Malik
- Izaan Shumaiz
- Mohamed Sinan
