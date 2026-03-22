# The 6 Types of LLMs in AI Agents — And Why the Categories Are Wrong

A popular infographic making the rounds breaks AI agent architectures into six neat boxes: GPT, MoE, VLM, LRM, SLM, and LAM. It's a useful vocabulary lesson — and a misleading mental model. Here's what it gets right, what it gets wrong, and what actually matters when you're building with these systems.

## The Taxonomy at a Glance

The infographic presents these as parallel categories:

| Acronym | Full Name | Claimed Purpose |
|---------|-----------|-----------------|
| GPT | Generative Pre-trained Transformer | General-purpose text generation |
| MoE | Mixture of Experts | Efficient scaling via specialized sub-networks |
| VLM | Vision-Language Model | Combining visual and text understanding |
| LRM | Large Reasoning Model | Multi-step logic and planning |
| SLM | Small Language Model | Lightweight, on-device deployment |
| LAM | Large Action Model | Taking actions via tools and APIs |

At first glance, this is clean and intuitive. Each type gets its own box, its own color, its own purpose. The problem is that real models don't respect these boundaries.

## The Overlap Problem

Here's what the infographic doesn't tell you: **most frontier models are several of these things simultaneously.**

GPT-5 is a GPT-architecture model that almost certainly uses MoE routing internally, has native vision capabilities (VLM), demonstrates strong multi-step reasoning (LRM), and can call tools and execute code (LAM). Claude exhibits deep reasoning chains, understands images, and takes actions through tool calling. Gemini was built multimodal from the ground up — it doesn't bolt on vision like earlier architectures.

Presenting these as six distinct types is like categorizing vehicles as "things with engines," "things with wheels," "things that carry passengers," and "things that go fast." A sedan is all four.

## What's Actually Going On

The more accurate way to think about this is as **capability dimensions**, not model types:

### Architecture (how it's built)
- **Dense transformer** — every parameter activates on every token (older GPTs, Claude)
- **Mixture of Experts** — routes to specialized sub-networks per token (Mixtral, likely GPT-5, Gemini)
- **Multimodal-native** — vision/audio baked into the architecture, not added later (Gemini, GPT-4o+)

### Capability profile (what it can do)
- **Reasoning depth** — how many logical steps it can chain reliably
- **Modality** — text-only, text+vision, text+vision+audio
- **Tool use** — function calling, code execution, API interaction
- **Speed/size** — from edge-deployable models to 1T+ parameter systems

### Training approach (how it was taught)
- **Standard pre-training + RLHF** — the classic recipe
- **Reasoning-optimized** — chain-of-thought reinforcement learning (o3, o4-mini, extended thinking modes)
- **Distillation** — smaller models trained to mimic larger ones

## Three Claims Worth Challenging

### "LRM" isn't a model type — it's a training technique

The infographic presents Large Reasoning Models as a distinct category alongside GPTs. In reality, models like o3 and o4-mini are standard transformer architectures that received specialized training to produce explicit reasoning chains. Any sufficiently capable model can be fine-tuned for extended reasoning. It's a capability you add, not a separate species.

### "LAM" is mostly marketing

A Large Action Model sounds impressive, but strip away the branding and it's an LLM with tool-calling support and an execution loop. Every major model provider now offers function calling. The "action" part comes from the harness wrapping the model — the agent framework, the tool definitions, the execution environment — not from a fundamentally different model architecture.

When Claude Code executes shell commands and edits files, that's LAM behavior. But the model underneath is a standard transformer with tool-use training.

### SLMs are more interesting than the infographic suggests

The infographic treats Small Language Models as just "cheaper, faster versions." That undersells them. The real story is the emergence of genuinely capable models under 10B parameters — models like Phi-3, Gemma, and Mistral 7B that can run on consumer hardware.

The strategic question isn't "should I use a small model?" It's "which parts of my pipeline can I safely delegate to a smaller, faster, cheaper model?" This is where MoE thinking at the application layer gets interesting — routing trivial tasks to lightweight models while escalating complex ones to frontier systems.

## What Actually Matters When Building

If you're building AI agents, the taxonomy that matters isn't the one in the infographic. It's the one that maps to actual engineering decisions:

| Decision | What To Optimize | Example Trade-off |
|----------|-----------------|-------------------|
| Routing & triage | Speed + cost | Use a fast model to classify, then route to a capable one |
| Multi-step reasoning | Reasoning depth | Spend more tokens on chain-of-thought for complex tasks |
| Visual understanding | Modality support | Choose natively multimodal models for image-heavy workflows |
| Tool execution | Function calling reliability | Test tool-calling accuracy, not just text generation quality |
| Edge deployment | Size + latency | Quantized SLMs for on-device, frontier models for cloud |

The right mental model isn't "pick a type." It's "understand the capability dimensions and route across them based on what each task needs."

## The Bigger Picture

The fact that this infographic exists — and that it's resonating on LinkedIn — tells us something about where the industry is. We're past the "what is an LLM?" phase and into the "how do I choose between them?" phase. That's healthy.

But the answer isn't a cleaner taxonomy. It's accepting that the landscape is inherently multi-dimensional, and that the best agent architectures don't pick one type — they compose across multiple capability profiles dynamically.

The agent that routes trivial queries to a fast model, escalates reasoning tasks to a frontier system, uses vision-capable models when images arrive, and wraps it all in reliable tool execution — that agent isn't using one "type" of LLM. It's using the right capability at the right time.

That's harder to fit in a 6-box infographic. It's also how things actually work.

---

*Originally published on 2026-03-22. Cross-posted to LearnVPS and LinkedIn.*
