# Spanish Spell Checker — Classical Methods from Scratch

A from-scratch implementation and comparison of four spelling correction strategies for Spanish, built entirely with the standard library plus `pandas` and `matplotlib`.

## Correctors

| Corrector | Algorithm | Context |
|-----------|-----------|---------|
| **Norvig** | Probabilistic — generate edits, pick most frequent | No |
| **Levenshtein** | Nearest-neighbour in vocabulary by edit distance | No |
| **Hybrid** | Norvig candidates re-ranked by `P(w) / (distance + 1)` | No |
| **Bigram** | Norvig candidates scored by bigram LM with Laplace smoothing | Yes ✓ |

## Features

- **Corpus loader** — drop in any UTF-8 plain-text file; Gutenberg boilerplate stripped automatically
- **Zipf distribution plot** — visualise corpus vocabulary stats
- **Per-word correctness heatmap** — see exactly where each method succeeds or fails
- **Stress tester** — auto-generate 1-edit and 2-edit errors and benchmark all correctors at once
- **Interactive playground** — `ipywidgets` UI that highlights corrected words in green as you type
- **Full-text pipeline** — preserves punctuation, capitalisation, and sentence context

## Requirements

```
python >= 3.11
pandas
matplotlib
numpy
ipywidgets   # optional, for the interactive playground
```

```bash
pip install pandas matplotlib numpy ipywidgets
```

## Quick start

```bash
jupyter notebook spell_checker_es.ipynb
```

Run all cells top to bottom. The interactive playground in Section 9 renders inline — no server needed.

## Using your own corpus

```python
corpus_text = load_corpus(path="path/to/your_corpus.txt")
```

Any plain-text file works. Larger corpora (≥ 1 M tokens) dramatically improve accuracy, especially for the Norvig and Bigram correctors which rely on word frequencies.

A good free source: Project Gutenberg Spanish texts at https://www.gutenberg.org

## Results (built-in corpus)

| Method | Accuracy (labelled) | Time |
|--------|--------------------:|-----:|
| Hybrid | highest | fast |
| Bigram | high (context-aware) | fast |
| Norvig | high | fast |
| Distance | moderate | slow |

The distance corrector trades accuracy for simplicity — it scales poorly with large vocabularies since it computes edit distance to every word. The hybrid and bigram correctors are the recommended defaults.
