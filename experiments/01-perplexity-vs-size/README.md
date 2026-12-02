# Perplexity vs. model size

We measure the cross-entropy and perplexity of Qwen2.5 base with 0.5B, 1.5B and 3B parameters on the same texts. We slide a window over the text (1024 tokens that move 512 each time), so every token is counted once.

We use two texts: BBC News from June 2025, published after the models were released, and the WikiText-2 test split, which the models probably saw in training. Both run in the same notebook.

The notebook saves `results_exp1.csv`, `exp1_perplexity_vs_size.png` and `exp1_sentence_surprise.png`. Move them to `results/`.

Three points show a trend, but they are not enough to fit a scaling law. Also, the two texts have different floors, so the gap between them is not only memorization.
