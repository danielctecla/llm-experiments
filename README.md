# Experiments

Small experiments on how language models predict text. Each one is a notebook that runs on a free Colab GPU (T4).

| # | Experiment | Question |
|---|---|---|
| 00 | [Train a tiny GPT](experiments/00-train-tiny-gpt) | How does the cross-entropy drop while a model trains? |
| 01 | [Perplexity vs. model size](experiments/01-perplexity-vs-size) | Do bigger models predict text better? |
| 02 | [Base vs. instruct](experiments/02-base-vs-instruct) | Does post-training make a model worse at predicting text? |

To run one, open its notebook in Google Colab, choose a T4 GPU (Runtime → Change runtime type) and run all the cells.
