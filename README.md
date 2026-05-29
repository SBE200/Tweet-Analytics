# Tweet Analytics

Twitter data preprocessing pipeline in Python. Cleans raw tweet datasets by stripping mentions, hashtags, retweets, and URLs using regex. Built as part of a Web and Social Media Analytics course.

## Project Structure

```
Tweet-Analytics/
├── notebooks/
│   ├── tweet_analysis.ipynb     # EDA and cleaning on Pakistan flood tweets
│   └── data_cleaning.ipynb      # Cleaning pipeline on Malaysia tweets
├── data/
│   └── queen_elizabeth_tweets_cleaned.csv  # 662 cleaned tweets with sentiment labels
└── requirements.txt
```

## Notebooks

### `tweet_analysis.ipynb` — Pakistan Flood Tweets
- Loads Pakistan flood tweet dataset
- Inspects data: null checks, random sampling, head preview
- Applies tweet cleaning function (removes mentions, hashtags, RTs, URLs)

> Dataset used: Pakistan flood tweets collected from Twitter (not included — uploaded via Google Colab at runtime)

### `data_cleaning.ipynb` — Malaysia Tweets
- Same cleaning pipeline applied to a Malaysia tweet dataset
- Exports cleaned output to CSV

> Dataset used: Malaysia tweet dataset (not included — uploaded via Google Colab at runtime)

## Included Dataset

**`queen_elizabeth_tweets_cleaned.csv`** — 662 tweets about Queen Elizabeth II  
Columns: `Relationship`, `tweet_text`, `Sentiment`, `Score`  
Sentiment labels were generated using NodeXL.

## Tweet Cleaning Function

```python
import re

def cleanUpTweet(txt):
    txt = re.sub(r'@[A-Za-z0-9_]+', '', txt)   # Remove mentions
    txt = re.sub(r'#', '', txt)                  # Remove hashtags
    txt = re.sub(r'RT : ', '', txt)              # Remove retweets
    txt = re.sub(r'https?:\/\/[A-Za-z0-9\.\/]+', '', txt)  # Remove URLs
    return txt
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

To run locally, replace the `google.colab` upload block with:

```python
df = pd.read_csv('data/queen_elizabeth_tweets_cleaned.csv')
```
