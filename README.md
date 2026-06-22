# NanoGPT — Shakespeare

A nano-scale **GPT** implemented and trained on Shakespeare text, adapted from [Andrej Karpathy's nanoGPT](https://github.com/karpathy/nanoGPT). Given an input sequence, the trained model predicts the next characters, mimicking Shakespeare's writing style.

## What it does

- Character-level tokenizer and train/validation split
- A GPT built from scratch: token + positional embeddings, multi-head self-attention, feedforward blocks, residual connections, and layer norm
- Training loop with loss tracking
- Autoregressive text generation from the trained model

## Dataset

The Tiny Shakespeare corpus, downloaded at runtime from the [char-rnn dataset](https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt).

## Tech

Python and PyTorch.

## Credit

Adapted from Andrej Karpathy's [nanoGPT](https://github.com/karpathy/nanoGPT) / "Let's build GPT" material.

## Run

```bash
pip install jupyter torch
jupyter notebook nanogpt.ipynb
```

A GPU is recommended for training.
