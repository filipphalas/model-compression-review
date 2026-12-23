# Compressing Large Language Models

### A Literature Review on How Quantization, Pruning and Distillation Trade Accuracy for Efficiency

**Authors:** Filip Halás, Mustafa Abdou
**Supervisor:** Dr. Deepak Dhungana
**Institution:** IMC University of Applied Sciences Krems
**Programme:** Bachelor of Science in Engineering — Informatics
**Submitted:** December 14, 2026

---

## Paper

[Read the full paper (PDF)](./llm-quantization-review.pdf)

## About

A literature review covering 13 sources on the three main families of LLM compression — quantization, pruning, and knowledge distillation — and how they trade accuracy for efficiency.

Our research question was whether an LLM stays accurate when these methods make it smaller and faster, and what the real trade-offs look like.

## Methods reviewed

Quantization: LLM.int8(), GPTQ, AWQ, SmoothQuant, QLoRA
Pruning: SparseGPT, Wanda, LLM-Pruner, Lottery Ticket Hypothesis
Distillation: Hinton et al., DistilBERT
Combined: Deep Compression
Survey: Zhu et al.

## Main themes we found

1. Newer LLM methods decide what to compress using activation statistics rather than weight magnitude.
2. Modern methods work post-training on small calibration sets, skipping the expensive retraining older methods needed.
3. Most papers measure trade-offs with perplexity on one or two datasets. Safety, bias, long context and energy barely get tested.
4. The three families can be stacked, but almost no paper does it systematically.
5. Distillation is the oldest idea but the hardest to apply to billion-parameter models because it needs training a new student.

## Key findings

- 8-bit inference and 4-bit weight-only quantization keep accuracy close to the original on large models.
- Around 50% of weights can be pruned with only a small perplexity rise.
- Accuracy drops noticeably at 2–3 bits and on smaller models, which are the ones people actually run on their own devices.
- Less memory does not always mean more speed. AWQ reaches about 3× faster generation, while unstructured sparsity gives almost no speed-up on normal GPUs.
- The field needs shared evaluation standards before claims can be compared fairly.

## What's next

I plan to follow this up with an implementation study: apply AWQ and GPTQ to a small open LLM (something like Qwen 0.5B or Phi-2), benchmark on consumer hardware, and compare 4-bit, 3-bit and 2-bit settings. The review pointed out that energy per token is rarely reported, so I want to include that too.

The follow-up code and results will live in a separate repo once ready.

## Citation

```
Halás, F., Abdou, M. (2026). Compressing Large Language Models:
A Literature Review on How Quantization, Pruning and Distillation
Trade Accuracy for Efficiency. Literature Review, Bachelor Programme
Informatics, IMC University of Applied Sciences Krems.
```

BibTeX:
```bibtex
@techreport{halas2026compressing,
  title       = {Compressing Large Language Models: A Literature Review on How
                 Quantization, Pruning and Distillation Trade Accuracy for Efficiency},
  author      = {Hal\'as, Filip and Abdou, Mustafa},
  year        = {2026},
  institution = {IMC University of Applied Sciences Krems},
  type        = {Literature Review},
  address     = {Krems, Austria}
}
```

## Acknowledgments

Thanks to Dr. Deepak Dhungana for supervising this paper, and to Mustafa for being a great co-author.

## License

CC-BY 4.0. See [LICENSE.md](./LICENSE.md).
