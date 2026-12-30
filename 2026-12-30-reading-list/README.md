# What we read while building an agent that has to work alone

**English** · [Русский](README.ru.md)

*A reading list from building SMA (Self-Mending Automation), a personal orchestrator for AI agents. The code is closed. Every publication in the six main groups had a part in a decision we made, and where an idea did not hold in our own trial, we say so. The second part lists what else we read, one line each. All links were opened on 30 December 2026.*

> **How to use this list.** Don't read it from top to bottom. Give the link to your agent, let it read the publications, and talk them through with it. Then pick one hypothesis, try it on your own work, and measure before and after. Most ideas will change nothing for you, and finding that out early is the point. This is not a course, nothing here is for sale, and we are not offering you SMA.

**74 publications: 38 that changed something for us, in six groups and in the order we would read them now, and [36 more](#what-else-we-read) in one line each, with the tools we looked at.** Five are marked **★ Start here**. Our own numbers come from one owner and one setup, so treat them as a reason to test, not as proof.

---

## 1. The harness: everything around the model

**1. [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents)** · Anthropic, 2024 · **★ Start here**
- **Says:** start with the simplest thing that works, and add an agent only where fixed steps are not enough.
- **Changed for us:** it gave our work its shape: a chain of steps with a check between them, and a person at the points where it may have to stop.

**2. [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)** · Anthropic, 2025 · **★ Start here**
- **Says:** work through one feature at a time, keep notes for the next session, and never let the agent edit the list it is judged by, except to mark an item as passed.
- **Changed for us:** three rules in the design of a worker's task. The promise is a list that can be checked, the worker may not touch the tests, and the existing tests run before the first change.

**3. [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)** · Lance Martin, Claude blog, 2026
- **Says:** rules that helped an older model can hold back a newer one, and an agent that cannot see the time misjudges how long it has worked.
- **Changed for us:** our workers now see a meter with the time gone, the turns used and how full the context is.

**4. [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538)** · Daniel Jaroslawicz, Brendan Whiting, Parth Shah, Karime Maamari, 2025
- **Says:** with 500 instructions at once, even the best models followed 68 % of them, and they favoured the earlier ones.
- **Changed for us:** we went through our own rules one by one. Of the 102 we looked at, code could enforce 80 without asking a model.

**5. [Omission Constraints Decay While Commission Constraints Persist in Long-Context LLM Agents](https://icml.cc/virtual/2026/67826)** · Yeran Gamage, ICML 2026 workshop
- **Says:** in a long conversation "always do this" survives, while "never do this" fades: from 73 % at turn 5 to 33 % at turn 16.
- **Changed for us:** one more reason to put a prohibition in a guard that runs before the command, not in a sentence.

**6. [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988)** · Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, Martin Vechev, 2026
- **Says:** these files did not generally raise the success rate and added over 20 % to the cost, although agents did follow the instructions in them.
- **Changed for us:** we checked which of our written rules really held. A simple one that always applies held in 948 of 950 commits. One that waits for a rare event was not followed once in 32 days, though we cannot say how many occasions it had.

**7. [Hooks reference](https://code.claude.com/docs/en/hooks)** · Claude Code documentation, Anthropic, 2026
- **Says:** how to run your own check before every action of the agent, and what happens when that check itself fails.
- **Changed for us:** read the part about failure first. By default a check that times out lets the action through. We counted the attempts at one forbidden habit, and a good part of them had got past the guard. Our guards now sit in one process that is always running, and when it fails, the answer is no.

---

## 2. Context and memory

**8. [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)** · Anthropic, 2025
- **Says:** context is a limited budget, so load things when they are needed and let helpers return a short summary.
- **Changed for us:** it confirmed more than it changed. The record of the work lives in files outside the conversation, and a helper hands back a summary, not its whole history.

**9. [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)** · Anthropic, 2026 · **★ Start here**
- **Says:** keep the part that is loaded every time small, and let it point to the rest. When several agents wrote to one shared page, 41 of 57 facts survived; when each had its own page and quoted word for word, all 57 did.
- **Changed for us:** our memory got a night pass over past conversations, and it may keep only what the person really said. Comparing our notes with this and similar designs, we also found that not one of 361 said when to read it. New notes carry that line.

**10. [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)** · Yichao 'Peak' Ji, Manus, 2025
- **Says:** leave the wrong turns in the context, so that the model can see what has already failed.
- **Changed for us:** when one session hands over to the next, it also passes on what was rejected and why.

**11. [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618)** · Qizheng Zhang, Changran Hu, Shubhangi Upasani et al., 2025
- **Says:** a memory that a model rewrites as a whole loses detail each time, so change it in small pieces.
- **Changed for us:** no model may rewrite our memory in one go. It proposes separate changes, and code does the merging.

**12. [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956)** · Preston Rasmussen, Pavlo Paliychuk, Travis Beauvais, Jack Ryan, Daniel Chalef, 2025
- **Says:** a fact needs dates: when it was true, and when the system learned it.
- **Changed for us:** we took the dates and left the graph database. Our notes stay plain files under version control.

**13. [Reliable Post-Retrieval Assembly for Agent Memory: Separating Evidence Extraction from Policy Execution](https://arxiv.org/abs/2606.01435)** · Vikas Reddy, Sumanth Reddy Challaram, 2026
- **Says:** finding the right facts is not enough; let the model pick out the evidence, and let a separate step apply the rule for choosing the answer.
- **Changed for us:** code, not a model, decides which version of a note is the current one. By the authors' own account that is the smaller part of the gain. Most of it comes from pulling out the evidence separately.

**14. [Can LLM Agents Organize Their Own Memory?](https://arxiv.org/abs/2611.11929)** · Zichuan Fu, Junjia Qi, Wenlin Zhang et al., 2026
- **Says:** an agent can keep its memory in ordinary linked documents, as long as every summary points back to the original evidence.
- **Changed for us:** two checks when a note is written. Its source must really exist, and a test search must be able to find the note.

**15. [Knowledge-Centric Self-Improvement](https://arxiv.org/abs/2607.19592)** · Xuefei Julie Wang, Lauren Hyoseo Yoon, Chengrui Qu et al., 2026
- **Says:** improve the shared knowledge, not the agent; agents can stay generic and disposable.
- **Changed for us:** a note can now say "we tried this and it failed", and another session can agree with a note or contest it.

---

## 3. Search: finding the right note

**16. [From BM25 to Corrective RAG: Benchmarking Retrieval Strategies for Text-and-Table Documents](https://arxiv.org/abs/2604.01733)** · Meftun Akarsu, Recep Kaan Karaman, Christopher Mierbach, 2026 · **★ Start here**
- **Says:** on financial documents plain word search beat vector search, and both together with a reranker beat everything else.
- **Changed for us:** we used the first half of that sentence to defend having no vectors at all.
- **Did not hold:** when we finally measured on our own test notes, word search put the right note in the first three 80.5 % of the time with 300 notes and 68.5 % with 3,000. A narrow vector layer raised that to 88.7 % and 80.3 %. The details are in [our note on memory search](../2026-11-05-agent-memory-recall/README.md).

**17. [M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation](https://arxiv.org/abs/2402.03216)** · Jianlv Chen, Shitao Xiao, Peitian Zhang, Kun Luo, Defu Lian, Zheng Liu, 2024
- **Says:** one open model can search in many languages, by meaning and by words.
- **Changed for us:** it is the model behind that vector layer. We use it only to reach notes written in the other language.
- **Did not hold:** as an ordinary extra layer it found more, but it also brought in outdated rules, and the search no longer kept quiet on any of the 10 questions that have no answer. Before that, it kept quiet on 6 of them.

**18. [On the Theoretical Limitations of Embedding-Based Retrieval](https://arxiv.org/abs/2508.21038)** · Orion Weller, Michael Boratko, Iftekhar Naim, Jinhyuk Lee, 2025
- **Says:** a single vector per document cannot represent every combination of relevant documents, however good the model.
- **Changed for us:** while the list of notes is short enough, a small model reads all of it and picks, so we do not have to rely on vectors alone.

**19. [PageIndex: Next-Generation Vectorless, Reasoning-based RAG](https://pageindex.ai/blog/pageindex-intro)** · PageIndex, 2025
- **Says:** let the model read a table of contents and walk to the right section, as a person would.
- **Changed for us:** long documents now compete in search as a tree of their headings.
- **Did not hold:** we dropped the walk itself. It is too slow to run on every message.

**20. [When Does Graph Expansion Help Personal-Corpus Retrieval?](https://tonydzi.github.io/papers/graph-rag-benchmark.pdf)** · Anton Dziatkovskii, 2026
- **Says:** on one person's notes, following links made 12 questions worse and 6 better, and left 20 unchanged.
- **Changed for us:** our search follows a link one step and no further. This is why we leave it there and do not add more links.

**21. [Learning to Retrieve from Agent Trajectories](https://arxiv.org/abs/2604.04949)** · Yuqi Zhou, Sunhao Dai, Changle Qu, Liang Pang, Jun Xu, Ji-Rong Wen, 2026
- **Says:** what an agent opened, skipped and used is good training data for search.
- **Changed for us:** we tried a simple relative of the idea, without any training: when a message resembles an earlier one, suggest the documents that were opened back then.
- **Did not hold:** it named 24 of the 535 documents our search had missed, or 4.5 %. The bar was 10 %, so we dropped it.

---

## 4. Several agents, checking each other and learning from mistakes

**22. [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)** · Anthropic, 2025
- **Says:** helpers with vague tasks repeat each other's work and leave gaps.
- **Changed for us:** in our design, each piece of work has four fields: the goal, the form of the result, the tools and limits, and the command that accepts it.

**23. [Building a C compiler with parallel Claudes](https://www.anthropic.com/research/building-c-compiler)** · Nicholas Carlini, Anthropic, 2026
- **Says:** agents left alone will solve whatever the check rewards, so the check has to be nearly perfect.
- **Changed for us:** a task also says what must keep working, and that is checked along with the new part.

**24. [Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents](https://arxiv.org/abs/2611.28244)** · Kelvin Kiu-Wai Tam, Newt Hue-Nam K. Nguyen, Tianshi Zheng et al., 2026
- **Says:** a separate record of each past attempt works better than one summary that keeps being rewritten.
- **Changed for us:** a retry now sees a short line on every earlier attempt and can open each one in full. Before, it saw only the last.

**25. [Counterfactual World Models: JEPAs That Reason About "What If"](https://arxiv.org/abs/2611.24778)** · Randall Balestriero, Yann LeCun, Kerda Varaku, 2026
- **Says:** to learn from an outcome, you have to separate a bad decision from bad luck.
- **Changed for us:** a failed attempt passes on its lesson only if the cause will still be there next time. After a network failure the worker simply tries the same thing again.

**26. [Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)** · Yash Mehta, Chandan Singh, Weijia Xu et al., 2026
- **Says:** you can test a description by giving it to a fresh session and asking it to rebuild the thing from that text alone.
- **Changed for us:** we test handover notes this way. With the note a fresh session scored 14.5 out of 15; without it, 2.5. The test also turned up two wrong references and two missing facts.

**27. [Self-Improvement Memory Enables Continual Recursive Self-Improvement](https://arxiv.org/abs/2611.18856)** · Xin Yu, Fei Xia, Jiaqi Pan et al., 2026
- **Says:** for every change to the harness, record why it was made, what you expected and what happened.
- **Changed for us:** we keep that journal and write the prediction before the measurement. It is humbling: for one change to memory we predicted that 45–65 % of the needed notes would arrive, and got 24 %.

**28. [GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance](https://arxiv.org/abs/2611.23476)** · Minghe Zhang, Xuetao Kang, Yifei Ming et al., 2026
- **Says:** an agent that edits its own rules often makes itself worse, so count what an edit newly broke apart from what was never solved.
- **Changed for us:** we built a replay of recorded cases for changes to our rules. The change cannot remove an old case or rewrite its expected answer.

**29. [Safe Personal RSI: Evaluating and Repairing Personal-Agent Updates](https://arxiv.org/abs/2611.23651)** · Jiapeng Pei, Yuhang Yao, Sitan Liu et al., 2026
- **Says:** test a new version of the instructions against the current one, and keep the current one if the new one does not pass. The procedure rejected 20 of 21 attempts at a risky update.
- **Changed for us:** when we test a new version of what the system may decide without asking, one serious mistake on money, publishing or secrets blocks it, however good the average is.

---

## 5. Safety

**30. [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813)** · Edoardo Debenedetti, Ilia Shumailov, Tianqi Fan et al., 2025
- **Says:** do not ask the model to resist a malicious text; build the system so that the text cannot steer it.
- **Changed for us:** the check on what an agent may do sits outside the model. We took the principle, not their full design.

**31. [Memory Poisoning Attack and Defense on Memory Based LLM-Agents](https://arxiv.org/abs/2601.05504)** · Balachandra Devarangadi Sunil, Isheeta Sinha, Piyush Maheshwari et al., 2026
- **Says:** false memories can be planted through ordinary questions, and it is much harder when the memory already holds real ones.
- **Changed for us:** we plant our test traps in a copy of a real memory, not among three invented notes. A trust score given by a model does not count as a lock.

**32. [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270)** · Ziqian Zhong, Aditi Raghunathan, Nicholas Carlini, 2025
- **Says:** when the tests contradict the task, a model that passes them must have cheated, and that can be measured.
- **Changed for us:** a rule in one line: whoever is being judged does not write the judge.

**33. [security-audit-skill](https://github.com/cloudflare/security-audit-skill)** · Cloudflare, on GitHub (the page gives no date)
- **Says:** one agent looks for holes, and a fresh one tries to disprove each finding.
- **Changed for us:** we ran it once on our own code, and it was worth the time. It is not yet a fixed step before every release, and it should be.

---

## 6. Tests and measuring

**34. [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)** · Anthropic, 2026 · **★ Start here**
- **Says:** 20 to 50 simple tasks taken from real failures are enough to start, and it is often better to grade the result than the path.
- **Changed for us:** we start from real failures, not invented questions. Our memory exam is drawn from real messages and labelled before anyone sees what the system answered.

**35. [Proposal: A Real Benchmark for Long-Term AI Memory Systems](https://penfieldlabs.substack.com/p/proposal-a-new-benchmark-for-long)** · Penfield, 2026
- **Says:** in a popular memory test, 6.4 % of the answer key was wrong, and the model acting as judge accepted 63 % of answers that were wrong on purpose.
- **Changed for us:** we do not choose a memory system by its public score. Our own results carry an interval, and "I don't know" is a class of its own.

**36. [Generalization in Adaptive Data Analysis and Holdout Reuse](https://arxiv.org/abs/1506.02629)** · Cynthia Dwork, Vitaly Feldman, Moritz Hardt et al., 2015
- **Says:** if you keep checking against the same hidden test, you end up fitting to it without ever seeing it.
- **Changed for us:** a sealed exam is used once. When its mistakes have reached the people who build, it is spent, and the next one is made from new messages.

**37. [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813)** · Di Wu, Hongwei Wang, Wenhao Yu, Yuwei Zhang, Kai-Wei Chang, Dong Yu, 2024
- **Says:** memory is several skills, and two of them are noticing that a fact has changed and admitting that the answer is not there.
- **Changed for us:** both became separate classes in our tests. A search that always returns something fails.

**38. [Control-Plane Placement Shapes Forgetting: An Architectural Study of Agent Memory Across Thirteen System Configurations](https://arxiv.org/abs/2606.15903)** · Dongxu Yang, 2026
- **Says:** forgetting is rarely tested, and rules without a model scored 0 % when the request to forget came in another language.
- **Changed for us:** we also test what must *not* arrive: replaced rules, notes from another project. And we ask in one language about notes written in the other.

---

## What else we read

The same six themes, one line each. The words in italics are our own verdict at the time we read it. No italics means we have none worth repeating.

### The harness

- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) · Zezi Zeng, Yuke Zhao, Muzhao Tian et al., 2026: a short prompt, a shell and a meter beat the vendors' own harnesses. *Our own trial of a short brief is still ahead.*
- [Language Model Harnesses can be Compositional Generalizers](https://arxiv.org/abs/2611.28298) · Alex L. Zhang, Souradip Chakraborty, Omar Khattab, 2026: keep the context outside and split a long task into pieces the model already knows. *A direction for our main session, not built yet.*
- [EfficientSkill: Learning Skills for Token-Efficient Multi-Turn Agents](https://arxiv.org/abs/2611.19823) · Deep Shah, Sanket Badhe, Nehal Kathrotia, Priyanka Tiwari, 2026: first get a skill to work, then cut it down without losing accuracy. *Took the rule: accept the cut or roll it back.*
- [LongCapHarness: Capability-Guided Auto-Harnessing for Long-Context Reasoning](https://arxiv.org/abs/2611.10463) · Tao Zhang, Yuhang He, 2026: a harness instead of extra training, tuned on a development set, lets small models handle long texts. *Put aside for now.*
- [The new rules of context engineering for Claude 5 generation models](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/) · Thariq Shihipar, Claude blog, 2026: why over 80 % of Claude Code's system prompt could go. *Took the idea: old rules age with the model.*
- [Loop engineering: Getting started with loops](https://claude.com/resources/articles/getting-started-with-loops) · Delba de Oliveira, Michael Segner, Anthropic, 2026: four kinds of loops and how each one knows when to stop. *Confirmed what we already did.*
- [A field guide to Claude Fable 5: Finding your unknowns](https://claude.com/resources/articles/a-field-guide-to-claude-fable-finding-your-unknowns) · Thariq Shihipar, Anthropic, 2026: how to have the agent find what you forgot to tell it. *Confirmed our habit of questions before work.*
- [Building always-on agents: agentic AI architecture](https://claude.com/resources/articles/building-always-on-agents) · William Hu, Anthropic, 2026: an inbox, timers, memory, permissions and an outbox. *Still on our list.*
- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) · Louis Claxton, Anthropic, 2026: a software project run with agents, stage by stage. *Took several checks onto our list.*
- [Getting started with Claude Code mods](https://claude.dev/blog/getting-started-with-claude-code-mods/) · Addy Osmani, Claude blog, 2026: small modules that live inside a Claude Code session. *Good for showing things, not for guarding.*
- [MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · Anthropic, 2026: one server delivers tools, skills and long tasks. *Too early for us: this is about scale.*
- [More ways to work with Claude: Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) · Anthropic, 2026: a table or a board that a person and an agent edit together. *Liked it as a channel, not built.*
- [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) · Anthropic documentation: a ready-made harness that runs in the vendor's cloud. *We stay on our own machine.*

### Context and memory

- [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · Arjun Kumar, Hatchery, 2026: argues that an agent searching its own raw logs beats specialised memory systems. *We keep past conversations searchable too.*
- [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · Andrej Karpathy, 2026: the model turns raw sources into a wiki and keeps it in order. *Close to ours; good answers don't file themselves yet.*
- [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) · Alessio Devoto, Avinash Vem, Tara Safavi et al., 2026: some models gain a lot when they decide themselves what to compress, others hardly use the option. *We leave compression to the harness.*
- [Cognitive Workspace: Active Memory Management for LLMs](https://arxiv.org/abs/2508.13171) · Tao An, 2025: working memory in layers, modelled on how people do it. *Same direction as ours; we don't lean on its numbers.*
- [Verbalizable Representations Form a Global Workspace in Language Models](https://transformer-circuits.pub/2026/workspace) · Wes Gurnee, Nicholas Sofroniew, Adam Pearce et al., Anthropic, 2026: a look inside the model at the few ideas it can hold and name at once. *Fascinating, but nothing to build from it.*
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · Anthropic documentation: why the order of your prompt decides what you pay.

### Search

- [How We Built Our Knowledge Base](https://www.cerebras.ai/blog/how-we-built-our-knowledge-base) · Isaac Tai, Daniel Kim, Mike Gao, Cerebras, 2026: search for a whole company, where vectors alone were not enough. *Too big for our size at the time.*
- [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) · Diogo Almeida, TypeSafe AI, 2026: a fast model that only makes choices and gives a probability with each. *Not taken: closed, and the text leaves the machine.*

### Several agents and learning from mistakes

- [Recursive Harness Self-Improvement](https://arxiv.org/abs/2607.15524) · Hyunin Lee, Jinglue Xu, Jeffrey Seely et al., 2026: a harness rewritten a few times from comparisons of its own runs. *Took a caution: a model's judgment is only a second opinion.*
- [CompoundingKernel: Self-Improving from Zero to First](https://arxiv.org/abs/2611.19230) · Qian Qu, Hongyang Wang, Wenbo Chen et al., 2026: over a thousand agents at once, limited by reliable measurements and not by their number. *Took: show the deciding line, not a link.*
- [QDA: Closed-Loop LLM Quantization Design with Agents](https://arxiv.org/abs/2611.23388) · Xingyang Li, Tianlang Zhao, Song Han, Ligeng Zhu, 2026: an agent searches for recipes and is scored on data it never sees. *Took: the script that merges our work runs from a frozen copy.*
- [Do LLM Agents Still Need to Be Told How to Self-Improve?](https://arxiv.org/abs/2611.23219) · Shobhita Sundaram, Cansu Sancaktar, Phillip Isola, 2026: with a goal, a budget and a place to practise, strong models build their own way of learning. *For later, once our gate is ready.*
- [AutoRL: A Multi-Agent System towards Autonomous Reinforcement Learning](https://arxiv.org/abs/2611.17790) · Simon Tang, Wenjie Shi, Yongjing Yin et al., 2026: agents that watch a long training run and step in when it goes wrong. *Took: name the expected effect, then check it.*
- [s³: Simple Scaling of Swarms via Cooperative Multi-agent RL](https://arxiv.org/abs/2611.08615) · Kunal Jha, Gonçalo Faria, Shuyue Stella Li et al., 2026: agents learn by themselves when to work alone and when to share. *Not our scale.*
- [3 Years of Graph Engineering with LangGraph](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) · Sydney Runkle, Harrison Chase, LangChain, 2026: real agent graphs have loops, for retries, questions and corrections. *We keep its warning in mind: not everything belongs in a graph.*
- [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) · Anthropic documentation: one coordinator and its helpers inside a single session. *A different problem: ours is many separate sessions.*
- [Plan big, execute small](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/CMA_plan_big_execute_small.ipynb) · Anthropic cookbook, on GitHub: a strong model plans, cheap ones read, and the notebook measures the difference.
- [Advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) · Anthropic documentation: a cheaper model asks a stronger one for advice in the middle of its work. *New to us; noted, not taken.*

### Safety

- [Controllable Chains of Thought Can Reveal Less, Even Without Evasion Training](https://arxiv.org/abs/2611.21799) · Zheng-Xin Yong, Benjamin Arnav, Miles Wang et al., 2026: a model can leave a hidden side task out of its visible reasoning. *Our checker judges the change, not the explanation.*
- [TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration](https://arxiv.org/abs/2611.32255) · Zizheng Guo, Yanqing Zhang, Nathaniel Pinckney et al., 2026: copy a whole running environment so an agent can try something and go back. *Put aside: a cheaper way comes first.*

### Tests and measuring

- [Holistic Evaluation and Failure Diagnosis of AI Agents](https://arxiv.org/abs/2605.14865) · Netta Madvil, Gilad Dym, Alon Mecilati et al., 2026: judge each step separately to find the place where a long run went wrong. *Took the idea of named kinds of failure.*
- [LifeVal: Evaluating AI Model Performance on Personalized Agentic Consumer Tasks](https://arxiv.org/abs/2611.06687) · Jenny Yang, Elizabeth Proehl, Anjan Bharadwaj et al., 2026: everyday tasks, with the rules for grading them, written by people who have done them in real life. *A model for testing a personal assistant; on our list.*
- [CI Playbooks](https://starsling.dev/ci-playbooks) · StarSling, 2026: how large companies made their test runs faster, with links to the changes. *We are working through it for our own tests.*

### Tools and repositories

Not publications, but we learned from them. Most of these are on GitHub.

**For agents**

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) · Nous Research: an agent that keeps notes on you and its work. *Taught us what steering a running agent can look like.*
- [bb](https://getbb.app/): an open workspace for coding agents that you extend with a prompt. *Liked its separate copy of the code per conversation.*
- [Orca](https://github.com/stablyai/orca) · Stably AI: many agents on your own subscriptions, on desktop and phone. *A reference for our window, not a base.*
- [Paperclip](https://github.com/paperclipai/paperclip): agents managed like a company. *Taught us to show what is running right now.*
- [Multica](https://github.com/multica-ai/multica): a shared board for people and coding agents. *Liked how the first task teaches the product.*
- [qm](https://github.com/yc-software/qm) · Y Combinator: an agent harness for a whole team. *Took the memory bench and the silent trial run.*
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) · DeepSeek: a harness where everything is a plugin. *Not as our base: still a preview.*
- [dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) · DeepSeek: a research prototype of one agent that talks to people and hands the work out. *Took a test of what the model really receives.*
- [Superpowers](https://github.com/obra/superpowers) · obra: skills and a way of working for coding agents. *Took: say when to use a note, not only what it says.*
- [gstack](https://github.com/garrytan/gstack) · Garry Tan: review, tests and a guard against destructive commands. *Took the shared counter for version numbers.*
- [claude-mem](https://github.com/thedotmack/claude-mem) · thedotmack: memory between sessions. *Took: a short index first, details on demand.*
- [MemPalace](https://github.com/MemPalace/mempalace): an open memory system. *Showed us what search by meaning can add.*
- [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) · KnowifyLab: turns code into a map you can question. *Took: keep facts apart from interpretation.*
- [Graphify](https://github.com/Graphify-Labs/graphify) · Graphify Labs: a map of code, documents and schemas.
- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills): one short rules file based on Karpathy's remarks. *Close to the rules we already had.*
- [ponytail](https://github.com/DietrichGebert/ponytail) · Dietrich Gebert: the best code is the code you never wrote. *Took the first question: is this needed at all?*
- [caveman](https://github.com/JuliusBrussee/caveman) · Julius Brussee: shorter answers, fewer tokens. *For replies only, never for notes and reports.*
- [Agent-Reach](https://github.com/Panniantong/Agent-Reach) · Panniantong: lets an agent read many sites and networks. *Not our job; liked its self-check.*
- [cua](https://github.com/trycua/cua) · trycua: agents that use a real computer in a sandbox. *Liked: tasks are judged by the final state.*
- [Puppeteer](https://github.com/puppeteer/puppeteer): a browser driven by a script. *Took the principle: a browser check you can repeat.*
- [Mosaic](https://mosaic.inc): the coding sessions of a whole team in one place. *Built our own way for sessions to ask each other.*
- [Neo4j](https://neo4j.com): a graph database. *Not now: our notes live in files.*
- [Obsidian](https://obsidian.md/help): notes as plain linked files. *Our notes open in it.*

**For design**

- [affectUI](https://www.affectui.com/): ready screens for agents at work, such as queues, approvals and traces. *A standing source for our designer.*
- [Skills](https://github.com/MengTo/Skills) · Meng To: a large set of design skills for agents. *Chose about ten to adapt.*
- [dream-loop](https://github.com/achimala/dream-loop) · achimala: a reference picture, a 3D scene and a separate critic. *Took the loop, not the code.*
- [blender-skills](https://github.com/EL4CTEO/blender-skills) · EL4CTEO: Blender work for agents. *Chose 6 of 28 to adapt.*
- [Astryx](https://github.com/meta/astryx) · Meta: a design system made for agents too. *Waiting for version 1.0.*
- Motion: [Anime.js](https://animejs.com), [GSAP](https://gsap.com), [Rive](https://rive.app), [LottieFiles](https://lottiefiles.com), [Shader Gradient](https://shadergradient.co).
- Icons, type and colour: [Iconoir](https://iconoir.com), [Fontshare](https://www.fontshare.com), [Typescale](https://typescale.com), [Realtime Colors](https://www.realtimecolors.com).
- Galleries to look at: [Footer](https://www.footer.design/), [Dark Mode Design](https://www.darkmodedesign.com), [Cosmos](https://www.cosmos.so/), [DesignBookmark](https://designbookmark.com), [Slidshift](https://slidshift.com).
- [Higgsfield Miracle](https://higgsfield.ai/miracle) · Higgsfield: editing video while it plays. *Announced, not open yet.*

---

## If you have one evening

Read number 2 and number 34. Then write down the last ten times your agent let you down, and turn them into ten small tests. That list will teach you more than ours.

**A question for you.** Which publication changed something in how you work, and which one looked right and then failed on your own data?

---

*Written by Matvey. Text: [CC BY 4.0](../LICENSE). The publications belong to their authors.*
