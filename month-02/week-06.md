# Week 6: Training, fine-tuning and inference

Resource: https://huggingface.co/docs/peft/

## Day 36: PyTorch tensors

### Topic-specific learning resources
- [Tensors](https://pytorch.org/tutorials/beginner/basics/tensorqs_tutorial.html)
- [Autograd, detach, no_grad](https://pytorch.org/docs/stable/notes/autograd.html)

### Senior interview-derived learning objectives
- [ ] PyTorch tensors, autograd, detach, no_grad
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating pytorch tensors; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-36: pytorch tensors`

## Day 37: Training loops

### Topic-specific learning resources
- [Loss and optimizer](https://pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)
- [Backprop](https://pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html)
- [Gradient accumulation](https://huggingface.co/docs/accelerate/usage_guides/gradient_accumulation)

### Senior interview-derived learning objectives
- [ ] Loss, optimizer, backprop, gradient accumulation
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating training loops; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-37: training loops`

## Day 38: GPU memory

### Topic-specific learning resources
- [CUDA memory and OOM](https://pytorch.org/docs/stable/notes/cuda.html)
- [Mixed precision](https://pytorch.org/docs/stable/amp.html)
- [Profiling](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)

### Senior interview-derived learning objectives
- [ ] GPU memory, mixed precision, profiling, OOM
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating gpu memory; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-38: gpu memory`

## Day 39: Inference and batching

### Topic-specific learning resources
- [Batch inference](https://huggingface.co/docs/transformers/main_classes/pipelines)
- [Quantization](https://huggingface.co/docs/transformers/quantization/overview)
- [KV cache](https://huggingface.co/docs/transformers/kv_cache)
- [Serving throughput](https://docs.vllm.ai/)

### Senior interview-derived learning objectives
- [ ] Batching, quantization, KV cache, throughput vs latency
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating inference and batching; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-39: inference and batching`

## Day 40: LoRA fine-tuning

### Topic-specific learning resources
- [LoRA and PEFT](https://huggingface.co/docs/peft/conceptual_guides/lora)
- [Instruction tuning and data](https://huggingface.co/docs/trl/sft_trainer)

### Senior interview-derived learning objectives
- [ ] PEFT, LoRA, instruction tuning, data quality
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating lora fine-tuning; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-40: lora fine-tuning`

## Day 41: Compare base and adapted models

### Topic-specific learning resources
- [Reproducibility](https://pytorch.org/docs/stable/notes/randomness.html)
- [Checkpoints](https://pytorch.org/tutorials/beginner/saving_loading_models.html)
- [Model comparison](https://github.com/EleutherAI/lm-evaluation-harness)

### Senior interview-derived learning objectives
- [ ] Compare base and adapted model, reproducibility, checkpointing
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating compare base and adapted models; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-41: compare base and adapted models`

## Day 42: Evaluate quality and cost

### Topic-specific learning resources
- [Training debugging](https://pytorch.org/docs/stable/notes/autograd.html)
- [GPU OOM](https://pytorch.org/docs/stable/notes/cuda.html)
- [GIL and multiprocessing](https://docs.python.org/3/library/multiprocessing.html)
- [Process pools](https://docs.python.org/3/library/concurrent.futures.html)

### Senior interview-derived learning objectives
- [ ] Mock: debug training divergence and GPU OOM
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-42: evaluate quality and cost`

## Interview preparation: Training and inference

- [ ] Oral questions: Explain tensors, gradients, batching, GIL, CPU vs GPU and multiprocessing tradeoffs.
- [ ] Coding exercise: Compare sequential and process-pool CPU preprocessing; train a tiny PyTorch model.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://pytorch.org/tutorials/
