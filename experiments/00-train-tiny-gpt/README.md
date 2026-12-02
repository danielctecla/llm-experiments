# Train a tiny GPT

We train a small GPT (about 10M parameters) from scratch on Tiny Shakespeare, and we measure the cross-entropy on train and validation while it learns.

At the start the loss should be close to ln(65) ≈ 4.17, because the model guesses at random between the 65 characters of the text. Then it drops, and the generated text goes from noise to something that looks like Shakespeare.

It should take around 15 minutes on a T4. The notebook saves `exp0_loss.png`, `exp0_samples.txt` and `exp0_history.csv`. Move them to `results/`.

The model is adapted from Andrej Karpathy's nanoGPT.
