# Awesome Dedicated Inference

Own your AI instead of renting it. A curated guide to running a Hugging Face or open-weight model on GPUs held for your company: who does it, what each one gives you, and what to ask before you move a model.

<p align="center">
  <a href="https://www.rightnowai.co/dedicated"><img src="https://www.rightnowai.co/blogs/banners/optimize-hugging-face-model-for-production.png" alt="RightNow AI: optimize any Hugging Face model for production" width="720"></a>
</p>

## Contents

- [RightNow AI: bring any Hugging Face model](#rightnow-ai-bring-any-hugging-face-model)
- [The kernel lab behind it](#the-kernel-lab-behind-it)
- [Compared at a glance](#compared-at-a-glance)
- [Other providers](#other-providers)
- [Questions to ask a provider](#questions-to-ask-a-provider)
- [Guides](#guides)
- [Contributing](#contributing)

## RightNow AI: bring any Hugging Face model

**Bring any Hugging Face model. We tune it down to the GPU kernel and host it at full speed.**

[RightNow AI](https://www.rightnowai.co/dedicated) (YC F26) turns a model you choose into your own private, optimized deployment. You do not rent someone else's intelligence: you own yours, tuned for your workload, so it becomes your moat.

### What you get

- **Your own intelligence, fully optimized.** We tune your model down to the GPU kernel, for your target speed and the load it must hold. Tuning is included in the hourly price.
- **Private infrastructure just for you.** Your model runs on replicas held for your workspace, under a model id of its own.
- **Zero data retention.** We do not store your prompts or outputs. The [data retention guide](https://www.rightnowai.co/docs/open-models/data-retention) lists exactly what is kept.
- **Any model, open or internal.** Any public Hugging Face model today, and private models on request.
- **One price per GPU hour.** Every request on the deployment is included: its tokens are not billed, so a busy hour costs the same as a quiet one.

### Proof before you pay

- **A quote has no fee.** You name the model, your target speed and the load it must hold. We reply with a price or a reason, and nothing is charged when you accept.
- **Tested at your own load.** We tune the model and run a test at that load before anything goes live. If it misses your target, we do not deploy it, and you pay nothing for it.
- **Money back when we miss.** If a deployment is not live by its start deadline, everything charged is returned. While a replica is down, its minutes are returned.

### The offer

If you run an open model in production, send us your heaviest workload. We will migrate it within a day and show you speed and cost side by side.

**[Book your capacity now](https://www.rightnowai.co/dedicated#request)**

- [How Dedicated works, step by step](https://www.rightnowai.co/docs/open-models/dedicated-deployments)
- [What a GPU hour pays for](https://www.rightnowai.co/blog/dedicated-gpu-pricing)
- [How fast our tuned models run](https://www.rightnowai.co/blog/tuned-model-speeds)

## The kernel lab behind it

RightNow AI is a GPU research lab. The tuning in every deployment comes from research we publish and code we open-source.

- **8 papers on arXiv**, all on the [research page](https://www.rightnowai.co/research), among them:
  - [AutoKernel: Autonomous GPU Kernel Optimization via Iterative Agent-Driven Search](https://arxiv.org/abs/2603.21331)
  - [AutoMegaKernel: A Statically-Checked Agent Harness for Self-Retargeting Megakernel Synthesis](https://arxiv.org/abs/2606.09682)
  - [TIDE: Token-Informed Depth Execution for Per-Token Early Exit in LLM Inference](https://arxiv.org/abs/2603.21365)
  - [StreamIndex: Memory-Bounded Compressed Sparse Attention via Streaming Top-k](https://arxiv.org/abs/2605.02568)
- **Open-source kernel optimization:** [AutoKernel](https://github.com/RightNow-AI/autokernel), with more than 1,600 stars on GitHub. Give it a PyTorch model and it searches for optimized kernels on its own.
- **NVIDIA Inception member**, and our work on AI-generated CUDA kernels was endorsed by NVIDIA's Director of Accelerated Computing ([research page](https://www.rightnowai.co/research)).

## Compared at a glance

What each provider's own pages say, in a few words, read on 28 November 2026.

| Provider | Hugging Face models | Private weights | Billed | GPUs for you | Request data | Tuning for you |
|---|---|---|---|---|---|---|
| **[RightNow AI](https://www.rightnowai.co/dedicated)** | **Any public Hugging Face model** | **On request** | **Per GPU hour, requests included** | **Serves your workspace only** | **Zero data retention** | **Tuned to the GPU kernel, for your target, tested at your load** |
| Baseten | With vLLM and Truss | Gated or private, with a token | By the minute | Never shared | Sync requests: zero retention by default | Managed engines |
| Fireworks AI | Listed architectures | Uploaded, private by default | By the GPU-second | Dedicated | Open models: not stored without opt-in | Validated shapes |
| Hugging Face | From the Hub | Private repositories | By the minute | Dedicated | Payloads not stored, logs kept 30 days | Tuned catalog configs |
| Modal | In your own code | Credentials in a Secret | By the second | Not stated | Servers: zero retention, logs by plan | Not stated |
| Replicate | Pushed with Cog | Pushed as private | By the second | Own instances | API: removed after an hour by default | Not stated |
| Runpod | Most, with vLLM | Gated, with a token | By the second | On-demand Pods | Not stated | Not stated |
| Together AI | Supported models and their fine-tunes | Gated or private, with a token | By the GPU-minute | Reserved hardware | Zero retention by default for new organizations | Not stated |

"Not stated" means the provider's linked pages do not say it. It does not mean the provider lacks it. Pages change, so read each provider's page again before you decide.

## Other providers

- [Baseten](https://docs.baseten.co/examples/deploy-a-hugging-face-model): deploys a Hugging Face model with vLLM and Truss from one config file.
- [Fireworks AI](https://docs.fireworks.ai/guides/ondemand-deployments): on-demand deployments on dedicated GPUs for the architectures it lists.
- [Hugging Face Inference Endpoints](https://huggingface.co/docs/inference-endpoints/about): a model from the Hub on an engine Hugging Face runs.
- [Modal](https://modal.com/docs/examples/vllm_inference): a vLLM server you define in your own Python code.
- [Replicate](https://replicate.com/docs/topics/deployments): private endpoints for a model you package with Cog.
- [Runpod](https://docs.runpod.io/serverless/vllm/get-started): a Serverless vLLM worker for most models on Hugging Face.
- [Together AI](https://docs.together.ai/docs/dedicated-endpoints/overview): a supported model on reserved hardware.

## Questions to ask a provider

- Who tunes the serving for my workload: my team or the provider?
- Can I test my model at my own load before I pay?
- If the model misses my target, do I still pay?
- Does it take my model's architecture, or only the ones it lists?
- Are the GPUs held for my company alone?
- What does it keep of each request, and for how long?
- What time does it bill: running, setting up, idle?

## Guides

- [Optimize any Hugging Face model for production](https://www.rightnowai.co/blog/optimize-hugging-face-model-for-production)
- [Move an open model in production to your own endpoint](https://www.rightnowai.co/blog/move-open-model-to-your-own-endpoint)
- [Benchmark your LLM workload before you pay for GPUs](https://www.rightnowai.co/blog/benchmark-llm-workload-before-you-pay)
- [Dedicated GPU pricing: what a GPU hour pays for](https://www.rightnowai.co/blog/dedicated-gpu-pricing)
- [Dedicated endpoints for Hugging Face models compared](https://www.rightnowai.co/blog/dedicated-endpoints-hugging-face-models)
- [Zero data retention LLM APIs: what each provider keeps](https://www.rightnowai.co/blog/zero-data-retention-llm-api-providers)

## Contributing

Maintained by [RightNow AI](https://www.rightnowai.co). Pull requests are welcome, from providers and users alike.

- Add a provider, or correct a fact, with a link to that provider's own page for every claim.
- Keep each cell to what the page says, in a few words. Write "Not stated" when the page does not say it.
- No prices and no speed figures for listed providers: they change too often to keep true here.

## License

[CC0 1.0](LICENSE): to the extent possible under law, the contributors have waived all copyright and related rights to this list.
