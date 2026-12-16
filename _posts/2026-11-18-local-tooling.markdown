---
layout: post
author: tristan-rhodes
title: Local Tooling
excerpt: How far can you push a local LLM?
featured-image: /assets/random-numbers/featured-image.jpg
---

Everyone is shooting for the moon with the frontier. And while I don't dispute the raw power of a trillion weight model running a million token context, they also run on a monster super computer, pretty much connected directly to a power plant.

And while that's a functional setup right now - 
* I see the war in Ukraine, and the targeting of power grids and data centers (Yandex :flamingo:) and these will be strategic targets in future for any hostile actors.
* We rely on internet cables to share data across continents and provide bot services, and these already get targeted.
* Our data goes to third parties who might have data agreements now, but can also go bankrupt and sell their data as an asset that could go to anyone - eg. Character.ai
* Model fidelity can be shifted without our knowledge and the quality of answers can be degraded instead of rate limited.
* Token price or subscription budget consumption can vary wildly and be opaque in terms of calculation.

I look at OpenAI and Anthropic and they _might_ be profitable on inference, but they also rent a lot of GPU compute from Neoclouds, who are _not_ profitable on the compute they are selling, and essentially funded by Nvidia - and I can't see a world where we continue with the assumption of essentially free, infinite compute.

So all of this feels like building a massive pile of counter party risk. We are baking hard dependencies on these companies into the very fabric of our businesses, but this is all new un-tested technology that comes with poorly understood non-deterministic risk over a longer horizon.

What happens to your business if you don't have access to ultra-high performance compute or the power supplies to run it?

## The Apocalypse

So I thought - If it's the apocalypse, and everything is a wasteland. Can I pull up a diesel generator and build, host and maintain a bland, generic spa web-site (sepia, italic, inspirational). Yes I can! And I'm going to show you how!

So I played around with local Qwen 3.6 27b, figured it was pretty effective but needed some beefier hardware - and invested in a modest GPU that carried 32gb of VRAM, then spent some time tweaking the model quant/context size to fit entirely on a single GPU.

The end result - 120,000 context at ~50tok/s. I had to drop the full 128k footprint as it filled up, moved to ram and dropped everything to ~8tok/s.

I can run 1 session, it doesn't lend itself to parallel sub-agent fan out but delegation to a scoped context works well and keeps things out the main context.

Sometimes the Pi/Qwen setup gets a little keen and suddenly my room gets _veeeery_ hot and everything starts screaming.

## Rate Limiting for local models

Local tooling has lots of benefits I find compared to the odd drip feed mechanic you get with subscriptions. I don't get any anxiety when I run out of tokens.

* My code and prompt never leave my machine - I'm not sharing any data.
* Models don't change silently - There's no ranking/routing mechanism that could mean different models handle different phases of my conversation.
* I don't have a token budget - it's time spent, so I think in terms of time budget and investment of my own attention.
* I don't get rate limited or cut off, but I also can't churn out 800tok/s. So I need to think carefully about what I point the bot at.
* My context is much more limited - it forces me to consider the kinds of questions I ask and break down concepts. 1 hard query at a high reasoning can burn through the whole context and fail.
* The limited context window means I have to be very terse with Agents.md and any Skills. 20-30 lines is the general goal - I'm not going to load a multi-pager.
* The hotspot hits 95 degrees - it's like having a hair dryer pointed at my feet. Great in winter!
* Summer sucks - 40 degrees outside with a heater next to me means sessions are shorter and bot engagements are simpler.

## Local Models

Regular Use:
* Qwen 3.6 27b
* Qwen 3.8 27b

Used but not kept:
* Qwen 3.6 45b-4a
* Mistral models
* Google Gemma

I've found the dense models to be incredibly powerful for day to day work. I've had no problem operating in a workspace with 3-4 repos doing cross repo work, it can also handle larger codebases with a bit more guidance.

The Frontier models are generally Mixture of Expert (MoE) models that only activate a portion of their weights, so while the ticket might say Fable/Astra are Trillion weight, we still only expect to see 80-100b active parameters. 

If we're just doing the tasks that the MoE set would load, then a 27b dense model is only ~1/3rd of the weights of the active frontier. 

That's actually not much of a gap if it handles 95% of use cases. The model fidelity (4bit vs 16bit float) and context window (120k vs 1m) size are the other differentiators

Qwen 35b-4a is a MoE model I have played with, but with only 4b active weights, I just don't find the output as good as the 27b dense version.

## Harness

Been using Pi for most of the local development work - this covers the agentic development side of things. 
Have also been playing with [GitAgent](https://www.gitagent.sh/)

Both are baked into my agent container so I can mount a folder and operate from a safe docker sandbox.

## Runtime

LM Studio - This is the runtime I'm using to host the models. I could run it from the command line, but having the chats as a scratch pad.

## Takeaway

Local is a tradeoff. Whether it makes sense for a company will be down to risk appetite & whether, but I absolutely see a hybrid setup in future.

Simple tasks (Email, text, review, common dev tasks) will be handled by local/in-house/cheap-hosted models and the frontier will be the cavalry you call in to tackle the hard stuff. I recently chewed through $150 of tokens in a couple of hours just trying to produce a plan for auditing user RBAC configurations.

I like the pace of the local models - the bot output is less overwhelming. I work in terms of time budget, rather than token budget, and it's a conscious investment of attention. 

I do feel that coding was the padding between decisions, and one of the biggest side effects of generating code faster, is that the space between decisions gets shorter. 

So on the surface, it might look like people are being overwhelmed by the volume of code - but I actually think the overwhelming part of the equation is decision fatigue related to the increase in pace.