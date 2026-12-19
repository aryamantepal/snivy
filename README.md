# snivy

Low-level LLM sampling playground — built from first principles to sharpen foundational math and inference intuition.

## Goals

- Implement decoding and logit-warping strategies from scratch (NumPy / MLX) and inspect how they reshape token distributions.
- Connect the math directly to behavior: softmax temperature, Shannon entropy, perplexity, KL divergence, effective vocab size ($2^H$).
- Benchmark throughput and quality trade-offs on local Apple Silicon inference.

## Small Feature Ideas

- [ ] Numerically stable softmax, log-softmax, entropy, and KL divergence from scratch
- [ ] Composable logit warpers: temperature, top-k, top-p (nucleus), min-p, typical-p
- [ ] Mirostat (v1/v2) feedback-controlled perplexity sampling
- [ ] Interactive distribution visualizer (before/after truncation, support size, entropy)
- [ ] Grammar / constrained decoding (token mask from regex or CFG)
- [ ] Wire up to real model logits via MLX on Apple Silicon
