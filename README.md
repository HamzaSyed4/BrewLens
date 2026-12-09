# BrewLens

**Rank coffee shops by what you care about, using what reviewers actually say.**

BrewLens turns Yelp review text into scores for eight coffee shop qualities (coffee, food, other drinks, service, atmosphere, seating, price, and convenience) and shows them in an interactive Power BI dashboard where each user sets their own priorities. It was a group project for Georgia Tech CSE 6242 (Data and Visual Analytics).

![BrewLens Power BI dashboard](assets/dashboard_screenshot.jpg)

## The problem

Yelp reduces every coffee shop to a single star rating. A shop with excellent coffee but nowhere to sit looks the same as one with the opposite. The details customers care about are in the written reviews, so BrewLens reads those reviews and scores each quality separately.

## Data

- Source: [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/)
- 151,485 reviews of 1,670 coffee shops across 11 state-based metro groups, split into 966,855 sentences
- No Yelp review text is included in this repository, because the Yelp dataset license does not allow redistribution. Download the dataset from Yelp to rerun the pipeline.
- The Power BI dashboard is shown in the screenshot above.

## Method

1. **Data preparation.** Select businesses tagged Coffee & Tea, drop out-of-scope categories, duplicate reviews, and reviews under five words, and keep shops with at least 25 reviews. Split reviews into sentences with spaCy.
2. **Aspect discovery.** Fit BERTopic on 30,000 sampled sentences using all-MiniLM-L6-v2 embeddings. Of the 80, 50, and 30 topic settings, the 50-topic setting had the best C_V coherence, and its 49 usable topics were mapped by hand to the eight aspects.
3. **Sentence assignment.** Assign each sentence the aspect of its closest topic centroid (cosine similarity). Sentences below 0.45 similarity, or closest to an unrelated topic, stay unassigned. This assigns an aspect to 539,308 sentences (55.8%).
4. **Sentiment.** Score each assigned sentence with a pretrained RoBERTa model (cardiffnlp/twitter-roberta-base-sentiment-latest) as positive, neutral, or negative. The sentence score is P(positive) minus P(negative), from -1 to 1.
5. **Shop scores.** Average sentence scores within each review, then average reviews within each shop, so long reviews do not count more. Pull each score toward its metro average (weighted as five extra reviews) and rescale to 0 to 100.
6. **Personalized ranking.** In the dashboard, a shop's Fit Score is the user's weighted average of its aspect percentiles, F(b, w) = (sum of w(a) x P(b, a)) / (sum of w(a)), skipping aspects the shop has no score for.

## Key results

| Evaluation | Result |
| --- | --- |
| Aspect assignment, 200 hand-labeled sentences | 68.0% match the primary aspect; 74.5% match either labeled aspect |
| Aspect assignment F1 | Macro 0.54, weighted 0.67; best for food (0.81), service (0.80), atmosphere (0.71) |
| Sentiment accuracy | 79.8% (150/188) |
| Second reviewer agreement | 80% on primary aspect (40/50) |
| Shop sentiment vs. Yelp stars | Pearson r = 0.941 |
| Top-10 overlap with Yelp ranking | 2.91 of 10 shops on average across 44 comparisons |

Preference-based rankings differ from rankings by star rating, though the project did not test whether users find them better.

## Tech stack

Python, Google Colab, spaCy, BERTopic, sentence-transformers (all-MiniLM-L6-v2), Hugging Face Transformers (RoBERTa), PyTorch, gensim, pandas, scikit-learn, SQLite, Microsoft Power BI

## Repository structure

```
notebooks/      Six Colab notebooks, run in order 01 to 06
data/labels/    Hand labels for the evaluation sentences (sentence IDs and labels only)
data/demo/      Demo shop list and shop aspect scores
results/        Topic lists, topic-to-aspect map, and topic assignments
assets/         Dashboard screenshot
```

## How to run

1. Get the [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/) from Yelp yourself and put `yelp_academic_dataset_business.json` and `yelp_academic_dataset_review.json` in `data/raw/`.
2. Upload this repository's `notebooks/`, `data/`, and `results/` folders into a Google Drive folder named `BrewLens` in My Drive. The notebooks read and write `/content/drive/MyDrive/BrewLens`.
3. Open the notebooks in Colab and run them in order: 01 (CPU), 02 (T4 GPU), 03 (T4 GPU), 04, 05, and 06 (CPU).
4. Notebook 02 saves the 30,000-sentence topic sample that notebook 03 uses. The label files in `data/labels/` keep the sentence IDs and hand labels but not the sentence text, so notebook 06's sentence-text checks need the text restored from the regenerated sentences.
5. Expected outputs for the original dataset: 1,670 shops, 151,485 reviews, and 966,855 sentences. Notebooks 01 and 04 export the three CSV files used by the Power BI dashboard.

The Power BI dashboard is shown in the screenshot above; the dashboard file is available on request.
