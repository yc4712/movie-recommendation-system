# MovieLens Spark Recommender Baseline

Baseline movie recommendation project built with PySpark on the MovieLens ratings dataset. This first version focuses on a clean end-to-end ranking pipeline: data loading, temporal splitting, a popularity baseline, explicit ALS tuning, and top-K evaluation.

## Current scope

- Loads MovieLens ratings data from S3 or a local path
- Filters to users with enough history for temporal train / validation / test splits
- Uses a deterministic user-sampling step to keep runtime manageable
- Trains and tunes a Spark ALS collaborative filtering baseline
- Benchmarks ALS against a non-personalized popularity recommender
- Evaluates ranking quality with Recall@10 and NDCG@10

## Current results

On the current temporal holdout setup:

**ALS**
- Best params: `rank=80`, `regParam=0.05`, `maxIter=15`
- Test Recall@10: `0.02225`
- Test NDCG@10: `0.01127`

**Popularity baseline**
- Test Recall@10: `0.05419`
- Test NDCG@10: `0.02576`

At this stage, the popularity baseline outperforms the current ALS implementation.

## Why this repo exists

This repo is meant to show the full recommendation workflow, not just a final model:

1. Build a reproducible Spark pipeline for recommendation experiments
2. Establish strong baselines before moving to more complex models
3. Compare rating-oriented vs ranking-oriented approaches
4. Iterate toward a better personalized recommender

## Key design choices in this version

- **Temporal split:** last interaction per user goes to test, second-last to validation, earlier interactions to train
- **Ranking evaluation:** model quality is judged on top-K recommendation metrics, not only rating error
- **Popularity benchmark:** included as a strong baseline and fallback strategy for sparse settings
- **EMR-friendly setup:** notebook expects an existing Spark session and reads data from S3-compatible paths

## Repo status

This is an **initial baseline commit**. The current ALS setup uses explicit feedback on raw ratings, while the end goal of the project is top-K recommendation. That means the next iteration will likely move toward a ranking-aligned setup such as:

- implicit-feedback ALS on positive interactions
- broader hyperparameter tuning
- stronger cold-start handling and fallback logic
- comparison against an autoencoder recommender
- additional metrics such as coverage and diversity

## How to run

1. Upload or point `DATA_PATH` at a MovieLens `ratings.csv` file
2. Open the notebook in an environment with PySpark and an active Spark session
3. Run the notebook top to bottom

Example config:

```python
DATA_PATH = "s3://.../ratings.csv"   # or local path
RUN_MODE = "emr"
```

## Next steps

- Rework ALS for implicit-feedback ranking
- Tune by NDCG@10 / Recall@10 instead of rating-only objectives
- Add cold-start fallbacks and coverage reporting
- Compare Spark ALS with a deep autoencoder recommender

## Notes

This first commit is intentionally baseline-first: the goal is to show the experimentation path clearly, including where a simple popularity model still beats the first collaborative filtering pass.
