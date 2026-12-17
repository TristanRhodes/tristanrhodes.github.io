---
layout: post
author: tristan-rhodes
title: Local Tooling
excerpt: How far can you push a local LLM?
featured-image: /assets/local-tooling/featured-image.png
---

Everyone is shooting for the moon with the frontier. But a trillion weight model with a million token context runs on a massive super computer that needs to connect directly to a power plant.

And while that's a functional setup right now - 
* _Critical Infrastructure_: Data centers, power grids and under-sea internet cables are strategic targets for any hostile actors.
* _Power_: AI datacenters use vastly more power than normal ones - 45,000 watt super computers are standard. Gigawatts is the unit of the day.
* _Data control_: Our data goes to third parties who might have data agreements now, but can also go bankrupt and sell their data as an asset - We're still waiting to see how [Character.ai](https://fortune.com/2026/11/30/character-ai-auction-chats-2-1-million-minors-42-attorneys-general/) pans out.
* _Model Fidelity_: The model can be downgraded without our knowledge and the quality of answers can be silently degraded instead of rate limited.
* _Model Drift_: Models can be re-weighted silently and have their behaviour subtly change over time as they are updated with the latest training data.
* _Pricing_: Token price or subscription budget consumption can vary wildly and be opaque in terms of calculation.

It feels risky to bake dependencies on these startup companies into the very fabric of our organizations. The technology carries poorly understood long term non-deterministic risk through data bloat and context rot, and providers carry a _lot_ of debt.

So what setup would I need to get the main benefits of AI Tooling, while retaining sovereignty over my own stack? How far can I push it, and what does it look like?

## Starting out

