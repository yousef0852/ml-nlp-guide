# ML & NLP Learning Guide

A learning-in-public guide that walks through the **story of NLP representations** — from
word-level embeddings to contextual models — built around the "problem → solution → new
problem" narrative, with a published interactive site and hands-on experiments.

🔗 **Live site:** https://ml-nlp-guide.netlify.app

## What's inside

| Document | What it covers |
|---|---|
| [`GOAL_AND_APPROACH.md`](GOAL_AND_APPROACH.md) | Why this guide exists and how it's structured |
| [`ML_NLP_Comprehensive_Summary.md`](ML_NLP_Comprehensive_Summary.md) | The full embeddings → transformers narrative |
| [`ML_NLP_Paper_Reading_Guide.md`](ML_NLP_Paper_Reading_Guide.md) | Ordered paper reading list (Word2Vec → GloVe → FastText → Attention) |
| [`PLAN_RESOURCES_AND_ROADMAP.md`](PLAN_RESOURCES_AND_ROADMAP.md) | Curriculum, resources, and roadmap |
| [`word2vec_from_scratch.ipynb`](word2vec_from_scratch.ipynb) | Word2Vec implemented from scratch |
| [`GitHub_Discovery_Guide.md`](GitHub_Discovery_Guide.md) | How to find and read good ML repos |

## Companion project

**[coffee-flavor-map](https://github.com/yousef0852/coffee-flavor-map)** — the applied Phase 1:
a side-by-side comparison of **Word2Vec vs GloVe vs FastText** on the same specialty-coffee
flavor corpus, with an honest analysis of where each representation wins and fails.

## The site

`ml-nlp-guide.html` (+ `css/`, `js/`, `assets/`) is the published interactive guide, deployed
via Netlify (`netlify.toml`). Open the HTML locally or visit the live link above.

## Stack

gensim (Word2Vec / FastText) · custom GloVe · scikit-learn (PCA / KMeans) · Jupyter · static site (HTML/CSS/JS)
