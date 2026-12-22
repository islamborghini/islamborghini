# Islam Assanov

I work on LLM inference in San Francisco. I like writing CUDA kernels and figuring out which parts of a model can get away with fewer bits.

I study computer science and AI at Minerva University. During my internship at Aster AI Labs, I worked on speeding up Kimi K3 inference and on continual learning.

[Website](https://islamassanov.com) · [Hugging Face](https://huggingface.co/islamassanov) · [LinkedIn](https://linkedin.com/in/islamassanov)

## Featured projects

- **[Qwen3.5-2B inference engine](https://github.com/islamborghini/Qwen3.5-2B-auto-optimized)** — A single-request inference engine optimized with Claude Fable that delivered **528–866 tokens/s** across 12 held-out workloads on one H100 with unchanged model weights.
- **[The Mountain](https://github.com/islamborghini/the-mountain)** — An ensemble that ranks protein variants by fitness and achieved a Spearman correlation of **0.558** (PoET scored 0.517) on archived predictions from 66 ProteinGym assays.
- **[Muse Spark Open Kernel Challenge](https://github.com/islamborghini/muse-spark-open-kernel-challenge)** — Five CUDA kernels for the NVIDIA H200 that achieved a **2.56× speedup** on attention decoding and placed 352nd out of 2,014 overall.
- **[Clowdy](https://github.com/islamborghini/clowdy)** — A serverless platform for writing Python functions in the browser and deploying them as HTTP endpoints with warm container reuse and automatic failover.
- **[Jailbreaking LLMs](https://github.com/islamborghini/JailbreakingLLMs)** — A replication of the PAIR study measuring how often adversarial prompts bypass the safeguards of four open models.
- **[Game Boy Eval](https://github.com/islamborghini/gameboy-eval)** — A benchmark that asks coding agents to write a Game Boy emulator in Rust and compares each frame it produces with a reference emulator’s output.
- **[Speculative decoding with Qwen3](https://github.com/islamborghini/spec-dec-IL18104)** — A 12-layer draft model distilled from Qwen3-0.6B for speculative decoding with Qwen3-4B.

## Open source contributions

- **[vLLM](https://github.com/vllm-project/vllm)** — Fixed how the decode tests interpret the E8M0 scale byte `0xFF` and added a regression test covering all 256 byte values. [PR #73264](https://github.com/vllm-project/vllm/pull/73264)
- **[DeepTeam](https://github.com/confident-ai/deepteam)** — Fixed five guardrail prompts that requested a label the response schema rejected. Added tests to catch future mismatches. [PR #231](https://github.com/confident-ai/deepteam/pull/231)
- **[Sutro Research Group](https://github.com/islamborghini/sutro-problems)** — Optimized neural networks and kernel methods for speed and energy efficiency across multiple MNIST accuracy targets. [6 merged PRs](https://github.com/cybertronai/sutro-problems/pulls?q=is%3Apr+is%3Amerged+author%3Aislamborghini)

---

I’m open to roles in inference engineering and AI research. [Get in touch](mailto:islam@uni.minerva.edu).
