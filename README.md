## Hi 👋

I work on machine learning and ML systems, with a focus on language models — building them from scratch, scaling them, and the distributed-systems plumbing that makes training fast.

### 📚 Stanford CS336 — Language Modeling from Scratch

My implementations for [Stanford CS336](https://stanford-cs336.github.io/). Each repo opens with a note on authorship and which parts are unfinished due to GPU (B200) constraints. Please **don't** copy/paste these for your own coursework — happy to discuss the ideas though.

| # | Assignment | Topics | Repo |
|---|------------|--------|------|
| 1 | **Basics** | BPE tokenizer, Transformer LM, training loop & optimizer from scratch | [cs336](https://github.com/xuuuge/cs336) |
| 2 | **Systems** | Profiling, Triton / FlashAttention, distributed training, FSDP | [assignment2-systems](https://github.com/xuuuge/assignment2-systems) |
| 3 | **Scaling** | Scaling laws and compute-optimal model design | [assignment3-scaling](https://github.com/xuuuge/assignment3-scaling) |
| 4 | **Data** | Data filtering, quality classification, deduplication | [assignment4-data](https://github.com/xuuuge/assignment4-data) |
| 5 | **Alignment** | SFT, DPO / GRPO, RLHF | [assignment5-alignment](https://github.com/xuuuge/assignment5-alignment) |

### 🔧 Projects

- **[Collective Communications Explainer](https://xuuuge.github.io/collective-comms-explainer/)** — an interactive visual explainer for the collective-communication primitives (all-reduce, all-gather, reduce-scatter, broadcast, …) that underpin distributed model training. &nbsp;[[source](https://github.com/xuuuge/collective-comms-explainer)]
- **[Tensor Indexing Explainer — gather / scatter](https://xuuuge.github.io/collective-comms-explainer/gather.html)** — an interactive walk-through of `torch.gather` and `torch.scatter`: how the index redirects one axis while the other stays pinned, with a worked cross-entropy-loss example. &nbsp;[[source](https://github.com/xuuuge/collective-comms-explainer/blob/main/gather.html)]

### 📫 Reach me

- ✉️ virtualmorale@gmail.com

<sub>Interested in discussing these assignments or AI in general? Drop me a line.</sub>
