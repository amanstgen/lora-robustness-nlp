Parameter-Efficient Fine-Tuning (PEFT) & Robustness Analysis of Transformers

Investigated the trade-off between Full Fine-Tuning and LoRA (Low-Rank Adaptation) on the PubMed-20k RCT dataset using RoBERTa.

Achieved 99.6% of the baseline accuracy (85.61% vs 85.96%) while training less than 1% (0.7%) of the model's parameters, significantly reducing compute overhead.

Conducted a robustness analysis by injecting synthetic typographical noise into the test set, demonstrating that the PEFT model maintains high resilience with only a 1.14% drop in accuracy.

Tools: Python, PyTorch, Hugging Face (Transformers, PEFT, Datasets), NLP.
