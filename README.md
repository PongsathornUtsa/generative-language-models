# Generative Language Models: worksheets

A free course on how large language models work, from one neuron to serving models on GPUs.

Every episode of the video course answers one question with real numbers. Each one has a printable A4 **worksheet**
here, and a short **"solved live"** video that works through every question.

**How to use a worksheet**

1. Watch the episode.
2. Print the sheet (or open it on a tablet) and do it with a pen and a calculator. Hints are on the sheet.
3. Check yourself with the worked solutions on the last pages, or watch the "solved live" clip.

- Watch the course: https://www.youtube.com/playlist?list=PLYI1YZ0a7ff0
- Channel: https://www.youtube.com/channel/UCYOKW2nbzRJuBEwWrxP7xMQ
- Videos are published with YouTube API Services: [privacy policy](PRIVACY.md) · [terms of service](TERMS.md) · [YouTube Terms of Service](https://www.youtube.com/t/terms)

New worksheets are added as each episode is released. A dash means "not out yet".

## Episodes and worksheets

### M0 · Start here

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 0 | How an LLM answers a prompt, start to finish | [PDF](worksheets/m00/0-how-an-llm-answers-a-prompt-start-to-finish.pdf) | [watch](https://www.youtube.com/watch?v=pJbH_qsizo4) | [watch](https://www.youtube.com/watch?v=jCbAAqrwq1A) |

### M1 · Learning from data

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 1.1 | Neurons and layers: why it's all matrix multiplication | [PDF](worksheets/m01/1.1-neurons-and-layers-why-it-s-all-matrix-multiplication.pdf) | [watch](https://www.youtube.com/watch?v=bs1dUeB6bnQ) | [watch](https://www.youtube.com/watch?v=D1eMAqQ7_PA) |
| 1.2 | How a model learns from one example | [PDF](worksheets/m01/1.2-how-a-model-learns-from-one-example.pdf) | [watch](https://www.youtube.com/watch?v=X3jbdoYdblk) | [watch](https://www.youtube.com/watch?v=CK_VQDdEOi4) |
| 1.3 | Backpropagation through a real layer, by hand | [PDF](worksheets/m01/1.3-backpropagation-through-a-real-layer-by-hand.pdf) | [watch](https://www.youtube.com/watch?v=wMlj1_04rOw) | [watch](https://www.youtube.com/watch?v=aZdl0yaH2ko) |
| 1.4 | Batches, and what training really costs | [PDF](worksheets/m01/1.4-batches-and-what-training-really-costs.pdf) | [watch](https://www.youtube.com/watch?v=YIepaoQIXBg) | [watch](https://www.youtube.com/watch?v=fNrSz7O3wUk) |
| 1.5 | Adam, explained with real numbers | [PDF](worksheets/m01/1.5-adam-explained-with-real-numbers.pdf) | — | — |
| 1.6 | Learning-rate schedules: warmup and decay | [PDF](worksheets/m01/1.6-learning-rate-schedules-warmup-and-decay.pdf) | — | — |
| 1.7 | Overfitting, early stopping, and why accuracy lies | [PDF](worksheets/m01/1.7-overfitting-early-stopping-and-why-accuracy-lies.pdf) | — | — |
| 1.8 | Logits, softmax and cross-entropy | [PDF](worksheets/m01/1.8-logits-softmax-and-cross-entropy.pdf) | — | — |
| 1.9 | Embeddings: a lookup table the model learns | [PDF](worksheets/m01/1.9-embeddings-a-lookup-table-the-model-learns.pdf) | — | — |
| 1.10 | Why deep networks fail to train | [PDF](worksheets/m01/1.10-why-deep-networks-fail-to-train.pdf) | — | — |

### M2 · The GPU

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 2.1 | 312 TFLOPS, 100 tokens/s: the roofline | [PDF](worksheets/m02/2.1-312-tflops-100-tokens-s-the-roofline.pdf) | — | — |
| 2.2 | Inside a GPU: SMs, warps and threads | [PDF](worksheets/m02/2.2-inside-a-gpu-sms-warps-and-threads.pdf) | — | — |
| 2.3 | The GPU memory ladder | [PDF](worksheets/m02/2.3-the-gpu-memory-ladder.pdf) | — | — |
| 2.4 | Tensor Cores, and why everything is a GEMM | [PDF](worksheets/m02/2.4-tensor-cores-and-why-everything-is-a-gemm.pdf) | — | — |
| 2.5 | Number formats: how few bits are enough? | [PDF](worksheets/m02/2.5-number-formats-how-few-bits-are-enough.pdf) | — | — |
| 2.6 | Will the model fit in GPU memory? | [PDF](worksheets/m02/2.6-will-the-model-fit-in-gpu-memory.pdf) | — | — |
| 2.7 | NVLink and NVSwitch: how eight GPUs talk | [PDF](worksheets/m02/2.7-nvlink-and-nvswitch-how-eight-gpus-talk.pdf) | — | — |
| 2.8 | DGX, MIG and the NVIDIA software stack | [PDF](worksheets/m02/2.8-dgx-mig-and-the-nvidia-software-stack.pdf) | — | — |

### M3 · Inside a transformer

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 3.1 | Tokens and embeddings | [PDF](worksheets/m03/3.1-tokens-and-embeddings.pdf) | — | — |
| 3.2 | Why attention replaced RNNs | [PDF](worksheets/m03/3.2-why-attention-replaced-rnns.pdf) | — | — |
| 3.3 | Attention, computed by hand | [PDF](worksheets/m03/3.3-attention-computed-by-hand.pdf) | — | — |
| 3.4 | Where attention's weights come from | [PDF](worksheets/m03/3.4-where-attention-s-weights-come-from.pdf) | — | — |
| 3.5 | Multi-head attention and the causal mask | [PDF](worksheets/m03/3.5-multi-head-attention-and-the-causal-mask.pdf) | — | — |
| 3.6 | Positional encoding, from sine waves to RoPE | [PDF](worksheets/m03/3.6-positional-encoding-from-sine-waves-to-rope.pdf) | — | — |
| 3.7 | Inside a transformer layer | [PDF](worksheets/m03/3.7-inside-a-transformer-layer.pdf) | — | — |
| 3.8 | Counting a transformer's parameters | [PDF](worksheets/m03/3.8-counting-a-transformer-s-parameters.pdf) | — | — |
| 3.9 | Encoder, decoder, or both? | [PDF](worksheets/m03/3.9-encoder-decoder-or-both.pdf) | — | — |
| 3.10 | The KV cache, GQA and MoE: what they cost | [PDF](worksheets/m03/3.10-the-kv-cache-gqa-and-moe-what-they-cost.pdf) | — | — |
| 3.11 | Pretraining objectives | [PDF](worksheets/m03/3.11-pretraining-objectives.pdf) | — | — |
| 3.12 | Sentence embeddings: one vector per text | [PDF](worksheets/m03/3.12-sentence-embeddings-one-vector-per-text.pdf) | — | — |
| 3.13 | From hidden state to next token | — | — | — |
| 3.14 | Decoding: greedy, beam search and temperature | — | — | — |
| 3.15 | Top-k, top-p and min-p sampling | — | — | — |

### M4 · Data

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 4.1 | Why the data decides the model | — | — | — |
| 4.2 | Cleaning a dataset: filters, PII and leaks | — | — | — |
| 4.3 | Near-duplicates with MinHash and LSH | — | — | — |
| 4.4 | Tabular data: outliers, scaling and imbalance | — | — | — |
| 4.5 | Chat templates, loss masks and packing | — | — | — |
| 4.6 | How BPE tokenizers learn, by hand | — | — | — |
| 4.7 | Vocabulary size and data pipelines at scale | — | — | — |

### M5 · Prompting and agents

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 5.1 | What a prompt really costs: prefill and decode | — | — | — |
| 5.2 | Few-shot and in-context learning | — | — | — |
| 5.3 | Chain of thought, voting and reasoning models | — | — | — |
| 5.4 | Tool calling and agents | — | — | — |
| 5.5 | Prompt tuning: soft prompts | — | — | — |
| 5.6 | Structured output you can parse | — | — | — |
| 5.7 | Hallucination, prompt injection and testing prompts | — | — | — |

### M6 · Retrieval

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 6.1 | RAG vs fine-tuning | — | — | — |
| 6.2 | Chunking documents for retrieval | — | — | — |
| 6.3 | Embedding search: cosine, dot product and L2 | — | — | — |
| 6.4 | Vector indexes: IVF, HNSW and PQ | — | — | — |
| 6.5 | BM25, dense retrieval and hybrid search | — | — | — |
| 6.6 | Reranking and query rewriting | — | — | — |
| 6.7 | Multi-hop RAG, agents and knowledge graphs | — | — | — |
| 6.8 | Fresh indexes, caching and latency budgets | — | — | — |
| 6.9 | Evaluating RAG: recall, MRR and nDCG | — | — | — |

### M7 · Fine-tuning and alignment

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 7.1 | Prompt, RAG, LoRA or full fine-tune? | — | — | — |
| 7.2 | Building a fine-tuning dataset | — | — | — |
| 7.3 | LoRA, explained with real numbers | — | — | — |
| 7.4 | QLoRA and NF4: big models on small GPUs | — | — | — |
| 7.5 | RLHF: reward models and PPO | — | — | — |
| 7.6 | DPO and GRPO | — | — | — |
| 7.7 | Fine-tuning an embedding model | — | — | — |
| 7.8 | Early stopping, forgetting and the full recipe | — | — | — |

### M8 · Training at scale

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 8.1 | The training memory ledger | — | — | — |
| 8.2 | KV cache and the allocator in serving | — | — | — |
| 8.3 | Mixed precision and loss scaling | — | — | — |
| 8.4 | Batch size, accumulation and checkpointing | — | — | — |
| 8.5 | Data parallelism, all-reduce and ZeRO | — | — | — |
| 8.6 | Tensor and pipeline parallelism | — | — | — |
| 8.7 | Combining parallelisms | — | — | — |
| 8.8 | Why FlashAttention is fast | — | — | — |
| 8.9 | Kernels, profiling and multi-node training | — | — | — |

### M9 · Making models smaller and faster

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 9.1 | Why decoding is memory-bound | — | — | — |
| 9.2 | Quantization by hand: scale and zero-point | — | — | — |
| 9.3 | Calibration and outliers | — | — | — |
| 9.4 | PTQ, QAT, GPTQ and AWQ | — | — | — |
| 9.5 | FP8 and 4-bit floats | — | — | — |
| 9.6 | Sparsity, pruning and distillation | — | — | — |
| 9.7 | Shrinking the KV cache | — | — | — |
| 9.8 | TensorRT and speculative decoding | — | — | — |
| 9.9 | Hyperparameter search and ablations you can trust | — | — | — |
| 9.10 | Shipping it twice: predicting the 79 ms | — | — | — |

### M10 · Evaluation

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 10.1 | Perplexity, computed by hand | — | — | — |
| 10.2 | BLEU and ROUGE, computed by hand | — | — | — |
| 10.3 | Benchmarks, contamination and pass@k | — | — | — |
| 10.4 | LLM-as-a-judge | — | — | — |
| 10.5 | Human review at scale | — | — | — |
| 10.6 | Evaluating RAG: which part broke? | — | — | — |
| 10.7 | Measuring LLM speed: TTFT, ITL and throughput | — | — | — |
| 10.8 | Is a 3-point gain real? | — | — | — |

### M11 · Serving

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 11.1 | Prefill, decode and why batching works | — | — | — |
| 11.2 | The latency users feel: TTFT, ITL and Little's law | — | — | — |
| 11.3 | Static, dynamic and in-flight batching | — | — | — |
| 11.4 | PagedAttention and KV cache memory | — | — | — |
| 11.5 | Speculative decoding and disaggregated serving | — | — | — |
| 11.6 | NVIDIA NIM: run, call and debug | — | — | — |
| 11.7 | Triton Inference Server | — | — | — |
| 11.8 | From container to Kubernetes cluster | — | — | — |
| 11.9 | Sizing the fleet: GPUs, MIG and multi-LoRA | — | — | — |
| 11.10 | Where to deploy: cloud, DGX or edge | — | — | — |

### M12 · Operating in production

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 12.1 | What to monitor in an LLM service | — | — | — |
| 12.2 | SLOs, error budgets and burn rate | — | — | — |
| 12.3 | Percentiles from histogram buckets | — | — | — |
| 12.4 | Alerts and dashboards | — | — | — |
| 12.5 | Logs and traces | — | — | — |
| 12.6 | Root cause: one incident, end to end | — | — | — |
| 12.7 | Drift and PSI | — | — | — |
| 12.8 | Shipping a new version safely | — | — | — |
| 12.9 | Uptime and transparency | — | — | — |

### M13 · Safety, fairness and compliance

| # | Episode | Worksheet | Video | Solved live |
|---|---|---|---|---|
| 13.1 | Responsible AI: risk tiers and human oversight | — | — | — |
| 13.2 | Where bias comes from | — | — | — |
| 13.3 | Testing fairness: counterfactuals and group metrics | — | — | — |
| 13.4 | Why fairness metrics conflict | — | — | — |
| 13.5 | Fixing bias and launching safely | — | — | — |
| 13.6 | Watching fairness in production | — | — | — |
| 13.7 | Guardrails and what they cost | — | — | — |
| 13.8 | Wrong answers and prompt injection | — | — | — |
| 13.9 | Privacy, law and accessibility | — | — | — |

## Upload tool (YouTube API Services)

The course's videos are published to its YouTube channel with a small private tool, genlm-uploader, which uses
YouTube API Services. Its [privacy policy](PRIVACY.md) and [terms of service](TERMS.md) are in this repository;
see also the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the
[Google Privacy Policy](https://policies.google.com/privacy).

## Licence

The worksheets are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may share, print,
translate and adapt them, also for your own classes, as long as you credit "Generative Language Models" and link back here.
