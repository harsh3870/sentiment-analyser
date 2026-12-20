# L.E.K. Sentiment Analyser

Score review text from Excel in your browser. Load a file of reviews and get every review back with a sentiment score, a classification, two themes and a one-line rationale. Built for school reviews, and works for any kind of review: products, hotels, restaurants, apps, employers and services.

## What it does

- Reads an Excel workbook (.xlsx) or CSV file with one review per row
- Scores each review on a continuous scale from -1.0000 (strongest negative) to +1.0000 (strongest positive)
- Places each review in one of ten classifications, from Extremely Positive to Extremely Negative, plus Neutral and Unusable
- Assigns two themes from an editable list (a schools list and a general list are included)
- Writes a one-sentence rationale naming the wording that decided the score
- Adds a confidence level and flags such as Mixed, Negation, Contrast and Sarcasm suspected
- Shows a dashboard by classification, by group (for example by school) and by theme
- Exports an Excel file with your original columns untouched and the new columns added, plus Summary and Method sheets

## How to use it

1. Open the link in Chrome or Edge
2. Click **Choose file** and pick your Excel or CSV file (or click **Use example reviews** to see it work)
3. Check the detected columns: review text, ID and an optional group column
4. Click **Run analysis**
5. Explore the results, select any row to see how its score was built, then click **Download Excel**

## How the scoring works

The engine is rule-based and repeatable: the same text always gets the same score. It uses a purpose-built English lexicon of about 5,000 words and 3,500 phrases, with rules for:

- Negation ("not helpful", "never replied", "no complaints")
- Intensity and hedging ("extremely", "a bit")
- Contrast and concession ("good facilities, but terrible administration")
- Sarcasm cues ("Great school, if you enjoy being ignored")
- Ratings and emoji written in the text ("5 stars", "4/5")
- Recommendations and warnings ("highly recommend", "avoid")

The review-level score reflects the dominant sentiment, not an average of sentences. The approach follows the published VADER method (Hutto and Gilbert, 2014). The **How it works** tab in the tool explains each step with live examples.

## Privacy

Everything runs in your browser. No review text, file name or result is uploaded or stored. The page works without an internet connection once loaded.

## Accuracy and limits

Measured against AI readers applying the same scoring rubric, on 240 unseen and deliberately difficult reviews:

- Direction (positive, neutral, negative, unusable) matched on 87%
- Same or neighbouring classification on 87%
- Where the tool reports High confidence, direction matched on 98%

Known weak spots are sarcasm with no recognisable pattern, mixed reviews where importance depends on context, and long stories that criticise without negative words. Rows marked Medium or Low confidence are worth reading by hand. The lexicon is English only.

## Status

Version 1.0. Scores are a reading of wording by fixed rules and should support, not replace, judgement.
