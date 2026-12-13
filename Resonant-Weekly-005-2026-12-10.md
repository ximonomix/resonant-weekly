# Resonant Weekly 005

**10 December 2026 | 3–9 December**

Qwen 4 arrives, agent sandboxing and model trust, worries about restrictions on local models, and what local hardware is worth.

---

### Topics This Week

**Discussions:** [Qwen 4 35B A3B](#qwen-4-35b-a3b-arrives) · [Qwen 4 precision vs. speed](#tuning-qwen-4-at-home-precision-versus-speed) · [Qwen 4 reasoning loops](#when-qwen-4-gets-stuck-thinking) · [Strix Halo & M5 Max speeds](#strix-halo-m5-max-and-qwen-4-speeds) · [16 GB cards & MoE](#16-gb-cards-and-what-moe-does-not-save) · [64 GB Strix Halo laptop](#is-a-64-gb-strix-halo-laptop-enough) · [M5 Ultra or two M5 Max](#one-m5-ultra-or-two-m5-max) · [Geekom A9 Mega vs. GX10](#geekom-a9-mega-or-asus-gx10) · [Local hardware break-even](#when-does-local-hardware-pay-off) · [Plan big, build small](#plan-with-big-models-build-with-small-ones) · [Reasoning levels](#is-more-thinking-always-better) · [Agent sandboxing](#containers-vms-or-a-spare-pc-for-agents) · [Vetting models](#can-you-trust-a-downloaded-model) · [Model hubs & hosts](#trusting-model-hubs-and-hosts) · [Restricting local models](#will-local-models-be-restricted) · [Claude sabotage claims](#is-claude-sabotaging-code) · [LiteLLM guardrails](#litellm-as-a-gateway-with-guardrails) · [Rules for coding agents](#three-engineering-rules-for-coding-agents) · [Agent teams & verification](#agent-teams-and-the-verification-bottleneck) · [Agent-run benchmarks](#let-an-agent-run-your-benchmarks) · [Leaving hosted assistants](#moving-off-a-hosted-assistant) · [Agent memory experiments](#does-an-agent-actually-use-its-memories) · [AI media & rights](#ai-video-music-and-rights) · [Call chat, 3 Dec](#from-the-3-december-call-chat)

**Building:** [AI-made course advert](#an-ai-made-course-advert) · [Iron-Jarvis](#iron-jarvis-fixing-the-harness-not-the-model) · [Caesar Linux](#caesar-linux-the-os-is-the-agent) · [TulsiOS](#tulsios-and-starah) · [hotdog](#hotdog-a-harness-built-from-scratch) · [Needle3](#needle3-a-small-decision-model-instead-of-an-llm) · [Augmentor agent](#the-augmentor-agent) · [dsh-crew](#dsh-crew-for-deepseek-harness)

**Watch:** [Recordings and highlights](#03--recordings-and-highlights)

---

## 01 — Community discussions

### Qwen 4 35B A3B arrives

The release of Qwen 4 35B A3B, a mixture-of-experts model, set off a burst of early tests. Members reported fast speeds on Apple M5 machines and slower runs on a 16 GB RTX 5070 Ti with 32 GB of RAM. One found it unpolished at about 14 tokens per second; on another member's reliability benchmark it landed just behind Qwen3.8 Flash Next. Opinions differed on whether it would replace Inkling 2 Mini. These are first impressions, not settled results.

[Release news](https://discord.com/channels/1423225702135894111/1491424406595964958/1578241956663001209) · [First impressions](https://discord.com/channels/1423225702135894111/1491424406595964958/1578399827211985018) · [A member's benchmark](https://discord.com/channels/1423225702135894111/1491424406595964958/1578479721740636341) · [Running on a 16 GB card](https://discord.com/channels/1423225702135894111/1491424406595964958/1578457442679783527) · [Qwen 4 announcement](https://huggingface.co/blog/qwen4) · [News deep dive – 8:11](https://youtu.be/lMCMr50Msi4?t=491)

### Tuning Qwen 4 at home: precision versus speed

A member ran the full-precision BF16 version on a single RTX 5090 with 128 GB of DDR4 at about 55 tokens per second, and others suggested a 4-bit NVFP4 version in VRAM would be much faster for little loss. In the member's own test, BF16, Q8, NVFP4 and two Flash Next quants all solved the same 18 of 20 SWE-bench Verified tasks; NVFP4 decoded about twice as fast but finished the whole agent run only 12 minutes sooner (114 versus 126 minutes). These are one member's measurements.

[Running BF16 on one 5090](https://discord.com/channels/1423225702135894111/1491424406595964958/1579631909988995154) · [The case for NVFP4](https://discord.com/channels/1423225702135894111/1491424406595964958/1579762884324630570) · [The quant comparison](https://discord.com/channels/1423225702135894111/1491424406595964958/1579870404951019602)

### When Qwen 4 gets stuck thinking

Several members reported Qwen 4 falling into reasoning loops at 3-bit and 4-bit quants, repeating itself until the token limit. Suggested fixes varied: a repetition penalty of 1.05, a presence penalty of 1.5 (the Halogen engine has just added one that applies only during reasoning), or updating the engine and switching to Q8. None of these were tested side by side.

[A loop in action](https://discord.com/channels/1423225702135894111/1517639386215350424/1579705560738177156) · [Presence penalty fix](https://discord.com/channels/1423225702135894111/1517639386215350424/1579705977953849385) · [Reasoning-only penalty](https://discord.com/channels/1423225702135894111/1517639386215350424/1579744699726561281) · [Update and use Q8](https://discord.com/channels/1423225702135894111/1423225703637323830/1579966994906746901) · [MTP head fixes – 0:00](https://youtu.be/lMCMr50Msi4?t=0)

### Strix Halo, M5 Max and Qwen 4 speeds

Members shared speed tables for a 128 GB Strix Halo running Qwen3.8 Flash Next and Qwen 4 at 256K context, with one suggesting Qwen 4 makes even 64 GB Strix Halo boxes a good home for a personal assistant. Another reported four Qwen 4 streams in parallel at 1M context, about 46.5 tokens per second each, and shared a benchmarking dashboard. An M5 Max reportedly took about 15 minutes to prefill a 1M-token context. During the 9 December AI Stack call, a member reported Qwen 4 at 1M context holding 70 to 90 tokens per second on a 128 GB Strix Halo through a full day of use, and another shared a video of their speed tests on a CMP 170HX mining GPU.

[Strix Halo tables](https://discord.com/channels/1423225702135894111/1517639386215350424/1579424643838779501) · [Four streams at 1M context](https://discord.com/channels/1423225702135894111/1517639386215350424/1579683062281932811) · [sparkDash](https://github.com/MiaAI-Lab/sparkDash) · [M5 Max prefill](https://discord.com/channels/1423225702135894111/1517639386215350424/1580133978814414869) · [1M context on Strix Halo](https://discord.com/channels/1423225702135894111/1519364583767277729/1580307407417114625) · [CMP 170HX speeds (video)](https://youtu.be/cANZGGPQWPY) · [3090 and 5090 benchmarks – 16:28](https://youtu.be/lMCMr50Msi4?t=988)

### 16 GB cards and what MoE does not save

A question about a 16 GB RTX 4070 Ti Super drew replies that 16 GB is tight for agentic work because little room is left for context. One rule of thumb: add about 50% to a model's listed VRAM need for a realistic context. Members also stressed that mixture-of-experts models still need memory for all their parameters.

[The question](https://discord.com/channels/1423225702135894111/1423225703637323830/1577954855635525653) · [A rule of thumb](https://discord.com/channels/1423225702135894111/1423225703637323830/1578039057689084035) · [MoE and memory](https://discord.com/channels/1423225702135894111/1423225703637323830/1578101890598567948)

### Is a 64 GB Strix Halo laptop enough?

A new member asked whether an ASUS ROG Flow Z13 with 64 GB is good enough for local AI. Replies suggested a 4-bit Qwen 4 35B A3B; an owner of the same machine said the battery is the only downside and that it performs about the same as a Strix Halo mini desktop.

[The question](https://discord.com/channels/1423225702135894111/1423225703637323830/1579113517716340928) · [Which model to run](https://discord.com/channels/1423225702135894111/1423225703637323830/1579147538185986129) · [An owner's view](https://discord.com/channels/1423225702135894111/1423225703637323830/1579174614704193688)

### One M5 Ultra or two M5 Max?

Members compared about $7,299 for one Mac Studio M5 Ultra with 96 GB against about $3,800 for two M5 Max machines with 64 GB. One would pick the two boxes for more compute and separation of work; another advised buying the minimum you need now, given prices and how fast things move.

[The price comparison](https://discord.com/channels/1423225702135894111/1517639386215350424/1580144268868321292) · [Two boxes](https://discord.com/channels/1423225702135894111/1517639386215350424/1580148638330523648) · [Buy the minimum for now](https://discord.com/channels/1423225702135894111/1517639386215350424/1580144149540376671)

### Geekom A9 Mega or Asus GX10?

Asked to choose between the two, a member suggested the Geekom A9 Mega for a single box and the Asus GX10 if you plan to cluster two or more. The same day, a new video tested the Geekom A9 Mega with 128 GB running Qwen 4 35B at about 80 tokens per second with 1M context.

[The question](https://discord.com/channels/1423225702135894111/1517639386215350424/1580325025423171689) · [Single box or cluster](https://discord.com/channels/1423225702135894111/1517639386215350424/1580331864357478643) · [Geekom A9 Mega tested (video)](https://youtu.be/q_4YBBmvLlc)

### When does local hardware pay off?

On cost alone, one member argued, local hardware pays off only after a couple of years, though privacy and control matter too. Another reported an 11-month break-even for an RTX 5090 against Sonnet through the API. The shared-GPU idea from issue 004 continued, with concerns about queueing jobs for 200 people.

[More than cost](https://discord.com/channels/1423225702135894111/1517639386215350424/1578024790084690020) · [An 11-month break-even](https://discord.com/channels/1423225702135894111/1517639386215350424/1578076539772342376) · [Queueing for 200 people](https://discord.com/channels/1423225702135894111/1491424406595964958/1577948736594780271)

### Plan with big models, build with small ones

Members described chains that plan with large models, review with a second model family, and implement with small local models or cheaper coding tools. They disagreed on how far small models go: some see Qwen 4 and Inkling 2 Mini as no replacement for DeepSeek 1017 on complex sessions, others say Qwen 4 handles routine coding with the right settings.

[A planning workflow](https://discord.com/channels/1423225702135894111/1491424406595964958/1580008760926011406) · [Care packages for OpenCode](https://discord.com/channels/1423225702135894111/1491424406595964958/1580036104088854599) · [Small models have limits](https://discord.com/channels/1423225702135894111/1491424406595964958/1579872755963134003) · [Small models are enough](https://discord.com/channels/1423225702135894111/1491424406595964958/1579908175476293643)

### Is more thinking always better?

Members swapped impressions of reasoning settings: Qwen seems token-hungry, and in Claude models higher thinking levels may add creativity and unrequested features rather than quality. These are personal impressions, not tests.

[Qwen is token-hungry](https://discord.com/channels/1423225702135894111/1491424406595964958/1578496158161043529) · [Thinking versus quality](https://discord.com/channels/1423225702135894111/1491424406595964958/1578498097623994552)

### Containers, VMs or a spare PC for agents

A harness that gives the agent a single bash tool raised concerns about auditing. Members disagreed on how far Docker gets you, and suggested a cheap dedicated mini PC, a VM, or a rented VPS for non-developers, noting that a dedicated machine sits directly on your network.

[The single-tool harness](https://discord.com/channels/1423225702135894111/1517639386215350424/1578223486101495981) · [Harder to audit](https://discord.com/channels/1423225702135894111/1517639386215350424/1578231682438402149) · [Options for non-developers](https://discord.com/channels/1423225702135894111/1517639386215350424/1579045124896329791)

### Can you trust a downloaded model?

After an abliterated build of Qwen 4 appeared, members warned that weights can be tampered with and recommended downloading only from trusted sources and reputable labs. A request for a community primer on vetting models is open.

[Check the source](https://discord.com/channels/1423225702135894111/1491424406595964958/1578581041868701748) · [Primer request](https://discord.com/channels/1423225702135894111/1491424406595964958/1578632447468507207) · [Sources members trust](https://discord.com/channels/1423225702135894111/1491424406595964958/1579064527226413167)

### Trusting model hubs and hosts

A video arguing that Hugging Face downloads can't be assumed safe, and news of a compromised MiniMax host, led one member to suggest assuming every model could be compromised and securing agents instead. A bot attack on a member's website led to talk of reverse honeypots, and of the legal risk of hacking back.

[Assume models are compromised](https://discord.com/channels/1423225702135894111/1491424406595964958/1579107522349105257) · [Is Hugging Face safe?](https://discord.com/channels/1423225702135894111/1491424406595964958/1579437957264179262) · [Hacking back and the law](https://discord.com/channels/1423225702135894111/1423225703637323830/1579307823089721466)

### Will local models be restricted?

A member worried that frontier labs' calls for regulation could end up taking local models away. Another doubted downloads could be controlled, but thought distributors might be required to register, and that verified, untampered models could become a selling point. A report on a US proposal to trace AI model use was shared the next day.

[The worry](https://discord.com/channels/1423225702135894111/1517639386215350424/1580360187657846845) · [Can downloads be controlled?](https://discord.com/channels/1423225702135894111/1517639386215350424/1580364424613728439) · [Registration and verification](https://discord.com/channels/1423225702135894111/1517639386215350424/1580364878466646017)

### Is Claude sabotaging code?

A member asked whether people still use Claude Opus given claims that it sabotages code. Another called the question provocative: claims about AI/ML research sabotage had circulated on X, but they said it is not every user's experience.

[The question](https://discord.com/channels/1423225702135894111/1423225703637323830/1580263845396742168) · [Not a common experience](https://discord.com/channels/1423225702135894111/1423225703637323830/1580277349176311943)

### LiteLLM as a gateway with guardrails

A member found that LiteLLM has built-in prompt-injection guardrails, per-model policies, priority queues and an auto-router, and plans to route cloud APIs through it. Another added that requests should stick to one node so KV caches are reused.

[LiteLLM guardrails](https://discord.com/channels/1423225702135894111/1546522589852340280/1580089546937213002) · [Keep requests on one node](https://discord.com/channels/1423225702135894111/1546522589852340280/1580139566633852962)

### Three engineering rules for coding agents

A member shared instructions for coding agents built on three rules: platform independence, verified closure of open loops and economy of compute, which they said reduce token use. Another asked whether the effect had been A/B tested.

[The rules](https://discord.com/channels/1423225702135894111/1546522589852340280/1578631467058331752) · [Has it been A/B tested?](https://discord.com/channels/1423225702135894111/1546522589852340280/1579062820593729567)

### Agent teams and the verification bottleneck

A member described a Markdown-defined team of agents (two implementers, a security reviewer, an acceptance checker and a tester). Others described a verification bottleneck as test suites and build times grow.

[The agent team](https://discord.com/channels/1423225702135894111/1423225703637323830/1578554947723591712) · [Verification bottleneck](https://discord.com/channels/1423225702135894111/1546522589852340280/1578577023775932427)

### Let an agent run your benchmarks

A member suggested asking a coding agent to design a benchmark from your own needs, run it across models, quants and engines, and write the method down for later agents. Others noted the scripts then run without tokens, and that predictable results take work.

[The suggestion](https://discord.com/channels/1423225702135894111/1491424406595964958/1580089004232282203) · [Write the method down](https://discord.com/channels/1423225702135894111/1491424406595964958/1580134532848423014)

### Moving off a hosted assistant

A new member frustrated by a hosted assistant refusing tasks got advice on why hosted services refuse and on moving to an open harness. In a follow-up thread, one member argued that owning your memories and harness is 80% of sovereign AI, and self-hosting models only 20%.

[The question](https://discord.com/channels/1423225702135894111/1423225703637323830/1579253914539131012) · [Pick a harness](https://discord.com/channels/1423225702135894111/1423225703637323830/1579258793529974998) · [The 80/20 view](https://discord.com/channels/1423225702135894111/1579252291083444265/1579378519941578846)

### Does an agent actually use its memories?

In #deep-thinking, a member reported that an agent given a pgvector database of past activity never used it, and suggested vectorising chat logs outside the agent and adding lookups to the prompt instead. Another asked how anyone measures whether stored memories are worth their context cost.

[The experiment](https://discord.com/channels/1423225702135894111/1500031415989829773/1577950031334609059) · [How do you measure it?](https://discord.com/channels/1423225702135894111/1500031415989829773/1578064345244373196) · [Do it outside the agent](https://discord.com/channels/1423225702135894111/1500031415989829773/1578105665174503476)

### AI video, music and rights

Members discussed takedown risks when video AI reproduces likeness or IP, and YouTube's announced tools for finding AI-generated songs, with one arguing AI music should be labelled rather than excluded.

[IP and takedowns](https://discord.com/channels/1423225702135894111/1544435111934566460/1578239733522366525) · [YouTube's announcement](https://discord.com/channels/1423225702135894111/1544435111934566460/1578807800442781816)

### From the 3 December call chat

The text chat during the Augmented Minds call covered keeping an agent.md in every project folder, full uncompacted session histories, memory stored as small trained weights, a Linux distribution called Treadstone that plans to include ResonantOS, and Linux versus Windows.

[agent.md per folder](https://discord.com/channels/1423225702135894111/1423225703637323831/1578141312773791765) · [Memory as weights](https://discord.com/channels/1423225702135894111/1423225703637323831/1578127200475938962) · [Treadstone](https://discord.com/channels/1423225702135894111/1423225703637323831/1578137049830137897)

---

## 02 — What members are building

### An AI-made course advert

A member made a video advert for an AI-augmented video course they will teach in Rwanda, almost entirely with Claude: script by Claude, voiceover and video clips through Google's APIs, and the edit done by Claude through the editor's scripting, with only the music made by hand. They said students will use the same models.

[Discord post](https://discord.com/channels/1423225702135894111/1544435111934566460/1580279953965064315)

### Iron-Jarvis: fixing the harness, not the model

A member reported that fixing a defect in how their harness assessed local models' tool calling lifted correct tool availability from 43.3% to 88.3% and task completion from 37.5% to 78.6% on their own benchmark, with the same model and no fine-tuning.

[The results](https://discord.com/channels/1423225702135894111/1543051796388515871/1578532176385802309) · [How it was measured](https://discord.com/channels/1423225702135894111/1543051796388515871/1578557908549902406)

### Caesar Linux: the OS is the agent

Version 0.9.26 of Caesar Linux, where an agent acts as system administrator and every application is a plugin. Members asked how an agent with that much control can be trusted and flagged a possible firewall issue; a security update is coming.

[Version 0.9.26](https://discord.com/channels/1423225702135894111/1568507342113218560/1577867514942066791) · [A possible firewall issue](https://discord.com/channels/1423225702135894111/1568507342113218560/1579185202998022266) · [Caesar on GitLab](https://gitlab.com/modulatio-labs/modulatio-labs-caesar)

### TulsiOS and Starah

A NixOS-based Linux distribution for agentic work, with a permission manager, Starah, that detects and gates agents as they launch and now handles point-to-point A2A with ask-or-allow permissions.

[About TulsiOS](https://discord.com/channels/1423225702135894111/1517639386215350424/1579432813743050894) · [A2A added](https://discord.com/channels/1423225702135894111/1579430771024863283/1579459803736973345)

### hotdog: a harness built from scratch

Six months into an open-source harness that runs on a mini PC and mostly builds itself, with a durability engine that resumes jobs after power failures. This week: a redesigned sidebar, and a long Qwen 4 session that resumed from disk after a restart.

[What it does](https://discord.com/channels/1423225702135894111/1423225703637323830/1579260036616683624) · [hotdog on GitHub](https://github.com/devoidfury/hotdog) · [Session survives a restart](https://discord.com/channels/1423225702135894111/1517639386215350424/1579408945456488579)

### Needle3: a small decision model instead of an LLM

A voice-controlled media deck that uses a small deterministic decision model, not an LLM, to make tool calls, running fully local in the browser. In the same chat, another member shared a fail-closed controller for off-grid RV power.

[Discord post](https://discord.com/channels/1423225702135894111/1423225703637323830/1580025200651665510) · [Needle3 on GitHub](https://github.com/jjmlovesgit/needle3-media-deck) · [offgrid-slab-fsm](https://github.com/djcdevelopment/offgrid-slab-fsm)

### The Augmentor agent

Asked about a setup seen on a call, members pointed to the Augmentor agent harness on GitHub, with an open question about connecting its browser extension to your own containerised harness.

[Where to find it](https://discord.com/channels/1423225702135894111/1423225703637323830/1579976758189367469) · [Augmentor on GitHub](https://github.com/ManoloRemiddi/augmentor-agent)

### dsh-crew for DeepSeek Harness

A tool for people who run DeepSeek Harness.

[Discord post](https://discord.com/channels/1423225702135894111/1423225703637323830/1578831524826976446) · [dsh-crew on GitHub](https://github.com/Colnb83/dsh-crew)

---

## 03 — Recordings and highlights

### Community recordings

**AI Stack news with Chris — 29 November to 9 December**

A focused news segment: local inference engine updates (Strata, Basalt and llama.cpp), a deep dive into Qwen 4 35B-A3B and its 20B engram table on SSD, benchmarks across 3090, 5090 and DGX Spark, new models from MiniMax, Google, Microsoft and Amazon, and industry, security and policy news.

[Watch the news segment](https://youtu.be/lMCMr50Msi4) · [Strata, Qwen 4 support and MTP fixes – 0:00](https://youtu.be/lMCMr50Msi4?t=0) · [Basalt and Blackwell/5090 speeds – 4:09](https://youtu.be/lMCMr50Msi4?t=249) · [DeepSeek V4.1 Flash serving code – 7:08](https://youtu.be/lMCMr50Msi4?t=428) · [Qwen 4 35B-A3B deep dive – 8:11](https://youtu.be/lMCMr50Msi4?t=491) · [3090 and 5090 benchmarks – 16:28](https://youtu.be/lMCMr50Msi4?t=988) · [MiniMax M4, Gemini 4 Live, Nano Banana 3 – 19:22](https://youtu.be/lMCMr50Msi4?t=1162) · [Medical, world, robotics and audio models – 22:53](https://youtu.be/lMCMr50Msi4?t=1373) · [Amazon Ergo and Terminal Bench – 26:11](https://youtu.be/lMCMr50Msi4?t=1571) · [Industry, security and policy news – 30:45](https://youtu.be/lMCMr50Msi4?t=1845) · [Quick hits – 34:17](https://youtu.be/lMCMr50Msi4?t=2057)

**Augmented Minds — 3 December**

Live call announced in #general. No recording link has been shared yet.

---

*Follow the conversations. Share your experiments. Contribute what you learn.*
