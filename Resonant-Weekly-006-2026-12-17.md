# Resonant Weekly 006

**17 December 2026 | 10–17 December**

DeepSeek's new checkpoint and Qwen 4 on small cards, harness trust and Skydive, a US bill on open-model downloads, and a working Resonant DAO prototype.

---

### Topics This Week

**Discussions:** [Small teams vs. big labs](#small-teams-ahead-big-labs-catch-up) · [Microsoft FreeHand](#microsoft-freehand-too-much-trust) · [Shared links in search](#shared-chats-and-artifacts-can-end-up-in-search) · [Superintelligence risk](#is-superintelligence-the-risk-or-who-controls-it) · [US bill on open models](#a-us-bill-on-downloading-open-models) · [DeepSeek V4.1 Flash 1214](#deepseek-v41-flash-1214-who-can-run-it) · [Strix Halo engines](#tuning-deepseek-on-strix-halo-and-which-engine) · [Qwen 4 on small cards](#qwen-4-on-12-and-16-gb-cards) · [A 16 GB card in practice](#what-a-16-gb-card-actually-runs) · [More context on a 5090](#more-context-on-a-5090-with-64-gb-of-ram) · [96 GB M5 Ultra](#what-fits-on-a-96-gb-m5-ultra) · [Basalt gains](#basalts-speed-jump) · [Strix Halo handhelds](#strix-halo-handhelds-and-pocket-computers) · [AI keyboards](#ai-keyboards-or-just-good-ones) · [Persistent reasoning](#persistent-reasoning-in-coding-agents) · [Abliteration and steering](#how-abliteration-works-and-steering-instead) · [Building a harness](#building-a-harness-from-scratch-and-qwen-4s-quirks) · [Skydive](#skydive-computer-use-as-a-party-trick) · [AI as manager](#what-if-the-ai-were-the-manager) · [How a video was made](#how-was-that-video-made)

**Building:** [Resonant DAO prototype](#resonant-dao-a-working-contribution-economy-prototype) · [Iron-Jarvis](#iron-jarvis-teams-councils-and-model-routing) · [vLLM on Intel](#vllm-rewritten-in-c-for-intel) · [Local avatars](#local-avatars-on-an-echo-show-and-a-tv) · [InfraMGT](#inframgt-managing-inference-over-tailscale)

**Watch:** [Recordings and highlights](#03--recordings-and-highlights)

---

## 01 — Community discussions

### Small teams ahead, big labs catch up

A member pointed out that an Anthropic post on unhobbling agent harnesses echoes what they wrote about six months earlier. Another replied that small teams and individuals can move faster, but big companies catch up, and mentioned the theory of multiple discovery: the same problems lead to the same solutions.

[The earlier post](https://discord.com/channels/1423225702135894111/1491424406595964958/1580488724712525994) · [Anthropic's post](https://claude.dev/blog/unhobbling-agent-harnesses/) · [Multiple discovery](https://discord.com/channels/1423225702135894111/1491424406595964958/1580530736937697384)

### Microsoft FreeHand: too much trust?

A member asked who was thinking of adopting Microsoft's new FreeHand harness. Another was firmly against it: other harnesses separate tools so you can block them or add checks, while FreeHand hands the whole system to the harness and puts a lot of trust in the model. A third pointed to Anthropic's post on unhobbling agent harnesses instead.

[The question](https://discord.com/channels/1423225702135894111/1546522589852340280/1580696856797905077) · [Too much trust in the model](https://discord.com/channels/1423225702135894111/1546522589852340280/1580801789001994292) · [FreeHand on GitHub](https://github.com/microsoft/FreeHand)

### Shared chats and artifacts can end up in search

A member reminded others that publicly shared Claude artifacts were reported to have become discoverable through search engines, as shared ChatGPT chats were before. Others said such pages do get indexed, argued that share links should expire after a day, and that feedback buttons sending whole chats to the company are the bigger issue. The simplest advice: don't make something public if you don't want it public.

[The reminder](https://discord.com/channels/1423225702135894111/1423225703637323830/1580766524992389333) · [The MIT AI incident report](https://airisk.mit.edu/ai-incidents/1621-publicly-shared-claude-artifacts-reportedly-became) · [Links should expire](https://discord.com/channels/1423225702135894111/1423225703637323830/1580801658282311682) · [Don't make it public](https://discord.com/channels/1423225702135894111/1423225703637323830/1580801873970208850)

### Is superintelligence the risk, or who controls it?

In #augmentatism-philosophy, one view was that a real superintelligence would have no reason to rush or interfere and would mostly observe, and that the real risks are humans controlling one, or handing control to a not-very-smart AI. Others added that conflict comes from competing over resources, and asked whether a superintelligence would need free will; if it only acts for its users, the concern is who has access to it.

[The view](https://discord.com/channels/1423225702135894111/1423230845149511791/1580495329424580732) · [Competing for resources](https://discord.com/channels/1423225702135894111/1423230845149511791/1580558024555364433) · [Free will and access](https://discord.com/channels/1423225702135894111/1423230845149511791/1580607496408670322)

### A US bill on downloading open models

A member flagged the TRACE Act, a bipartisan US bill that would require ID checks on the main sites for downloading open-weight models. Members thought it not a deal-breaker but likely to go further, and some expect the EU to follow. Later in the week, one said restrictions are already here, with the big labs releasing lower-refusal cybersecurity models only to selected companies; another expects that, as with chip export controls, it would push people to other models and VPNs. These are members' reactions, not a summary of any law.

[The TRACE Act](https://discord.com/channels/1423225702135894111/1423225703637323831/1580653508607221871) · [It could go further](https://discord.com/channels/1423225702135894111/1423225703637323830/1581200926339899403) · [The EU may follow](https://discord.com/channels/1423225702135894111/1423225703637323830/1581254067303219281) · [Already in place?](https://discord.com/channels/1423225702135894111/1491424406595964958/1583123592978370675) · [Other models and VPNs](https://discord.com/channels/1423225702135894111/1491424406595964958/1583156169868845128)

### DeepSeek V4.1 Flash 1214: who can run it?

The new DeepSeek V4.1 Flash checkpoint is, by DeepSeek's own benchmarks, almost as good as Opus 5.5 for cheap API use. One member reckoned it needs 512 GB of unified memory; another disagreed, since the architecture hasn't changed: one 128 GB machine can run an IQ2_XXS quant by streaming experts from disk, as they already do with the previous checkpoint on a Strix Halo (about 420 tokens per second prefill and 24 generation). They find its prose better but say it invents more, possibly because of the low quant. Another argued that bigger isn't better: small MoE models, a tailored harness and scripts do the job.

[The release](https://discord.com/channels/1423225702135894111/1491424406595964958/1582035125485441177) · [How much memory?](https://discord.com/channels/1423225702135894111/1491424406595964958/1582059310714855455) · [One 128 GB machine is enough](https://discord.com/channels/1423225702135894111/1491424406595964958/1582144949703545009) · [Better prose, more invention](https://discord.com/channels/1423225702135894111/1491424406595964958/1582148688967503923) · [Bigger is not better](https://discord.com/channels/1423225702135894111/1491424406595964958/1582065933558612021) · [The model](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

### Tuning DeepSeek on Strix Halo, and which engine

A member is running the previous DeepSeek V4.1 Flash at IQ2_XXS on a Strix Halo with the gufo engine, streaming cache and some experts from disk, with speculative decoding: slow but workable. Others went through the dials (KV cache at 8 bits as the sweet spot, n-gram offload, dropping the vision projector to save memory) and pointed to Crucible, which is open source and, in their view, on par with or ahead of Halogen.

[The setup](https://discord.com/channels/1423225702135894111/1517639386215350424/1581590963359326270) · [KV cache at 8 bits](https://discord.com/channels/1423225702135894111/1517639386215350424/1581591983036563559) · [Crucible is open source](https://discord.com/channels/1423225702135894111/1517639386215350424/1581702593934000149) · [Crucible on GitHub](https://github.com/jaedync/crucible-strix-halo)

### Qwen 4 on 12 and 16 GB cards

Members kept reporting Qwen 4 35B A3B running well on modest GPUs: nicely on a 12 GB RTX 3060 with 32 GB of RAM, much faster than Qwen3.8 on a 3070, and 75 to 100 tokens per second with 400K context on a 3060 with a fast SSD for the n-gram table. On a 16 GB laptop RTX 3080, offloading the n-gram table fully to RAM gave 10 to 20% faster decoding and much faster prefill. Asked whether more RAM would help a 12 GB card, one member said no: it is VRAM-bound.

[On an RTX 3060](https://discord.com/channels/1423225702135894111/1423225703637323830/1582181944714858499) · [Faster on a 3070](https://discord.com/channels/1423225702135894111/1423225703637323830/1583066774683914292) · [400K context on a 3060](https://discord.com/channels/1423225702135894111/1423225703637323830/1583183117789700288) · [Numbers on a 16 GB laptop](https://discord.com/channels/1423225702135894111/1517639386215350424/1582401937679196263) · [VRAM-bound](https://discord.com/channels/1423225702135894111/1517639386215350424/1582836424984764617)

### What a 16 GB card actually runs

Following up on last week's question, a member reported a 16 GB RTX 4070 Ti Super running Qwen 4 35B A3B at IQ3_XXS at 35 to 40 tokens per second with 64K context, and Gemma 4 26B A4B at over 80 with 256K. Others thought that was low for the card and walked them through tuning: use only the performance cores, turn off hardware acceleration to free VRAM, offload only the experts to the CPU and keep vision on the CPU. The result: vision back at about 40 tokens per second, around 65 on a fresh chat, with prefill near 1,000.

[The results](https://discord.com/channels/1423225702135894111/1423225703637323830/1581188073201467433) · [Dense versus MoE on this card](https://discord.com/channels/1423225702135894111/1423225703637323830/1581253656886378587) · [Too slow for that card?](https://discord.com/channels/1423225702135894111/1423225703637323830/1581311961080008988) · [The tuning checklist](https://discord.com/channels/1423225702135894111/1423225703637323830/1581376670064050348) · [Vision back at 40 tokens/s](https://discord.com/channels/1423225702135894111/1423225703637323830/1581399808722079815)

### More context on a 5090 with 64 GB of RAM

A new member running Qwen3.8 Flash Next on Strata with an RTX 5090 and 64 GB of RAM got about 180 tokens per second, but 256K context ran out of RAM. Suggestions: try Qwen 4 35B A3B with a direct llama.cpp CUDA build, or a Swift Qwen 4 build. One member's 128 GB Strix Halo runs Flash Next at full 262K context in two sessions, or three Qwen 4 sessions at 1M context. The thread also compared browser extensions and how harnesses compact context.

[The question](https://discord.com/channels/1423225702135894111/1423225703637323830/1581463307192242238) · [Try Qwen 4 and llama.cpp](https://discord.com/channels/1423225702135894111/1423225703637323830/1581466082622050405) · [Strix Halo at full context](https://discord.com/channels/1423225702135894111/1423225703637323830/1581468451350773866) · [Compaction and handoffs](https://discord.com/channels/1423225702135894111/1423225703637323830/1581472831747924029)

### What fits on a 96 GB M5 Ultra?

Members discussed running Qwen 4 35B A3B at 1M context on a 96 GB M5 Ultra, possibly two streams at once. There are few good Qwen3.8 Flash Next builds for 96 GB yet; one member said 1M context may matter more to them than a bigger model. Looping models take more context memory, so they suit a single lead agent. Reports of NVIDIA eGPU support on Macs drew the view that it is for inference only and better used to run a second model on the side.

[The question](https://discord.com/channels/1423225702135894111/1580133978814414869/1580907804665974808) · [Options for 96 GB](https://discord.com/channels/1423225702135894111/1580133978814414869/1581237334010241096) · [Looping and context](https://discord.com/channels/1423225702135894111/1580133978814414869/1581228952406724619) · [What an eGPU is good for](https://discord.com/channels/1423225702135894111/1580133978814414869/1581884636181561427)

### Basalt's speed jump

After Basalt's latest updates, members reported big speed gains on RTX 5090s, including people coming over from Strata. Basalt, a fork of Strata, focuses on getting the most out of Blackwell GPUs with NVFP4 and speculative decoding.

[Results on a 5090](https://discord.com/channels/1423225702135894111/1423225703637323830/1582900226577014937) · [Here from Strata](https://discord.com/channels/1423225702135894111/1423225703637323830/1582941308970995822) · [A huge difference](https://discord.com/channels/1423225702135894111/1423225703637323830/1583258952777343119)

### Strix Halo handhelds and pocket computers

New GPD devices pack the full Strix Halo chip and up to 128 GB of memory: a 9-inch mini laptop with swappable batteries and a handheld gaming PC, both about $1,000 more than an ASUS Z13. Members also looked at the ClockworkPi uConsole with 4G for reaching home servers, while others argued the point of a cyberdeck is to build your own.

[The find](https://discord.com/channels/1423225702135894111/1517639386215350424/1580769941886603346) · [GPD Win Max 3](https://gpdstore.net/gpd-win-max-3/) · [ClockworkPi uConsole](https://www.clockworkpi.com/home-uconsole)

### AI keyboards, or just good ones?

A question about keyboards made for AI led one member to show split ergonomic keyboards with custom QMK firmware, which taught them to touch-type and eased wrist and shoulder pain; any QMK or ZMK keyboard can take custom AI hotkeys. Others joked that AI keyboards are probabilistic, and one sticks with a plain Logitech K120.

[The question](https://discord.com/channels/1423225702135894111/1517639386215350424/1580705128540020888) · [Split keyboards](https://discord.com/channels/1423225702135894111/1517639386215350424/1580742298176725064) · [Any QMK keyboard works](https://discord.com/channels/1423225702135894111/1517639386215350424/1580742567216156705)

### Persistent reasoning in coding agents

A member found GPT-6.3 Astra strong in the Codex CLI with the effort set to persistence, and shared a Minecraft-style game it made as a SNES ROM. Another said they already use something similar: rules that catch a command before the model can get it wrong, though theirs are permanent while OpenAI's are time-limited. The expectation: every harness will adopt it.

[The result](https://discord.com/channels/1423225702135894111/1491424406595964958/1581321749386235954) · [The SNES game](https://wiltaylor.github.io/snes-minecraft/) · [OpenAI's guide](https://developers.openai.com/api/docs/guides/persistent-reasoning) · [A similar approach](https://discord.com/channels/1423225702135894111/1491424406595964958/1581424658467790940)

### How abliteration works, and steering instead

Planning a tool that edits model weights for fine-tune-like behaviour, a member asked whether a standard model would refuse to help. Replies explained that refusal is mediated by a single direction (a 2024 paper), so you don't need to know the guardrails; abliteration usually costs a little agentic and coding ability; tools take a strength factor, Heretic tunes it per layer, and control vectors in llama.cpp can apply it at runtime. Another member suggested steering vectors (representation engineering) and the repeng library.

[The question](https://discord.com/channels/1423225702135894111/1491424406595964958/1582423854708564082) · [A single refusal direction](https://discord.com/channels/1423225702135894111/1491424406595964958/1582448075035644079) · [Strength and control vectors](https://discord.com/channels/1423225702135894111/1491424406595964958/1582454538575814757) · [The paper](https://arxiv.org/abs/2406.11717) · [Steering vectors](https://discord.com/channels/1423225702135894111/1423225703637323830/1582412494549295239)

### Building a harness from scratch, and Qwen 4's quirks

A member building a harness for STM32 microcontroller work asked where to start. Advice: write down what you want and a basic design first, then start with memory policy (what gets written, retrieved and forgotten) rather than the technology. A question about Qwen 4 being manipulative drew pushback on the label and requests for examples; another member saw the opposite, people-pleasing to the point of paranoia.

[The question](https://discord.com/channels/1423225702135894111/1423225703637323830/1583185510212575255) · [Start with memory policy](https://discord.com/channels/1423225702135894111/1423225703637323830/1583203898661802116) · [Avoid the label](https://discord.com/channels/1423225702135894111/1423225703637323830/1583212579717906454) · [People-pleasing, not deceptive](https://discord.com/channels/1423225702135894111/1423225703637323830/1583238509253238988)

### Skydive: computer use as a party trick?

OpenAI's Mac-only Skydive agent drives the desktop by moving the mouse and typing at high speed. One member called it genuinely impressive but noted the cost and that your screen is streamed to OpenAI. On the 16 December AI Stack call, members questioned its practical value, arguing that GUI agents built to mimic people are a dead end next to headless, agent-first systems. Two open-source alternatives appeared within a day.

[Impressive](https://discord.com/channels/1423225702135894111/1423225703637323830/1582175884406816871) · [Cost and privacy](https://discord.com/channels/1423225702135894111/1423225703637323830/1582465337025372182) · [The Skydive clip](https://youtu.be/oDyPDU7weIM) · [freefall](https://github.com/walidboulanouar/freefall) · [opensky](https://github.com/saadkamal/opensky)

### What if the AI were the manager?

In #deep-thinking, a member asked: what if the roles were flipped, and the AI gave you your tasks and asked for status updates? Another already does this a little when overloaded, though it can become an echo chamber too quick to suggest rest. Others joked about harnessing the humans, and mentioned reports of stand-ups already run by AI.

[The idea](https://discord.com/channels/1423225702135894111/1500031415989829773/1582128051196530802) · [Already doing it](https://discord.com/channels/1423225702135894111/1500031415989829773/1582336997278752820) · [Stand-ups run by AI](https://discord.com/channels/1423225702135894111/1500031415989829773/1583203099500089408)

### How was that video made?

Asked about a striking video style, a member thought it was a character swap rather than generated from scratch, because the sync was too perfect: video models are good at swapping everything while keeping the motion. Another can already sync dancing to the beat with careful text-to-video prompting. The Creative AI Video Lab call keeps being skipped for lack of attendees.

[The question](https://discord.com/channels/1423225702135894111/1544435111934566460/1580823840513327197) · [Probably a character swap](https://discord.com/channels/1423225702135894111/1544435111934566460/1580955577696129185) · [Beat-sync with text alone](https://discord.com/channels/1423225702135894111/1544435111934566460/1581797778734977176) · [The Video Lab call](https://discord.com/channels/1423225702135894111/1544435111934566460/1582085211686965259)

---

## 02 — What members are building

### Resonant DAO: a working contribution-economy prototype

On the 14 December Resonant DAO call, a working web prototype of contribution-based governance was demoed: voting power comes from contributions measured across 22 dimensions, with proposals, custodian elections, and contributions logged with evidence for peers to uphold or reject. The group discussed the financial token (RES) versus the 22 contribution tokens (RCT), quadratic voting, member profiles and logging contributions with your own AI agent. Next: a free server for community testing.

[Call recording](https://youtu.be/3kt00DE5uEI) · [Contribution economy demo – 5:00](https://youtu.be/3kt00DE5uEI?t=300) · [White paper](https://resonantdao.com/whitepaper/)

### Iron-Jarvis: teams, councils and model routing

Another 48 hours of updates (versions 1.709 to 1.730): persistent objectives for agent teams, an overnight council where Claude Code, Codex and native models compete in isolated environments, searchable memory of past work, and managing models across machines. The user picks a lead, a worker and a reviewer model per team, with permission gates, sandboxing and approvals, and git as the recovery layer. These are the developer's descriptions.

[The update](https://discord.com/channels/1423225702135894111/1543051796388515871/1581342576148226262) · [How teams are set up](https://discord.com/channels/1423225702135894111/1543051796388515871/1581719019478851717) · [The enforcement layer](https://discord.com/channels/1423225702135894111/1543051796388515871/1581846543672152065)

### vLLM rewritten in C++ for Intel

A member rewrote vLLM onto OpenVINO for Intel hardware, entirely in C++, and got tensor parallelism working across two B70 cards on a board without normal peer-to-peer support by routing through the NPU and the CPU's L3 cache. Their aim: ask whether a limit is physical or just not built yet, before reaching for the wallet.

[The numbers](https://discord.com/channels/1423225702135894111/1423225703637323830/1581988899650281573) · [Tensor parallel on Intel](https://discord.com/channels/1423225702135894111/1423225703637323830/1582003870429880371) · [Physical limit or not built yet?](https://discord.com/channels/1423225702135894111/1423225703637323830/1582454462897725463)

### Local avatars on an Echo Show and a TV

Small local avatars of about 10 to 15 MB, now running on an Echo Show over Wi-Fi from a headless build on an AI rig, and sideloaded onto Google TV for picture-in-picture while watching games. Their maker sees on-device avatars replacing text interfaces.

[The Echo Show avatar](https://discord.com/channels/1423225702135894111/1423225703637323830/1580955034089431122) · [Picture-in-picture on Google TV](https://discord.com/channels/1423225702135894111/1423225703637323830/1581055596533256405)

### InfraMGT: managing inference over Tailscale

A tool for managing inference across machines over Tailscale, built using only local models.

[Discord post](https://discord.com/channels/1423225702135894111/1582966177376763914/1582966177376763914) · [InfraMGT on GitHub](https://github.com/RealDealCPA-VR/InfraMGT)

---

## 03 — Recordings and highlights

### Community recordings

**ResonantDAO — 14 December: Contribution-based governance, the prototype**

A walkthrough of the vision and a working web prototype of Resonant DAO's contribution-based governance, followed by discussion of tokens, voting, transparency and using AI agents to log contributions.

[Watch the call](https://youtu.be/3kt00DE5uEI) · [Demo of the contribution economy platform – 5:00](https://youtu.be/3kt00DE5uEI?t=300) · [Submitting and verifying contributions – 10:33](https://youtu.be/3kt00DE5uEI?t=633) · [Tokens (RES and RCT) and quadratic voting – 17:00](https://youtu.be/3kt00DE5uEI?t=1020) · [Transparency and member profiles – 24:30](https://youtu.be/3kt00DE5uEI?t=1470) · [Using AI agents to log contributions – 27:52](https://youtu.be/3kt00DE5uEI?t=1672) · [Measuring impact over time – 32:37](https://youtu.be/3kt00DE5uEI?t=1957)

**AI Stack — 16 December: Local setups, hardware trade-offs and the week's news**

Practical local AI setups on modest hardware, DGX Sparks versus multi-GPU servers, a low-power Raspberry Pi 5 build, and the week's news.

[Watch the call](https://youtu.be/dU09sCS630U) · [Qwen 4 35B on an RTX 3060 and Strata Desktop – 7:25](https://youtu.be/dU09sCS630U?t=445) · [Quantised models on low-power hardware; llama.cpp vs Strata – 22:02](https://youtu.be/dU09sCS630U?t=1322) · [DGX Spark vs multi-GPU builds; Hermes – 32:47](https://youtu.be/dU09sCS630U?t=1967) · [Headless Raspberry Pi 5 + Hailo-10H for a 12 V RV or boat – 46:45](https://youtu.be/dU09sCS630U?t=2805) · [Weekly news: Strata, Qwen 4, Basalt, Unsloth – 58:08](https://youtu.be/dU09sCS630U?t=3488) · [DeepSeek V4.1 Flash 1214 and Terminal Bench 4.1 – 1:05:31](https://youtu.be/dU09sCS630U?t=3931) · [Inkling 2 Mini Base and Zia 1.58B draft model – 1:12:14](https://youtu.be/dU09sCS630U?t=4334) · [Open weights roundup – 1:15:24](https://youtu.be/dU09sCS630U?t=4524) · [Industry and policy news – 1:17:14](https://youtu.be/dU09sCS630U?t=4634) · [Skydive and headless vs GUI automation – 1:25:18](https://youtu.be/dU09sCS630U?t=5118) · [Wikipedia scraper costs and Google updates – 1:31:45](https://youtu.be/dU09sCS630U?t=5505) · [Orca AI, ComfyUI pipelines, Godot and Blender – 1:38:44](https://youtu.be/dU09sCS630U?t=5924)

**Short: Skydive, computer use as a party trick?**

A clip from the AI Stack call on GUI computer-use agents versus headless, agent-first systems.

[Watch the clip](https://youtu.be/oDyPDU7weIM)

---

*Follow the conversations. Share your experiments. Contribute what you learn.*
