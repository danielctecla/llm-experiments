# Base vs. instruct

We compare Qwen2.5-1.5B with Qwen2.5-1.5B-Instruct, the same model after post-training. The hypothesis is that the instruct model has a higher (worse) bits per byte on generic text, because post-training optimizes it for something different than predicting the next token.

Run it twice: with WikiText (option A) and with a recent text (option B). The notebook saves `results_exp2.csv` and `exp2_base_vs_instruct.png`. Move them to `results/`.
