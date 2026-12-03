# Resonant Weekly 004

**3 December 2026 | 27 November–2 December**

Frontier model reliability, shadow memory, local AI sovereignty, and the economics of inference.

---

### Topics This Week

**Discussions:** [Shadow memory](#shadow-memory-and-compounding-context-errors) · [Frontier vs. local AI](#frontier-vs-local-ai-economics) · [Frontier model reliability](#reported-changes-in-frontier-model-behaviour) · [Ablation experiments & coding harnesses](#model-or-harness-how-to-test-it) · [Future of home AI](#will-home-ai-survive) · [Owning frontier models](#what-would-you-pay-to-own-a-frontier-model) · [Agent security](#simple-isolation-for-ai-agents) · [Black Friday hardware](#black-friday-hardware) · [GLM 5.3 Flash & custom quantization](#glm-53-flash-inkling-2-mini-and-custom-quants) · [Shared inference costs](#amazons-ergo-and-the-cost-of-sharing-a-big-model) · [Recursive self-improvement](#what-counts-as-recursive-self-improvement)

**Building:** [Local avatars](#local-avatars-and-live-commentary-under-4-gb-vram) · [Graph RAG](#projectexpert-code-aware-rag) · [Automatic model selection](#auto-picking-the-cheapest-capable-model) · [AI music videos](#making-ai-music-videos) · [Build Small](#build-small-chapter-twenty)

**Watch:** [Recordings and highlights](#03--recordings-and-highlights)

---

## 01 — Community discussions

### Shadow memory and compounding context errors

The meeting explored an outcome-based memory approach that checks agent predictions against actual results, aiming to reduce errors carried between sessions.

[Compounding context errors – 2:13](https://youtu.be/SkyQOnvjLeQ?t=133) · [Shadow memory – 2:55](https://youtu.be/SkyQOnvjLeQ?t=175)

### Frontier vs. local AI economics

The meeting compared frontier subscriptions and API costs with local workstation investments, discussing smaller models, token budgets and local autonomy.

[Cloud vs. local costs – 4:40](https://youtu.be/SkyQOnvjLeQ?t=280) · [API return on investment – 6:33](https://youtu.be/SkyQOnvjLeQ?t=393) · [Local autonomy – 8:45](https://youtu.be/SkyQOnvjLeQ?t=525)

### Reported changes in frontier model behaviour

Several members reported more mistakes and weaker instruction-following from recent Claude releases in their ML and research work. Others pointed to context files and long sessions as possible causes. One member rolled back to an earlier Fable version.

[Discord discussion](https://discord.com/channels/1423225702135894111/1491424406595964958/1575906378688634951) · [Rollback outcome](https://discord.com/channels/1423225702135894111/1491424406595964958/1576627679699144917)

### Model or harness? How to test it

The same thread turned to method: comparing a model across harnesses and direct API access to isolate the cause. A member offered to walk others through ablation experiments for prompts and AGENTS.md files, and several asked for a session on it.

[Discord discussion](https://discord.com/channels/1423225702135894111/1491424406595964958/1576616337260941553) · [Coding harnesses – 9:25](https://youtu.be/SkyQOnvjLeQ?t=565)

### Will home AI survive?

A video claiming home AI computers face bans prompted a long debate on hardware costs, whether Chinese labs will keep releasing open weights, and whether home AI will end up as consumer appliances rather than homelabs.

[Discord discussion](https://discord.com/channels/1423225702135894111/1423225703637323830/1576229252683141311)

### What would you pay to own a frontier model?

Members discussed what one-off price, if any, would make a downloadable frontier model worth buying, given how quickly models are superseded and how much compute they need to run.

[Discord discussion](https://discord.com/channels/1423225702135894111/1423225703637323830/1576268554985279570)

### Simple isolation for AI agents

A member described a two-router setup: all AI infrastructure sits behind a second router that can be disconnected from the upstream network. Others noted that Docker alone is not a sandbox and discussed reports of backdoored open models.

[Discord discussion](https://discord.com/channels/1423225702135894111/1423225703637323830/1575985547543969993) · [Docker as sandbox](https://discord.com/channels/1423225702135894111/1423225703637323830/1575972876241346642) · [Backdoored models](https://discord.com/channels/1423225702135894111/1517639386215350424/1576603764704415785)

### Black Friday hardware

Members compared Strix Halo mini PCs, the Mac Studio M5 Max and the Olares One, and discussed adding an external GPU to a Strix Halo box for faster prefill while keeping its large memory pool.

[Discord hardware discussion](https://discord.com/channels/1423225702135894111/1517639386215350424/1576252997590057050) · [eGPU expansion](https://discord.com/channels/1423225702135894111/1517639386215350424/1576646813405159648)

### GLM 5.3 Flash, Inkling 2 Mini and custom quants

Members shared home stacks built on GLM 5.3 Flash and Inkling 2 Mini. One explained a custom quantization recipe that keeps sensitive layers at higher precision, averaging about 3 bits per weight.

[Discord discussion](https://discord.com/channels/1423225702135894111/1491424406595964958/1577531447810597007) · [Quantization recipe](https://discord.com/channels/1423225702135894111/1491424406595964958/1577536735439495302) · [Meeting highlight – 7:06](https://youtu.be/SkyQOnvjLeQ?t=426)

### Amazon's Ergo and the cost of sharing a big model

Reports of Amazon's 1.1T-parameter open model, Ergo, prompted debate on whether models too large to run at home serve AI sovereignty, and a rough calculation of what renting GPUs to serve a shared group would cost each member.

[Discord discussion](https://discord.com/channels/1423225702135894111/1491424406595964958/1577400908961284217) · [Sovereignty](https://discord.com/channels/1423225702135894111/1491424406595964958/1577808970825863261) · [Cost estimate](https://discord.com/channels/1423225702135894111/1491424406595964958/1577813666051657839)

### What counts as recursive self-improvement?

A member asked about first principles of self-improving agents. Others distinguished self-healing harnesses, which fix their own bugs, from improvements to model weights, and noted that "improvement" depends on who judges it.

[Discord discussion](https://discord.com/channels/1423225702135894111/1491424406595964958/1576689011769081958)

---

## 02 — What members are building

### Local avatars and live commentary under 4 GB VRAM

A member shared fully local demos: real-time commentary on a streamed video in a chosen language, a talking avatar built from a single image, and a MuseTalk-based avatar running in under 3 GB VRAM.

[Commentary demo](https://discord.com/channels/1423225702135894111/1423225703637323830/1576318956086755458) · [Avatar demo](https://discord.com/channels/1423225702135894111/1423225703637323830/1577306484138713148) · [F1 commentary](https://discord.com/channels/1423225702135894111/1423225703637323830/1577781124531359874)

### ProjectEXpert: code-aware RAG

A member released the first Docker image of ProjectEXpert, a code-centric RAG that combines a code-dependency graph with a semantic graph and serves projects over MCP. Alpha testers wanted.

[Discord post](https://discord.com/channels/1423225702135894111/1423225703637323830/1575887598809776281) · [GitHub repository](https://github.com/carstenSpraener/prjxp)

### Auto-picking the cheapest capable model

A member runs a scheduled job in Hermes that selects, every few minutes, the cheapest OpenRouter model scoring above a chosen intelligence baseline, exposed as simple aliases for flash and pro tiers.

[Discord discussion](https://discord.com/channels/1423225702135894111/1491424406595964958/1577521730996535317)

### Making AI music videos

A member shared a "making of" video showing their workflow for producing music videos for Suno songs.

[Discord post](https://discord.com/channels/1423225702135894111/1544435111934566460/1577440041914073100) · [Watch on YouTube](https://youtu.be/AM3yomtfSqk)

### Build Small, chapter twenty

A member published the twentieth chapter of Build Small, an ongoing story about learning to build with AI.

[Discord post](https://discord.com/channels/1423225702135894111/1423225703637323830/1576634313946960132) · [Read chapter twenty](https://build-small.documentationai.com/chapter-twenty-who-it-is-for)

---

## 03 — Recordings and highlights

### Community recordings

**Community discussion — Frontier vs. local, shadow memory and coding harnesses**

A small session on distilling research into new ideas, verified outcome-based memory for agent handoffs, subscription versus local hardware costs, and favourite coding harnesses.

[Watch full recording](https://youtu.be/SkyQOnvjLeQ) · [Research distillation – 0:00](https://youtu.be/SkyQOnvjLeQ?t=0) · [Karakeep – 1:29](https://youtu.be/SkyQOnvjLeQ?t=89) · [Shadow memory – 2:55](https://youtu.be/SkyQOnvjLeQ?t=175) · [Cloud vs local costs – 4:40](https://youtu.be/SkyQOnvjLeQ?t=280) · [GLM 5.3 Flash – 7:06](https://youtu.be/SkyQOnvjLeQ?t=426) · [Coding harnesses – 9:25](https://youtu.be/SkyQOnvjLeQ?t=565)

Mentioned: [The Alien Space of Science (arXiv)](https://arxiv.org/html/2603.01092) · [Karakeep](https://github.com/karakeep-app/karakeep)

### Short edits

**Why loop transformers double AI model power**

Short edit on how looped transformer models get more capability from the same parameters. Posted in #recorded-meetings on 1 December.

[Watch](https://youtu.be/mSlzqUk8NbA)

**Training AI models or buying a yacht**

[Watch](https://youtube.com/shorts/_2_n_--Tq8I)

**We don't know when this is going away**

[Watch](https://youtube.com/shorts/vj3GX8Arr4A)

---

*Follow the conversations. Share your experiments. Contribute what you learn.*
