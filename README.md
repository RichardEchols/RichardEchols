# Richard Echols

**Applied AI Engineer · Founder of RMDW · Builder of the Jah private LLM platform**

I build AI systems end to end and run them in production: model serving on my own GPUs, the API gateway in front of it, the agent products on top, and the business deployments that use them.

## Jah: a private LLM platform

- **Seven major versions, Jah 1.0 to Jah 7.0**, shipped June to October 2026. Each one is promoted through an eval gate with one-command rollback.
- Served on **4x NVIDIA RTX PRO 6000 Blackwell** with SGLang: 1M-token context, vision, tool calling, up to **1,354 tokens/sec** aggregate.
- **Time to first token cut from 33 s to 0.33 s** with FP8 KV cache, chunked prefill and priority scheduling. Speculative decoding took single-stream decode from about 40 to 92.8 tok/s.
- **Jah 7.0 launch run (Oct 17):** 34 hidden-test coding tasks, two runs each. Jah 7.0 scored 66/68, GPT-6.1 Sol 66/68, Claude Opus 5.5 65/68.
- **Public benchmark:** pass@1 against hidden unit tests in a sandbox. Every task, test and transcript is published, losses included. Jah 7.0: 19/20 on the main battery, 14/14 on the hard suite. → [kiyomibot.ai/benchmarks](https://kiyomibot.ai/benchmarks)
- **16 open-weight models** on Hugging Face, 2,700+ downloads. → [huggingface.co/RMDWLLC](https://huggingface.co/RMDWLLC)
- **Mac Studio cluster:** ran GLM-5.2 (753B) and Kimi K2.7 (1T) across four Mac Studios with distributed MLX over Thunderbolt RDMA.
- **Trained from scratch:** small language models (42M and 138M parameters) with a custom 32k BPE tokenizer on two DGX Sparks.

## The gateway

One endpoint that speaks **OpenAI Chat Completions, Anthropic Messages and OpenAI Responses**, so Claude Code, Codex and Claude Desktop work against it with no changes. Runs on Cloudflare Workers. Hashed keys, metering, per-key concurrency guards, priority lanes and three-tier health-checked failover. Paying customers get a key with no human in the loop.

## Products

| Product | What it is |
|---|---|
| **Kiyomi** | AI platform for businesses: agents, artifacts, private document search, connectors, and usage billing with auto reload. 2,000+ users. [kiyomibot.ai](https://kiyomibot.ai) |
| **RMDW Law** | Case management for law firms, built with practicing attorneys: deadline countdowns, a court calendar that lands in Outlook, discovery tracking, verified case-law citations, iManage and NetDocuments import, a Word add-in, and a drafter that writes from what the file already holds. The AI runs under zero data retention. [rmdwlaw.com](https://rmdwlaw.com) |
| **KiyomiKode Desktop** | Signed, notarized macOS agent app on the Claude Agent SDK. 67 releases, background computer use, Chrome control, 55 connectors, 548-test release gate. [Releases](https://github.com/RichardEchols/kiyomikode-desktop-releases) |
| **RMDW Academy** | "Build your business with Claude": lessons Claude writes for each business, graded against a rubric. [academy.rmdw.ai](https://academy.rmdw.ai) |
| **Second Key** | Claude Code plugin and MCP server that blocks risky agent actions. [secondkey.ai](https://secondkey.ai) |

## Client work

RMDW is my AI company for Atlanta businesses. We set up AI for the business, build the systems, and run them month to month. Recent builds:

- Rebuilt a 404-product Shopify store, fixed 159 false sold-outs, and automated weekly SEO.
- An AI phone receptionist with live transfer, two-way SMS, a CRM and a website chatbot for a technology company.

Product source is private. The public repos below show the work I can share.

## Public repos

- [jw-research](https://github.com/RichardEchols/jw-research): MCP server and prompt pack that gives any AI agent grounded research in the Watchtower Online Library.
- [super-kaiju](https://github.com/RichardEchols/super-kaiju): a 480B coding model served pipeline-parallel across two Mac Studios.
- [kiyomikode-desktop-releases](https://github.com/RichardEchols/kiyomikode-desktop-releases): signed macOS builds and the auto-update feed.
- [rmdw-ai-systems-portfolio](https://github.com/RichardEchols/rmdw-ai-systems-portfolio): the kinds of business systems RMDW builds, with selected client sites.

## Stack

**Inference:** SGLang, vLLM, llama.cpp, MLX distributed, speculative decoding, FP8 / FP4 / NVFP4 / GGUF, LoRA fine-tuning
**Agents:** Claude Agent SDK, Anthropic and OpenAI APIs, MCP, tool use, computer use, RAG (pgvector, BM25)
**Platform:** Python, TypeScript, Next.js, React, Swift, Electron, Cloudflare Workers, Vercel, Neon Postgres, Stripe, Docker, Ubuntu

## Background

Enterprise and public sector before RMDW: a $1.6M ARR AI and FinOps portfolio at IBM and TBM analytics for a $7B IRS IT portfolio. Today I build Power BI analytics and Claude-assisted Power Platform automation for federal health IT leadership. M.S. Mathematics.

## Links

[rmdw.ai](https://rmdw.ai) · [kiyomibot.ai](https://kiyomibot.ai) · [LinkedIn](https://www.linkedin.com/in/richard-echols/) · [YouTube @RichardBEchols](https://www.youtube.com/@RichardBEchols) (AI video essays, including [The Story of Anthropic](https://www.youtube.com/watch?v=jFfcP1939UY)) · [Hugging Face](https://huggingface.co/RMDWLLC)
