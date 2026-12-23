# Compressing Large Language Models

### A Literature Review on How Quantization, Pruning and Distillation Trade Accuracy for Efficiency

**Authors:** Filip Halás, Mustafa Abdou
**Supervisor:** Dr. Deepak Dhungana
**Institution:** IMC University of Applied Sciences Krems
**Programme:** Bachelor of Science in Engineering — Informatics
**Submitted:** December 14, 2026

---

## 📄 Paper

[📥 Read the full paper (PDF)](./llm-quantization-review.pdf)

## 🔍 What this is

A literature review covering 13 sources on the three main families of LLM compression —
**quantization, pruning, and knowledge distillation** — and how they trade accuracy
for efficiency.

**Research question:** When compression methods reduce parts of an LLM to decrease
its size and memory use and increase its speed, does the model stay accurate, and
what are the trade-offs?

## 📚 Methods reviewed

| Method | Family |
|---|---|
| LLM.int8() | Quantization (W8A8) |
| GPTQ | Quantization (weights) |
| AWQ | Quantization (weights) |
| SmoothQuant | Quantization (W8A8) |
| QLoRA | Quantization + fine-tuning |
| SparseGPT | Pruning |
| Wanda | Pruning |
| LLM-Pruner | Structured pruning |
| Lottery Ticket Hypothesis | Pruning |
| Hinton et al. | Distillation |
| DistilBERT | Distillation |
| Deep Compression | Pruning + quantization |
| Zhu et al. (survey) | — |

## 🧩 Five main themes

1. **From weight size to activations** — newer methods decide what to compress using activation statistics, not weight magnitude
2. **The cost of compressing** — modern LLM methods work post-training with small calibration sets, instead of expensive retraining
3. **How the accuracy–efficiency trade-off is measured** — perplexity dominates, but it misses safety, bias, long context and energy
4. **Combining methods** — the three families can be stacked, but almost no paper tests this systematically
5. **Distillation for LLMs** — the oldest idea, but still too expensive to apply to billion-parameter models

## ✅ Key findings

- 8-bit inference and 4-bit weight-only quantization keep accuracy close to the original on large models
- About **50% of weights** can be pruned with only a small perplexity rise
- Accuracy drops noticeably at 2–3 bits and on smaller models — which are exactly the models people run on their own devices
- **Less memory ≠ more speed.** AWQ reaches ~3× faster generation; unstructured sparsity gives near-zero speedup on normal GPUs
- The field needs **shared evaluation standards** to compare methods fairly

## 🧪 Planned follow-up work

This review laid the theoretical groundwork. The next step is an implementation study:

- Apply **AWQ** and **GPTQ** to a small open LLM (e.g. Qwen 0.5B, Phi-2)
- Benchmark on consumer hardware: perplexity, latency, memory footprint
- Compare 4-bit, 3-bit, and 2-bit configurations
- Report **energy per token** in addition to latency (gap identified in this review)

Results will be released as a follow-up repository.

## 📖 Citation

```
Halás, F., Abdou, M. (2026). Compressing Large Language Models:
A Literature Review on How Quantization, Pruning and Distillation
Trade Accuracy for Efficiency. Literature Review, Bachelor Programme
Informatics, IMC University of Applied Sciences Krems.
```

BibTeX:
```bibtex
@techreport{halas2026compressing,
  title     = {Compressing Large Language Models: A Literature Review
               on How Quantization, Pruning and Distillation Trade
               Accuracy for Efficiency},
  author    = {Hal\'as, Filip and Abdou, Mustafa},
  year      = {2026},
  institution = {IMC University of Applied Sciences Krems},
  type      = {Literature Review},
  address   = {Krems, Austria}
}
```

## 🙏 Acknowledgments

Thanks to **Dr. Deepak Dhungana** for supervision, and to **IMC Krems** for the
Scientific Writing course that produced this review.

## 📜 License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE.md](./LICENSE.md).