I cut my teeth on local `Qwen 3.6 27b` running on my old 16gb gaming GPU. It worked with Claude Code CLI pointed at it but the default Claude prompt was 20k tokens and consumed too much context, so I switched to [Pi](https://pi.dev/) as a lighter harness. 

This worked well as a harness/model pair for dev work, but it struggled above a 40k context, ran at ~15tok/s, and degraded to ~5tok/s over time as the GPU/RAM memory allocation fragmented. Fine for small tasks, but not really usable for proper engineering. It needed something beefier...

I ended up going with the most cost-effective GPU (at the time) that carried 32gb of VRAM - the [AMD R9700 AI Pro](https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700.html).

![R9700 AI Pro](/assets/local-tooling/r9700-ai-pro.png)

After tweaking the model quant/context size (and turning off logging), I landed at 120,000 context running at ~50tok/s. I had to drop the full 128k footprint as it filled up, fragmented to ram and dropped everything to <10tok/s.

From this setup, I can run a single session with delegation to a scoped sub-context. It doesn't lend itself to parallel sub-agent fan out, but I don't generally get much benefit from those kinds of activities.

## Local Tooling

Local tooling has lots of benefits, for one I don't have to watch my token meter. On top of that, there's all the below:

* My code and prompt never leave my machine - I'm not sharing any data. PII, proprietary systems, confidential docs, all safe.
* Models don't change silently - There's no ranking/routing mechanism that could mean different models handle different phases of my conversation.
* I don't have a token budget - it's time spent, so I have to think in terms of time budget and investment of my own attention.
* I don't get rate limited or cut off, but I also can't churn out 800tok/s of output. So I need to think carefully about what I point the bot at, what I want to get out of it and how I frame the prompt.
* My context is much more limited - it forces me to consider the kinds of questions I ask and break down concepts. 1 hard query at a high reasoning can burn through the whole context and fail.
* The limited context window means I have to be very terse with Agents.md and any Skills. 20-30 lines is the general target - I'm not interested in a 50k token one shot.
* The hotspot hits 95 degrees - it's like having a hair dryer pointed at my feet. Great in winter! (Summer sucks)

While these local constraints could seem restrictive, I actually find that operating under tighter resource limits leads me to a more efficient workflow and tooling setup. It's easier to scale this up, than scale a larger setup down.

A tidy repo, bare minimum agents.md with core constraints, 4-6 small skills covering common operations and basic integration with a thin readonly MCP surface is a setup that works for local or frontier models. There's no downside to tight context with good hygiene.

## Local Models

The Frontier models are generally Mixture of Experts (MoE) models that only activate a portion of their weights, so while the ticket might say Fable/Astra are Trillion weight, we still only expect to see 80-100b active parameters.

If we're just doing the tasks from the MoE set, then a 27b dense model is only ~a third of the weights of the active frontier. That's actually not much of a gap if it handles 95% of use cases for agentic coding.

I've found the dense models (Qwen 3.6 and 3.8, 27b) to be incredibly powerful for day to day work. I've had no problem operating in a workspace with 3-4 modest repos doing cross repo work, it can even handle working in larger codebases with a bit more guidance and attention.

I've played with the local MoE `Qwen 3.6 35b-a3b`, but with only 3b active weights, it just doesn't produce the same output quality as the 27b dense.

### Loadout

`Qwen 3.8 27b` is the staple - using the base `Q4_K_M.gguf` at ~18GB. 
![Qwen Setup](/assets/local-tooling/qwen-setup.png)

We add 120k context, and the whole 32gb of the GPU is full.
<img src="/assets/local-tooling/memory-usage.png" alt="GPU - 31 GB of 32 GB in use" style="width: 420px;" />

Long sessions run at max capacity, and generate a _lot_ of heat.
<img src="/assets/local-tooling/cooking.png" alt="GPU under full load - hotspot at 95 C" style="width: 420px;" />

## Harness

Been using [Pi](https://pi.dev/) for local development work - this fully covers the agentic development cycle.

[![A Pi session against the local model](/assets/local-tooling/what-it-looks-like.png)](/assets/local-tooling/what-it-looks-like.png)

The Pi harness has a default 128k context window (which I can't fully utilise), and the harness comes with all the facilities for long horizon tasks via compact and resume.
[![Auto-compact](/assets/local-tooling/hitting-auto-compact.png)](/assets/local-tooling/hitting-auto-compact.png)

[![Post compact](/assets/local-tooling/compacted.png)](/assets/local-tooling/compacted.png)

Just remember that any compacted session is degraded!

I've also been playing with [GitAgent](https://www.gitagent.sh/). This seems more the agent as an executable pattern, and while some of the features in it are nice, I'm still not convinced of the benefits of an all in one multi-agent orchestration package.

I baked both of them into my [agent container](https://github.com/pragmatic-systems/Pragmatic.AgentSandbox) so I can mount a folder and operate from a safe docker sandbox. Mounts the working directory into a docker image, and can launch with MCP Keychain injection, and certificate bundle.

## Runtime

[LM Studio](https://lmstudio.ai/) - The runtime I'm using to host/manage the models. I could run one from the CLI, but the UI is convenient and I like having the chats as a scratch pad so I don't end up having conversations with the session repo.

Current model roster:
[![Current model roster](/assets/local-tooling/local-model-roster.png)](/assets/local-tooling/local-model-roster.png)

## Takeaway

Local is a tradeoff, and a scale. You can go from local, to hosted open weight, to full frontier. What makes sense for a company will be down to infra appetite & budget, but I see a hybrid setup with dedicated local models with frontier fallback becoming the norm.

Simple tasks (Email, text, review, common dev tasks) will be handled by local/in-house/cheap-hosted models and the frontier will be the cavalry you call in to tackle the hard stuff. I recently chewed through $150 of tokens in a couple of hours just trying to produce a plan for auditing RBAC configurations, that's not a job for local.

I like the pace of the local models - the bot reasoning is easier to follow. I have to work in terms of time budget, rather than token budget, and it's a conscious investment of attention.

The local setup works perfectly as a developer tool chain, if a little slower and requiring more thought, and the practices in running it scale easily to the heavier weight models.

I do feel that coding was the padding between decisions, and one of the biggest side effects of agentic development is that the space between decisions gets shorter. Maybe the modern challenge isn't so much the volume of code, but the decision fatigue associated with processing it.

### Credits
Header image - Sourced from [AMD](https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700.html)